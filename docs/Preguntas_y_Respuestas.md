https://josenarvaez.notion.site/Tema-5-1-Persistencia-Estructurada-con-IndexedDB-y-Promisificaci-n-en-Vanilla-JS-41661020854e803a9ba4d3334f334b23 (8 puntos)

## Tema 5.1: Cuestionario de Preparación Autónoma (sección 8)

### 1. Diferencia entre `req.onsuccess` y `tx.oncomplete` en `guardarRegistro`

`request.onsuccess` (db-helper.js L58) solo indica que la petición `store.add(datos)` fue aceptada dentro de la transacción y que ya existe la clave generada, que se guarda en `idGenerado`. En ese momento la transacción sigue abierta y todavía puede abortarse por cuota excedida, un error posterior o un fallo de escritura.

`tx.oncomplete` (L69) se dispara cuando la transacción completa hizo commit. Por eso `resolve(idGenerado)` se ejecuta ahí: si se resolviera en `request.onsuccess`, la UI podría recibir un id de un registro que luego se revierte.

En este proyecto, `obtenerTodosLosRegistros` y `actualizarEstadoRegistro` siguen el mismo criterio y resuelven en `tx.oncomplete`.

### 2. Error de esquema al agregar `'logs_errores'` sin cambiar `DB_VERSION`

`onupgradeneeded` (db-helper.js L20-L28) solo se ejecuta si la BD no existe o si `DB_VERSION` es mayor que la versión ya guardada en el navegador. Como `pwa-outbox-db` ya está en versión 1 y se sigue abriendo con `DB_VERSION = 1`, ese evento no se dispara, el flujo va directo a `request.onsuccess` y el object store `'logs_errores'` no se crea.

Al intentar `db.transaction(['logs_errores'], ...)`, IndexedDB lanza un `NotFoundError`, porque ese almacén no existe en el esquema persistido. La corrección es subir `DB_VERSION` a `2` y crear el store dentro de `onupgradeneeded`, con la misma guarda `objectStoreNames.contains(...)` que ya se usa para `transacciones_pendientes`. Además, `createObjectStore` solo puede llamarse dentro de `onupgradeneeded`; fuera de ahí lanza `InvalidStateError`.

### 3. Qué ocurre si se elimina el `return` antes de `new Promise(...)` en `guardarRegistro`

El `.then((db) => ...)` de `abrirDB()` (db-helper.js L50-L51) debe devolver la promesa interna para que la cadena la espere. Sin el `return`, el callback devuelve `undefined`:

* `guardarRegistro()` se resuelve de inmediato con `undefined`, justo al abrir la BD, sin esperar el `add` ni el `oncomplete`.
* Quien llame a `guardarRegistro().then((id) => ...)` recibe `undefined` en lugar del id.
* En `procesarEnvioReporte` (app.js), `registrarBackgroundSync()` y `renderizarColaOutbox()` podrían ejecutarse antes de que el registro exista en disco, y la lista se pintaría sin él.
* Los `reject(...)` de `tx.onerror` y `tx.onabort` ya no se propagan al `.catch` externo y terminan como *Unhandled Promise Rejection*.

### 4. Instrucción para cargar `db-helper.js` dentro de `sw.js`

`importScripts()`. Está en sw.js L3:

```js
importScripts('./db-helper.js');
```

Es una función síncrona de `WorkerGlobalScope` que descarga y evalúa el script en el alcance global del Service Worker, de modo que `obtenerTodosLosRegistros` y `actualizarEstadoRegistro` quedan disponibles sin DOM ni etiquetas `<script>`. La ruta es relativa para no romper el despliegue en el subdirectorio de GitHub Pages.

---

https://josenarvaez.notion.site/Tema-5-2-Patr-n-Outbox-CRUD-Offline-con-IndexedDB-y-Despliegue-en-GitHub-Pages-41661020854e80fca65fdce57b792fc2 (6 puntos)

## Tema 5.2: Banco de Pruebas en Vivo para la Defensa Oral (sección 6)

