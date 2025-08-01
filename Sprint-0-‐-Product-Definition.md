# **Section 1. Project Overview**

| **Section** | **Details** |
|--------------------------------------------|-----------------------------------------------------|
| **Problem Description and Software Solution** | Navigating large university campuses can often be confusing for new students and visitors, especially when trying to locate specific buildings, services, or offices. Traditional maps and signage are static, limited in interactivity, and often outdated. This lack of dynamic orientation tools can create frustration and reduce engagement with the campus environment. SpectRA addresses this challenge by proposing a mobile augmented reality (AR) solution that transforms the way people explore and understand the university campus. The software allows users to point their mobile device's camera at physical structures to reveal interactive 3D models and informative overlays in real time. These digital elements may include names, historical context, office hours, service availability, and links to additional content. This immersive experience not only improves wayfinding and access to information, but also enhances the sense of connection with the institution. By merging physical reality with digital augmentation, SpectRA creates a smarter, more engaging campus tour experience that aligns with modern expectations of interactivity and accessibility.|
----
### Team Members and Roles

| **Name**                      | **Institutional Email**        | **Role(s)**                          |
|------------------------------|--------------------------------|--------------------------------------|
| Jean Carlo Londoño Ocampo    | jclondonoo@eafit.edu.co        | Scrum Master & Architect             |
| Alejandro Garcés Ramírez     | agarcesr@eafit.edu.co          | Developer                            |
| Tomás Londoño Lopera         | tlondonol1@eafit.edu.co        | Developer                            |
| Emanuel Gonzales Quintero    | egonzalezq@eafit.edu.co        | Product Designer & Tester            |
| Daniel Zapata Acevedo        | dzapataa3@eafit.edu.co         | UX Designer                          |
----
### Target Audience and System Context

#### Target Users

The main users who will interact with the system include:

- **New Students**: First-time visitors and freshmen who are unfamiliar with the campus and need help locating classrooms, offices, or service points.
- **Visitors and Tour Groups**: External individuals attending events, open house days, or guided tours who can benefit from interactive navigation and informative overlays.
- **University Staff and Administrators**: Personnel interested in showcasing campus spaces, facilities, and institutional information in an innovative and accessible way.
- **Prospective Students**: High school graduates and potential applicants who want to explore the campus before enrollment.

#### System Context

SpectRA will interact with the following software and hardware components:

**Hardware:**
- Mobile devices (smartphones or tablets) with camera access and internet connectivity.
- Optional: University-installed AR markers or signs to assist with physical space recognition (if needed).

**Software:**
- Mobile Operating Systems: Android and iOS
- AR Development Platform: Unity + AR Foundation (or alternative AR SDKs like Vuforia or ARCore/ARKit)
- Backend: Cloud-based database for dynamic content management (e.g., Firebase, Supabase, or custom backend)
- API services (optional): For geolocation, analytics, or push notifications

#### Context Diagram 

<img width="731" height="441" alt="ContextDiagram - SpectRA" src="https://github.com/user-attachments/assets/c4673f27-606e-46f0-bdaf-4833c79cf958" />

----

### Interaction Process Description

The SpectRA system will serve multiple types of users, each with a slightly different interaction process. Below is a description of how each user type interacts with the system:

#### New Students

**Goal:** Explore the campus and locate specific buildings or services.

1. Open the SpectRA mobile application.
2. Grant camera and location permissions.
3. Point the device at a building or area within the campus.
4. The AR system recognizes the structure.
5. 3D model and overlays are displayed, showing:
   - Building name
   - Services inside
   - Schedule and historical data
6. User interacts with buttons or icons to expand information.
7. Follow directional AR arrows to navigate to another location.

---

#### Visitors / Tour Participants

**Goal:** Receive an informative, immersive campus tour.

1. Launch SpectRA app during a guided or self-guided tour.
2. Scan markers or point camera at buildings.
3. Access basic info overlays, photos, and links.
4. View rich media like animations or videos related to the university.
5. Use the app’s navigation assistant to move through different tour points.

---

#### University Staff & Administrators

**Goal:** Review or manage educational/administrative spaces through AR.

