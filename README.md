# Tokyo Plus Bogotá — sitio publicado

Sitio completo de **Tokyo Plus Bogotá** (apartamentos amoblados en Chicó Norte).

## Ver el sitio

https://serviciosapcsoporte-create.github.io/

Todas las rutas funcionan en la raíz: `/apartamentos/`, `/co-working/`, `/desayunos/`,
`/instructivos/`, `/transporte/`, `/aseos/`, `/lava-y-seca/`, `/politicas/`, `/propietarios/`
y las 6 landings SEO (ver `sitemap.xml`).

El dominio `tokyobogotarentals.com` se conectará después desde Settings → Pages → Custom domain.

## Estructura

- Raíz: sitio construido y servido por GitHub Pages.
- `site-src/`: código fuente (React + Vite + TypeScript + CSS propio).

## Desarrollo

```powershell
cd site-src
npm install
npm run dev
npm run build   # copiar dist/* a la raíz para publicar
```
