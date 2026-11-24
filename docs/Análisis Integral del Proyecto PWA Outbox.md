# **Análisis Integral del Proyecto PWA Outbox**

# **1\. Estructura y Arquitectura del Proyecto**

Esta aplicación implementa el patrón **Outbox (Bandeja de Salida)** sobre una **Progressive Web App (PWA)** con soporte *Offline-First* y sincronización en segundo plano (*Background Sync*) con degradación elegante (graceful degradation):

| Archivo | Rol en la arquitectura | Responsabilidad principal |
| :---- | :---- | :---- |
| index.html | **AppShell / Vista** | Estructura del formulario `#form-incidencia`, badge de red `#badge-red`, botón de purga `#btn-purgar` y lista `#lista-outbox`. Carga `db-helper.js` antes que `app.js` (L37-L38). |
| manifest.json | **Metadatos PWA** | Define la identidad instalable con rutas relativas (`"start_url": "./index.html"`). |
| db-helper.js | **Capa de Persistencia** | Mini-wrapper basado en **Promesas** sobre **IndexedDB** (`pwa-outbox-db`, v1, Object Store `transacciones_pendientes`). Es compartido tanto por la UI (`<script>`) como por el Service Worker (`importScripts`). |
| app.js | **Hilo Principal (UI)** | Registra `./sw.js`, pinta la bandeja al cargar, intercepta el formulario, gestiona envíos en línea/offline, registra el tag `sync-reportes`, implementa el fallback `online` para navegadores sin `SyncManager` y escucha mensajes `postMessage` del SW. |
| sw.js | **Hilo de Fondo (Service Worker)** | Precachea el AppShell (`static-outbox-v3`), intercepta peticiones `GET` (`cacheFirst` para estáticos y `networkFirst` para JSONPlaceholder), ejecuta la sincronización en segundo plano (`sync`) y avisa a las pestañas abiertas vía `postMessage`. |

## **Flujo de funcionamiento completo**

1. **Arranque:** `app.js` registra `./sw.js` (L150-L152), actualiza el badge de red y ejecuta `renderizarColaOutbox()` (L154-L155) para hidratar la interfaz desde IndexedDB.  
2. **Envío Online:** `procesarEnvioReporte()` hace `POST` a JSONPlaceholder; si responde `ok`, guarda el registro en IndexedDB con `estado: 'sincronizado'` y re-renderiza la lista (L10-L29).  
3. **Envío Offline:** Si `fetch` falla, entra al `.catch()`, guarda el registro con `estado: 'pendiente'` en IndexedDB y —si el navegador soporta `SyncManager`— registra la etiqueta `'sync-reportes'` en el Service Worker (L30-L48).  
4. **Reconexión:**  
   * **Con Background Sync (Chrome/Edge):** El navegador dispara el evento `sync` en `sw.js` (incluso con la pestaña cerrada), ejecuta `sincronizarPendientesSW()`, actualiza IndexedDB a `'sincronizado'` y notifica a los clientes abiertos mediante `postMessage` (sw.js L69-L116).  
   * **Sin Background Sync (ej. Safari/iOS):** El evento `window` `'online'` en `app.js` valida `!('SyncManager' in window)` y ejecuta `sincronizarPendientesFallback()` (app.js L104-L112).

---

# **2\. Respuestas del Análisis del Mini-Wrapper (`db-helper.js`)**

## **1\. Diferencia entre `req.onsuccess` y `tx.oncomplete` en `guardarRegistro`**

En `guardarRegistro` (db-helper.js L23-L41):

* **`req.onsuccess` (L32-L34):** Solo indica que la petición individual `store.add(datos)` fue aceptada dentro de la transacción y ya generó la clave primaria (`idGenerado = event.target.result`). **Todavía no garantiza durabilidad en disco**, porque la transacción sigue abierta y aún podría abortarse (por cuota excedida, un error posterior o fallo de escritura física).  
* **`tx.oncomplete` (L37):** Se dispara únicamente cuando **toda la transacción hizo commit exitosamente en disco** (garantía ACID de durabilidad). Por eso guardamos `idGenerado` en `req.onsuccess`, pero esperamos a `tx.oncomplete` para ejecutar `resolve(idGenerado)`: así evitamos reportar un falso positivo de guardado si la transacción llegara a abortarse.

## **2\. Error de Esquema al agregar `'logs_errores'` sin subir `DB_VERSION`**

En `abrirDB` (db-helper.js L1-L21), el evento `request.onupgradeneeded` (L10-L16) solo se dispara si la base de datos no existe o si DB\_VERSION es estrictamente mayor a la versión ya almacenada en el navegador.

