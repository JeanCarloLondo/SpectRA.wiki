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
# **Section 2. Needs Determination (Tomas & Alejandro)**

----

# **Section 3. User Story Mapping and Backlog Product (Emanuel & developers)**

----

# **Architecture Design (Jean)**

----

# **Interface Design (Daniel)**
# Sección 2. Determinación de Necesidades - Requisitos Funcionales

## 2.1 Técnicas de Elicitación de Requerimientos

Para determinar los principales requisitos funcionales del sistema **SpectRA**, se utilizaron las siguientes técnicas de elicitación:

### 2.1.1 Técnicas Empleadas

1. **Análisis de Stakeholders**: Identificación y análisis de los diferentes tipos de usuarios (estudiantes nuevos, visitantes, personal universitario, estudiantes prospectivos).  
2. **Casos de Uso**: Definición de escenarios de interacción para cada tipo de usuario.  
3. **Análisis del Contexto**: Evaluación del ecosistema tecnológico y las limitaciones del entorno universitario.  
4. **Benchmarking**: Revisión de soluciones AR similares en el mercado educativo.  

---

## 2.2 Requisitos Funcionales

A continuación se documentan los requisitos funcionales identificados, organizados por categorías principales:

> **Total de Requisitos**: 18 requisitos funcionales distribuidos en 6 categorías principales

### 2.2.1 RF-01: Reconocimiento y Visualización AR

| **ID** | **Nombre** | **Descripción** | **Prioridad** | **Criterios de Aceptación** |
|--------|------------|-----------------|---------------|-----------------------------|
| RF-01.1 | Reconocimiento de Edificios | El sistema debe ser capaz de reconocer edificios del campus mediante la cámara del dispositivo móvil | **Alta** | • Reconoce edificios principales con precisión >90%<br>• Tiempo de reconocimiento <3 segundos<br>• Funciona en diferentes condiciones de iluminación |
| RF-01.2 | Visualización de Modelos 3D | El sistema debe superponer modelos 3D interactivos sobre los edificios reconocidos | **Alta** | • Modelos 3D renderizados en tiempo real<br>• Alineación precisa con la estructura física<br>• Frame rate estable (>24 FPS) |
| RF-01.3 | Overlays Informativos | El sistema debe mostrar información contextual mediante overlays visuales | **Alta** | • Información clara y legible<br>• Posicionamiento coherente con el objeto<br>• Contenido actualizable dinámicamente |

### 2.2.2 RF-02: Gestión de Contenido e Información

| **ID** | **Nombre** | **Descripción** | **Prioridad** | **Criterios de Aceptación** |
|--------|------------|-----------------|---------------|-----------------------------|
| RF-02.1 | Información de Edificios | El sistema debe mostrar información básica de cada edificio (nombre, servicios, horarios) | **Alta** | • Información completa y actualizada<br>• Formato estructurado y consistente<br>• Disponible offline para edificios principales |
| RF-02.2 | Contenido Histórico | El sistema debe proporcionar contexto histórico de edificios y espacios relevantes | **Media** | • Datos históricos verificados<br>• Presentación multimedia (texto, imágenes)<br>• Contenido educativo apropiado |
| RF-02.3 | Servicios y Horarios | El sistema debe mostrar servicios disponibles y horarios de funcionamiento | **Alta** | • Información de horarios en tiempo real<br>• Estado actual de servicios (abierto/cerrado)<br>• Contacto y ubicación específica |

### 2.2.3 RF-03: Navegación y Wayfinding

| **ID** | **Nombre** | **Descripción** | **Prioridad** | **Criterios de Aceptación** |
|--------|------------|-----------------|---------------|-----------------------------|
| RF-03.1 | Flechas Direccionales AR | El sistema debe mostrar flechas direccionales AR para guiar al usuario | **Alta** | • Direcciones precisas basadas en GPS<br>• Flechas visibles y distinguibles<br>• Actualización en tiempo real del recorrido |
| RF-03.2 | Rutas Optimizadas | El sistema debe calcular rutas óptimas entre ubicaciones del campus | **Media** | • Algoritmo de ruta más corta<br>• Consideración de accesibilidad<br>• Rutas alternativas disponibles |
| RF-03.3 | Puntos de Interés | El sistema debe identificar y marcar puntos de interés relevantes | **Media** | • POIs categorizados (académico, recreativo, servicios)<br>• Filtros por tipo de interés<br>• Información detallada de cada POI |

### 2.2.4 RF-04: Gestión de Usuarios y Perfiles

| **ID** | **Nombre** | **Descripción** | **Prioridad** | **Criterios de Aceptación** |
|--------|------------|-----------------|---------------|-----------------------------|
| RF-04.1 | Modo Visitante | El sistema debe funcionar sin registro para visitantes ocasionales | **Alta** | • Acceso inmediato sin cuenta<br>• Funcionalidades básicas disponibles<br>• Experiencia fluida para tours |
| RF-04.2 | Perfiles de Usuario | El sistema debe permitir diferentes tipos de perfil (estudiante, visitante, staff) | **Media** | • Personalización por tipo de usuario<br>• Contenido relevante según perfil<br>• Preferencias guardadas localmente |
| RF-04.3 | Modo Administrador | El sistema debe incluir funcionalidades administrativas para el personal | **Baja** | • Verificación de contenido AR<br>• Acceso a métricas de uso<br>• Reportes de problemas técnicos |

