# Informe Técnico y Registro de Cambios: Sistema Clínico Medick

**Fecha:** 16 de Noviembre de 2026  
**Proyecto:** Medick - Plataforma de Gestión Médica y Expediente Clínico Digital  
**Tecnologías:** Angular 19 (Standalone Components, Signals), Tailwind CSS 3.4, Material Symbols  
**Estado:** Estable / Verificado con `ng build`  

---

## 1. Resumen Ejecutivo

El presente informe detalla exhaustivamente las transformaciones, componentes desarrollados, mejoras en la experiencia de usuario (UX) y medidas de protección de datos clínicos implementadas en la plataforma médica **Medick**.

El proyecto comenzó con la integración de pantallas estáticas generadas en **Google Stitch** y evolucionó hacia una **Single Page Application (SPA)** reactiva, modular y protegida, garantizando consistencia visual, fidelidad anatómica en ilustraciones médicas, personalización por género y rol médico, y cumplimiento de estándares de confidencialidad de la información médica.

```mermaid
graph LR
    A["Landing Page Pública"] -->|Iniciar Sesión| B["Módulo de Login"]
    B -->|Género + Nombre| C["AuthService (Signals)"]
    C -->|Dr. / Dra. + Avatar SVG| D["Dashboard Médico"]
    C -->|Persistencia Local| E["Agenda Médica"]
    C -->|Estado Reactivo| F["Historia Clínica"]
```

---

## 2. Registro Cronológico de Modificaciones y Justificación

A continuación se desglosan las intervenciones realizadas, organizadas por módulo funcional y requerimiento del usuario:

### 2.1. Unificación de Layout y Arquitectura Base
* **Situación Inicial:** Los templates exportados de Stitch contenían encabezados completos dentro de cada HTML y el archivo `app.html` superponía secciones completas antes del enrutamiento.
* **Modificación Realizada:**
  * Se configuró `app.html` de manera limpia exclusivamente con `<router-outlet></router-outlet>`.
  * Se definieron rutas independientes en `app.routes.ts`: `''` (Landing Page), `'login'`, `'dashboard'`, `'agenda'` y `'historia-clinica'`.
* **Justificación:** Prevenir colisiones de layouts superpuestos, permitiendo que cada vista gestione de manera autónoma su cabecera y estructura sin duplicar elementos en el DOM.

---

### 2.2. Implementación del Módulo de Historia Clínica
* **Situación Inicial:** El diseño del expediente clínico existía como un prototipo estático en HTML con múltiples paneles de alta densidad de información.
* **Modificaciones Realizadas:**
  * Se creó el componente standalone `HistoriaClinicaComponent`.
  * **Banner de Paciente:** Muestra datos biográficos (Roberto Mendoza, 58 años), alergias críticas en badges de alerta, grupo sanguíneo, y accesos directos de contacto.
  * **Editor de Notas de Evolución SOAP:** Integración de campos estructurados (Subjetivo, Objetivo, Análisis, Plan) con selector interactivo de diagnósticos CIE-10 (`I10 - Hipertensión`, `E11 - Diabetes Tipo 2`, `E78.5 - Dislipidemia`) mediante chips eliminables e incorporables.
  * **Línea de Tiempo Clínica (Timeline):** Historial cronológico con filtros dinámicos por categoría (`Todos`, `Evolución`, `Laboratorio`, `Interconsulta`).
  * **Modal de Nota Rápida (Express Note):** Interfaz modal flotante para emergencias con atajo directo de guardado.
* **Justificación:** Proporcionar al profesional de la salud una herramienta ágil y estructurada según la metodología clínica estándar SOAP, evitando interfaces rígidas y facilitando la búsqueda rápida de antecedentes.

---

### 2.3. Sistema Centralizado de Autenticación y Estado Reactivo (`AuthService`)
* **Situación Inicial:** No existía persistencia ni gestión de sesión; los componentes mostraban nombres quemados en el código HTML.
* **Modificaciones Realizadas:**
  * Creación de `AuthService` utilizando las primitivas reactivas modernas de Angular (`Signals` y `computed`).
  * Soporte de persistencia en `localStorage` con validación de entorno SSR (`typeof window !== 'undefined'`) para evitar fallos de renderizado en servidor.
  * Lógica automática de títulos:
    * Género Femenino $\rightarrow$ Prefijo `Dra.`
    * Género Masculino $\rightarrow$ Prefijo `Dr.`
    * Saludos automáticos: `"Buen día, Dra. ..."` o `"Buen día, Dr. ..."`
