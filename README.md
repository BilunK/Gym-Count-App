# Whispers of a Diary

Diario personal móvil con alma de libro. App web (HTML, CSS y JS) empaquetada como app de Android con Capacitor.
Cada vez que subes cambios a la rama `main`, GitHub compila el APK y lo publica en **Releases**.

## Cómo obtener el APK

1. Crea un repositorio nuevo en GitHub (vacío, sin README).
2. Sube el contenido de esta carpeta, incluida la carpeta oculta `.github`:
   ```bash
   git init -b main
   git add -A
   git commit -m "Primera versión"
   git remote add origin https://github.com/TU_USUARIO/TU_REPO.git
   git push -u origin main
   ```
3. Abre la pestaña **Actions** del repositorio y espera unos 5 a 10 minutos a que termine «Build APK y publicar en Releases».
   Si el repositorio pide activar los flujos, pulsa el botón verde para habilitarlos.
4. Abre **Releases** (columna derecha del repositorio): ahí estará `whispers-of-a-diary-1.0.N.apk`.
5. Descarga el APK en el móvil e instálalo. Android pedirá permiso para instalar apps de origen desconocido.

Para generar otra versión sin cambiar nada, entra en **Actions → Build APK → Run workflow**.

## Tus datos

- El diario se guarda **solo en el móvil**, dentro de la app. No se envía a ningún servidor.
- **Desinstalar la app o borrar sus datos borra el diario.** Antes de hacerlo, usa *Ajustes → Opciones avanzadas → Exportar datos*.
- Las actualizaciones se instalan encima de la versión anterior sin perder datos, porque todos los APK se firman con la misma clave (`android/app/diary-release.p12`).
- No cambies `appId` en `capacitor.config.json` ni el esquema `androidScheme`, o la app dejará de ver los datos guardados.

## Firma con tu propia clave (opcional)

El repositorio incluye una clave de firma de ejemplo (contraseña `whispers-diary`). Si el repositorio es público y prefieres una clave solo tuya, crea una con `keytool`, súbela como secretos del repositorio (`KEYSTORE_FILE` con la ruta, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`) y el flujo la usará. Al cambiar de clave, Android obliga a desinstalar la versión anterior: exporta antes tus datos.

## Estructura

- `www/` app web: `index.html`, fuentes (`fonts/`) y generador de PDF (`vendor/`), todo incluido para que funcione sin conexión.
- `android/` proyecto nativo generado por Capacitor.
- `.github/workflows/build-apk.yml` compilación y publicación del APK.

## Desarrollo local

```bash
npm install
npx cap sync android
npx cap open android   # abre Android Studio
```
