# Herramientas y Programas Empleados en las Pruebas — BIODENTIS

Este documento detalla las herramientas, bibliotecas y programas utilizados en el proyecto **BIODENTIS** según los distintos tipos de pruebas solicitados, diferenciando claramente entre:
1. **Lo que está implementado y ejecutable en el código fuente** (`apps/web/`, `packages/`).
2. **Lo que está documentado o se utiliza con herramientas externas** (`GUIA_PRUEBAS_CALIDAD_ISO25010.md`, `pruebaUnitaria.md`, `HU-biodentis.md` y herramientas de QA externas como TestLink, WAVE, Lighthouse y JMeter).
3. **Lo que no se encuentra implementado** en el repositorio actual.

---

## Resumen Ejecutivo

| Tipo de Prueba | Estado en el Proyecto | Herramientas / Programas Empleados |
| :--- | :--- | :--- |
| **1. Pruebas Unitarias** | Implementado en código | `node:test`, `node:assert/strict`, `tsx`, `pnpm`, **Zod**, mocks nativos (`TestContext.mock`) |
| **2. Pruebas de Integración** | Implementado en código | `node:test`, `node:assert/strict`, `tsx`, `pnpm`, `NextRequest`, **Prisma ORM + PostgreSQL**, `jsonwebtoken`, `bcrypt`, `sharp` |
| **3. Pruebas de Componentes e Interfaz** | Parcial (sin tests unitarios de React; sí hay pruebas de UI en navegador y auditorías) | **Selenium WebDriver + Chrome (Headless) + Chrome DevTools Protocol** (en UI); **WAVE** y **Google Lighthouse** (auditorías externas de accesibilidad/rendimiento). *No hay React Testing Library, Vitest ni Storybook.* |
| **4. Pruebas de Aceptación (UAT)** | Documentado / Gestión externa + respaldo E2E | **TestLink** (gestión externa de casos de prueba), `HU-biodentis.md`, `pruebaUnitaria.md` y flujo automatizado con **Mocha + Selenium WebDriver** (`appointment-happy-path.spec.ts`) |
| **5. Pruebas de Extremo a Extremo (E2E)** | Implementado en código | **Selenium WebDriver**, **Google Chrome / Chromedriver**, **Mocha**, `tsx`, `node:assert/strict`, **Prisma** + `bcrypt` |
| **6. Pruebas de Regresión** | No existe suite/CI dedicada (se realiza por módulos y en TestLink) | Ejecución manual por dominio con `pnpm` + `node:test` (`apps/web/package.json`), verificaciones globales con **Turborepo** (`lint`, `typecheck`, `build`) y gestión en **TestLink**. *No hay pipeline CI/CD configurado.* |
| **7. Pruebas de Humo (Smoke Tests)** | Implementado en código | **Selenium WebDriver**, **Google Chrome (Headless)**, `node` / `tsx`, `node:assert/strict`, **Chrome DevTools Protocol**, **Prisma** + `bcrypt` |

---

## 1. Pruebas Unitarias

Las pruebas unitarias validan reglas de negocio, validadores, formateo de fechas, políticas de correo, permisos y servicios de forma aislada (sin base de datos ni red real).

### Herramientas y programas empleados
* **Node.js Test Runner (`node:test`)**: Ejecutor de pruebas nativo de Node.js (`>=20`). Se utiliza mediante `node --require tsx/cjs --test ...`.
* **`node:assert/strict`**: Biblioteca de aserciones nativa de Node.js.
* **`tsx` (`tsx/cjs`)**: Permite ejecutar directamente los archivos de prueba en TypeScript (`.test.cts`) sin un paso manual de compilación previo.
* **`pnpm`**: Gestor de paquetes y ejecutor de scripts en el monorepo (`pnpm --filter web test:...`).
* **Sistema de Mocks nativo de Node.js (`TestContext.mock`)**: Se usa `context.mock.method(...)` y `context.mock.timers.enable(...)` para simular repositorios, fechas (`Date`), hashes de `bcrypt`, servicios de auditoría y transacciones de Prisma en memoria.
* **Zod (`@biodentis/shared-validators`)**: Se prueba directamente la validación de esquemas y reglas de entrada (`CreatePatientSchema`, `UpdatePatientSchema`, etc.).

### Ubicación en el repositorio
* `apps/web/tests/unit/` (citas, concurrencia, cancelaciones, DNI de paciente, visualización de fechas, notificaciones, etc.).
* `apps/web/tests/auth/` (reglas de acceso a rutas, login, sesiones).
* `apps/web/tests/availability/` (reglas de disponibilidad y excepciones).
* `apps/web/tests/storage/storage.service.test.cts` (lógica del servicio de almacenamiento).