* **Qué ocurrirá al recargar:** Como la BD ya existe en versión `1` y seguimos pasando `DB_VERSION = 1`, `onupgradeneeded` **nunca se ejecutará** y el navegador saltará directo a `request.onsuccess`. El nuevo Object Store `'logs_errores'` **no será creado**.  
* **Consecuencia:** En cuanto cualquier código intente abrir una transacción sobre él (`db.transaction(['logs_errores'], ...)`), IndexedDB lanzará una excepción **`NotFoundError` (`DOMException`)** porque el almacén no existe en el esquema persistido. Para aplicarlo hay que subir `DB_VERSION` a `2`.

## **3\. Flujo de Promesas Anidadas (si eliminamos `return` antes de `new Promise(...)`)**

En `guardarRegistro` (db-helper.js L24-L40):

* Si borras el `return` de la línea 25 (`return new Promise(...)`), el callback de `.then((db) => { ... })` retorna implícitamente `undefined`.  
* **Consecuencias inmediatas:**  
  1. **Se rompe el encadenamiento asíncrono:** `guardarRegistro()` se resolvería casi al instante con `undefined` (justo al abrir la BD), **sin esperar** a que `store.add()` ni `tx.oncomplete` terminen de escribir en disco.  
  2. **Pérdida del valor resuelto:** Quien llame a `guardarRegistro().then((id) => ...)` recibiría `undefined` en lugar de `idGenerado`.  
  3. **Condición de carrera en la UI y SW:** En app.js (L33-L52), `renderizarColaOutbox()` o `registro.sync.register('sync-reportes')` podrían ejecutarse antes de que el registro exista físicamente en IndexedDB.  
  4. **Errores no capturados:** Si `tx.onerror` llama a `reject(...)`, ese rechazo no se propagaría al `.catch()` externo de `procesarEnvioReporte()`, provocando un *Unhandled Promise Rejection*.

## **4\. Importación de Código en Service Workers clásicos**

La instrucción nativa es **`importScripts()`**, usada exactamente en sw.js (L1):

```
importScripts('./db-helper.js');
```

Es una función síncrona exclusiva del entorno `WorkerGlobalScope` que descarga y evalúa uno o más scripts en el alcance global del Service Worker, permitiendo reutilizar todas las funciones de db-helper.js sin depender del DOM ni de etiquetas `<script>`.

---

# **3\. Guion para las Pruebas de 60 Segundos (Bloque 1 — GitHub Pages)**

**Despliegue esperado (según `.git/config`):** https\://jafetvu.github.io/pwa-outbox-practica/

## **Prueba 1: Supervivencia Offline Total**

* **Acciones en vivo (25 s):**  
  1. Abre tu URL en GitHub Pages → DevTools → **Network** (o **Application → Service Workers**) → marca **Offline**.  
  2. Envía 2 reportes desde el formulario (verás que aparecen como `pendiente`).  
  3. Cierra por completo la pestaña, abre una pestaña nueva con DevTools en modo **Offline** y vuelve a abrir tu URL.  
  4. Muestra los 2 registros en la interfaz (`#lista-outbox`) y luego en **Application → IndexedDB → `pwa-outbox-db` → `transacciones_pendientes`**.  
* **Explicación técnica (35 s):**  
  * La página carga sin red porque `sw.js` precacheó el AppShell en `install` (sw.js L119-L134) y lo sirve con `cacheFirst()` (sw.js L13-L33).  
  * **Qué promesa rescató los registros al iniciar:** Al final de app.js (L155) se invoca `renderizarColaOutbox()`, la cual retorna y encadena la promesa **`obtenerTodosLosRegistros().then((registros) => ...)`** en app.js (L115-L127). Esa función consulta `store.getAll()` en IndexedDB (db-helper.js L43-L54) y reconstruye los `<li>` en el DOM.

## **Prueba 2: Sincronización en Lote (`Promise.all`)**

**Nota importante para la defensa:** En la versión final con Background Sync, la función original se dividió en dos equivalentes con exactamente la misma lógica de `Promise.all`: `sincronizarPendientesSW()` en sw.js (L69-L101) (la que corre en Chrome) y sincronizarPendientesFallback() en app.js (L55-L90) (fallback para navegadores sin SyncManager).

