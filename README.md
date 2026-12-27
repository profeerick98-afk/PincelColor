# Pincel Color — Proyecto Android para compilar APK en GitHub

Proyecto listo para compilar un **APK universal** compatible con **Honor Magic6 Lite** y **Xiaomi Redmi 12** (Android 8.0 o superior) directamente en **GitHub Actions**, sin instalar Android Studio.

## Características incluidas
- **Exactitud sRGB real**: el lienzo de la foto y la muestra inferior de color usan el mismo espacio sRGB y renderizado directo `putImageData` (sin sombra interior ni retraso de transición).
- **Persistencia al salir de la app**: la fotografía (en PNG sin pérdida), las pinceladas, el último color, el grosor y el estado del menú se guardan automáticamente en **IndexedDB**. Además, el botón Atrás envía la app a segundo plano (`moveTaskToBack`) para que nunca se cierre accidentalmente la imagen.
- **Selector nativo de galería** y **guardado directo en Galería / PincelColor** mediante `MediaStore`.
- **Zoom multitáctil fluido** con dos dedos y arrastre directo con un dedo.

## Cómo compilar el APK en GitHub
1. Crea un repositorio nuevo en [GitHub](https://github.com/new) (por ejemplo `PincelColor`).
2. Descomprime este archivo `.zip` y sube **todo su contenido** (incluida la carpeta oculta `.github/workflows/build-apk.yml`) a la rama `main` del repositorio.
   - Si subes desde la web de GitHub, asegúrate de crear el archivo `.github/workflows/build-apk.yml` o usar `git push` desde terminal para que la carpeta `.github` se suba completa:
     ```bash
     git init
     git add .
     git commit -m "Proyecto inicial Pincel Color"
     git branch -M main
     git remote add origin https://github.com/TU_USUARIO/PincelColor.git
     git push -u origin main
     ```
3. Ve a la pestaña **Actions** en tu repositorio de GitHub.
4. Verás ejecutándose el flujo **Compilar APK Android** (o puedes ejecutarlo manualmente con **Run workflow**).
5. Cuando termine en verde (~2–3 minutos), entra en la ejecución y descarga el artefacto **`PincelColor-Android-APK`**.
6. Descomprime el `.zip` descargado, pasa `app-debug.apk` a tu **Honor Magic6 Lite** y a tu **Xiaomi Redmi 12**, ábrelo y acepta **instalar apps desconocidas** para ese gestor de archivos.