### Aclaración importante
* En el documento de estrategia inicial (`pruebaUnitaria.md`, sección 4) se propuso usar **Vitest** (`vitest`), pero **Vitest no está instalado ni configurado** en ningún `package.json`. La implementación real del proyecto optó por **`node:test` + `tsx`**.

---

## 2. Pruebas de Integración

Validan la interacción entre múltiples capas: rutas API de Next.js, autenticación/autorización JWT, validadores Zod, servicios, repositorios y, en varios casos, la base de datos PostgreSQL real o el sistema de archivos local.

### Herramientas y programas empleados
* **Node.js Test Runner (`node:test`) + `node:assert/strict` + `tsx` + `pnpm`**: Mismo motor de ejecución que las pruebas unitarias.
* **`NextRequest` (`next/server`)**: Se instancia directamente para probar Route Handlers de Next.js (`/api/appointments`, `/api/dentists/[id]/availability`, `/api/uploads/[...path]`, etc.) sin necesidad de levantar el servidor HTTP completo.
* **Prisma ORM (`@prisma/client` / `prisma`) + PostgreSQL local**: En pruebas como `catalog.test.cts`, `public-dentists.test.cts` y `cancellation-database.cts`, se ejecutan operaciones y transacciones reales contra PostgreSQL (`prisma.$transaction` con rollback controlado o limpieza en bloque `finally`).
* **`jsonwebtoken` y `bcrypt`**: Generación y validación de tokens JWT reales y hashes en pruebas de rutas protegidas y usuarios.
* **`sharp` + Sistema de archivos temporal (`node:fs`, `LocalStorageDriver`)**: Usado en `apps/web/tests/storage/uploads.route.test.cts` para probar la integración completa de subida/lectura de imágenes WebP con cabeceras HTTP y caché.
* **Script manual de integración de almacenamiento**: `apps/web/scripts/probar-storage.cts` (`pnpm --filter web storage:probar`).

### Ubicación en el repositorio
* `apps/web/tests/integration/` (`availability-permissions.test.cts`, `cancellation-database.cts`, `cancellation-permissions.test.cts`, `catalog.test.cts`, `clinical-note-permissions.test.cts`, `exception-permissions.test.cts`, `public-dentists.test.cts`, `reassignment-permissions.test.cts`, `reception-booking.test.cts`).
* `apps/web/tests/storage/uploads.route.test.cts`.

### Aclaración importante
* En `pruebaUnitaria.md` se mencionaba **MSW (Mock Service Worker)** como posible herramienta para simular APIs, pero **MSW no está instalado ni utilizado** en el proyecto.

---

## 3. Pruebas de Componentes e Interfaz

En este apartado conviene separar **pruebas unitarias de componentes React** frente a **pruebas de interfaz de usuario (UI) en navegador** y **auditorías externas de interfaz**:

### A. Pruebas aisladas de componentes React
* **No se encontró nada implementado en el proyecto.**
* No están instalados **React Testing Library** (`@testing-library/react`, `@testing-library/user-event`), **`@testing-library/jest-dom`**, **Vitest**, **Jest** ni **Storybook**, ni existen archivos de prueba `*.test.tsx` o `*.spec.tsx` sobre componentes de React en `apps/web/` ni en `packages/ui/`.
* Aunque `pruebaUnitaria.md` proponía `@testing-library/react` en su tabla teórica de herramientas, no se llevó a código.

### B. Pruebas automatizadas de Interfaz de Usuario (UI) en navegador
Para validar el comportamiento de la interfaz (tablas, filtros, modales, búsqueda en tiempo real y flujos visuales) sin depender de escritura real en base de datos para las citas, el proyecto utiliza:
* **Selenium WebDriver (`selenium-webdriver`)** + **Google Chrome (Headless)** + **`tsx`** + **`node:assert/strict`**.
* **Chrome DevTools Protocol (`sendDevToolsCommand("Page.addScriptToEvaluateOnNewDocument", ...)`)**: Se inyecta código en el navegador antes de cargar la página para interceptar `window.fetch` y devolver *fixtures* controlados a la UI de React:
  * `apps/web/tests/e2e/appointment-filters.cts`: Prueba la interfaz de la tabla de citas, buscador, paginación y filtros en `/appointments`.
  * `apps/web/tests/e2e/appointment-cancellations.cts`: Prueba la UI de solicitudes de cancelación, aprobación y reportes bajo los roles `RECEPTIONIST` y `ADMIN`.

