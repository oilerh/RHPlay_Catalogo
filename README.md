# RHPlay Catálogo - Proyecto APK (100% Offline Embebido)

Este proyecto empaqueta tu aplicación web (`RHPlay_Catalogo_Movil_v10.html`) dentro de una aplicación nativa de Android usando **Capacitor**, dejando todo el código, lector ZIP, SQLite y generador de PDF embebidos dentro del propio `.apk` sin depender de servidores externos.

## Cómo obtener tu archivo `.apk` gratis con GitHub Actions (en 3 minutos)

1. Crea una cuenta gratuita en [GitHub.com](https://github.com) si aún no tienes una.
2. Crea un repositorio nuevo (por ejemplo: `rhplay-catalogo`).
3. Sube **todos los archivos y carpetas** de este ZIP al repositorio (asegúrate de incluir la carpeta oculta `.github/workflows/build-apk.yml` y la carpeta `www/index.html`).
   - *Consejo:* Si subes desde la web de GitHub, arrastra directamente el contenido descomprimido de la carpeta o usa GitHub Desktop.
4. Ve a la pestaña **Actions** dentro de tu repositorio en GitHub.
5. Verás ejecutándose automáticamente el flujo **"Compilar APK RHPlay"** (tarda unos 2-3 minutos).
6. Cuando aparezca un check verde ✅, haz clic sobre esa ejecución, baja hasta la sección **Artifacts** y descarga **`RHPlay-Catalogo-v1.0-APK`**.
7. Descomprime el archivo descargado y tendrás tu **`app-debug.apk`** listo para pasar al móvil e instalar.

## Nota sobre permisos en Android
La configuración de Android incluida permite seleccionar archivos `.zip` y carpetas desde el almacenamiento del teléfono mediante el botón **Cargar BD** y guardar las fichas en PDF/PNG.