* **Explicación paso a paso:**  
  1. `obtenerTodosLosRegistros()` trae el arreglo completo de objetos de IndexedDB.  
  2. `.filter((item) => item.estado === 'pendiente')` aísla únicamente los reportes no sincronizados (app.js L60 / sw.js L74). Si está vacío, retorna temprano.  
  3. **Transformación con `.map()`:** `pendientes.map((item) => fetch(...).then(...))` (app.js L68-L79 / sw.js L81-L96) convierte cada objeto pendiente en una **promesa compuesta** que hace el `POST` HTTP, valida `respuesta.ok` y encadena `actualizarEstadoRegistro(item.id, 'sincronizado')`. El resultado es `promesasDeEnvio` (un arreglo de Promesas en vuelo concurrente).  
  4. **Por qué `Promise.all(promesasDeEnvio)`:**  
     * Permite lanzar todos los envíos **en paralelo** (no uno tras otro bloqueándose) y consolida todo el lote en una **única promesa**.  
     * Garantiza que `renderizarColaOutbox()` (en fallback) o `notificarClientesActualizacion()` \+ `event.waitUntil()` (en SW) **no se ejecuten ni den por terminada la sincronización hasta que TODOS los reportes hayan sido enviados y actualizados en IndexedDB**.  
     * Además, su comportamiento *fail-fast* asegura que si alguno falla, la promesa rechaza y dispara el manejo de errores/reintento.

## **Prueba 3: Inspección de Transacción Doble (`get` \+ `put`)**

En `actualizarEstadoRegistro` (db-helper.js L70-L97):

* **Por qué `store.get(id)` (L77) y `store.put(registro)` (L89) pueden ejecutarse en la misma transacción `'readwrite'`:**  
  1. El modo `'readwrite'` otorga permisos tanto de **lectura como de escritura** sobre el Object Store, bloqueándolo de forma segura para operaciones atómicas (leer-modificar-escribir).  
  2. En IndexedDB, una transacción permanece activa mientras tenga peticiones pendientes y durante la ejecución síncrona de sus callbacks `onsuccess`. Como `store.put(registro)` se encola **dentro de `reqGet.onsuccess` sin operaciones asíncronas externas intermedias** (como un `fetch` o `setTimeout`), la transacción no hace auto-commit prematuro y ambas operaciones forman una **unidad atómica** que culmina en `tx.oncomplete` (L93).  
* **Qué pasaría si cambiáramos el modo a `'readonly'`:**  
  * `store.get(id)` funcionaría sin problema, pero en cuanto `reqGet.onsuccess` intente ejecutar `store.put(registro)`, IndexedDB lanzará inmediatamente una excepción **`ReadOnlyError` (`DOMException`)**, abortando la transacción y rechazando la promesa sin modificar el registro.

## **Prueba 4: Diagnóstico de Despliegue en Subdirectorio**

* **Dónde mostrar el Scope:** DevTools → **Application → Service Workers** → campo **Scope**, que en GitHub Pages mostrará: `https://jafetvu.github.io/pwa-outbox-practica/`  
* **Qué ocurre si cambiamos `register('./sw.js')` (app.js L151) por `register('/sw.js')`:**  
  * La barra inicial `/` resuelve respecto a la **raíz del origen (dominio)**, ignorando el subdirectorio del repositorio.  
  * **URL exacta que intentaría descargar el navegador:** `https://jafetvu.github.io/sw.js` (en lugar de `https://jafetvu.github.io/pwa-outbox-practica/sw.js`).  
  * **Por qué rompe el funcionamiento offline:** Como el sitio de proyecto vive en el subdirectorio `/pwa-outbox-practica/`, en la raíz del dominio esa ruta devuelve **HTTP 404 Not Found**. El registro del Service Worker falla por completo (`TypeError` / error de descarga de script), por lo que nunca se ejecuta `install`, nunca se precachea el AppShell (`static-outbox-v3`), no se interceptan eventos `fetch` y al quedarte sin red el navegador muestra la pantalla de error sin conexión.

---

# **4\. Defensa en Vivo del Despliegue con Background Sync (Bloque 2\)**

## **Escenario 1: Prueba de la Pestaña Cerrada en Vivo**

* **Secuencia en vivo:**  
  1. Abre tu URL de GitHub Pages → DevTools → activa **Offline**.  
  2. Envía un reporte desde el formulario.  
  3. Ve a **Application → Background Services → Background Sync** (activa *Start recording* si quieres ver el log de eventos) y verifica que se registró la etiqueta **`sync-reportes`** (disparada desde app.js L44).  
  4. **Cierra por completo la pestaña** de la PWA.  
  5. Reconecta la red (desactiva Offline / reconecta Wi-Fi). Espera unos segundos a que el navegador despierte el Service Worker en segundo plano.  
  6. Vuelve a abrir tu URL de GitHub Pages: el reporte ya aparecerá con estado **`sincronizado`** (y con `fechaSincronizacion` en IndexedDB).  