### C. Auditoría externa de Interfaz (Accesibilidad y Calidad Visual/Rendimiento)
* **WAVE (Web Accessibility Evaluation Tool)**: Herramienta externa (extensión de Chrome/Firefox de WebAIM) documentada en `GUIA_PRUEBAS_CALIDAD_ISO25010.md` y `pruebaUnitaria.md` para auditar contraste, etiquetas ARIA, formularios y cumplimiento de pautas **WCAG**.
* **Google Lighthouse**: Herramienta externa (integrada en Chrome DevTools o vía CLI `npx lighthouse`) documentada en `GUIA_PRUEBAS_CALIDAD_ISO25010.md` para auditar rendimiento de interfaz (Core Web Vitals: LCP, INP, CLS), accesibilidad, buenas prácticas y SEO.

---

## 4. Pruebas de Aceptación (UAT — User Acceptance Testing)

* **No existe una herramienta/framework específico de BDD o UAT automatizado en el código** (por ejemplo, no hay Cucumber, Gherkin ni SpecFlow).
* La gestión y validación de aceptación se apoya en **documentación funcional, una herramienta externa de gestión de casos de prueba y un flujo E2E de respaldo**:

### Herramientas, documentos y programas empleados
* **TestLink** *(herramienta externa utilizada por el equipo)*: Plataforma web externa de gestión de pruebas empleada para redactar, organizar, asignar y registrar los resultados (Pass/Fail) de los casos de prueba funcionales y de aceptación.
* **Matriz de Historias de Usuario (`HU-biodentis.md`)**: Define las Historias de Usuario (`HU-01` en adelante) y sus **Criterios de Aceptación** que sirven de base para validar las pruebas UAT.
* **Estrategia de Aceptación (`pruebaUnitaria.md`, sección 3.3)**: Documenta 18 casos de uso principales (`CU-01` a `CU-18`), 4 flujos completos de negocio y criterios formales de aprobación y rechazo.
* **Mocha + Selenium WebDriver (`apps/web/tests/e2e/appointment-happy-path.spec.ts`)**: Automatiza el flujo completo de aceptación de atención clínica (Paciente crea cita `PENDING` → Recepción confirma `CONFIRMED` → Dentista registra nota clínica y completa `COMPLETED`) y genera capturas de pantalla en `apps/web/tests/e2e/evidencias/` como evidencia visual.

---

## 5. Pruebas de Extremo a Extremo (E2E)

Prueban flujos completos de usuario contra la aplicación Next.js en ejecución (`http://localhost:3000` o `E2E_BASE_URL`), interactuando con un navegador Chrome real.

### Herramientas y programas empleados
* **Selenium WebDriver (`selenium-webdriver`)**: Automatiza el navegador web (navegación, clics, escritura en inputs, esperas explícitas `until.elementLocated`, ejecución de scripts en DOM y capturas `takeScreenshot`).
* **Google Chrome y ChromeDriver (`selenium-webdriver/chrome`)**: Navegador ejecutado en modo `--headless=new` (o con ventana visible si se define `HEADLESS=false` en el flujo principal).
* **Mocha (`mocha`)**: Framework de pruebas (`describe`, `it`, `before`, `after`) utilizado en `apps/web/tests/e2e/appointment-happy-path.spec.ts` y configurado en el script `test:e2e` de `apps/web/package.json`:
  ```bash
  pnpm --filter web test:e2e
  # Ejecuta: mocha --import tsx --extension ts tests/e2e/appointment-happy-path.spec.ts
  ```
* **`tsx` y `node:assert/strict`**: Para ejecutar scripts E2E en TypeScript y validar aserciones.
* **Prisma ORM + `bcrypt`**: Utilizados dentro de los scripts E2E `.cts` para crear cuentas temporales de prueba en la base local y limpiarlas al finalizar.

### Ubicación en el repositorio
* `apps/web/tests/e2e/appointment-happy-path.spec.ts` (flujo completo multi-rol con Mocha).
* `apps/web/tests/e2e/appointment-filters.cts`
* `apps/web/tests/e2e/appointment-cancellations.cts`
* `apps/web/tests/e2e/catalog-smoke.cts`
* `apps/web/tests/e2e/landing-smoke.mjs`

### Aclaración importante
* Aunque en el diagrama conceptual de `GUIA_PRUEBAS_CALIDAD_ISO25010.md` se menciona **Playwright** como ejemplo genérico de E2E (y `@playwright/test` aparece en `pnpm-lock.yaml` únicamente como dependencia opcional de Next.js), **ni Playwright ni Cypress están instalados ni se usan en el proyecto**. Toda la automatización E2E real está hecha con **Selenium WebDriver**.

---

## 6. Pruebas de Regresión