### 2.2.5 RF-05: Contenido Multimedia e Interactividad

| **ID** | **Nombre** | **Descripción** | **Prioridad** | **Criterios de Aceptación** |
|--------|------------|-----------------|---------------|-----------------------------|
| RF-05.1 | Galería Multimedia | El sistema debe mostrar fotos, videos y animaciones relacionadas con cada ubicación | **Media** | • Soporte para múltiples formatos<br>• Carga optimizada según conexión<br>• Interfaz intuitiva para navegación |
| RF-05.2 | Enlaces Externos | El sistema debe proporcionar enlaces a recursos adicionales y sitios web oficiales | **Media** | • Validación de enlaces activos<br>• Apertura en navegador integrado<br>• Enlaces categorizados por relevancia |
| RF-05.3 | Tours Temáticos | El sistema debe ofrecer recorridos predefinidos según intereses específicos | **Baja** | • Tours por facultades/programas<br>• Tour histórico del campus<br>• Tour de servicios estudiantiles |

### 2.2.6 RF-06: Funcionalidades Técnicas y Rendimiento

| **ID** | **Nombre** | **Descripción** | **Prioridad** | **Criterios de Aceptación** |
|--------|------------|-----------------|---------------|-----------------------------|
| RF-06.1 | Compatibilidad Móvil | El sistema debe funcionar en dispositivos Android e iOS | **Alta** | • Compatible con Android 8.0+<br>• Compatible con iOS 12.0+<br>• Optimizado para diferentes tamaños de pantalla |
| RF-06.2 | Funcionamiento Offline | El sistema debe mantener funcionalidades básicas sin conexión a internet | **Media** | • Contenido principal disponible offline<br>• Sincronización al recuperar conexión<br>• Indicadores claros de estado de conexión |
| RF-06.3 | Geolocalización | El sistema debe utilizar GPS para mejorar la precisión del reconocimiento AR | **Alta** | • Integración con servicios de ubicación<br>• Precisión de ubicación <5 metros<br>• Manejo de permisos de ubicación |

---

## 2.3 Proceso de Documentación

### 2.3.1 Metodología Utilizada

1. **Identificación de Stakeholders**: Se definieron claramente los diferentes tipos de usuarios y sus necesidades específicas.  
2. **Mapeo de Casos de Uso**: Cada requisito fue derivado de escenarios reales de uso del sistema.  
3. **Priorización MoSCoW**: Los requisitos fueron clasificados como Alta, Media o Baja prioridad según su impacto en la funcionalidad core.  
4. **Criterios de Aceptación**: Cada requisito incluye criterios medibles y verificables para su validación.  

### 2.3.2 Evidencias Adjuntas

- Análisis de usuarios objetivo documentado en la Sección 1  
- Diagramas de contexto del sistema  
- Procesos de interacción por tipo de usuario  
- Glosario de términos técnicos  

### 2.3.3 Trazabilidad

Todos los requisitos funcionales están alineados con:  

- Los objetivos del problema identificado (navegación en campus universitarios)  
- Las capacidades técnicas de AR propuestas  
- Las limitaciones del contexto de hardware y software  
- Las expectativas de experiencia de usuario para cada perfil identificado  

---

## 2.4 Resumen Ejecutivo

### 2.4.1 Distribución por Categorías

| **Categoría** | **Total RF** | **Alta** | **Media** | **Baja** |
|---------------|-------------|----------|-----------|----------|
| Reconocimiento AR | 3 | 3 | 0 | 0 |
| Gestión Contenido | 3 | 2 | 1 | 0 |
| Navegación | 3 | 1 | 2 | 0 |
| Gestión Usuarios | 3 | 1 | 1 | 1 |
| Multimedia | 3 | 0 | 2 | 1 |
| Técnicas | 3 | 2 | 1 | 0 |
| **TOTAL** | **18** | **9** | **7** | **2** |

### 2.4.2 Prioridades del Proyecto

1. **Requisitos de Prioridad Alta (9 requisitos)**: Funcionalidades core del sistema AR que deben implementarse en la primera fase.  
2. **Requisitos de Prioridad Media (7 requisitos)**: Funcionalidades que mejoran la experiencia del usuario y se implementarán en fases posteriores.  
3. **Requisitos de Prioridad Baja (2 requisitos)**: Funcionalidades avanzadas para versiones futuras del sistema.  

---

**Nota**: Esta documentación de requisitos funcionales servirá como base para las siguientes fases del proyecto: User Story Mapping, diseño de arquitectura e interfaces de usuario.  