* **Qué función ejecutó el envío con la pestaña cerrada:**  
  * El navegador despertó el Service Worker independiente de la pestaña y disparó el listener **`self.addEventListener('sync', ...)`** (sw.js L103-L116).  
  * Al coincidir `event.tag === 'sync-reportes'`, llamó a **`sincronizarPendientesSW()`** (sw.js L69-L101) dentro de **`event.waitUntil(...)`**, lo que mantuvo vivo el hilo del Service Worker hasta que el `POST` y la actualización en IndexedDB terminaron.

## **Escenario 2: Prevención de Peticiones Duplicadas (*Race Condition*)**

* **Línea exacta en `app.js`:** app.js (L108):

```
if (!('SyncManager' in window)) {
    sincronizarPendientesFallback();
}
```

* **Qué problema ocurriría en Chrome si borramos ese `if`:**  
  * Chrome **sí soporta `SyncManager`**. Al volver la conexión con la pestaña abierta, ocurrirían **dos disparos casi simultáneos**:  
    1. El hilo principal (`app.js`) recibe el evento `window` `'online'` y ejecuta `sincronizarPendientesFallback()`.  
    2. El Service Worker (`sw.js`) recibe el evento `'sync'` y ejecuta `sincronizarPendientesSW()`.  
  * **Condición de carrera (*Race Condition*):** Ambos consultan IndexedDB al mismo tiempo, antes de que ninguno haya completado el `POST` y cambiado el estado a `'sincronizado'`. Los dos encuentran los mismos registros como `'pendiente'` y envían **peticiones `POST` duplicadas** al servidor (generando registros repetidos en backend y sobreescrituras concurrentes en IndexedDB). Ese `if` asegura que el fallback solo corra en navegadores sin Background Sync (como Safari/iOS).

## **Escenario 3: Aislamiento de Hilos (`postMessage`)**

* **Por qué no se puede llamar a `renderizarColaOutbox()` desde `sw.js`:**  
  * Un Service Worker se ejecuta en un **hilo de trabajo aislado (`ServiceWorkerGlobalScope`)**, completamente separado del hilo principal donde vive la página (`window`).  
  * No tiene acceso al **DOM** (`document.getElementById('lista-outbox')` no existe ahí) ni al espacio de memoria/funciones de `app.js`. Además, pueden existir 0, 1 o múltiples pestañas abiertas simultáneamente.  
* **Las dos mitades del puente de comunicación:**  
  1. **Emisor en el Service Worker (sw.js L57-L67):**  
     `notificarClientesActualizacion()` (invocada al finalizar `Promise.all` en L99) localiza todas las pestañas abiertas con `self.clients.matchAll({ type: 'window', includeUncontrolled: true })` y envía a cada una:

```
cliente.postMessage({ tipo: 'OUTBOX_SINCRONIZADO', timestamp: Date.now() });
```

  2. **Receptor en la UI (app.js L1-L8):**  
     `navigator.serviceWorker.addEventListener('message', (event) => ...)` intercepta el mensaje, verifica `event.data.tipo === 'OUTBOX_SINCRONIZADO'` y ejecuta `renderizarColaOutbox()` en el hilo principal para repintar el DOM.

## **Escenario 4: Comportamiento del `throw error` en el Evento `sync`**

En sw.js (L107-L114):

```
event.waitUntil(
    sincronizarPendientesSW()
        .catch((error) => {
            console.error('[SW-Sync] Falla en sincronización; el navegador reintentará luego:', error);
            throw error;
        })
);
```

* **Si solo imprimimos con `console.error()` (sin `throw error`):** En JavaScript, un bloque `.catch()` que no relanza una excepción **absorbe el error y retorna una Promesa resuelta (`fulfilled`) con `undefined`**. `event.waitUntil()` recibe una promesa exitosa, por lo que el navegador asume que `'sync-reportes'` **terminó con éxito y elimina la etiqueta de la cola**, dejando los registros pendientes atrapados en IndexedDB sin volver a intentarlo.  
* **Con `throw error;`:** La promesa que recibe `event.waitUntil()` queda **rechazada (`rejected`)**. Eso le señala explícitamente al motor de Background Sync del navegador que la sincronización falló (por red inestable o caída del servidor) y que debe **mantener la etiqueta y programar reintentos automáticos** en segundo plano (generalmente con *exponential backoff*) hasta que tenga éxito o se agote el límite de intentos (`event.lastChance`).