* **No existe una herramienta, script unificado o pipeline automatizado específico para pruebas de regresión en el repositorio.**
  * No hay carpeta `.github/workflows/` (ni otro sistema de CI/CD configurado).
  * No existe un comando global `"test"` en el `package.json` raíz que ejecute automáticamente todas las pruebas unitarias, de integración y E2E juntas antes de cada cambio.
  * Además, en `pruebaUnitaria.md` (sección 2.2) se indica explícitamente que las *"pruebas de regresión automatizadas completas del frontend"* y las *"pruebas de despliegue (CI/CD)"* quedaron excluidas inicialmente.

### Qué se utiliza en la práctica para verificar no-regresión
* **Scripts modulares con `pnpm` + `node:test` + `tsx`** definidos en `apps/web/package.json` (`test:auth`, `test:auth-service`, `test:route-access`, `test:dates`, `test:patient-dni`, `test:appointment-filters`, `test:session`, `test:availability`, `test:storage`, `test:appointments`, `test:reassignments`, `test:cancellations`, `test:e2e`), los cuales se ejecutan por módulo tras realizar modificaciones.
* **Turborepo (`turbo`) + ESLint + TypeScript (`tsc --noEmit`)**: A través de `pnpm lint`, `pnpm typecheck` y `pnpm build` para detectar regresiones de compilación, tipado o sintaxis en todo el monorepo.
* **TestLink** *(herramienta externa)*: Permite crear ciclos o *builds* de prueba y re-ejecutar manualmente casos de prueba previos tras corregir defectos.

---

## 7. Pruebas de Humo (Smoke Tests)

Verifican rápidamente que las rutas y funcionalidades críticas básicas arrancan y responden correctamente tras levantar la aplicación, sin realizar pruebas exhaustivas de todos los bordes.

### Herramientas y programas empleados
* **Selenium WebDriver (`selenium-webdriver`)** + **Google Chrome (Headless)** + **`node:assert/strict`**:
  * **`apps/web/tests/e2e/landing-smoke.mjs`** *(ejecutado con Node.js)*: Sin requerir cuentas ni escribir en base de datos, abre la página principal (`/`), inyecta cabecera `X-Forwarded-Proto: https` vía Chrome DevTools Protocol si corre en localhost, verifica el título `#hero h1`, atributo `lang="es"`, la respuesta `200` de `/api/public/services` con moneda `PEN`, y prueba el buscador de servicios en la landing.
  * **`apps/web/tests/e2e/catalog-smoke.cts`** *(ejecutado con `tsx`)*: Utiliza **Prisma** y **`bcrypt`** para crear usuarios temporales (`ADMIN`, `RECEPTIONIST`), inicia sesión en `/login?callbackUrl=/dentists` mediante Chrome headless y comprueba que carga la vista *"Especialidades y servicios"* y sus botones de navegación.
* **Nota**: No tienen un comando dedicado en `apps/web/package.json`, por lo que se lanzan directamente desde terminal con `node` o `npx tsx`.

---

## Anexo: Rol de Otras Herramientas Mencionadas o Documentadas

Para evitar confusiones entre tipos de prueba funcionales (los 7 puntos anteriores) y herramientas transversales o de pruebas **no funcionales**, a continuación se resume el papel exacto de los demás programas presentes o documentados en el proyecto:

| Herramienta | Tipo / Categoría | Uso real en BIODENTIS |
| :--- | :--- | :--- |
| **`pnpm` y `Turborepo`** | Gestor de paquetes y monorepo | Instala dependencias y orquesta los scripts de compilación, lint, typecheck y ejecución de pruebas por paquete (`pnpm --filter web ...`). |
| **`Zod`** | Validación de esquemas en runtime | Define los contratos de entrada en `packages/shared-validators`; se valida directamente tanto en pruebas unitarias como de integración. |
| **`TestLink`** | Gestión de QA (Externa) | Usada por el equipo para documentar casos de prueba, planificar ejecuciones UAT/regresión y registrar evidencias de cumplimiento. |
| **`WAVE`** | Accesibilidad (Externa, No Funcional) | Documentada en `GUIA_PRUEBAS_CALIDAD_ISO25010.md` y `pruebaUnitaria.md` para evaluar pautas WCAG en el navegador. |
| **`Google Lighthouse`** | Auditoría Web (Externa, No Funcional) | Documentada en `GUIA_PRUEBAS_CALIDAD_ISO25010.md` para medir rendimiento (Core Web Vitals), accesibilidad, buenas prácticas y SEO. |
| **`Apache JMeter`** | Carga y Estrés (Externa, No Funcional) | Documentada en `GUIA_PRUEBAS_CALIDAD_ISO25010.md` y `pruebaUnitaria.md` para pruebas de rendimiento, concurrencia y estrés sobre endpoints (como reserva simultánea de citas). *(En `pruebaUnitaria.md` también se mencionan Prometheus y Grafana como propuesta de monitoreo para dichas pruebas).* |
