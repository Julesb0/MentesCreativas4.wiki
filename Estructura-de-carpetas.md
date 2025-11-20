## 3. Estructura de carpetas

```text
MentesCreativas4-main/
├─ index.html               # Entrada de la SPA
├─ package.json             # Scripts y dependencias
├─ vite.config.ts           # Configuración de Vite
├─ tailwind.config.ts       # Configuración de Tailwind
├─ tsconfig.json            # Configuración de TypeScript
├─ vercel.json              # Configuración de despliegue
├─ src/
│  ├─ main.tsx              # Punto de entrada React
│  ├─ App.tsx               # Envuelve rutas en BrowserRouter
│  ├─ index.css             # Estilos globales
│  ├─ global.d.ts           # Declaraciones globales (p.ej. *.css)
│  ├─ components/
│  │  ├─ layout.tsx         # Layout principal (header + sidebar + contenido)
│  │  ├─ Sidebar.tsx        # Menú lateral con navegación
│  ├─ pages/
│  │  └─ HomePage.tsx       # Landing con tarjetas de módulos
│  ├─ routes/
│  │  ├─ AppRoutes.tsx      # Definición de rutas
│  │  └─ index.tsx          # Re-export de rutas
│  ├─ views/
│  │  ├─ SolarSystem.tsx    # Wrapper del módulo Sistema Solar
│  │  └─ Shapes3D.tsx       # Wrapper del módulo Formas 3D
│  ├─ domains/
│  │  ├─ solar-system/      # Dominio Sistema Solar
│  │  ├─ shapes-3d/         # Dominio Formas 3D
│  │  └─ butterflies/       # Dominio Mariposas
│  ├─ __tests__/            # Pruebas de integración a nivel App
│  ├─ setupTests.ts         # Setup de Jest + mocks Canvas
│  └─ vite-env.d.ts         # Tipos de Vite
├─ .github/
│  └─ workflows/            # Pipelines de CI (build, test, coverage)
└─ ...