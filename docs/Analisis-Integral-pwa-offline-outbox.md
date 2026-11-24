# Análisis Integral del Proyecto PWA Outbox (Registro de Incidencias en Campo)

# 1. Estructura y Arquitectura del Proyecto

Esta aplicación implementa el patrón **Outbox (Bandeja de Salida)** sobre una **Progressive Web App (PWA)** escrita en JavaScript vanilla, con enfoque *Offline-First* y sincronización en segundo plano (*Background Sync*) con degradación elegante hacia un fallback en el hilo principal.

| Archivo | Rol en la arquitectura | Responsabilidad principal |
| :---- | :---- | :---- |
| `index.html` | **AppShell / Vista** | Estructura del formulario `#form-incidencia` (campos `#titulo` y `#descripcion`), badge de red `#badge-red`, mensaje de estado `#estado-envio`, botón `#btn-purgar` y lista `#lista-outbox`. Carga `db-helper.js` antes que `app.js` al final del `body`. |
| `styles.css` | **Presentación** | Estilos del encabezado, tarjetas, badges de red y píldoras de estado (`status-pill--pendiente` / `status-pill--sincronizado`). |
| `manifest.json` | **Metadatos PWA** | Identidad instalable con rutas relativas: `"start_url": "./index.html"`, `"scope": "./"`, `display: standalone`, iconos de 192 y 512 px. |
| `icons/` | **Recursos PWA** | `icon-192.png` e `icon-512.png`, referenciados por el manifest y precacheados por el Service Worker. |
| `db-helper.js` | **Capa de persistencia** | Mini-wrapper basado en **Promesas** sobre **IndexedDB** (`pwa-outbox-db`, versión 1, object store `transacciones_pendientes`, `keyPath: 'id'` con `autoIncrement`). Expone `guardarRegistro`, `obtenerTodosLosRegistros`, `actualizarEstadoRegistro` y `eliminarRegistro`. Se comparte entre la UI (`<script>`) y el Service Worker (`importScripts`). |
| `app.js` | **Hilo principal (UI)** | Registra `./sw.js`, pinta la bandeja al cargar, intercepta el formulario, decide entre envío en línea u offline, registra el tag `sync-reportes`, implementa el fallback del evento `online` para navegadores sin `SyncManager`, purga registros sincronizados y escucha mensajes `postMessage` del SW. |
| `sw.js` | **Hilo de fondo (Service Worker)** | Precachea el AppShell (`static-outbox-v2`), responde peticiones `GET` del mismo origen con estrategia cache-first y fallback a `index.html`, ejecuta la sincronización del evento `sync` y avisa a las pestañas abiertas mediante `postMessage`. |

## Flujo de funcionamiento completo

1. **Arranque:** en `DOMContentLoaded` (app.js L314) se actualiza el badge de red, se ejecuta `renderizarColaOutbox()` (L316) para hidratar la interfaz desde IndexedDB y se llama a `registrarServiceWorker()`, que hace `register('./sw.js')` (L305). Si el navegador no soporta Background Sync y hay red, también se barren los pendientes con `sincronizarPendientesFallback()` (L321).
2. **Envío online:** `procesarEnvioReporte()` (L106-L151) hace `POST` a JSONPlaceholder mediante `enviarIncidenciaAPI()`. Si la respuesta es exitosa guarda el registro con `estado: 'sincronizado'` y `fechaSincronizacion`, y re-renderiza la lista.
3. **Envío offline o con falla del servidor:** si `fetch` falla o la respuesta no es `ok`, se ejecuta el segundo callback del `.then()`: guarda el registro con `estado: 'pendiente'`, llama a `registrarBackgroundSync()` (L87-L99), que registra la etiqueta `sync-reportes` si el navegador soporta `SyncManager`, y muestra el feedback correspondiente.
4. **Reconexión:**
   * **Con Background Sync (Chrome/Edge):** el navegador dispara el evento `sync` en `sw.js` (L146), incluso con la pestaña cerrada. Se ejecuta `sincronizarPendientesSW()` (L107-L144), se actualiza IndexedDB a `'sincronizado'` y se notifica a las pestañas abiertas con `postMessage`.
   * **Sin Background Sync (por ejemplo Safari/iOS):** el evento `online` de `window` (app.js L356) valida `!soportaBackgroundSync()` (detección por capacidades: `'serviceWorker' in navigator && 'SyncManager' in window`, nunca por `userAgent`) y ejecuta `sincronizarPendientesFallback()` (L232-L261). Como `online` no se dispara si la página ya carga con red, el arranque (L321) también ejecuta el fallback cuando no hay Background Sync y `navigator.onLine` es verdadero.