* **Justificación:** Centralizar el estado del usuario en una única fuente de verdad reactiva (`Single Source of Truth`). Cuando el usuario inicia o cierra sesión, todos los módulos suscritos actualizan sus cabeceras y tarjetas al instante sin recargar la página.

---

### 2.4. Creación del Módulo de Login y Selector de Género
* **Situación Inicial:** En la barra superior de la Landing Page figuraba una fotografía de perfil de una doctora como si la sesión ya estuviese iniciada, impidiendo saber cómo autenticarse.
* **Modificaciones Realizadas:**
  * En la Landing Page se reemplazó el avatar estático por el botón de acción: **"Iniciar Sesión"** (`/login`).
  * Se diseñó el componente `LoginComponent` respetando la paleta de colores Material 3 de Stitch.
  * **Selector de Género como primer campo:** Un `<select>` con opciones:
    1. `Femenino (Dra.)`
    2. `Masculino (Dr.)`
  * **Vista previa reactiva en tiempo real:** Al seleccionar el género y escribir el nombre, una tarjeta previa muestra instantáneamente cómo lucirá su credencial médica.
  * **Acceso Rápido:** Botones de demostración rápida para alternar entre perfiles con un solo clic.
* **Justificación:** Permite que cualquier médico (hombre o mujer) se identifique correctamente en el sistema, adaptando el lenguaje de toda la plataforma a su perfil sin configuraciones engorrosas.

---

### 2.5. Ilustraciones Vectoriales Personalizadas (Avatares SVG)
* **Situación Inicial:** El sistema empleaba una fotografía fija descargada de internet de la Dra. Sarah Jenkins.
* **Modificaciones Realizadas:**
  * Se eliminó la dependencia de imágenes estáticas externas.
  * Se diseñaron dos ilustraciones vectoriales SVG locales en `/public/assets/`:
    * `doctor-female.svg`: Médica con bata clínica, estetoscopio turquesa, credencial y peinado profesional.
    * `doctor-male.svg`: Médico con bata clínica, estetoscopio turquesa, corbata azul y credencial.
  * `AuthService` asigna automáticamente el SVG correspondiente según el género seleccionado en el Login.
* **Justificación:** Las imágenes SVG garantizan nitidez en cualquier resolución de pantalla (Retina/4K), tienen un peso inferior a 2 KB, funcionan sin conexión a internet y aportan una estética médica limpia, homogénea y profesional.

---

### 2.6. Corrección de Perfiles Fijos en Cabeceras (Agenda, Historia Clínica y Dashboard)
* **Situación Inicial:** Al ingresar a `/agenda` o `/historia-clinica`, la cabecera seguía mostrando a la "Dra. Sarah Jenkins" con sesión activa aunque el usuario no hubiese ingresado credenciales.
* **Modificaciones Realizadas:**
  * Se actualizaron las barras de navegación en los 4 componentes principales (`landing-page`, `agenda-medica`, `dashboard`, `historia-clinica`).
  * Si `authService.isLoggedIn()` es `false`:
    * Se oculta el perfil médico.
    * Se despliega un botón claro para **"Iniciar Sesión"** o **"Portal Médico"**.
  * Si `authService.isLoggedIn()` es `true`:
    * Se muestra el avatar SVG correspondiente (`doctor-female.svg` o `doctor-male.svg`).
    * Se visualiza el nombre real digitado con su título formal (`Dr. [Nombre]` o `Dra. [Nombre]`).
    * Se agrega el botón discreto para **"Cerrar Sesión"**.
* **Justificación:** Elimina la incongruencia de interfaces donde un usuario anónimo observaba una sesión ajena abierta, reforzando la coherencia en la navegación.

---

### 2.7. Protección de Privacidad de Datos de Pacientes en el Dashboard
* **Situación Inicial:** Si un usuario no autenticado ingresaba a la ruta `/dashboard`, la aplicación mostraba inmediatamente la cola de pacientes con nombres, horas de cita, diagnósticos y signos vitales en tiempo real.
* **Modificaciones Realizadas:**
  * Se envolvió la vista médica del Dashboard con la directiva `@if (authService.isLoggedIn())`.
  * Si la sesión **no** está iniciada (`@else`), se bloquea el acceso a la información confidencial y se presenta una pantalla de restricción médica con:
    1. Icono de candado de seguridad clínica (`lock`).
    2. Mensaje institucional: *"Se requiere autenticación médica para acceder a este módulo"*.
    3. Explicación de cumplimiento de privacidad y custodia de datos de salud (normativas HIPAA / Secreto Médico).
    4. Botón directo hacia el módulo de inicio de sesión: **"Iniciar Sesión como Médico"**.
    5. Botón secundario para volver a la página de inicio.
