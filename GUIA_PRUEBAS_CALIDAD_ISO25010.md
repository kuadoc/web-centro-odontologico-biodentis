# GUÍA INTEGRAL DE PRUEBAS DE SOFTWARE, CALIDAD Y NORMA ISO/IEC 25010
> **Manual práctico y pedagógico sobre Auditoría, Accesibilidad, Pruebas de Carga y Evaluación de Calidad de Software**  
> *Enfocado en Google Lighthouse, WAVE, Apache JMeter y el Estándar Internacional ISO/IEC 25010 con ejemplos aplicados a sistemas web (Caso BIODENTIS).*

---

## ÍNDICE GENERAL

1. [Introducción al Aseguramiento de la Calidad del Software (QA)](#1-introducción-al-aseguramiento-de-la-calidad-del-software-qa)
   - 1.1. Pruebas Funcionales vs. Pruebas No Funcionales
   - 1.2. La Pirámide de Pruebas y las Pruebas Especializadas
2. [Google Lighthouse: Auditoría Automatizada de Rendimiento y Buenas Prácticas](#2-google-lighthouse-auditoría-automatizada-de-rendimiento-y-buenas-prácticas)
   - 2.1. ¿Para qué sirve?
   - 2.2. Las 5 Dimensiones Evaluadas y los Core Web Vitals (LCP, INP, CLS)
   - 2.3. ¿Cómo se usa? (DevTools, CLI y CI/CD)
   - 2.4. Ejemplo Efectivo: Auditoría del Portal de Citas y Optimización
3. [WAVE (Web Accessibility Evaluation Tool): Auditoría de Accesibilidad](#3-wave-web-accessibility-evaluation-tool-auditoría-de-accesibilidad)
   - 3.1. ¿Para qué sirve y qué son las pautas WCAG?
   - 3.2. Categorías de Evaluación de WAVE (Errores, Contraste, Alertas, ARIA)
   - 3.3. ¿Cómo se usa? (Extensión de Navegador paso a paso)
   - 3.4. Ejemplo Efectivo: Evaluación y Corrección de Accesibilidad en el Formulario de Citas
4. [Apache JMeter: Pruebas de Carga, Rendimiento y Concurrencia](#4-apache-jmeter-pruebas-de-carga-rendimiento-y-concurrencia)
   - 4.1. ¿Para qué sirve? (Pruebas de Carga, Estrés y Concurrencia)
   - 4.2. Conceptos Clave de JMeter (Thread Group, Sampler, Listeners, Throughput)
   - 4.3. ¿Cómo se usa? (Instalación, Interfaz Gráfica y Modo Terminal no-GUI)
   - 4.4. Ejemplo Efectivo: Simulación de 50 Pacientes Agendando Citas Concurrentes
5. [Norma Internacional ISO/IEC 25010: Modelo de Calidad de Software](#5-norma-internacional-isoiec-25010-modelo-de-calidad-de-software)
   - 5.1. ¿Para qué sirve y cuál es su origen?
   - 5.2. Las 8 Características de Calidad del Producto Software
   - 5.3. ¿Cómo se usa en un Proyecto Real? (Métricas y Criterios de Aceptación)
   - 5.4. Ejemplo Efectivo: Matriz de Trazabilidad ISO 25010 aplicada a BIODENTIS
6. [Resumen Comparativo de Herramientas y Checklist de Calidad](#6-resumen-comparativo-de-herramientas-y-checklist-de-calidad)

---

## 1. INTRODUCCIÓN AL ASEGURAMIENTO DE LA CALIDAD DEL SOFTWARE (QA)

### 1.1. Pruebas Funcionales vs. Pruebas No Funcionales

Para entender dónde encajan **Lighthouse**, **WAVE** y **JMeter**, debemos diferenciar los dos grandes tipos de pruebas en la ingeniería de software:

```mermaid
graph TD
    Calidad["Calidad del Software (QA)"] --> Funcionales["Pruebas Funcionales<br/>(¿El sistema HACE lo que debe hacer?)"]
    Calidad --> NoFuncionales["Pruebas No Funcionales<br/>(¿CÓMO se comporta el sistema mientras lo hace?)"]
    
    Funcionales --> Unitarias["Pruebas Unitarias (Zod, Funciones)"]
    Funcionales --> Integracion["Pruebas de Integración (API + Base de Datos)"]
    Funcionales --> E2E["Pruebas de Extremo a Extremo (Selenium, Playwright)"]
    
    NoFuncionales --> Rendimiento["Rendimiento y Carga (Apache JMeter)"]
    NoFuncionales --> Auditoria["Velocidad, SEO y Buenas Prácticas (Lighthouse)"]
    NoFuncionales --> Accesibilidad["Accesibilidad e Inclusión (WAVE)"]
    NoFuncionales --> Seguridad["Seguridad (Bcrypt, JWT, Headers)"]
```

* **Pruebas Funcionales**: Comprueban la **lógica del negocio**.  
  *Ejemplo:* "Si el usuario ingresa su usuario y contraseña correctos, el sistema debe iniciar sesión".
* **Pruebas No Funcionales**: Evalúan atributos de **experiencia, velocidad, estabilidad y accesibilidad**.  
  *Ejemplo:* "¿La pantalla carga en menos de 2 segundos en un teléfono 4G? (Lighthouse)", "¿Una persona no vidente o con daltonismo puede usar la web? (WAVE)", "¿El servidor colapsa si 100 personas reservan cita al mismo tiempo? (JMeter)".

---

## 2. GOOGLE LIGHTHOUSE: AUDITORÍA AUTOMATIZADA DE RENDIMIENTO Y BUENAS PRÁCTICAS

```
┌─────────────────────────────────────────────────────────────────┐
│                       GOOGLE LIGHTHOUSE                         │
│   Performance  │  Accessibility  │ Best Practices │    SEO      │
│     [ 98 ]     │     [ 100 ]     │     [ 100 ]    │   [ 100 ]   │
└─────────────────────────────────────────────────────────────────┘
```

### 2.1. ¿Para qué sirve?
**Google Lighthouse** es una herramienta de código abierto desarrollada por Google que analiza una página web y genera un informe de diagnóstico con puntuaciones del 0 al 100, identificando cuellos de botella, malas prácticas de programación y oportunidades de optimización.

**Problemas que resuelve:**
1. Páginas web lentas que pierden usuarios porque tardan mucho en cargar.
2. Imágenes demasiado pesadas que consumen los datos móviles del usuario.
3. Código JavaScript innecesario que congela la pantalla del navegador.
4. Fallas de indexación en buscadores como Google (SEO deficiente).

---

### 2.2. Las Dimensiones Evaluadas y los Core Web Vitals

Lighthouse audita las siguientes áreas clave:

1. **Rendimiento (Performance):** Mide la velocidad con la que los elementos visuales se pintan en pantalla. Se basa en las métricas estándar de Google (**Core Web Vitals**):
   * **LCP (*Largest Contentful Paint*):** Tiempo que tarda en verse el elemento visual más grande (imagen principal, banner o título). Debe ser **< 2.5 segundos**.
   * **INP (*Interaction to Next Paint*):** Mide la capacidad de respuesta cuando el usuario hace clic en un botón. Debe ser **< 200 milisegundos**.
   * **CLS (*Cumulative Layout Shift*):** Mide la estabilidad visual (si los botones o textos "saltan" de lugar inesperadamente mientras carga una imagen). Debe ser **< 0.1**.
2. **Accesibilidad (Accessibility):** Revisa contrastes de color básicos, etiquetas `alt` en imágenes y títulos jerárquicos (`h1`, `h2`).
3. **Mejores Prácticas (Best Practices):** Comprueba que la web use HTTPS seguro, no use librerías vulnerables y evite errores en la consola.
4. **SEO (Search Engine Optimization):** Verifica etiquetas `<meta>`, títulos descriptivos y compatibilidad móvil para posicionar en Google.

---

### 2.3. ¿Cómo se usa?

Existen tres formas de utilizar Lighthouse:

#### Método 1: Desde las Herramientas de Desarrollador de Chrome (Sin instalar nada)
1. Abre tu navegador (Google Chrome o Microsoft Edge).
2. Entra a la web que quieres auditar (por ejemplo, `http://localhost:3000`).
3. Presiona la tecla **`F12`** (o clic derecho -> *Inspeccionar*).
4. En la barra superior de pestañas, selecciona **Lighthouse**.
5. Selecciona el dispositivo (*Mobile* o *Desktop*) y las categorías deseadas.
6. Haz clic en el botón azul **"Analyze page load"** (Analizar carga de página).
7. Espera 10 a 20 segundos y verás el reporte interactivo con las puntuaciones y los consejos específicos.

#### Método 2: Desde la Terminal (CLI para Desarrolladores)
Puedes correr Lighthouse directamente desde tu terminal de comandos mediante Node.js:

```bash
# Ejecutar auditoría sobre la página local y generar un reporte en HTML
npx lighthouse http://localhost:3000 --output html --output-path ./reporte-lighthouse.html --view
```

#### Método 3: En el Proceso de Integración Continua (CI/CD)
Se puede configurar para que, cada vez que un programador suba código nuevo a GitHub, Lighthouse audite la página automáticamente y rechace el cambio si la puntuación baja de 90.

---

### 2.4. Ejemplo Efectivo: Auditoría del Portal de Citas y Optimización

#### El Escenario:
El equipo de desarrollo de BIODENTIS audita la página principal de reserva de citas (`/appointments`) y obtiene:
- **Puntuación de Rendimiento inicial:** `54 / 100` (En rojo/naranja).
- **Diagnóstico de Lighthouse:**
  1. *Opportunity: Properly size images* (Las fotos de los doctores pesan 4 MB cada una en formato PNG crudo).
  2. *Diagnostics: Eliminate render-blocking resources* (Scripts cargados de forma síncrona que bloquean el renderizado del calendario).
  3. *LCP:* `4.8s` (Muy lento).

#### La Solución Aplicada en el Código:
1. En `apps/web/modules/storage/storage.service.ts`, se implementó **`sharp`** para convertir automáticamente cualquier imagen subida a formato `.webp` con compresión óptima y recorte a tamaño avatar (peso reducido de 4 MB a 45 KB).
2. En Next.js se utilizó el componente `<Image priority />` para priorizar la carga del logotipo y banner principal.

#### Resultado de la Re-evaluación con Lighthouse:
- **Puntuación de Rendimiento final:** `96 / 100`.
- **LCP:** reducido a `1.2s`.
- **CLS:** `0.00` (cero saltos visuales).

---

## 3. WAVE (WEB ACCESSIBILITY EVALUATION TOOL): AUDITORÍA DE ACCESIBILIDAD

```
┌─────────────────────────────────────────────────────────────────┐
│                          WAVE REPORT                            │
│  Errors: 0  │  Contrast Errors: 0  │ Alerts: 2 │ Features: 18   │
└─────────────────────────────────────────────────────────────────┘
```

### 3.1. ¿Para qué sirve y qué son las pautas WCAG?

**WAVE** es una suite de herramientas de evaluación desarrollada por *WebAIM* (*Web Accessibility in Mind*) diseñada para ayudar a los desarrolladores a hacer sus aplicaciones web más accesibles para personas con discapacidades (visuales, auditivas, motrices o cognitivas).

WAVE evalúa el cumplimiento de las **WCAG (*Web Content Accessibility Guidelines*)**, estándar mundial obligatorio en muchas legislaciones de salud y gobierno (niveles A, AA y AAA).

**¿Por qué es indispensable en una clínica odontológica como BIODENTIS?**
Un paciente con baja visión o daltonismo debe ser capaz de leer claramente la hora de su cita, y una persona que no puede usar el mouse debe poder navegar y agendar su turno usando únicamente el teclado (**tecla Tab y Enter**).

---

### 3.2. Categorías de Evaluación de WAVE

Cuando WAVE analiza una pantalla, inserta iconos visuales directamente sobre la página web:

| Icono / Categoría | Color | ¿Qué significa? | Acción requerida |
| :--- | :---: | :--- | :--- |
| **Errors (Errores)** | 🔴 Rojo | Barrera crítica de accesibilidad (ej: una imagen sin texto descriptivo o un campo de formulario sin etiqueta). | **Obligatorio corregir.** |
| **Contrast Errors** | 🔴 Rojo oscuro | El color del texto no contrasta lo suficiente con el fondo (difícil de leer para personas con baja visión). | **Obligatorio corregir.** Debe cumplir un ratio mínimo de 4.5:1. |
| **Alerts (Alertas)** | 🟡 Amarillo | Elementos sospechosos que requieren revisión manual (ej: enlaces con textos genéricos como "clic aquí" o textos muy pequeños). | Revisar y decidir si afecta la experiencia. |
| **Features (Características)** | 🟢 Verde | Elementos de accesibilidad bien implementados (etiquetas `alt` válidas, etiquetas `<label>` correctas). | Buen trabajo. Mantener. |
| **Structural Elements** | 🔵 Azul | Estructura semántica del HTML (`<header>`, `<nav>`, `<main>`, `<h1>`, `<h2>`, `<ul>`). | Verifica que la página tenga un orden lógico de lectura. |
| **ARIA** | 🟣 Violeta | Atributos ARIA (*Accessible Rich Internet Applications*) usados para lectores de pantalla. | Verificar que no haya atributos ARIA redundantes o mal usados. |

---

### 3.3. ¿Cómo se usa? (Extensión de Navegador paso a paso)

1. **Instalación:**
   - Instala la extensión gratuita **WAVE Evaluation Tool** desde la Chrome Web Store o complementos de Firefox.
2. **Ejecución:**
   - Inicia tu aplicación local (`http://localhost:3000`).
   - Haz clic en el icono de **WAVE** en la barra de extensiones de tu navegador.
3. **Inspección del Panel Lateral:**
   - En el lado izquierdo de la pantalla se desplegará el panel con el **Summary (Resumen)** de errores.
   - Pestaña **Details**: Muestra la lista de cada error encontrado. Al hacer clic en un error, la pantalla se desplaza y resalta exactamente el botón o texto defectuoso.
   - Pestaña **Contrast**: Muestra un simulador de contraste para verificar si el color del texto y del fondo cumplen con el estándar WCAG AA.

---

### 3.4. Ejemplo Efectivo: Evaluación y Corrección en el Formulario de Citas

#### El Problema detectado por WAVE en BIODENTIS:
Al evaluar el formulario de agendamiento web, WAVE reportó **2 Errores Críticos**:
1. 🔴 *Missing form label:* El campo para ingresar el DNI no tenía una etiqueta vinculada:
   ```html
   <!-- CÓDIGO INCORRECTO DETECTADO POR WAVE -->
   <input type="text" placeholder="Ingresa tu DNI" />
   ```
   *¿Por qué es un error?* Los lectores de pantalla para personas ciegas no leen el `placeholder`, por lo que el usuario no sabe qué dato le están pidiendo.
2. 🔴 *Very low contrast:* El botón "Confirmar Reserva" tenía texto blanco sobre fondo verde lima claro (`ratio 2.1:1`), violando el mínimo requerido de `4.5:1`.

#### La Corrección Efectiva:
```tsx
// CÓDIGO CORREGIDO Y ACCESIBLE (React + Tailwind)
<div className="flex flex-col gap-1.5">
  {/* Etiqueta explícita vinculada mediante htmlFor e id */}
  <label htmlFor="patient-dni" className="text-sm font-medium text-slate-800">
    Documento Nacional de Identidad (DNI)
  </label>
  <input
    id="patient-dni"
    type="text"
    aria-required="true"
    aria-describedby="dni-help"
    className="border border-slate-300 rounded px-3 py-2 text-slate-900"
    placeholder="Ej: 12345678"
  />
  <span id="dni-help" className="text-xs text-slate-600">
    Debe contener 8 dígitos numéricos sin puntos ni guiones.
  </span>
</div>

{/* Botón con contraste accesible ratio > 7:1 */}
<button className="bg-emerald-700 hover:bg-emerald-800 text-white font-semibold py-2 px-4 rounded">
  Confirmar Reserva
</button>
```
Al correr WAVE de nuevo: **0 Errores, 0 Errores de Contraste**.

---

## 4. APACHE JMETER: PRUEBAS DE CARGA, RENDIMIENTO Y CONCURRENCIA

```
┌─────────────────────────────────────────────────────────────────┐
│                         APACHE JMETER                           │
│  Simulación de Carga ────▶ [ 100 Usuarios Concurrentes ]       │
│                                  │                              │
│                                  ▼                              │
│                           POST /api/appointments                │
│                                  │                              │
│  Throughput: 85.4 req/s  │  Avg Time: 142 ms  │  Errors: 0.0%   │
└─────────────────────────────────────────────────────────────────┘
```

### 4.1. ¿Para qué sirve?

**Apache JMeter** es una aplicación de escritorio basada en Java diseñada para medir el rendimiento, simular cargas pesadas de tráfico y comprobar el comportamiento de servidores, APIs y bases de datos bajo condiciones de estrés extremo.

**Diferencia clave:**
- **Lighthouse** prueba la experiencia de **1 solo usuario** en su navegador.
- **JMeter** simula a **cientos o miles de usuarios simultáneos** bombardeando el servidor con peticiones al mismo tiempo.

**Tipos de pruebas que se hacen con JMeter:**
1. **Pruebas de Carga (*Load Testing*):** Verificar cómo responde el sistema ante el tráfico esperado en un día normal (ej: 20 recepcionistas y 50 pacientes navegando).
2. **Pruebas de Estrés (*Stress Testing*):** Aumentar la cantidad de usuarios hasta que el sistema empiece a fallar, para conocer su punto de quiebre.
3. **Pruebas de Concurrencia (*Concurrency Testing*):** Simular que 30 personas intentan agendar el mismo turno al mismo segundo exacto, para comprobar si los candados de base de datos impiden dobles reservas.

---

### 4.2. Conceptos Clave de JMeter

Para usar JMeter, debes conocer sus 5 elementos fundamentales:

1. **Test Plan (Plan de Pruebas):** El contenedor principal de toda la prueba.
2. **Thread Group (Grupo de Hilos / Usuarios):** Define cuántos usuarios virtuales simular:
   - *Number of Threads (Users):* Cantidad de usuarios simultáneos (ej: 50).
   - *Ramp-up Period (seconds):* Tiempo que tarda en encender a todos los usuarios (ej: si son 50 usuarios y ramp-up es 10s, encenderá 5 usuarios nuevos cada segundo).
   - *Loop Count:* Cuántas veces repetirá la prueba cada usuario (ej: 5 veces, o "Infinito").
3. **HTTP Request Sampler (Muestreador HTTP):** Es la petición que hará cada usuario (método `GET`, `POST`, `PATCH`, URL `http://localhost:3000/api/appointments`, cuerpo JSON, etc.).
4. **HTTP Header Manager:** Permite inyectar cabeceras, como `Content-Type: application/json` y el token `Authorization: Bearer <token>`.
5. **Listeners (Receptores de Resultados):** Gráficos y tablas que recopilan los resultados:
   - *View Results Tree:* Muestra cada petición individual con su código de respuesta (200 OK, 409 Conflict, 500 Error).
   - *Summary Report:* Muestra la tabla estadística final con el tiempo promedio de respuesta, percentiles (p90, p95, p99) y porcentaje de error.

---

### 4.3. ¿Cómo se usa?

#### Paso 1: Instalación y Arranque
1. Requiere tener instalado Java (JRE 8 o superior).
2. Descarga Apache JMeter desde `jmeter.apache.org` y descomprímelo.
3. Para abrir la interfaz gráfica, entra a la carpeta `bin` y ejecuta:
   - En Linux / macOS: `./jmeter`
   - En Windows: `jmeter.bat`

#### Paso 2: Creación del Plan de Pruebas en la GUI
1. Clic derecho en **Test Plan** -> *Add* -> *Threads (Users)* -> **Thread Group**.
   - Ajustar: *Number of Threads:* `50`, *Ramp-up:* `5`, *Loop Count:* `1`.
2. Clic derecho en **Thread Group** -> *Add* -> *Sampler* -> **HTTP Request**.
   - *Protocol:* `http`
   - *Server Name or IP:* `localhost`
   - *Port Number:* `3000`
   - *HTTP Method:* `POST`
   - *Path:* `/api/auth/login`
   - *Body Data:* `{"email":"paciente.demo@biodentis.com","password":"Password123!"}`
3. Clic derecho en **Thread Group** -> *Add* -> *Config Element* -> **HTTP Header Manager**.
   - Añadir fila: `Content-Type` = `application/json`
4. Clic derecho en **Thread Group** -> *Add* -> *Listener* -> **Summary Report**.
5. Presionar el botón verde **Start (Play)** en la barra superior.

#### Paso 3: Ejecución en Modo Terminal (Modo no-GUI para Pruebas Reales)
> [!IMPORTANT]
> Nunca se deben correr pruebas de carga reales con la interfaz gráfica de JMeter abierta, ya que consume memoria de tu propia máquina. Se debe guardar el plan como archivo `.jmx` y correrlo desde la consola:

```bash
# Ejecutar prueba en modo headless y generar reporte gráfico HTML
jmeter -n -t Plan_Citas_Biodentis.jmx -l resultados.jtl -e -o ./reporte-jmeter-html/
```
Parámetros explicados:
- `-n`: Modo no-GUI (terminal).
- `-t`: Ruta al archivo del plan de pruebas (`.jmx`).
- `-l`: Archivo de salida de resultados (`.jtl`).
- `-e -o`: Genera un dashboard interactivo completo en HTML en la carpeta indicada.

---

### 4.4. Ejemplo Efectivo: Simulación de Concurrencia en BIODENTIS

#### El Escenario:
Se configuran **50 hilos (threads)** enviando simultáneamente una petición `POST /api/appointments` para reservar el mismo turno: **Dr. Pérez, 30 de Noviembre, 10:00 AM**.

#### Qué esperamos que ocurra:
1. Exactamente **1 petición** debe responder `201 Created` (el primer paciente que ganó el turno).
2. Las restantes **49 peticiones** deben responder `409 Conflict` con el mensaje: `"El odontólogo ya tiene una cita en ese horario"`.
3. **Cero peticiones (0%)** deben responder `500 Internal Server Error`.

#### Análisis de Resultados en el Summary Report de JMeter:

| Sampler | # Samples | Media (ms) | Min (ms) | Max (ms) | 95% Line | Error % | Throughput |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **POST /api/appointments** | 50 | 115 ms | 48 ms | 230 ms | 185 ms | 0.0% * | 32.4/sec |

*\*Nota: En JMeter, una respuesta `409 Conflict` esperada por regla de negocio puede configurarse con una aserción (*Response Assertion*) para que no cuente como falla del servidor, confirmando que la lógica transaccional de PostgreSQL operó con total éxito.*

---

## 5. NORMA INTERNACIONAL ISO/IEC 25010: MODELO DE CALIDAD DE SOFTWARE

```
┌─────────────────────────────────────────────────────────────────┐
│                    MODELO DE CALIDAD ISO/IEC 25010              │
│                                                                 │
│ 1. Adecuación Funcional           5. Fiabilidad                 │
│ 2. Eficiencia de Desempeño        6. Seguridad                  │
│ 3. Compatibilidad                 7. Mantenibilidad             │
│ 4. Usabilidad                     8. Portabilidad               │
└─────────────────────────────────────────────────────────────────┘
```

### 5.1. ¿Para qué sirve y cuál es su origen?

La norma **ISO/IEC 25010** forma parte de la familia de estándares **SQuaRE (*Software Product Quality Requirements and Evaluation*)**. Reemplazó al antiguo estándar ISO/IEC 9126.

Su propósito fundamental es **terminar con la ambigüedad de qué significa "calidad"**. En lugar de que un cliente diga *"quiero que el sistema sea bueno y rápido"*, la norma ISO 25010 descompone la calidad en **8 características cuantitativas y medibles**.

---

### 5.2. Las 8 Características de Calidad del Producto Software

A continuación se detalla cada característica, sus subcaracterísticas y cómo se relacionan con las herramientas de pruebas:

```mermaid
mindmap
  root((ISO/IEC 25010))
    Adecuacion Funcional
      Completitud funcional
      Correccion funcional
      Pertinencia funcional
    Eficiencia de Desempeno
      Comportamiento temporal
      Utilizacion de recursos
      Capacidad
    Compatibilidad
      Coexistencia
      Interoperabilidad
    Usabilidad
      Reconocimiento de adecuacion
      Aprendibilidad
      Operabilidad
      Proteccion contra errores
      Estetica de interfaz
      Accesibilidad
    Fiabilidad
      Madurez
      Disponibilidad
      Tolerancia a fallos
      Recuperabilidad
    Seguridad
      Confidencialidad
      Integridad
      No repudio
      Responsabilidad
      Autenticidad
    Mantenibilidad
      Modularidad
      Reusabilidad
      Analizabilidad
      Modificabilidad
      Comprobabilidad
    Portabilidad
      Adaptabilidad
      Instalabilidad
      Reemplazabilidad
```

#### 1. Adecuación Funcional (*Functional Suitability*)
Grado en que el software proporciona funciones que satisfacen las necesidades declaradas.
* **Completitud funcional:** ¿Están todas las funciones prometidas (agendar, cancelar, historiales)?
* **Corrección funcional:** ¿Los cálculos y resultados son correctos? (Validado con pruebas unitarias en Zod y Mocha).

#### 2. Eficiencia de Desempeño (*Performance Efficiency*)
Rendimiento en relación con la cantidad de recursos utilizados.
* **Comportamiento temporal:** Tiempos de respuesta y velocidad de procesamiento (**Medido con JMeter y Lighthouse**).
* **Utilización de recursos:** Cuánta CPU, memoria RAM y ancho de banda consume.
* **Capacidad:** Cuántos usuarios y transacciones máximas tolera simultáneamente.

#### 3. Compatibilidad (*Compatibility*)
Capacidad de dos o más sistemas para intercambiar información y compartir el mismo entorno de hardware o software.
* **Coexistencia:** Comparte recursos con otros programas sin interferir.
* **Interoperabilidad:** Capacidad de conectarse con otros sistemas (ejemplo: integración de BIODENTIS con el proveedor de correos Resend).

#### 4. Usabilidad (*Usability*)
Facilidad de uso y aprendizaje para los usuarios.
* **Aprendibilidad y Operabilidad:** Qué tan fácil e intuitivo es agendar una cita.
* **Protección contra errores de usuario:** El sistema avisa si faltan datos antes de enviar.
* **Accesibilidad:** Grado en que personas con discapacidad pueden usar el software (**Auditado con WAVE y Lighthouse**).

#### 5. Fiabilidad (*Reliability*)
Capacidad de mantener un nivel de rendimiento bajo condiciones especificadas durante un tiempo determinado.
* **Disponibilidad:** El sistema está operativo cuando se necesita (ej: 99.9% del tiempo).
* **Tolerancia a fallos:** Si el servicio de correos se cae temporalmente, el agendamiento de la cita no se bloquea ni colapsa el sistema.
* **Capacidad de recuperación:** Capacidad de reiniciar y restaurar datos tras un fallo imprevisto.

#### 6. Seguridad (*Security*)
Protección de la información y los datos contra accesos no autorizados o modificaciones maliciosas.
* **Confidencialidad:** Solo las personas autorizadas leen los datos (ej: **RBAC**, donde la recepcionista no puede leer notas médicas).
* **Integridad:** Los datos no se alteran de forma fraudulenta (**Firmas JWT y transacciones de base de datos**).
* **No repudio y Responsabilidad:** Registro inmutable de auditoría (**`AuditLog`** que guarda quién hizo cada acción).
* **Autenticidad:** Verificación de identidad con **Bcrypt**.

#### 7. Mantenibilidad (*Maintainability*)
Efectividad y facilidad con la que el software puede ser modificado por los programadores.
* **Modularidad:** El sistema está dividido en módulos independientes (`modules/auth`, `modules/appointments`).
* **Reusabilidad:** Componentes compartidos (`packages/shared-types`, `packages/ui`).
* **Comprobabilidad (*Testability*):** Facilidad para escribir pruebas automatizadas.

#### 8. Portabilidad (*Portability*)
Facilidad con la que el software puede ser transferido de un entorno a otro.
* **Adaptabilidad:** Funciona en Linux, Windows, macOS y dispositivos móviles.
* **Instalabilidad:** Facilidad para desplegarse mediante contenedores **Docker** y orquestación con Turborepo.

---

### 5.3. ¿Cómo se usa en un Proyecto Real?

Para aplicar la norma ISO/IEC 25010 en un proyecto, se siguen 4 pasos sistemáticos:

```mermaid
graph LR
    Paso1["1. Definir Requisitos de Calidad<br/>(Seleccionar características)"] --> Paso2["2. Establecer Métricas Cuantitativas<br/>(¿Cómo se mide?)"]
    Paso2 --> Paso3["3. Diseñar y Ejecutar Pruebas<br/>(Lighthouse, WAVE, JMeter)"]
    Paso3 --> Paso4["4. Evaluar Criterios de Aceptación<br/>(Aprobado / Requiere cambios)"]
```

1. **Definir Requisitos de Calidad:** Seleccionar qué características son críticas para el negocio (en BIODENTIS: Seguridad, Adecuación Funcional, Usabilidad/Accesibilidad y Eficiencia).
2. **Definir Métricas Cuantitativas:** Asignar números concretos a cada atributo:
   - *Rendimiento:* LCP < 2.5s; Tiempo de respuesta API < 200ms para 50 usuarios concurrentes.
   - *Accesibilidad:* 0 errores WCAG AA en WAVE.
   - *Seguridad:* 100% de contraseñas hasheadas con Bcrypt 12 rondas; RBAC en el 100% de endpoints privados.
3. **Ejecutar las Pruebas:** Correr las herramientas correspondientes.
4. **Validar Criterios de Aceptación:** Si alguna métrica no se cumple, el software no se libera a producción.

---

### 5.4. Ejemplo Efectivo: Matriz de Trazabilidad ISO 25010 en BIODENTIS

A continuación se muestra cómo se mapea la calidad del sistema BIODENTIS según el estándar ISO/IEC 25010:

| Característica ISO 25010 | Subcaracterística | Requisito Específico en BIODENTIS | Herramienta / Método de Prueba | Criterio de Aceptación |
| :--- | :--- | :--- | :--- | :--- |
| **Adecuación Funcional** | Completitud y Corrección | Un paciente solo puede reservar citas con >24h de anticipación y en bloques libres del doctor. | Pruebas Unitarias (`Mocha` + `Zod`) | 100% de pruebas funcionales de negocio aprobadas. |
| **Eficiencia de Desempeño** | Comportamiento Temporal | La página web de inicio y reserva debe cargar en menos de 2.5 segundos en dispositivos móviles. | **Google Lighthouse** | Puntuación de Performance >= 90 / 100; LCP < 2.5s. |
| **Eficiencia de Desempeño** | Capacidad y Concurrencia | El endpoint `POST /api/appointments` debe soportar 50 peticiones concurrentes sin colapsar. | **Apache JMeter** | 0% de errores 500; tiempo de respuesta p95 < 300 ms. |
| **Usabilidad** | Accesibilidad | Pacientes con discapacidad visual o daltonismo deben poder navegar y reservar turnos. | **WAVE** | 0 Errores críticos de accesibilidad y 0 Errores de contraste (WCAG AA). |
| **Seguridad** | Confidencialidad | Personal de recepción no debe poder consultar las notas clínicas de pacientes (Regla 403). | Pruebas de Integración de API | Respuestas HTTP `403 Forbidden` ante intentos de acceso no autorizados. |
| **Seguridad** | Integridad y Autenticidad | Contraseñas protegidas y sesiones blindadas contra robo. | Pruebas de Seguridad (Code Review) | Algoritmo Bcrypt (12 rondas), JWT con Refresh Token en Cookie `HttpOnly`. |
| **Mantenibilidad** | Modularidad y Testabilidad | Separación estricta entre capas Controller, Service y Repository en un monorepo ordenado. | Turborepo / Linter (`eslint`) | 0 errores de arquitectura circular; compilación modular exitosa. |
| **Portabilidad** | Adaptabilidad e Instalabilidad | El sistema debe poder desplegarse de manera idéntica en cualquier servidor mediante contenedores. | **Docker** (`docker-compose.yml`) | Despliegue automático de PostgreSQL y aplicación web funcional con un solo comando. |

---

## 6. RESUMEN COMPARATIVO DE HERRAMIENTAS Y CHECKLIST DE CALIDAD

Para tener una visión panorámica clara de cuándo utilizar cada herramienta:

| Herramienta | ¿Qué tipo de prueba realiza? | ¿Sobre qué actúa? | ¿Cuándo se utiliza? | Salida / Entregable |
| :--- | :--- | :--- | :--- | :--- |
| **Google Lighthouse** | Auditoría no funcional (Rendimiento, SEO, PWA, Best Practices) | El navegador del cliente (Front-End) | Al finalizar el desarrollo de una pantalla o antes de publicar cambios visuales | Reporte con puntuaciones (0-100) y métricas Core Web Vitals (LCP, INP, CLS) |
| **WAVE** | Auditoría de Accesibilidad (Inclusión, WCAG 2.1) | La interfaz de usuario e interacción accesible | Durante el diseño y maquetación de formularios y componentes visuales | Mapa visual sobre la página con iconos de errores, contrastes y estructura ARIA |
| **Apache JMeter** | Pruebas de Carga, Estrés, Concurrencia y Resistencia | Los servidores y endpoints de la API (Back-End y Base de Datos) | En fases de pre-producción para dimensionar la infraestructura del servidor | Gráficos de Throughput (req/s), tiempos de respuesta (p95) y tasa de errores (%) |
| **ISO/IEC 25010** | Marco / Estándar de Gestión y Evaluación de Calidad | Todo el producto software (procesos, arquitectura y código) | Desde la definición de requisitos hasta la entrega y certificación final | Matriz de Calidad y Criterios de Aceptación cuantitativos |

---

*Documento técnico formativo creado para el equipo del proyecto BIODENTIS.*  
*Archivo de referencia: `GUIA_PRUEBAS_CALIDAD_ISO25010.md`.*
