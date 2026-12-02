# MANUAL DEL SISTEMA — BIODENTIS
## Plataforma Integral de Gestión Odontológica, Citas e Historial Clínico

---

### Control del Documento

| Versión | Fecha | Estado | Audiencia |
| :--- | :--- | :--- | :--- |
| **1.0.0** | Noviembre 2026 | Versión Oficial de Operación | Administradores, Recepcionistas, Odontólogos, Pacientes y Personal de Soporte Técnico TI |

---

## ÍNDICE GENERAL

1. [Introducción y Generalidades del Sistema](#1-introducción-y-generalidades-del-sistema)
   - 1.1. Propósito y Objetivos
   - 1.2. Alcance Funcional
   - 1.3. Arquitectura Tecnológica
   - 1.4. Requisitos de Hardware y Software
2. [Modelo de Seguridad y Control de Accesos (RBAC)](#2-modelo-de-seguridad-y-control-de-accesos-rbac)
   - 2.1. Perfiles de Usuario y Matriz de Permisos
   - 2.2. Seguridad de Sesiones y Tokens JWT
   - 2.3. Trazabilidad y Registro de Auditoría Inmutable
3. [Módulo de Autenticación y Acceso al Sistema](#3-módulo-de-autenticación-y-acceso-al-sistema)
   - 3.1. Inicio de Sesión (Login)
   - 3.2. Registro Público de Nuevos Pacientes
   - 3.3. Recuperación y Restablecimiento Seguro de Contraseña
   - 3.4. Cierre de Sesión y Gestión de Sesiones Activas
4. [Portal Público y Landing Page Institucional](#4-portal-público-y-landing-page-institucional)
   - 4.1. Estructura y Navegación Principal
   - 4.2. Explorador de Servicios y Lista de Precios
   - 4.3. Directorio Médico y Especialistas
   - 4.4. Horarios y Estado de Apertura en Vivo
   - 4.5. Ubicación y Canales de Contacto Directo
5. [Panel de Control Operativo (Dashboard)](#5-panel-de-control-operativo-dashboard)
   - 5.1. Indicadores Clave de Desempeño (KPIs) en Tiempo Real
   - 5.2. Sala de Espera Virtual y Triaje de Pacientes
   - 5.3. Llamador al Sillón Dental
   - 5.4. Agenda Operativa del Día
   - 5.5. Monitor de Insumos Clínicos y Stock Crítico
6. [Módulo de Gestión Integral de Citas (Appointments)](#6-módulo-de-gestión-integral-de-citas-appointments)
   - 6.1. Ciclo de Vida y Estados de una Cita
   - 6.2. Agendamiento Web para Pacientes (Triaje de Síntomas)
   - 6.3. Registro Presencial y Telefónico por Recepción
   - 6.4. Bandeja de Citas Pendientes: Aprobación y Rechazo Motivado
   - 6.5. Reprogramación de Citas y Política Restrictiva de 24 Horas
   - 6.6. Reasignación de Odontólogo y Auditoría de Cambios
   - 6.7. Gestión de Solicitudes y Protocolo de Cancelación
7. [Módulo de Historial Clínico y Notas de Evolución](#7-módulo-de-historial-clínico-y-notas-de-evolución)
   - 7.1. Privacidad y Confidencialidad de Datos Médicos
   - 7.2. Registro de Nota Clínica y Diagnóstico (Odontólogo)
   - 7.3. Consulta de Historial Clínico por el Paciente
   - 7.4. Consulta de Expedientes Clínicos por el Personal Médico
   - 7.5. Bloqueo de Acceso a Recepción (Regla de Confidencialidad 403)
8. [Módulo de Directorio y Gestión de Pacientes](#8-módulo-de-directorio-y-gestión-de-pacientes)
   - 8.1. Búsqueda y Filtrado por DNI y Nombre
   - 8.2. Código Identificador Único de Paciente (#PAC)
   - 8.3. Alta Manual de Pacientes en Recepción
   - 8.4. Edición de Datos y Desactivación con Justificación de Auditoría
   - 8.5. Exportación de Base de Datos de Pacientes
9. [Módulo de Catálogo y Gestión Médica (Odontólogos)](#9-módulo-de-catálogo-y-gestión-médica-odontólogos)
   - 9.1. Especialidades Odontológicas
   - 9.2. Catálogo de Tratamientos y Procedimientos Clínicos
   - 9.3. Ficha de Odontólogo, Colegiatura y Sillón Predeterminado
   - 9.4. Matriz Semanal de Disponibilidad y Horarios de Atención
10. [Módulo de Administración de Usuarios del Sistema](#10-módulo-de-administración-de-usuarios-del-sistema)
    - 10.1. Directorio General de Usuarios
    - 10.2. Alta de Personal Clínico y Administrativo
    - 10.3. Suspensión y Desactivación Lógica de Usuarios
11. [Módulo de Configuración General del Sistema (Administrador)](#11-módulo-de-configuración-general-del-sistema-administrador)
    - 11.1. Información Institucional de la Clínica
    - 11.2. Administración de Sillones y Unidades Dentales
    - 11.3. Calendario de Excepciones, Feriados y Bloqueos
    - 11.4. Plantillas de Correo Electrónico y Automatizaciones
    - 11.5. Políticas de Seguridad, Parámetros JWT y Sesiones
    - 11.6. Visor de Auditoría Inmutable (AuditLog)
12. [Módulo de Reportes y Analítica](#12-módulo-de-reportes-y-analítica)
    - 12.1. Reporte de Citas y Asistencia
    - 12.2. Reporte de Reasignaciones de Odontólogo
    - 12.3. Panel de Análisis de Cancelaciones
    - 12.4. Automatizaciones en Segundo Plano (Cron Job de Recordatorios 24h)
13. [Módulo de Perfil Personal (Mi Perfil)](#13-módulo-de-perfil-personal-mi-perfil)
    - 13.1. Edición de Datos de Contacto y Teléfonos
    - 13.2. Carga y Recorte de Fotografía de Perfil / Avatar
    - 13.3. Cambio Seguro de Contraseña con Medidor de Fortaleza
    - 13.4. Auditoría y Cierre Remoto de Dispositivos Conectados
14. [Manual Técnico de Instalación, Operación y Despliegue](#14-manual-técnico-de-instalación-operación-y-despliegue)
    - 14.1. Variables de Entorno (.env)
    - 14.2. Despliegue de Base de Datos con Docker y PostgreSQL
    - 14.3. Migraciones Prisma y Carga de Semillas (Seed)
    - 14.4. Estrategia de Copias de Respaldo y Restauración
    - 14.5. Preguntas Frecuentes y Solución de Problemas (Troubleshooting)

---

## 1. INTRODUCCIÓN Y GENERALIDADES DEL SISTEMA

### 1.1. Propósito y Objetivos
**BIODENTIS** es una solución web integral diseñada específicamente para optimizar la gestión operativa, asistencial y administrativa de un centro odontológico especializado. Su objetivo primordial es centralizar el ciclo de vida del paciente: desde su primera interacción informativa en el portal público, pasando por el triaje y agendamiento inteligente de citas, hasta la atención clínica en sillón, registro de notas de diagnóstico, gestión de unidades dentales e inventario crítico.

### 1.2. Alcance Funcional
El sistema contempla las siguientes dimensiones operativas:
- **Atención al Paciente:** Reserva web intuitiva con cuestionario de triaje de dolor, consulta de historial clínico propio, gestión autónoma de citas (>24h).
- **Operación de Recepción:** Agendamiento de citas, control de sala de espera en tiempo real, confirmación de citas en línea, reprogramar alguna cita o asignar profesionales odontologos.
- **Práctica Odontológica:** Agenda personal enfocada en pacientes confirmados, llamado directo al sillón, triaje clínico, registro estructurado de evoluciones médicas.
- **Gestión Directiva y TI:** Administración de personal médico, tarifas y catálogo de servicios, configuración de sillones/unidades, excepciones de calendario y auditoría inmutable.

### 1.3. Arquitectura Tecnológica
BIODENTIS ha sido desarrollado bajo un modelo monorepo modular de alto rendimiento:
- **Frontend & Backend (Full-Stack):** Next.js 16 (App Router), React 19, TypeScript 5.
- **Estilos e Interfaz de Usuario:** Tailwind CSS v4, sistema de color perceptual OKLCH, diseño responsivo móvil/escritorio con accesibilidad WAI-ARIA.
- **Capa de Datos:** PostgreSQL 15+, Prisma ORM 6 con modelado relacional estricto, índices optimizados y transacciones ACID.
- **Gestión de Estado y Servidor:** TanStack React Query v5.
- **Validaciones:** Zod schemas unificados en paquetes compartidos (`@biodentis/shared-validators`).
- **Seguridad:** Tokens JWT (Access Token de 15 minutos en memoria/cabecera y Refresh Token de 7 días almacenado en cookie `HttpOnly`, `SameSite=Lax`, rotativo con detección de reuso), hashes de contraseña con `bcrypt` (12 rondas).

```
┌─────────────────────────────────────────────────────────────┐
│                    CLIENTE WEB / NAVEGADOR                 
│         (React 19, Tailwind CSS v4, TanStack Query)         
└──────────────────────────────┬──────────────────────────────┘
                               │ HTTPS / JSON / Cookies HttpOnly
┌──────────────────────────────▼──────────────────────────────┐
│                    NEXT.JS 16 APP ROUTER                   
│   ┌──────────────────────────────────────────────────────┐  
│   │  Rutas UI: /(auth), /(dashboard), /page.tsx         
│   ├──────────────────────────────────────────────────────┤  
│   │  API REST: /api/auth, /api/appointments, /api/...    
│   ├──────────────────────────────────────────────────────┤  
│   │  Control de Acceso (RBAC) & Middleware de Sesión     
│   └──────────────────────────┬───────────────────────────┘  
└──────────────────────────────┼──────────────────────────────┘
                               │ Prisma ORM Client
┌──────────────────────────────▼──────────────────────────────┐
│                   BASE DE DATOS POSTGRESQL                  
│       Tablas relacionales: users, dentists, appointments,   
│       clinical_records, dental_units, schedule_exceptions   
└─────────────────────────────────────────────────────────────┘
```

### 1.4. Requisitos de Hardware y Software

#### Requisitos para Estaciones de Trabajo (Clientes / Usuarios)
- **Navegadores Soportados:** Google Chrome (versión 110+), Mozilla Firefox (115+), Microsoft Edge (110+), Safari (16+).
- **Resolución de Pantalla:** Mínima recomendada 1280x720 (totalmente adaptado para tablets y teléfonos móviles).
- **Conectividad:** Conexión a Internet de banda ancha estable (mínimo 5 Mbps).

#### Requisitos para el Servidor de Aplicación y Base de Datos
- **Sistema Operativo:** Linux (Ubuntu Server 22.04 LTS o superior recomendado), macOS o Windows con WSL2.
- **Procesador:** CPU de 2 núcleos mínimo (4 núcleos recomendados para producción).
- **Memoria RAM:** 4 GB mínimo (8 GB recomendados en entornos de alta concurrencia).
- **Almacenamiento:** 20 GB de espacio disponible en disco SSD.
- **Entorno de Ejecución:** Node.js v20.x o superior, gestor de paquetes `pnpm` v9.x, motor Docker v24+ (opcional para contenedores).

---

## 2. MODELO DE SEGURIDAD Y CONTROL DE ACCESOS (RBAC)

### 2.1. Perfiles de Usuario y Matriz de Permisos
BIODENTIS implementa un control de acceso basado en roles (Role-Based Access Control - RBAC) en dos niveles: en el Middleware/Rutas de navegación y en los controladores de la API REST.

| Módulo / Funcionalidad                |   Paciente (`PATIENT`)    | Recepcionista (`RECEPTIONIST`) |          Odontólogo (`DENTIST`)          |    Administrador (`ADMIN`)    |
| :------------------------------------ | :-----------------------: | :----------------------------: | :--------------------------------------: | :---------------------------: |
| **Portal Público y Catálogo**         |          Lectura          |            Lectura             |                 Lectura                  |    Lectura / Configuración    |
| **Dashboard Operativo & KPIs**        |         Denegado          |        Acceso Completo         |             Acceso Completo              |        Acceso Completo        |
| **Sala de Espera y Triaje**           |         Denegado          |  Operación (Check-in/Llegada)  |        Operación (Llamar Sillón)         |          Supervisión          |
| **Agendar Cita en Línea (Web)**       |    Solo Citas Propias     |   No aplica (usa presencial)   |                 Denegado                 |           Denegado            |
| **Registro Cita Presencial/Teléfono** |         Denegado          |    Cita Directa Confirmada     |                 Denegado                 |    Cita Directa Confirmada    |
| **Bandeja de Citas Pendientes**       |         Denegado          |      Confirmar / Rechazar      |         Denegado (No ve PENDING)         |          Supervisión          |
| **Visualización de Agenda**           |    Solo Citas Propias     |   Todas las Citas y Doctores   | Solo Citas Propias (CONFIRMED/COMPLETED) |  Todas las Citas y Doctores   |
| **Reprogramar / Cancelar Cita**       | Sí (>24h de anticipación) |   Sí (En cualquier momento)    |               No permitido               |   Sí (En cualquier momento)   |
| **Reasignación de Odontólogo**        |         Denegado          |  Sí (Requiere motivo escrito)  |               No permitido               | Sí (Requiere motivo escrito)  |
| **Completar Cita & Dar Alta**         |         Denegado          |            Denegado            |         Sí (Exclusivo asignado)          |       Sí (Supervisión)        |
| **Registrar Ficha / Nota Clínica**    |         Denegado          |            Denegado            |         Sí (Solo sus pacientes)          |       Denegado (Médico)       |
| **Consultar Historial Clínico**       |   Solo Propio (Lectura)   | **BLOQUEADO (403 Forbidden)**  |         Solo Pacientes Atendidos         |     Supervisión Auditoría     |
| **Directorio de Pacientes**           |         Denegado          | Consulta y Alta Administrativa |             Consulta Médica              |  Acceso Total / Exportación   |
| **Catálogo de Servicios y Precios**   |       Consulta Web        |            Consulta            |                 Consulta                 | Creación / Edición / Tarifas  |
| **Personal Médico y Disponibilidad**  |       Consulta Web        |      Consulta de Horarios      |             Consulta Propia              |    Configuración Integral     |
| **Gestión de Sillones / Unidades**    |         Denegado          |     Consulta de Asignación     |          Consulta de Asignación          | Configuración y Mantenimiento |
| **Excepciones de Horario / Feriados** |         Denegado          |            Denegado            |                 Denegado                 |    Configuración Integral     |
| **Reportes y Auditoría (AuditLog)**   |         Denegado          |            Denegado            |                 Denegado                 |         Acceso Total          |

> [!IMPORTANT]
> **Regla de Privacidad Médica Estricta:** El rol `RECEPTIONIST` tiene **estrictamente prohibido** el acceso a los historiales y notas clínicas de los pacientes. Cualquier intento de consulta directa a las rutas o endpoints clínicos por parte de personal administrativo responderá de forma automática con un error de seguridad `403 Forbidden`.

### 2.2. Seguridad de Sesiones y Tokens JWT
1. **Access Token:** Token firmado con algoritmo HMAC-SHA256 y clave de 256 bits, con vigencia corta de **15 minutos**. Se utiliza para autorizar cada solicitud HTTP.
2. **Refresh Token:** Token de larga duración (**7 días**) almacenado exclusivamente en una cookie segura con directivas:
   - `HttpOnly`: Inaccesible desde JavaScript en el navegador (protección contra ataques XSS).
   - `SameSite=Lax`: Protección contra ataques de falsificación de petición en sitios cruzados (CSRF).
   - `Secure`: Transmisión únicamente sobre canales HTTPS en entornos productivos.
3. **Rotación Automática y Detección de Robo:** Cada vez que el cliente renueva el Access Token, el Refresh Token actual queda invalidado y se emite uno nuevo. Si un Refresh Token ya revocado intenta ser utilizado, el sistema detecta de inmediato una posible interceptación maliciosa y revoca de forma automática **todas las sesiones activas** de ese usuario.

### 2.3. Trazabilidad y Registro de Auditoría Inmutable
Toda operación sensible dentro del sistema (cambios de estado de citas, reasignación de doctores, altas y bajas de pacientes, modificación de horarios y cancelaciones) genera de manera síncrona un registro en la tabla `AuditLog`. Dicho registro almacena:
- `userId`: Identificador del usuario que ejecutó la acción.
- `action`: Acción normalizada (`APPOINTMENT_REASSIGNED`, `PATIENT_UPDATED`, `EXCEPTION_CREATED`, etc.).
- `resourceType` y `resourceId`: Entidad afectada.
- `details`: Descripción textual, motivo auditado o carga útil del cambio.
- `createdAt`: Marca de tiempo precisa generada por el motor de base de datos.

---

## 3. MÓDULO DE AUTENTICACIÓN Y ACCESO AL SISTEMA

### 3.1. Inicio de Sesión (Login)
Permite a todos los actores del sistema (Pacientes, Recepcionistas, Odontólogos y Administradores) autenticarse de manera segura.

[modulo_de_login: Captura de pantalla de la interfaz de inicio de sesión de BIODENTIS con campos de correo electrónico, contraseña con visibilidad conmutable, botón Iniciar Sesión y accesos a registro y recuperación]

#### Pasos para Iniciar Sesión:
1. Acceda a la URL del sistema (`https://tudominio.com/login` o haga clic en **Ingresar** desde la barra superior de la página principal).
2. Ingrese su correo electrónico registrado (ejemplo: `paciente@biodentis.com`, `admin@biodentis.com`).
3. Ingrese su contraseña. Puede hacer clic en el ícono de visualización (ojo) para verificar los caracteres ingresados.
4. Presione el botón **Iniciar Sesión**.
5. El sistema validará sus credenciales. Si los datos son correctos:
   - Los usuarios con rol `PATIENT` serán dirigidos automáticamente a la sección **Citas** (`/appointments`).
   - El personal de clínica (`ADMIN`, `RECEPTIONIST`, `DENTIST`) será dirigido al **Panel de Control** (`/dashboard`).

> [!NOTE]
> Por políticas de seguridad, si los datos no coinciden, el sistema mostrará siempre el mensaje genérico: *"Email o contraseña incorrectos"*, evitando revelar si el correo existe o no en la base de datos.

---

### 3.2. Registro Público de Nuevos Pacientes
Permite a personas particulares registrarse para agendar sus consultas de forma autónoma.

[modulo_de_registro: Captura de pantalla del formulario de registro de nuevos pacientes con campos de nombres, apellidos, correo, contraseña con medidor de robustez y confirmación]

#### Reglas de Negocio del Registro:
- El registro público está **reservado única y exclusivamente para el rol Paciente (`PATIENT`)**.
- Los roles de personal médico y administrativo (`DENTIST`, `RECEPTIONIST`, `ADMIN`) **nunca** pueden crearse mediante este formulario; son dados de alta exclusivamente por un Administrador desde el módulo interno.
- La contraseña debe contener al menos 8 caracteres, combinando mayúsculas, minúsculas y números.
- No se permiten correos electrónicos duplicados.

#### Pasos para Registrarse:
1. Desde la pantalla de Login, haga clic en el enlace **¿No tienes una cuenta? Regístrate aquí** (o navegue a `/register`).
2. Complete los campos obligatorios: Nombres, Apellidos, Correo Electrónico y Contraseña.
3. Confirme la contraseña para evitar errores de digitación.
4. Haga clic en **Crear Cuenta**. Al completarse, su sesión se iniciará automáticamente y podrá solicitar su primera evaluación.

---

### 3.3. Recuperación y Restablecimiento Seguro de Contraseña
En caso de extravío u olvido de credenciales, el sistema provee un mecanismo de auto-recuperación seguro por correo electrónico.

[modulo_de_recuperacion_contrasena: Captura de pantalla del formulario de solicitud de restablecimiento de contraseña mediante correo electrónico y pantalla de ingreso de nueva clave con token]

#### Pasos para la Recuperación:
1. En la pantalla de login, presione **¿Olvidaste tu contraseña?** (`/forgot-password`).
2. Digite el correo electrónico asociado a su cuenta y pulse **Enviar enlace de recuperación**.
3. Si la cuenta existe, el sistema generará un token criptográfico de un solo uso con vigencia de **1 hora** y enviará un mensaje por correo electrónico con un enlace seguro.
4. Abra su bandeja de entrada, ubique el correo de BIODENTIS y haga clic en **Restablecer Contraseña**.
5. Se abrirá la página `/reset-password?token=...`. Ingrese su nueva clave, confírmela y presione **Actualizar Contraseña**.
6. El token quedará invalidado y podrá ingresar inmediatamente con su nueva credencial.

---

### 3.4. Cierre de Sesión y Gestión de Sesiones Activas
- **Cierre Rápido:** Para salir del sistema, haga clic en el botón **Cerrar Sesión** ubicado en la parte inferior del menú lateral izquierdo.
- **Cierre Remoto:** En caso de haber iniciado sesión en dispositivos compartidos o sospechosos, acceda al módulo **Mi Perfil** (`/profile`) y use la opción **Cerrar otras sesiones** para revocar el acceso a todos los navegadores excepto el actual.

---

## 4. PORTAL PÚBLICO Y LANDING PAGE INSTITUCIONAL

La interfaz pública de BIODENTIS es la carta de presentación del centro odontológico y está disponible sin necesidad de autenticación previa.

[modulo_de_landing_page: Captura de pantalla completa de la página de inicio institucional con encabezado, llamado a la acción principal, indicadores de confianza, fotos del consultorio y acceso al agendamiento]

### 4.1. Estructura y Navegación Principal
El portal institucional se compone de los siguientes bloques estratégicos:
1. **Encabezado Institucional:** Logotipo oficial, acceso directo a Inicio, Servicios, Especialistas, Horarios, Contacto y botón de acceso a la plataforma privada.
2. **Sección Principal (Hero):** Propuesta de valor de la clínica (*"Precisión clínica. Atención humana"*), llamada a la acción para agendar cita online y badges de confianza (Diagnóstico digital CBCT 3D, Presupuesto transparente).
3. **Barra de Confianza:** Destaca atención familiar, bioseguridad clínica y convenios de pago.

---

### 4.2. Explorador de Servicios y Lista de Precios
Permite a los visitantes revisar el catálogo de tratamientos disponibles, organizados por especialidades, conociendo de antemano el precio referencial en Soles (PEN) y la duración estimada.

[modulo_de_catalogo_publico: Captura de la sección de servicios con buscador por nombre, tarjetas de especialidad (Odontología General, Endodoncia, Ortodoncia, Cirugía) y precios transparentes]

- **Buscador interactivo:** Permite filtrar en tiempo real los tratamientos por texto (ej. "Limpieza", "Brackets", "Molar").
- **Detalle de cada servicio:** Muestra nombre, descripción clara orientada al paciente, duración aproximada y tarifa base.
- **Botón de contacto directo:** Cada tarjeta permite consultar sobre ese tratamiento vía WhatsApp institucional.

---

### 4.3. Directorio Médico y Especialistas
Carrusel interactivo que presenta al cuadro de odontólogos del centro médico, detallando su nombre, especialidad, número de registro profesional (Colegio Odontológico del Perú - COP) y trayectoria académica.

[modulo_de_carrusel_odontologos: Captura de la sección de especialistas con carrusel fotográfico del staff odontológico, especialidad médica y credenciales universitarias]

---

### 4.4. Horarios y Estado de Apertura en Vivo (`OpeningStatus`)
El sistema cuenta con un componente inteligente que calcula en tiempo real si el centro odontológico se encuentra **Abierto**, **Cerrado** o en **Horario de Refrigerio**, informando al usuario en qué momento reanuda la atención.

- **Lunes a Viernes:** 08:00 a 18:00 (Jornada continua).
- **Sábados:** 09:00 a 14:00 (Jornada matutina).
- **Domingos y Feriados:** Cerrado (Atención previa coordinación de emergencias).

---

### 4.5. Ubicación y Canales de Contacto Directo
- **Mapa interactivo:** Enlace directo a Google Maps con la ubicación exacta del consultorio.
- **Botón flotante de WhatsApp:** Permite iniciar una conversación con el área de recepción para resolver consultas inmediatas.
- **Datos de contacto:** Teléfono fijo, central móvil y correo oficial de la clínica.

---

## 5. PANEL DE CONTROL OPERATIVO (DASHBOARD)

El Dashboard es el centro neurálgico del sistema para el personal autorizado (`ADMIN`, `RECEPTIONIST`, `DENTIST`). Muestra en tiempo real la salud operativa y económica de la jornada.

[modulo_de_dashboard_kpis: Captura del panel de control principal mostrando las 4 tarjetas de KPIs superiores con comparativas porcentuales vs. ayer y barras de progreso visuales]

### 5.1. Indicadores Clave de Desempeño (KPIs) en Tiempo Real
1. **Citas Hoy:**
   - Muestra el número total de citas agendadas para la fecha.
   - Indicador comparativo porcentual contra el día anterior (▲ +X% / ▼ -X%).
   - Desglose exacto en texto y barra apilada: **Confirmadas**, **Pendientes** y **Completadas**.
2. **Pacientes Atendidos:**
   - Muestra la relación entre pacientes completados vs. pacientes agendados (ej. `8 / 12`).
   - Porcentaje de avance de la jornada y cálculo dinámico de ritmo de atención (*Pacientes por hora*).
3. **Tratamientos en Curso:**
   - Muestra los planes multisesión que están actualmente en tratamiento activo.
   - Detalle de categorías predominantes (ej. Ortodoncia, Endodoncia, Implantes).
4. **Ingresos Estimados Hoy:**
   - Suma el valor monetario de los tratamientos programados para el día en Soles (PEN).
   - Compara el monto proyectado contra la meta diaria configurada por la administración.

---

### 5.2. Sala de Espera Virtual y Triaje de Pacientes
Gestiona el flujo presencial de pacientes desde el momento en que ingresan al centro odontológico.

[modulo_de_sala_de_espera: Captura del bloque de Sala de Espera mostrando la tabla de pacientes presentes en clínica, clasificación de triaje, estado de atención y botón de llamado]

#### Estados de Sala de Espera:
- **`WAITING` (En Espera):** El paciente llegó a la clínica y fue registrado por recepción.
- **`TRIAGE` (En Triaje):** El paciente está siendo evaluado o se prepara para ingresar.
- **`IN_CHAIR` (En Sillón):** El paciente se encuentra en el sillón dental siendo atendido.
- **`DONE` (Atendido):** La consulta ha finalizado.

#### Prioridades Clínicas (Triaje de Urgencia):
- **`NORMAL`:** Cita regular programada.
- **`URGENT` (Urgente):** Dolor agudo moderado o requerimiento prioritario.
- **`EMERGENCY` (Emergencia):** Traumatismo dental, hemorragia o dolor severo incapacitante. Se destaca visualmente con distintivo rojo de alta prioridad.

---

### 5.3. Llamador al Sillón Dental
Ubicado en la parte superior de la Sala de Espera, el botón **"Llamar paciente"** permite al odontólogo o asistente convocar al siguiente paciente de la fila.
1. Al hacer clic, el sistema evalúa la cola considerando: primero urgencias/emergencias y luego orden cronológico de llegada.
2. El sistema actualiza el estado del paciente a **En sillón (`IN_CHAIR`)**, marca la hora de llamado y emite una notificación en pantalla.

---

### 5.4. Agenda Operativa del Día
Muestra la lista de citas programadas para la jornada con filtros rápidos por estado:
- **Todas**
- **Pendientes (`PENDING`)**
- **Confirmadas (`CONFIRMED`)**
- **Completadas (`COMPLETED`)**

Permite visualizar la hora de inicio y fin, el nombre y avatar del paciente, el tratamiento a realizar, el sillón asignado y el estado actual de la cita.

---

### 5.5. Monitor de Insumos Clínicos y Stock Crítico
Tarjeta de alerta que lista en tiempo real aquellos insumos dentales (ej. anestésicos, agujas, resinas, guantes) cuyo stock actual ha descendido por debajo del umbral mínimo de bioseguridad, permitiendo reponer materiales antes de que afecte la atención médica.

---

## 6. MÓDULO DE GESTIÓN INTEGRAL DE CITAS (APPOINTMENTS)

[modulo_de_gestion_citas_recepcion: Captura de pantalla de la bandeja general de citas con buscador de texto, selector de rango de fechas, filtro por estado de cita y tabla interactiva con menú de acciones]

### 6.1. Ciclo de Vida y Estados de una Cita

```mermaid
stateDiagram-v2
    [*] --> PENDING : Agendada en línea por Paciente
    [*] --> CONFIRMED : Registrada en Recepción (Presencial/Teléfono)
    
    PENDING --> CONFIRMED : Recepción confirma cita
    PENDING --> CANCELLED : Recepción rechaza cita (con motivo)
    PENDING --> CANCELLED : Paciente cancela (>24h)
    
    CONFIRMED --> COMPLETED : Odontólogo atiende en sillón
    CONFIRMED --> CANCELLED : Solicitud de cancelación aprobada
    CONFIRMED --> NO_SHOW : Paciente no se presentó
    
    COMPLETED --> [*] : Cita finalizada y Ficha Clínica registrada
    CANCELLED --> [*] : Cita anulada
    NO_SHOW --> [*] : Inasistencia registrada
```

- **`PENDING` (Pendiente de Aprobación):** Solicitud generada desde la web por el paciente. No reserva sillón definitivo hasta que recepción valida la solicitud.
- **`CONFIRMED` (Confirmada):** Cita validada por recepción o registrada de forma presencial. El horario y sillón quedan formalmente bloqueados en la agenda médica del doctor.
- **`COMPLETED` (Atendida):** La consulta concluyó satisfactoriamente. Habilita la redacción de la ficha clínica.
- **`CANCELLED` (Cancelada):** Cita anulada por el paciente, por la clínica o por coincidencia con feriados/excepciones.
- **`NO_SHOW` (No asistió):** El paciente no acudió a la clínica en la hora pactada.

---

### 6.2. Agendamiento Web para Pacientes (Triaje de Síntomas)
Permite al paciente seleccionar su cita con absoluta transparencia.

[modulo_de_agendamiento_paciente: Captura del asistente modal de reserva de cita para pacientes con selector de especialidad, servicio, profesional, calendario de fechas, tarjetas de horarios libres y cuestionario de triaje]

#### Procedimiento de Reserva para el Paciente:
1. Inicie sesión en la plataforma y diríjase a **Citas** (`/appointments`).
2. Haga clic en el botón superior **Nueva Cita**.
3. **Seleccione la Especialidad:** (ej. Odontología General, Endodoncia, Ortodoncia).
4. **Seleccione el Servicio o Tratamiento:** (ej. Evaluación Inicial, Limpieza Dental).
5. **Seleccione el Odontólogo:** El sistema desplegará los doctores habilitados para esa especialidad.
6. **Seleccione la Fecha:** Al elegir el día, el motor de citas calculará automáticamente los bloques de horario libres, descartando cruces, horarios de almuerzo y excepciones/feriados.
7. **Seleccione el Turno (Card de Horario):** Haga clic en la tarjeta de horario que mejor le convenga (ej. `09:00 AM - 09:30 AM`).
8. **Complete el Cuestionario Obligatorio de Triaje:**
   - *Motivo de la consulta:* Explicación breve de la molestia o requerimiento.
   - *¿Presenta dolor actualmente?:* Marque **Sí** o **No**.
   - *Tiempo aproximado del problema:* (ej. Hace 2 días, Más de 1 mes).
9. Presione **Solicitar Cita**. La cita se creará en estado **`PENDING`** y recepción la confirmará a la brevedad.

---

### 6.3. Registro Presencial y Telefónico por Recepción
Cuando un paciente acude a la recepción o llama por teléfono, el personal de recepción registra la cita de forma directa.

[modulo_de_registro_cita_presencial: Captura del formulario de agendamiento para personal de recepción con buscador inteligente de paciente registrado, selección de servicio, doctor, horario y confirmación directa]

#### Procedimiento para Recepción:
1. Desde `/appointments`, presione **Nueva Cita**.
2. **Buscar Paciente:** Escriba los nombres o DNI del paciente en el buscador del directorio.
3. Si el paciente es nuevo, haga clic en *Nuevo Paciente* para crearlo rápidamente sin requerir contraseña previa.
4. Elija la especialidad, el tratamiento y el odontólogo.
5. Seleccione fecha y horario libre.
6. El sistema presentará una pantalla de resumen de confirmación para validar los datos con el paciente.
7. Al confirmar, la cita nace directamente en estado **`CONFIRMED`** (sin pasar por estado pendiente) y se refleja de inmediato en la agenda del odontólogo asignado.

---

### 6.4. Bandeja de Citas Pendientes: Aprobación y Rechazo Motivado
El personal de recepción cuenta con la responsabilidad de auditar las solicitudes web.

[modulo_de_detalle_cita: Captura del diálogo emergente con el detalle completo de la cita: datos del paciente, respuestas del cuestionario de síntomas, doctor asignado, y botones para Confirmar, Rechazar o Reprogramar]

- **Para Confirmar una Cita:**
  1. En la lista de citas, filtre por estado **Pendientes**.
  2. Haga clic en el botón de acción rápida **Confirmar** (ícono de verificación verde).
  3. La cita pasa a estado **`CONFIRMED`**, se vuelve visible para el odontólogo y se envía una notificación al paciente.
- **Para Rechazar una Cita:**
  1. Haga clic en **Rechazar** (ícono de cruz roja).
  2. El sistema abrirá un diálogo exigiendo el **Motivo obligatorio del rechazo** (ej. *"Horario no disponible por mantenimiento de unidad dental, por favor agendar para el turno tarde"*).
  3. Al enviar, la cita pasa a **`CANCELLED`** y el motivo queda guardado en la auditoría y comunicado al paciente.

---

### 6.5. Reprogramación de Citas y Política Restrictiva de 24 Horas
Para evitar ausentismo y pérdidas de tiempo en sillón, el sistema aplica la **Regla de las 24 horas**:
- **Paciente:** Si la cita programada está a **más de 24 horas** del momento actual, el paciente puede reprogramar su fecha y hora directamente desde el portal web.
- **Bloqueo a menos de 24 horas:** Si faltan **menos de 24 horas**, el botón de reprogramación se desactiva y el sistema muestra una advertencia instruyendo al paciente a comunicarse telefónicamente con recepción.
- **Recepción y Administrador:** Tienen la facultad de reprogramar citas en cualquier momento ante emergencias clínicas.

---

### 6.6. Reasignación de Odontólogo y Auditoría de Cambios
Si un profesional médico sufre una indisposición o ausencia de fuerza mayor, recepción o administración pueden reasignar sus citas a otro colega de la misma especialidad.

[modulo_de_reasignacion_cita: Captura del modal de reasignación de profesional médico mostrando el doctor actual, selector del nuevo profesional disponible y caja de texto de justificación obligatoria]

#### Pasos para Reasignar:
1. Abra el menú de acciones de la cita (`•••`) y seleccione **Reasignar Odontólogo**.
2. Seleccione al nuevo profesional disponible en ese mismo bloque horario.
3. Ingrese el **Motivo obligatorio del cambio** (ej. *"Incapacidad médica del Dr. titular"*).
4. Presione **Guardar Reasignación**. La cita se actualizará en tiempo real y el evento se registrará en el **Reporte de Reasignaciones**.

---

### 6.7. Gestión de Solicitudes y Protocolo de Cancelación
- **Cancelación Directa (>24h):** El paciente o la clínica pueden cancelar una cita con más de 24 horas de anticipación ingresando el motivo correspondiente.
- **Solicitud de Cancelación (<24h):** Si faltan menos de 24 horas, el paciente puede enviar una *Solicitud de Cancelación*. Dicha solicitud ingresa a una bandeja de revisión donde recepción o administración evalúan si se aprueba o rechaza la exoneración.

[modulo_de_solicitud_cancelacion: Captura del diálogo de confirmación y solicitud de cancelación de cita con campo de motivo detallado]

---

## 7. MÓDULO DE HISTORIAL CLÍNICO Y NOTAS DE EVOLUCIÓN

El módulo clínico custodia la información de salud del paciente, garantizando confidencialidad médica y respaldo legal.

[modulo_de_historial_clinico: Captura de pantalla de la vista de Historial Clínico para odontólogos mostrando la tarjeta del paciente, fecha de atención, tratamiento efectuado, profesional responsable y notas de diagnóstico]

### 7.1. Privacidad y Confidencialidad de Datos Médicos
- El historial clínico contiene información privada protegida por secreto médico y leyes de protección de datos de salud.
- **Regla RBAC Inviolable:**
  - `DENTIST`: Puede ver y redactar notas de evolución de sus pacientes atendidos.
  - `PATIENT`: Puede consultar únicamente su propio historial en modalidad de lectura.
  - `RECEPTIONIST`: **Acceso bloqueado (HTTP 403 Forbidden)**. No tiene permiso para consultar ni visualizar diagnósticos, tratamientos o fichas médicas.

---

### 7.2. Registro de Nota Clínica y Diagnóstico (Odontólogo)
El registro de una nota médica se habilita únicamente cuando la cita ha sido marcada como completada (`COMPLETED`).

[modulo_de_registro_nota_clinica: Captura del formulario de registro de ficha clínica al finalizar la atención con campos para diagnóstico, procedimiento efectuado, prescripciones y observaciones clínicas]

#### Pasos para el Odontólogo:
1. Al culminar la atención en sillón, ubique la cita en su agenda y marque **Completar Atención**.
2. Se desplegará el formulario de **Registro de Ficha Clínica**.
3. Complete los campos requeridos:
   - **Diagnóstico y Procedimiento Efectuado:** Descripción de los hallazgos clínicos y el tratamiento realizado (ej. *"Caries oclusal profunda en pieza 4.6. Se realizó apertura, grabado ácido, aplicación de adhesivo y obturación con resina compuesta A2. Ajuste oclusal y pulido satisfactorio"*).
   - **Indicaciones y Prescripción Médica:** Cuidados posteriores y medicamentos recetados.
4. Presione **Guardar Ficha Clínica**. La nota quedará anexada de forma permanente al expediente cronológico del paciente con firma digital del odontólogo.

---

### 7.3. Consulta de Historial Clínico por el Paciente
Al ingresar a `/clinical-records`, el paciente autenticado visualiza una línea de tiempo ordenada de forma cronológica descendente (la más reciente primero) con:
- Fecha y hora exacta de cada consulta.
- Especialidad y procedimiento atendido.
- Nombre del profesional que lo atendió.
- Indicaciones, recomendaciones y notas de evolución compartidas por su médico.

---

## 8. MÓDULO DE DIRECTORIO Y GESTIÓN DE PACIENTES

Acceso disponible para personal de staff autorizado (`ADMIN`, `RECEPTIONIST`).

[modulo_de_directorio_pacientes: Captura de la pantalla del directorio de pacientes con tarjetas de estadísticas superiores, barra de búsqueda por DNI/nombre, botón Nuevo Paciente, botón Exportar y tabla con paginación]

### 8.1. Búsqueda y Filtrado por DNI y Nombre
El directorio cuenta con un motor de búsqueda instantánea:
- Ingrese el número de **DNI (Documento Nacional de Identidad - 8 dígitos)** para ubicar de inmediato a un paciente.
- O bien digite los primeros caracteres del nombre o apellido. La tabla se actualizará automáticamente.

### 8.2. Código Identificador Único de Paciente (`#PAC`)
Cada paciente registrado recibe un código alfanumérico institucional único (ejemplo: `#PAC-1082`). Este código figura en su ficha, en las recetas y en las búsquedas administrativas, facilitando la identificación en caso de homónimos.

---

### 8.3. Alta Manual de Pacientes en Recepción
Si un paciente llega por primera vez de forma presencial:
1. En `/patients`, presione **Nuevo Paciente**.
2. Ingrese DNI, Nombres, Apellidos, Teléfono Principal, Teléfono Secundario, Dirección y Correo Electrónico.
3. Presione **Guardar Paciente**. El registro se crea en estado activo y queda listo para asociarle citas inmediatas.

---

### 8.4. Edición de Datos y Desactivación con Justificación de Auditoría
- **Edición:** Permite actualizar números de contacto o dirección domiciliaria.
- **Desactivación Lógica (Baja):** Si un paciente solicita darse de baja o por motivos administrativos:
  1. En el menú de acciones (`•••`), seleccione **Desactivar Paciente**.
  2. El sistema abrirá un diálogo de seguridad solicitando el **Motivo obligatorio de auditoría** con una longitud **mínima de 15 caracteres** (ej. *"Solicitud expresa del titular por cambio de residencia al extranjero"*).
  3. El paciente pasará a estado inactivo sin borrar su historial médico histórico (garantía de integridad médico-legal).

---

### 8.5. Exportación de Base de Datos de Pacientes
El administrador o recepcionista autorizado puede presionar el botón **Exportar** para descargar el listado de pacientes en formato compatible para análisis de datos o censos internos.

---

## 9. MÓDULO DE CATÁLOGO Y GESTIÓN MÉDICA (ODONTÓLOGOS)

Permite la administración de la oferta médica de la clínica. Consulta disponible para staff y edición exclusiva para rol `ADMIN` en la ruta `/dentists`.

[modulo_de_catalogo_especialidades: Captura de la pantalla de catálogo médico mostrando la lista lateral de especialidades odontológicas, tabla central de servicios asociados con precio y duración, y botones de nuevo servicio y nueva especialidad]

### 9.1. Especialidades Odontológicas
- Creación y edición de ramas odontológicas: *Odontología General, Endodoncia, Ortodoncia, Cirugía Bucal y Maxilofacial, Odontopediatría, Rehabilitación Oral, Periodoncia*.
- Habilitación o inhabilitación de especialidades con interruptores de estado (Activo/Inactivo).

---

### 9.2. Catálogo de Tratamientos y Procedimientos Clínicos
Para cada especialidad, se define el listado de procedimientos disponibles:
- **Nombre del Procedimiento:** (ej. *"Endodoncia Molar Unirradicular"*).
- **Duración Estimada en Minutos:** (ej. 30, 45, 60, 90 minutos). Determina el tamaño de los bloques de tiempo en el cálculo automático de turnos.
- **Precio de Lista (PEN):** Tarifa base en moneda nacional.
- **Estado:** Activo (visible al público y agendable) o Inactivo (suspendido temporalmente).

---

### 9.3. Ficha de Odontólogo, Colegiatura y Sillón Predeterminado
Cada profesional médico cuenta con una ficha clínica que incluye:
- Número de Colegiatura Profesional (ej. `COP-45210`).
- Universidad de procedencia (ej. `UNMSM`, `UPCH`).
- Etiqueta de turno habitual (ej. *"Turno Mañana"*, *"Turno Tarde"*).
- Sillón o Unidad Dental fija asignada (ej. *Sillón 1*, *Quirófano 1*).

---

### 9.4. Matriz Semanal de Disponibilidad y Horarios de Atención
Define los días de la semana y los rangos horarios exactos en los que el profesional atiende en la clínica.

[modulo_de_disponibilidad_odontologos: Captura del editor de horario semanal de odontólogo mostrando la matriz de Lunes a Domingo con selectores de hora de inicio y fin por jornada]

- Permite configurar jornadas continuas o partidas (ej. Lunes a Viernes de 08:00 a 12:00 y de 14:00 a 18:00).
- Si un horario se modifica o reduce y coincide con citas ya agendadas, el sistema advierte al administrador para proceder con la reasignación previa.

---

## 10. MÓDULO DE ADMINISTRACIÓN DE USUARIOS DEL SISTEMA

Sección de control exclusivo para el rol `ADMIN` en la ruta `/users`.

[modulo_de_gestion_usuarios: Captura de la pantalla de gestión de usuarios del sistema con conteo de usuarios por rol (Admin, Odontólogo, Recepcionista, Paciente), barra de búsqueda, tabla de usuarios y botón Crear Usuario]

### 10.1. Directorio General de Usuarios
Permite supervisar la totalidad de cuentas dadas de alta en la plataforma, con indicadores visuales por rol:
- **Administrador:** Acceso irrestricto de gestión.
- **Odontólogo:** Personal clínico asistencial.
- **Recepcionista:** Personal de admisión y atención en ventanilla.
- **Paciente:** Usuarios registrados en la clínica.

---

### 10.2. Alta de Personal Clínico y Administrativo
Dado que el personal de trabajo no puede autorregistrarse públicamente, el administrador crea sus credenciales desde este panel:

[modulo_de_crear_usuario: Captura del formulario modal de creación de usuario con selección de rol, datos personales, correo corporativo, contraseña inicial y asignación de perfil médico si es odontólogo]

1. Presione el botón **Crear Usuario**.
2. Seleccione el Rol a otorgar: `RECEPTIONIST`, `DENTIST` o `ADMIN`.
3. Ingrese Nombres, Apellidos, Correo Electrónico y Contraseña inicial segura.
4. Si el rol elegido es **Odontólogo (`DENTIST`)**, se habilitarán los campos complementarios obligatorios:
   - Especialidad médica principal.
   - Número de colegiatura COP.
   - Universidad de egreso.
   - Unidad dental predeterminada.
5. Presione **Crear Usuario**. El usuario podrá ingresar de inmediato a la plataforma.

---

### 10.3. Suspensión y Desactivación Lógica de Usuarios
- Cuando un trabajador deja de prestar servicios en la clínica, el administrador desactiva su cuenta.
- **Efecto Cascada de Seguridad:** Si se desactiva una cuenta de tipo Odontólogo, el sistema identifica automáticamente todas las citas que dicho doctor tenía en estado **`PENDING`** y las cambia a estado **`CANCELLED`**, notificando a recepción para que gestione la reasignación de las citas confirmadas.

---

## 11. MÓDULO DE CONFIGURACIÓN GENERAL DEL SISTEMA (ADMIN)

Ubicado en `/config`, este módulo centraliza los parámetros globales de la clínica organizados en 5 pestañas de control.

[modulo_de_configuracion_general: Captura de pantalla de la sección de Configuración mostrando el menú de navegación lateral con las 5 pestañas (General, Horarios, Notificaciones, Seguridad, Auditoría) y el formulario de datos institucionales]

### 11.1. Información Institucional de la Clínica (Pestaña "General y Clínica")
- **Razón Social / Nombre Comercial:** Nombre oficial mostrado en encabezados y correos (ej. *Centro Odontológico BIODENTIS*).
- **RUC / Identificación Fiscal:** Registro tributario legal de la empresa.
- **Dirección Física:** Dirección de la sede central mostrada en el mapa.
- **Teléfonos y Correo de Contacto:** Centralita telefónica y email de soporte.
- **Horario General:** Resumen de días y horas de atención al público.
- **Logotipo Institucional:** Carga y actualización de la imagen corporativa.

---

### 11.2. Administración de Sillones y Unidades Dentales
Permite dar de alta y controlar la capacidad física instalada de la clínica.

[modulo_de_configuracion_unidades_dentales: Captura de la subsección de Unidades Dentales mostrando la tabla de sillones, tipo de equipamiento (Sillón, Quirúrgico, Radiológico), estado operativo y botón para añadir unidad]

- **Tipos de Unidad:**
  - `SILLON`: Sillón odontológico convencional para evaluaciones y tratamientos generales.
  - `QUIRURGICO`: Quirófano ambulatorio para implantes y cirugías complejas.
  - `RADIOLOGICO`: Sala plomada para toma de radiografías panorámicas y CBCT 3D.
- **Estados Operativos:**
  - `ACTIVE` (Activo): Habilitado para recibir citas.
  - `MAINTENANCE` (En Mantenimiento): Bloqueado temporalmente por reparación técnica.
  - `INACTIVE` (Inactivo): Deshabilitado.

---

### 11.3. Calendario de Excepciones, Feriados y Bloqueos (Pestaña "Horarios y Excepciones")
Permite suspender la disponibilidad horaria de forma programada ante feriados nacionales, vacaciones del personal o mantenciones de infraestructura.

[modulo_de_configuracion_excepciones_horario: Captura de la pestaña de Horarios y Excepciones mostrando el formulario para registrar un feriado o receso, ámbito de bloqueo y listado de excepciones activas]

- **Ámbitos de Excepción (`scope`):**
  1. `CLINIC` (Toda la Clínica): Bloquea absolutamente todo el agendamiento para esa fecha (ej. Fiestas Patrias, Navidad).
  2. `DENTIST` (Odontólogo Específico): Bloquea únicamente la agenda del doctor seleccionado (ej. Permiso por capacitación o descanso médico).
  3. `UNIT` (Unidad Dental / Sillón): Bloquea el uso de un sillón específico por calibración o mantenimiento técnico.
- **Impacto Automático en Citas:** Si se registra una excepción y existen citas en estado `PENDING` en ese intervalo, el sistema las cancela automáticamente para evitar solapamientos imposibles de atender.

---

### 11.4. Plantillas de Correo Electrónico y Automatizaciones (Pestaña "Notificaciones")
Permite personalizar el texto, asunto y variables dinámicas de los correos que el sistema envía automáticamente:
- Correo de Confirmación de Cita.
- Correo de Recordatorio 24 horas antes de la consulta.
- Notificación de Cancelación o Reprogramación de Cita.
- Correo con enlace de Restablecimiento de Contraseña.

[modulo_de_configuracion_plantillas_email: Captura del editor de plantillas de correo transaccional mostrando el asunto, cuerpo con etiquetas dinámicas ({paciente}, {fecha}, {hora}) e interruptor de activación]

---

### 11.5. Políticas de Seguridad, Parámetros JWT y Sesiones (Pestaña "Seguridad")
Permite calibrar los parámetros de defensa cibernética de la plataforma:
- Duración de validez del Access Token (por defecto: 15 minutos).
- Duración del Refresh Token (por defecto: 7 días).
- Umbrales de expiración de tokens de recuperación de clave (por defecto: 60 minutos).
- Monitoreo de sesiones activas en el sistema.

---

### 11.6. Visor de Auditoría Inmutable (Pestaña "Auditoría")
Muestra la bitácora completa de eventos (`AuditLog`) registrada en base de datos. Los registros son estrictamente de solo lectura; ningún usuario (ni siquiera el administrador) puede alterar o eliminar un evento de auditoría.

[modulo_de_configuracion_seguridad_auditoria: Captura de la tabla de auditoría con fecha y hora exacta, usuario responsable, acción efectuada, tipo de recurso afectado y detalle técnico del evento]

---

## 12. MÓDULO DE REPORTES Y ANALÍTICA DE GESTIÓN

Disponible en `/reports/reassignments` y secciones administrativas anexas.

[modulo_de_reportes_reasignaciones_cancelaciones: Captura de la pantalla de Reportes mostrando el panel de control de cancelaciones y la tabla cronológica de reasignaciones con paciente, doctor anterior, nuevo doctor y motivo]

### 12.1. Reporte de Citas y Asistencia
Genera balances estadísticos por rangos de fecha y odontólogo, evaluando:
- Tasa de cumplimiento y asistencia efectiva.
- Tasa de inasistencia sin aviso (*No Show*).
- Cantidad de procedimientos realizados por especialidad médica.

---

### 12.2. Reporte de Reasignaciones de Odontólogo
Detalla con precisión forense cada ocasión en que una cita cambió de doctor:
- Fecha y hora exacta en que se realizó el cambio.
- Identificación de la cita y nombre del paciente.
- Odontólogo original asignado vs. Nuevo odontólogo receptor.
- Usuario administrativo que ejecutó la reasignación.
- Justificación escrita obligatoria ingresada en el sistema.

---

### 12.3. Panel de Análisis de Cancelaciones
Consolida las solicitudes de anulación de citas, categorizando los motivos más frecuentes (enfermedad, trabajo, problemas económicos, disconformidad) para la toma de decisiones gerenciales.

---

### 12.4. Automatizaciones en Segundo Plano (Cron Job de Recordatorios 24h)
El sistema dispone de un servicio automático programado (`/api/cron/reminders`) diseñado para ejecutarse de manera periódica (habitualmente cada mañana a las 08:00 AM):
1. El proceso inspecciona la base de datos buscando todas las citas en estado **`CONFIRMED`** programadas para el día siguiente (ventana de 24 horas).
2. Genera y despacha de forma desatendida un correo electrónico recordatorio a cada paciente con el detalle del servicio, doctor, fecha, hora y recomendaciones previas (ej. acudir 10 minutos antes con documento de identidad).
3. Registra el resultado del despacho en la tabla `EmailLog` para verificación de entrega.

---

## 13. MÓDULO DE PERFIL PERSONAL (MI PERFIL)

Disponible para cualquier usuario autenticado en la ruta `/profile`.

[modulo_de_perfil_usuario: Captura de la página Mi Perfil mostrando la tarjeta de identidad del usuario, selector fotográfico de avatar, campos de teléfonos de contacto, formulario de cambio de clave y panel de sesiones activas]

### 13.1. Edición de Datos de Contacto y Teléfonos
Permite mantener actualizada la información de comunicación:
- Teléfono móvil principal (utilizado para confirmaciones telefónicas y WhatsApp).
- Teléfono secundario o de emergencia.
- Para guardar los cambios, pulse el botón **Guardar Cambios**.

---

### 13.2. Carga y Recorte de Fotografía de Perfil / Avatar
1. Pase el cursor sobre el avatar y haga clic en el ícono de cámara o **Cambiar foto**.
2. Seleccione un archivo de imagen en formato JPG, PNG o WebP desde su computadora.
3. El sistema abrirá un componente interactivo para encuadrar y recortar la fotografía en formato circular.
4. Al confirmar, la imagen se optimizará automáticamente para garantizar rapidez en la carga de la plataforma.

---

### 13.3. Cambio Seguro de Contraseña con Medidor de Fortaleza
Para elevar la seguridad, el usuario puede renovar su contraseña periódicamente:
1. Ingrese su **Contraseña Actual**.
2. Escriba su **Nueva Contraseña**. El sistema analizará en tiempo real la robustez de la clave mediante un indicador visual:
   - *Débil:* Menos de 8 caracteres o solo letras.
   - *Media:* Combina letras mayúsculas, minúsculas y números.
   - *Fuerte / Muy Fuerte:* Incluye caracteres especiales (`!@#$%^&*`).
3. Confirme la nueva contraseña y presione **Actualizar Contraseña**.

---

### 13.4. Auditoría y Cierre Remoto de Dispositivos Conectados
Muestra una lista de los navegadores y dispositivos donde su cuenta tiene sesiones vigentes (indicando dispositivo, navegador aproximado y última fecha de actividad).
- Si detecta un inicio de sesión que no reconoce, haga clic en el botón **Cerrar otras sesiones** para desautenticar inmediatamente los accesos remotos.

---

## 14. MANUAL TÉCNICO DE INSTALACIÓN, OPERACIÓN Y DESPLIEGUE

Esta sección está destinada al personal técnico de infraestructura y administradores de sistemas encargados del mantenimiento de BIODENTIS.

### 14.1. Variables de Entorno (`.env`)
En la raíz de la aplicación web (`apps/web/.env`), se deben definir los siguientes parámetros obligatorios:

```env
# Entorno de ejecución (development | production)
NODE_ENV=production
PORT=3000

# Conexión principal a la base de datos PostgreSQL
DATABASE_URL="postgresql://biodentis_user:TuPasswordSeguro123@localhost:5432/biodentis?schema=public"
DIRECT_URL="postgresql://biodentis_user:TuPasswordSeguro123@localhost:5432/biodentis?schema=public"

# Claves de cifrado para tokens JWT (mínimo 32 caracteres criptográficos aleatorios)
JWT_ACCESS_SECRET="coloca_aqui_un_string_aleatorio_muy_largo_y_seguro_access_secret_2026"
JWT_REFRESH_SECRET="coloca_aqui_un_string_aleatorio_muy_largo_y_seguro_refresh_secret_2026"
JWT_ACCESS_EXPIRATION="15m"
JWT_REFRESH_EXPIRATION="7d"

# URL base pública del frontend
FRONTEND_URL="https://biodentis.com"
NEXT_PUBLIC_APP_URL="https://biodentis.com"

# Servicio de Correo Electrónico (Resend / SMTP)
RESEND_API_KEY="re_1234567890abcdef"
EMAIL_FROM="BIODENTIS <citas@biodentis.com>"

# Parámetros del Cron Job (Token de autorización interna)
CRON_SECRET="token_secreto_para_proteger_el_endpoint_cron_reminders"

# Contraseña maestra temporal exclusiva para ejecución de SEED en desarrollo
SEED_DEMO_PASSWORD="PasswordDemoSeguro2026*"
```

> [!CAUTION]
> **Seguridad de Producción:** Nunca suba el archivo `.env` a repositorios Git. En producción, genere claves JWT con herramientas seguras como `openssl rand -base64 32`.

---

### 14.2. Despliegue de Base de Datos con Docker y PostgreSQL
Para levantar un servidor PostgreSQL en cuestión de minutos usando el archivo `docker-compose.yml` provisto en el repositorio:

```bash
# Iniciar el contenedor de PostgreSQL en segundo plano
docker compose up -d postgres
```

Esto desplegará PostgreSQL en el puerto `5432` con la base de datos `biodentis` lista para recibir conexiones.

---

### 14.3. Migraciones Prisma y Carga de Semillas (Seed)

1. **Instalación de paquetes de dependencias:**
   ```bash
   pnpm install
   ```

2. **Generación del cliente Prisma y aplicación de tablas:**
   ```bash
   # Genera el cliente tipado de Prisma
   pnpm --filter web db:generate

   # Aplica el esquema directamente a la base de datos
   pnpm --filter web db:push
   ```

3. **Carga de Datos de Demostración y Estructura Base (Solo Desarrollo):**
   ```bash
   pnpm --filter web db:seed
   ```
   *Crea las especialidades, los sillones dentales, el catálogo de procedimientos médicos y las cuentas de prueba iniciales:*
   - **Administrador:** `admin@biodentis.com`
   - **Recepción:** `recepcion@biodentis.com`
   - **Odontólogos:** `dr.martinez@biodentis.com`, `dra.rivas@biodentis.com`, `dr.valdes@biodentis.com`
   - **Paciente:** `paciente@biodentis.com`

4. **Compilación y Arranque para Producción:**
   ```bash
   # Compilar la aplicación optimizada
   pnpm --filter web build

   # Iniciar el servidor productivo en el puerto 3000
   pnpm --filter web start
   ```

---

### 14.4. Estrategia de Copias de Respaldo y Restauración

#### Respaldo Diario Automatizado (Backup de PostgreSQL)
Ejecute la utilidad nativa `pg_dump` mediante una tarea cron del sistema operativo:

```bash
# Comando de respaldo completo comprimido
pg_dump -U biodentis -h localhost -d biodentis -F c -b -v -f "/backups/biodentis_$(date +%Y%m%d_%H%M%S).dump"
```

#### Restauración de Base de Datos
En caso de contingencia o migración de servidor:

```bash
# Restauración desde archivo dump
pg_restore -U biodentis -h localhost -d biodentis -v -c "/backups/biodentis_archivo.dump"
```

---

### 14.5. Preguntas Frecuentes y Solución de Problemas (Troubleshooting)

#### 1. ¿Por qué el recepcionista no puede ver las notas clínicas de un paciente?
**Respuesta:** Por diseño y cumplimiento de la normativa de confidencialidad y secreto médico, el personal de recepción tiene el acceso restringido a la información clínica. Si un recepcionista intenta acceder a `/clinical-records`, el sistema denegará la petición emitiendo un código de error `403 Forbidden`. Las dudas sobre tratamientos deben canalizarse a través del odontólogo tratante.

#### 2. Un paciente intenta reprogramar su cita desde la web pero el sistema no se lo permite.
**Respuesta:** El sistema aplica la regla estricta de 24 horas de anticipación. Si la cita está agendada para dentro de menos de 24 horas, el botón de reprogramación se desactiva para evitar pérdidas operativas. El paciente debe contactar directamente a recepción para evaluar su caso.

#### 3. Un odontólogo no puede ver sus citas programadas en la agenda.
**Respuesta:** Verifique el estado de las citas. Los odontólogos **solo visualizan citas en estado `CONFIRMED` o `COMPLETED`**. Si una cita fue agendada en línea por un paciente y recepción aún no la ha validado, se encuentra en estado `PENDING` y no aparecerá en la agenda médica del doctor hasta su aprobación en recepción.

#### 4. Error "Email o contraseña incorrectos" persistente en el login.
**Respuesta:** Asegúrese de que el usuario no se encuentre en estado inactivo (`isActive = false`). Si el usuario fue suspendido por administración, el sistema bloqueará el acceso inmediatamente.

#### 5. El Odontólogo no encuentra el botón para registrar la Nota Clínica.
**Respuesta:** La nota clínica solo puede ser redactada cuando la cita ha cambiado al estado **`COMPLETED`** (Atendida). El profesional debe primero marcar la cita como completada en la agenda del día para que el formulario médico se active.

---

### FIN DEL MANUAL DEL SISTEMA BIODENTIS
*Documento generado conforme a las especificaciones de diseño, reglas de negocio y arquitectura del sistema BIODENTIS.*