URL esperada del despliegue, según el remote del repositorio: `https://alexreyes03.github.io/pwa-offline-outbox/`. Hay que confirmar que GitHub Pages esté habilitado en la rama `main`.

### 1. Prueba de supervivencia offline total

**Acciones (25 s):** con la app ya visitada una vez en línea (para que el Service Worker esté instalado), activar **Offline** en DevTools, enviar dos reportes (quedan como `pendiente`), cerrar la pestaña, abrir una nueva en modo Offline con la misma URL y mostrar los dos registros en `#lista-outbox` y en **Application > IndexedDB > `pwa-outbox-db` > `transacciones_pendientes`**.

**Explicación (35 s):**

* La página carga sin red porque `sw.js` precacheó el App Shell en el evento `install` (sw.js L20-L31) y lo sirve desde caché en el handler `fetch` (L53-L80).
* La promesa que rescata los registros es `obtenerTodosLosRegistros().then(...)` dentro de `renderizarColaOutbox()` (app.js L157-L226), que se invoca en `DOMContentLoaded` (app.js L316). Esa función ejecuta `store.getAll()` (db-helper.js L107), resuelve en `tx.oncomplete` y el `.then` reconstruye los `<li>` con `createElement` y `textContent`.

### 2. Prueba de sincronización en lote (`Promise.all`)

En este proyecto la función `sincronizarPendientes()` del enunciado quedó dividida en dos con la misma lógica: `sincronizarPendientesSW()` (sw.js L107-L144) y `sincronizarPendientesFallback()` (app.js L232-L261).

1. `obtenerTodosLosRegistros()` devuelve el arreglo de objetos de IndexedDB.
2. `.filter((reg) => reg.estado === 'pendiente')` deja solo los no sincronizados (sw.js L109, app.js L235). Si no hay ninguno, retorna `Promise.resolve()`.
3. `.map()` convierte cada objeto pendiente en una promesa compuesta: `fetch` POST, validación de `response.ok` y `actualizarEstadoRegistro(reg.id, 'sincronizado')`. El resultado es un arreglo de promesas HTTP en vuelo.
4. `Promise.all(promesas)` lanza los envíos en paralelo y los consolida en una sola promesa. Así el render (fallback) o `notificarClientesActualizacion()` (SW) esperan a que todo el lote termine y se actualice en IndexedDB. Además es *fail-fast*: si una falla, la promesa rechaza y se activa el manejo de errores o el reintento.

### 3. Inspección de transacción doble (`get` + `put`)

En `actualizarEstadoRegistro` (db-helper.js L200-L262), `store.get(id)` (L207) y `store.put(registro)` (L224) caben en la misma transacción `'readwrite'` (L205) porque ese modo permite leer y escribir. Una transacción IndexedDB permanece activa mientras tenga peticiones pendientes y durante la ejecución síncrona de sus callbacks. El `put` se encola dentro de `getRequest.onsuccess`, sin `fetch` ni `setTimeout` en medio, así que la transacción no se auto-confirma antes de tiempo. Ambas operaciones forman una unidad atómica que termina en `tx.oncomplete` (L240). Si el id no existe, el código rechaza y llama `tx.abort()`, sin dejar escrituras parciales.

Con `'readonly'`, `store.get(id)` funcionaría, pero `store.put(registro)` lanzaría `ReadOnlyError`. La transacción se abortaría y el estado no cambiaría.

### 4. Diagnóstico de despliegue en subdirectorio

El **Scope** se muestra en DevTools > **Application > Service Workers** y debe ser `https://alexreyes03.github.io/pwa-offline-outbox/`.

Si `register('./sw.js')` (app.js L305) se cambiara por `register('/sw.js')`, la barra inicial resolvería contra la raíz del origen y el navegador intentaría descargar `https://alexreyes03.github.io/sw.js`, en lugar de `https://alexreyes03.github.io/pwa-offline-outbox/sw.js`. Esa ruta responde 404, el registro falla, nunca corre `install`, no se precachea el shell (`static-outbox-v2`) y sin red el navegador muestra su pantalla de error de conexión.

---