## Diferencias relevantes frente a otras implementaciones de la misma práctica

* La caché del shell se llama `static-outbox-v2`.
* El Service Worker no tiene una estrategia `networkFirst` para JSONPlaceholder. Esa API es de otro origen y el `POST` no es `GET`, por lo que el handler `fetch` (sw.js L53-L80) ignora esas peticiones por completo y el envío siempre va directo a la red.
* El listener de mensajes del SW está al final de `app.js` (L367-L373), no al inicio.

---

# 2. Respuestas del Análisis del Mini-Wrapper (`db-helper.js`)

## 1. Diferencia entre `request.onsuccess` y `tx.oncomplete` en `guardarRegistro`

En `guardarRegistro` (db-helper.js L49-L92):

* **`request.onsuccess` (L58):** solo indica que la petición individual `store.add(datos)` fue aceptada dentro de la transacción y que ya existe la clave primaria generada (`idGenerado = event.target.result`). **No garantiza durabilidad**, porque la transacción sigue abierta y todavía podría abortarse (cuota excedida, error posterior, fallo de escritura).
* **`tx.oncomplete` (L69):** se dispara únicamente cuando **la transacción completa hizo commit**. Por eso `idGenerado` se captura en `request.onsuccess`, pero `resolve(idGenerado)` se ejecuta hasta `tx.oncomplete`: así no se reporta un guardado exitoso que luego se revierta.

El mismo criterio se aplica en `obtenerTodosLosRegistros` (resuelve en `tx.oncomplete`, no en `request.onsuccess` del `getAll`) y en `actualizarEstadoRegistro`.

## 2. Error de esquema al agregar `'logs_errores'` sin subir `DB_VERSION`

En `abrirDB` (db-helper.js L11-L42), el evento `request.onupgradeneeded` (L20-L28) solo se dispara si la base no existe o si `DB_VERSION` es estrictamente mayor que la versión ya almacenada en el navegador.

* **Qué ocurre al recargar:** la BD ya existe en versión `1` y se sigue pasando `DB_VERSION = 1`, así que `onupgradeneeded` **no se ejecuta** y el flujo salta a `request.onsuccess`. El object store `'logs_errores'` **no se crea**.
* **Consecuencia:** cualquier `db.transaction(['logs_errores'], ...)` lanza un **`NotFoundError` (`DOMException`)**, porque el almacén no existe en el esquema persistido.
* **Solución:** subir `DB_VERSION` a `2` y crear el nuevo store dentro de `onupgradeneeded` con la misma guarda `objectStoreNames.contains(...)` que ya usa el código para `transacciones_pendientes`.

## 3. Flujo de promesas anidadas si se elimina el `return` antes de `new Promise(...)`

En `guardarRegistro` (db-helper.js L50-L51) el callback de `abrirDB().then(function (db) { return new Promise(...) })` depende de ese `return`.

* Sin él, el callback devuelve `undefined` de forma implícita.
* **Consecuencias:**
  1. **Se rompe el encadenamiento asíncrono:** `guardarRegistro()` se resuelve casi al instante con `undefined`, justo al abrir la BD, **sin esperar** a `store.add()` ni a `tx.oncomplete`.
  2. **Pérdida del valor resuelto:** quien haga `guardarRegistro().then((id) => ...)` recibe `undefined` en lugar de `idGenerado`.
  3. **Condición de carrera en la UI:** en `procesarEnvioReporte` (app.js L106-L151), `registrarBackgroundSync()` y `renderizarColaOutbox()` podrían ejecutarse antes de que el registro exista físicamente en IndexedDB, por lo que la lista se pintaría sin el registro nuevo.
  4. **Errores no capturados:** los `reject(...)` de `tx.onerror` o `tx.onabort` ya no se propagarían a la cadena externa, y terminarían como *Unhandled Promise Rejection* en lugar de llegar al `.catch` de `procesarEnvioReporte`.

