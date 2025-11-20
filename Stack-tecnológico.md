## 2. Stack tecnológico

### Frontend / 3D

- **React 18** (`react`, `react-dom`)
- **React Router** (`react-router-dom`) para las rutas SPA.
- **React Three Fiber** (`@react-three/fiber`) como capa React sobre Three.js.
- **@react-three/drei** para helpers 3D (OrbitControls, ContactShadows, Html, etc.).
- **Three.js** (`three`) para el motor 3D subyacente.

### Estilos y UI

- **TailwindCSS 3** (config en `tailwind.config.ts`).
- Estilos globales en `src/index.css` (tema oscuro con fondo degradado espacial).
- Diseño basado en **cards redondeadas**, **sombras suaves** y tipografía tipo **Inter/system**.

### Tooling & calidad

- Bundler: **Vite** (`vite.config.ts`).
- Lenguaje: **TypeScript** (`tsconfig.json`, `strict: true`).
- Linting: **ESLint** (config plano en `eslint.config.js`).
- Testing:
  - **Jest** + **ts-jest**.
  - **Testing Library** (`@testing-library/react`, `@testing-library/jest-dom`, `user-event`).
- CI: **GitHub Actions** (`.github/workflows/*.yml`).
- Deploy: configurado para **Vercel** (`vercel.json`).

---
