# GUÍA INTEGRAL DE ESTUDIO — SISTEMA BIODENTIS
> **Centro Odontológico BIODENTIS: Plataforma Web Centralizada de Citas e Historial Clínico**  
> *Documento pedagógico estructurado para comprender la funcionalidad, arquitectura, código fuente, módulos y conceptos tecnológicos clave.*

---

## ÍNDICE DE CONTENIDOS

1. [¿Qué es BIODENTIS y qué problema resuelve?](#1-qué-es-biodentis-y-qué-problema-resuelve)
   - 1.1. La analogía del consultorio tradicional vs. BIODENTIS
   - 1.2. Los 4 Actores Principales del Sistema (Roles)
2. [Glosario Fundamental: Conceptos Técnicos "En Cristiano"](#2-glosario-fundamental-conceptos-técnicos-en-cristiano)
   - 2.1. ¿Qué es un Monorepo?
   - 2.2. ¿Qué es un Monolito (Monolito Modular vs. Microservicios)?
   - 2.3. ¿Qué es un Token y qué es JWT (JSON Web Token)?
   - 2.4. ¿Por qué existen dos tokens: Access Token vs. Refresh Token?
   - 2.5. ¿Qué es Bcrypt ("bycrypto") y el Hashing de Contraseñas?
   - 2.6. ¿Qué es un ORM y qué hace Prisma?
   - 2.7. ¿Qué es PostgreSQL y por qué es una Base de Datos Relacional?
   - 2.8. ¿Qué es Zod y por qué validamos datos?
   - 2.9. ¿Qué es RBAC (Control de Acceso Basado en Roles)?
   - 2.10. ¿Qué es Concurrencia y Transacciones ACID?
3. [Inventario de Herramientas y Dependencias (La Carpeta node_modules)](#3-inventario-de-herramientas-y-dependencias-la-carpeta-node_modules)
   - 3.1. ¿Qué representa la carpeta `node_modules`?
   - 3.2. Tabla Maestra de Dependencias y Tecnologías Instaladas
4. [Arquitectura y Estructura del Código en BIODENTIS](#4-arquitectura-y-estructura-del-código-en-biodentis)
   - 4.1. Mapa de Navegación de Carpetas
   - 4.2. El Patrón de Tres Capas: Controller -> Service -> Repository
5. [Desglose Módulo por Módulo con Código Explicado](#5-desglose-módulo-por-módulo-con-código-explicado)
   - 5.1. Módulo de Autenticación y Seguridad (`modules/auth` y `lib/auth.ts`)
   - 5.2. Módulo de Citas Médicas (`modules/appointments`)
   - 5.3. Módulo de Disponibilidad y Horarios (`modules/availability`)
   - 5.4. Módulo de Historial Clínico (`modules/clinical-records`)
   - 5.5. Módulo de Sala de Espera y Dashboard (`modules/dashboard`)
   - 5.6. Módulo de Directorio de Pacientes y Odontólogos (`patients` y `dentists`)
   - 5.7. Módulo de Sillones y Unidades Dentales (`dental-units`)
   - 5.8. Módulo de Auditoría Inmutable (`modules/audit`)
   - 5.9. Módulo de Almacenamiento de Archivos (`modules/storage`)
   - 5.10. Módulo de Correos Electrónicos (`modules/email-templates` y `lib/email`)
6. [El Viaje Completo de una Cita Odontológica (Flujo de Inicio a Fin)](#6-el-viaje-completo-de-una-cita-odontológica-flujo-de-inicio-a-fin)
7. [Guía Rápida de Preguntas y Respuestas para Estudiar](#7-guía-rápida-de-preguntas-y-respuestas-para-estudiar)

---

## 1. ¿QUÉ ES BIODENTIS Y QUÉ PROBLEMA RESUELVE?

### 1.1. La analogía del consultorio tradicional vs. BIODENTIS

Imagina una clínica dental tradicional sin un sistema informático:
- Las citas se anotan en un **cuaderno de papel**. Si dos recepcionistas atienden a dos personas a la vez, pueden anotar a dos pacientes para el mismo doctor a las 4:00 PM (lo que se llama **doble agendamiento** o conflicto).
- Cuando llega un paciente de urgencia con dolor intenso, nadie sabe qué doctor está libre o qué sillón está desocupado.
- Los historiales médicos están en carpetas físicas. Cualquier persona que pase por la recepción podría abrir la carpeta y leer diagnósticos privados de los pacientes.
- Los pacientes olvidan sus citas porque nadie les envía un recordatorio automático.

**BIODENTIS** es una plataforma web creada para solucionar todos estos problemas de forma centralizada:
1. **Evita que dos personas reserven el mismo turno al mismo segundo**: El sistema bloquea el horario automáticamente mediante candados en la base de datos.
2. **Protege la privacidad médica**: Una recepcionista puede cobrar o agendar, pero el sistema le prohíbe terminantemente abrir las notas médicas o diagnósticos del paciente.
3. **Gestiona la clínica en vivo**: Cuenta con una "Sala de Espera Virtual" donde se sabe cuándo llegó el paciente, si pasó a triaje, si está sentado en el sillón o si ya terminó su atención.
4. **Envía recordatorios automáticos por correo**: Agradecimientos de registro, confirmaciones de reserva y alertas 24 horas antes de la cita.

---

### 1.2. Los 4 Actores Principales del Sistema (Roles)

En el código del sistema (`packages/shared-types/src/index.ts` y en la base de datos), existen exactamente 4 roles de usuario:

```mermaid
graph TD
    User["Usuario en BIODENTIS"] --> PATIENT["PATIENT (Paciente)"]
    User --> RECEPTIONIST["RECEPTIONIST (Recepcionista)"]
    User --> DENTIST["DENTIST (Odontólogo/Doctor)"]
    User --> ADMIN["ADMIN (Administrador)"]
```

| Rol en el Código | ¿Quién es en la vida real? | ¿Qué puede hacer en el sistema? | ¿Qué tiene PROHIBIDO hacer? |
| :--- | :--- | :--- | :--- |
| **`PATIENT`** | El paciente / cliente de la clínica. | Ver servicios y precios, reservar citas por la web, ver su historial médico personal, reprogramar/cancelar su cita (si falta más de 24 horas). | Ver citas de otros pacientes, ver notas clínicas ajenas, agendar directamente citas ya confirmadas. |
| **`RECEPTIONIST`** | La persona encargada de la recepción y atención telefónica/presencial. | Agendar citas presenciales directas, confirmar o rechazar solicitudes pendientes, marcar llegada a la sala de espera (check-in), reasignar doctores. | **ESTRICTAMENTE PROHIBIDO:** Ver o editar notas clínicas e historiales médicos (da error 403 Forbidden). |
| **`DENTIST`** | El odontólogo / doctor especialista. | Ver su agenda de pacientes confirmados, llamar al paciente al sillón dental, redactar notas médicas, diagnósticos y altas. | Ver citas en estado PENDING, agendar citas por la web, alterar configuraciones globales o tarifas. |
| **`ADMIN`** | El director de la clínica o administrador del sistema. | Control total: crear usuarios, fijar tarifas, configurar sillones dentales, ver reportes de cancelaciones y el registro de auditoría inmutable. | No redacta notas de evolución médica (eso es exclusivo del acto médico del odontólogo). |

---

## 2. GLOSARIO FUNDAMENTAL: CONCEPTOS TÉCNICOS "EN CRISTIANO"

Esta sección traduce los términos que suelen confundir a quienes no vienen del mundo del desarrollo de software.

---

### 2.1. ¿Qué es un Monorepo?

* **La analogía cotidiana**: Imagina una empresa que tiene un manual de marca, un catálogo de productos y una tienda física. En lugar de tener cada manual guardado en oficinas distintas en diferentes ciudades (donde si actualizas un precio en una oficina, la otra sigue con el precio viejo), la empresa guarda **todas sus carpetas bajo un mismo gran archivador central**.
* **En el desarrollo web**: Un **Monorepo** (*Monolithic Repository*) es un único repositorio de código (un solo proyecto de Git) que contiene múltiples aplicaciones y librerías que trabajan juntas.
* **¿Cómo se aplica en BIODENTIS?**
  Si miras la raíz del proyecto, verás:
  ```
  BIODENTISgit/
  ├── apps/
  │   └── web/                   ← La aplicación web (Next.js)
  ├── packages/
  │   ├── shared-types/          ← Tipos e interfaces comunes
  │   ├── shared-validators/     ← Reglas de validación Zod
  │   ├── ui/                    ← Botones y componentes visuales
  │   └── eslint-config/         ← Reglas de calidad de código
  ├── pnpm-workspace.yaml        ← Dice qué carpetas forman el monorepo
  └── turbo.json                 ← Turborepo (gestiona la compilación rápida)
  ```
  **¿Cuál es la gran ventaja?**
  Si cambias la definición de una cita en `packages/shared-types`, tanto la pantalla visual como el servidor se enteran inmediatamente, sin necesidad de compilar o subir paquetes a internet por separado.

---

### 2.2. ¿Qué es un Monolito (Monolito Modular vs. Microservicios)?

* **La analogía cotidiana**:
  * **Microservicios**: Es como un centro comercial donde la carnicería, la panadería y la verdulería son 10 tiendas distintas, cada una con su propio dueño, su propia caja registradora y su propia factura. Si la red de la carnicería se cae, no puedes pagar.
  * **Monolito**: Es un supermercado donde todo está bajo el mismo techo. Entras, tomas el pan, la carne y pagas en una sola caja.
* **En BIODENTIS**:
  BIODENTIS es un **Monolito Modular Full-Stack**. 
  - ¿Por qué es un **Monolito**? Porque la parte visual (Frontend) y la lógica del servidor (Backend / API) viven juntas dentro del framework **Next.js** y se despliegan como una sola unidad.
  - ¿Por qué es **Modular**? Porque dentro de `apps/web/modules/`, el código no está mezclado en un archivo gigante desordenado, sino separado por áreas limpias: citas (`appointments`), dentistas (`dentists`), historias clínicas (`clinical-records`), autenticación (`auth`), etc.

---

### 2.3. ¿Qué es un Token y qué es JWT (JSON Web Token)?

* **La analogía cotidiana**: Imagina que vas a un parque de diversiones o a un hotel todo incluido. En la entrada muestras tu documento de identidad una sola vez. En lugar de pedirte tu pasaporte en cada montaña rusa o en cada bar, te colocan una **pulsera sellada e infalsificable**. Cada vez que pides una bebida, el mesero mira tu pulsera, ve tu color y sabe al instante quién eres y qué privilegios tienes sin tener que llamar a la administración central.
* **¿Qué es un Token?**: En computación, un *token* es una cadena de texto cifrada o firmada digitalmente que representa tu identidad y permisos después de haber iniciado sesión.
* **¿Qué es JWT?**: Significa *JSON Web Token*. Es un formato estándar de token compuesto por 3 partes separadas por puntos (`xxxxx.yyyyy.zzzzz`):
  1. **Header (Encabezado)**: Indica con qué algoritmo criptográfico fue firmado (por ejemplo, HMAC-SHA256).
  2. **Payload (Carga útil)**: Contiene los datos no secretos (ej: `sub: "id-del-usuario"`, `role: "PATIENT"`, fecha en que caduca).
  3. **Signature (Firma Digital)**: Es el "sello notarial". El servidor toma el Header, el Payload y una clave secreta que solo él conoce (`JWT_ACCESS_SECRET`) y crea una firma matemática. Si un atacante cambia su rol de `PATIENT` a `ADMIN` en el payload, la firma se rompe y el servidor rechaza la petición de inmediato.

---

### 2.4. ¿Por qué existen dos tokens: Access Token vs. Refresh Token?

En BIODENTIS se utiliza un esquema de seguridad de **Doble Token**:

```mermaid
sequenceDiagram
    autonumber
    actor Usuario
    participant Navegador as Navegador Web
    participant Servidor as Servidor BIODENTIS
    participant BD as Base de Datos

    Usuario->>Navegador: Ingresa email y contraseña
    Navegador->>Servidor: POST /api/auth/login
    Servidor->>Servidor: Valida credenciales con Bcrypt
    Servidor->>BD: Guarda hash del Refresh Token
    Servidor-->>Navegador: 1. Access Token (15 min) en memoria<br/>2. Refresh Token (7 días) en Cookie HttpOnly
    Note over Navegador,Servidor: El usuario navega 15 minutos sin problemas
    Navegador->>Servidor: Petición con Access Token expirado
    Servidor-->>Navegador: Error 401 (Token Expirado)
    Navegador->>Servidor: POST /api/auth/refresh (envía Cookie automáticamente)
    Servidor->>BD: Verifica que el Refresh Token no haya sido usado ni revocado
    Servidor->>BD: Invalida el Refresh Token anterior y genera uno nuevo (Rotación)
    Servidor-->>Navegador: Nuevo Access Token + Nuevo Refresh Token
```

1. **Access Token (Token de Acceso)**:
   - **Duración**: Muy corta (**15 minutos**).
   - **Función**: Se envía en cada clic o petición HTTP dentro del encabezado `Authorization: Bearer <token>`.
   - **¿Por qué dura tan poco?** Porque si alguien interceptara este token en una red Wi-Fi pública, solo le serviría por un máximo de 15 minutos antes de volverse inútil.
2. **Refresh Token (Token de Renovación)**:
   - **Duración**: Larga (**7 días**).
   - **Almacenamiento**: Se guarda en una **Cookie segura `HttpOnly`**. `HttpOnly` significa que ningún código malicioso de JavaScript (como un ataque XSS) puede leerla desde el navegador.
   - **Rotación y Detección de Robo**: Cada vez que se usa el Refresh Token para pedir un nuevo Access Token, el servidor **lo destruye y entrega uno nuevo**. Si un atacante intenta usar un Refresh Token viejo que ya fue reemplazado, el sistema asume que hubo un robo de sesión e inmediatamente **cierra todas las sesiones de ese usuario en todos sus dispositivos**.

---

### 2.5. ¿Qué es Bcrypt ("bycrypto") y el Hashing de Contraseñas?

*El usuario en su consulta mencionó "bycrypto". El nombre técnico de la librería es **Bcrypt**.*

* **La analogía cotidiana**: Imagina una **licuadora de carne**. Puedes meter un trozo de carne, encenderla y obtienes carne molida. Pero **es físicamente imposible meter la carne molida de regreso para reconstruir el trozo original**. Además, si le agregas una pizca de sal especial antes de licuar, el resultado es totalmente único.
* **¿Por qué NO se guardan las contraseñas reales?**
  Si un administrador o un hacker accede a la base de datos y las contraseñas estuvieran escritas tal cual (por ejemplo, `MiClaveSegura123`), el hacker tendría acceso a las cuentas de todos. Por eso, **NUNCA se guardan contraseñas en texto plano**.
* **¿Cómo funciona Bcrypt?**
  1. **El Salt (Sal)**: Bcrypt genera una cadena aleatoria única para cada usuario (la "sal").
  2. **El Hash (Resumen criptográfico)**: Combina la contraseña del usuario con la sal y le aplica un algoritmo matemático repetidas veces (en BIODENTIS se usan **12 rondas de costo**).
  3. **El resultado**: En la base de datos se guarda algo como:
     `$2b$12$e8J4G7rQZ...`
  4. **¿Cómo se hace el Login entonces?**
     Cuando el usuario escribe de nuevo su contraseña al iniciar sesión, Bcrypt toma la contraseña escrita, le aplica la misma sal y verifica si el hash resultante coincide con el que estaba guardado. Si coincide, la contraseña es correcta, **¡sin que el servidor haya necesitado saber jamás cuál era la contraseña original!**

---

### 2.6. ¿Qué es un ORM y qué hace Prisma?

* **La analogía cotidiana**: Imagina que tienes una base de datos que solo habla un idioma antiguo llamado SQL. Si los programadores tuvieran que escribir manualmente frases largas en SQL para cada consulta, cometerían errores ortográficos y de seguridad. Un **ORM** (*Object-Relational Mapping*) es un **traductor universal**: te permite hablar en código limpio de JavaScript/TypeScript, y el ORM se encarga de traducirlo a SQL perfecto.
* **En BIODENTIS**: Se utiliza **Prisma ORM**.
  En lugar de escribir:
  ```sql
  SELECT * FROM appointments WHERE dentist_id = '123' AND date = '2026-11-30';
  ```
  En el código de BIODENTIS escribimos:
  ```typescript
  await prisma.appointment.findMany({
    where: { dentistId: '123', date: new Date('2026-11-30') }
  });
  ```
  Prisma garantiza que no haya inyecciones de SQL (un tipo de ataque cibernético común) y autocompleta el código con tipos seguros.

---

### 2.7. ¿Qué es PostgreSQL y por qué es una Base de Datos Relacional?

* **¿Qué es PostgreSQL?**: Es el motor donde se guardan de forma permanente todos los datos del sistema (usuarios, doctores, citas, historiales).
* **¿Por qué es Relacional?**: Porque los datos no están aislados en listas sueltas, sino conectados mediante **relaciones estrictas** (como tablas de Excel conectadas entre sí):
  - Una **Cita** (`Appointment`) pertenece a un **Paciente** (`User`) y a un **Odontólogo** (`Dentist`).
  - Si intentas crear una cita con un doctor que no existe, la base de datos rechaza la operación para no corromper la información.

---

### 2.8. ¿Qué es Zod y por qué validamos datos?

* **La analogía cotidiana**: Imagina un guardia de seguridad a la entrada de un avión que revisa que tu maleta no pese más de 23 kg y que tu pasaporte no esté vencido. Si algo está mal, no te deja subir al avión.
* **En BIODENTIS**: **Zod** es la librería que define los esquemas de validación (ubicados en `packages/shared-validators/src/schemas.ts`).
  Antes de que una petición llegue a la base de datos, Zod comprueba:
  - ¿El email tiene formato real de correo?
  - ¿La contraseña tiene al menos 8 caracteres?
  - ¿La fecha tiene formato `AAAA-MM-DD`?
  - ¿La hora de inicio es anterior a la hora de fin?
  Si el usuario envía datos basura o maliciosos, Zod detiene la petición en milisegundos y devuelve un mensaje de error amigable.

---

### 2.9. ¿Qué es RBAC (Control de Acceso Basado en Roles)?

Significa *Role-Based Access Control*. Es la política que decide quién tiene la llave de cada habitación:
- Si un usuario con rol `PATIENT` intenta llamar a la ruta `/api/users` (que sirve para ver todos los usuarios del sistema), el guardia del servidor (`requireRole`) lo detiene y le responde: **403 Forbidden (Prohibido)**.
- Si una `RECEPTIONIST` intenta consultar `/api/clinical-records/123`, el sistema bloquea la petición inmediatamente para resguardar el secreto médico profesional.

---

### 2.10. ¿Qué es Concurrencia y Transacciones ACID?

* **El problema de la concurrencia**: Imagina que el Dr. Pérez tiene libre el viernes a las 10:00 AM. A las 09:59:58 AM, dos pacientes distintos hacen clic exactamente al mismo tiempo en el botón "Reservar 10:00 AM".
* **La solución en BIODENTIS (Transacciones ACID con Prisma)**:
  En `apps/web/modules/appointments/schedule-transaction.repository.ts`, el sistema envuelve la reserva en una transacción protegida (`prisma.$transaction`). La base de datos atiende al primer paciente, bloquea temporalmente el registro en la base de datos, confirma la reserva y cuando el segundo intento entra una milésima de segundo después, el sistema detecta que el horario ya fue ocupado y le devuelve el error: `"El horario seleccionado ya no está disponible"`. Así se garantiza **cero dobles citas**.

---

## 3. INVENTARIO DE HERRAMIENTAS Y DEPENDENCIAS (LA CARPETA node_modules)

### 3.1. ¿Qué representa la carpeta `node_modules`?

Cuando descargas un proyecto de internet, los programadores no suben todo el código ajeno porque pesaría cientos de megabytes o gigabytes. En su lugar, dejan una "lista de compras" en los archivos `package.json`.

Cuando se ejecuta el comando `pnpm install`, la computadora descarga todas esas librerías externas y las deposita en la carpeta **`node_modules`**. 
> [!NOTE]
> La carpeta `node_modules` contiene código de terceros ya probado y empaquetado. No es necesario modificarla ni estudiarla archivo por archivo. Solo necesitamos conocer **qué herramientas contiene y qué trabajo cumple cada una**.

---

### 3.2. Tabla Maestra de Dependencias y Tecnologías Instaladas

A continuación se detallan todas las librerías instaladas en BIODENTIS (obtenidas de los `package.json` del monorepo):

| Herramienta / Paquete | Categoría | ¿Para qué sirve en BIODENTIS? |
| :--- | :--- | :--- |
| **`next` (v16)** | Framework Web Full-Stack | Es el "esqueleto" de toda la aplicación web. Controla las páginas visuales (React) y las rutas de la API del servidor bajo la arquitectura App Router. |
| **`react` y `react-dom` (v19)** | Biblioteca de Interfaz de Usuario | Permite crear botones interactivos, formularios dinámicos, tablas, modales y el calendario visual de citas. |
| **`@prisma/client` y `prisma` (v6)** | ORM (Acceso a Base de Datos) | Se comunica con la base de datos PostgreSQL, genera las tablas a partir del archivo `schema.prisma` y ejecuta consultas seguras. |
| **`bcrypt`** | Seguridad Criptográfica | Aplica un hash unidireccional con sal a las contraseñas de los usuarios para que nunca se almacenen en texto plano. |
| **`jsonwebtoken` (JWT)** | Autenticación y Sesiones | Crea y firma matemáticamente los tokens de acceso (`accessToken`) y de renovación (`refreshToken`) de los usuarios. |
| **`zod`** | Validación de Datos | Asegura que toda información ingresada por un usuario (emails, fechas, horas, motivos) cumpla estrictamente con las reglas de negocio. |
| **`@tanstack/react-query` (v5)** | Gestión de Peticiones y Caché | En el navegador, se encarga de pedir datos al servidor (por ejemplo, la lista de citas del día) y guardarlos en memoria para que la aplicación cargue al instante sin parpadear. |
| **`tailwindcss` (v4)** | Diseño y Estilos Visuales | Sistema de diseño moderno que permite estilizar la web (colores, sombras, márgenes, bordes redondeados) directamente en los componentes. |
| **`lucide-react`** | Iconografía | Provee cientos de iconos vectoriales modernos (calendario, candado, estetoscopio, usuario, campana de notificación, etc.). |
| **`next-themes`** | Apariencia | Permite alternar la interfaz entre Modo Claro (Light) y Modo Oscuro (Dark). |
| **`resend`** | Proveedor de Envío de Correos | Servicio en la nube para enviar correos electrónicos reales a los pacientes. |
| **`@react-email/components`** | Maquetación de Correos | Permite diseñar los correos de bienvenida, recordatorio y cancelación usando componentes modernos de React. |
| **`sharp`** | Procesamiento de Imágenes | Procesa, recorta y optimiza a alta velocidad las fotos de perfil y fotos de los odontólogos para que pesen poco y carguen rápido. |
| **`turbo` (Turborepo)** | Orquestador de Monorepo | Administra la compilación inteligente del proyecto; si un paquete no cambió, reutiliza el resultado previo para acelerar el desarrollo. |
| **`typescript` (v5)** | Lenguaje con Tipado Estático | Extensión de JavaScript que previene errores tontos de programación avisando en tiempo real si intentas acceder a una propiedad inexistente. |
| **`mocha` y `selenium-webdriver`** | Pruebas Automatizadas | Permiten probar de forma simulada que el inicio de sesión, la reserva de citas y las rutas funcionen sin fallas. |
| **`tsx`** | Ejecutor TypeScript | Permite correr scripts de desarrollo y pruebas en TypeScript directamente desde la terminal sin compilar manualmente. |

---

## 4. ARQUITECTURA Y ESTRUCTURA DEL CÓDIGO EN BIODENTIS

### 4.1. Mapa de Navegación de Carpetas

El proyecto está organizado de la siguiente manera:

```
BIODENTISgit/
│
├── apps/
│   └── web/                               ← APLICACIÓN PRINCIPAL (Next.js 16)
│       ├── app/                           ← Rutas visuales y Endpoints de API
│       │   ├── (auth)/                    ← Pantallas públicas: login, register, forgot-password
│       │   ├── (dashboard)/               ← Pantallas privadas: dashboard, appointments, patients, etc.
│       │   ├── api/                       ← Rutas de Backend (POST /api/auth/login, GET /api/appointments...)
│       │   └── page.tsx                   ← Página de inicio (Landing Page)
│       │
│       ├── modules/                       ← EL CEREBRO DEL NEGOCIO (Modular Monolith)
│       │   ├── auth/                      ← Lógica de inicio de sesión, registro y tokens
│       │   ├── appointments/              ← Lógica de reservas, cancelaciones y reasignaciones
│       │   ├── availability/              ← Cálculo de horas libres y excepciones de calendario
│       │   ├── clinical-records/          ← Fichas médicas e historiales de pacientes
│       │   ├── dashboard/                 ← Sala de espera, KPIs e indicadores en vivo
│       │   ├── dental-units/              ← Control de sillones y equipamiento médico
│       │   ├── dentists/                  ← Perfiles médicos y colegiaturas
│       │   ├── patients/                  ← Directorio y códigos #PAC de pacientes
│       │   ├── service-catalog/           ← Tratamientos, duración y tarifas
│       │   ├── storage/                   ← Subida de imágenes a disco o AWS S3
│       │   └── audit/                     ← Bitácora inmutable de acciones
│       │
│       ├── lib/                           ← Herramientas auxiliares compartidas en web
│       │   ├── auth.ts                    ← Creación y verificación de JWTs y Cookies
│       │   ├── prisma.ts                  ← Conexión única con la base de datos
│       │   ├── middleware.ts              ← Verificador de roles (RBAC)
│       │   └── rate-limit.ts              ← Bloqueo contra ataques de fuerza bruta
│       │
│       ├── components/                    ← Componentes visuales reutilizables (Botones, Tablas, Modales)
│       ├── emails/                        ← Plantillas de correo electrónico
│       └── prisma/                        ← Esquema relacional de la Base de Datos (schema.prisma)
│
└── packages/                              ← LIBRERÍAS INTERNAS COMPARTIDAS
    ├── shared-types/                      ← Enums e interfaces TypeScript (ej: Role, AppointmentStatus)
    ├── shared-validators/                 ← Esquemas Zod que validan los formularios y peticiones
    └── ui/                                ← Biblioteca base de estilos y componentes UI
```

---

### 4.2. El Patrón de Tres Capas: Controller -> Service -> Repository

Cada funcionalidad en BIODENTIS sigue una división muy limpia y ordenada inspirada en las mejores prácticas de la ingeniería de software:

```mermaid
graph LR
    Peticion["1. Petición del Usuario (HTTP)"] --> Controller["2. API Route (Controller)<br/>apps/web/app/api/..."]
    Controller --> Service["3. Service (Lógica del Negocio)<br/>apps/web/modules/.../*.service.ts"]
    Service --> Repository["4. Repository (Acceso a Datos)<br/>apps/web/modules/.../*.repository.ts"]
    Repository --> BaseDatos[("5. PostgreSQL (Prisma)")]
```

1. **La Capa de Ruta / Controlador (`app/api/.../route.ts`)**:
   - Es el "recepcionista". Recibe la petición del usuario por internet, verifica con el middleware si el usuario tiene permiso (RBAC) y le entrega los datos al servicio.
2. **La Capa de Servicio (`*.service.ts`)**:
   - Es el "cerebro". Aplica las reglas del negocio: verifica si el paciente tiene más de 24 horas de anticipación para cancelar, comprueba si el doctor trabaja ese día, calcula el costo total, etc.
3. **La Capa de Repositorio (`*.repository.ts`)**:
   - Es el "archivador". Habla directamente con Prisma para leer o escribir en las tablas de PostgreSQL. No decide reglas de negocio, solo guarda y extrae información.

---

## 5. DESGLOSE MÓDULO POR MÓDULO CON CÓDIGO EXPLICADO

A continuación, revisamos los fragmentos de código más importantes del sistema y su explicación detallada.

---

### 5.1. Módulo de Autenticación y Seguridad (`modules/auth` y `lib/auth.ts`)

#### ¿Cómo se crean los tokens JWT en el código?
En el archivo [auth.ts](file:///home/zaku/Documentos/BIODENTISgit/apps/web/lib/auth.ts#L19-L55):

```typescript
// apps/web/lib/auth.ts
export function generateAccessToken(userId: string, sessionId: string): string {
  const jti = crypto.randomUUID(); // Identificador único de este token
  return jwt.sign(
    { sub: userId, jti, sid: sessionId }, 
    JWT_ACCESS_SECRET, 
    { expiresIn: "15m" } // Expira en solo 15 minutos por seguridad
  );
}

export function setRefreshTokenCookie(response: NextResponse, token: string): NextResponse {
  response.cookies.set("refresh_token", token, {
    httpOnly: true, // ¡Clave! JavaScript en el navegador NO puede tocar esta cookie
    secure: process.env.NODE_ENV === "production", // Solo por HTTPS en producción
    sameSite: "strict", // Evita ataques CSRF de sitios externos
    path: "/",
    maxAge: 7 * 24 * 60 * 60, // Dura 7 días
  });
  return response;
}
```
**Explicación sencilla**:  
- `generateAccessToken`: Crea una credencial pequeña con vigencia de 15 minutos firmada con la clave secreta del servidor.
- `setRefreshTokenCookie`: Guarda el token de renovación de 7 días dentro de una cookie blindada (`httpOnly: true`), evitando que ladrones de contraseñas puedan sustraerla mediante scripts maliciosos.

#### ¿Cómo se inicia sesión y se valida la contraseña con Bcrypt?
En el archivo [auth.service.ts](file:///home/zaku/Documentos/BIODENTISgit/apps/web/modules/auth/auth.service.ts#L52-L88):

```typescript
// apps/web/modules/auth/auth.service.ts
async login(data: unknown) {
  // 1. Zod valida que venga un email y password válidos
  const parsed = LoginSchema.parse(data);

  // 2. Buscamos al usuario en la base de datos por su email
  const user = await this.authRepository.findUserByEmail(parsed.email);
  if (!user || !user.isActive) {
    throw new AuthenticationError("Credenciales inválidas");
  }

  // 3. Bcrypt compara la contraseña enviada con el hash guardado
  const valid = await bcrypt.compare(parsed.password, user.passwordHash);
  if (!valid) {
    throw new AuthenticationError("Credenciales inválidas");
  }

  // 4. Si es válida, generamos ambos tokens (Access + Refresh)
  const { token: refreshToken, jti } = generateRefreshToken(user.id);
  const accessToken = generateAccessToken(user.id, jti);
  
  // 5. Guardamos el hash del refresh token en la base de datos
  await this.authRepository.createRefreshToken({
    jti,
    tokenHash: hashToken(refreshToken),
    userId: user.id,
    expiresAt: new Date(Date.now() + 7 * 24 * 60 * 60 * 1000),
  });

  return { user, accessToken, refreshToken };
}
```
**Explicación sencilla**:  
Fíjate en la línea `bcrypt.compare(parsed.password, user.passwordHash)`. El servidor jamás sabe cuál es la contraseña en texto claro; solo le pregunta a la librería matemática `bcrypt` si la contraseña ingresada produce el mismo resultado que la firma registrada.

---

### 5.2. Módulo de Citas Médicas (`modules/appointments`)

El corazón de BIODENTIS es la gestión de citas. Una cita pasa por varios estados a lo largo de su vida:

```mermaid
stateDiagram-v2
    [*] --> PENDING: Solicitada por Paciente en la Web
    [*] --> CONFIRMED: Agendada en Recepción / Aprobada
    PENDING --> CONFIRMED: Recepción la confirma
    PENDING --> CANCELLED: Rechazada o cancelada (>24h)
    CONFIRMED --> CANCELLED: Cancelada con motivo
    CONFIRMED --> COMPLETED: Atendida por el Odontólogo
    CONFIRMED --> NO_SHOW: El paciente nunca llegó
    COMPLETED --> [*]
    CANCELLED --> [*]
    NO_SHOW --> [*]
```

#### ¿Cómo se previene el agendamiento conflictivo?
En el archivo [appointment.service.ts](file:///home/zaku/Documentos/BIODENTISgit/apps/web/modules/appointments/appointment.service.ts#L61-L80) y [appointment.repository.ts](file:///home/zaku/Documentos/BIODENTISgit/apps/web/modules/appointments/appointment.repository.ts#L18-L52):

```typescript
// apps/web/modules/appointments/appointment.repository.ts
private async requireFreeSlot(
  tx: Prisma.TransactionClient,
  dentistId: string,
  date: Date,
  startTime: string,
  endTime: string,
  excludeId?: string
): Promise<void> {
  // Comprueba que el odontólogo no tenga ya otra cita cruzada en ese rango horario
  const conflict = await tx.appointment.findFirst({
    where: {
      dentistId,
      date,
      startTime: { lt: endTime }, // Que empiece antes de que termine la nueva
      endTime: { gt: startTime },   // Que termine después de que empiece la nueva
      status: { not: "CANCELLED" },// Las canceladas liberan el espacio
      ...(excludeId ? { id: { not: excludeId } } : {}),
    },
    select: { id: true },
  });

  if (conflict) {
    throw new ScheduleConflictError("El odontólogo ya tiene una cita en ese horario");
  }
}
```
**Explicación sencilla**:  
El repositorio calcula si el intervalo horario choca con alguna cita activa preexistente. Además, si el doctor tiene una excepción médica (por ejemplo, vacaciones o permiso), el sistema tampoco permite apartar ese espacio.

---

### 5.3. Módulo de Disponibilidad y Horarios (`modules/availability`)

* **Horario Semanal**: Cada dentista tiene configurado en la base de datos qué días de la semana atiende (0 = Domingo, 1 = Lunes, etc.) y en qué horario (ejemplo: `09:00` a `13:00` y `14:00` a `18:00`).
* **Bloques y Duración**: Cuando un paciente selecciona un tratamiento (por ejemplo, "Profilaxis y Limpieza Dental", que dura 45 minutos), el servicio de disponibilidad calcula los bloques libres en múltiplos exactos de tiempo, descartando los que ya fueron ocupados.
* **Excepciones de Calendario (`schedule_exceptions`)**: Permite a la clínica o al doctor registrar feriados nacionales, días de capacitación o mantenimiento de sillones para inhabilitar turnos automáticamente.

---

### 5.4. Módulo de Historial Clínico (`modules/clinical-records`)

Este módulo maneja los expedientes clínicos de los pacientes.

#### La Regla de Privacidad de Recepción (403 Forbidden)
En el archivo [route-access.ts](file:///home/zaku/Documentos/BIODENTISgit/apps/web/lib/route-access.ts#L7-L17):

```typescript
// apps/web/lib/route-access.ts
export const ROUTE_ROLES: Readonly<Record<string, readonly Role[]>> = {
  "/dashboard": [Role.ADMIN, Role.RECEPTIONIST, Role.DENTIST],
  "/appointments": [Role.ADMIN, Role.RECEPTIONIST, Role.DENTIST, Role.PATIENT],
  "/patients": [Role.ADMIN, Role.RECEPTIONIST, Role.DENTIST],
  // ¡ATENCIÓN!: RECEPTIONIST NO está en la lista de clinical-records
  "/clinical-records": [Role.ADMIN, Role.DENTIST, Role.PATIENT],
  ...
};
```
**Explicación sencilla**:  
Para cumplir con la legislación sanitaria sobre secreto médico, la recepcionista tiene prohibido ingresar a `/clinical-records`. Si intenta entrar forzando la URL o haciendo una petición manual a la API, el sistema verifica su rol y le deniega el paso con un error `403 Forbidden`. Los pacientes solo pueden ver sus propias notas, mientras que los odontólogos solo pueden ver las de los pacientes a quienes ellos atienden.

---

### 5.5. Módulo de Sala de Espera y Dashboard (`modules/dashboard`)

El sistema cuenta con un monitor en vivo para gestionar el flujo físico de los pacientes que acuden a la clínica:

```mermaid
graph LR
    Llegada["1. NOT_ARRIVED<br/>(Aún no llega)"] --> CheckIn["2. WAITING<br/>(En sala de espera)"]
    CheckIn --> Triaje["3. TRIAGE<br/>(Evaluación de dolor)"]
    Triaje --> Sillon["4. IN_CHAIR<br/>(Sentado en el sillón)"]
    Sillon --> Finalizado["5. DONE<br/>(Atención finalizada)"]
```

- **Triaje de Dolor y Prioridad**: Si un paciente llega con una hemorragia dental o dolor agudo insoportable, se categoriza como `EMERGENCY` o `URGENT`, pasando al tope de la lista en el monitor de atención.
- **Llamador al Sillón**: El odontólogo presiona un botón en su pantalla que cambia el estado a `IN_CHAIR` y registra la hora exacta en que el paciente ingresó al gabinete.

---

### 5.6. Módulo de Directorio de Pacientes y Odontólogos (`patients` y `dentists`)

- **Código Único de Paciente (`#PAC-XXXX`)**: A cada paciente se le asigna un código identificador visible único generado automáticamente (ej: `#PAC-1082`). Esto facilita ubicarlo en la recepción sin tener que depender exclusivamente de su documento de identidad.
- **Ficha de Odontólogo**: Registra el número de colegiatura profesional, universidad de egreso, especialidad (Endodoncia, Ortodoncia, Odontopediatría, etc.) y el sillón predeterminado donde atiende habitualmente.

---

### 5.7. Módulo de Sillones y Unidades Dentales (`dental-units`)

Las clínicas dentales cuentan con equipamiento físico costoso llamado **Unidades Dentales** (o sillones dentales).
- El sistema modela los tipos de unidad:
  - `SILLON`: Para atención y revisiones generales.
  - `QUIRURGICO`: Para cirugías maxilofaciales e implantes complejos.
  - `RADIOLOGICO`: Para radiografías periapicales y panorámicas.
- Estados de la unidad: `ACTIVE` (operativo), `MAINTENANCE` (en reparación/limpieza), `INACTIVE` (deshabilitado). Si un sillón entra a mantenimiento, el sistema no permite agendar citas en él.

---

### 5.8. Módulo de Auditoría Inmutable (`modules/audit`)

En el ámbito médico, es obligatorio por ley saber **quién hizo qué, cuándo y por qué**.
Cada vez que:
- Se cancela una cita,
- Se reasigna un paciente de un doctor a otro,
- Se modifica la fecha de un turno, o
- Se desactiva un usuario,

Se crea una fila en la tabla `AuditLog`:
- `userId`: El ID de quien ejecutó la acción.
- `action`: Código de la acción (ej: `APPOINTMENT_REASSIGNED`).
- `resourceType` y `resourceId`: La entidad modificada (ej: `Appointment`, `uuid-1234`).
- `details`: El motivo obligatorio que la recepcionista tuvo que escribir.

---

### 5.9. Módulo de Almacenamiento de Archivos (`modules/storage`)

Permite subir avatares de pacientes y fotos de los odontólogos para mostrarlas en la página pública:
- Cuenta con dos controladores intercambiables (Drivers):
  1. **Driver Local**: Guarda las fotos en el disco duro del servidor (`apps/web/uploads/`).
  2. **Driver S3**: Guarda las fotos en la nube de Amazon Web Services (AWS S3) para entornos productivos con alta demanda.
- Antes de guardar cualquier imagen, la librería **`sharp`** la procesa, la recorta a un tamaño cuadrado perfecto y la convierte a formato `.webp` (un formato que pesa hasta un 80% menos que un PNG o JPEG convencional).

---

### 5.10. Módulo de Correos Electrónicos (`modules/email-templates` y `lib/email`)

- Utiliza la API de **Resend** para despachar correos.
- Las plantillas se construyen con código React (`apps/web/emails/`):
  - `welcome.tsx`: Mensaje de bienvenida tras el registro.
  - `appointment-confirmation.tsx`: Confirmación con fecha, hora, nombre del doctor y dirección.
  - `appointment-reminder.tsx`: Recordatorio automático 24 horas antes.
  - `appointment-cancelled.tsx`: Notificación de cancelación informando el motivo.
- Un proceso programado (**Cron Job**) consulta periódicamente la base de datos para detectar las citas del día siguiente y enviar los recordatorios de manera 100% desatendida.

---

## 6. EL VIAJE COMPLETO DE UNA CITA ODONTOLÓGICA (FLUJO DE INICIO A FIN)

Para consolidar tu aprendizaje, veamos qué ocurre exactamente en la vida real y en el código desde el momento en que un paciente decide atenderse:

```mermaid
sequenceDiagram
    autonumber
    actor P as Paciente
    participant Web as Portal Web BIODENTIS
    participant API as API REST & Services
    participant DB as Base de Datos (PostgreSQL)
    actor R as Recepción
    actor D as Odontólogo

    P->>Web: 1. Selecciona "Limpieza Dental" y busca al Dr. Pérez
    Web->>API: GET /api/public/dentists & /api/catalog
    API-->>Web: Devuelve horarios disponibles (slots libres)
    P->>Web: 2. Elige Viernes 10:00 AM y envía su reserva
    Web->>API: POST /api/appointments (con Access Token)
    API->>DB: Guarda la cita en estado PENDING
    API-->>P: Cita solicitada con éxito
    Note over R,DB: La cita aparece en la bandeja de recepción
    R->>Web: 3. Recepción revisa el turno y presiona "Confirmar Cita"
    Web->>API: PATCH /api/appointments/[id] (status: CONFIRMED)
    API->>DB: Actualiza estado a CONFIRMED
    API-->>P: Se envía correo automático de confirmación
    Note over P,D: Llega el viernes de la atención
    P->>R: 4. El paciente llega a la clínica física
    R->>Web: Marca "Check-in" en la Sala de Espera (WAITING)
    D->>Web: 5. El doctor ve al paciente en su pantalla y presiona "Llamar a Sillón" (IN_CHAIR)
    D->>D: Realiza la limpieza dental en el sillón 2
    D->>Web: 6. Redacta la nota clínica y receta médica
    Web->>API: POST /api/clinical-records
    API->>DB: Guarda diagnóstico vinculado a la cita
    D->>Web: 7. Presiona "Completar Cita" (COMPLETED)
    API->>DB: Cita finalizada con éxito
```

---

## 7. GUÍA RÁPIDA DE PREGUNTAS Y RESPUESTAS PARA ESTUDIAR

Si tienes una evaluación, presentación o examen sobre este proyecto, estas son las preguntas clave que debes dominar:

### 1. ¿Por qué BIODENTIS es un Monorepo y a la vez un Monolito?
* **Es un Monorepo** a nivel de **código fuente**: porque en un solo repositorio de Git conviven múltiples paquetes (`apps/web`, `packages/shared-types`, `packages/shared-validators`, `packages/ui`) orquestados con Turborepo y pnpm workspaces.
* **Es un Monolito** a nivel de **ejecución**: porque el Frontend y el Backend están integrados dentro de Next.js y se ejecutan y despliegan juntos como un solo servicio web coordinado, sin requerir 10 servidores independientes de microservicios.

---

### 2. ¿Qué pasa si un usuario malicioso cambia su rol de "PATIENT" a "ADMIN" en su token JWT?
El token será rechazado automáticamente por el servidor con un error `401 Unauthorized`.  
**¿Por qué?** Porque el token está protegido por una **Firma Digital (Signature)** basada en una clave secreta que solo conoce el servidor. Al modificar cualquier letra o dato del token, la firma matemática ya no coincide con el contenido y el servidor detecta inmediatamente que fue adulterado.

---

### 3. ¿Por qué usamos dos tokens (Access Token y Refresh Token) en lugar de uno solo?
Para maximizar la seguridad sin perjudicar la comodidad del usuario:
- El **Access Token** viaja en cada petición HTTP, pero dura solo **15 minutos**. Si un atacante lo intercepta, el daño es mínimo porque expira casi de inmediato.
- El **Refresh Token** dura **7 días** y se guarda en una cookie segura con candado `HttpOnly`, invisible para scripts maliciosos. Cada vez que se usa, se destruye y se genera uno nuevo (rotación). Si un token viejo intenta usarse de nuevo, el sistema detecta un posible ataque y cierra todas las sesiones del usuario.

---

### 4. ¿Por qué no guardamos la contraseña tal cual en la base de datos?
Porque si la base de datos fuera vulnerada o filtrada, los atacantes tendrían acceso inmediato a las cuentas de todos los usuarios. Con **Bcrypt**, aplicamos una función matemática unidireccional con sal (*salt*) de 12 rondas que convierte la contraseña en un hash irreversible. Nadie (ni siquiera los dueños o programadores de BIODENTIS) puede saber cuál es la contraseña real.

---

### 5. ¿Por qué la recepcionista no puede ver las notas clínicas del paciente?
Por una estricta política de **privacidad y confidencialidad médica (RBAC)**. Los diagnósticos, enfermedades de base y notas de tratamiento constituyen datos médicos sensibles que por ley solo deben ser accesibles por el odontólogo tratante y el propio paciente. La recepcionista solo gestiona aspectos administrativos (horarios, estados de asistencia, asignación de sillones). Si intenta acceder a `/clinical-records`, el sistema arroja `403 Forbidden`.

---

### 6. ¿Cómo se evita que dos personas reserven el mismo turno al mismo segundo?
A través de **Transacciones ACID** con Prisma en la base de datos (`prisma.$transaction`). La consulta verifica en una sola operación atómica si existe alguna cita no cancelada que se cruce en ese rango de horas con el mismo doctor o sillón. Si entra una segunda petición idéntica una milésima de segundo después, la base de datos rechaza la segunda y emite un `ScheduleConflictError`.

---

### 7. ¿Por qué usamos Zod si ya estamos usando TypeScript?
- **TypeScript** solo protege el código **mientras el programador escribe** (en tiempo de compilación). Una vez que el programa se ejecuta en producción, TypeScript desaparece.
- **Zod** protege la aplicación **en tiempo de ejecución real**. Cuando un usuario real por internet envía datos a través de un formulario o una llamada a la API, Zod analiza cada campo en vivo y garantiza que los tipos, longitudes y formatos sean seguros antes de procesarlos.

---

*Fin del documento de estudio.*  
*Diseñado para el equipo y estudiantes del proyecto BIODENTIS.*