## 4. Importación de código en Service Workers clásicos

La instrucción nativa es **`importScripts()`**, usada en sw.js (L3):

```js
importScripts('./db-helper.js');
```

Es una función síncrona exclusiva de `WorkerGlobalScope` que descarga y evalúa uno o más scripts en el alcance global del Service Worker. Así `sw.js` reutiliza `obtenerTodosLosRegistros` y `actualizarEstadoRegistro` sin depender del DOM ni de etiquetas `<script>`.

---

# 3. Guion para las Pruebas de 60 Segundos (Bloque 1, GitHub Pages)

**Despliegue esperado (según el remote `https://github.com/AlexReyes03/pwa-offline-outbox.git`):** `https://alexreyes03.github.io/pwa-offline-outbox/`. Es la URL que corresponde al repositorio; hay que confirmar que GitHub Pages esté habilitado en la rama `main`.

## Prueba 1: Supervivencia offline total

* **Acciones en vivo (25 s):**
  1. Abre la URL de GitHub Pages con conexión, al menos una vez, para que el Service Worker se instale y precachee el shell.
  2. DevTools > **Application > Service Workers** (o **Network**) y marca **Offline**.
  3. Envía 2 reportes desde el formulario. Aparecerán como `pendiente`.
  4. Cierra por completo la pestaña, abre una nueva con DevTools en modo **Offline** y vuelve a abrir la URL.
  5. Muestra los 2 registros en `#lista-outbox` y luego en **Application > IndexedDB > `pwa-outbox-db` > `transacciones_pendientes`**.
* **Explicación técnica (35 s):**
  * La página carga sin red porque `sw.js` precacheó el AppShell en el evento `install` (sw.js L20-L31) y lo sirve desde caché en el handler `fetch` (L53-L80), con fallback a `./index.html` en navegaciones.
  * **Qué promesa rescató los registros al iniciar:** `renderizarColaOutbox()` se invoca en `DOMContentLoaded` (app.js L316) y retorna la promesa **`obtenerTodosLosRegistros().then((registros) => ...)`** (L157-L226). Esa función ejecuta `store.getAll()` (db-helper.js L107), resuelve en `tx.oncomplete` y el `.then` reconstruye los `<li>` con `createElement` y `textContent`.

## Prueba 2: Sincronización en lote (`Promise.all`)

**Nota para la defensa:** la lógica de lote existe en dos equivalentes con el mismo patrón `filter` > `map` > `Promise.all`: `sincronizarPendientesSW()` en sw.js (L107-L144), que corre en Chrome/Edge con Background Sync, y `sincronizarPendientesFallback()` en app.js (L232-L261), para navegadores sin `SyncManager`.

* **Explicación paso a paso:**
  1. `obtenerTodosLosRegistros()` trae el arreglo completo de objetos de IndexedDB.
  2. `.filter((reg) => reg.estado === 'pendiente')` aísla solo los reportes no sincronizados (sw.js L109, app.js L235). Si no hay ninguno, retorna temprano con `Promise.resolve()`.
  3. **Transformación con `.map()`:** cada pendiente se convierte en una promesa compuesta que hace el `POST`, valida `response.ok` y encadena `actualizarEstadoRegistro(reg.id, 'sincronizado')`. El resultado es un arreglo de promesas en vuelo.
  4. **Por qué `Promise.all(promesas)`:**
     * Lanza los envíos **en paralelo** y consolida todo el lote en **una sola promesa**.
     * Garantiza que `notificarClientesActualizacion()` (en el SW) o `renderizarColaOutbox()` (en el fallback) **no se ejecuten hasta que todos los reportes se hayan enviado y actualizado** en IndexedDB.
     * Es *fail-fast*: si una promesa rechaza, `Promise.all` rechaza de inmediato, lo que dispara el manejo de errores y, en el SW, el reintento del navegador.

## Prueba 3: Inspección de transacción doble (`get` + `put`)

En `actualizarEstadoRegistro` (db-helper.js L200-L262):