https://josenarvaez.notion.site/Tema-5-3-Background-Sync-API-Comunicaci-n-postMessage-y-Degradaci-n-Elegante-41661020854e8006a6b1ff59ae1aac3a (5 puntos)

## Tema 5.3: Banco de Pruebas en Vivo para la Defensa Oral (sección 5)

### 1. Prueba de la pestaña cerrada en vivo

**Secuencia:** abrir la URL de GitHub Pages, activar **Offline**, enviar un reporte y verificar en **Application > Background Services > Background Sync** (con *Record* activo) que se registró `sync-reportes`. Esa etiqueta se registra en `registrarBackgroundSync()` (app.js L94). Cerrar la pestaña, reconectar la red, esperar unos segundos y volver a abrir la URL: el reporte aparece como `sincronizado`, con `fechaSincronizacion`.

**Función que ejecutó el envío con la página cerrada:** el navegador despertó el Service Worker y disparó `self.addEventListener('sync', ...)` (sw.js L146-L155). Como `event.tag === SYNC_TAG`, llamó a `sincronizarPendientesSW()` (sw.js L107-L144) dentro de `event.waitUntil(...)`, lo que mantiene vivo el hilo del SW hasta que terminan los `POST` y las actualizaciones en IndexedDB.

### 2. Prevención de peticiones duplicadas (*race condition*)

La condición está en el listener `online` de app.js (L356-L361), apoyada en `soportaBackgroundSync()` (L79-L81):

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

La detección es por capacidades y no por `userAgent`, porque ese encabezado puede alterarse. La función revisa también `'serviceWorker' in navigator`, porque sin Service Worker no habría quien atienda el evento `sync`. La misma función se usa en `registrarBackgroundSync()` y en el arranque (L321), para que las tres decisiones sean siempre consistentes.

Si se borrara el `if`, en Chrome (que sí soporta `SyncManager`) al volver la red con la pestaña abierta se dispararían a la vez `sincronizarPendientesFallback()` desde `app.js` y `sincronizarPendientesSW()` desde el evento `sync` del SW. Ambos leerían IndexedDB antes de que alguno marque `'sincronizado'`, encontrarían los mismos registros `'pendiente'` y enviarían `POST` duplicados al servidor.

### 3. Aislamiento de hilos (`postMessage`)

No se puede llamar a `renderizarColaOutbox()` desde `sincronizarPendientesSW()` porque el Service Worker corre en `ServiceWorkerGlobalScope`, un hilo aparte sin `window` ni `document`, y no comparte memoria con las funciones de `app.js`. Además puede haber cero, una o varias pestañas abiertas.

Las dos mitades del puente:

1. **Emisor en sw.js (L86-L101):** `notificarClientesActualizacion()`, que se encadena tras `Promise.all` (L140). Localiza las pestañas con `self.clients.matchAll({ type: 'window', includeUncontrolled: true })` y envía a cada una `client.postMessage({ tipo: 'OUTBOX_SINCRONIZADO', timestamp: Date.now() })`.
2. **Receptor en app.js (L367-L373):** `navigator.serviceWorker.addEventListener('message', ...)` verifica `event.data.tipo === 'OUTBOX_SINCRONIZADO'` y ejecuta `renderizarColaOutbox()` en el hilo principal.

### 4. Comportamiento de `throw error` en el evento `sync`

En sw.js (L146-L155), el `.catch()` imprime el error con `console.error` y lo relanza con `throw error`.

* **Sin `throw`:** el `.catch()` absorbe el error y devuelve una promesa cumplida con `undefined`. `event.waitUntil()` la interpreta como éxito, el navegador da por terminada la etiqueta `sync-reportes` y la elimina de la cola. Los registros siguen `pendiente` en IndexedDB y no hay nuevo intento automático.
* **Con `throw`:** la promesa que recibe `event.waitUntil()` queda rechazada. El motor de Background Sync entiende que falló (red inestable o servidor caído), conserva la etiqueta y reprograma reintentos con *backoff* hasta que tenga éxito o se agote el límite (`event.lastChance`).
