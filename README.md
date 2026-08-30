<h1><em>$ whoami</em></h1>

```
rol       : desarrollador de software / técnico IT
formación : CFGM SMR + CFGS DAW (completado) → Ing. Informática, UOC (en curso)
método    : aprender construyendo, no leyendo tutoriales
```

## Stack

**Lenguajes**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

**Frameworks / librerías**

![Vue.js](https://img.shields.io/badge/Vue.js-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white) ![Astro](https://img.shields.io/badge/Astro-BC52EE?style=flat-square&logo=astro&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

**Build y tests**

![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) ![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white) ![pnpm](https://img.shields.io/badge/pnpm-F69220?style=flat-square&logo=pnpm&logoColor=white)

**Despliegue**

![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-222222?style=flat-square&logo=githubpages&logoColor=white) ![Cloudflare Pages](https://img.shields.io/badge/Cloudflare_Pages-F38020?style=flat-square&logo=cloudflarepages&logoColor=white) ![npm](https://img.shields.io/badge/npm-CB3837?style=flat-square&logo=npm&logoColor=white)

## Servicios desplegados

### `miportfolio`
Portfolio personal -> [Web en Producción](https://jsalascan.pages.dev)

- **Stack:** Astro 7 + Tailwind CSS 4, estático, Cloudflare Pages.
- **Decisión:** sin framework con runtime en cliente - el contenido no cambia por interacción, así que renderizar todo en build evita cargar JS que no hace falta.
- **Detalle real:** el formulario de contacto no tiene backend propio; lo entrega Web3Forms directo al correo. Cada push a `main` compila y sube la web con `wrangler pages deploy` desde GitHub Actions.

### `vue-rolekit`
Librería de 53 componentes Vue 3 accesibles y tipados (select, date picker, tabla, command palette, toast, árbol...) -> [Web en Producción](https://jsalascan.github.io/vue-rolekit/) / [Paquete NPM](https://www.npmjs.com/package/vue-rolekit)

- **Stack:** Vue 3 + TypeScript estricto + Vite (build de librería con tipos), Vitest, docs con vite-ssg en GitHub Pages.
- **Decisión:** cero dependencias además de Vue y ningún control nativo del navegador por debajo - todos construidos desde cero, con teclado y `aria-*` completos. Más trabajo, pero obliga a entender cómo se diseña una API de componente en vez de solo consumir una.
- **Detalle real:** tema entero por variables CSS (`--rk-accent` cambia toda la librería, claro y oscuro) y apto para SSR/Nuxt: nada toca `window` ni `document` en servidor. Publicado en npm con provenance desde GitHub Actions.