* **Por qué `store.get(id)` (L207) y `store.put(registro)` (L224) pueden ir en la misma transacción `'readwrite'` (L205):**
  1. El modo `'readwrite'` permite lectura y escritura sobre el object store, lo que hace posible el patrón leer-modificar-escribir.
  2. Una transacción IndexedDB permanece activa mientras tenga peticiones pendientes y durante la ejecución síncrona de sus callbacks. El `put` se encola **dentro de `getRequest.onsuccess`**, sin `fetch`, `setTimeout` ni otra operación asíncrona externa en medio, por lo que la transacción no se auto-confirma antes de tiempo. Ambas operaciones forman una unidad atómica que termina en `tx.oncomplete` (L240).
  3. Si el `id` no existe, el código rechaza la promesa y llama `tx.abort()`, de modo que no queda ninguna escritura parcial.
* **Qué pasaría con `'readonly'`:** `store.get(id)` funcionaría, pero al ejecutar `store.put(registro)` IndexedDB lanzaría **`ReadOnlyError` (`DOMException`)**. La transacción se abortaría y la promesa se rechazaría sin modificar el registro.

## Prueba 4: Diagnóstico de despliegue en subdirectorio

* **Dónde mostrar el Scope:** DevTools > **Application > Service Workers** > campo **Scope**, que en GitHub Pages mostrará `https://alexreyes03.github.io/pwa-offline-outbox/`.
* **Qué ocurre si `register('./sw.js')` (app.js L305) se cambia por `register('/sw.js')`:**
  * La barra inicial `/` resuelve contra la **raíz del origen**, ignorando el subdirectorio del repositorio.
  * **URL exacta que intentaría descargar el navegador:** `https://alexreyes03.github.io/sw.js`, en lugar de `https://alexreyes03.github.io/pwa-offline-outbox/sw.js`.
  * **Por qué rompe el modo offline:** en la raíz del dominio esa ruta responde **HTTP 404**. El registro del Service Worker falla, nunca se ejecuta `install`, no se precachea el shell (`static-outbox-v2`), no se interceptan eventos `fetch` y, sin red, el navegador muestra su pantalla de error de conexión.

---

# 4. Defensa en Vivo del Despliegue con Background Sync (Bloque 2)

## Escenario 1: Prueba de la pestaña cerrada

* **Secuencia en vivo:**
  1. Abre la URL de GitHub Pages > DevTools > activa **Offline**.
  2. Envía un reporte desde el formulario.
  3. Ve a **Application > Background Services > Background Sync** (activa *Start recording* si quieres ver el log) y verifica que se registró la etiqueta **`sync-reportes`**, disparada desde `registrarBackgroundSync()` (app.js L94).
  4. **Cierra por completo la pestaña** de la PWA.
  5. Reconecta la red (desactiva Offline o reconecta el Wi-Fi) y espera unos segundos a que el navegador despierte el Service Worker.
  6. Vuelve a abrir la URL: el reporte aparecerá con estado **`sincronizado`** y con `fechaSincronizacion` en IndexedDB.
* **Qué función ejecutó el envío con la pestaña cerrada:**
  * El navegador despertó el Service Worker de forma independiente de la pestaña y disparó el listener **`self.addEventListener('sync', ...)`** (sw.js L146-L155).
  * Al coincidir `event.tag === SYNC_TAG`, llamó a **`sincronizarPendientesSW()`** (sw.js L107-L144) dentro de **`event.waitUntil(...)`**, lo que mantiene vivo el hilo del SW hasta que los `POST` y las actualizaciones en IndexedDB terminan.

## Escenario 2: Prevención de peticiones duplicadas (*race condition*)

* **Línea exacta en `app.js`:** el `if` del listener `online` (L356-L361), apoyado en `soportaBackgroundSync()` (L79-L81), que detecta por capacidades y no por `userAgent`, porque ese encabezado puede alterarse:

```js
function soportaBackgroundSync() {
  return 'serviceWorker' in navigator && 'SyncManager' in window;
}

window.addEventListener('online', function () {
  actualizarIndicadorRed();
  if (!soportaBackgroundSync()) {
    sincronizarPendientesFallback();
  }
});
```

