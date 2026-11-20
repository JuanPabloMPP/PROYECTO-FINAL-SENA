# Metodología y Guía Técnica de Construcción del Sistema Medick con Antigravity

**Documento:** Guía de Ingeniería, Organización Modular y Flujo de Desarrollo  
**Fecha:** 16 de Noviembre de 2026  
**Proyecto:** Medick - Sistema Integral de Gestión Médica e Historia Clínica Digital  
**Plataforma de Asistencia de IA:** Google Antigravity  
**Stack Tecnológico:** Angular 19 (Standalone Components, Signals), Tailwind CSS 3.4, Material Symbols  

---

## 1. Introducción y Propósito del Informe

El presente informe documenta la metodología de trabajo, arquitectura de software y flujo técnico implementado entre el **Usuario** y la plataforma de desarrollo asistido **Google Antigravity** para la concepción, estructuración y despliegue del sistema clínico **Medick**.

El proyecto nació a partir de prototipos visuales y maquetas web exportadas desde la herramienta de diseño **Google Stitch**. Mediante la asistencia de ingeniería de Antigravity, estos fragmentos de código HTML estático fueron analizados, desacoplados, convertidos en componentes independientes de Angular y orquestados dentro de una arquitectura **Single Page Application (SPA)** reactiva, escalable y segura.

```mermaid
graph TD
    A["Diseños en Google Stitch<br/>(HTML monolítico + Tailwind)"] -->|Entrega de código por el Usuario| B["Plataforma Google Antigravity"]
    B -->|Análisis y Desacoplamiento| C["Componentes Standalone Angular 19"]
    B -->|Configuración de Enrutamiento| D["<router-outlet> en app.html"]
    B -->|Estado Reactivo & Sesión| E["AuthService (Signals)"]
    C --> F["Medick SPA Completa"]
    D --> F
    E --> F
```

---

## 2. El Origen de los Diseños: Google Stitch y su Desafío Estructural

### 2.1. ¿Qué proporcionó Google Stitch?
Google Stitch es una potente herramienta de generación y diseño de interfaces que produce prototipos visuales en HTML moderno estilizados con **Tailwind CSS** y fuentes de diseño avanzadas (Material 3). El usuario suministró los códigos HTML generados para las principales pantallas del sistema:
1. Vista pública y buscador de citas (Landing Page).
2. Agenda médica semanal con grilla de horarios.
3. Dashboard operacional de métricas y cola de pacientes.
4. Expediente clínico detallado e historia médica.

### 2.2. Los desafíos del código estático original
Aunque los diseños de Stitch poseían una estética visual excelente, presentaban limitaciones fundamentales para una aplicación web real:
* **Monolitismo y duplicación:** Cada archivo HTML contenía su propia cabecera completa (`<header>`), estilos repetidos y dependencias externas pesadas.
* **Datos rígidos ("quemados"):** La identidad del médico estaba fijada de forma permanente a la *"Dra. Sarah Jenkins"*, con fotos de stock alojadas en servidores externos.
* **Ausencia de navegación e interactividad:** No existía persistencia de datos, estados de carga ni manejo de eventos (click, submit, filtros).
* **Superposición en el navegador:** Si se intentaban pegar los códigos directamente dentro de la aplicación, las pantallas se amontonaban una encima de otra sin control de navegación.

Aquí es donde la plataforma **Antigravity** intervino para convertir un conjunto de vistas estáticas en un software de nivel profesional.

---

## 3. Arquitectura de Enrutamiento y el Funcionamiento de `<router-outlet>`

Uno de los conceptos más importantes en la organización de este proyecto fue el correcto aprovechamiento de la directiva `<router-outlet></router-outlet>`.

### 3.1. ¿Qué es `<router-outlet>`?
`<router-outlet>` es una directiva nativa provista por `@angular/router`. Funciona como un **marcador de posición dinámico** (o contenedor de reemplazo) en el DOM de la aplicación. 

En lugar de que el navegador recargue toda la página web al cambiar de sección (lo que destruiría la memoria y velocidad de la aplicación), el enrutador de Angular:
1. Intercepta el cambio de URL solicitado (por ejemplo, de `/` a `/dashboard`).
2. Localiza en el archivo `app.routes.ts` qué componente corresponde a esa ruta.
3. Destruye la vista anterior y **monta de manera instantánea el nuevo componente dentro del `<router-outlet>`**.

```mermaid
sequenceDiagram
    autonumber
    actor Usuario
    participant Navegador as Navegador Web
    participant Router as Angular Router (app.routes.ts)
    participant Outlet as <router-outlet> (app.html)
    participant Componente as Componente Destino (ej: Dashboard)

    Usuario->>Navegador: Clic en enlace "Dashboard Médico" (/dashboard)
    Navegador->>Router: Evalúa ruta solicitada
    Router->>Outlet: Notifica cambio de vista activa
    Outlet->>Componente: Instancia y renderiza HTML/TS del Dashboard
    Componente-->>Usuario: Muestra la pantalla sin parpadeos ni recarga
```