1. Use the SpectRA app in admin mode (future feature).
2. Scan building to verify current info and overlays.
3. Access extended metadata (maintenance info, room booking, etc.).
4. Optionally contribute content updates to CMS through a web portal.

---

#### Prospective Students

**Goal:** Learn about the campus environment before enrolling.

1. Download SpectRA from a promotional site or QR code.
2. Use the app in "remote exploration" mode (planned feature).
3. Browse 3D models of campus buildings.
4. Tap to reveal programs offered, testimonials, or video tours.
----

### Glossary of Terms

| **Term**                   | **Definition**                                                                                                                                      |
|---------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| **Augmented Reality (AR)** | A technology that overlays digital content (such as images, 3D models, or information) onto the physical world through a device's camera.          |
| **SpectRA**                | The name of the project. It stands for an immersive AR-based guide system designed to enhance the campus experience for students and visitors.     |
| **3D Model**               | A digital representation of a physical object or space, used in SpectRA to represent buildings or structures on campus.                           |
| **Overlay**                | Visual elements (e.g., labels, icons, animations) superimposed on the camera view to provide additional context or information.                   |
| **CMS (Content Management System)** | A backend platform that allows for the management, organization, and dynamic delivery of digital content to the SpectRA application.        |
| **Geolocation**            | The process of determining a device’s physical location using GPS or other location-based services.                                                |
| **AR Marker**              | A visual or spatial reference (like a QR code or image) used to help the AR system recognize and align digital content with the physical world.     |
| **Unity**                  | A cross-platform game engine used for developing 2D and 3D applications, including AR experiences.                                                  |
| **User Experience (UX)**   | The overall experience and satisfaction a user has when interacting with the application, including its usability and design.                      |
| **Mobile Device Sensors**  | Hardware components such as the camera, accelerometer, and gyroscope that enable AR interactions by detecting motion and orientation.              |

----
# Sección 2. Determinación de Necesidades - Requisitos Funcionales

## 2.1 Técnicas de Elicitación de Requerimientos

Para determinar los principales requisitos funcionales del sistema **SpectRA**, se aplicaron las siguientes técnicas de elicitación:

### 2.1.1 Técnicas Empleadas

1. **Análisis de Stakeholders**: Identificación de los diferentes usuarios (estudiantes nuevos, visitantes, personal universitario, estudiantes prospectivos).  
2. **Casos de Uso**: Definición de escenarios de interacción para cada tipo de usuario.  
3. **Análisis del Contexto**: Evaluación del ecosistema tecnológico y las limitaciones del entorno universitario.  
4. **Benchmarking**: Revisión de aplicaciones AR educativas existentes para extraer buenas prácticas.  

### 2.1.2 Participantes

- **Scrum Master & Arquitecto**: Jean Carlo Londoño Ocampo  
- **Desarrolladores**: Alejandro Garcés Ramírez, Tomás Londoño Lopera  
- **Diseño y Pruebas**: Emanuel Gonzales Quintero  
- **UX Designer**: Daniel Zapata Acevedo  

### 2.1.3 Cronograma de Elicitación

- **Semana 1**: Identificación de stakeholders y definición inicial de necesidades.  
- **Semana 2**: Redacción de casos de uso y validación con el equipo.  
- **Semana 3**: Revisión y priorización de requisitos.  

### 2.1.4 Evidencias Adjuntas

- Análisis de usuarios objetivo (Sección 1).  
- Diagramas de contexto del sistema.  
- Procesos de interacción por tipo de usuario.  
- Glosario de términos técnicos.  

---

## 2.2 Requisitos Funcionales

A continuación se documentan los requisitos funcionales identificados, organizados por categorías principales:

> **Total de Requisitos**: 13 requisitos funcionales distribuidos en 5 categorías principales  

### 2.2.1 RF-01: Reconocimiento y Visualización AR

