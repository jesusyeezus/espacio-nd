# De Espacio ND a una app Android instalable (.apk)

Esta guía te lleva de los archivos que descargaste hasta un .apk que puedes instalar en tu teléfono o tablet. Ninguno de los pasos requiere programar ni pagar nada.

**Lo que ya tienes:**
- `espacio-nd.html` — la app
- `manifest.json` — describe la app (nombre, ícono, colores) para que el navegador la reconozca como instalable
- `service-worker.js` — permite que funcione sin conexión y que reciba notificaciones
- `icon-192.png` y `icon-512.png` — íconos de la app

**Lo que vas a necesitar:** una cuenta gratuita de GitHub y unos 20-30 minutos.

---

## Parte 1 — Poner los archivos en internet (hosting)

Un .apk necesita apuntar a una dirección web real (con `https://`), no a archivos sueltos en tu computadora. GitHub Pages te da esa dirección gratis.

1. Entra a [github.com](https://github.com) y crea una cuenta si no tienes una (botón "Sign up").
2. Ya con sesión iniciada, haz clic en el botón **+** de arriba a la derecha → **New repository**.
3. Ponle un nombre, por ejemplo `espacio-nd` (público, no necesitas marcar ninguna otra opción). Clic en **Create repository**.
4. Dentro del repositorio recién creado, haz clic en **Add file → Upload files**.
5. Antes de subir el HTML, **renómbralo a `index.html`** en tu computadora (esto es importante: así el navegador lo carga automáticamente sin que tengas que escribir el nombre del archivo en la URL).
6. Arrastra los 5 archivos a la ventana de subida: `index.html`, `manifest.json`, `service-worker.js`, `icon-192.png`, `icon-512.png`. Todos deben quedar en la misma carpeta (la raíz del repositorio, no subcarpetas).
7. Baja hasta el final de la página y haz clic en **Commit changes**.
8. Ve a la pestaña **Settings** del repositorio → en el menú lateral, **Pages**.
9. En "Build and deployment", elige **Deploy from a branch**, rama `main`, carpeta `/ (root)` → **Save**.
10. Espera 1-2 minutos. GitHub te mostrará una URL parecida a:
    `https://tu-usuario.github.io/espacio-nd/`

Abre esa URL en tu navegador para confirmar que la app carga igual que aquí en Claude.

---

## Parte 2 — Confirmar que se puede instalar como app (PWA)

Antes de generar el .apk, vale la pena confirmar que el navegador ya reconoce tu app como instalable:

1. Abre la URL de GitHub Pages **desde tu teléfono**, en Chrome.
2. Deberías ver un aviso o poder ir al menú (⋮) → **"Instalar app"** o **"Añadir a pantalla de inicio"**.
3. Instálala. Ábrela desde el ícono en tu pantalla de inicio: debería abrir sin la barra de direcciones del navegador, como una app normal.

Si esto ya funciona, técnicamente **ya tienes una app instalable** — el .apk es un paso extra solo si quieres distribuirla como archivo instalable independiente (por ejemplo, para instalarla también en tu tablet sin repetir estos pasos, o para eventualmente subirla a Google Play).

---

## Parte 3 — Generar el .apk con PWABuilder

1. Entra a **[pwabuilder.com](https://www.pwabuilder.com)** desde tu computadora.
2. Pega la URL de tu GitHub Pages (`https://tu-usuario.github.io/espacio-nd/`) en el campo de búsqueda y presiona **Start**.
3. PWABuilder analiza tu manifest y tu service worker y te muestra un puntaje. Con los archivos que ya tienes debería salir en verde. Clic en **Package for stores** (o "Next").
4. Elige la plataforma **Android**.
5. En las opciones (puedes dejar la mayoría por defecto):
   - **Package ID**: algo único, por ejemplo `com.tunombre.espacionD`.
   - **App name**: Espacio ND.
   - **Signing key**: deja la opción por defecto (que PWABuilder genere y firme la clave por ti). Esto te da un .apk ya firmado, listo para instalar. *Guarda el archivo de la clave que te den — lo necesitarás si algún día quieres actualizar la app.*
6. Clic en **Generate**. Descarga el archivo .zip que te da.
7. Descomprímelo: dentro vas a encontrar un archivo `.apk` (a veces también un `.aab`, ese es solo necesario si vas a publicar en Google Play — para uso personal, el `.apk` es el que te interesa).

---

## Parte 4 — Instalar el .apk en tu teléfono o tablet

1. Pasa el archivo `.apk` a tu dispositivo (puedes enviártelo por correo, subirlo a Google Drive y descargarlo ahí, o conectar el teléfono por USB).
2. Al abrir el archivo `.apk` desde tu teléfono, Android probablemente te pida activar **"Instalar apps de orígenes desconocidos"** para la app que estás usando para abrirlo (Archivos, Gmail, Drive, etc.). Actívalo solo para esa app.
3. Toca **Instalar**. Listo — Espacio ND queda como una app normal en tu launcher, con su propio ícono.
4. Repite este mismo paso 4 en tu segundo dispositivo (tablet) usando el mismo .apk.

---

## Cosas importantes que debes saber

- **Sincronización:** dentro de Claude, tus tareas y medallas se guardan en tu cuenta y se sincronizan solas entre dispositivos. Una vez que la app vive fuera de Claude (como .apk), ya actualicé el código para que guarde los datos en el propio dispositivo automáticamente (en vez de perderlos), pero **cada instalación tiene su propia información** — el teléfono y la tablet no se sincronizan solos entre sí, porque ya no hay una cuenta de por medio. Si quieres sincronización real entre dispositivos fuera de Claude, se necesitaría un servidor propio (una tarea aparte, con más pasos e idealmente algo de mantenimiento).
- **Notificaciones:** una vez instalada como app real (no dentro de la vista incrustada de Claude), el permiso de notificaciones del sistema debería funcionar sin restricciones. Actívalo desde Ajustes dentro de la app la primera vez que la abras.
- **Actualizar la app más adelante:** si le pides a Claude más cambios y quieres actualizar tu .apk, repite la Parte 1 (sube los archivos nuevos a GitHub, reemplazando los anteriores) y la Parte 3 — pero en el paso de "Signing key" elige **"Use existing key"** y sube la misma clave que guardaste la primera vez. Si usas una clave distinta, Android lo tratará como una app diferente en vez de una actualización.

---

## Opcional — Quitar la barra de direcciones (verse 100% como app nativa)

Sin este paso, tu app funciona igual pero puede mostrar una delgada barra con la URL arriba. Si te molesta:

1. PWABuilder te da, junto con el .apk, un archivo `assetlinks.json`.
2. Súbelo a tu repositorio en GitHub dentro de una carpeta `.well-known/`, de forma que quede accesible en:
   `https://tu-usuario.github.io/espacio-nd/.well-known/assetlinks.json`
3. Vuelve a generar el .apk. La próxima vez que la abras, la barra debería desaparecer.

## Widgets en pantalla de inicio y pantalla de bloqueo

Esto merece una explicación honesta, porque hay buenas noticias y una limitación real.

**La buena noticia:** tu Pixel 9a, actualizado, ya soporta widgets en la pantalla de bloqueo (Google lo agregó de vuelta con Android 16 QPR2, algo que Android no tenía desde hace más de diez años). Deslizando desde el borde derecho del lock screen se abre un panel de widgets, igual que en el Pixel Tablet.

**La limitación real:** tanto los widgets de pantalla de inicio como los de pantalla de bloqueo, en Android, son un componente técnico específico llamado *App Widget* (`AppWidgetProvider`), que se programa en Kotlin/Java dentro de Android Studio y se compila como parte de una app nativa. Esto es distinto de una PWA empaquetada — envolver esta app web con PWABuilder (como en la Parte 3 de esta guía) **no genera automáticamente un widget real**, sin importar cuántos ajustes toquemos en el HTML o el manifest. No es una limitación de esta app en particular: es cómo funciona Android para *cualquier* app web, no solo la tuya.

### Lo que sí tienes disponible ahora mismo

Ya agregué **accesos directos (shortcuts)** a la app, que es la herramienta estándar más cercana dentro de lo que una PWA sí puede hacer:

- Mantén presionado el ícono de Espacio ND en tu pantalla de inicio (una vez instalada) y aparecerán 4 accesos: **Nueva tarea**, **Iniciar enfoque**, **Cómo me siento** y **Resumen del día**.
- Cada uno te lleva directo a esa acción, sin pasar por Inicio primero — tocar "Nueva tarea" abre el formulario de captura al instante.
- Puedes arrastrar cualquiera de esos accesos fuera del menú para dejarlo como su propio ícono suelto en la pantalla de inicio, si quieres uno solo siempre visible (por ejemplo, solo "Nueva tarea").

Esto no es un widget con datos en vivo (no vas a ver la lista de tareas sin abrir la app), pero sí te da acceso de un toque a las acciones que mencionaste que querías agilizar.

### Si de verdad quieres un widget nativo con datos en vivo

Es un proyecto aparte, más grande que lo que hemos construido hasta ahora. En términos generales implica:

1. Convertir la app de "PWA empaquetada" a una **app Android nativa o híbrida** (por ejemplo, con Capacitor, que sí permite mezclar el código web actual con plugins nativos).
2. Escribir el widget en Kotlin usando `AppWidgetProvider`, con su propio layout XML.
3. Compartir los datos entre el widget y la app: como esta app guarda todo en el propio dispositivo (o en tu cuenta de Claude dentro de Claude), el widget nativo necesitaría su propia forma de leer esos datos — normalmente a través de una base de datos local (SQLite/Room) que ambas partes compartan.
4. Compilar y firmar todo desde Android Studio.

Si quieres ir por ese camino, no es algo que yo pueda compilar por ti aquí (no tengo Android Studio ni SDK de Android disponibles en este entorno), pero si tienes o consigues a alguien con experiencia en Kotlin, todo el trabajo que ya hicimos (la lógica de tareas, categorías, monedas, etc.) es completamente reutilizable como base — no partirían de cero.

## Opcional — Publicarla en Google Play

Para esto necesitas una cuenta de **Google Play Console** (pago único de $25 USD) y el archivo `.aab` en vez del `.apk` (Play Store ya no acepta `.apk` directamente). El proceso de subida y revisión lo guía la propia consola de Google. Para uso personal (solo tú y tu tablet), este paso no es necesario — el `.apk` instalado directamente es suficiente.