### 3.2. ¿Por qué se limpió `app.html` dejándolo únicamente con `<router-outlet>`?
Al inicio del desarrollo, existía el problema de que elementos de la cabecera o secciones completas estaban declaradas dentro de `src/app/app.html`, provocando que al navegar hacia la Agenda o la Historia Clínica, la pantalla anterior permaneciera visible o superpuesta.

**La solución aplicada por Antigravity:**
Se vació por completo el archivo `app.html`, dejándolo estrictamente con:
```html
<router-outlet></router-outlet>
```
**Ventajas técnicas de esta decisión:**
* **Desacoplamiento total:** Cada módulo (`Landing`, `Login`, `Dashboard`, `Agenda`, `Historia Clínica`) es dueño absoluto de su diseño y de su propia barra de navegación.
* **Cero interferencias de estilos:** Ningún componente hereda márgenes indeseados del contenedor raíz.
* **Rutas limpias y predecibles:** El archivo [`app.routes.ts`](file:///c:/Users/user1/Desktop/Medick/medick/src/app/app.routes.ts) gestiona el flujo de toda la aplicación de manera centralizada:
  ```typescript
  export const routes: Routes = [
    { path: '', component: LandingPageComponent },
    { path: 'login', component: LoginComponent },
    { path: 'dashboard', component: DashboardComponent },
    { path: 'agenda', component: AgendaMedicaComponent },
    { path: 'historia-clinica', component: HistoriaClinicaComponent },
    { path: '**', redirectTo: '' }
  ];
  ```

---

## 4. Desglose y Funcionamiento de los Módulos Construidos

Antigravity organizó el proyecto en **5 componentes autónomos (standalone)** y **1 servicio central de estado reactivo**:

### 4.1. Módulo 1: Landing Page Pública (`landing-page/`)
* **Ubicación:** `/` (Ruta raíz).
* **Propósito:** Portal público para pacientes y visitantes que buscan atención en el centro médico.
* **Funcionamiento:**
  * Dispone de un buscador reactivo de citas con campos de Especialidad, Fecha y Doctor.
  * Integra tarjetas interactivas de servicios médicos, estadísticas de la clínica y testimonios de pacientes.
  * **Cabecera inteligente:** Antigravity conectó la cabecera con el servicio de autenticación. Si el usuario no ha iniciado sesión, muestra un botón claro de **"Iniciar Sesión"** (`/login`); si ya inició sesión, muestra el avatar personalizado del médico y su nombre.

### 4.2. Módulo 2: Login y Gestión de Identidad Médica (`login/`)
* **Ubicación:** `/login`.
* **Propósito:** Autenticación y configuración del perfil del profesional de la salud.
* **Innovaciones añadidas por Antigravity:**
  * **Selector de Género como primer campo:** Permite elegir entre `Femenino (Dra.)` y `Masculino (Dr.)`.
  * **Campo de Nombre Personalizado:** Permite al médico colocar su nombre real.
  * **Vista Previa en Tiempo Real:** Mientras el usuario escribe su nombre o cambia de género, una tarjeta interactiva previsualiza su credencial médica y su avatar en vivo.
  * **Avatares Vectoriales SVG Autónomos:** Se crearon ilustraciones médicas locales (`doctor-female.svg` y `doctor-male.svg`) que eliminan la dependencia de fotos estáticas de internet y se adaptan al género elegido.
  * **Acceso Rápido:** Botones de demostración rápida para pruebas instantáneas con un solo clic.

### 4.3. Módulo 3: Dashboard Médico Operativo (`dashboard/`)
* **Ubicación:** `/dashboard`.
* **Propósito:** Centro de comando diario del médico para controlar el flujo de consultas, urgencias y tiempos de espera.
* **Funcionamiento y Lógica de Protección:**
  * **Saludo Protocolar Reactivo:** Si ingresa una doctora, el sistema muestra *"Buen día, Dra. [Nombre]"*; si ingresa un doctor, muestra *"Buen día, Dr. [Nombre]"*.
  * **KPIs y Métricas:** Tarjetas de datos con pacientes atendidos, citas pendientes y alertas STAT de emergencia.
  * **Seguridad de Datos Clínicos:** Antigravity implementó una barrera de privacidad mediante `@if (authService.isLoggedIn())`. Si una persona intenta ver el dashboard sin haber iniciado sesión, la cola de pacientes y sus signos vitales se ocultan por completo, desplegando una pantalla de acceso restringido con candado institucional y requerimiento de autenticación médica.

### 4.4. Módulo 4: Agenda Médica Inteligente (`agenda-medica/`)
* **Ubicación:** `/agenda`.
* **Propósito:** Gestión semanal y diaria de citas y turnos de consulta.
* **Funcionamiento:**
  * Grilla horaria estructurada desde las 08:00 hasta las 14:00 con estados cromáticos (Verde: Confirmada, Naranja: En Consulta, Azul: En Espera).
  * **Sincronización con el Médico Logueado:** El selector de profesional de la cabecera adopta automáticamente el nombre y el avatar de la sesión actual iniciada.
  * **Panel Lateral (Drawer) de Paciente:** Al seleccionar una cita, se despliega un panel lateral con datos biográficos, antecedentes y acciones inmediatas (Iniciar Consulta, Reprogramar, Cancelar).

### 4.5. Módulo 5: Historia Clínica y Expediente Digital (`historia-clinica/`)
* **Ubicación:** `/historia-clinica`.
* **Propósito:** Registro médico legal y evolución de la salud del paciente.
* **Funcionamiento:**
  * **Banner Biográfico:** Muestra al paciente Roberto Mendoza (58 años), sus signos vitales actuales (PA 135/85 mmHg, FC 78 lpm, SpO2 98%) y badges de alergias críticas resaltadas en rojo.
  * **Editor de Notas SOAP:** Campos estandarizados para **S**ubjetivo (motivo de consulta), **O**bjetivo (hallazgos físicos), **A**nálisis (juicio clínico) y **P**lan (tratamiento).
  * **Catálogo Diagnóstico CIE-10 Dinámico:** Chips interactivos que permiten agregar o retirar códigos de diagnóstico internacional (`I10 - Hipertensión Primaria`, `E11 - Diabetes Mellitus`, etc.).
  * **Línea de Tiempo Médica:** Historial cronológico con filtros dinámicos por tipo de evento (Consultas, Laboratorios, Interconsultas).
  * **Modal de Nota Rápida:** Ventana emergente para registrar evoluciones urgentes en segundos.

---

## 5. El Corazón del Sistema: `AuthService` con Angular Signals

Para conectar todos los módulos entre sí y lograr que el nombre, género y avatar se reflejaran instantáneamente en toda la aplicación, Antigravity construyó un servicio centralizado: [`auth.service.ts`](file:///c:/Users/user1/Desktop/Medick/medick/src/app/services/auth.service.ts).

```typescript
// Estructura simplificada del AuthService
@Injectable({ providedIn: 'root' })
export class AuthService {
  // Señal base con el usuario actual o null
  private currentUserSignal = signal<UserProfile | null>(this.loadInitialUser());

  // Señales calculadas automáticas
  readonly isLoggedIn = computed(() => this.currentUserSignal() !== null);
  readonly salutation = computed(() => this.currentUserSignal()?.gender === 'female' ? 'Dra.' : 'Dr.');
  readonly welcomeGreeting = computed(() => `Buen día, ${this.salutation()} ${this.currentUserSignal()?.name}`);
  readonly displayAvatar = computed(() => 
    this.currentUserSignal()?.gender === 'female' ? '/assets/doctor-female.svg' : '/assets/doctor-male.svg'
  );
}
```

### ¿Por qué se usaron Signals en lugar de RxJS tradicional?
1. **Rendimiento superior:** Angular 19 actualiza únicamente los nodos del DOM que dependen de la señal modificada, sin necesidad de repintar componentes completos.
2. **Sintaxis limpia:** No requiere suscripciones manuales (`.subscribe()`) ni destrucción de observables (`takeUntil`), eliminando fugas de memoria.
3. **Persistencia Segura (SSR Safe):** Valida la presencia de `window.localStorage` para evitar errores durante el pre-renderizado del servidor.

---

## 6. Cómo Antigravity Condujo el Proceso de Desarrollo

La interacción con Antigravity permitió acelerar el ciclo de desarrollo a través de las siguientes etapas:

| Etapa | Aportación del Usuario | Intervención y Ejecución de Antigravity |
| :--- | :--- | :--- |
| **1. Prototipado** | Entrega de archivos HTML generados en Stitch | Análisis de clases Tailwind, limpieza de selectores y extracción de tokens de diseño |
| **2. Modularización** | Indicación de módulos deseados | Creación de componentes standalone, división en plantillas HTML y TypeScript limpios |
| **3. Enrutamiento** | Detección de fallos de superposición de pantallas | Desacoplamiento de `app.html` e implementación estricta de `<router-outlet>` |
| **4. Identidad y Género** | Solicitud de login con opción de género y nombre | Construcción de `AuthService` con Signals, formulario de login y creación de avatares SVG |
| **5. Seguridad y Datos** | Solicitud de proteger la cola de pacientes | Creación de pantalla de acceso restringido en el Dashboard con candado y validación de sesión |
| **6. Verificación** | Solicitud de pruebas continuas | Ejecución de compilaciones con `ng build`, depuración de bundles y corrección de fuentes offline |

---

## 7. Conclusión

Gracias a la combinación de los diseños estéticos de **Google Stitch** y la capacidad de estructuración, refactorización y lógica de ingeniería de **Google Antigravity**, el proyecto **Medick** pasó de ser una serie de maquetas HTML desconectadas a convertirse en una **plataforma médica profesional, modular, reactiva y protegida**.

El uso adecuado de `<router-outlet>`, la arquitectura basada en componentes independientes y el manejo de estado reactivo mediante Angular Signals aseguran que el sistema esté preparado para crecer con nuevos módulos, conexión a bases de datos y despliegue en entornos de producción hospitalaria.

