# Golf Match App (PWA) — Villarrica

App web ligera para anotar **match play** estilo Ryder Cup con **tarjeta clásica**, Fourball/Singles, cálculo automático de **palos de ventaja** y **tablero en vivo**. Incluye **PWA** para instalar en iPhone/Android.

## Características
- Hasta **10 salidas** en paralelo.
- Tarjeta clásica: brutos por hoyo → netos y ganador del hoyo.
- Reparte palos contra el **mejor handicap** del grupo (índices 1–18, cíclico).
- **Resumen estilo Ryder** con puntos (1/0.5) cuando el match termina.
- **Editor de cancha** (pars, índices, distancias). Villarrica viene **precargado**.
- **PWA**: instalable, modo standalone, cache básico offline.

## Dev local
```bash
npm install
npm run dev
```

## Build
```bash
npm run build
npm run preview
```

## Despliegue en Vercel
1. Crea un repo en GitHub.
2. Sube todos los archivos de este proyecto (raíz con `package.json`, `src/`, `public/`, etc.).
3. Entra a https://vercel.com → **New Project** → Importa el repo → Deploy.
4. Abre la URL en iPhone (Safari) → **Compartir** → **Añadir a pantalla de inicio**.

> Nota: Los archivos dentro de `public/` se sirven en la **raíz** del sitio (`/manifest.webmanifest`, `/service-worker.js`, `/icons/...`).

## Ajustar la cancha
En la app, usa el **Editor de cancha** para pegar pars e índices (18 valores). Se guardan en el navegador (**localStorage**).