* **Qué ocurriría en Chrome si se elimina ese `if`:**
  * Chrome **sí soporta `SyncManager`**. Al volver la conexión con la pestaña abierta habría **dos disparos casi simultáneos**:
    1. El hilo principal recibe `online` y ejecuta `sincronizarPendientesFallback()`.
    2. El Service Worker recibe `sync` y ejecuta `sincronizarPendientesSW()`.
  * **Condición de carrera:** ambos leen IndexedDB antes de que alguno termine su `POST` y cambie el estado a `'sincronizado'`. Los dos encuentran los mismos registros como `'pendiente'` y envían **peticiones `POST` duplicadas** al servidor. La guarda restringe el fallback a navegadores sin Background Sync.

## Escenario 3: Aislamiento de hilos (`postMessage`)

* **Por qué no se puede llamar a `renderizarColaOutbox()` desde `sw.js`:**
  * El Service Worker corre en un **hilo de trabajo aislado (`ServiceWorkerGlobalScope`)**, separado del hilo principal donde vive la página.
  * No tiene acceso al **DOM** (`document.getElementById('lista-outbox')` no existe ahí) ni a las funciones de `app.js`. Además, puede haber 0, 1 o varias pestañas abiertas a la vez.
* **Las dos mitades del puente de comunicación:**
  1. **Emisor en el SW (sw.js L86-L101):** `notificarClientesActualizacion()`, invocada al terminar `Promise.all` (L140), localiza todas las pestañas con `self.clients.matchAll({ type: 'window', includeUncontrolled: true })` y envía a cada una:

```js
client.postMessage({ tipo: 'OUTBOX_SINCRONIZADO', timestamp: Date.now() });
```

  2. **Receptor en la UI (app.js L367-L373):** `navigator.serviceWorker.addEventListener('message', ...)` verifica `event.data.tipo === 'OUTBOX_SINCRONIZADO'` y ejecuta `renderizarColaOutbox()` en el hilo principal para repintar el DOM.

## Escenario 4: Comportamiento del `throw error` en el evento `sync`

En sw.js (L146-L155):

```js
self.addEventListener('sync', function (event) {
  if (event.tag === SYNC_TAG) {
    event.waitUntil(
      sincronizarPendientesSW().catch(function (error) {
        console.error('[SW] Falla al sincronizar pendientes:', error);
        throw error;
      })
    );
  }
});
```

* **Si solo se imprime con `console.error()` (sin `throw error`):** un `.catch()` que no relanza absorbe el error y devuelve una promesa cumplida con `undefined`. `event.waitUntil()` recibe una promesa exitosa, el navegador asume que `'sync-reportes'` terminó bien y **elimina la etiqueta de la cola**. Los registros pendientes quedan atrapados en IndexedDB sin nuevo intento.
* **Con `throw error`:** la promesa de `event.waitUntil()` queda **rechazada**. Eso le indica al motor de Background Sync que la sincronización falló (red inestable o servidor caído), por lo que **conserva la etiqueta y programa reintentos** con *backoff* hasta que tenga éxito o se agote el límite (`event.lastChance`).

---

# 5. Observaciones adicionales para la defensa

* **`Promise.all` y reintentos parciales:** si un `POST` falla, los que ya terminaron quedan en `'sincronizado'` y el resto sigue su curso. En el reintento solo se reenvían los que aún están `'pendiente'`. Queda un riesgo residual de duplicado si un `POST` tuvo éxito en el servidor pero `actualizarEstadoRegistro` no alcanzó a confirmarse antes del siguiente intento.
* **UI desactualizada tras un lote fallido:** `notificarClientesActualizacion()` se invoca después de `Promise.all`, así que si el lote falla no se avisa a las pestañas, aunque algunos registros sí hayan cambiado de estado. La lista se corrige al recargar o en el siguiente `sync` exitoso.
* **Una conexión por operación:** cada función de `db-helper.js` abre su propia conexión con `abrirDB()` y la cierra en `oncomplete`, `onerror` o `onabort`. Es simple y evita bloqueos entre la página y el SW concurrentes, a costa de más aperturas.
* **Actualización del shell:** como el handler `fetch` es cache-first y `activate` solo borra cachés con nombre distinto de `CACHE_NAME`, cualquier cambio en los archivos precacheados requiere subir la versión (por ejemplo de `static-outbox-v2` a `static-outbox-v3`).
* **Iconos del manifest:** `purpose: "any maskable"` combinado en una sola entrada es una práctica desaconsejada. Si se quiere cumplir con la guía, conviene separar en dos entradas, una `any` y otra `maskable`.
