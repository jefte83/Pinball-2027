# Pinball 2027

Juego de pinball neón inspirado en la imagen de referencia. Funciona en Android (Chrome) y en cualquier navegador.

## Controles

- **IZQ / DER**: aletas (botones en pantalla, o teclas Z / M).
- **LANZAR**: mantené apretado para cargar el resorte y soltá para lanzar la bola (o Espacio).
- Golpeá los bumpers (+100), los objetivos (+250; al tocar los tres sube el multiplicador hasta x5) y metete en el warp (+500).

## Jugar en Android

1. Publicá el contenido en GitHub Pages (ver abajo) o abrí `index.html` en Chrome.
2. Abrí la URL en Chrome para Android.
3. Menú ⋮ → **Instalar aplicación** (o **Agregar a la pantalla principal**).

El juego se instala como app, se abre a pantalla completa y queda disponible sin conexión gracias al service worker.

## Publicar en GitHub Pages

1. Creá un repositorio nuevo en GitHub (por ejemplo `pinball-2027`).
2. Subí todos los archivos de esta carpeta a la raíz del repositorio.
3. En el repo: **Settings → Pages → Build and deployment → Deploy from a branch → main / (root)**.
4. En unos minutos el juego queda en `https://TU-USUARIO.github.io/pinball-2027/`.

## Generar un APK (opcional)

Para tener un `.apk` instalable de verdad, podés envolver el juego con Capacitor desde tu computadora:

```bash
npm init -y
npm install @capacitor/core @capacitor/cli @capacitor/android
npx cap init "Pinball 2027" com.ejemplo.pinball2027 --web-dir=.
npx cap add android
npx cap open android   # Android Studio → Build → Build APK(s)
```

Requiere Node.js y Android Studio instalados en tu equipo.

## Archivos

- `index.html`: el juego completo (HTML, CSS y JavaScript en un solo archivo).
- `manifest.webmanifest`: datos para instalar la app en Android.
- `sw.js`: service worker para uso sin conexión.
- `icon.svg`: ícono de la app.
