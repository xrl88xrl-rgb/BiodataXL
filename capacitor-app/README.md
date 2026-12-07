# Libros (Capacitor / Android)

Este folder envuelve la PWA existente (`index.html`, `auth.js`, `sw.js`, etc.) en un proyecto **Capacitor** para generar un APK/AAB **sin reescribir la app**.

## Contenido
- `www/` — copia de los assets web (los originales siguen intactos en la carpeta padre).
- `capacitor.config.json` — configuración de la app (appId, nombre, webDir).
- `package.json` — dependencias y scripts de Capacitor.

## Requisitos (en tu PC)
- Node.js + npm
- Android Studio (incluye Android SDK) + un JDK compatible
- Variables/SDK de Android configuradas (Android Studio lo hace en la instalación)

## Pasos para generar el APK

1. Instalar dependencias:
   ```bash
   npm install
   ```

2. Agregar la plataforma Android (solo la primera vez):
   ```bash
   npx cap add android
   ```

3. Sincronizar los assets web con el proyecto Android:
   ```bash
   npx cap sync android
   ```

4. Abrir en Android Studio para compilar/firmar:
   ```bash
   npx cap open android
   ```
   En Android Studio: **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
   El APK de debug queda en `android/app/build/outputs/apk/debug/`.

## Cuando actualices la app web
Los originales están en `..\` (carpeta padre). Si cambias `index.html`, `auth.js`, `sw.js`, etc., vuelve a copiarlos a `www/` y ejecuta:
```bash
npx cap sync android
```

## Personalización
- Cambia `appId` y `appName` en `capacitor.config.json` antes de `npx cap add android`.
- Íconos de la app Android: reemplázalos en `android/app/src/main/res/` tras agregar la plataforma (o usa `@capacitor/assets`).

## Nota
La app depende de APIs web externas (Open Library, Google Books, etc.) y de conexión para las búsquedas; el service worker cachea el shell y portadas ya vistas (igual que la PWA original).