| **ID** | **Nombre** | **Descripción** | **Prioridad** | **Criterios de Aceptación** |
|--------|------------|-----------------|---------------|-----------------------------|
| RF-01.1 | Reconocimiento de Edificios | El sistema debe reconocer edificios del campus mediante la cámara | **Alta** | • Precisión >90%<br>• Tiempo de reconocimiento <3s |
| RF-01.2 | Visualización de Modelos 3D | El sistema debe superponer modelos 3D interactivos sobre los edificios reconocidos | **Alta** | • Renderizado en tiempo real<br>• Frame rate >24 FPS |
| RF-01.3 | Overlays Informativos | El sistema debe mostrar información contextual sobre el edificio | **Alta** | • Información clara y legible<br>• Contenido dinámico |

### 2.2.2 RF-02: Gestión de Contenido e Información

| **ID** | **Nombre** | **Descripción** | **Prioridad** | **Criterios de Aceptación** |
|--------|------------|-----------------|---------------|-----------------------------|
| RF-02.1 | Información de Edificios | El sistema debe mostrar información básica de cada edificio (nombre, servicios, horarios) | **Alta** | • Información actualizada<br>• Formato estructurado |
| RF-02.2 | Contenido Histórico | El sistema debe proporcionar contexto histórico de edificios relevantes | **Media** | • Datos verificados<br>• Presentación multimedia |
| RF-02.3 | Servicios y Horarios | El sistema debe mostrar servicios disponibles y horarios de funcionamiento | **Alta** | • Estado actual de servicios<br>• Horarios visibles |

### 2.2.3 RF-03: Navegación y Wayfinding

| **ID** | **Nombre** | **Descripción** | **Prioridad** | **Criterios de Aceptación** |
|--------|------------|-----------------|---------------|-----------------------------|
| RF-03.1 | Flechas Direccionales AR | El sistema debe mostrar flechas AR para guiar al usuario | **Alta** | • Direcciones precisas<br>• Actualización en tiempo real |
| RF-03.3 | Puntos de Interés | El sistema debe marcar puntos de interés relevantes | **Media** | • POIs categorizados<br>• Información básica disponible |

### 2.2.4 RF-04: Gestión de Usuarios y Perfiles

| **ID** | **Nombre** | **Descripción** | **Prioridad** | **Criterios de Aceptación** |
|--------|------------|-----------------|---------------|-----------------------------|
| RF-04.1 | Modo Visitante | El sistema debe funcionar sin registro para visitantes | **Alta** | • Acceso inmediato<br>• Funciones básicas disponibles |
| RF-04.2 | Perfiles de Usuario | El sistema debe permitir diferentes perfiles (estudiante, visitante, staff) | **Media** | • Contenido adaptado al perfil<br>• Preferencias guardadas |
| RF-04.3 | Modo Administrador | El sistema debe incluir funcionalidades para el personal administrativo | **Baja** | • Verificación de contenido<br>• Acceso a métricas |

### 2.2.5 RF-05: Contenido Multimedia e Interactividad

| **ID** | **Nombre** | **Descripción** | **Prioridad** | **Criterios de Aceptación** |
|--------|------------|-----------------|---------------|-----------------------------|
| RF-05.1 | Galería Multimedia | El sistema debe mostrar fotos y videos relacionados con cada ubicación | **Media** | • Soporte de formatos comunes<br>• Carga optimizada |
| RF-05.2 | Enlaces Externos | El sistema debe proporcionar enlaces a recursos adicionales | **Media** | • Enlaces activos<br>• Apertura en navegador integrado |

---

## 2.3 Resumen Ejecutivo

### 2.3.1 Distribución por Categorías

| **Categoría** | **Total RF** | **Alta** | **Media** | **Baja** |
|---------------|-------------|----------|-----------|----------|
| Reconocimiento AR | 3 | 3 | 0 | 0 |
| Gestión Contenido | 3 | 2 | 1 | 0 |
| Navegación | 2 | 1 | 1 | 0 |
| Gestión Usuarios | 3 | 1 | 1 | 1 |
| Multimedia | 2 | 0 | 2 | 0 |
| **TOTAL** | **13** | **7** | **5** | **1** |

---

**Nota**: Esta documentación de requisitos funcionales incluye las técnicas, participantes, cronograma y evidencias de elicitación, de acuerdo con los lineamientos de la asignatura.  



----

# **Section 3. User Story Mapping and Backlog Product (Emanuel & developers)**

----

# **Architecture Design (Jean)**

----

# **Interface Design (Daniel)**
