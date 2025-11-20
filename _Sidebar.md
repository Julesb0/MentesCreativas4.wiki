## 4. Módulo: Sistema Solar (`src/domains/solar-system`)

### 4.1. Propósito didáctico

- Visualizar el **Sistema Solar en 3D** con órbitas y escalas relativas.
- Comprender conceptos como:
  - Longitud del **año** (periodo de traslación).
  - Longitud del **día** (rotación).
  - **Radio** y **volumen** de los planetas.
  - **Gravedad**, **temperatura media** e **inclinación axial**.
- Relacionar lo visual (escena 3D) con datos numéricos y preguntas tipo quiz.

---

### 4.2. Archivos clave

#### `pages/SolarView.tsx`

- Define el tipo `Planet` con:
  - `name`, `color`, `size`, `orbitRadius`, `speed`.
  - Datos físicos:  
    `yearLength`, `dayLength`, `radius`, `axialTilt`, `gravity`,  
    `avgTemp`, `atmosphere`, `orbitalInclination`.
  - Estética: `atmosphereColor`, `glowColor`, `atmosphereIntensity`, `videoId` (YouTube).
- Array `PLANETS` con:
  - Mercurio, Venus, Tierra, Marte, Júpiter, Saturno, Urano, Neptuno.
- Estado:
  - `selectedPlanet`: planeta seleccionado (por defecto la Tierra).
  - `videoOpen`: controla la apertura del modal con `<iframe>` de YouTube.
- Cálculo de volumen aproximado (asumiendo planeta esférico):

  ```ts
  const volumeKm3 = useMemo(
    () => (4 / 3) * Math.PI * Math.pow(activePlanet.radius, 3),
    [activePlanet.radius],
  );