* **Justificación:** En los entornos clínicos y hospitalarios, dejar listas de pacientes visibles en terminales desatendidas constituye una vulnerabilidad grave a la privacidad del paciente. Esta pantalla asegura que ninguna información sensible sea renderizada en pantalla sin previa autenticación.

---

## 3. Matriz Comparativa: Antes vs. Después

| Aspecto | Estado Inicial | Estado Actual Implementado | Beneficio Principal |
| :--- | :--- | :--- | :--- |
| **Cabecera General** | Imagen de perfil fija con sesión ficticia | Botón "Iniciar Sesión" (anónimo) o Avatar + Nombre real (autenticado) | Claridad total del estado de sesión |
| **Identidad del Doctor** | Hardcodeado a *"Dra. Sarah Jenkins"* | Dinámico según formulario: *"Dr. Carlos"* o *"Dra. Laura"* | Personalización profesional |
| **Avatar de Usuario** | Foto JPG externa estática | Ilustraciones vectoriales SVG (`female` / `male`) locales | Alta definición, rapidez, autonomía offline |
| **Bienvenida en Dashboard** | Saludo rígido: *"Buen día, Dra."* | Saludo contextualizado: *"Buen día, Dr. [Nombre]"* | Trato protocolar adecuado |
| **Cola de Pacientes** | Visible públicamente para cualquier visitante | Oculta bajo pantalla de acceso restringido | Cumplimiento de confidencialidad clínica |
| **Agenda Médica** | Selector de médico con datos fijos | Selector sincronizado con la sesión activa | Coherencia en la asignación de turnos |
| **Historia Clínica** | Prototipo estático | SOAP interactivo, CIE-10 dinámico y filtros de timeline | Usabilidad médica real |

---

## 4. Archivos Clave del Proyecto

- [`auth.service.ts`](file:///c:/Users/user1/Desktop/Medick/medick/src/app/services/auth.service.ts): Servicio de autenticación con Angular Signals.
- [`login.component.ts`](file:///c:/Users/user1/Desktop/Medick/medick/src/app/components/login/login.component.ts) y [`login.html`](file:///c:/Users/user1/Desktop/Medick/medick/src/app/components/login/login.html): Formulario con selector de género y previsualización.
- [`dashboard.component.ts`](file:///c:/Users/user1/Desktop/Medick/medick/src/app/components/dashboard/dashboard.component.ts) y [`dashboard.html`](file:///c:/Users/user1/Desktop/Medick/medick/src/app/components/dashboard/dashboard.html): Dashboard con bloqueo de datos y pantalla de seguridad.
- [`historia-clinica.component.ts`](file:///c:/Users/user1/Desktop/Medick/medick/src/app/components/historia-clinica/historia-clinica.component.ts): Módulo de evolución SOAP y diagnósticos.
- [`agenda-medica.component.ts`](file:///c:/Users/user1/Desktop/Medick/medick/src/app/components/agenda-medica/agenda-medica.component.ts): Grilla de citas y drawer de paciente.
- [`doctor-female.svg`](file:///c:/Users/user1/Desktop/Medick/medick/public/assets/doctor-female.svg) y [`doctor-male.svg`](file:///c:/Users/user1/Desktop/Medick/medick/public/assets/doctor-male.svg): Avatares vectoriales.

---

## 5. Recomendaciones para Fases Siguientes

1. **Guardias de Enrutamiento (`CanActivateFn`):** Implementar guardias de ruta en Angular para redirigir automáticamente a `/login` si se intenta forzar la URL `/dashboard`, `/agenda` o `/historia-clinica` directamente desde la barra de direcciones.
2. **Persistencia Backend (API REST / NestJS / Firebase):** Conectar la autenticación y los registros clínicos a una base de datos relacional (PostgreSQL / MySQL) para almacenar la evolución histórica real de los pacientes.
3. **Módulo de Prescripción y Recetario Digital:** Generación de órdenes de laboratorio y recetas médicas en formato PDF con firma digital y código QR verificable.

