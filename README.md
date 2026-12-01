<div align="center">

<img src="assets/imagenes-caratula/logo-upc.png" alt="Logo de la upc" width="200"/>

# Universidad Peruana de Ciencias Aplicadas

# Facultad de Ingeniería

# Ingeniería de Software

### Periodo: UG-2do Semestre 2026 Pregrado (ciclo 2026-20)

### Curso: 1ASI0729 - Desarrollo de Aplicaciones Open Source

### NRC: 7800

### Docente: Robles Fernández, Iván

## Informe de Trabajo Final

### Startup: Vantara

### Producto: Hatarium

### Integrantes:

<table>
  <thead>
    <tr>
      <th align="center">Código</th>
      <th align="center">Apellidos y Nombres</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">U20241B645</td>
      <td align="left">Linares Rodríguez, Franco Orlando</td>
    </tr>
    <tr>
      <td align="center">U20241A860</td>
      <td align="left">Ayllón Pauccar, Juan David</td>
    </tr>
    <tr>
      <td align="center">U20241D483</td>
      <td align="left">Taza Curay, Eduardo Miguel</td>
    </tr>
    <tr>
      <td align="center">U202416272</td>
      <td align="left">Asmat Alminco, Martín</td>
    </tr>
    <tr>
      <td align="center">U202516291</td>
      <td align="left">Meza Tataje, David</td>
    </tr>
  </tbody>
</table>

### Diciembre 2026

</div>

<div style="page-break-after: always;"></div>


# Registro de Versiones del Informe

| Versión | Fecha | Autor | Descripción Modificada |
|:-------:|:----------:|:------------------------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 0.1 | 29/08/26 | Asmat Alminco, Martin Alejandro | Redacción de User Stories (colaborativo), definición de Style Guidelines, elaboración de C4: Container Diagram, modelado de 2 Bounded Contexts (Componentes y Diagrama de Clases) y Entrevistas. |
| 0.2 | 30/08/26 | Linares Rodriguez, Franco Orlando | Elaboración del Solution Profile, definición del Product Backlog, diseño del Database Diagram, modelado de 2 Bounded Contexts (Componentes y Diagrama de Clases) y Entrevistas. |
| 0.3 | 31/08/26 | Taza Curay, Eduardo Miguel | Elaboración del Análisis de Competidores, desarrollo de Impact Mapping, Information Architecture (colaborativo), modelado de 2 Bounded Contexts (Componentes y Diagrama de Clases) y Entrevistas. |
| 0.4 | 01/09/26 | Meza Tataje, David | Redacción de User Stories (colaborativo), desarrollo de Prototyping: Web Application & Landing Page (Wireframes y Mockups), modelado de 2 Bounded Contexts (Componentes y Diagrama de Clases) y Entrevistas. |
| 0.5 | 02/09/26 | Ayllon Pauccar, Juan David | Desarrollo de Needfinding completo, Information Architecture (colaborativo), elaboración de C4: Context Diagram, modelado de 2 Bounded Contexts (Componentes y Diagrama de Clases) y Entrevistas. |
| 0.6 | 17/09/26 | Asmat Alminco, Martín Alejandro | Diagramas de clases y de base de datos por bounded context, componentes DDD y Design-Level Event Storming de todos los bounded contexts. |
| 0.7 | 17/09/26 | Linares Rodríguez, Franco Orlando | Style Guidelines, wireframes, mock-ups, wireflow, user flow y prototipo de la Landing Page y de la Web Application. |
| 0.8 | 17/09/26 | Ayllon Pauccar, Juan David | Análisis de entrevistas, User Personas, User Task Matrix, User Journey Mapping, Empathy Mapping y Ubiquitous Language. |
| 0.9 | 17/09/26 | Meza Tataje, David | Capítulo V (Sprint 1, configuración del entorno y despliegue de la Landing) y primera versión del Student Outcome. |
| 1.0 | 18/09/26 | Ayllon Pauccar, Juan David | Conclusiones y consolidación del informe en la rama develop. |
| 1.1 | 03/10/26 | Asmat Alminco, Martín Alejandro | Ajustes de la carátula y del Registro de Versiones; eliminación de caracteres no reconocidos. |
| 1.2 | 06/10/26 | Ayllon Pauccar, Juan David | Corrección de los diagramas C4 Container y Components. |
| 1.3 | 06/10/26 | Meza Tataje, David | Sección 5.2.2 Sprint 2: documentación, evidencias de ejecución y Team Collaboration Insights. |
| 1.4 | 12/11/26 | Taza Curay, Eduardo Miguel | Entrevistas de validación del productor ganadero y del veterinario, y evidencias asociadas. |
| 1.5 | 12/11/26 | Meza Tataje, David | Sección 5.2.3 Sprint 3: backlog, evidencias y assets; actualización de las preguntas de validación. |
| 1.6 | 15/11/26 | Asmat Alminco, Martín Alejandro | Evaluación según heurísticas (5.3.3) con evidencias y actualización de la descripción de las entrevistas de validación. |
| 1.7 | 15/11/26 | Meza Tataje, David | Evidencias Swagger de los escenarios A y B del Sprint 3, segunda entrevista a veterinario y enlaces a los videos About the Product y About the Team. |
| 1.8 | 23/11/26 | Asmat Alminco, Martín Alejandro | Corrección de la carátula, del Registro de Versiones y de la estructura del Student Outcome; eliminación de encabezados duplicados; reestructuración del Lean UX (problem statement, cinco tipos de assumptions y una hypothesis por feature assumption); corrección de los perfiles de integrantes y de las citas de la sección 1.3. |
| 1.9 | 23/11/26 | Asmat Alminco, Martín Alejandro | Ampliación del Impact Mapping con objetivos SMART y trazabilidad a historias; reordenamiento del Product Backlog por valor de negocio e incorporación de historias de pagos, perfil y notificaciones; alineación de los IDs de los backlogs y escenarios de los Sprints 2 y 3 con el Capítulo III. |
| 2.0 | 24/11/26 | Equipo Vantara | Incorporación del Sprint 4 con el servicio IoT simulado para monitoreo de pulso y temperatura, gestión de anomalías, reportes de telemetría, correcciones de UX y evidencias de cierre y despliegue final. |

# Project Report Collaboration Insights

- Link del repositorio del informe: [https://github.com/upc-pre-202620-1asi0729-7800-vantara/vantara-report.git](https://github.com/upc-pre-202620-1asi0729-7800-vantara/vantara-report.git)
- Link del repositorio de la Landing Page: [https://github.com/upc-pre-202620-1asi0729-7800-vantara/vantara-website.git](https://github.com/upc-pre-202620-1asi0729-7800-vantara/vantara-website.git)
- Link del repositorio del BackEnd: [https://github.com/upc-pre-202620-1asi0729-7800-vantara/vantara-platform.git](https://github.com/upc-pre-202620-1asi0729-7800-vantara/vantara-platform.git)


El informe se elabora en el repositorio indicado, bajo Git Flow: cada capítulo o sección se redacta en una rama `feature/*` (`feature/caratula`, `feature/capitulo-1` a `feature/capitulo-5`, `feature/conclusiones-referencias`, entre otras), se integra en `develop` mediante *pull request* y, al cierre de cada entrega, `develop` se fusiona en `main`. Las tareas principales abarcadas fueron:
- La investigación del negocio y de la problemática a resolver, recopilando información de fuentes confiables que permitieron comprender el sector y las necesidades de los usuarios.
- La redacción de los capítulos del informe: descripción de la startup, perfil de la solución, segmentos objetivo, competidores, entrevistas, needfinding, especificación de requisitos, diseño del producto, implementación, validación y despliegue.
- La documentación de la evidencia de cada Sprint y de las sesiones de validación con usuarios.

### Evolución del informe por etapa

| Etapa | Periodo | Trabajo realizado en el informe | Versiones del registro |
| :--- | :--- | :--- | :---: |
| 1 | 27/08/26 - 18/09/26 | Estructura del informe, carátula, Capítulos I a V iniciales, diagramas por bounded context, diseño del producto, needfinding, Sprint 1 y conclusiones. | 0.1 - 1.0 |
| 2 | 29/09/26 - 06/10/26 | Correcciones a la carátula y al registro de versiones, ajustes de los diagramas C4 y documentación del Sprint 2. | 1.1 - 1.3 |
| 3 | 11/11/26 - 15/11/26 | Entrevistas de validación, Sprint 3, evidencias de servicios, evaluación según heurísticas y enlaces a los videos About the Product y About the Team. | 1.4 - 1.7 |
| 4 | 23/11/26 | Correcciones de carátula, registro de versiones, Lean UX y perfiles de integrantes, a partir de la auditoría del informe. | 1.8 |

### Participación de los integrantes

Commits no fusionados registrados en la rama `develop` del repositorio del informe (cada integrante puede aparecer con más de un usuario de GitHub):

| Integrante | Commits |
| :--- | :---: |
| Asmat Alminco, Martín Alejandro | 22 |
| Linares Rodríguez, Franco Orlando | 22 |
| Meza Tataje, David | 21 |
| Taza Curay, Eduardo Miguel | 17 |
| Ayllon Pauccar, Juan David | 14 |

<img src="assets/img-commits-report.png" width="100%" alt="commits">

# Contenido

## Tabla de contenidos

* [Capítulo I: Introducción](#capítulo-i-introducción)
    * [1.1. Startup Profile](#11-startup-profile)
        * [1.1.1. Descripción de la Startup](#111-descripción-de-la-startup)
        * [1.1.2. Perfiles de integrantes del equipo](#112-perfiles-de-integrantes-del-equipo)
    * [1.2. Solution Profile](#12-solution-profile)
        * [1.2.1. Antecedentes y problemática](#121-antecedentes-y-problemática)
        * [1.2.2. Lean UX Process](#122-lean-ux-process)
            * [1.2.2.1. Lean UX Problem Statements](#1221-lean-ux-problem-statements)
            * [1.2.2.2. Lean UX Assumptions](#1222-lean-ux-assumptions)
            * [1.2.2.3. Lean UX Hypothesis Statements](#1223-lean-ux-hypothesis-statements)
            * [1.2.2.4. Lean UX Canvas](#1224-lean-ux-canvas)
    * [1.3. Segmentos objetivo](#13-segmentos-objetivo)
* [Capítulo II: Requirements Elicitation & Analysis](#capítulo-ii-requirements-elicitation--analysis)
    * [2.1. Competidores](#21-competidores)
        * [2.1.1. Análisis competitivo](#211-análisis-competitivo)
        * [2.1.2. Estrategias y tácticas frente a competidores](#212-estrategias-y-tácticas-frente-a-competidores)
    * [2.2. Entrevistas](#22-entrevistas)
        * [2.2.1. Diseño de entrevistas](#221-diseño-de-entrevistas)
        * [2.2.2. Registro de entrevistas](#222-registro-de-entrevistas)
        * [2.2.3. Análisis de entrevistas](#223-análisis-de-entrevistas)
    * [2.3. Needfinding](#23-needfinding)
        * [2.3.1. User Personas](#231-user-personas)
        * [2.3.2. User Task Matrix](#232-user-task-matrix)
        * [2.3.3. User Journey Mapping](#233-user-journey-mapping)
        * [2.3.4. Empathy Mapping](#234-empathy-mapping)
    * [2.4. Big Picture Event Storming](#24-big-picture-event-storming)
    * [2.5. Ubiquitous Language](#25-ubiquitous-language)
* [Capítulo III: Requirements Specification](#capítulo-iii-requirements-specification)
    * [3.1. User Stories](#31-user-stories)
    * [3.2. Impact Mapping](#32-impact-mapping)
    * [3.3. Product Backlog](#33-product-backlog)
* [Capítulo IV: Product Design](#capítulo-iv-product-design)
    * [4.1. Style Guidelines](#41-style-guidelines)
        * [4.1.1. General Style Guidelines](#411-general-style-guidelines)
        * [4.1.2. Web Style Guidelines](#412-web-style-guidelines)
    * [4.2. Information Architecture](#42-information-architecture)
        * [4.2.1. Organization Systems](#421-organization-systems)
        * [4.2.2. Labeling Systems](#422-labeling-systems)
        * [4.2.3. SEO Tags and Meta Tags](#423-seo-tags-and-meta-tags)
        * [4.2.4. Searching Systems](#424-searching-systems)
        * [4.2.5. Navigation Systems](#425-navigation-systems)
    * [4.3. Landing Page UI Design](#43-landing-page-ui-design)
        * [4.3.1. Landing Page Wireframe](#431-landing-page-wireframe)
        * [4.3.2. Landing Page Mock-up](#432-landing-page-mock-up)
    * [4.4. Web Applications UX/UI Design](#44-web-applications-uxui-design)
        * [4.4.1. Web Applications Wireframes](#441-web-applications-wireframes)
        * [4.4.2. Web Applications Wireflow Diagrams](#442-web-applications-wireflow-diagrams)
        * [4.4.3. Web Applications Mock-ups](#443-web-applications-mock-ups)
        * [4.4.4. Web Applications User Flow Diagrams](#444-web-applications-user-flow-diagrams)
    * [4.5. Web Applications Prototyping](#45-web-applications-prototyping)
    * [4.6. Domain-Driven Software Architecture](#46-domain-driven-software-architecture)
        * [4.6.1. Design-Level Event Storming](#461-design-level-event-storming)
        * [4.6.2. Software Architecture Context Diagram](#462-software-architecture-context-diagram)
        * [4.6.3. Software Architecture Container Diagrams](#463-software-architecture-container-diagrams)
        * [4.6.4. Software Architecture Components Diagrams](#464-software-architecture-components-diagrams)
    * [4.7. Software Object-Oriented Design](#47-software-object-oriented-design)
        * [4.7.1. Class Diagrams](#471-class-diagrams)
    * [4.8. Database Design](#48-database-design)
        * [4.8.1. Database Diagrams](#481-database-diagrams)
* [Capítulo V: Product Implementation, Validation & Deployment](#capítulo-v-product-implementation-validation--deployment)
    * [5.1. Software Configuration Management](#51-software-configuration-management)
        * [5.1.1. Software Development Environment Configuration](#511-software-development-environment-configuration)
        * [5.1.2. Source Code Management](#512-source-code-management)
        * [5.1.3. Source Code Style Guide & Conventions](#513-source-code-style-guide--conventions)
        * [5.1.4. Software Deployment Configuration](#514-software-deployment-configuration)
    * [5.2. Landing Page, Services & Applications Implementation](#52-landing-page-services--applications-implementation)
        * [5.2.1. Sprint 1](#521-sprint-1)
            * [5.2.1.1. Sprint Planning 1](#5211-sprint-planning-1)
            * [5.2.1.2. Aspect Leaders and Collaborators](#5212-aspect-leaders-and-collaborators)
            * [5.2.1.3. Sprint Backlog 1](#5213-sprint-backlog-1)
            * [5.2.1.4. Development Evidence for Sprint Review](#5214-development-evidence-for-sprint-review)
            * [5.2.1.5. Execution Evidence for Sprint Review](#5215-execution-evidence-for-sprint-review)
            * [5.2.1.6. Services Documentation Evidence for Sprint Review](#5216-services-documentation-evidence-for-sprint-review)
            * [5.2.1.7. Software Deployment Evidence for Sprint Review](#5217-software-deployment-evidence-for-sprint-review)
            * [5.2.1.8. Team Collaboration Insights during Sprint](#5218-team-collaboration-insights-during-sprint)
        * [5.2.2. Sprint 2](#522-sprint-2)
            * [5.2.2.1. Sprint Planning 2](#5221-sprint-planning-2)
            * [5.2.2.2. Aspect Leaders and Collaborators](#5222-aspect-leaders-and-collaborators)
            * [5.2.2.3. Sprint Backlog 2](#5223-sprint-backlog-2)
            * [5.2.2.4. Development Evidence for Sprint Review](#5224-development-evidence-for-sprint-review)
            * [5.2.2.5. Execution Evidence for Sprint Review](#5225-execution-evidence-for-sprint-review)
            * [5.2.2.6. Services Documentation Evidence for Sprint Review](#5226-services-documentation-evidence-for-sprint-review)
            * [5.2.2.7. Software Deployment Evidence for Sprint Review](#5227-software-deployment-evidence-for-sprint-review)
            * [5.2.2.8. Team Collaboration Insights during Sprint](#5228-team-collaboration-insights-during-sprint)
        * [5.2.3. Sprint 3](#523-sprint-3)
            * [5.2.3.1. Sprint Planning 3](#5231-sprint-planning-3)
            * [5.2.3.2. Aspect Leaders and Collaborators](#5232-aspect-leaders-and-collaborators)
            * [5.2.3.3. Sprint Backlog 3](#5233-sprint-backlog-3)
            * [5.2.3.4. Development Evidence for Sprint Review](#5234-development-evidence-for-sprint-review)
            * [5.2.3.5. Testing Suite Evidence for Sprint Review](#5235-testing-suite-evidence-for-sprint-review)
            * [5.2.3.6. Execution Evidence for Sprint Review](#5236-execution-evidence-for-sprint-review)
            * [5.2.3.7. Services Documentation Evidence for Sprint Review](#5237-services-documentation-evidence-for-sprint-review)
            * [5.2.3.8. Software Deployment Evidence for Sprint Review](#5238-software-deployment-evidence-for-sprint-review)
            * [5.2.3.9. Team Collaboration Insights during Sprint](#5239-team-collaboration-insights-during-sprint)
        * [5.2.4. Sprint 4](#524-sprint-4)
            * [5.2.4.1. Sprint Planning 4](#5241-sprint-planning-4)
            * [5.2.4.2. Aspect Leaders and Collaborators](#5242-aspect-leaders-and-collaborators)
            * [5.2.4.3. Sprint Backlog 4](#5243-sprint-backlog-4)
            * [5.2.4.4. Development Evidence for Sprint Review](#5244-development-evidence-for-sprint-review)
            * [5.2.4.5. Execution Evidence for Sprint Review](#5245-execution-evidence-for-sprint-review)
            * [5.2.4.6. Services Documentation Evidence for Sprint Review](#5246-services-documentation-evidence-for-sprint-review)
            * [5.2.4.7. Software Deployment Evidence for Sprint Review](#5247-software-deployment-evidence-for-sprint-review)
            * [5.2.4.8. Team Collaboration Insights during Sprint](#5248-team-collaboration-insights-during-sprint)
    * [5.3. Validation Interviews](#53-validation-interviews)
        * [5.3.1. Diseño de Entrevistas](#531-diseño-de-entrevistas)
        * [5.3.2. Registro de Entrevistas](#532-registro-de-entrevistas)
        * [5.3.3. Evaluaciones según heurísticas](#533-evaluaciones-según-heurísticas)
    * [5.4. Video About-the-Product](#54-video-about-the-product)
* [Conclusiones y Recomendaciones](#conclusiones-y-recomendaciones)
* [Bibliografía](#bibliografía)
* [Video About-the-Team](#video-about-the-team)
* [Anexos](#anexos)


# Student Outcome

## ABET - EAC - Student Outcome 7

**Criterio:** *La capacidad de adquirir y aplicar nuevos conocimientos según sea necesario, utilizando estrategias de aprendizaje apropiadas.*

En el siguiente cuadro se describe las acciones realizadas y enunciados de conclusiones por parte del grupo, que permiten sustentar el haber alcanzado el logro del ABET - EAC - Student Outcome 7.

| **Criterio específico** | **Acciones realizadas** | **Conclusiones** |
| :--- | :--- | :--- |
| **Actualiza conceptos y conocimientos necesarios para su desarrollo profesional y en especial para su proyecto en soluciones de software.** | **Meza Tataje, David**<br>- **AV1:** Investigé los patrones tácticos de Domain-Driven Design (DDD) y la diagramación UML para la especificación del dominio ganadero.<br><br>**AV2:** Profundicé mis conocimientos en desarrollo frontend mediante la actualización y despliegue de la versión final de la Landing Page de Hatarium, incluyendo la sección About the Product. Fortalecí mis conocimientos en gestión ágil mediante la elaboración del Product Backlog y Sprint 3 del Capítulo V. Asimismo, adquirí conocimientos en desarrollo backend para los módulos de Veterinary and Health.<br><br>**TB2:** Profundicé en la integración de servicios IoT simulados para el monitoreo de pulso y temperatura de los bovinos, aplicando detección de anomalías y generación automática de citas veterinarias dentro de Veterinary & Health.<br><br>**Linares Rodríguez, Franco Orlando**<br>- **AV1:** Investigué técnicas de investigación cualitativa (5W's y 2H's) para estructurar el análisis de antecedentes y la problemática del sector ganadero.<br><br>**AV2:** Profundicé mis conocimientos en investigación y validación de requerimientos mediante el diseño y registro de entrevistas para el Capítulo V. Desarrollé el formulario del curso TRS y actualicé el README. Asimismo, fortalecí mis conocimientos en desarrollo backend mediante la implementación del módulo de Livestock Management.<br><br>**TB2:** Adquirí conocimientos en visualización de telemetría y generación de reportes por animal y rango de fechas, integrando datos simulados de sensores en Livestock Management y Reports & Analytics.<br><br>**Ayllón Pauccar, Juan David**<br>- **AV1:** Adquirí conocimientos en prototipado de alta fidelidad y sistemas de diseño utilizando Figma.<br><br>**AV2:** Fortalecí mis conocimientos en investigación y documentación mediante el registro de entrevistas para el Capítulo V y el desarrollo del Capítulo 4 del curso TRS. Asimismo, profundicé en el desarrollo backend mediante la implementación de los módulos de Reproduction e IAM.<br><br>**TB2:** Apliqué correcciones de diseño y usabilidad derivadas de la validación, y validé los flujos integrados del monitoreo IoT en la Web Application.<br><br>**Taza Curay, Eduardo Miguel**<br>- **AV1:** Investigué sobre la metodología Event Storming e Impact Mapping.<br><br>**AV2:** Amplié mis conocimientos en investigación y validación de usuarios mediante el registro de entrevistas para el Capítulo V. Reforcé mis competencias en documentación académica mediante el desarrollo del Capítulo 2 del curso TRS. Asimismo, profundicé en el desarrollo backend mediante la implementación del módulo de Notification.<br><br>**TB2:** Reforcé la automatización de notificaciones ante anomalías de signos vitales y las correcciones de experiencia de usuario del centro de notificaciones.<br><br>**Asmat Alminco, Martín**<br>- **AV1:** Investigué sobre el Modelo C4 para la especificación de la arquitectura de software.<br><br>**AV2:** Fortalecí mis conocimientos en investigación y recopilación de información mediante el registro de entrevistas para el Capítulo V. Asimismo, desarrollé el Capítulo 5 del curso TRS y amplié mis competencias en desarrollo backend mediante la implementación de los módulos de IAM y Reproduction.<br><br>**TB2:** Profundicé en la implementación de endpoints de telemetría simulada, la integración del servicio externo IoT (simulado) y el despliegue final en AWS. | **AV1:** El equipo Vantara incorporó un conjunto amplio y diverso de metodologías y herramientas para el desarrollo de la solución SaaS Hatarium.<br><br>**AV2:** El equipo Vantara amplió sus conocimientos técnicos y profesionales durante el desarrollo de la segunda entrega de Hatarium, incorporando nuevas competencias en desarrollo backend, implementación de módulos del sistema, investigación y validación mediante entrevistas, documentación técnica y gestión ágil del proyecto.<br><br>**TB2:** En la entrega final (TB2), el equipo Vantara consolidó los conocimientos adquiridos en las entregas previas al integrar un servicio IoT simulado para el monitoreo de signos vitales del ganado, la detección de anomalías, la generación automática de notificaciones y citas, y el cierre de las correcciones de diseño, culminando con el despliegue final de la solución. |
| **Reconoce la necesidad del aprendizaje permanente para el desempeño profesional y el desarrollo de proyectos en soluciones de software.** | **Meza Tataje, David**<br>- **AV1:** Reconocí que el liderazgo técnico y el modelado táctico bajo DDD exigen una actualización continua para garantizar arquitecturas escalables y mantenibles en proyectos SaaS. Identifiqué que los estándares de diseño y maquetación web evolucionan rápidamente, lo que me motivó a profundizar en guías de estilos CSS y buenas prácticas de desarrollo frontend.<br><br>- **AV2:** Reconocí la importancia de mantenerme actualizado en tecnologías frontend y prácticas de despliegue para garantizar la calidad de la Landing Page de Hatarium. Asimismo, comprendí que la gestión ágil requiere fortalecer continuamente mis conocimientos sobre planificación de sprints y priorización del Product Backlog. También identifiqué la necesidad de seguir aprendiendo sobre desarrollo backend para construir módulos funcionales y escalables.<br><br>**TB2:** Reconocí que la integración de dispositivos IoT y la automatización de flujos sanitarios exigen una actualización continua en arquitecturas orientadas a servicios y en buenas prácticas de simulación.<br><br>**Linares Rodríguez, Franco Orlando**<br>- **AV1:** Comprendí que la definición de propuestas de valor y la estructuración de criterios de aceptación Gherkin requieren un aprendizaje constante para traducir necesidades de negocio en especificaciones técnicas claras. Reconocí que el desarrollo frontend responsivo exige mantenerse al día en estándares de maquetación e inspección web.<br><br>- **AV2:** Comprendí que la investigación continua y la aplicación de técnicas de entrevista son fundamentales para identificar las necesidades de los usuarios y validar los requerimientos de una solución de software. Asimismo, reconocí la importancia de actualizar mis conocimientos en desarrollo backend, documentación técnica y herramientas de gestión para contribuir a una implementación organizada y mantenible del sistema.<br><br>**TB2:** Comprendí la importancia de seguir aprendiendo sobre telemetría y analítica de datos para construir reportes útiles a partir de lecturas simuladas de sensores.<br><br>**Ayllón Pauccar, Juan David**<br>- **AV1:** Identifiqué que el diseño de interfaces (UI/UX) para usuarios del sector agropecuario requiere comprender profundamente sus necesidades mediante el estudio constante de metodologías de investigación cualitativa. Valoré la importancia de actualizarme en herramientas de prototipado como Figma para acelerar la validación visual antes del desarrollo.<br><br>- **AV2:** Reconocí que el desarrollo de sistemas basados en una arquitectura organizada exige un aprendizaje permanente sobre patrones de diseño, separación de responsabilidades y desarrollo backend. Comprendí que la implementación de módulos como Reproduction e IAM requiere profundizar continuamente en los conceptos arquitectónicos para garantizar la integración y mantenibilidad de la solución.<br><br>**TB2:** Identifiqué que la validación continua de la experiencia de usuario requiere mantenerme actualizado en criterios de usabilidad y diseño inclusivo.<br><br>**Taza Curay, Eduardo Miguel**<br>- **AV1:** Reconocí que el modelado del dominio mediante Event Storming y la especificación de requerimientos requieren formación permanente para evitar ambigüedades en la arquitectura del software. Comprendí que la implementación de formularios web con validación en tiempo real demanda la adopción constante de buenas prácticas de usabilidad.<br><br>- **AV2:** Identifiqué que el desarrollo de funcionalidades de notificaciones requiere actualizar constantemente mis conocimientos sobre desarrollo backend y organización de componentes de software. Asimismo, comprendí que la investigación y documentación de entrevistas son procesos que demandan aprendizaje continuo para mejorar la comprensión de los usuarios y la calidad de los requerimientos del proyecto.<br><br>**TB2:** Reconocí la necesidad de dominar la orquestación de notificaciones automáticas y su integración con otros módulos para ofrecer alertas oportunas al usuario.<br><br>**Asmat Alminco, Martín**<br>- **AV1:** Acepté que las prácticas de integración y despliegue continuo (DevOps) evolucionan rápidamente, exigiendo un estudio ininterrumpido para mantener productos de software listos para producción. Reconocí que el diseño de arquitecturas con el Modelo C4 es un pilar profesional que debo seguir fortaleciendo a lo largo de mi carrera.<br><br>- **AV2:** Reconocí que la implementación de módulos como IAM y Reproduction requiere fortalecer continuamente mis conocimientos sobre arquitectura de software y desarrollo backend. Asimismo, comprendí que la documentación técnica y el registro de entrevistas son actividades que necesitan actualización constante para mantener una adecuada relación entre las necesidades identificadas y las funcionalidades desarrolladas.<br><br>**TB2:** Comprendí que el despliegue en la nube y la integración de servicios externos demandan un aprendizaje permanente en infraestructura, redes y seguridad. | **AV1:** El equipo Vantara reconoce de manera colectiva que la construcción de una solución SaaS de calidad como Hatarium exige una actitud de aprendizaje permanente y proactivo. A lo largo de esta entrega, cada integrante identificó de forma autónoma las áreas de conocimiento que debía fortalecer desde el análisis de usuarios e investigación de dominio hasta la especificación de arquitectura y despliegue cloud, demostrando capacidad de adaptación continua frente a los estándares de la industria del software.<br><br>**AV2:** El equipo Vantara reafirmó la importancia del aprendizaje permanente como parte fundamental del desarrollo profesional en ingeniería de software. Durante esta entrega, los integrantes identificaron la necesidad de seguir fortaleciendo sus competencias en desarrollo backend, arquitectura de software, investigación de usuarios, documentación técnica y gestión ágil. La implementación de nuevos módulos y la elaboración de entregables de investigación permitieron reconocer que la actualización constante de conocimientos es indispensable para construir soluciones tecnológicas funcionales, escalables y alineadas con las necesidades de los usuarios.<br><br>**TB2:** El equipo Vantara reafirmó que la incorporación de tecnologías emergentes como el IoT y la automatización de flujos sanitarios exige una actualización permanente en integración de servicios, analítica de datos, experiencia de usuario y despliegue en la nube, consolidando una cultura de aprendizaje continuo a lo largo del proyecto. |<div style="page-break-before: always;"></div>

# Capítulo I: Introducción

## 1.1. Startup Profile
En este capítulo se presenta la información general de Vantara como startup, incluyendo su descripción, misión, visión y los perfiles de los integrantes del equipo. Asimismo, se expone el perfil de la solución propuesta, que abarca el análisis de antecedentes y la problemática identificada, el proceso Lean UX aplicado, y la definición de los segmentos objetivo.
### 1.1.1. Descripción de Startup
Vantara es una startup peruana de tecnología agropecuaria fundada por un equipo de estudiantes de
Ingeniería de Software de la Universidad Peruana de Ciencias Aplicadas(UPC). Nace como respuesta a una
problemática real y urgente en el sector ganadero peruano: la ausencia de herramientas digitales accesibles que
permitan a los productores, tanto independientes como empresariales, gestionar su ganado de manera
eficiente, trazable y sostenible.


| Misión                                                                                                                                                                                                                                                                                                                                                                                       | Visión                                                                                                                                                      |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Empoderar a los ganaderos peruanos con una plataforma tecnológica accesible que simplifique la gestión de su ganado, mejore su productividad y promueva una ganadería sostenible y responsable. | Ser la plataforma de gestión ganadera líder en Latinoamérica, impulsando la transformación digital del sector agropecuario con tecnología innovadora al servicio del bienestar animal y el desarrollo rural. |


### 1.1.2. Perfiles de integrantes del equipo
|                                                                                     |Integrantes del equipo|Código de estudiante| Carrera | Conocimientos/Habilidades                                                                                                                                                                                                                                                      |
|-------------------------------------------------------------------------------------| --- | --- | --- |--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <img src="assets/img_franco.jpg" alt="Foto de Franco Linares" width="120"> | Franco Orlando Linares Rodríguez | U20241B645 | Ingeniería de Software |Soy Franco Linares, estudiante de quinto ciclo de Ingeniería de Software. Desde el primer momento que elegí mi carrera sabía que había tomado una buena decisión. En los últimos 3 años he aprendido lo apasionado que soy con la programación, específicamente con el lenguaje programación C++ donde he desarrollado mis habilidades durante la carrera. También cuento con conocimientos básicos en HTML5, CSS3 y JavaScript, además de conocimientos en lenguajes de consulta de bases de datos como SQL. Me considero respetuoso, solidario, trabajador y bueno trabajando en equipo.|
| <img src="assets/img_juan.jpg" alt="Foto de Juan Ayllón" width="120"> | Juan David Ayllón Pauccar | U20241A860 | Ingeniería de Software | Estudiante de sexto ciclo de Ingeniería de Software en la UPC. Cuento con conocimientos técnicos avanzados en desarrollo con C++, SQL, Python Intermedio, HTML, CSS. Me distingo por ser un integrante responsable y con gran capacidad de comunicación, facilitando la coordinación y el flujo de trabajo dentro del equipo. |
| <img src="assets/img_edu.png" alt="Foto de Eduardo Taza" width="120"> | Taza Curay, Eduardo Miguel| U20241D483 | Ingeniería de Software |  Soy Eduardo Taza Curay estudiante de Ingeniería de Software, tengo 19 años, los lenguajes que conozco son C++, Python, HTML, CSS, JavaScript y SQL. Me considero una persona colaboradora, empática, responsable y justa. En busca de aprender siempre más y a trabajar en equipo para lograr los objetivos del proyecto. |
| <img src="assets/martin-foto.jpg" alt="Foto de Martín Asmat" width="120"> | Asmat Alminco, Martín Alejandro | U202416272 | Ingeniería de Software | Soy estudiante de sexto ciclo de la carrera de Ingeniería de Software. Cuento con experiencia en lenguajes de programación como Python y C++ para proyectos enfocados en el desarrollo de habilidades computacionales, las cuales apliqué en proyectos académicos enfocados en solucionar un problema a través de procesos de documentación de Ingeniería de Software. Dentro del equipo, cumplo el rol de un full stack al realizar actividades de documentación y programación a un nivel medio. Considero que soy una persona responsable y adaptable a distintas situaciones con buen time-management.                                                                                          |
| <img src="assets/Foto-David.jpg" alt="Foto de David Meza" width="120"> | Meza Tataje, David | U202516291 | Ingeniería de Software | Soy David Meza estudiante de Ingeniería de Software, tengo 21 años, con conocimientos en C++, Java y C# a nivel intermedio, además de experiencia básica en el desarrollo de aplicaciones web con HTML, CSS, JavaScript y SQL. Me considero una persona colaboradora y responsable, siempre dispuesto a aprender y a trabajar en equipo para lograr los objetivos del proyecto.                                                                                                                                                                                                                                                                               |


## 1.2. Solution Profile

### 1.2.1. Antecedentes y problemática

El sector ganadero peruano representa una actividad económica importante para miles de familias rurales. Según EY Perú (2024), el sector agrario aportó el 3,6 % del PBI nacional en 2023 y empleó aproximadamente al 24 % de la Población Económicamente Activa. Sin embargo, muchos productores ganaderos aún gestionan información mediante registros manuales o herramientas poco centralizadas, dificultando el control de datos relacionados con salud, reproducción, vacunación y producción animal. Esta situación se relaciona con las brechas de digitalización existentes en las zonas rurales de América Latina, señaladas por la CEPAL y FAO (2021).

Ante esta problemática, diferentes investigaciones han demostrado la utilidad de las aplicaciones web en la gestión ganadera y veterinaria. Amado Dávila (2021) desarrolló un sistema web para gestionar procesos como registro de animales, preñez, partos, enfermedades y vacunaciones, facilitando el acceso a la información y la toma de decisiones. Asimismo, Ruiz Villanueva y Escobar Saldaña (2024) evidenciaron mejoras en el registro y consulta de información mediante un sistema web para la gestión veterinaria. De manera similar, Machado et al. (2010) demostraron que las plataformas web pueden apoyar el análisis y la toma de decisiones en sistemas de producción ganadera.

Finalmente, el crecimiento de la conectividad rural favorece la implementación de este tipo de soluciones. Según OSIPTEL (2024), el acceso a internet en hogares rurales del Perú aumentó de 41,5 % en 2019 a cerca del 83 % en 2024, generando mejores condiciones para la adopción de herramientas digitales orientadas a productores ganaderos y médicos veterinarios.

Aplicando la técnica de las 5W's y 2H's, se identificaron los siguientes aspectos clave del problema.

> What(¿Qué?): Los productores ganaderos y médicos veterinarios en el Perú carecen de una plataforma web centralizada e integrada que les permita gestionar, analizar y consultar en tiempo real el historial clínico, reproducción, vacunación y trazabilidad de sus hatos. Esta ausencia de herramientas digitales accesibles provoca un manejo fragmentado de la información, usualmente relegado a cuadernos de notas o archivos dispersos, lo que obstaculiza la toma de decisiones oportunas y estratégicas sobre el rendimiento productivo y la salud animal.

> Who (¿Quién?): Los principales afectados son, por un lado, los productores ganaderos independientes y empresas agropecuarias que requieren supervisar indicadores de producción, ciclos reproductivos y trazabilidad de su ganado desde paneles informativos, y por otro lado, los médicos veterinarios especializados que necesitan un portal de trabajo accesible para consultar historiales clínicos detallados, registrar diagnósticos y auditar campañas de vacunación.

> Where (¿Dónde?): La problemática se sitúa en las regiones ganaderas y zonas rurales productivas del Perú. Sin embargo, con la expansión sostenida de la infraestructura de conectividad rural, la cual alcanzó una penetración de internet en cerca del 83 % de hogares rurales según OSIPTEL (2024), existe el escenario idóneo para implementar una plataforma web responsive accesible desde computadoras de escritorio, laptops y tabletas a través de cualquier navegador estándar.

> When (¿Cuándo?): Se trata de una necesidad continua que se presenta durante todo el ciclo productivo anual, manifestándose diariamente al momento de registrar eventos biológicos como partos, secados y destetes, durante las inspecciones sanitarias periódicas de los veterinarios y al momento de realizar consolidaciones de datos o reportes de producción.

> Why (¿Por qué?): La dependencia de métodos manuales o no centralizados incrementa el margen de error en el registro de datos, propicia la pérdida de historiales veterinarios críticos y retrasa el diagnóstico de afecciones reproductivas o epidemias. Esta falta de visibilidad analítica genera pérdidas económicas sustanciales, reduce la rentabilidad del negocio ganadero y compromete la sostenibilidad del sector en el país.

> How (¿Cómo?): Se aborda mediante el diseño e implementación de una plataforma web abierta (Open Source) construida con una arquitectura orientada al dominio (Domain-Driven Design), la cual integra paneles de administración para analítica de datos, módulos de gestión de registros ganaderos, seguimiento de historiales clínicos y herramientas de interacción fluida entre el ganadero y el veterinario a través de navegadores web.

> How Much (¿Cuánto?): Para los usuarios representa una reducción significativa de las pérdidas económicas provocadas por errores de trazabilidad o diagnósticos tardíos, optimizando los tiempos de gestión administrativa y mejorando la productividad del hato, mientras que para la solución se plantea un modelo de sostenibilidad escalable basado en un esquema SaaS web de bajo costo adaptado al sector agropecuario regional.

### 1.2.2. Lean UX Process

### 1.2.2.1. Lean UX Problem Statements
**Domain:** Gestión tecnológica del sector ganadero peruano.

**Customer Segments:** Productores ganaderos peruanos (independientes y empresariales) que buscan digitalizar y optimizar la gestión de su ganado desde una plataforma web centralizada, y veterinarios especializados que requieren herramientas para brindar seguimiento clínico remoto y oportuno a sus pacientes.

**Pain points:** 
* Los ganaderos independientes llevan registros manuales dispersos en cuadernos o Excel, lo que genera pérdida de información, desorganización y demoras en la atención animal.
* Las empresas ganaderas enfrentan dificultades para coordinar personal, gestionar grandes volúmenes de datos y mantener la trazabilidad del ganado de manera eficiente a través de sistemas no centralizados.
* Ambos segmentos sufren por la falta de un canal unificado y accesible para intercambiar historiales clínicos y coordinar atención veterinaria oportuna.
* La reducida disponibilidad de software especializado accesible vía web limita el análisis avanzado de datos productivos y de salud en el sector.

**Gap:** Existe una brecha significativa entre las necesidades de gestión del sector ganadero peruano y la oferta de plataformas web abiertas, accesibles, adaptadas al navegador y orientadas a la sostenibilidad y el bienestar animal.

**Visión / Strategy:** Desarrollar una plataforma web intuitiva y *responsive*, que centralice la gestión ganadera, optimice el trabajo del veterinario y empodere a los productores con paneles de analítica en tiempo real para tomar decisiones fundamentadas.

**Initial Segment:** Productores ganaderos y médicos veterinarios del Perú, mayores de 18 años, ubicados en zonas rurales o periurbanas, que buscan mejorar la organización y control de sus operaciones con herramientas digitales accesibles desde cualquier navegador.

**Problem Statement (template *Brand new initiative*):**

El estado actual de la gestión tecnológica del sector ganadero peruano se ha centrado principalmente en productores y empresas que llevan sus registros en cuadernos, hojas de cálculo o sistemas no centralizados, y en veterinarios que dependen de fichas físicas y archivos dispersos para dar seguimiento clínico.

Lo que los productos y servicios existentes no logran atender es la ausencia de una plataforma web abierta, accesible desde el navegador y adaptada al contexto peruano, que unifique el inventario del hato, el historial sanitario y la coordinación entre el productor y el médico veterinario.

Nuestro producto, Hatarium, atenderá esta brecha mediante una plataforma web *responsive* y bajo un esquema SaaS de bajo costo, que centraliza la gestión del ganado, optimiza el trabajo del veterinario y ofrece paneles de analítica para la toma de decisiones.

Nuestro foco inicial serán los productores ganaderos y los médicos veterinarios del Perú, mayores de 18 años, en zonas rurales o periurbanas.

Sabremos que tenemos éxito cuando veamos que:
* al menos el 75 % de los nuevos usuarios crea su cuenta y registra su primer hato o ficha clínica en su primera sesión, sin asistencia técnica;
* el tiempo promedio de generación de reportes de producción y salud se reduce en un 40 % frente a los métodos manuales;
* al menos el 60 % de los veterinarios registrados emite diagnósticos o valida historiales sanitarios en la plataforma cada mes;
* los productores que usan la plataforma reportan una disminución del 25 % en incidencias sanitarias no controladas tras seis meses de uso;
* menos del 5 % de los usuarios manifiesta inquietudes sobre la privacidad o la pérdida de sus datos.

---

### 1.2.2.2. Lean UX Assumptions

Las assumptions se organizan en los cinco tipos que define Lean UX. Cada enunciado es una creencia del equipo que se validará con los segmentos objetivo; los identificadores permiten referenciarlas desde las hypotheses (1.2.2.3).

#### Business Assumptions
Creencias de alto nivel sobre la posición en el mercado, la viabilidad, la monetización y las capacidades del equipo.

| ID | Assumption |
| :--- | :--- |
| BA1 | No existe en el Perú una plataforma web abierta, accesible y adaptada a ganaderos y veterinarios, por lo que Hatarium ocupa un espacio de mercado sin atender. |
| BA2 | Un modelo SaaS web de bajo costo, con suscripción, es viable y asequible tanto para productores independientes como para empresas ganaderas. |
| BA3 | Si atendemos a ganaderos y veterinarios en una misma plataforma, fidelizamos a ambos segmentos a la vez, porque cada uno aporta valor al otro. |
| BA4 | El aumento de la conectividad rural (cerca del 83 % de hogares con internet, según OSIPTEL, 2024) permite que una solución web llegue a los segmentos objetivo. |
| BA5 | Una arquitectura orientada al dominio (DDD) y tecnologías Open Source permiten al equipo evolucionar y mantener el producto con los recursos disponibles. |

#### Business Outcome Assumptions
Cambios medibles que indican que el negocio tiene éxito.

| ID | Assumption |
| :--- | :--- |
| BO1 | Al menos el 75 % de los nuevos usuarios creará su cuenta y registrará su primer hato o ficha clínica en su primera sesión, sin asistencia técnica. |
| BO2 | El tiempo promedio de generación de reportes de producción y salud se reducirá en un 40 % frente a los métodos manuales. |
| BO3 | Al menos el 60 % de los veterinarios registrados emitirá diagnósticos o validará historiales sanitarios en la plataforma cada mes. |
| BO4 | Los productores que usen la plataforma reportarán una disminución del 25 % en incidencias sanitarias no controladas tras seis meses de uso. |
| BO5 | Menos del 5 % de los usuarios manifestará inquietudes sobre la privacidad o la pérdida de sus datos en las evaluaciones de usabilidad y encuestas. |
| BO6 | Hatarium alcanzará al menos 200 usuarios activos (ganaderos y veterinarios) en seis meses. |
| BO7 | Los productores mejorarán en un 35 % el control sanitario y la gestión de su ganado en seis meses. |

#### User Assumptions
Perfiles de usuario, segmentos y actores que interactuarán con el sistema.

| ID | Assumption |
| :--- | :--- |
| UA1 | Los productores ganaderos, independientemente de su nivel tecnológico, adoptarán una plataforma web si es fácil de usar, intuitiva y resuelve problemas concretos de su día a día. |
| UA2 | Los productores llevan hoy sus registros en cuadernos, hojas de cálculo o archivos dispersos, y están dispuestos a migrarlos si el cambio no les exige instalaciones complejas. |
| UA3 | Los ganaderos y veterinarios usarán la plataforma desde los dispositivos que ya poseen (computadoras, tablets o smartphones) a través de un navegador. |
| UA4 | Los veterinarios especializados atienden a varios productores y necesitan historiales clínicos portátiles, confiables y organizados. |
| UA5 | Los usuarios confiarán en la plataforma solo si garantiza la privacidad y la integridad de su información productiva y veterinaria. |

#### User Outcome and Benefit Assumptions
Objetivos que los usuarios quieren alcanzar y el valor que obtienen al usar el producto.

| ID | Assumption |
| :--- | :--- |
| UB1 | Los usuarios incorporarán tecnología si perciben beneficios tangibles en ahorro de tiempo, reducción de pérdidas y mejora en la salud de sus animales. |
| UB2 | Los ganaderos quieren tener su inventario centralizado y conocer el estado sanitario de cada animal sin depender de cuadernos que se pierden o se dañan. |
| UB3 | Los ganaderos priorizan soluciones rápidas, por lo que las funciones más usadas deben estar accesibles en pocos clics. |
| UB4 | Los veterinarios quieren consultar el historial clínico completo del animal antes de tratarlo y registrar diagnósticos y tratamientos de forma remota y ordenada. |
| UB5 | Los productores quieren coordinar citas con el veterinario y recibir recordatorios de vacunas y alertas sanitarias a tiempo. |

#### Feature Assumptions
Funcionalidades que el equipo propone desarrollar para satisfacer las necesidades de los usuarios y del negocio.

| ID | Assumption |
| :--- | :--- |
| FA1 | Si digitalizamos el registro y la administración del ganado y de los lotes en una plataforma web centralizada, los productores mejorarán la organización y la trazabilidad de su inventario animal. |
| FA2 | Si ofrecemos seguimiento sanitario (historial clínico, vacunas y alertas sanitarias), los ganaderos detectarán a tiempo los problemas de salud y reducirán las pérdidas por enfermedades prevenibles. |
| FA3 | Si ofrecemos planificación y registro de la alimentación, los productores optimizarán el uso de recursos y reducirán desperdicios. |
| FA4 | Si ofrecemos seguimiento reproductivo (preñez, parto, secado y destete), los ganaderos incrementarán la productividad de sus hatos. |
| FA5 | Si integramos un módulo para veterinarios (citas, visitas técnicas, diagnósticos, tratamientos y vacunas), aumentaremos la confianza de los ganaderos y la adopción por parte de los veterinarios. |
| FA6 | Si ofrecemos paneles y reportes productivos y sanitarios, los productores tomarán decisiones con datos actualizados y reducirán el tiempo que dedican a consolidar información. |
| FA7 | Si entregamos una plataforma web *responsive*, con navegación clara y una interfaz sencilla, ganaderos y veterinarios podrán gestionar la información desde cualquier dispositivo con poca fricción. |
| FA8 | Si protegemos los datos con autenticación por roles y buenas prácticas de seguridad web, los usuarios confiarán en la plataforma y almacenarán en ella información crítica. |

---

### 1.2.2.3. Lean UX Hypothesis Statements

Se formula una hypothesis por cada Feature Assumption (FA1 a FA8), con el template de Lean UX:

> **Creemos que lograremos** [business outcome] **si** [personas] **alcanzan** [beneficio / user outcome] **con** [feature o solución].

Los Business Outcome (BO) corresponden a la sección 1.2.2.2 y definen el criterio de éxito de cada hypothesis. Esta trazabilidad se retoma en las Conclusiones, donde cada hypothesis se contrasta con los resultados de la validación.

**H1** (feature assumption FA1; business outcome BO1; user outcome UB2)

> **Creemos que lograremos** que al menos el 75 % de los nuevos usuarios cree su cuenta y registre su primer hato o ficha clínica en su primera sesión, sin asistencia técnica,
> **si** los productores ganaderos
> **alcanzan** el beneficio de que tengan su inventario centralizado y conozcan el estado sanitario de cada animal sin depender de cuadernos,
> **con** un módulo de registro y administración de ganado y lotes.

**H2** (feature assumption FA2; business outcome BO4; user outcome UB5)

> **Creemos que lograremos** que los productores reporten una disminución del 25 % en incidencias sanitarias no controladas tras seis meses de uso,
> **si** los productores ganaderos
> **alcanzan** el beneficio de que reciban a tiempo recordatorios de vacunas y alertas sanitarias, y coordinen citas con el veterinario,
> **con** seguimiento sanitario con historial clínico, vacunas y alertas.

**H3** (feature assumption FA3; business outcome BO7; user outcome UB1)

> **Creemos que lograremos** que los productores mejoren en un 35 % el control sanitario y la gestión de su ganado en seis meses,
> **si** los productores ganaderos
> **alcanzan** el beneficio de que ahorren tiempo y reduzcan desperdicios de recursos,
> **con** planificación y registro de la alimentación del hato.

**H4** (feature assumption FA4; business outcome BO7; user outcome UB1)

> **Creemos que lograremos** que los productores mejoren en un 35 % el control sanitario y la gestión de su ganado en seis meses,
> **si** los productores ganaderos
> **alcanzan** el beneficio de que den seguimiento ordenado a su ciclo reproductivo y aumenten la productividad del hato,
> **con** seguimiento reproductivo con registro de preñez, parto, secado y destete.

**H5** (feature assumption FA5; business outcome BO3; user outcome UB4)

> **Creemos que lograremos** que al menos el 60 % de los veterinarios registrados emita diagnósticos o valide historiales sanitarios en la plataforma cada mes,
> **si** los médicos veterinarios
> **alcanzan** el beneficio de que consulten el historial clínico completo antes de tratar al animal y registren diagnósticos y tratamientos de forma remota y ordenada,
> **con** un módulo veterinario con citas, visitas técnicas, diagnósticos, tratamientos y vacunas.

**H6** (feature assumption FA6; business outcome BO2; user outcome UB1)

> **Creemos que lograremos** que el tiempo de generación de reportes de producción y salud se reduzca en un 40 % frente a los métodos manuales,
> **si** los productores ganaderos
> **alcanzan** el beneficio de que decidan con datos actualizados y ahorren el tiempo que hoy dedican a consolidar información,
> **con** paneles y reportes productivos y sanitarios.

**H7** (feature assumption FA7; business outcome BO6; user outcome UB3)

> **Creemos que lograremos** que Hatarium alcance al menos 200 usuarios activos en seis meses,
> **si** los productores ganaderos y los médicos veterinarios
> **alcanzan** el beneficio de que accedan en pocos clics a las funciones que más usan, desde cualquier dispositivo con navegador,
> **con** una aplicación web *responsive* con navegación clara e interfaz sencilla.

**H8** (feature assumption FA8; business outcome BO5; user outcome UA5)

> **Creemos que lograremos** que menos del 5 % de los usuarios manifieste inquietudes sobre la privacidad o la pérdida de sus datos,
> **si** los productores ganaderos y los médicos veterinarios
> **alcanzan** el beneficio de que confíen en que su información productiva y clínica es privada e íntegra,
> **con** autenticación por roles y buenas prácticas de seguridad web.

### 1.2.2.4. Lean UX Canvas

![LeanUXCanvas](assets/Lean%20UX%20Canvas.jpg)

## 1.3. Segmentos objetivo

Hatarium ha sido diseñada considerando la diversidad del ecosistema ganadero peruano. A partir del análisis del dominio del problema, se identificaron dos segmentos objetivo con necesidades, motivaciones y características diferenciadas.

### Segmento 1: Productores Ganaderos (Independientes y Empresariales)
Este segmento agrupa a los actores del sector ganadero peruano que se dedican a la crianza, manejo y comercialización de animales, abarcando desde pequeños productores independientes con rebaños reducidos hasta empresas ganaderas de mediana y gran escala.

**Características demográficas:**
* **País:** Perú, con foco principal en zonas rurales y periurbanas de la sierra, selva y costa.
* **Género:** Femenino y masculino.
* **Edad:** Mayores de 18 años, en etapa productiva activa.
* **Ocupación:** Ganaderos independientes, administradores o gestores de empresas ganaderas.
* **Estado civil:** Todos los estados civiles.
* **Nivel socioeconómico:** Todos los niveles, con mayor concentración en NSE C y D para productores independientes, y NSE B y C para empresas ganaderas.

**Datos estadísticos de sustento:**
* Se estima que al menos el 15% de las muertes animales en granjas peruanas se relaciona con la falta de acceso oportuno a atención veterinaria, generando pérdidas equivalentes a aproximadamente el 20% de los ingresos anuales del productor.
* Alrededor del 60% de las operaciones ganaderas empresariales en el Perú enfrenta deficiencias en el seguimiento constante de estándares de bienestar animal.
* Cerca del 70% de los establecimientos ganaderos presenta una gestión inadecuada de registros e inventarios físicos, dificultando la trazabilidad y la toma de decisiones oportunas.
* La expansión sostenida del acceso a internet en zonas rurales del Perú (alcanzando cerca del 83% de hogares según OSIPTEL, 2024) habilita el uso de aplicaciones web *responsive* ejecutables desde navegadores en computadoras, tablets y smartphones.

---

### Segmento 2: Veterinarios Especializados
Este segmento comprende a profesionales de la medicina veterinaria con especialización o experiencia en ganado bovino, ovino, caprino u otras especies de producción, que brindan servicios de atención clínica, preventiva y reproductiva a productores del sector.

**Características demográficas:**
* **País:** Perú, con presencia tanto en zonas urbanas (clínicas, laboratorios y consultorios) como en zonas rurales (atención técnica y veterinaria en campo).
* **Género:** Femenino y masculino.
* **Edad:** Entre 23 y 55 años, en etapa profesional activa.
* **Ocupación:** Médicos veterinarios independientes o adscritos a empresas ganaderas, clínicas veterinarias e instituciones del agro.
* **Nivel de educación:** Educación superior completa, con título profesional en Medicina Veterinaria o Zootecnia.
* **Nivel socioeconómico:** NSE B y C.

**Datos estadísticos de sustento:**
* Según el Colegio Médico Veterinario del Perú, el país cuenta con miles de profesionales colegiados, de los cuales una parte relevante se orienta a la producción pecuaria y medicina de grandes animales.
* La escasa presencia continua de veterinarios en zonas rurales explica gran parte de la mortalidad animal evitable, demostrando la necesidad de un portal web que organice y centralice el contacto y la gestión remota con los productores.
* La digitalización de historiales clínicos y registros de tratamientos es aún incipiente en el país, lo que representa una oportunidad directa para que **Hatarium** se posicione como la herramienta web de referencia para este segmento.

<div style="page-break-before: always;"></div>

# Capítulo II: Requirements Elicitation & Analysis

## 2.1. Competidores

En esta sección se analiza el panorama competitivo relacionado con las plataformas digitales orientadas a la gestión ganadera. El análisis permite identificar las principales características, fortalezas, debilidades y estrategias de soluciones existentes en el mercado, con el propósito de determinar oportunidades de diferenciación para Vantara.

### 2.1.1. Análisis competitivo

#### Competitive Analysis Landscape

<table border="1" cellspacing="0" cellpadding="7" width="100%">

<tr>
<th colspan="6" align="left">
Competitive Analysis Landscape
</th>
</tr>

<tr>
<th colspan="2" rowspan="2" align="left" valign="middle">
¿Por qué realizar este análisis?
</th>

<th colspan="4" align="left">
Escriba en el recuadro la pregunta que busca responder o el objetivo de este análisis.
</th>
</tr>

<tr>
<td colspan="4" align="left">
El objetivo del análisis es identificar las principales brechas existentes entre las soluciones digitales de gestión ganadera disponibles en el mercado, con el propósito de reconocer oportunidades de diferenciación que permitan posicionar a Vantara como una plataforma accesible y adaptada a las necesidades de los ganaderos y veterinarios del Perú.
</td>
</tr>


<tr>

<th colspan="2" align="left" valign="middle">
(En la cabecera colocar por cada competidor nombre y logo)
</th>

<th align="center" valign="middle">
Hatarium
<br><br>
<img src="assets/vantara-logo.png" width="85">
</th>

<th align="center" valign="middle">
CattleMax
<br><br>
<img src="assets/cattlemax-logo.png" width="85">
</th>

<th align="center" valign="middle">
Herdwatch
<br><br>
<img src="assets/Herdwatch-logo.png" width="85">
</th>

<th align="center" valign="middle">
Farmbrite
<br><br>
<img src="assets/farmbrite-logo.png" width="85">
</th>

</tr>


<tr>

<th rowspan="2" align="center" valign="top">
Perfil
</th>

<th align="center" valign="middle">
Overview
</th>

<td valign="top">
Plataforma web agropecuaria enfocada en digitalizar y centralizar la gestión ganadera mediante una plataforma web para productores y veterinarios.
</td>

<td valign="top">
Software especializado en gestión de ganado bovino, orientado al registro y control de información productiva, sanitaria y reproductiva.
</td>

<td valign="top">
Plataforma de gestión ganadera orientada al uso en campo, permitiendo registrar animales, salud, reproducción y productividad.
</td>

<td valign="top">
Plataforma integral para la administración agrícola y ganadera, con herramientas para animales, producción, finanzas e inventarios.
</td>

</tr>


<tr>

<th align="center" valign="middle">
Ventaja competitiva
</th>

<td valign="top">
Adaptación al contexto peruano e integración de ganaderos y veterinarios dentro de una plataforma web centralizada.
</td>

<td valign="top">
Alta especialización en ganado bovino y amplia profundidad en registros reproductivos, productivos y genealógicos.
</td>

<td valign="top">
Facilidad de uso directamente en campo y posibilidad de trabajar en situaciones de conectividad limitada.
</td>

<td valign="top">
Amplia variedad de funcionalidades agrícolas y ganaderas integradas dentro de un mismo sistema.
</td>

</tr>


<tr>

<th rowspan="2" align="center" valign="top">
Perfil de Marketing
</th>

<th align="center" valign="middle">
Mercado Objetivo
</th>

<td valign="top">
Productores ganaderos independientes, empresas ganaderas y médicos veterinarios del Perú.
</td>

<td valign="top">
Productores y criadores de ganado bovino que requieren un control detallado de sus animales.
</td>

<td valign="top">
Pequeños, medianos y grandes productores ganaderos que realizan actividades directamente en campo.
</td>

<td valign="top">
Productores agrícolas y ganaderos de distintos tamaños y con diferentes especies.
</td>

</tr>


<tr>

<th align="center" valign="middle">
Estrategias de Marketing
</th>

<td valign="top">
Posicionamiento basado en accesibilidad, simplicidad, enfoque local y adaptación a las necesidades del sector ganadero peruano.
</td>

<td valign="top">
Promoción de su experiencia en el sector, soporte especializado, capacitación y planes según las necesidades del productor.
</td>

<td valign="top">
Diferenciación mediante facilidad de uso, trabajo en campo y acceso desde distintos dispositivos.
</td>

<td valign="top">
Planes escalonados, recursos educativos y promoción de una solución integral para la administración agropecuaria.
</td>

</tr>


<tr>

<th rowspan="3" align="center" valign="top">
Perfil de Productos
</th>

<th align="center" valign="middle">
Productos y servicios
</th>

<td valign="top">
Registro de ganado.<br>
Historial sanitario.<br>
Vacunas y tratamientos.<br>
Seguimiento reproductivo.<br>
Gestión de alimentación.<br>
Reportes.<br>
Gestión veterinaria.
</td>

<td valign="top">
Inventario bovino.<br>
Salud y tratamientos.<br>
Reproducción.<br>
Partos y destete.<br>
Pedigrí.<br>
Pasturas.<br>
Registros productivos.
</td>

<td valign="top">
Registro de animales.<br>
Salud y tratamientos.<br>
Reproducción.<br>
Partos.<br>
Control de peso.<br>
Pasturas.<br>
Reportes.
</td>

<td valign="top">
Gestión multiespecie.<br>
Salud.<br>
Reproducción.<br>
Alimentación.<br>
Inventarios.<br>
Finanzas.<br>
Reportes y analítica.
</td>

</tr>


<tr>

<th align="center" valign="middle">
Precios y costos
</th>

<td valign="top">
Modelo SaaS de bajo costo orientado al mercado peruano. Precio pendiente de validación.
</td>

<td valign="top">
Planes de suscripción que varían según el número de animales y las necesidades de la operación.
</td>

<td valign="top">
Cuenta con opciones gratuitas y planes de pago según las funcionalidades y tamaño de la explotación.
</td>

<td valign="top">
Planes de suscripción escalonados según las funcionalidades y capacidades requeridas.
</td>

</tr>


<tr>

<th align="center" valign="middle">
Canales de distribución
</th>

<td valign="top">
Plataforma web accesible mediante navegador desde computadoras, laptops, tablets y dispositivos compatibles.
</td>

<td valign="top">
Plataforma web en la nube y acceso mediante dispositivos móviles.
</td>

<td valign="top">
Acceso desde teléfonos, tablets y computadoras.
</td>

<td valign="top">
Plataforma web y aplicaciones para dispositivos móviles.
</td>

</tr>


<tr>

<th rowspan="4" align="center" valign="top">
Análisis SWOT
</th>

<th align="center" valign="middle">
Fortalezas
</th>

<td valign="top">
Adaptación al Perú.<br>
Integración ganadero-veterinario.<br>
Información centralizada.<br>
Interfaz sencilla.
</td>

<td valign="top">
Experiencia en el mercado.<br>
Especialización bovina.<br>
Registros detallados.<br>
Gestión reproductiva avanzada.
</td>

<td valign="top">
Facilidad de uso.<br>
Trabajo en campo.<br>
Acceso multiplataforma.<br>
Soporte para baja conectividad.
</td>

<td valign="top">
Amplia cobertura funcional.<br>
Soporte multiespecie.<br>
Gestión financiera.<br>
Reportes y analítica.
</td>

</tr>


<tr>

<th align="center" valign="middle">
Debilidades
</th>

<td valign="top">
Marca nueva.<br>
Bajo reconocimiento inicial.<br>
Menor madurez frente a soluciones consolidadas.
</td>

<td valign="top">
Principalmente orientado a bovinos.<br>
Poca adaptación específica al mercado peruano.
</td>

<td valign="top">
Orientación principalmente a mercados internacionales.<br>
Poca adaptación específica al Perú.
</td>

<td valign="top">
Mayor complejidad por su cantidad de funciones.<br>
Puede resultar excesivo para pequeños productores.
</td>

</tr>


<tr>

<th align="center" valign="middle">
Oportunidades
</th>

<td valign="top">
Digitalización del sector ganadero peruano.<br>
Mayor conectividad rural.<br>
Necesidad de centralizar información sanitaria.<br>
Integración entre productores y veterinarios.
</td>

<td valign="top">
Expansión hacia nuevos mercados.<br>
Integración con tecnologías de monitoreo ganadero.
</td>

<td valign="top">
Expansión hacia Latinoamérica.<br>
Crecimiento de la digitalización del trabajo de campo.
</td>

<td valign="top">
Crecimiento de la gestión agropecuaria digital.<br>
Expansión hacia nuevos mercados y tipos de explotación.
</td>

</tr>


<tr>

<th align="center" valign="middle">
Amenazas
</th>

<td valign="top">
Competidores internacionales.<br>
Resistencia al cambio tecnológico.<br>
Limitaciones económicas de algunos productores.
</td>

<td valign="top">
Soluciones más económicas.<br>
Plataformas multiespecie.<br>
Nuevos competidores regionales.
</td>

<td valign="top">
Plataformas locales mejor adaptadas.<br>
Competidores con herramientas analíticas avanzadas.
</td>

<td valign="top">
Soluciones especializadas exclusivamente en ganadería.<br>
Competidores de menor costo y mayor simplicidad.
</td>

</tr>

</table>

### 2.1.2. Estrategias y tácticas frente a competidores

**1. Estrategia de Cercanía y Confianza**  
Generar confianza inicial mostrando acompañamiento directo y humano, reduciendo la curva de aprendizaje tecnológica en el entorno web.

* **Tácticas:**
  * Ofrecer sesiones 1:1 gratuitas de inducción y demostración del portal web para cada nuevo cliente o asociación ganadera.
  * Crear un servicio de soporte directo vía WhatsApp/Telegram con tiempos de respuesta cortos y asistencia en el uso del sistema web.

**2. Estrategia de Transparencia y Justicia en Costos**  
Posicionar a **Hatarium** como una marca honesta, justa y alineada a la realidad económica de los productores locales y médicos veterinarios.

* **Tácticas:**
  * Diseñar un esquema de precios SaaS simple y transparente (modelo "lo que ves es lo que pagas" con opción freemium).
  * Publicar comparativas abiertas en la Landing Page frente a competidores globales costosos, destacando el valor diferencial de la plataforma web.
  * Elaborar campañas de comunicación que destaquen el compromiso con la transparencia, la accesibilidad y el desarrollo local del sector pecuario.

**3. Estrategia de Comunidad y Educación Tecnológica**  
Transformar a los usuarios en promotores de la digitalización mediante una comunidad activa e informada sobre herramientas web.

* **Tácticas:**
  * Crear la **Comunidad Hatarium AgroTech** con foros de discusión, webinars sobre gestión ganadera y espacios de intercambio técnico.
  * Publicar guías prácticas, tutoriales de uso del portal y casos de éxito de productores y veterinarios peruanos.
  * Organizar eventos virtuales e híbridos para compartir aprendizajes sobre la gestión digital de hatos y promover la innovación colaborativa.

**4. Estrategia de Adaptación a la Cultura y Contexto Peruano**  
Diferenciar a **Hatarium** al construir una experiencia de uso profundamente conectada con el contexto, la terminología y los flujos de trabajo locales.

* **Tácticas:**
  * Desarrollar contenidos de capacitación con ejemplos y casos de uso de sectores ganaderos típicos de las regiones del Perú.
  * Usar un lenguaje amigable y cercano en la interfaz del portal web y en los canales de atención.
  * Buscar alianzas con instituciones y asociaciones pecuarias locales para respaldar el cumplimiento normativo y promover la adopción digital en el campo.

## 2.2. Entrevistas

### 2.2.1. Diseño de entrevistas

#### Segmento 1: Productores Ganaderos (Independientes y Empresariales)
Hatarium ha desarrollado preguntas específicas para conocer las necesidades, experiencias y expectativas de los productores ganaderos, tanto independientes como empresariales. Se busca ayudarlos a gestionar sus operaciones, optimizar el cuidado de sus animales y evaluar su impacto productivo y comercial. A través de una plataforma web intuitiva, Hatarium ofrece herramientas que mejoran la eficiencia, el control sanitario y la toma de decisiones, simplificando los procesos diarios del productor.

**Preguntas para las entrevistas:**
1. ¿Cuántos animales maneja actualmente en su operación ganadera y cómo varía esa cantidad durante el año?
2. Si tuviera acceso a una plataforma web centralizada para la gestión ganadera, ¿qué funciones considera indispensables para mejorar la eficiencia productiva?
3. ¿Cuáles son los mayores retos que enfrenta en el registro y seguimiento de la información ganadera y cómo los aborda hoy en día?
4. En su día a día, ¿cuáles son los datos de su ganado que más revisa o que considera más importantes para saber si su negocio está yendo bien? 
5. ¿Qué funcionalidades le gustaría tener dentro de un panel web para facilitar la planificación de tareas y asignación de actividades al personal?
6. ¿Qué tipo de informes o análisis visuales (gráficos de producción, reproductivos o sanitarios) considera importantes para evaluar el desempeño de su local donde se encuentra su ganado?
7. ¿Cómo le gustaría interactuar y compartir información del ganado con médicos veterinarios o consultores externos a través de un portal web?
8. ¿Qué tan importante es que una plataforma web como Hatarium se adapte a los flujos de trabajo actuales de su empresa sin requerir instalaciones complejas?
9. ¿Qué aspectos de la gestión ganadera considera que deberían ser completamente personalizables dentro de los paneles de la plataforma?
10. ¿Qué mejoras operativas y económicas espera obtener al integrar una solución web como Hatarium en su gestión ganadera diaria?

---

#### Segmento 2: Veterinarios Especializados
Hatarium ha formulado un conjunto de preguntas orientadas a comprender los métodos de trabajo, los desafíos de campo y las necesidades técnicas de los veterinarios especializados. El propósito es facilitar la gestión del historial clínico, el seguimiento reproductivo y el control de tratamientos en los rebaños atendidos. Mediante un portal web colaborativo, Hatarium busca agilizar el registro de diagnósticos y optimizar la comunicación directa con los productores.

**Preguntas para las entrevistas:**
1. ¿Cómo registra y gestiona actualmente los historiales clínicos y fichas médicas de los animales que atiende?
2. ¿Qué información clínica o antecedentes del paciente le suelen faltar al momento de realizar una consulta o diagnostico en campo?
3. ¿Cómo se comunica y coordina habitualmente con los productores ganaderos para hacer seguimiento a los tratamientos emitidos?
4. ¿Qué datos previos del animal considera obligatorios antes de realizar una evaluación clínica o reproductiva?
5. ¿Cómo lleva el control y recordatorio de los calendarios de vacunación y desparasitación de sus clientes?
6. ¿Qué dificultades enfrenta actualmente al consolidar notas de campo en sus registros médicos definitivos?
7. ¿De qué manera le beneficiaría tener acceso a una plataforma web donde pueda consultar y actualizar la ficha médica del paciente en tiempo real?
8. ¿Qué tres herramientas o módulos serían indispensables para usted dentro de un portal web de trabajo veterinario?
9. ¿Cómo le resultaría más cómodo emitir, revisar y controlar las recetas médicas o indicaciones de tratamiento para los ganaderos?
10. ¿Cuál considera que sería el mayor beneficio profesional al adoptar una plataforma web abierta como Hatarium para la gestión de sus clientes?

### 2.2.2. Registro de entrevistas

**Segmento 1: Productores Ganaderos (Independiente y Empresariales)**

Entrevista 1

**Entrevistado:** Josué laurente Castrejón

**Edad:** 28

**Distrito:** San juan de Lurigancho

<img src="assets/Evidencia de Entrevista_ProductoresGanaderos1.png">

**Link de la entrevista:** [Entrevista](https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241d483_upc_edu_pe/IQAkxq-nDKg-TI95qZUo43qeAWcHD3C9twIEflsHV5i2uDo?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=KdTcux)

**Resumen:** En la entrevista, el productor ganadero explica cómo actualmente gestiona la información de sus animales mediante registros manuales y herramientas digitales, como hojas de cálculo y el celular. Entre las principales dificultades menciona mantener organizada la información relacionada con la salud, vacunación, reproducción y producción del ganado. Frente a estas necesidades, considera beneficioso contar con una plataforma web como Vantara, donde pueda centralizar la información de su ganado, consultar historiales, organizar tareas y recibir recordatorios. Finalmente, destaca que una herramienta de este tipo podría ayudarle a ahorrar tiempo, reducir errores en los registros y mantener un mayor control sobre la gestión de sus animales.

Entrevista 2

**Entrevistado:** Fernando Güere Calero

**Edad:** 21

<img src="assets/entrevista-ganadero2.png">

**Link de la entrevista:** [Entrevista](https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241a860_upc_edu_pe/IQCQpil_VSW7R4MvEA7hu3-NAVlPq4y7z1F8C8Vl0e8Ksik?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=dQOkwq)

**Resumen:** En la entrevista, el productor ganadero explica que actualmente maneja aproximadamente 70 cabezas de ganado junto con su padre. La cantidad de animales varía durante el año debido a los periodos de reproducción y a la temporada seca o de escasez, cuando suelen vender algunos animales para reducir los gastos de alimentación. Entre las funciones indispensables para una plataforma web, considera el registro individual de cada animal, su fecha de nacimiento, genealogía, vacunas, tratamientos y estado reproductivo, además de alertas para próximas vacunaciones y partos. Asimismo, señala que uno de los principales problemas actuales es la desorganización y pérdida de información en los registros físicos, ya que los formatos pueden mancharse, mojarse o extraviarse. Aunque en ocasiones intenta trasladar los datos a Excel, la falta de tiempo provoca que termine dependiendo de su memoria y la de sus trabajadores, lo que puede generar errores. Para evaluar el desempeño de su operación, considera importantes el índice de preñez, la mortalidad, la ganancia de peso y, cuando corresponde, la producción diaria de leche. Finalmente, destaca que la plataforma debe funcionar directamente desde un navegador, tanto en el celular como en una laptop antigua, sin instalaciones complejas ni equipos especiales. También considera necesario poder crear grupos personalizados de animales según la edad, el propósito o el sector donde se encuentren. Entre los principales beneficios esperados menciona el ahorro de tiempo administrativo, la reducción del estrés y la identificación rápida de los animales que no resultan rentables para tomar decisiones de venta.

Entrevista 3

**Entrevistado:** Harold Benji

**Edad:** 23

**Segmento:** Ganadero

<img src="assets/evidencia-entrevista-ganadero3.png">

**Link de la entrevista:** Pendiente

**Resumen:** Harold es un profesional de 23 años el cual ha estado en este rubro por un par de años en el mercado. Considera importante el uso de una aplicación que le ahorre el tiempo, sin embargo, cree que es un poco complicado debido a que el control con respecto a vacunas y contacto con profesionales como podría ser veterinarios es un poco tedioso y al ser una solución un poco ambiciosa cree que requiere bastante trabajo para que esté bien implementado. Por otro lado, considera que es una buena oportunidad de mejora, ya que normalmente utilizaban hojas de cálculo para registros e incluso escrituras de hoja a mano para recuerdos breves.



**Segmento 2: Veterinarios Especializados**

Entrevista 1

**Entrevistado:** Silvia Cecilia Rebaza Rosas

**Edad:** 22

**Distrito:** Santiago de Surco

<img src="assets/Evidencia de Entrevista_Veterinaria1.png">

**Link de la entrevista:** [Entrevista](https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241b645_upc_edu_pe/IQDjJ1AJEoN9RoUmc-FRGPIiAW9hdNFEv_dCkrFlJzxrtVw?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=7SmNTc)

**Resumen:** En la entrevista, el veterinario explica cómo actualmente gestiona la atención de los animales mediante fichas físicas, archivos digitales y notas tomadas durante las visitas de campo. Entre las principales dificultades se encuentra la falta de información clínica relevante al momento de realizar un diagnóstico, como antecedentes médicos, vacunaciones, desparasitaciones y tratamientos previos. Asimismo, el seguimiento con los productores ganaderos se realiza principalmente mediante llamadas y WhatsApp, lo que puede ocasionar que información importante se pierda o quede desorganizada. También señala dificultades para consolidar posteriormente las notas tomadas en campo, ya que deben ser transcritas a los registros definitivos y pueden quedar incompletas. Frente a esta situación, considera beneficioso contar con una plataforma web como Hatarium que permita centralizar y actualizar los historiales clínicos, controlar tratamientos y medicamentos, y gestionar recordatorios de vacunación y desparasitación. Finalmente, destaca la importancia de poder generar y compartir indicaciones médicas de manera organizada, manteniendo un registro de los tratamientos para mejorar el seguimiento y brindar un servicio veterinario más eficiente.

Entrevista 2

**Entrevistado:** Angélica Abarca Véliz

**Edad:** 24

**Distrito:** San Juan de Lurigancho

<img src="assets/Evidencia de Entrevista_Veterinaria2.png">

**Link de la entrevista:** [Entrevista](https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241d483_upc_edu_pe/IQAc6MiIDXpNTYQOD6Tt4X1RAfrv_kV2OtpM1RmdN4k2Dn8?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=qOoFII)

**Resumen:** En la entrevista, la veterinaria explica que actualmente gestiona la información clínica de los animales mediante anotaciones, archivos digitales y comunicación directa con los productores. Entre las principales dificultades menciona la falta de antecedentes completos de los animales y la organización del seguimiento de vacunas, tratamientos y controles reproductivos.

Frente a estas necesidades, considera útil contar con una plataforma web como Vantara que permita centralizar los historiales clínicos, registrar tratamientos y facilitar el seguimiento de los animales. También destaca que una herramienta de este tipo podría mejorar la comunicación con los productores y hacer más eficiente su trabajo veterinario.


Entrevista 3

**Entrevistado:** Carlos Mendoza Ramos

**Edad:** 30

**Distrito:** Los Olivos

<img src="assets/Evidencia_de_Entrevista_Veterinaria3.png">

**Link de la entrevista:** [Entrevista](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202516291_upc_edu_pe/IQBak1UMR0r5S6eGRClIBDkGAQGiBR58b0leDMZCOfGtOnA?e=c95f8d&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)

**Resumen:** En la entrevista, el médico veterinario Carlos Mendoza Ramos, con 6 años de experiencia en sanidad de ganado bovino, explica que actualmente gestiona las fichas e historiales médicos mediante anotaciones en libretas de papel en el establo, las cuales intenta traspasar a tablas de Excel al llegar a casa. Entre los principales problemas de este proceso manual destaca el deterioro del papel por humedad o barro, la pérdida de detalles clave, la fatiga de consolidar datos en el ordenador y la falta de conectividad móvil en fincas muy alejadas. Asimismo, señala que frecuentemente falta información sobre tratamientos o antibióticos aplicados previamente por los propios ganaderos, fechas exactas entre celos y partos, y la verificación del cumplimiento real de las dosis e indicaciones recetadas. Como datos indispensables previa evaluación considera el número de identificación (arete), la edad, el número de partos, el estado reproductivo actual y los antecedentes de vacunación. Para la comunicación y coordinación utiliza llamadas y WhatsApp, respaldándose en agendas físicas y alarmas en su celular para programar los ciclos sanitarios. Entre las herramientas o módulos indispensables para una plataforma web veterinaria (como Atariun), considera fundamentales una ficha sanitaria integrada con historial clínico y tratamientos, un módulo de control reproductivo para el seguimiento de inseminaciones, palpaciones, gestación y partos, y un calendario específico de fármacos con alertas sanitarias y periodos de retiro de leche. Adicionalmente, prefiere un formulario web rápido para emitir recetas digitales con cronogramas de aplicación y notificaciones automáticas para los productores. Finalmente, resalta como principales beneficios esperados la optimización del tiempo en las consultas de campo, la toma de decisiones clínicas rápidas e informadas, la reducción de errores por interacciones farmacológicas, el fortalecimiento de la trazabilidad sanitaria y la proyección de una imagen más estructurada que genere confianza y profesionalismo en sus clientes.



### 2.2.3. Análisis de entrevistas

A continuación, se presenta un análisis detallado de cada una de las sesiones de validación realizadas. En este apartado se describen los comportamientos detectados, los puntos de dolor específicos de cada sector, las limitaciones operativas actuales y la recepción de la propuesta de valor de la plataforma (Vantara).

**Segmento 1: Productores Ganaderos (Independientes y Empresariales)**

**1. Josué Laurente Castrejón**  
Josué, de 28 años y residente en San Juan de Lurigancho, es un productor ganadero que actualmente gestiona la información de sus animales combinando registros manuales, hojas de cálculo y el uso de su celular. Su principal punto de dolor es la dificultad para mantener organizada la información vital de su ganado, especialmente los datos de salud, vacunación, reproducción y producción. Al presentarle la propuesta, Josué considera muy beneficioso contar con una plataforma web centralizada que le permita consultar historiales de forma rápida, organizar tareas y recibir recordatorios. Destaca que la principal ventaja de la solución sería el ahorro de tiempo, la reducción de errores humanos en los registros y la obtención de un mayor control gerencial sobre sus animales.

**2. Fernando Güere Calero**  
Fernando, de 21 años, maneja junto a su padre un hato de aproximadamente 70 cabezas de ganado, cuya cantidad fluctúa según la temporada del año. Actualmente, sufre graves deficiencias con sus registros físicos, los cuales suelen mancharse, mojarse o extraviarse en el entorno de trabajo. Aunque intenta usar Excel, la falta de tiempo lo obliga a depender de su memoria y la de sus trabajadores, generando errores costosos. Para Fernando, una plataforma ideal debe ofrecer un registro individual detallado (genealogía, vacunas, tratamientos), alertas de partos y métricas clave como índices de preñez y mortalidad. Su principal requisito técnico es la accesibilidad: la plataforma debe funcionar sin instalaciones complejas directamente desde un navegador, siendo compatible tanto con celulares como con laptops antiguas.

**3. Harold Benji**  
La entrevista con Harold, joven profesional del sector ganadero, revela la necesidad de optimizar los tiempos de gestión y la oportunidad de mejora frente al uso tradicional de hojas de cálculo y apuntes a mano. Si bien la idea de una aplicación le parece importante y valiosa, resalta los retos operativos en su sector, tales como el control detallado de vacunas y la interacción con profesionales como veterinarios. Desde su perspectiva, al tratarse de un sistema con funcionalidades ambiciosas, requerirá de un desarrollo minucioso para garantizar que su implementación se adapte correctamente a las tareas tediosas y específicas que enfrentan a diario.

**Segmento 2: Veterinarios Especializados**

**3. Silvia Cecilia Rebaza Rosas**  
Silvia, de 22 años y residente en Santiago de Surco, es una veterinaria que gestiona sus atenciones de campo mediante fichas físicas, algunos archivos digitales y notas rápidas. Su mayor frustración profesional es la "ceguera clínica" al momento de realizar un diagnóstico, ya que a menudo carece de los antecedentes médicos, tratamientos previos o calendarios de vacunación del animal. Además, coordina los seguimientos médicos vía llamadas o WhatsApp, lo que provoca desorganización y pérdida de datos. Silvia percibe un inmenso valor en la plataforma propuesta, destacando como funcionalidades vitales la centralización de historiales clínicos en tiempo real, el control de medicamentos y la capacidad de emitir y compartir indicaciones médicas de manera estructurada con el productor.

**4. Angélica Abarca Véliz**  
Angélica, de 24 años y residente en San Juan de Lurigancho, es una especialista veterinaria cuyo flujo de trabajo actual depende fuertemente de anotaciones sueltas y comunicación verbal y directa con los productores. Comparte el mismo desafío crítico que sus colegas: la falta de antecedentes clínicos completos antes de intervenir a un animal, así como la enorme dificultad para organizar el seguimiento de controles reproductivos y tratamientos a largo plazo. Para ella, adoptar una plataforma web unificada solucionaría estos vacíos, permitiéndole registrar tratamientos de forma permanente y, sobre todo, facilitando una comunicación mucho más transparente y eficiente con los dueños del ganado.

**Síntesis de hallazgos (Insights principales)**

*   **Insight 1 (Vulnerabilidad y desorganización de los registros físicos):** Tanto los productores ganaderos como los veterinarios coinciden en que los sistemas de registro tradicionales (cuadernos, fichas de papel o la memoria misma) son altamente ineficientes en el entorno de campo. La pérdida de información por daños físicos (clima, humedad) o por transcripciones incompletas es el principal causante de errores operativos y diagnósticos deficientes.
*   **Insight 2 (Necesidad de accesibilidad web sin fricciones tecnológicas):** Existe un fuerte rechazo a las instalaciones complejas o a la necesidad de adquirir hardware especializado. El productor ganadero requiere que el sistema sea un software ligero (SaaS) que funcione directamente desde el navegador, adaptándose a las limitaciones tecnológicas del campo, como el uso de teléfonos móviles estándar o computadoras antiguas.
*   **Insight 3 (Ruptura en la comunicación Productor-Veterinario):** Se ha identificado un vacío crítico en el flujo de información entre el dueño del ganado y el especialista de la salud. Las coordinaciones actuales dependen de canales informales como WhatsApp o llamadas telefónicas, lo que impide al veterinario acceder a antecedentes previos al llegar al campo, y al ganadero hacer un seguimiento correcto de las recetas médicas. La centralización de este historial compartido es el principal gatillador de interés en la plataforma.

## 2.3. Needfinding

### 2.3.1. User Personas
En esta sección se presentan las fichas de User Persona desarrolladas para los dos segmentos clave de Vantara. La creación de estos arquetipos no es arbitraria; surge directamente del análisis de las entrevistas realizadas a los productores y veterinarios. 

De las entrevistas, identificamos que la principal fricción es la dependencia de registros manuales (cuadernos que se mojan o pierden) y la desconexión de la información clínica, lo que nos llevó a priorizar la accesibilidad web sin fricciones tecnológicas. Para la elaboración de estos artefactos, se utilizó la estructura de la herramienta UXPressia, asegurando que cada ficha incluya dimensiones demográficas, contexto, metas, frustraciones y el entorno tecnológico del usuario.

#### Segmento 1: Productores Ganaderos (Independientes y Empresariales)
Fernando representa nuestro segmento de productores en campo. Es el tomador de decisiones diario que busca optimizar su producción sin enredarse en sistemas tecnológicos complejos, priorizando la accesibilidad y el control de su ganado.

<img src="assets/needfinding/fernando-persona.png">

---

#### Segmento 2: Veterinarios Especializados
Silvia representa nuestro segmento clínico especializado. Su necesidad no radica en la gestión de un solo establo, sino en la capacidad de tener historiales médicos portátiles, confiables y organizados para múltiples clientes ganaderos.


<img src="assets/needfinding/silvia-persona.png">

### 2.3.2. User Task Matrix

En esta sección se presenta el User Task Matrix, una herramienta que permite mapear las actividades críticas que nuestros arquetipos realizan para alcanzar sus objetivos operacionales, productivos y sanitarios. Este artefacto es el resultado directo de la síntesis entre el análisis de las entrevistas a profundidad y el estudio del dominio ganadero, permitiéndonos identificar qué procesos son rutinarios y cuáles son de vital importancia para el éxito del negocio y la salud del hato.

Para este análisis, consideramos a nuestros dos segmentos objetivo representados por:

*   **Fernando Guere:** Productor Ganadero (Segmento 1: Productores Ganaderos Independientes y Empresariales).
*   **Silvia Rebaza:** Médica Veterinaria de campo (Segmento 2: Veterinarios Especializados).

A continuación, se detallan las tareas identificadas, evaluando su Frecuencia (F) y su Importancia (I) en una escala de Bajo, Medio y Alto.

| Tareas (Tasks) | Fernando: Frecuencia | Fernando: Importancia | Silvia: Frecuencia | Silvia: Importancia |
| :--- | :---: | :---: | :---: | :---: |
| Registro e identificación individual del ganado (nacimientos, arete, genealogía) | Alta | Alta | Media | Alta |
| Registro y control de vacunación y desparasitación | Media | Alta | Alta | Alta |
| Seguimiento reproductivo (celos, inseminaciones, diagnósticos de gestación y partos) | Alta | Alta | Media | Alta |
| Monitoreo de producción diaria (pesaje y/o litros de leche) | Alta | Alta | Baja | Media |
| Consulta de antecedentes e historial clínico individual | Media | Alta | Alta | Alta |
| Emisión y registro de diagnósticos, tratamientos y recetas médicas | Baja | Media | Alta | Alta |
| Planificación y asignación de tareas diarias al personal de campo | Alta | Alta | Baja | Baja |
| Generación y análisis de reportes e indicadores (preñez, mortalidad, rentabilidad) | Media | Alta | Baja | Media |
| Categorización y organización de animales por lotes o sectores | Media | Media | Baja | Baja |
| Compartido de fichas médicas y coordinación directa ganadero-veterinario | Media | Alta | Alta | Alta |

#### Explicación del Cuadro

Al analizar la matriz, se observan coincidencias estratégicas y diferencias operativas marcadas por el rol y la responsabilidad de cada arquetipo en el entorno pecuario:

*   **Tareas Críticas (Coincidencias):** El *Registro e identificación individual*, el *Control de vacunas/desparasitaciones*, el *Seguimiento reproductivo* y la *Consulta de historiales clínicos* representan las tareas con mayor coincidencia en alta importancia para ambos perfiles. Esto valida que el núcleo funcional de Vantara debe ser el expediente único digital por animal, garantizando la trazabilidad desde su nacimiento hasta su producción o descarte.
*   **Diferencias en Frecuencia y Enfoque:** Para Fernando (productor), el *Monitoreo de producción diaria* y la *Planificación de tareas al personal* son de alta frecuencia e importancia, ya que impactan directamente en el flujo de caja diario y la operatividad de su hato. En cambio, para Silvia (veterinaria), la tarea de mayor frecuencia e importancia es la *Emisión de diagnósticos y tratamientos* junto con la *Consulta rápida de antecedentes clínicos* antes de intervenir médicamente a un animal.
*   **Puntos de Dolor e Intersección Operativa:** La tarea de *Compartido de fichas médicas y coordinación directa* posee una frecuencia e importancia Alta para la veterinaria y Media/Alta para el ganadero. Este punto de contacto es crítico: actualmente se realiza de forma desorganizada mediante llamadas o mensajes de WhatsApp. Vantara resuelve esta fricción al actuar como un canal centralizado donde el veterinario registra la indicación médica y el productor la recibe y ejecuta en campo sin pérdida de información.

### 2.3.3. User Journey Mapping

En esta sección se presentan los User Journey Maps para los dos arquetipos de usuario definidos en Vantara: Fernando Guere (Productor Ganadero) y Silvia Rebaza (Médica Veterinaria). Estos mapas detallan la experiencia del usuario a lo largo de cuatro fases clave: **Descubrimiento**, **Registro / Onboarding**, **Uso Diario** y **Fidelización / Crecimiento**, analizando sus metas, procesos, puntos de dolor, estado emocional y las oportunidades de diseño para la plataforma.

---

#### A. User Journey Map: Fernando Güere (Segmento Productor Ganadero)

<img src="assets/needfinding/journey-map-ganadero.png">

---

#### B. User Journey Map: Silvia Rebaza (Segmento Veterinario Especializado)

<img src="assets/needfinding/journey-map-vet.png">

### 2.3.4. Empathy Mapping

En esta sección se presentan los mapas de empatía para los arquetipos principales de Vantara: **Fernando Guere** (Productor Ganadero) y **Silvia Rebaza** (Médica Veterinaria). Estos artefactos permiten sintetizar el entorno psicográfico, comportamientos, necesidades y puntos de dolor de ambos usuarios frente a la gestión ganadera tradicional.

---

#### A. Empathy Map: Fernando Güere (Segmento Productor Ganadero)

<img src="assets/needfinding/empathy-ganadero.png">

---

#### B. Empathy Map: Silvia Rebaza (Segmento Veterinario Especializado)

<img src="assets/needfinding/empathy-vet.png">


## 2.4. Big Picture Event Storming

Con el fin de plantear una aproximación del modelado de nivel general para el dominio del problema, se aplicó la técnica de EventStorming. Este proceso permitió al equipo comprender el flujo de eventos que ocurren dentro del dominio y definir las interacciones principales entre los actores, comandos y políticas del sistema.

Pasos del proceso:
  1. Eventos de Dominio (Tormenta de ideas): Identificar qué ha sucedido en el negocio, usando notas adhesivas naranjas escritas en pasado.
  <img src="assets/EventStorming_1.jpeg">

  2. Ordenar Eventos: Organizar los eventos cronológicamente de izquierda a derecha, eliminando duplicados.
  <img src="assets/EventStorming_2.jpg">

  3.  Identificar Comandos (Acciones): Añadir notas azules que representan acciones que provocan los eventos.
  <img src="assets/EventStorming_3.jpg">

  4. Actores y Sistemas: Determinar quién realiza la acción (persona) o qué sistema externo (API, pago) participa.
  <img src="assets/EventStorming_4.jpg">

  5. Políticas (Reglas de Negocio): Identificar reacciones automáticas o reglas que siguen a un evento, usando notas moradas.
  <img src="assets/EventStorming_5.jpg">

  6. Agregados y Contextos Delimitados: Agrupar comandos y eventos relacionados para definir límites lógicos o microservicios.

  <img src="assets/event-storming.png">


## 2.5. Ubiquitous Language

El lenguaje ubicuo define los términos que serán utilizados de manera consistente por los productores ganaderos, médicos veterinarios y el equipo de desarrollo de Vantara. Su propósito es evitar ambigüedades entre el negocio y el sistema, especialmente en los procesos de identificación del ganado, seguimiento sanitario, control reproductivo y comunicación entre usuarios. Estos conceptos se obtuvieron del análisis competitivo, las entrevistas, la matriz de tareas y el Event Storming realizado para Hatarium.

| Término | Definición dentro del dominio |
| :--- | :--- |
| **Productor ganadero** | Usuario responsable de administrar el ganado, registrar actividades del hato, consultar indicadores y coordinar atenciones veterinarias. |
| **Médico veterinario** | Profesional que consulta historiales autorizados, registra diagnósticos, tratamientos, vacunas y recomendaciones para los animales. |
| **Animal** | Unidad individual de ganado identificada mediante un arete o código único, sobre la cual se registran datos sanitarios, reproductivos y productivos. |
| **Hato** | Conjunto de animales administrados por un productor dentro de una operación ganadera. |
| **Lote** | Grupo de animales organizado según criterios definidos por el productor, como edad, ubicación, propósito productivo o estado reproductivo. |
| **Ficha del animal** | Registro principal que contiene la identificación, fecha de nacimiento, genealogía, estado actual y demás información relevante de un animal. |
| **Historial clínico** | Conjunto cronológico de consultas, diagnósticos, tratamientos, vacunas y observaciones asociadas a un animal. |
| **Evento sanitario** | Situación relacionada con la salud del animal, como una vacunación, desparasitación, diagnóstico, tratamiento o control médico. |
| **Evento reproductivo** | Situación relacionada con la reproducción, como celo, inseminación, diagnóstico de gestación, parto, destete o periodo de secado. |
| **Tratamiento** | Indicaciones médicas destinadas a atender una enfermedad o condición específica, incluyendo medicamento, dosis, frecuencia y duración. |
| **Receta o indicación médica** | Instrucción registrada por el veterinario para orientar al productor sobre la aplicación de un tratamiento. |
| **Alerta** | Notificación generada por el sistema para recordar una actividad pendiente o próxima, como una vacuna, parto, tratamiento o periodo de retiro. |
| **Periodo de retiro** | Tiempo que debe transcurrir después de aplicar un medicamento antes de utilizar o comercializar productos derivados del animal, como la leche. |
| **Cita o visita veterinaria** | Atención programada entre el productor y el médico veterinario para evaluar uno o más animales. |
| **Registro productivo** | Información relacionada con el rendimiento del ganado, como peso, producción diaria de leche, mortalidad o rentabilidad. |
| **Indicador ganadero** | Medida utilizada para evaluar el estado o desempeño del hato, como índice de preñez, ganancia de peso o tasa de mortalidad. |
| **Usuario autorizado** | Persona que cuenta con permisos para consultar o modificar información dentro de la plataforma, según su rol y relación con el hato. |

En el sistema, el **animal** constituye el eje principal de la información. Cada evento sanitario, reproductivo o productivo debe asociarse a su ficha y conservar la fecha, el responsable y los detalles correspondientes. De esta manera, el productor puede mantener el control operativo del hato y el veterinario puede acceder a antecedentes confiables para realizar un diagnóstico y dar seguimiento a sus indicaciones.

Asimismo, se recomienda utilizar siempre los términos **médico veterinario**, **productor ganadero**, **ficha del animal**, **historial clínico**, **evento**, **tratamiento** y **alerta** en los requisitos, diseños, diagramas y pantallas de Hatarium. La unificación de este vocabulario facilitará la trazabilidad entre las necesidades identificadas, las historias de usuario, el modelo de datos y las funcionalidades que se implementen posteriormente.
<div style="page-break-before: always;"></div>

# Capítulo III: Requirements Specification

## 3.1. User Stories

<table border="1" cellspacing="0" cellpadding="8">
  <tr>
    <th>Epic / Story ID</th>
    <th>Título</th>
    <th>Descripción</th>
    <th>Criterios de Aceptación</th>
    <th>Relacionado con (Epic ID)</th>
  </tr>

  <!-- ======================= EP001 ======================= -->

  <tr>
    <td><strong>EP001</strong></td>
    <td>Informarse sobre el Producto</td>
    <td>Como visitante, deseo explorar la landing page de Hatarium para conocer las funcionalidades, beneficios y servicios que ofrece la plataforma para la gestión ganadera.</td>
    <td></td>
    <td></td>
  </tr>

  <tr>
    <td><strong>US001</strong></td>
    <td>Explorar Landing Page</td>
    <td>Como visitante, quiero explorar la landing page para conocer las funcionalidades, características y beneficios que ofrece Hatarium.</td>
    <td>
      <strong>E01: Visualización de contenido principal</strong><br>
      Dado que el visitante accede a la landing page.<br>
      Cuando navega por las diferentes secciones.<br>
      Entonces el sistema muestra información clara y organizada sobre Hatarium.
      <p></p>
      <strong>E02: Navegación responsiva</strong><br>
      Dado que el visitante utiliza distintos dispositivos.<br>
      Cuando accede a la landing page.<br>
      Entonces el contenido se adapta correctamente al tamaño de pantalla.
      <p></p>
      <strong>E03: Navegación entre secciones</strong><br>
      Dado que el visitante interactúa con el menú de navegación.<br>
      Cuando selecciona una sección específica.<br>
      Entonces el sistema desplaza correctamente hacia la sección correspondiente.
    </td>
    <td>EP001 (Informarse sobre el Producto)</td>
  </tr>

  <tr>
    <td><strong>US002</strong></td>
    <td>Visualización de Funcionalidades y Servicios</td>
    <td>Como visitante, quiero visualizar las funcionalidades y servicios de Hatarium para comprender cómo la plataforma puede ayudar en la gestión ganadera.</td>
    <td>
      <strong>E01: Visualización de funcionalidades</strong><br>
      Dado que el visitante accede a la sección de funcionalidades.<br>
      Cuando revisa el contenido disponible.<br>
      Entonces el sistema muestra información detallada sobre los servicios de Hatarium.
      <p></p>
      <strong>E02: Información organizada</strong><br>
      Dado que el visitante navega por la sección informativa.<br>
      Cuando consulta las funcionalidades del sistema.<br>
      Entonces el contenido se presenta de manera clara y estructurada.
    </td>
    <td>EP001 (Informarse sobre el Producto)</td>
  </tr>

  <tr>
    <td><strong>US003</strong></td>
    <td>Consultar Información de Contacto</td>
    <td>Como visitante, quiero consultar la información de contacto de Hatarium para conocer los medios disponibles para comunicarme con el equipo.</td>
    <td>
      <strong>E01: Visualización de información de contacto</strong><br>
      Dado que el visitante accede a la sección de contacto.<br>
      Cuando revisa la información disponible.<br>
      Entonces el sistema muestra los medios de comunicación disponibles de Hatarium.
      <p></p>
      <strong>E02: Información de contacto disponible</strong><br>
      Dado que el visitante desea comunicarse con Hatarium.<br>
      Cuando consulta la sección de contacto.<br>
      Entonces puede visualizar la información necesaria para establecer comunicación.
    </td>
    <td>EP001 (Informarse sobre el Producto)</td>
  </tr>

  <tr>
    <td><strong>US004</strong></td>
    <td>Enviar Formulario de Contacto</td>
    <td>Como visitante, quiero enviar una consulta mediante el formulario de contacto para comunicarme con el equipo de Hatarium desde la plataforma.</td>
    <td>
      <strong>E01: Envío exitoso del formulario</strong><br>
      Dado que el visitante completa correctamente el formulario de contacto.<br>
      Cuando envía información válida.<br>
      Entonces el sistema confirma correctamente el envío del mensaje.
      <p></p>
      <strong>E02: Validación de campos obligatorios</strong><br>
      Dado que el visitante intenta enviar una consulta.<br>
      Cuando omite información obligatoria.<br>
      Entonces el sistema muestra los mensajes de validación correspondientes.
    </td>
    <td>EP001 (Informarse sobre el Producto)</td>
  </tr>

  <tr>
    <td><strong>TS001</strong></td>
    <td>Desarrollo de Landing Page Responsiva</td>
    <td>Como developer, necesito implementar la landing page responsiva de Hatarium para mostrar información del producto y permitir la navegación entre secciones.</td>
    <td>
      <strong>E01: Implementación de estructura visual</strong><br>
      Dado que el desarrollo de la landing page ha iniciado.<br>
      Cuando se implementan las secciones principales.<br>
      Entonces el sistema muestra correctamente el contenido visual del producto.
      <p></p>
      <strong>E02: Adaptación responsive</strong><br>
      Dado que la landing page es visualizada en distintos dispositivos.<br>
      Cuando el usuario accede desde móvil, tablet o desktop.<br>
      Entonces el diseño se adapta correctamente.
      <p></p>
      <strong>E03: Navegación funcional</strong><br>
      Dado que el menú de navegación está implementado.<br>
      Cuando el usuario selecciona una opción.<br>
      Entonces el sistema dirige correctamente a la sección correspondiente.
    </td>
    <td>EP001 (Informarse sobre el Producto)</td>
  </tr>

  <tr>
    <td><strong>TS002</strong></td>
    <td>Desarrollo de Formulario de Contacto</td>
    <td>Como developer, necesito implementar el formulario de contacto para permitir que los visitantes envíen consultas al equipo de Hatarium.</td>
    <td>
      <strong>E01: Validación de campos</strong><br>
      Dado que el visitante completa el formulario.<br>
      Cuando omite campos obligatorios.<br>
      Entonces el sistema muestra mensajes de validación.
      <p></p>
      <strong>E02: Envío exitoso</strong><br>
      Dado que el visitante ingresa información válida.<br>
      Cuando envía el formulario.<br>
      Entonces el sistema confirma correctamente el envío del mensaje.
    </td>
    <td>EP001 (Informarse sobre el Producto)</td>
  </tr>

  <!-- ======================= EP002 ======================= -->

  <tr>
    <td><strong>EP002</strong></td>
    <td>Gestión de Acceso y Autenticación</td>
    <td>Como ganadero, deseo registrarme e iniciar sesión en la plataforma Hatarium para acceder de manera segura a las funcionalidades del sistema.</td>
    <td></td>
    <td></td>
  </tr>

  <tr>
    <td><strong>US005</strong></td>
    <td>Registro de Usuario</td>
    <td>Como ganadero, quiero crear una cuenta en Hatarium para acceder a las funcionalidades de gestión ganadera.</td>
    <td>
      <strong>E01: Registro exitoso</strong><br>
      Dado que el ganadero completa correctamente el formulario de registro.<br>
      Cuando envía la información solicitada.<br>
      Entonces el sistema crea la cuenta correctamente.
      <p></p>
      <strong>E02: Campos obligatorios incompletos</strong><br>
      Dado que el usuario intenta registrarse.<br>
      Cuando omite información obligatoria.<br>
      Entonces el sistema muestra mensajes de validación.
      <p></p>
      <strong>E03: Correo electrónico inválido</strong><br>
      Dado que el usuario ingresa un correo incorrecto.<br>
      Cuando intenta completar el registro.<br>
      Entonces el sistema rechaza la operación y muestra un mensaje de error.
    </td>
    <td>EP002 (Gestión de Acceso y Autenticación)</td>
  </tr>

  <tr>
    <td><strong>US006</strong></td>
    <td>Inicio de Sesión</td>
    <td>Como ganadero, quiero iniciar sesión en la plataforma para acceder a mi información y funcionalidades personalizadas.</td>
    <td>
      <strong>E01: Inicio de sesión exitoso</strong><br>
      Dado que el usuario posee una cuenta registrada.<br>
      Cuando ingresa credenciales válidas.<br>
      Entonces el sistema permite el acceso correctamente.
      <p></p>
      <strong>E02: Credenciales incorrectas</strong><br>
      Dado que el usuario intenta iniciar sesión.<br>
      Cuando ingresa datos inválidos.<br>
      Entonces el sistema muestra un mensaje de error.
      <p></p>
      <strong>E03: Persistencia de sesión</strong><br>
      Dado que el usuario inicia sesión correctamente.<br>
      Cuando navega por la aplicación.<br>
      Entonces el sistema mantiene activa la sesión del usuario.
    </td>
    <td>EP002 (Gestión de Acceso y Autenticación)</td>
  </tr>

  <tr>
    <td><strong>US007</strong></td>
    <td>Cerrar Sesión</td>
    <td>Como ganadero, quiero cerrar sesión de manera segura para proteger la información de mi cuenta.</td>
    <td>
      <strong>E01: Cierre de sesión exitoso</strong><br>
      Dado que el usuario mantiene una sesión activa.<br>
      Cuando selecciona la opción de cerrar sesión.<br>
      Entonces el sistema finaliza correctamente la sesión.
      <p></p>
      <strong>E02: Redirección posterior</strong><br>
      Dado que el usuario cerró sesión correctamente.<br>
      Cuando finaliza el proceso.<br>
      Entonces el sistema redirige a la pantalla principal o login.
    </td>
    <td>EP002 (Gestión de Acceso y Autenticación)</td>
  </tr>

  <tr>
    <td><strong>TS003</strong></td>
    <td>API de Registro de Usuarios</td>
    <td>Como developer, necesito implementar el endpoint de registro para permitir la creación segura de cuentas de usuario.</td>
    <td>
      <strong>E01: Registro exitoso mediante API</strong><br>
      Dado que el endpoint de registro está disponible.<br>
      Cuando se envía información válida.<br>
      Entonces el sistema retorna una respuesta exitosa.
      <p></p>
      <strong>E02: Validación de datos</strong><br>
      Dado que el usuario envía información incompleta o inválida.<br>
      Cuando el sistema procesa la solicitud.<br>
      Entonces el endpoint rechaza la operación y muestra errores de validación.
      <p></p>
      <strong>E03: Seguridad de contraseña</strong><br>
      Dado que el usuario crea una cuenta.<br>
      Cuando la contraseña es almacenada.<br>
      Entonces el sistema aplica hash de seguridad antes de persistirla.
    </td>
    <td>EP002 (Gestión de Acceso y Autenticación)</td>
  </tr>

  <tr>
    <td><strong>TS004</strong></td>
    <td>Sistema de Autenticación JWT</td>
    <td>Como developer, necesito implementar autenticación basada en JWT para gestionar sesiones seguras dentro de Hatarium.</td>
    <td>
      <strong>E01: Generación de token</strong><br>
      Dado que el usuario inicia sesión correctamente.<br>
      Cuando el sistema valida las credenciales.<br>
      Entonces se genera un token JWT válido.
      <p></p>
      <strong>E02: Validación de sesión</strong><br>
      Dado que el usuario realiza solicitudes autenticadas.<br>
      Cuando el token JWT es válido.<br>
      Entonces el sistema permite el acceso a los recursos protegidos.
      <p></p>
      <strong>E03: Rechazo de token inválido</strong><br>
      Dado que el usuario utiliza un token inválido o expirado.<br>
      Cuando intenta acceder a recursos protegidos.<br>
      Entonces el sistema rechaza la solicitud.
    </td>
    <td>EP002 (Gestión de Acceso y Autenticación)</td>
  </tr>

  <!-- ======================= EP003 ======================= -->

  <tr>
    <td><strong>EP003</strong></td>
    <td>Gestión de Ganado</td>
    <td>Como ganadero, deseo registrar y administrar la información de mis animales para mantener un control organizado y actualizado del ganado.</td>
    <td></td>
    <td></td>
  </tr>

  <tr>
    <td><strong>US008</strong></td>
    <td>Registro de Ganado</td>
    <td>Como ganadero, quiero registrar nuevos animales para mantener actualizado el inventario de mi ganado.</td>
    <td>
      <strong>E01: Registro exitoso de animal</strong><br>
      Dado que el ganadero accede al formulario de registro.<br>
      Cuando ingresa correctamente los datos del animal.<br>
      Entonces el sistema almacena la información exitosamente.
      <p></p>
      <strong>E02: Validación de campos obligatorios</strong><br>
      Dado que el usuario intenta registrar un animal.<br>
      Cuando omite campos requeridos.<br>
      Entonces el sistema muestra mensajes de validación.
      <p></p>
      <strong>E03: Registro inválido</strong><br>
      Dado que el usuario ingresa datos incorrectos.<br>
      Cuando envía el formulario.<br>
      Entonces el sistema rechaza el registro y muestra un mensaje de error.
    </td>
    <td>EP003 (Gestión de Ganado)</td>
  </tr>

  <tr>
    <td><strong>US009</strong></td>
    <td>Buscar Animal</td>
    <td>Como ganadero, quiero buscar un animal registrado para localizar rápidamente el ejemplar que deseo consultar.</td>
    <td>
      <strong>E01: Búsqueda exitosa</strong><br>
      Dado que existen animales registrados.<br>
      Cuando el ganadero realiza una búsqueda utilizando información válida.<br>
      Entonces el sistema muestra los animales que coinciden con los criterios ingresados.
      <p></p>
      <strong>E02: Búsqueda sin resultados</strong><br>
      Dado que el ganadero realiza una búsqueda.<br>
      Cuando no existen coincidencias registradas.<br>
      Entonces el sistema informa que no se encontraron resultados.
    </td>
    <td>EP003 (Gestión de Ganado)</td>
  </tr>

  <tr>
    <td><strong>US010</strong></td>
    <td>Consultar Información de un Animal</td>
    <td>Como ganadero, quiero consultar la información de un animal para acceder a los datos registrados del ejemplar seleccionado.</td>
    <td>
      <strong>E01: Consulta exitosa</strong><br>
      Dado que el animal se encuentra registrado en Hatarium.<br>
      Cuando el ganadero selecciona el animal.<br>
      Entonces el sistema muestra su información registrada.
      <p></p>
      <strong>E02: Información disponible</strong><br>
      Dado que el ganadero accede a la ficha de un animal.<br>
      Cuando el sistema carga la información correspondiente.<br>
      Entonces muestra los datos asociados al ejemplar de manera organizada.
    </td>
    <td>EP003 (Gestión de Ganado)</td>
  </tr>

  <tr>
    <td><strong>US011</strong></td>
    <td>Actualización de Información del Ganado</td>
    <td>Como ganadero, quiero actualizar la información de mis animales para mantener datos precisos y actualizados dentro del sistema.</td>
    <td>
      <strong>E01: Actualización exitosa</strong><br>
      Dado que el animal existe en el sistema.<br>
      Cuando el usuario modifica correctamente la información.<br>
      Entonces el sistema actualiza los datos exitosamente.
      <p></p>
      <strong>E02: Validación de datos</strong><br>
      Dado que el usuario edita información del animal.<br>
      Cuando ingresa datos inválidos.<br>
      Entonces el sistema rechaza la operación y muestra un mensaje de error.
    </td>
    <td>EP003 (Gestión de Ganado)</td>
  </tr>

  <tr>
    <td><strong>US012</strong></td>
    <td>Crear Lote de Ganado</td>
    <td>Como ganadero, quiero crear lotes de ganado para organizar mis animales de acuerdo con las necesidades de manejo de la explotación.</td>
    <td>
      <strong>E01: Creación de lote exitosa</strong><br>
      Dado que el ganadero accede al módulo de lotes.<br>
      Cuando registra información válida del nuevo lote.<br>
      Entonces el sistema crea correctamente el lote.
      <p></p>
      <strong>E02: Validación de información</strong><br>
      Dado que el ganadero intenta crear un lote.<br>
      Cuando omite información obligatoria.<br>
      Entonces el sistema muestra los mensajes de validación correspondientes.
    </td>
    <td>EP003 (Gestión de Ganado)</td>
  </tr>

  <tr>
    <td><strong>US013</strong></td>
    <td>Asignar Animal a un Lote</td>
    <td>Como ganadero, quiero asignar un animal a un lote para mantener organizada la distribución de mi ganado.</td>
    <td>
      <strong>E01: Asignación exitosa</strong><br>
      Dado que existen animales y lotes registrados.<br>
      Cuando el ganadero asigna un animal a un lote.<br>
      Entonces el sistema actualiza correctamente la asociación.
      <p></p>
      <strong>E02: Validación de animal y lote</strong><br>
      Dado que el ganadero intenta realizar una asignación.<br>
      Cuando el animal o lote seleccionado no se encuentra disponible.<br>
      Entonces el sistema informa que la asignación no puede realizarse.
    </td>
    <td>EP003 (Gestión de Ganado)</td>
  </tr>

  <tr>
    <td><strong>TS005</strong></td>
    <td>Implementación de Endpoint para Registro de Ganado</td>
    <td>Como developer, necesito implementar el endpoint de registro de animales para almacenar la información del ganado dentro de la plataforma.</td>
    <td>
      <strong>E01: Registro exitoso mediante API</strong><br>
      Dado que el endpoint se encuentra disponible.<br>
      Cuando se envían datos válidos del animal.<br>
      Entonces el sistema retorna una respuesta exitosa.
      <p></p>
      <strong>E02: Validación de datos</strong><br>
      Dado que se reciben datos inválidos.<br>
      Cuando el sistema procesa la solicitud.<br>
      Entonces el endpoint rechaza la operación con un mensaje de error.
      <p></p>
      <strong>E03: Persistencia de información</strong><br>
      Dado que el registro es válido.<br>
      Cuando la operación finaliza.<br>
      Entonces el sistema almacena correctamente la información en la base de datos.
    </td>
    <td>EP003 (Gestión de Ganado)</td>
  </tr>

  <tr>
    <td><strong>TS006</strong></td>
    <td>Implementación de Endpoints de Consulta y Edición</td>
    <td>Como developer, necesito implementar endpoints de consulta y actualización para gestionar la información registrada del ganado.</td>
    <td>
      <strong>E01: Consulta de información</strong><br>
      Dado que existen animales registrados.<br>
      Cuando el usuario realiza una solicitud GET válida.<br>
      Entonces el sistema devuelve la información correspondiente.
      <p></p>
      <strong>E02: Actualización de registros</strong><br>
      Dado que el animal existe en el sistema.<br>
      Cuando el usuario envía información válida para editar.<br>
      Entonces el sistema actualiza correctamente los datos.
      <p></p>
      <strong>E03: Manejo de errores</strong><br>
      Dado que se realiza una solicitud inválida.<br>
      Cuando el sistema procesa la operación.<br>
      Entonces el endpoint devuelve mensajes de error apropiados.
    </td>
    <td>EP003 (Gestión de Ganado)</td>
  </tr>

  <tr>
    <td><strong>TS007</strong></td>
    <td>Implementación de Gestión de Lotes</td>
    <td>Como developer, necesito implementar funcionalidades para la creación y administración de lotes de ganado.</td>
    <td>
      <strong>E01: Creación de lotes</strong><br>
      Dado que el usuario registra información válida.<br>
      Cuando solicita crear un lote.<br>
      Entonces el sistema almacena correctamente el lote.
      <p></p>
      <strong>E02: Asociación de animales</strong><br>
      Dado que existen animales registrados.<br>
      Cuando el usuario asigna animales a un lote.<br>
      Entonces el sistema actualiza correctamente las relaciones correspondientes.
    </td>
    <td>EP003 (Gestión de Ganado)</td>
  </tr>

  <!-- ======================= EP004 ======================= -->

  <tr>
    <td><strong>EP004</strong></td>
    <td>Gestión de Alimentación, Salud Animal e Integración IoT</td>
    <td>Como ganadero, deseo gestionar la alimentación y monitorear la salud de mis animales para mantener un mejor control sanitario y productivo dentro de Hatarium.</td>
    <td></td>
    <td></td>
  </tr>

<tr>
    <td><strong>US014</strong></td>
    <td>Monitorear Signos Vitales mediante IoT</td>
    <td>Como ganadero, quiero visualizar en tiempo real el pulso y la temperatura de mis bovinos mediante una pulsera IoT asignada a cada animal para supervisar su estado de salud.</td>
    <td>
      <strong>E01: Visualización de telemetría IoT</strong><br>
      Dado que el animal cuenta con un dispositivo IoT vinculado.<br>
      Cuando el ganadero accede a la vista de monitoreo del animal.<br>
      Entonces el sistema muestra las lecturas de pulso y temperatura disponibles.
      <p></p>
      <strong>E02: Sensor sin información</strong><br>
      Dado que el animal posee un dispositivo vinculado.<br>
      Cuando no existen lecturas recientes disponibles.<br>
      Entonces el sistema informa que no existen datos de telemetría para mostrar.
    </td>
    <td>EP004 (Gestión de Alimentación, Salud Animal e Integración IoT)</td>
  </tr>

<tr>
    <td><strong>US015</strong></td>
    <td>Gestionar Anomalías en Signos Vitales</td>
    <td>Como ganadero, quiero recibir una notificación cuando el pulso o la temperatura de uno de mis bovinos se encuentre fuera del rango normal, para que el sistema genere automáticamente una cita con el veterinario.</td>
    <td>
      <strong>E01: Generación de alerta por anomalía</strong><br>
      Dado que un sensor IoT registra un valor fuera de los parámetros establecidos.<br>
      Cuando la plataforma procesa la lectura de telemetría.<br>
      Entonces el sistema notifica al ganadero y genera automáticamente una cita con el veterinario registrado.
      <p></p>
      <strong>E02: Lecturas dentro del rango normal</strong><br>
      Dado que los sensores transmiten información del animal.<br>
      Cuando los valores se encuentran dentro de los parámetros definidos.<br>
      Entonces el sistema no genera una alerta ni una cita automática.
    </td>
    <td>EP004 (Gestión de Alimentación, Salud Animal e Integración IoT)</td>
  </tr>

<tr>
    <td><strong>TS008</strong></td>
    <td>API REST para Monitoreo IoT y Salud Ganadera</td>
    <td>Como developer, necesito exponer los endpoints para recibir lecturas simuladas de pulso y temperatura, detectar anomalías y generar notificaciones y citas automáticas para el ganadero.</td>
    <td>
      <strong>E01: Ingesta de datos de sensores IoT</strong><br>
      Dado que un dispositivo collar IoT transmite lecturas de temperatura y pulso.<br>
      Cuando el endpoint de telemetría procesa el paquete de datos.<br>
      Entonces valida el identificador del dispositivo y almacena las lecturas asociadas al bovino.
      <p></p>
      <strong>E02: Validación de seguridad por JWT y roles</strong><br>
      Dado que se envía una petición para consultar o registrar telemetría.<br>
      Cuando la API evalúa el token JWT del usuario.<br>
      Entonces permite la operación únicamente a usuarios autenticados con permisos sobre el bovino.
    </td>
    <td>EP004 (Gestión de Alimentación, Salud Animal e Integración IoT)</td>
  </tr>



  <tr>
    <td><strong>US016</strong></td>
    <td>Registro de Alimentación</td>
    <td>Como ganadero, quiero registrar la alimentación de mis animales para controlar su consumo y mejorar su productividad.</td>
    <td>
      <strong>E01: Registro exitoso de alimentación</strong><br>
      Dado que el ganadero accede al módulo de alimentación.<br>
      Cuando registra correctamente la información alimentaria.<br>
      Entonces el sistema almacena el registro y confirma la operación.
      <p></p>
      <strong>E02: Datos inválidos</strong><br>
      Dado que el ganadero registra información alimentaria.<br>
      Cuando existen campos vacíos o datos incorrectos.<br>
      Entonces el sistema muestra un mensaje de validación.
    </td>
    <td>EP004 (Gestión de Alimentación, Salud Animal e Integración IoT)</td>
  </tr>

  <tr>
    <td><strong>US017</strong></td>
    <td>Planificar Alimentación</td>
    <td>Como ganadero, quiero planificar la alimentación de mis animales para organizar anticipadamente las raciones y periodos de alimentación.</td>
    <td>
      <strong>E01: Creación de plan alimentario</strong><br>
      Dado que el ganadero accede al módulo de alimentación.<br>
      Cuando establece la alimentación correspondiente para un animal o lote.<br>
      Entonces el sistema registra correctamente el plan alimentario.
      <p></p>
      <strong>E02: Validación del plan</strong><br>
      Dado que el ganadero está creando un plan alimentario.<br>
      Cuando omite información obligatoria.<br>
      Entonces el sistema solicita completar los datos requeridos.
    </td>
    <td>EP004 (Gestión de Alimentación, Salud Animal e Integración IoT)</td>
  </tr>

  <tr>
    <td><strong>US018</strong></td>
    <td>Consultar Plan Alimentario</td>
    <td>Como ganadero, quiero consultar el plan alimentario de mis animales para conocer las raciones y periodos de alimentación establecidos.</td>
    <td>
      <strong>E01: Consulta de plan alimentario</strong><br>
      Dado que existe un plan alimentario registrado.<br>
      Cuando el ganadero consulta la alimentación de un animal o lote.<br>
      Entonces el sistema muestra la información del plan correspondiente.
      <p></p>
      <strong>E02: Plan no disponible</strong><br>
      Dado que el animal o lote no posee un plan alimentario.<br>
      Cuando el ganadero realiza la consulta.<br>
      Entonces el sistema informa que no existe planificación registrada.
    </td>
    <td>EP004 (Gestión de Alimentación, Salud Animal e Integración IoT)</td>
  </tr>

  <tr>
    <td><strong>US019</strong></td>
    <td>Visualizar Estado Sanitario Actual</td>
    <td>Como ganadero, quiero visualizar el estado sanitario actual de mis animales para supervisar su condición de salud.</td>
    <td>
      <strong>E01: Consulta de estado sanitario</strong><br>
      Dado que existen registros médicos o notas preventivas del animal.<br>
      Cuando el ganadero consulta su información sanitaria.<br>
      Entonces el sistema muestra el estado de salud actualizado.
      <p></p>
      <strong>E02: Estado sanitario no disponible</strong><br>
      Dado que el animal no posee información sanitaria registrada.<br>
      Cuando el ganadero realiza la consulta.<br>
      Entonces el sistema informa que no existen datos disponibles.
    </td>
    <td>EP004 (Gestión de Alimentación, Salud Animal e Integración IoT)</td>
  </tr>

  <tr>
    <td><strong>US020</strong></td>
    <td>Visualizar Vacunas Aplicadas</td>
    <td>Como ganadero, quiero visualizar las vacunas aplicadas a mis animales para verificar los controles preventivos realizados.</td>
    <td>
      <strong>E01: Visualización de vacunas aplicadas</strong><br>
      Dado que el médico veterinario ha registrado la aplicación de una vacuna.<br>
      Cuando el ganadero accede al módulo sanitario de Hatarium.<br>
      Entonces el sistema muestra el detalle de la vacuna y su fecha de aplicación.
      <p></p>
      <strong>E02: Vacunas no registradas</strong><br>
      Dado que un animal no posee vacunas registradas.<br>
      Cuando el ganadero consulta su información preventiva.<br>
      Entonces el sistema informa que no existen vacunas aplicadas registradas.
    </td>
    <td>EP004 (Gestión de Alimentación, Salud Animal e Integración IoT)</td>
  </tr>

  <tr>
    <td><strong>US021</strong></td>
    <td>Consultar Próximas Vacunaciones</td>
    <td>Como ganadero, quiero consultar las próximas vacunaciones de mis animales para anticiparme al cumplimiento del calendario sanitario.</td>
    <td>
      <strong>E01: Consulta de próximas vacunaciones</strong><br>
      Dado que existen vacunas programadas en el calendario sanitario.<br>
      Cuando el ganadero revisa el módulo de prevención.<br>
      Entonces el sistema muestra las fechas proyectadas para las siguientes dosis.
      <p></p>
      <strong>E02: Vacunaciones no programadas</strong><br>
      Dado que no existen próximas vacunaciones registradas.<br>
      Cuando el ganadero consulta el calendario sanitario.<br>
      Entonces el sistema informa que no existen vacunaciones pendientes programadas.
    </td>
    <td>EP004 (Gestión de Alimentación, Salud Animal e Integración IoT)</td>
  </tr>

  <tr>
    <td><strong>US022</strong></td>
    <td>Detectar Riesgo Sanitario</td>
    <td>Como ganadero, quiero que el sistema detecte condiciones de riesgo sanitario para identificar oportunamente posibles problemas de salud en mis animales.</td>
    <td>
      <strong>E01: Detección automática de riesgo sanitario</strong><br>
      Dado que el sistema procesa la información sanitaria del ganado.<br>
      Cuando identifica una condición que cumple los criterios definidos como riesgo.<br>
      Entonces registra el evento sanitario correspondiente.
      <p></p>
      <strong>E02: Animal sin riesgo detectado</strong><br>
      Dado que el sistema evalúa la información sanitaria de un animal.<br>
      Cuando los datos no cumplen ninguna condición de riesgo.<br>
      Entonces no registra un nuevo evento de riesgo sanitario.
    </td>
    <td>EP004 (Gestión de Alimentación, Salud Animal e Integración IoT)</td>
  </tr>

  <tr>
    <td><strong>US023</strong></td>
    <td>Detectar Vacunación Pendiente</td>
    <td>Como ganadero, quiero que el sistema identifique vacunaciones pendientes para conocer cuándo un animal requiere una próxima dosis.</td>
    <td>
      <strong>E01: Detección de vacunación pendiente</strong><br>
      Dado que existe una vacuna próxima a cumplir su fecha programada.<br>
      Cuando el sistema compara la fecha establecida con el calendario actual.<br>
      Entonces marca la vacunación como pendiente.
      <p></p>
      <strong>E02: Vacunación dentro del plazo</strong><br>
      Dado que existe una vacuna programada.<br>
      Cuando su fecha todavía no corresponde al periodo definido como pendiente.<br>
      Entonces el sistema mantiene el evento como programado.
    </td>
    <td>EP004 (Gestión de Alimentación, Salud Animal e Integración IoT)</td>
  </tr>

<tr>
    <td><strong>US024</strong></td>
    <td>Programar Cita Veterinaria</td>
    <td>Como ganadero, quiero programar una cita veterinaria para coordinar la atención médica de mis animales.</td>
    <td>
      <strong>E01: Programación de cita</strong><br>
      Dado que el ganadero necesita atención veterinaria.<br>
      Cuando selecciona una fecha disponible y registra la información requerida.<br>
      Entonces el sistema almacena la cita correctamente.
      <p></p>
      <strong>E02: Horario no disponible</strong><br>
      Dado que el ganadero intenta programar una cita.<br>
      Cuando selecciona un horario que no se encuentra disponible.<br>
      Entonces el sistema solicita elegir otra fecha u horario.
    </td>
    <td>EP004 (Gestión de Alimentación, Salud Animal e Integración IoT)</td>
  </tr>

<tr>
    <td><strong>US025</strong></td>
    <td>Consultar Citas Veterinarias</td>
    <td>Como ganadero, quiero consultar mis citas veterinarias para conocer las atenciones programadas para mis animales.</td>
    <td>
      <strong>E01: Consulta de citas</strong><br>
      Dado que existen citas veterinarias registradas.<br>
      Cuando el ganadero accede al módulo de citas.<br>
      Entonces el sistema muestra las atenciones programadas.
      <p></p>
      <strong>E02: Ausencia de citas</strong><br>
      Dado que el ganadero no posee citas registradas.<br>
      Cuando consulta el módulo correspondiente.<br>
      Entonces el sistema informa que no existen citas programadas.
    </td>
    <td>EP004 (Gestión de Alimentación, Salud Animal e Integración IoT)</td>
  </tr>

<tr>
    <td><strong>US026</strong></td>
    <td>Reprogramar Cita Veterinaria</td>
    <td>Como ganadero, quiero reprogramar una cita veterinaria para modificar la fecha u hora de una atención previamente coordinada.</td>
    <td>
      <strong>E01: Reprogramación exitosa</strong><br>
      Dado que existe una cita veterinaria programada.<br>
      Cuando el ganadero selecciona una nueva fecha disponible.<br>
      Entonces el sistema actualiza la cita correctamente.
      <p></p>
      <strong>E02: Nueva fecha no disponible</strong><br>
      Dado que el ganadero intenta reprogramar una cita.<br>
      Cuando selecciona un horario no disponible.<br>
      Entonces el sistema mantiene la programación anterior y solicita seleccionar otra opción.
    </td>
    <td>EP004 (Gestión de Alimentación, Salud Animal e Integración IoT)</td>
  </tr>

  <!-- ======================= EP005 ======================= -->

  <tr>
    <td><strong>EP005</strong></td>
    <td>Reportes y Seguimiento Ganadero</td>
    <td>Como ganadero, deseo visualizar reportes, estadísticas y seguimiento sanitario del ganado para mejorar la toma de decisiones y mantener un mejor control productivo y de salud animal.</td>
    <td></td>
    <td></td>
  </tr>

  <tr>
    <td><strong>US027</strong></td>
    <td>Generar Reporte Productivo</td>
    <td>Como ganadero, quiero generar reportes productivos para obtener información consolidada sobre el rendimiento de mi ganado.</td>
    <td>
      <strong>E01: Generación de reporte</strong><br>
      Dado que existen registros productivos almacenados.<br>
      Cuando el ganadero solicita generar un reporte.<br>
      Entonces el sistema procesa la información y genera el reporte correspondiente.
      <p></p>
      <strong>E02: Información insuficiente</strong><br>
      Dado que el ganadero solicita generar un reporte.<br>
      Cuando no existen registros suficientes.<br>
      Entonces el sistema informa que no es posible generar el reporte.
    </td>
    <td>EP005 (Reportes y Seguimiento Ganadero)</td>
  </tr>

  <tr>
    <td><strong>US028</strong></td>
    <td>Visualizar Reporte Productivo</td>
    <td>Como ganadero, quiero visualizar un reporte productivo generado para analizar el rendimiento y estado general de mi ganado.</td>
    <td>
      <strong>E01: Visualización de reporte</strong><br>
      Dado que existe un reporte productivo generado.<br>
      Cuando el ganadero accede al reporte.<br>
      Entonces el sistema muestra la información consolidada de manera organizada.
      <p></p>
      <strong>E02: Reporte no disponible</strong><br>
      Dado que el ganadero intenta consultar un reporte.<br>
      Cuando el reporte solicitado no se encuentra disponible.<br>
      Entonces el sistema informa que no existe información para mostrar.
    </td>
    <td>EP005 (Reportes y Seguimiento Ganadero)</td>
  </tr>

  <tr>
    <td><strong>US029</strong></td>
    <td>Consulta de Historial Sanitario Completo</td>
    <td>Como ganadero, quiero consultar el historial sanitario detallado de mis animales para realizar seguimiento de vacunas, tratamientos anteriores y estado clínico de cada ejemplar.</td>
    <td>
      <strong>E01: Consulta exitosa del historial</strong><br>
      Dado que el animal posee registros sanitarios.<br>
      Cuando el ganadero consulta la información.<br>
      Entonces el sistema muestra el historial actualizado del animal.
      <p></p>
      <strong>E02: Historial no disponible</strong><br>
      Dado que el usuario consulta un animal sin registros.<br>
      Cuando el sistema procesa la solicitud.<br>
      Entonces el sistema informa que no existen datos sanitarios registrados.
    </td>
    <td>EP005 (Reportes y Seguimiento Ganadero)</td>
  </tr>

  <tr>
    <td><strong>US030</strong></td>
    <td>Visualizar Estadísticas Sanitarias</td>
    <td>Como ganadero, quiero visualizar estadísticas sanitarias para analizar de manera consolidada la situación de salud de mi ganado.</td>
    <td>
      <strong>E01: Visualización de estadísticas sanitarias</strong><br>
      Dado que existen registros sanitarios almacenados.<br>
      Cuando el ganadero accede al módulo estadístico.<br>
      Entonces el sistema muestra información consolidada y actualizada.
      <p></p>
      <strong>E02: Información insuficiente</strong><br>
      Dado que el ganadero accede al módulo estadístico.<br>
      Cuando no existen suficientes datos sanitarios registrados.<br>
      Entonces el sistema informa que no existen estadísticas disponibles.
    </td>
    <td>EP005 (Reportes y Seguimiento Ganadero)</td>
  </tr>

  <tr>
    <td><strong>US031</strong></td>
    <td>Visualizar Alertas Sanitarias</td>
    <td>Como ganadero, quiero visualizar las alertas sanitarias generadas para identificar eventos importantes relacionados con la salud de mis animales.</td>
    <td>
      <strong>E01: Visualización de alerta sanitaria</strong><br>
      Dado que existe una condición de riesgo o vacunación pendiente detectada.<br>
      Cuando el ganadero accede al panel de alertas.<br>
      Entonces el sistema muestra la alerta sanitaria correspondiente.
      <p></p>
      <strong>E02: Ausencia de alertas</strong><br>
      Dado que no existen condiciones sanitarias pendientes.<br>
      Cuando el ganadero consulta el panel de alertas.<br>
      Entonces el sistema informa que no existen alertas activas.
    </td>
    <td>EP005 (Reportes y Seguimiento Ganadero)</td>
  </tr>

  <!-- ======================= EP006 ======================= -->

  <tr>
    <td><strong>EP006</strong></td>
    <td>APIs y Servicios Backend</td>
    <td>Como developer, deseo implementar APIs REST, servicios backend y mecanismos de persistencia para soportar las funcionalidades principales de la plataforma Hatarium.</td>
    <td></td>
    <td></td>
  </tr>

  <tr>
    <td><strong>TS009</strong></td>
    <td>Implementación de Endpoints para Alimentación y Control Sanitario</td>
    <td>Como developer, necesito implementar endpoints sanitarios y alimentarios para registrar consumos, consultar el historial clínico y permitir la lectura del calendario de vacunas.</td>
    <td>
      <strong>E01: Registro alimentario exitoso</strong><br>
      Dado que el endpoint de alimentación está disponible.<br>
      Cuando se envía información válida.<br>
      Entonces el sistema almacena correctamente el registro.
      <p></p>
      <strong>E02: Consulta de historial sanitario</strong><br>
      Dado que existen registros sanitarios.<br>
      Cuando el usuario consulta el historial del animal.<br>
      Entonces el sistema devuelve la información actualizada.
    </td>
    <td>EP006 (APIs y Servicios Backend)</td>
  </tr>

  <tr>
    <td><strong>TS010</strong></td>
    <td>Implementación de Generación de Reportes y Estadísticas</td>
    <td>Como developer, necesito implementar servicios backend para consolidar reportes productivos y estadísticas sanitarias del ganado.</td>
    <td>
      <strong>E01: Generación de reportes</strong><br>
      Dado que existen registros almacenados.<br>
      Cuando el usuario solicita un reporte.<br>
      Entonces el sistema genera información consolidada correctamente.
      <p></p>
      <strong>E02: Generación de estadísticas sanitarias</strong><br>
      Dado que existen datos sanitarios registrados.<br>
      Cuando el sistema procesa la información.<br>
      Entonces se generan estadísticas actualizadas.
    </td>
    <td>EP006 (APIs y Servicios Backend)</td>
  </tr>

  <tr>
    <td><strong>TS011</strong></td>
    <td>Implementación de Endpoints de Notificaciones y Alertas Sanitarias</td>
    <td>Como developer, necesito implementar los servicios backend de notificaciones para generar, consultar y cerrar las alertas sanitarias y los recordatorios de citas y vacunas.</td>
    <td>
      <strong>E01: Consulta de notificaciones</strong><br>
      Dado que el usuario autenticado posee notificaciones pendientes.<br>
      Cuando se envía una solicitud <code>GET /api/v1/notifications</code>.<br>
      Entonces la API responde <code>200 OK</code> con la lista de notificaciones del usuario y su estado (<code>PENDING</code> o <code>COMPLETED</code>).
      <p></p>
      <strong>E02: Generación de alerta</strong><br>
      Dado que se programa una cita o un control sanitario próximo para un animal existente.<br>
      Cuando el sistema procesa el evento.<br>
      Entonces crea una notificación en estado <code>PENDING</code> vinculada al animal y responde <code>201 Created</code>.
      <p></p>
      <strong>E03: Cierre de alerta</strong><br>
      Dado que el veterinario completa la cita o aplica la vacuna asociada a una notificación pendiente.<br>
      Cuando el sistema procesa el evento.<br>
      Entonces actualiza la notificación a <code>COMPLETED</code> y responde <code>200 OK</code>.
    </td>
    <td>EP006 (APIs y Servicios Backend)</td>
  </tr>

  <!-- ======================= EP007 ======================= -->

  <tr>
    <td><strong>EP007</strong></td>
    <td>Atención Veterinaria Especializada</td>
    <td>Como Médico Veterinario Especializado, deseo registrar visitas técnicas, diagnósticos, tratamientos y vacunaciones para dar seguimiento clínico a los animales atendidos.</td>
    <td></td>
    <td></td>
  </tr>

  <tr>
    <td><strong>US032</strong></td>
    <td>Registrar Visita Técnica</td>
    <td>Como médico veterinario, quiero registrar los detalles de una visita técnica para mantener evidencia de las atenciones realizadas al ganado.</td>
    <td>
      <strong>E01: Registro exitoso de visita</strong><br>
      Dado que el veterinario accede al módulo de atención veterinaria.<br>
      Cuando registra correctamente los datos de la visita.<br>
      Entonces el sistema almacena la atención realizada.
      <p></p>
      <strong>E02: Validación de información</strong><br>
      Dado que el veterinario intenta registrar una visita.<br>
      Cuando omite información obligatoria.<br>
      Entonces el sistema solicita completar los datos requeridos.
    </td>
    <td>EP007 (Atención Veterinaria Especializada)</td>
  </tr>

  <tr>
    <td><strong>US033</strong></td>
    <td>Registrar Diagnóstico Clínico</td>
    <td>Como médico veterinario, quiero registrar el diagnóstico clínico de un animal para documentar su condición médica después de una evaluación.</td>
    <td>
      <strong>E01: Registro de diagnóstico</strong><br>
      Dado que el veterinario ha realizado la evaluación del animal.<br>
      Cuando registra la descripción y severidad del diagnóstico.<br>
      Entonces el sistema incorpora el diagnóstico al historial sanitario.
      <p></p>
      <strong>E02: Validación de diagnóstico</strong><br>
      Dado que el veterinario está registrando un diagnóstico.<br>
      Cuando omite la descripción o información obligatoria.<br>
      Entonces el sistema bloquea la operación y solicita completar los campos.
    </td>
    <td>EP007 (Atención Veterinaria Especializada)</td>
  </tr>

  <tr>
    <td><strong>US034</strong></td>
    <td>Prescribir Tratamiento Médico</td>
    <td>Como médico veterinario, quiero prescribir un tratamiento médico para registrar las indicaciones necesarias para la recuperación del animal.</td>
    <td>
      <strong>E01: Prescripción de tratamiento</strong><br>
      Dado que existe un diagnóstico registrado.<br>
      Cuando el veterinario especifica el medicamento, dosificación y duración.<br>
      Entonces el sistema anexa el tratamiento al historial médico del animal.
      <p></p>
      <strong>E02: Validación de prescripción</strong><br>
      Dado que el veterinario registra un tratamiento.<br>
      Cuando omite información obligatoria de la prescripción.<br>
      Entonces el sistema solicita completar los campos requeridos.
    </td>
    <td>EP007 (Atención Veterinaria Especializada)</td>
  </tr>

  

  

  <tr>
    <td><strong>US035</strong></td>
    <td>Registrar Vacuna Aplicada</td>
    <td>Como médico veterinario, quiero registrar una vacuna aplicada a un animal para mantener actualizado su historial preventivo.</td>
    <td>
      <strong>E01: Registro de vacuna aplicada</strong><br>
      Dado que el veterinario administra una vacuna a un animal.<br>
      Cuando registra la vacuna y la fecha de aplicación.<br>
      Entonces el sistema incorpora la información al historial sanitario.
      <p></p>
      <strong>E02: Validación de información de vacuna</strong><br>
      Dado que el veterinario registra una aplicación.<br>
      Cuando omite información obligatoria.<br>
      Entonces el sistema solicita completar los campos requeridos.
    </td>
    <td>EP007 (Atención Veterinaria Especializada)</td>
  </tr>

  

  

  

  

  <!-- ======================= EP008 ======================= -->

  <tr>
    <td><strong>EP008</strong></td>
    <td>Gestión Reproductiva</td>
    <td>Como ganadero, deseo registrar y consultar los eventos reproductivos de mis animales para mantener un seguimiento organizado de su ciclo productivo y reproductivo.</td>
    <td></td>
    <td></td>
  </tr>

  <tr>
    <td><strong>US036</strong></td>
    <td>Registrar Preñez</td>
    <td>Como ganadero, quiero registrar la preñez de un animal para mantener actualizado su estado reproductivo.</td>
    <td>
      <strong>E01: Registro exitoso de preñez</strong><br>
      Dado que el animal se encuentra registrado en Hatarium.<br>
      Cuando el ganadero registra la confirmación y fecha correspondiente.<br>
      Entonces el sistema actualiza el estado reproductivo del animal.
      <p></p>
      <strong>E02: Validación de información</strong><br>
      Dado que el ganadero intenta registrar una preñez.<br>
      Cuando omite información obligatoria.<br>
      Entonces el sistema solicita completar los datos requeridos.
    </td>
    <td>EP008 (Gestión Reproductiva)</td>
  </tr>

  <tr>
    <td><strong>US037</strong></td>
    <td>Registrar Parto</td>
    <td>Como ganadero, quiero registrar el parto de un animal para mantener actualizado su historial reproductivo.</td>
    <td>
      <strong>E01: Registro exitoso de parto</strong><br>
      Dado que el animal posee seguimiento reproductivo.<br>
      Cuando el ganadero registra la fecha y datos correspondientes al parto.<br>
      Entonces el sistema incorpora el evento al historial reproductivo.
      <p></p>
      <strong>E02: Validación del registro</strong><br>
      Dado que el ganadero intenta registrar un parto.<br>
      Cuando omite información obligatoria.<br>
      Entonces el sistema solicita completar los datos requeridos.
    </td>
    <td>EP008 (Gestión Reproductiva)</td>
  </tr>

  <tr>
    <td><strong>US038</strong></td>
    <td>Registrar Secado</td>
    <td>Como ganadero, quiero registrar el secado de un animal para mantener actualizado su seguimiento productivo y reproductivo.</td>
    <td>
      <strong>E01: Registro exitoso de secado</strong><br>
      Dado que el animal se encuentra registrado.<br>
      Cuando el ganadero registra el evento de secado.<br>
      Entonces el sistema incorpora el evento al historial del animal.
      <p></p>
      <strong>E02: Validación del registro</strong><br>
      Dado que el ganadero intenta registrar un secado.<br>
      Cuando omite la información requerida.<br>
      Entonces el sistema solicita completar los datos obligatorios.
    </td>
    <td>EP008 (Gestión Reproductiva)</td>
  </tr>

  <tr>
    <td><strong>US039</strong></td>
    <td>Registrar Destete</td>
    <td>Como ganadero, quiero registrar el destete de un animal para mantener actualizado su seguimiento productivo.</td>
    <td>
      <strong>E01: Registro exitoso de destete</strong><br>
      Dado que el animal se encuentra registrado en Hatarium.<br>
      Cuando el ganadero registra la fecha de destete.<br>
      Entonces el sistema incorpora el evento al historial correspondiente.
      <p></p>
      <strong>E02: Validación de información</strong><br>
      Dado que el ganadero intenta registrar el destete.<br>
      Cuando omite los datos requeridos.<br>
      Entonces el sistema solicita completar la información obligatoria.
    </td>
    <td>EP008 (Gestión Reproductiva)</td>
  </tr>

  <tr>
    <td><strong>US040</strong></td>
    <td>Consultar Historial Reproductivo</td>
    <td>Como ganadero, quiero consultar el historial reproductivo de un animal para conocer los eventos registrados durante su ciclo reproductivo.</td>
    <td>
      <strong>E01: Consulta exitosa del historial reproductivo</strong><br>
      Dado que el animal posee eventos reproductivos registrados.<br>
      Cuando el ganadero consulta su historial reproductivo.<br>
      Entonces el sistema muestra cronológicamente los eventos disponibles.
      <p></p>
      <strong>E02: Historial reproductivo no disponible</strong><br>
      Dado que el animal no posee eventos reproductivos registrados.<br>
      Cuando el ganadero realiza la consulta.<br>
      Entonces el sistema informa que no existe información reproductiva disponible.
    </td>
    <td>EP008 (Gestión Reproductiva)</td>
  </tr>

  <tr>
  <td><strong>TS012</strong></td>
  <td>Implementación de Registro de Eventos Reproductivos</td>
  <td>Como developer, necesito implementar los servicios backend para registrar eventos reproductivos del ganado, permitiendo almacenar de manera estructurada la información asociada al ciclo reproductivo de cada animal.</td>
  <td>
    <strong>E01: Registro de evento reproductivo</strong><br>
    Dado que un usuario registra un evento reproductivo válido.<br>
    Cuando el sistema procesa la solicitud.<br>
    Entonces almacena correctamente la información asociada al animal.
    <p></p>
    <strong>E02: Validación de información</strong><br>
    Dado que se intenta registrar un evento reproductivo.<br>
    Cuando faltan datos obligatorios o estos son inválidos.<br>
    Entonces el sistema rechaza la operación y devuelve los mensajes de validación correspondientes.
    <p></p>
    <strong>E03: Asociación con el animal</strong><br>
    Dado que el evento reproductivo contiene un identificador de animal.<br>
    Cuando el sistema procesa el registro.<br>
    Entonces verifica que el animal exista antes de almacenar el evento.
  </td>
  <td>EP008 (Gestión Reproductiva)</td>
</tr>

<tr>
  <td><strong>TS013</strong></td>
  <td>Implementación de Consulta del Historial Reproductivo</td>
  <td>Como developer, necesito implementar el servicio de consulta del historial reproductivo para recuperar los eventos registrados de cada animal de manera organizada.</td>
  <td>
    <strong>E01: Consulta exitosa del historial</strong><br>
    Dado que un animal posee eventos reproductivos registrados.<br>
    Cuando se solicita su historial reproductivo.<br>
    Entonces el sistema devuelve los eventos asociados al animal.
    <p></p>
    <strong>E02: Ordenamiento de eventos</strong><br>
    Dado que existen varios eventos reproductivos registrados.<br>
    Cuando el sistema devuelve el historial.<br>
    Entonces presenta los eventos ordenados cronológicamente.
    <p></p>
    <strong>E03: Historial sin registros</strong><br>
    Dado que un animal no posee eventos reproductivos registrados.<br>
    Cuando se consulta su historial.<br>
    Entonces el sistema devuelve una respuesta indicando que no existen registros disponibles.
  </td>
  <td>EP008 (Gestión Reproductiva)</td>
</tr>


  <!-- ======================= EP009 ======================= -->

  <tr>
    <td><strong>EP009</strong></td>
    <td>Suscripción y Pagos</td>
    <td>Como ganadero, deseo contratar y administrar mi suscripción a Hatarium y revisar mis pagos para mantener acceso continuo a la plataforma.</td>
    <td></td>
    <td></td>
  </tr>

  <tr>
    <td><strong>US041</strong></td>
    <td>Contratar Plan de Suscripción</td>
    <td>Como ganadero, quiero contratar un plan de suscripción para acceder a las funcionalidades de Hatarium según las necesidades de mi hato.</td>
    <td>
      <strong>E01: Contratación exitosa</strong><br>
      Dado que el ganadero visualiza los planes de suscripción disponibles.<br>
      Cuando selecciona un plan y confirma el pago.<br>
      Entonces el sistema activa la suscripción y registra el comprobante correspondiente.
      <p></p>
      <strong>E02: Pago rechazado</strong><br>
      Dado que el ganadero intenta contratar un plan.<br>
      Cuando los datos de pago son inválidos o el pago es rechazado.<br>
      Entonces el sistema mantiene la suscripción anterior e informa el motivo del rechazo.
    </td>
    <td>EP009 (Suscripción y Pagos)</td>
  </tr>

  <tr>
    <td><strong>US042</strong></td>
    <td>Consultar Historial de Pagos</td>
    <td>Como ganadero, quiero consultar el historial de mis pagos y comprobantes para llevar el control de los gastos de mi suscripción.</td>
    <td>
      <strong>E01: Consulta de pagos</strong><br>
      Dado que el ganadero posee pagos registrados.<br>
      Cuando accede al historial de pagos.<br>
      Entonces el sistema muestra los pagos con fecha, monto, plan y estado.
      <p></p>
      <strong>E02: Sin pagos registrados</strong><br>
      Dado que el ganadero no posee pagos registrados.<br>
      Cuando consulta el historial de pagos.<br>
      Entonces el sistema informa que no existen pagos registrados.
    </td>
    <td>EP009 (Suscripción y Pagos)</td>
  </tr>

  <tr>
    <td><strong>TS014</strong></td>
    <td>Implementación de Endpoints de Suscripciones y Pagos</td>
    <td>Como developer, necesito implementar los servicios backend para registrar suscripciones, procesar pagos simulados y consultar el historial de comprobantes.</td>
    <td>
      <strong>E01: Creación de suscripción</strong><br>
      Dado que un usuario autenticado envía un plan válido.<br>
      Cuando se envía una solicitud <code>POST /api/v1/subscriptions</code>.<br>
      Entonces la API responde <code>201 Created</code> con la suscripción activa.
      <p></p>
      <strong>E02: Consulta de pagos</strong><br>
      Dado que el usuario posee pagos registrados.<br>
      Cuando se envía una solicitud <code>GET /api/v1/payments</code>.<br>
      Entonces la API responde <code>200 OK</code> con el historial de pagos y comprobantes del usuario.
      <p></p>
      <strong>E03: Plan inválido</strong><br>
      Dado que la solicitud contiene un plan inexistente o datos incompletos.<br>
      Cuando la API valida la solicitud.<br>
      Entonces responde <code>400 Bad Request</code> con el detalle de la validación.
    </td>
    <td>EP009 (Suscripción y Pagos)</td>
  </tr>

  <!-- ======================= EP010 ======================= -->

  <tr>
    <td><strong>EP010</strong></td>
    <td>Gestión de Perfil</td>
    <td>Como usuario de Hatarium, deseo administrar mi perfil y mis preferencias para mantener actualizados mis datos de contacto y la configuración de mi cuenta.</td>
    <td></td>
    <td></td>
  </tr>

  <tr>
    <td><strong>US043</strong></td>
    <td>Gestionar Perfil de Usuario</td>
    <td>Como usuario, quiero consultar y actualizar mis datos personales y preferencias para mantener mi información de contacto vigente.</td>
    <td>
      <strong>E01: Actualización exitosa</strong><br>
      Dado que el usuario autenticado se encuentra en la gestión de su perfil.<br>
      Cuando modifica sus datos y guarda los cambios.<br>
      Entonces el sistema actualiza la información del perfil y confirma la operación.
      <p></p>
      <strong>E02: Datos inválidos</strong><br>
      Dado que el usuario modifica sus datos de perfil.<br>
      Cuando ingresa información con formato inválido.<br>
      Entonces el sistema rechaza los cambios y señala los campos a corregir.
    </td>
    <td>EP010 (Gestión de Perfil)</td>
  </tr>

  <tr>
    <td><strong>TS015</strong></td>
    <td>Implementación de Endpoints de Perfiles</td>
    <td>Como developer, necesito implementar los servicios backend para consultar y actualizar el perfil del ganadero y del veterinario.</td>
    <td>
      <strong>E01: Consulta del perfil</strong><br>
      Dado que un usuario autenticado posee un perfil registrado.<br>
      Cuando se envía una solicitud <code>GET /api/v1/profiles/{profileId}</code>.<br>
      Entonces la API responde <code>200 OK</code> con los datos del perfil.
      <p></p>
      <strong>E02: Actualización del perfil</strong><br>
      Dado que un usuario autenticado envía datos válidos.<br>
      Cuando se envía una solicitud <code>PUT /api/v1/profiles/{profileId}</code>.<br>
      Entonces la API responde <code>200 OK</code> con el perfil actualizado.
      <p></p>
      <strong>E03: Perfil inexistente</strong><br>
      Dado que el identificador del perfil no existe.<br>
      Cuando se consulta o actualiza el perfil.<br>
      Entonces la API responde <code>404 Not Found</code>.
    </td>
    <td>EP010 (Gestión de Perfil)</td>
  </tr>

</table>

## 3.2. Impact Mapping

A continuación se presentan los dos Impact Maps elaborados en UXPressia para los principales objetivos de negocio de Hatarium. Esta técnica permite visualizar la relación entre los goals del negocio, los actores involucrados, los impactos esperados en su comportamiento, los deliverables del producto y las user stories necesarias para alcanzarlos. Los mapas guiaron la priorización del Product Backlog y aseguraron que cada funcionalidad responda a un objetivo de valor concreto.

Cada mapa se lee de izquierda a derecha en cinco niveles: **Business Goal** (por qué se construye), **Persona** (quién generará el cambio), **Impacts** (cómo debe cambiar su comportamiento), **Deliverables** (qué entrega el equipo) y **User Stories** (cómo se concreta cada entrega en el Product Backlog).

### Business Goals

Los objetivos están redactados con criterio SMART: son específicos, medibles, alcanzables con el alcance del producto, relevantes para la propuesta de valor de Hatarium y tienen un plazo definido.

| Goal | Objetivo de negocio | Específico | Medible | Plazo | Persona (actor) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **BG01** | Mejorar el control sanitario y la gestión del ganado en un 35 % en 6 meses mediante la plataforma web de Hatarium. | Control sanitario y gestión del hato del productor. | Mejora del 35 % en el control sanitario y la gestión del ganado. | 6 meses | Productor ganadero |
| **BG02** | Lograr la captación e incorporación de al menos 200 usuarios activos (ganaderos y veterinarios) y digitalizar las atenciones técnicas en un periodo de 6 meses. | Adopción de la plataforma y digitalización de la atención veterinaria. | Al menos 200 usuarios activos. | 6 meses | Médico veterinario especializado |

### Impact Map 1: Productor ganadero

El actor es el **productor ganadero**, el segmento representado por la persona Fernando (sección 2.3.1). En el mapa de UXPressia el actor aparece rotulado como «Juan Quispe». Para alcanzar BG01, el mapa propone tres cambios de comportamiento: registrar de forma constante el inventario del hato, consultar rápidamente el historial sanitario y tomar decisiones con datos actualizados.

| Impacto esperado | Deliverable | User Stories |
| :--- | :--- | :--- |
| Registrar de forma constante los datos e inventario del ganado en la plataforma web. | Sistema web de registro y administración del ganado. | US008 Registro de Ganado, US011 Actualización de Información del Ganado |
| Consultar rápidamente el historial sanitario y las indicaciones médicas desde la web. | Módulo de búsqueda y consulta de historial sanitario con orden cronológico. | US019 Visualizar Estado Sanitario Actual, US029 Consulta de Historial Sanitario Completo |
| Tomar decisiones informadas sobre la producción basadas en datos actualizados. | Dashboard web de analítica y reporte del rendimiento productivo. | US027 Generar Reporte Productivo, US028 Visualizar Reporte Productivo |

#### Impact Map 1
![Impact Map 1](assets/Impact-Map-1.png)

### Impact Map 2: Médico veterinario

El actor es el **médico veterinario especializado**, el segmento representado por la persona Silvia (sección 2.3.1). Para alcanzar BG02, el mapa propone que el veterinario registre sus diagnósticos de forma estructurada, prescriba tratamientos vinculados al expediente del animal y consulte el historial clínico antes de intervenir.

| Impacto esperado | Deliverable | User Stories |
| :--- | :--- | :--- |
| Registrar diagnósticos clínicos de manera estructurada y accesible desde cualquier navegador. | Módulo web para el registro y consulta de visitas técnicas y diagnósticos clínicos. | US032 Registrar Visita Técnica, US033 Registrar Diagnóstico Clínico |
| Prescribir tratamientos médicos y recetas digitales vinculadas directamente al expediente del animal. | Módulo de prescripción médica y control de tratamientos. | US034 Prescribir Tratamiento Médico |
| Consultar el historial clínico completo y los antecedentes sanitarios del animal antes de aplicar un tratamiento. | Ficha clínica digital e historial médico del paciente. | US029 Consulta de Historial Sanitario Completo |

#### Impact Map 2
![Impact Map 2](assets/Impact-map-2.png)

> **Nota de trazabilidad:** los identificadores de las user stories que aparecen dentro de las imágenes de UXPressia corresponden a una numeración previa. Las tablas anteriores usan los identificadores vigentes de la sección 3.1 y del Product Backlog (3.3).

## 3.3. Product Backlog

El Product Backlog es un elemento esencial en la gestión ágil de proyectos, ya que representa una lista priorizada de funcionalidades, mejoras y tareas necesarias para el desarrollo del producto. Este backlog fue construido a partir de las necesidades identificadas para **Hatarium**, el To-Be Scenario Mapping y las User Stories, permitiendo organizar y planificar el trabajo del equipo de forma estructurada y alineada con los objetivos del proyecto.

Cada ítem del backlog está enfocado en generar valor para el usuario final y facilitar una entrega incremental y efectiva de la solución.

| Orden | User Story ID / Technical Story ID | Título | Descripción | Story Points |
| :--- | :--- | :--- | :--- | :---: |
| 1 | US001 | Explorar Landing Page | Como visitante, quiero explorar la landing page para conocer las funcionalidades, características y beneficios que ofrece Hatarium. | 2 |
| 2 | US002 | Visualización de Funcionalidades y Servicios | Como visitante, quiero visualizar las funcionalidades y servicios de Hatarium para comprender cómo la plataforma puede ayudar en la gestión ganadera. | 2 |
| 3 | US003 | Consultar Información de Contacto | Como visitante, quiero consultar la información de contacto de Hatarium para conocer los medios disponibles para comunicarme con el equipo. | 1 |
| 4 | US004 | Enviar Formulario de Contacto | Como visitante, quiero enviar una consulta mediante el formulario de contacto para comunicarme con el equipo de Hatarium desde la plataforma. | 2 |
| 5 | US008 | Registro de Ganado | Como ganadero, quiero registrar nuevos animales para mantener actualizado el inventario de mi ganado. | 5 |
| 6 | US009 | Buscar Animal | Como ganadero, quiero buscar un animal registrado para localizar rápidamente el ejemplar que deseo consultar. | 2 |
| 7 | US010 | Consultar Información de un Animal | Como ganadero, quiero consultar la información de un animal para acceder a los datos registrados del ejemplar seleccionado. | 2 |
| 8 | US011 | Actualización de Información del Ganado | Como ganadero, quiero actualizar la información de mis animales para mantener datos precisos y actualizados dentro del sistema. | 3 |
| 9 | US012 | Crear Lote de Ganado | Como ganadero, quiero crear lotes de ganado para organizar mis animales de acuerdo con las necesidades de manejo de la explotación. | 3 |
| 10 | US013 | Asignar Animal a un Lote | Como ganadero, quiero asignar un animal a un lote para mantener organizada la distribución de mi ganado. | 2 |
| 11 | US016 | Registro de Alimentación | Como ganadero, quiero registrar la alimentación de mis animales para controlar su consumo y mejorar su productividad. | 3 |
| 12 | US017 | Planificar Alimentación | Como ganadero, quiero planificar la alimentación de mis animales para organizar anticipadamente las raciones y periodos de alimentación. | 3 |
| 13 | US018 | Consultar Plan Alimentario | Como ganadero, quiero consultar el plan alimentario de mis animales para conocer las raciones y periodos de alimentación establecidos. | 2 |
| 14 | US019 | Visualizar Estado Sanitario Actual | Como ganadero, quiero visualizar el estado sanitario actual de mis animales para supervisar su condición de salud. | 3 |
| 15 | US020 | Visualizar Vacunas Aplicadas | Como ganadero, quiero visualizar las vacunas aplicadas a mis animales para verificar los controles preventivos realizados. | 2 |
| 16 | US021 | Consultar Próximas Vacunaciones | Como ganadero, quiero consultar las próximas vacunaciones de mis animales para anticiparme al cumplimiento del calendario sanitario. | 2 |
| 17 | US022 | Detectar Riesgo Sanitario | Como ganadero, quiero que el sistema detecte condiciones de riesgo sanitario para identificar oportunamente posibles problemas de salud en mis animales. | 3 |
| 18 | US023 | Detectar Vacunación Pendiente | Como ganadero, quiero que el sistema identifique vacunaciones pendientes para conocer cuándo un animal requiere una próxima dosis. | 2 |
| 19 | US024 | Programar Cita Veterinaria | Como ganadero, quiero programar una cita veterinaria para coordinar la atención médica de mis animales. | 3 |
| 20 | US025 | Consultar Citas Veterinarias | Como ganadero, quiero consultar mis citas veterinarias para conocer las atenciones programadas para mis animales. | 2 |
| 21 | US026 | Reprogramar Cita Veterinaria | Como ganadero, quiero reprogramar una cita veterinaria para modificar la fecha u hora de una atención previamente coordinada. | 3 |
| 22 | US032 | Registrar Visita Técnica | Como médico veterinario, quiero registrar los detalles de una visita técnica para mantener evidencia de las atenciones realizadas al ganado. | 3 |
| 23 | US033 | Registrar Diagnóstico Clínico | Como médico veterinario, quiero registrar el diagnóstico clínico de un animal para documentar su condición médica después de una evaluación. | 3 |
| 24 | US034 | Prescribir Tratamiento Médico | Como médico veterinario, quiero prescribir un tratamiento médico para registrar las indicaciones necesarias para la recuperación del animal. | 3 |
| 25 | US014 | Asignar Dispositivo IoT y Monitorear Signos Vitales | Como ganadero, quiero asignar una pulsera IoT a un bovino para medir su pulso y temperatura, monitorear sus constantes vitales en tiempo real y generar reportes por animal y rango de fechas. | 5 |
| 26 | US015 | Gestionar Anomalías en Signos Vitales | Como ganadero, quiero que el sistema detecte anomalías en el pulso o la temperatura y genere una notificación, una cita veterinaria y un registro en el historial de salud. | 3 |
| 27 | US035 | Registrar Vacuna Aplicada | Como médico veterinario, quiero registrar una vacuna aplicada a un animal para mantener actualizado su historial preventivo. | 3 |
| 28 | US036 | Registrar Preñez | Como ganadero, quiero registrar la preñez de un animal para mantener actualizado su estado reproductivo. | 3 |
| 29 | US037 | Registrar Parto | Como ganadero, quiero registrar el parto de un animal para mantener actualizado su historial reproductivo. | 3 |
| 30 | US038 | Registrar Secado | Como ganadero, quiero registrar el secado de un animal para mantener actualizado su seguimiento productivo y reproductivo. | 2 |
| 31 | US039 | Registrar Destete | Como ganadero, quiero registrar el destete de un animal para mantener actualizado su seguimiento productivo. | 2 |
| 32 | US040 | Consultar Historial Reproductivo | Como ganadero, quiero consultar el historial reproductivo de un animal para conocer los eventos registrados durante su ciclo reproductivo. | 3 |
| 33 | US027 | Generar Reporte Productivo | Como ganadero, quiero generar reportes productivos para obtener información consolidada sobre el rendimiento de mi ganado. | 3 |
| 34 | US028 | Visualizar Reporte Productivo | Como ganadero, quiero visualizar un reporte productivo generado para analizar el rendimiento y estado general de mi ganado. | 2 |
| 35 | US029 | Consulta de Historial Sanitario Completo | Como ganadero, quiero consultar el historial sanitario detallado de mis animales para realizar seguimiento de vacunas, tratamientos anteriores y estado clínico de cada ejemplar. | 3 |
| 36 | US030 | Visualizar Estadísticas Sanitarias | Como ganadero, quiero visualizar estadísticas sanitarias para analizar de manera consolidada la situación de salud de mi ganado. | 3 |
| 37 | US031 | Visualizar Alertas Sanitarias | Como ganadero, quiero visualizar las alertas sanitarias generadas para identificar eventos importantes relacionados con la salud de mis animales. | 2 |
| 38 | US041 | Contratar Plan de Suscripción | Como ganadero, quiero contratar un plan de suscripción para acceder a las funcionalidades de Hatarium según las necesidades de mi hato. | 3 |
| 39 | US042 | Consultar Historial de Pagos | Como ganadero, quiero consultar el historial de mis pagos y comprobantes para llevar el control de los gastos de mi suscripción. | 2 |
| 40 | US043 | Gestionar Perfil de Usuario | Como usuario, quiero consultar y actualizar mis datos personales y preferencias para mantener mi información de contacto vigente. | 3 |
| 41 | US005 | Registro de Usuario | Como ganadero, quiero crear una cuenta en Hatarium para acceder a las funcionalidades de gestión ganadera. | 3 |
| 42 | US006 | Inicio de Sesión | Como ganadero, quiero iniciar sesión en la plataforma para acceder a mi información y funcionalidades personalizadas. | 3 |
| 43 | US007 | Cerrar Sesión | Como ganadero, quiero cerrar sesión de manera segura para proteger la información de mi cuenta. | 1 |
| 44 | TS001 | Desarrollo de Landing Page Responsiva | Como developer, necesito implementar la landing page responsiva de Hatarium para mostrar información del producto y permitir la navegación entre secciones. | 3 |
| 45 | TS002 | Desarrollo de Formulario de Contacto | Como developer, necesito implementar el formulario de contacto para permitir que los visitantes envíen consultas al equipo de Hatarium. | 2 |
| 46 | TS003 | API de Registro de Usuarios | Como developer, necesito implementar el endpoint de registro para permitir la creación segura de cuentas de usuario. | 5 |
| 47 | TS004 | Sistema de Autenticación JWT | Como developer, necesito implementar autenticación basada en JWT para gestionar sesiones seguras dentro de Hatarium. | 5 |
| 48 | TS005 | Implementación de Endpoint para Registro de Ganado | Como developer, necesito implementar el endpoint de registro de animales para almacenar la información del ganado dentro de la plataforma. | 5 |
| 49 | TS006 | Implementación de Endpoints de Consulta y Edición | Como developer, necesito implementar endpoints de consulta y actualización para gestionar la información registrada del ganado. | 5 |
| 50 | TS007 | Implementación de Gestión de Lotes | Como developer, necesito implementar funcionalidades para la creación y administración de lotes de ganado. | 3 |
| 51 | TS009 | Implementación de Endpoints para Alimentación y Control Sanitario | Como developer, necesito implementar endpoints sanitarios y alimentarios para registrar consumos, consultar el historial clínico y permitir la lectura del calendario de vacunas. | 5 |
| 52 | TS010 | Implementación de Generación de Reportes y Estadísticas | Como developer, necesito implementar servicios backend para consolidar reportes productivos y estadísticas sanitarias del ganado. | 3 |
| 53 | TS008 | API REST para Telemetría IoT y Salud Ganadera | Como developer, necesito exponer endpoints para ingesta simulada, detección de anomalías, reportes y gestión de salud ganadera. | 5 |
| 54 | TS012 | Implementación de Registro de Eventos Reproductivos | Como developer, necesito implementar los servicios backend para registrar eventos reproductivos del ganado, permitiendo almacenar de manera estructurada la información asociada al ciclo reproductivo de cada animal. | 5 |
| 55 | TS013 | Implementación de Consulta del Historial Reproductivo | Como developer, necesito implementar el servicio de consulta del historial reproductivo para recuperar los eventos registrados de cada animal de manera organizada. | 3 |
| 56 | TS011 | Implementación de Endpoints de Notificaciones y Alertas Sanitarias | Como developer, necesito implementar los servicios backend de notificaciones para generar, consultar y cerrar las alertas sanitarias y los recordatorios de citas y vacunas. | 5 |
| 57 | TS014 | Implementación de Endpoints de Suscripciones y Pagos | Como developer, necesito implementar los servicios backend para registrar suscripciones, procesar pagos simulados y consultar el historial de comprobantes. | 4 |
| 58 | TS015 | Implementación de Endpoints de Perfiles | Como developer, necesito implementar los servicios backend para consultar y actualizar el perfil del ganadero y del veterinario. | 3 |

El orden del backlog responde al valor de negocio para el ganadero y el veterinario: primero se prioriza la landing y las historias de gestión del hato (ganado, alimentación, salud, atención veterinaria, reproducción y reportes). El registro e inicio de sesión (US005–US007) se ubican a continuación porque su valor es habilitador, y se cubren técnicamente desde el inicio mediante TS003 y TS004. Los Story Points siguen la escala 1, 2, 3, 5 y 8.
<div style="page-break-before: always;"></div>

# Capítulo IV: Product Design

## 4.1. Style Guidelines

### 4.1.1. General Style Guidelines

**Branding** 

El branding de Hatarium está orientado a transmitir confianza, tecnología y compromiso con la gestión ganadera moderna. La identidad visual busca representar la conexión entre la tecnología y el cuidado del ganado mediante una propuesta limpia, profesional y accesible para ganaderos y veterinarios.

La marca utiliza tonalidades verdes como elemento principal para reforzar conceptos relacionados con la naturaleza, bienestar animal, sostenibilidad, salud y productividad. Estos elementos se complementan con una interfaz minimalista que facilita la consulta y gestión de información.

El logotipo de Hatarium incorpora una representación gráfica relacionada con el ganado y la naturaleza, reforzando visualmente la finalidad de la plataforma. Su uso debe mantenerse consistente en las diferentes pantallas para favorecer el reconocimiento de la marca.

El objetivo principal de la identidad de Hatarium es proyectar una plataforma confiable y moderna que permita gestionar el ganado, realizar seguimiento sanitario, controlar la alimentación y consultar información productiva desde un mismo entorno digital.

**Typography**

La tipografía de Hatarium prioriza la legibilidad, claridad y jerarquía visual para facilitar la lectura tanto en dispositivos web como móviles.

Para los títulos, encabezados y elementos principales se utilizará la fuente Poppins, debido a su estilo moderno, geométrico y profesional. Esta tipografía permitirá diferenciar claramente títulos, secciones y elementos importantes dentro de la interfaz.

Para el contenido, textos descriptivos, formularios, etiquetas y elementos secundarios se utilizará la fuente Inter, debido a su alta legibilidad en diferentes tamaños de pantalla.

El uso combinado de Poppins e Inter permite mantener una identidad visual moderna y profesional, al mismo tiempo que facilita la lectura de información relacionada con el ganado, registros sanitarios, alimentación y reportes.

**Jerarquía tipográfica**
- H1: Poppins Bold - títulos principales.
- H2: Poppins SemiBold - títulos de módulos y secciones.
- H3: Poppins SemiBold - títulos de tarjetas y componentes.
- Body: Inter Regular - contenido general.
- Labels: Inter Medium - etiquetas, filtros y formularios.

**Colors**

La paleta de colores de Hatarium fue diseñada para representar naturaleza, bienestar animal, confianza y tecnología aplicada a la gestión ganadera.

Los colores principales utilizan diferentes tonalidades de verde para representar la identidad de la marca y mantener una relación visual con el entorno natural y ganadero.

Los colores semánticos se utilizan para comunicar estados específicos como animales saludables, situaciones que requieren seguimiento, tratamientos activos, alertas y acciones importantes.

<img src="assets/Colores principales.png">

El verde oscuro será el color principal de Hatarium y se utilizará principalmente en elementos que requieran mayor jerarquía visual, como botones principales, navegación seleccionada y elementos de identidad.

El verde claro será utilizado principalmente como color de apoyo para tarjetas, fondos, badges y componentes relacionados con estados saludables.

<img src="assets/Secundarios.png">

Los colores semánticos deberán utilizarse de manera consistente. Por ejemplo, el color verde representará estados positivos, mientras que amarillo y rojo indicarán situaciones que requieren atención.

**Spacing**

La interfaz de Hatarium utilizará un sistema de espaciado consistente para mantener una estructura visual ordenada y facilitar la navegación.

Se utilizarán espacios diferenciados entre:

- Secciones principales.
- Tarjetas.
- Formularios.
- Botones.
- Elementos de navegación.
- Tablas y listas.
- Información secundaria.

Se priorizará un sistema basado en múltiplos de 4 px, utilizando principalmente valores de:

4 px · 8 px · 12 px · 16 px · 24 px · 32 px · 40 px

Los espacios de 16 px y 24 px serán los más utilizados dentro de tarjetas y componentes, mientras que valores mayores serán utilizados para separar secciones principales.

Este sistema permitirá mantener consistencia entre las versiones Web y Mobile.

### 4.1.2. Web Style Guidelines

La versión Web de Hatarium está orientada a proporcionar una plataforma completa para la gestión y monitoreo de una ganadería.

La interfaz utiliza una estructura basada en sidebar + header + área de contenido, permitiendo acceder rápidamente a los diferentes módulos.

Las principales secciones de la plataforma son:

Inicio --- Ganado --- Salud --- Alimentación --- Lotes --- Reportes --- Citas --- Alertas

Los diferentes módulos mantendrán los componentes compartidos de la interfaz, como el sidebar, header, buscador, selector de ganadería y perfil de usuario.

La versión Web priorizará la visualización de información mediante dashboards, tablas, tarjetas y gráficos, permitiendo gestionar grandes cantidades de información de manera organizada.

**Imágenes**

Las imágenes utilizadas en Hatarium estarán relacionadas principalmente con:

- Ganado bovino.
- Entornos ganaderos.
- Veterinaria.
- Tecnología aplicada al ganado.
- Monitoreo animal.

Las imágenes deberán mantener una estética limpia y coherente con la identidad visual de la plataforma.

En las pantallas principales se podrán utilizar ilustraciones o representaciones visuales del ganado como elemento complementario, evitando que las imágenes interfieran con la lectura de la información.

**Botones**

Los botones de Hatarium seguirán una línea visual consistente con la identidad de la plataforma.

Los botones principales utilizarán el verde oscuro de la marca para representar acciones principales como:

- Registrar animal.
- Generar reporte.
- Crear plan.
- Registrar vacunación.
- Guardar información.
- Iniciar sesión.

Los botones secundarios utilizarán fondos claros o blancos con bordes sutiles para acciones complementarias.

Las acciones de advertencia o críticas utilizarán colores semánticos como amarillo o rojo cuando sea necesario comunicar un riesgo o una acción que requiere atención.

Todos los botones tendrán bordes redondeados, buen contraste y una jerarquía visual clara.

**Navegation**

La navegación de la versión Web utilizará un sidebar lateral fijo como elemento principal de navegación.

El sidebar incluirá las secciones:

- Inicio
- Ganado
- Salud
- Alimentación
- Lotes
- Reportes
- Citas
- Alertas
- Configuración

La sección activa deberá identificarse mediante un fondo verde claro y el color verde principal de Hatarium.

El sidebar también mostrará la información básica del usuario en la parte inferior.

Esta estructura deberá mantenerse consistente en todas las secciones de la plataforma.

## 4.2. Information Architecture

### 4.2.1. Organization Systems

La organización del contenido en Vantara se estructurará según el tipo de información, la funcionalidad y el perfil del usuario, con el objetivo de facilitar la navegación dentro de la plataforma web.

#### Organización Jerárquica

Se aplicará principalmente en la Landing Page y en el Dashboard principal de la Web Application, priorizando el acceso a las funcionalidades más importantes del sistema, tales como:

- Gestión de ganado
- Historial sanitario
- Reproducción
- Alimentación
- Reportes
- Gestión veterinaria


#### Organización Secuencial

Se utilizará en procesos que requieran una serie de pasos definidos para completar una tarea, como:

- Registro de un nuevo animal
- Registro de tratamientos veterinarios
- Registro de eventos reproductivos
- Actualización de información del ganado
- Configuración del perfil del usuario

Este sistema permitirá guiar al usuario durante procesos que requieran ingresar información en un orden determinado.

#### Organización por Tópicos

La información se agrupará de acuerdo con categorías relacionadas con las principales actividades de gestión ganadera:

- Ganado
- Salud
- Alimentación
- Reproducción
- Reportes
- Veterinaria
- Perfil y configuración

Esta organización permitirá al usuario identificar rápidamente la sección correspondiente a la información que desea consultar o gestionar.

#### Organización según Audiencia

Vantara organizará determinadas funcionalidades según el tipo de usuario que acceda a la plataforma web.

Los principales perfiles serán:

- **Ganadero:** tendrá acceso a la gestión de animales, alimentación, reproducción, información sanitaria y reportes.
- **Médico veterinario:** tendrá acceso principalmente a historiales clínicos, diagnósticos, tratamientos y seguimiento sanitario.

Cada perfil tendrá acceso a las funcionalidades necesarias para realizar sus actividades dentro de la plataforma.

### 4.2.2. Labeling Systems

El sistema de etiquetado de Vantara busca mantener simplicidad, claridad y coherencia visual. Se utilizarán palabras simples y directas, evitando términos técnicos innecesarios y manteniendo consistencia entre las diferentes secciones de la plataforma.

#### Etiquetas principales

- Inicio
- Ganado
- Salud
- Alimentación
- Reproducción
- Veterinaria
- Reportes
- Perfil
- Configuración

#### Etiquetas de acciones

También se utilizarán verbos claros para representar las principales acciones dentro de la plataforma:

- Registrar
- Consultar
- Editar
- Actualizar
- Eliminar
- Buscar
- Filtrar
- Guardar
- Cancelar

### 4.2.3. SEO Tags and Meta Tags

Vantara utilizará SEO Tags y Meta Tags para describir correctamente el contenido de sus principales páginas y facilitar su identificación por navegadores y motores de búsqueda.

#### Landing Page

**Title:**  
Vantara: Gestión Ganadera Inteligente

**Meta Description:**  
Vantara es una plataforma web orientada a la gestión ganadera, permitiendo organizar información del ganado, salud animal, reproducción, alimentación y atención veterinaria.

**Keywords:**  
ganadería, gestión ganadera, ganado, salud animal, veterinaria, reproducción, alimentación, Vantara

**Author:**  
Equipo de Desarrollo Vantara

#### Web Application

**Title:**  
Vantara: Plataforma de Gestión Ganadera

**Meta Description:**  
Plataforma web para la gestión y seguimiento de información ganadera, sanitaria, reproductiva y veterinaria.

**Keywords:**  
gestión de ganado, salud animal, veterinaria, ganado, reportes ganaderos, Vantara

**Author:**  
Equipo de Desarrollo Vantara

### 4.2.4. Searching Systems

Vantara contará con sistemas de búsqueda orientados a facilitar la localización rápida de información dentro de la plataforma web.

#### Búsqueda de ganado

Los usuarios podrán buscar animales registrados utilizando diferentes criterios, tales como:

- Nombre del animal
- Código o identificador
- Estado sanitario
- Tipo de ganado

#### Filtros de búsqueda

Para mejorar la localización de información, se podrán aplicar filtros según:

- Estado de salud
- Fechas
- Tratamientos
- Eventos reproductivos
- Tipo de ganado

#### Búsqueda de información veterinaria

Los médicos veterinarios podrán localizar información relacionada con:

- Animales atendidos
- Historiales clínicos
- Diagnósticos
- Tratamientos registrados

#### Presentación de resultados

Los resultados se mostrarán de manera clara y ordenada, mostrando la información principal del elemento encontrado y permitiendo acceder a su detalle correspondiente.

### 4.2.5. Navigation Systems

Vantara utilizará un sistema de navegación simple y consistente que permita a los usuarios desplazarse fácilmente entre las principales secciones de la Landing Page y la Web Application.

#### Navegación en la Landing Page

La Landing Page utilizará una barra de navegación principal ubicada en la parte superior, permitiendo acceder rápidamente a las secciones más importantes del sitio.

Las principales opciones de navegación serán:

- Inicio
- Nosotros
- Funcionalidades
- Beneficios
- Planes
- Contacto
- Iniciar sesión
- Empezar

La navegación permitirá al visitante desplazarse entre las diferentes secciones de forma clara y directa.

#### Navegación en la Web Application

La Web Application utilizará un menú principal que permitirá acceder a las funcionalidades más importantes de Vantara.

Las principales secciones serán:

- Inicio
- Ganado
- Salud
- Alimentación
- Reproducción
- Veterinaria
- Reportes
- Perfil
- Configuración

El usuario podrá acceder a estas opciones desde cualquier vista principal de la plataforma, manteniendo una estructura de navegación consistente.

#### Navegación jerárquica

En secciones que contienen información detallada, se utilizará una navegación jerárquica que permita pasar de información general a información específica.

Por ejemplo:

Ganado --- Animal seleccionado --- Historial sanitario

Esto permitirá al usuario comprender en qué sección se encuentra y regresar fácilmente a niveles anteriores.

#### Navegación según el tipo de usuario

Las opciones disponibles podrán variar según el perfil del usuario.

- El ganadero tendrá acceso a funcionalidades relacionadas con la gestión del ganado, salud, reproducción, alimentación y reportes.
- El médico veterinario tendrá acceso principalmente a historiales clínicos, diagnósticos, tratamientos y seguimiento sanitario.

De esta manera, cada usuario visualizará las opciones relevantes para las actividades que realiza dentro de Vantara.

## 4.3. Landing Page UI Design

### 4.3.1. Landing Page Wireframe

Los wireframes de la landing page priorizan la experiencia del usuario y la facilidad de uso. Gracias a una estructura intuitiva y una jerarquía visual bien definida, garantizamos que la navegación sea fluida, permitiendo que los visitantes localicen información clave y realicen conversiones sin fricciones. 

- Es la interfaz principal de nuestra landing page

<img src="assets/landing-page-wireframe-1.jpeg">

- La sección "About Us" contará con la siguiente interfaz donde se describe quienes somos, que hacemos, y nuestra visión y misión.

<img src="assets/landing-page-wireframe-2.jpeg">

- La sección "Product" contará con las siguientes interface donde se describe hacia quienes va dirigido nuestro producto y las funcionalidades que ofrece.

<img src="assets/landing-page-wireframe-3.jpeg">
<img src="assets/landing-page-wireframe-4.jpeg">
<img src="assets/landing-page-wireframe-5.jpeg">

- La sección "About the team" contará con la siguiente interfaz donde muestra la información de quienes conforman el equipo de Vantara

<img src="assets/landing-page-wireframe-6.jpeg">

- La sección "Contact" contará con la siguiente interfaz donde muestra la información de los canales de contacto disponibles.

<img src="assets/landing-page-wireframe-7.jpeg">

### 4.3.2. Landing Page Mock-up

- Sección de "Home"

<img src="assets/landing-page-mockup-1.png">

- Sección de "About Us"

<img src="assets/landing-page-mockup-2.png">

- Sección de "Product"

<img src="assets/landing-page-mockup-3.png">
<img src="assets/landing-page-mockup-4.png">
<img src="assets/landing-page-mockup-5.png">

- Sección de "About The Team"

<img src="assets/landing-page-mockup-6.png">

- Sección de "Contact"

<img src="assets/landing-page-mockup-7.png">

## 4.4. Web Applications UX/UI Design

### 4.4.1. Web Applications Wireframes

- Sección de "Iniciar Sesión"

<img src="assets/web-application-wireframe-1.png">

- Sección de "Inicio"

<img src="assets/web-application-wireframe-2.png">

- Sección de "Ganado"

<img src="assets/web-application-wireframe-3.png">
<img src="assets/web-application-wireframe-8.png">
<img src="assets/web-application-wireframe-9.png">

- Sección de "Salud"

<img src="assets/web-application-wireframe-4.png">

- Sección de "Alimentación"

<img src="assets/web-application-wireframe-5.png">

- Sección de "Reportes"

<img src="assets/web-application-wireframe-6.png">

- Sección de "Visualizar Reporte"

<img src="assets/web-application-wireframe-7.png">


### 4.4.2. Web Applications Wireflow Diagrams

A continuación se presenta el diagrama de Wireflow de la aplicación web Hatarium, que combina los wireframes
de las pantallas con los flujos de navegación entre ellas. Este artefacto permite visualizar de forma integrada
tanto la estructura visual de cada pantalla como las rutas que el usuario sigue para completar las principales
tareas dentro de la aplicación

<img src="assets/web-application-wireflow.png">

### 4.4.3. Web Applications Mock-ups

Se presenta el diseño a alto nivel de detalle de la aplicación web, considerando una versión para el segmento objetivo productores ganaderos y veterinarios.

- Sección de "Iniciar Sesión"

<img src="assets/web-application-mockup-1.jpg">

- Sección de "Registrarse"

<img src="assets/web-application-mockup-2.jpg">

- Sección de "Inicio"

<img src="assets/web-application-mockup-3.jpg">

- Sección de "Ganado"

<img src="assets/web-application-mockup-4.jpg">
<img src="assets/web-application-mockup-9.jpg">
<img src="assets/web-application-mockup-10.jpg">


- Sección de "Salud"

<img src="assets/web-application-mockup-5.jpg">

- Sección de "Alimentación"

<img src="assets/web-application-mockup-6.jpg">

- Sección de "Reportes"

<img src="assets/web-application-mockup-7.jpg">

- Sección de "Visualizar Reporte"

<img src="assets/web-application-mockup-8.jpg">

### 4.4.4. Web Applications User Flow Diagrams

A continuación se presenta el User Flow Diagram del Sprint 1 de la aplicación web Hatarium. Este diagrama representa las rutas de navegación que sigue el usuario desde el ingreso a la aplicación hasta la ejecución de las funcionalidades principales implementadas en este sprint, permitiendo identificar los puntos de decisión y los posibles caminos alternativos dentro del flujo de uso.

<img src="assets/web-application-userflow.png">

## 4.5. Web Applications Prototyping

En este primer sprint, se desarrollaron principalmente las funcionalidades core de la aplicación front end para el segmento objetivo de productores ganaderos, con pestaña de inicio, ganado, salud y alimento.

Video Exposición del Prototipo: ([Link](https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241b645_upc_edu_pe/IQCDQjed5qhyR6kXCKI0k-1vAVzHmNJGotmTSCgda-dBNMc?e=jaCitc&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D))

<img src="assets/screenshot-prototype.png">

## 4.6. Domain-Driven Software Architecture

### 4.6.1. Design-Level Event Storming

A continuación se presenta el Design-Level Event Storming, donde se detallan los comandos, agregados, eventos de dominio y políticas de los distintos Bounded Contexts que componen la solución.

#### Visión General (Todos los Bounded Contexts)
El siguiente diagrama muestra el sistema completo, ilustrando cómo interactúan los distintos Bounded Contexts entre sí para soportar los procesos principales de Vantara.
<img src="assets/design-level-storming/all-bounded-context.png">

#### 1. IAM Bounded Context
Este contexto abarca la gestión de identidad y accesos. Permite modelar los comandos y eventos involucrados en el registro, autenticación y manejo de roles de los usuarios de la plataforma.
<img src="assets/design-level-storming/iam-bounded-context.png">

#### 2. Profile Management Bounded Context
Encargado de los eventos relacionados con el manejo de perfiles y la configuración. En este contexto se define cómo los usuarios actualizan su información personal y los datos generales de su ganadería.
<img src="assets/design-level-storming/profile-mang-bounded-context.png">

#### 3. Livestock Management Bounded Context
Gestiona el inventario de animales y lotes. Aquí se detallan los eventos para registrar nuevos animales, asignarlos a lotes, actualizar sus características físicas y monitorear su estado a lo largo del tiempo.
<img src="assets/design-level-storming/livestock-mang-bounded-context.png">

#### 4. Veterinary Health Bounded Context
Se centra en el control sanitario del ganado. Incluye los comandos y eventos para la programación de citas, emisión de diagnósticos, registro de vacunaciones y aplicación de tratamientos.
<img src="assets/design-level-storming/veterinary-heatlh-bounded-context.png">

#### 5. Reproductive Management Bounded Context
Modelado en torno al ciclo reproductivo, este contexto captura los eventos clave como el registro de celos, inseminaciones, control de gestaciones y la atención de partos.
<img src="assets/design-level-storming/reproductive-mang-bounded-context.png">

#### 6. Payments Bounded Context
Controla los procesos financieros del sistema. Aquí se manejan los eventos relacionados a la validación de métodos de pago, el cobro de planes de suscripción y la generación de comprobantes.
<img src="assets/design-level-storming/payments-bounded-context.png">

#### 7. Reports & Analytics Bounded Context
Enfocado en la generación de valor a partir de los datos. Contempla los eventos necesarios para procesar información operativa y de salud, generando métricas de productividad y resúmenes estadísticos.
<img src="assets/design-level-storming/report-analy-bounded-context.png">

#### 8. Recipes Management Bounded Context
Este contexto administra los planes de alimentación. Refleja los eventos que permiten formular dietas balanceadas, registrar recetas nutricionales y gestionar las raciones para el ganado.
<img src="assets/design-level-storming/recipes-mang-bounded-context.png">
### 4.6.2. Software Architecture Context Diagram

El diagrama de contexto presenta al sistema Vantara y las principales entidades que interactúan con él. El productor ganadero utiliza la plataforma para gestionar el inventario de animales, lotes, planes de alimentación, citas y pagos. El médico veterinario consulta y administra información clínica, diagnósticos, tratamientos, vacunas y certificados de trazabilidad. Además, Vantara se integra mediante HTTPS con un proveedor externo de autenticación, una pasarela de pagos y un servicio de notificaciones push.

<img src="assets/c4/c4context-diagram.png">

La plataforma centraliza la información operativa y clínica, valida la identidad de los usuarios, procesa las transacciones y envía alertas sobre citas y eventos relevantes del sistema.

### 4.6.3. Software Architecture Container Diagrams

### 4.6.4. Software Architecture Components Diagrams

## 4.7. Software Object-Oriented Design

### 4.7.1. Class Diagrams

A continuación se presentan los diagramas de clases correspondientes a cada Bounded Context identificado en la arquitectura de la solución. Cada diagrama detalla las entidades principales, sus atributos, métodos y las relaciones entre ellas.

#### 1. IAM (Identity and Access Management) Bounded Context
Este Bounded Context se encarga de gestionar la seguridad, autenticación y autorización de los usuarios en la plataforma. Sus clases representan las credenciales, roles (como Ganadero o Veterinario) y sesiones de los usuarios.
<img src="assets/class-diagrams/1-iam-classes.png">

#### 2. Profile Bounded Context
Gestiona la información personal y la configuración de los perfiles de usuario dentro del sistema, así como la información general de la ganadería. Contiene clases que modelan los datos de contacto y preferencias.
<img src="assets/class-diagrams/2-profile-classes.png">

#### 3. Livestock Bounded Context
Este Bounded Context abarca la gestión del inventario animal. Sus clases principales modelan a los animales individuales, sus características físicas, estado, raza y su agrupación en lotes para una gestión más eficiente.
<img src="assets/class-diagrams/3-livestock-classes.png">

#### 4. Veterinary Bounded Context
Se enfoca en la gestión de la salud y el historial clínico del ganado. Contiene clases que representan diagnósticos, tratamientos, vacunaciones y citas veterinarias, permitiendo un control sanitario riguroso.
<img src="assets/class-diagrams/4-veterinary-classes.png">

#### 5. Reproductive Bounded Context
Encargado de registrar el ciclo reproductivo del ganado. Incluye clases para modelar eventos como celos, inseminaciones, gestaciones y partos, facilitando la planificación y el seguimiento reproductivo.
<img src="assets/class-diagrams/5-reproductive-classes.png">

#### 6. Payments Bounded Context
Maneja la lógica de facturación, transacciones y suscripciones de la plataforma. Sus clases modelan los pagos realizados, los planes de suscripción y el historial de facturación de los usuarios.
<img src="assets/class-diagrams/6-payments-classes.png">

#### 7. Reports Bounded Context
Responsable de la recopilación y consolidación de datos. Sus clases estructuran la generación de reportes estadísticos, resúmenes de productividad y exportación de datos operativos y sanitarios para la toma de decisiones.
<img src="assets/class-diagrams/7-reports-classes.png">

#### 8. Notifications Bounded Context
Administra las comunicaciones con el usuario. Sus clases estructuran la configuración y el envío de alertas, recordatorios y notificaciones sobre eventos críticos (como tratamientos pendientes o citas).
<img src="assets/class-diagrams/8-notifications-classes.png">

## 4.8. Database Design

### 4.8.1. Database Diagrams

A continuación, se presentan los Database Diagrams para cada Bounded Context de la solución. Estos diagramas detallan las tablas, columnas, restricciones (como llaves primarias `PK` y foráneas `FK`) y las relaciones que permitirán la persistencia de los objetos del dominio en una base de datos relacional. 

Adicionalmente, al final de la sección se incluye una **vista general de la base de datos** utilizando diagrama UML, que integra todos los Bounded Contexts, dado que representan un esquema consolidado para la plataforma.

#### 1. Identity and Access Management (IAM)
Este esquema gestiona las credenciales de acceso, cuentas y roles. Las tablas principales incluyen la definición de roles y las cuentas de usuario, asegurando que la autenticación sea consistente y segura.
<img src="assets/database-diagrams/bd-identity-access-management.png">

#### 2. Profile Management
Se enfoca en almacenar los perfiles de los usuarios y su asociación con una cuenta del sistema. Permite guardar la información demográfica, de contacto y los datos de las ganaderías.
<img src="assets/database-diagrams/bd-profile-management.png">

#### 3. Livestock Management
Este esquema persiste toda la información relacionada con los animales, sus lotes, movimientos y planes de alimentación. Incluye tablas robustas que relacionan a los animales con sus padres (trazabilidad genealógica), su ubicación (lotes) y su dieta.
<img src="assets/database-diagrams/bd-livestock-management.png">

#### 4. Veterinary Health
Contiene las tablas necesarias para registrar las citas veterinarias, los historiales médicos, los diagnósticos y los tratamientos aplicados a los animales, incluyendo el catálogo de medicamentos.
<img src="assets/database-diagrams/bd-veterinary-health.png">

#### 5. Reproductive Management
Almacena la información del ciclo reproductivo de los animales, incluyendo las gestaciones, fechas estimadas de parto y las crías resultantes, enlazándose directamente con el registro de inventario de animales.
<img src="assets/database-diagrams/bd-reproductive-management.png">

#### 6. Payments
Gestiona el almacenamiento de las transacciones financieras. Sus tablas incluyen los pagos generados, transacciones asociadas a métodos de pago y los recibos de cobro por suscripciones o servicios veterinarios.
<img src="assets/database-diagrams/bd-payments.png">

#### 7. Reports and Analytics
Estructura la información para generar y compartir reportes. Relaciona quién generó el reporte, sobre qué animales o ganadería trata y con qué usuarios del sistema se han compartido los resultados.
<img src="assets/database-diagrams/bd-reports-analytics.png">

#### 8. Notifications
Persiste las notificaciones y alertas dirigidas a los usuarios. Su tabla principal registra el mensaje, el estado de lectura y el usuario destinatario.
<img src="assets/database-diagrams/bd-notifications.png">

#### Vista General de Base de Datos (Entity-Relationship)

Para integrar las relaciones consolidadas de todos los Bounded Contexts y comprender la estructura completa del sistema Vantara, presentamos el siguiente diagrama unificado modelado en UML (PlantUML).

<img src="assets/database-diagrams/db-general.png">
<div style="page-break-before: always;"></div>

<div style="page-break-before: always;"></div>

# Capítulo V: Product Implementation, Validation & Deployment

## 5.1. Software Configuration Management

### 5.1.1. Software Development Environment Configuration

#### Gestión del Proyecto
Para la coordinación del proyecto y el seguimiento del trabajo colaborativo se utilizaron plataformas de comunicación, almacenamiento y gestión ágil. El código fuente de la Landing Page y del informe se centralizó en una organización de GitHub. Las reuniones virtuales del equipo y coordinaciones diarias se realizaron mediante Discord y WhatsApp, mientras que la planificación y asignación de tareas se gestionó a través de GitHub Projects.

* **Coordinación de código y repositorios:** GitHub
* **Reuniones virtuales y syncs:** Discord
* **Comunicación diaria:** WhatsApp
* **Organización y seguimiento de tareas (Agile):** GitHub Projects

#### Gestión de Requerimientos
Durante la fase de análisis y estructuración de requerimientos, se empleó UXPressia para diseñar las User Personas, Mapas de Empatía e Impact Maps. Se utilizó Miro para la construcción de escenarios As-Is / To-Be y los tableros de Event Storming.

* **Diseño UX y Mapas de Impacto:** UXPressia
* **Event Storming y Escenarios:** Miro
* **Gestión de User Stories:** GitHub Projects

#### Diseño de Experiencia e Interfaz del Producto
Para la concepción visual de la Landing Page y la maquetación preliminar de las interfaces de la plataforma, el equipo empleó Figma. Se elaboraron wireframes y maquetas de alta fidelidad para validar la estructura visual, paleta de colores y la disposición de las secciones informativas antes de su codificación.

* **Diseño de Interfaz y Prototipado:** Figma

#### Desarrollo de Software
El desarrollo de la Landing Page responsiva se realizó utilizando tecnologías web estándar (HTML5, CSS3, JavaScript / Frameworks Web). El informe del proyecto se redactó en formato Markdown (.md). Para el desarrollo del código y del informe se emplearon editores e IDEs como Visual Studio Code, WebStorm e IntelliJ IDEA, administrados mediante JetBrains ToolBox para mantener la homogeneidad del entorno.

* **IDEs y Editores:** Visual Studio Code, WebStorm, IntelliJ IDEA
* **Gestor de IDEs:** JetBrains ToolBox

#### Documentación de Software
La documentación técnica del informe se gestionó en archivos Markdown (.md) sincronizados con el repositorio central del grupo en GitHub mediante la metodología Git Flow, asegurando un trabajo colaborativo ordenado.

#### Despliegue de Software
Para la publicación de la Landing Page como primer entregable accesible al público, se utilizó GitHub Pages, plataforma que permite el alojamiento continuo desde la rama principal del repositorio.

* **Landing Page:** GitHub Pages / Vercel

---

### 5.1.2. Source Code Management

#### Estructura de Ramas Git Flow
Para mantener un historial de cambios limpio y organizado en el repositorio de la Landing Page e Informe, el equipo aplicó el modelo Git Flow:

* `main`: Mantiene el código estable y listo para publicación final.
* `develop`: Rama de integración donde se unen las características desarrolladas antes de pasar a la versión final.
* `feature/*`: Ramas individuales creadas para desarrollar secciones específicas (ej. `feature/US001-landing-hero`, `feature/capitulo-5`).
* `hotfix/*`: Ramas de corrección rápida para solucionar observaciones de formato o visualización.

#### Versionado Semántico (Semantic Versioning)
Se aplica la nomenclatura **Semantic Versioning 2.0.0** (`MAJOR.MINOR.PATCH`):
* `1.0.0` $\rightarrow$ Release inicial completado para la Entrega 1 (Landing Page publicada e Informe finalizado).

#### Estándar de Commit (Conventional Commits)
El equipo adoptó el estándar Conventional Commits para registrar los avances:
* `feat:` Nueva sección o funcionalidad en la Landing Page (ej. `feat(landing): add contact form section`).
* `docs:` Cambios o avances en la documentación del informe (ej. `docs(cap5): add configuration management section`).
* `style:` Ajustes estéticos, CSS o formato Markdown.
* `fix:` Correcciones de errores visuales o enlaces rotos.

---

### 5.1.3. Source Code Style Guide & Conventions

Se estableció el uso del idioma inglés para las clases CSS, identificadores y nombres de archivos de la Landing Page a fin de preservar estándares de desarrollo profesional.

#### Convenciones de Código Web (HTML5 / CSS3)
* **Nombres de etiquetas y atributos:** Siempre en minúsculas.
* **Archivos y carpetas:** Formato `kebab-case` (ej. `landing-style.css`, `hero-banner.png`).
* **Clases e Identificadores CSS:** Formato `kebab-case` descriptivo (ej. `.navbar-container`, `#contact-form`).
* **Atributos accesibles:** Inclusión obligatoria de atributos `alt` en imágenes y sintaxis semántica (`<header>`, `<section>`, `<footer>`).

---

### 5.1.4. Software Deployment Configuration

#### Despliegue de la Landing Page
1. Verificación de maquetación responsiva en navegador mediante herramientas de inspección web.
2. Fusión de los cambios validados en la rama `develop` hacia la rama `main` mediante Pull Request.
3. Activación de GitHub Pages desde la configuración del repositorio (`Settings > Pages`), estableciendo la rama `main` como origen de despliegue.
4. Generación automática del enlace público por parte de GitHub Pages y verificación de navegación activa.

---

## 5.2. Landing Page, Services & Applications Implementation

### 5.2.1. Sprint 1

#### 5.2.1.1. Sprint Planning 1

| Campo | Detalle |
| :--- | :--- |
| **Sprint #** | Sprint 1 |
| **Date** | 2026-05-05 |
| **Time** | 07:00 PM |
| **Location** | Reunión virtual mediante Discord |
| **Prepared By** | Meza Tataje, David |
| **Attendees** | Linares Rodríguez, Franco Orlando / Ayllon Pauccar, Juan David / Taza Curay, Eduardo Miguel / Asmat Alminco, Martin / Meza Tataje, David |
| **Sprint 0 Review Summary** | No aplica. Corresponde al primer Sprint del proyecto, por lo que no existe un sprint anterior del cual reportar resultados. |
| **Sprint 0 Retrospective Summary** | No aplica. Al ser el Sprint inicial, el equipo realizó una reunión de Kickoff donde se definieron los acuerdos de trabajo, herramientas de comunicación, convenciones de código (Git Flow y Conventional Commits) y la distribución inicial de responsabilidades entre los integrantes. |
| **Sprint 1 Goal** | Diseñar, desarrollar, verificar y desplegar la Landing Page completa y responsiva de Hatarium, e implementar la documentación técnica de los Capítulos I al V del informe para el primer entregable (TB1). |
| **Sprint 1 Velocity** | 12 Story Points |
| **Sum of Story Points** | 12 |

---

#### 5.2.1.2. Aspect Leaders and Collaborators

| Integrante | Rol / Aspecto Líder | Responsabilidades Principales en Sprint 1 |
| :--- | :--- | :--- |
| **Meza Tataje, David** | Team Lead / Frontend Developer | Coordinación del Sprint 1, maquetación CSS/HTML responsiva del Header y Navbar de la Landing Page, y redacción de los Capítulos III y V del informe. |
| **Linares Rodríguez, Franco Orlando** | Frontend Developer / QA | Desarrollo de las secciones Hero y About Us de la Landing Page, elaboración de pruebas Gherkin y redacción del Capítulo I del informe. |
| **Ayllon Pauccar, Juan David** | UX/UI Lead / Frontend Developer | Prototipado en Figma, maquetación de la sección de Funcionalidades y Servicios en la Landing Page, y redacción del Capítulo II del informe. |
| **Taza Curay, Eduardo Miguel** | Frontend Developer / Requirements | Desarrollo de la sección de Contacto, formulario web con validaciones UI, y estructuración de Historias de Usuario y Event Storming. |
| **Asmat Alminco, Martin** | DevOps / Software Architect | Implementación del Footer, configuración del repositorio GitHub (Git Flow), despliegue en GitHub Pages y redacción del Capítulo IV del informe. |

---

#### 5.2.1.3. Sprint Backlog 1

En este primer Sprint, el trabajo del equipo se dividió de manera equitativa entre la maquetación responsiva de la Landing Page de Hatarium y la elaboración técnica de la documentación del informe (Capítulos I al V):

| US / TS / Task ID | Título | Descripción de Tarea | Estimación (Horas) | Integrante Asignado | Estado |
| :--- | :--- | :--- | :---: | :--- | :---: |
| **US001 / CC01** | Header y Navbar Responsivos | Maquetación y estilos responsive del encabezado y menú de navegación. | 4 | Meza Tataje, David | Done |
| **US001 / CC02** | Sección Hero & About Us | Maquetación visual de la sección principal y presentación de la empresa. | 4 | Linares Rodríguez, Franco Orlando | Done |
| **US002 / CC03** | Sección de Servicios y Producto | Maquetación de tarjetas informativas con las funcionalidades del SaaS. | 3 | Ayllon Pauccar, Juan David | Done |
| **US003 / CC04** | Sección de Contacto | Maquetación de la sección informativa de canales de comunicación. | 2 | Taza Curay, Eduardo Miguel | Done |
| **US004 / CC05** | Formulario de Contacto UI | Desarrollo de la interfaz del formulario y validaciones en tiempo real. | 3 | Taza Curay, Eduardo Miguel | Done |
| **TS001 / CC06** | Footer & Enlaces Sociales | Maquetación del pie de página y enlaces a redes de la plataforma. | 2 | Asmat Alminco, Martin | Done |
| **TS001 / CC07** | Despliegue en GitHub Pages | Configuración del pipeline de despliegue continuo desde la rama `main`. | 2 | Asmat Alminco, Martin | Done |
| **DOC01** | Informe Capítulo I | Introducción, problema, objetivos, justificación y restricciones. | 5 | Linares Rodríguez, Franco Orlando | Done |
| **DOC02** | Informe Capítulo II | Análisis del dominio, entrevistas, User Personas, Empathy Maps. | 6 | Ayllon Pauccar, Juan David | Done |
| **DOC03** | Informe Capítulo III | Impact Mapping, Event Storming, 43 US + 15 TS y Product Backlog. | 8 | Meza Tataje, David / Taza Curay, Eduardo M. | Done |
| **DOC04** | Informe Capítulo IV | Arquitectura de Software, Estilo de Arquitectura y Vista de Contexto C4. | 6 | Asmat Alminco, Martin | Done |
| **DOC05** | Informe Capítulo V | Configuration Management, Sprint Planning 1 y Evidencias de Sprint. | 5 | Meza Tataje, David | Done |

---

#### 5.2.1.4. Development Evidence for Sprint Review

Durante el Sprint 1 se establecieron los repositorios centrales del proyecto en GitHub:
* **Repositorio del Informe:** `https://github.com/upc-pre-202620-1asi0729-7800-vantara/vantara-report`
* **Repositorio de la Landing Page:** `https://github.com/upc-pre-202620-1asi0729-7800-vantara/vantara-website`

---

#### 5.2.1.5. Execution Evidence for Sprint Review

Durante el Sprint 1 se implementaron y ejecutaron satisfactoriamente las evidencias de software correspondientes a la **Landing Page de Hatarium**, abarcando la maquetación interactiva, la navegabilidad y la validación de interfaz:

* **Landing Page de Hatarium (US001, US002, US003):**
  Se desarrolló la landing page completa incorporando las secciones principales: *Hero / Inicio*, *About Us / Nosotros*, *Services & Product / Funcionalidades*, *About the Team / Equipo* y *Contact / Contacto*. La plataforma es totalmente responsiva y permite la navegación fluida entre secciones mediante desplazamiento suave (*scroll suave*), facilitando que los visitantes, ganaderos y médicos veterinarios conozcan la propuesta de valor del SaaS antes del lanzamiento del panel web.

* **Formulario de Contacto (US004):**
  Se implementó la interfaz del formulario de contacto con validaciones en tiempo real en el frontend. El sistema detecta automáticamente campos obligatorios vacíos (nombre, correo electrónico, mensaje) y formatos de correo inválidos, desplegando mensajes de alerta descriptivos. Al completar el envío correctamente, la interfaz muestra una notificación de confirmación para el usuario.

  <td><p align="center"><img src="assets/imagenes-caratula/img-landing.png" alt="deploy-landing" width="70%"></p></td>




---

#### 5.2.1.6. Services Documentation Evidence for Sprint Review

#### 5.2.1.7. Software Deployment Evidence for Sprint Review

Durante el Sprint 1 se realizó el despliegue de la **Landing Page de Hatarium** como el primer entregable público de la plataforma SaaS.

* **Plataforma utilizada:** GitHub Pages
* **Pasos realizados para el despliegue:**
  1. Se desarrolló la landing page en el repositorio central de la organización `upc-pre-202620-1asi0729-7800-vantara`.
  2. Se configuró GitHub Pages desde la sección `Settings > Pages` del repositorio, seleccionando la rama `main` como fuente de publicación.
  3. GitHub Pages procesó los archivos estáticos y generó automáticamente la URL pública del sitio.
  4. Se realizó la verificación funcional accediendo a la URL generada desde distintos navegadores y dispositivos móviles para validar el diseño responsivo y la navegación.

* **URL de la Landing Page:** `https://upc-pre-202620-1asi0729-7800-vantara.github.io/vantara-website/`

#### 5.2.1.8. Team Collaboration Insights during Sprint

Durante el Sprint 1, el equipo mantuvo una comunicación fluida y organizada para asegurar el cumplimiento simultáneo del desarrollo de la Landing Page y la consolidación del informe del proyecto:

##### Project Management
* **Discord:** Canal principal para reuniones diarias (Daily Standups), sesiones de pair-programming para la Landing Page y resolución de dudas sobre la documentación.
* **Google Meet:** Plataforma utilizada para las reuniones formales de Sprint Planning 1, revisión del avance y retrospectiva del primer hito (TB1).
* **WhatsApp:** Medio de comunicación rápida para alertas y coordinación inmediata entre integrantes.
* **GitHub Projects:** Herramienta utilizada para la gestión ágil del tablero Kanban del Sprint 1, control de estados (*To Do*, *In Process*, *Done*) y asignación de tareas por integrante.

##### Source Code Management
Se utilizó **GitHub** como repositorio centralizado bajo la organización del equipo. Se siguió el modelo **Git Flow**, creando ramas de trabajo de tipo `feature/` vinculadas a cada sección del informe o componente de la Landing Page, aplicando estrictamente el estándar de **Conventional Commits** (`feat:`, `docs:`, `style:`, `fix:`).

##### Distribución del trabajo por integrante:

| Integrante | Tareas Principales en Sprint 1 |
| :--- | :--- |
| **Linares Rodríguez, Franco Orlando** | Maquetación de la sección Hero y About Us de la Landing Page; redacción del Capítulo I del informe y diseño de criterios de aceptación Gherkin. |
| **Ayllon Pauccar, Juan David** | Maquetación de la sección de Funcionalidades y Servicios; diseño del prototipo interactivo en Figma y redacción del Capítulo II (Análisis de Dominio). |
| **Taza Curay, Eduardo Miguel** | Implementación de la sección de Contacto y formulario web con validaciones UI; apoyo en el diseño del Event Storming y Product Backlog (Capítulo III). |
| **Asmat Alminco, Martin** | Maquetación del Footer y componentes de pie de página; configuración del repositorio central, Git Flow, despliegue en GitHub Pages y redacción del Capítulo IV (Arquitectura). |
| **Meza Tataje, David** | Coordinación del Sprint 1; maquetación y estilos CSS responsivos del Header y Navbar de la Landing Page; redacción y estructuración técnica del Capítulo III y Capítulo V del informe. |

### 5.2.2. Sprint 2

#### 5.2.2.1. Sprint Planning 2

| Campo | Detalle |
| :--- | :--- |
| **Sprint #** | Sprint 2 |
| **Date** | 2026-10-1 |
| **Time** | 08:00 PM |
| **Location** | Reunión virtual mediante Discord |
| **Prepared By** | Meza Tataje, David |
| **Attendees** | Linares Rodríguez, Franco Orlando / Ayllon Pauccar, Juan David / Taza Curay, Eduardo Miguel / Asmat Alminco, Martin / Meza Tataje, David |
| **Sprint 1 Review Summary** | Durante el Sprint 1 se entregó satisfactoriamente la Landing Page completa y responsiva de Hatarium desplegada en GitHub Pages, junto con la documentación técnica inicial correspondiente a los Capítulos I al V del informe. |
| **Sprint 1 Retrospective Summary** | El equipo mantuvo una sólida coordinación mediante Discord. Se identificó la necesidad de estandarizar las convenciones de arquitectura en Angular (Componentes Standalone, Signals y RxJS), estructurar la API simulada en `hatarium-db.json` con relaciones íntegras y unificar el flujo de trabajo en Git Flow con nombres de ramas estandarizados por Bounded Context. |
| **Sprint 2 Goal** | Desarrollar, integrar y desplegar la primera versión funcional (v1.0) de la aplicación Web Frontend en Angular, implementando las interfaces y lógica de negocio de los Bounded Contexts de IAM, Livestock Management, Veterinary & Health, Reproductive Management, Notifications, Payments, Profile Management y Reports & Analytics. |
| **Sprint 2 Velocity** | 60 Story Points |
| **Sum of Story Points** | 60 |

---

#### 5.2.2.2. Aspect Leaders and Collaborators

| Integrante | Rol / Bounded Contexts Asignados | Responsabilidades Principales en Sprint 2 |
| :--- | :--- | :--- |
| **Meza Tataje, David** | Team Lead / Bounded Context Leader | Liderazgo del Bounded Context de **Veterinary and Health** y co-liderazgo de **Reports and Analytics**. Desarrollo de las vistas de citas médicas con filtros por origen (*RANCHER_REQUEST* y *TECHNICAL_VISIT*), ficha de detalle de cita, registro de diagnóstico clínico (US033), prescripción de tratamiento (US034) y carnet de vacunas. |
| **Linares Rodríguez, Franco Orlando** | Frontend Developer / Bounded Context Leader | Liderazgo del Bounded Context de **Livestock Management** y co-liderazgo de **Reports and Analytics**. Desarrollo del CRUD de bovinos (alta, edición, estado de salud), gestión de lotes/corrales y consolidación de reportes de rendimiento ganadero. |
| **Ayllon Pauccar, Juan David** | UX/UI Lead / Bounded Context Leader | Liderazgo del Bounded Context de **Payments** y co-liderazgo de **Reproductive Management**. Desarrollo del flujo de suscripciones, historial de pagos, pasarela simulada y registro de gestaciones/partos. |
| **Asmat Alminco, Martin** | DevOps / Bounded Context Leader | Liderazgo del Bounded Context de **IAM (Identity & Access Management)** y co-liderazgo de **Reproductive Management**. Desarrollo de inicio de sesión, registro de usuarios, guardias de autenticación JWT y seguimiento reproductivo del ganado. |
| **Taza Curay, Eduardo Miguel** | Frontend Developer / Bounded Context Leader | Liderazgo del Bounded Context de **Notifications** y co-liderazgo de **Profile Management**. Desarrollo del centro de notificaciones (alertas sanitarias y recordatorios) y gestión del perfil del usuario ganadero/veterinario. |

---

#### 5.2.2.3. Sprint Backlog 2

| US / TS / Task ID | Bounded Context | Título / Descripción de Tarea | Estimación (Horas) | Integrante Asignado | Estado |
| :--- | :--- | :--- | :---: | :--- | :---: |
| **US006 / CC08** | IAM | Pantalla e interfaz de Inicio de Sesión y autenticación con credenciales. | 4 | Asmat Alminco, Martin | Done |
| **US005 / CC09** | IAM | Registro de nuevos usuarios y selección de rol (*RANCHER* / *VETERINARIAN*). | 4 | Asmat Alminco, Martin | Done |
| **US008, US009, US010 / CC10** | Livestock | Vista de catálogo y registro individual de bovinos (arete, raza, peso, lote). | 5 | Linares Rodríguez, Franco Orlando | Done |
| **US012, US013 / CC11** | Livestock | Módulo de gestión y transferencia de bovinos entre Lotes / Corrales. | 4 | Linares Rodríguez, Franco Orlando | Done |
| **US025 / CC12** | Veterinary & Health | Dashboard de citas veterinarias con filtrado por origen (*Ganadero* vs *Visita Técnica*). | 6 | Meza Tataje, David | Done |
| **US032, US024 / CC13** | Veterinary & Health | Formulario dedicado para agendar nuevas Citas / Visitas Técnicas de campo. | 4 | Meza Tataje, David | Done |
| **US033 / CC14** | Veterinary & Health | Vista interactiva de Registro de Diagnóstico Clínico y nivel de gravedad. | 5 | Meza Tataje, David | Done |
| **US034 / CC15** | Veterinary & Health | Vista de Prescripción de Tratamiento Médico y dosificación de fármacos. | 4 | Meza Tataje, David | Done |
| **US035 / CC16** | Veterinary & Health | Formulario y carnet de Registro de Vacunas Aplicadas (*External Data DTO*). | 4 | Meza Tataje, David | Done |
| **US036, US037, US038 / CC17** | Reproductive | Módulo de monitoreo de gestaciones, fechas probables de parto y secado. | 5 | Ayllon Pauccar, Juan David / Asmat Alminco, M. | Done |
| **US041, US042 / CC18** | Payments | Pantalla de planes de suscripción SaaS, historial de pagos y facturación. | 4 | Ayllon Pauccar, Juan David | Done |
| **US031 / CC19** | Notifications | Centro de alertas sanitarias en tiempo real y recordatorios de vacunas/citas. | 4 | Taza Curay, Eduardo Miguel | Done |
| **US043 / CC20** | Profile | Gestor de perfil de usuario, datos personales y preferencias de cuenta. | 3 | Taza Curay, Eduardo Miguel | Done |
| **US027, US028, US030 / CC21** | Reports & Analytics | Dashboard consolidado con reportes productivos, sanitarios y exportación PDF. | 6 | Linares Rodríguez, Franco / Meza Tataje, David | Done |

---

#### 5.2.2.4. Development Evidence for Sprint Review

Durante el Sprint 2 se desarrolló e integró la aplicación Web Frontend utilizando el ecosistema moderno de Angular 22:

* **Repositorio Frontend Web Application:** `https://github.com/upc-pre-202620-1asi0729-7800-vantara/hatarium-frontend`
* **Herramientas de Desarrollo:**
  * **Visual Studio Code & WebStorm:** IDEs principales para el desarrollo en TypeScript, HTML5 y CSS3.
  * **Angular CLI & Angular Material:** Framework web basado en arquitectura de componentes standalone, Signal Stores para manejo de estado reactivo y Angular Material para componentes UI.
  * **JSON Server:** Servidor de Fake API REST montado sobre la estructura de datos `hatarium-db.json` para la simulación de persistencia de datos en tiempo real.

---

#### 5.2.2.5. Execution Evidence for Sprint Review

Se implementaron y ejecutaron satisfactoriamente las vistas y los flujos interactivos de la primera versión de la aplicación Web Frontend de Hatarium. Las siguientes capturas muestran las pantallas disponibles de cada Bounded Context:

* **IAM & Profile Management (Asmat Alminco, Martin / Taza Curay, Eduardo Miguel):**
  Se implementó el inicio de sesión con validación de credenciales y acceso según el rol del usuario (*Administrador*, *Ganadero* o *Veterinario*). La vista de perfil permite consultar y actualizar los datos personales y las preferencias de la cuenta.

  <p align="center"><img src="assets/imagenes-caratula/home-view.png" alt="Panel principal de Hatarium" width="75%"></p>
  <p align="center"><img src="assets/imagenes-caratula/profile-view.png" alt="Perfil y configuración del usuario" width="75%"></p>

* **Livestock Management (Linares Rodríguez, Franco Orlando):**
  El catálogo permite consultar los bovinos registrados y sus datos principales, como arete, nombre, lote, sexo, raza, peso y estado. También presenta el resumen de animales distribuidos en los lotes de la hacienda.

  <p align="center"><img src="assets/imagenes-caratula/livestock-view.png" alt="Catálogo de ganado y lotes" width="75%"></p>

* **Veterinary and Health (Meza Tataje, David):**
  El flujo contempla cinco vistas conectadas: (1) tablero de citas solicitadas por los ganaderos, con indicadores, búsqueda, filtros e historial; (2) formulario para registrar una solicitud de cita veterinaria; (3) detalle de la cita y del bovino atendido; (4) registro de síntomas, causas probables y gravedad del diagnóstico (US033); y (5) prescripción de tratamientos (US034) y registro de vacunas. La captura muestra el tablero de citas y su seguimiento.

  <p align="center"><img src="assets/imagenes-caratula/apoinmets-view.png" alt="Tablero de citas solicitadas por ganaderos" width="75%"></p>

* **Reproductive Management (Ayllon Pauccar, Juan David / Asmat Alminco, Martin):**
  La vista resume el estado reproductivo del ganado, las vacas preñadas y los próximos partos, y permite consultar los eventos reproductivos registrados.

  <p align="center"><img src="assets/imagenes-caratula/reproduction-view.png" alt="Seguimiento reproductivo y próximos eventos" width="75%"></p>

* **Payments (Ayllon Pauccar, Juan David):**
  Se implementó la consulta de planes de suscripción, el historial de transacciones y los estados de pago. No se adjuntó una captura específica de este módulo entre las imágenes disponibles.

* **Feeding:**
  La vista organiza los planes alimentarios por lote e informa raciones diarias, frecuencia y alimentos utilizados para el ganado.

  <p align="center"><img src="assets/imagenes-caratula/feeding-view.png" alt="Planes alimentarios por lote" width="75%"></p>

* **Notifications & Reports (Taza Curay, Eduardo / Linares, Franco / Meza, David):**
  El centro de notificaciones reúne avisos y recordatorios de actividad ganadera. El panel de reportes permite seleccionar información y filtros para consultar métricas del ganado y de la alimentación.

  <p align="center"><img src="assets/imagenes-caratula/notifications.png" alt="Centro de notificaciones" width="75%"></p>
  <p align="center"><img src="assets/imagenes-caratula/report-view.png" alt="Panel de reportes y analíticas" width="75%"></p>

---

#### 5.2.2.6. Services Documentation Evidence for Sprint Review

Durante el Sprint 2 se estructuró la API simulada utilizando `json-server` para respaldar las operaciones HTTP (GET, POST, PUT, DELETE) de la aplicación frontend. La base de datos orientada a colecciones `hatarium-db.json` expone los siguientes recursos REST:

* **`/accounts` & `/users`:** Gestión de cuentas, roles e información de perfil.
* **`/animals` & `/lots`:** Colecciones de ganado y lotes de la hacienda.
* **`/appointments`:** Registro de citas médicas con atributos de origen (`RANCHER_REQUEST` y `TECHNICAL_VISIT`), estado y fecha programada.
* **`/appointmentAnimals`:** Relación asociativa entre citas y bovinos evaluados.
* **`/medicalRecords`:** Historias clínicas y diagnósticos registrados durante la atención in situ.
* **`/treatments`:** Prescripciones médicas, dosis y frecuencias de medicamentos.
* **`/vaccines`:** Carnet de vacunación preventiva aplicada a los animales.
* **`/notifications` & `/payments`:** Alertas del sistema e historial de pagos.

---

#### 5.2.2.7. Software Deployment Evidence for Sprint Review

Durante el Sprint 2 se realizó el despliegue de la primera versión pública de la aplicación Web Frontend de Hatarium.

* **Plataforma utilizada:** Vercel / GitHub Pages
* **Pasos realizados para el despliegue:**
  1. Integración de la rama `main` del repositorio `hatarium-frontend` con la plataforma de despliegue continuo.
  2. Configuración del comando de compilación de producción (`npm run build`).
  3. Despliegue de los activos compilados en el entorno de producción y verificación de rutas SPA mediante la configuración de reescritura de URLs (`vercel.json`).
  4. Ejecución del servidor `json-server` para la persistencia de datos remota.

* **URL de la Aplicación Web Frontend:** `https://upc-pre-202620-1asi0729-7800-vantara.github.io/vantara-webapp/` (GitHub Pages / Render)

---

#### 5.2.2.8. Team Collaboration Insights during Sprint

Durante el Sprint 2, el equipo aplicó metodologías ágiles de trabajo colaborativo para garantizar la integración fluida entre los distintos Bounded Contexts:

##### Project Management
* **Discord:** Canal de comunicación diaria para Daily Standups, revisión de la estructura de componentes en Angular y sesiones de pair-programming.
* **Google Meet:** Reuniones semanales para la revisión de avance del Sprint 2, demostración de software funcional (Sprint Review) y retrospectiva.
* **GitHub Projects:** Tablero Kanban para el seguimiento de tareas por estado (*To Do*, *In Process*, *To Review*, *Done*) y control de los Story Points completados.

##### Source Code Management
Se utilizó **GitHub** aplicando estrictamente **Git Flow**. Cada desarrollador trabajó en ramas específicas nombradas según su módulo (ej. `feature/veterinary-and-health`, `feature/livestock-management`, `feature/iam`), realizando commits estructurados bajo el estándar de **Conventional Commits** (`feat:`, `fix:`, `docs:`, `style:`).

##### Distribución del trabajo por integrante en el Sprint 2:

| Integrante | Tareas Principales en Sprint 2 |
| :--- | :--- |
| **Linares Rodríguez, Franco Orlando** | Desarrollo del Bounded Context de **Livestock Management** (CRUD de animales y lotes); co-desarrollo del módulo de **Reports and Analytics**. |
| **Ayllon Pauccar, Juan David** | Desarrollo del Bounded Context de **Payments** (planes de suscripción y facturación); co-desarrollo de **Reproductive Management**. |
| **Meza Tataje, David** | Coordinación del Sprint 2; desarrollo completo del Bounded Context de **Veterinary and Health** (citas, diagnóstico, tratamiento, vacunas) y co-desarrollo de **Reports and Analytics**. |
| **Asmat Alminco, Martin** | Desarrollo del Bounded Context de **IAM** (login, registro, guardias JWT); co-desarrollo de **Reproductive Management** y configuración de despliegue. |
| **Taza Curay, Eduardo Miguel** | Desarrollo del Bounded Context de **Notifications** (centro de alertas sanitarias) y desarrollo del módulo de **Profile Management**. |

### 5.2.3. Sprint 3

#### 5.2.3.1. Sprint Planning 3

| Campo | Detalle |
| :--- | :--- |
| **Sprint #** | Sprint 3 |
| **Date** | 2026-10-20 |
| **Time** | 08:00 PM |
| **Location** | Reunión virtual mediante Discord |
| **Prepared By** | Meza Tataje, David |
| **Attendees** | Linares Rodríguez, Franco Orlando / Ayllon Pauccar, Juan David / Taza Curay, Eduardo Miguel / Asmat Alminco, Martin / Meza Tataje, David |
| **Sprint 2 Review Summary** | Durante el Sprint 2 (TB1) se implementó y desplegó la primera versión funcional (v1.0) de la aplicación Web Frontend en Angular 22 respaldada por una API simulada con `json-server` (`server/db.json`), obteniendo una evaluación docente de 14.00/20 en la que se destacó la Landing Page y el avance de interfaces, señalando la necesidad de demostrar el proceso sanitario de principio a fin con persistencia real, validaciones y control de permisos por rol. |
| **Sprint 2 Retrospective Summary** | El equipo analizó las observaciones de la evaluación TB1 y acordó: (1) priorizar el desarrollo del Backend RESTful en Java/Spring Boot con base de datos relacional para los contextos críticos (*IAM*, *Livestock Management*, *Veterinary & Health* y *Notifications*), (2) implementar pruebas verificables de flujo completo, validaciones de error y permisos por rol (`RANCHER` vs. `VETERINARIAN`), y (3) documentar los servicios en Swagger UI con una guía reproducible para el evaluador. |
| **Sprint 3 Goal** | Implementar, documentar en Swagger UI y desplegar en la nube el Backend RESTful en Java con Spring Boot (Clean Architecture y DDD), migrando la persistencia desde `json-server` hacia una base de datos relacional con seguridad JWT/roles, y validar de principio a fin el flujo sanitario entre Ganadero y Veterinario. |
| **Sprint 3 Velocity** | 52 Story Points |
| **Sum of Story Points** | 52 |

##### Tabla de Mejora Continua (Levantamiento de Observaciones TB1)

En atención a las recomendaciones del reporte de evaluación TB1 (Secciones 4.6 y 7), se detalla la trazabilidad de acciones ejecutadas durante el Sprint 3:

| Observación Identificada en TB1 | Acción Realizada en Sprint 3 | Evidencia Documentada | Estado |
| :--- | :--- | :--- | :---: |
| **Prueba no reproducible y falta de cuentas de prueba (Sec. 4.1)** | Se habilitaron usuarios semilla (`RANCHER` y `VETERINARIAN`) en Spring Boot y se documentó la secuencia paso a paso de ejecución y migración desde `json-server`. | Sección `5.2.3.6` (Guía de Prueba Reproducible y Cuentas de Acceso). | Resuelto |
| **Falta de trazabilidad entre historia, responsable y funcionalidad comprobada (Sec. 4.2)** | Se priorizaron historias críticas de backend/integración vinculando cada `TS`/`US` con su endpoint REST, responsable y criterio de aceptación verificado, diferenciando lo implementado de lo pendiente. | Sección `5.2.3.3` (Sprint Backlog 3 con estado de alcance). | Resuelto |
| **Proceso sanitario incompleto sin validaciones de error ni permisos (Sec. 4.4 y 5.2)** | Se implementaron y probaron los Escenarios A (flujo sanitario completo), B (rechazo de datos inválidos, duplicados y acceso no autorizado `401`/`403`) y C (actualización de alertas pendientes). | Sección `5.2.3.5` (Testing Suite Evidence – Escenarios A, B y C). | Resuelto |
| **Evidencia colaborativa limitada a capturas aisladas (Sec. 4.5)** | Se documentaron las ramas `feature/*`, Pull Requests y commits verificables de los 5 integrantes en los repositorios `vantara-backend` y `vantara-webapp`. | Sección `5.2.3.4` y `5.2.3.9` (Historial de commits y distribución). | Resuelto |
| **Inconsistencia en enlaces y diferenciación entre logros y propuestas (Sec. 4.7)** | Se corrigieron los enlaces oficiales de la organización `upc-pre-202620-1asi0729-7800-vantara` y se separaron explícitamente los módulos en producción de los complementarios. | Sección `5.2.3.3`, `5.2.3.4` y `5.2.3.8`. | Resuelto |

---

#### 5.2.3.2. Aspect Leaders and Collaborators

| Integrante | Rol / Bounded Contexts Asignados | Responsabilidades Principales en Sprint 3 (Backend & Integración) |
| :--- | :--- | :--- |
| **Meza Tataje, David** | Team Lead / Scrum Master / Bounded Context Leader | Coordinación del Sprint 3. Diseño e implementación en Spring Boot del núcleo **Veterinary & Health** (entidades JPA, reglas de dominio, comandos y controladores REST de citas `RANCHER_REQUEST`/`TECHNICAL_VISIT`, diagnósticos, tratamientos y vacunas), integración con Angular, pruebas E2E del flujo clínico y co-desarrollo del Bounded Context **Reports & Analytics**. |
| **Linares Rodríguez, Franco Orlando** | Scrum Member / Bounded Context Leader | Implementación en Spring Boot del Bounded Context **Livestock Management** (endpoints REST CRUD de bovinos y lotes con validación de identificador único por hato y aislamiento por `rancherId`) y co-desarrollo de **Reports & Analytics**. |
| **Asmat Alminco, Martin** | Product Owner / DevOps / Bounded Context Leader | Configuración base del proyecto Spring Boot, implementación de **IAM** (Spring Security, generación/validación de tokens JWT, control de acceso por rol `RANCHER`/`VETERINARIAN`), co-desarrollo de **Reproductive Management** y despliegue continuo en la nube. |
| **Taza Curay, Eduardo Miguel** | Scrum Member / Bounded Context Leader | Implementación en Spring Boot de **Notifications & Scheduling** (generación de recordatorios sanitarios y transición de estado al completarse una atención) y **Profile Management**. |
| **Ayllon Pauccar, Juan David** | Scrum Member / Bounded Context Leader | Implementación en Spring Boot de **Payments** (planes SaaS e historial de facturación) y co-desarrollo de **Reproductive Management** (registro de servicios y cálculo de fecha probable de parto). |

---

#### 5.2.3.3. Sprint Backlog 3

Siguiendo la recomendación de priorización de la evaluación TB1, el Sprint Backlog 3 se estructuró enfocándose primero en los **Bounded Contexts críticos** (*IAM*, *Livestock Management*, *Veterinary & Health* y *Notifications*) y posteriormente en los módulos complementarios, distinguiendo con precisión lo implementado y verificado en producción de lo que permanece en alcance complementario:

| Technical / User Story ID | Bounded Context | Tarea Backend / Integración y Endpoint Asociado | Est. (Horas) | Responsable | Alcance / Estado |
| :--- | :--- | :--- | :---: | :--- | :---: |
| **TS003** *(US005)* | IAM *(Crítico)* | Endpoint `POST /api/v1/authentication/sign-up` con encriptación BCrypt y guardias de autorización por rol en rutas protegidas. | 4 | Asmat Alminco, Martin | Implementado y Verificado (**Done**) |
| **TS004** *(US006)* | IAM *(Crítico)* | Configuración de Spring Security, filtro JWT y endpoint `POST /api/v1/authentication/sign-in` con emisión de rol (`RANCHER` / `VETERINARIAN`). | 6 | Asmat Alminco, Martin | Implementado y Verificado (**Done**) |
| **TS005, TS006, TS007** *(US008–US013)* | Livestock *(Crítico)* | Endpoints REST CRUD (`/api/v1/animals`, `/api/v1/lots`) con validación de arete único por ganadero y persistencia en BD relacional. | 6 | Linares Rodríguez, Franco Orlando | Implementado y Verificado (**Done**) |
| **TS005** *(US032, US024–US026)* | Veterinary & Health *(Crítico)* | Endpoints REST (`/api/v1/appointments`) soportando origen `RANCHER_REQUEST` y `TECHNICAL_VISIT`, vinculados a `animalId` existente. | 6 | Meza Tataje, David | Implementado y Verificado (**Done**) |
| **TS006** *(US033, US034)* | Veterinary & Health *(Crítico)* | Endpoints REST (`/api/v1/medical-records`, `/api/v1/treatments`) con validación de rol `VETERINARIAN` y actualización de estado de cita. | 6 | Meza Tataje, David | Implementado y Verificado (**Done**) |
| **TS007** *(US035, US029)* | Veterinary & Health *(Crítico)* | Endpoints REST (`/api/v1/vaccines`) con validación anti-duplicados, trazabilidad de profesional y consulta de historial por el ganadero. | 5 | Meza Tataje, David | Implementado y Verificado (**Done**) |
| **TS011** *(US031)* | Notifications *(Crítico)* | Endpoints REST (`/api/v1/notifications`) para alertas sanitarias pendientes y cierre automático al completarse la cita/vacuna. | 5 | Taza Curay, Eduardo Miguel | Implementado y Verificado (**Done**) |
| **TS015** *(US043)* | Profile | Endpoints REST (`/api/v1/profiles`) para actualización de datos de contacto y preferencias del productor/veterinario. | 3 | Taza Curay, Eduardo Miguel | Implementado y Verificado (**Done**) |
| **TS012, TS013** *(US036–US040)* | Reproductive *(Complementario)* | Endpoints REST (`/api/v1/reproductive-records`) para seguimiento gestacional y fechas estimadas de parto. | 4 | Ayllon Pauccar, Juan / Asmat Alminco, Martin | Implementado (**Done** – Flujo base) |
| **TS014** *(US041, US042)* | Payments *(Complementario)* | Endpoints REST (`/api/v1/subscriptions`, `/api/v1/payments`) para registro de planes SaaS e historial de comprobantes. | 4 | Ayllon Pauccar, Juan David | Implementado (**Done** – Flujo base) |
| **TS010** *(US027, US028, US030)* | Reports *(Complementario)* | Endpoint `GET /api/v1/reports/summary` con conteos reales desde BD (exportación avanzada PDF/Excel queda como mejora futura). | 3 | Linares Rodríguez, Franco / Meza Tataje, David | Implementado (**Done** – KPIs reales) |


---

#### 5.2.3.4. Development Evidence for Sprint Review

Durante el Sprint 3 se desarrolló el Backend RESTful en Java/Spring Boot y se integró con la aplicación Web Frontend en Angular 22, sustituyendo la API simulada (`json-server`) por persistencia relacional real en la nube (AWS + MySQL):

**Software Development:**

* **IntelliJ IDEA:** Entorno de desarrollo integrado (IDE) utilizado para implementar, depurar y compilar el Backend en Java 27 con Spring Boot y Maven.
* **WebStorm & Visual Studio Code:** IDEs empleados para actualizar los `ApiClients` de Angular, configurar el `HttpInterceptor` de JWT y conectar los Signal Stores con los endpoints productivos.
* **GitHub:** Plataforma de control de versiones colaborativo bajo la organización oficial `upc-pre-202620-1asi0729-7800-vantara`.
* **Swagger UI (OpenAPI 3) & Postman:** Herramientas utilizadas para documentar y probar los contratos RESTful, códigos de respuesta HTTP y seguridad por Bearer Token.

**Source Code Management (Repositorios Oficiales):**

* **Repositorio del Informe:** `https://github.com/upc-pre-202620-1asi0729-7800-vantara/vantara-report`
* **Repositorio de la Landing Page:** `https://github.com/upc-pre-202620-1asi0729-7800-vantara/vantara-website`
* **Repositorio Frontend Web Application (Angular):** `https://github.com/upc-pre-202620-1asi0729-7800-vantara/vantara-webapp`
* **Repositorio Backend REST API (Spring Boot):** `https://github.com/upc-pre-202620-1asi0729-7800-vantara/vantara-platform`

**Arquitectura y Convenciones Implementadas:**

* **Backend — Java 27 & Spring Boot (Clean Architecture + Tactical DDD):**
  * Organización por Bounded Context (`iam`, `livestock`, `veterinary`, `notifications`, `profile`, `reproductive`, `payments`, `reports`) estructurado en 4 capas: `domain` (Entidades, Value Objects, Comandos, Queries, Repositorios), `application` (Command/Query Services), `infrastructure` (JPA/Hibernate, Spring Security, JWT) e `interfaces` (`@RestController`, Resources, Assemblers).
  * Nomenclatura estándar Java: `PascalCase` para clases/interfaces/records (`MedicalRecord`, `CreateVaccineCommand`, `VaccineResource`) y `camelCase` para métodos y atributos (`findByAnimalId`, `veterinarianId`).
* **Frontend — TypeScript & Angular 22:**
  * Sustitución de `environment.development.ts` y `environment.ts` (que anteriormente apuntaban a `http://localhost:4000` / `vantara-fake-api.onrender.com`) hacia la URL productiva del backend en Spring Boot (`http://13.184.100.191:8080`).
  * Uso de `HttpInterceptor` para inyectar automáticamente el encabezado `Authorization: Bearer <token>` y `roleGuard` para proteger las rutas exclusivas de cada perfil.

<p align="center"><img src="assets/sprint3/img-github-commits.png" alt="historial-commits-ramas-github" width="75%"></p>

---

#### 5.2.3.5. Testing Suite Evidence for Sprint Review

En cumplimiento de la **Demostración Mínima Exigible** establecida en la revisión TB1 (Sección 5.2), se ejecutaron pruebas de aceptación en formato **Gherkin** cubriendo los tres escenarios obligatorios (flujo sanitario normal, validaciones/permisos y gestión de alertas pendientes):

| Escenario / Story ID | Tipo de Prueba | Criterio Verificado en Backend + Frontend | Resultado HTTP / UI | Estado |
| :--- | :--- | :--- | :--- | :---: |
| **Escenario A.1** *(TS005 / US008)* | Flujo Normal E2E | El productor (`RANCHER`) registra un bovino con arete único en la base de datos relacional asociado a su hato. | `201 Created` + visible en catálogo | Done |
| **Escenario A.2** *(TS005 / US024)* | Flujo Normal E2E | Se programa una cita / vacunación preventiva vinculada al identificador del bovino y al veterinario asignado. | `201 Created` + cita en estado `scheduled` | Done |
| **Escenario A.3** *(TS006, TS007 / US033, US034, US035)* | Flujo Normal E2E | El veterinario autorizado (`VETERINARIAN`) inicia sesión, registra el diagnóstico clínico, prescribe tratamiento y registra la vacuna aplicada. | `201 Created` + cita pasa a `completed` | Done |
| **Escenario A.4** *(TS007 / US029)* | Flujo Normal E2E | El productor consulta el perfil de su animal y visualiza la nueva entrada en el historial sanitario con fecha, dosis y responsable veterinario. | `200 OK` + historial sincronizado | Done |
| **Escenario B.1** *(TS005 / US008)* | Validación de Negocio | Intentar registrar un bovino con un número de arete ya existente dentro del mismo hato o con campos obligatorios vacíos. | `400 Bad Request` + mensaje descriptivo | Done |
| **Escenario B.2** *(TS007 / US035)* | Validación de Negocio | Intentar registrar una vacuna sobre un `animalId` inexistente o duplicar la misma dosis en la misma fecha. | `404 Not Found` / `409 Conflict` | Done |
| **Escenario B.3** *(TS004 / US006)* | Seguridad y Permisos | Intentar registrar un diagnóstico clínico o vacuna autenticándose con rol `RANCHER` o sin token JWT. | `401 Unauthorized` / `403 Forbidden` | Done |
| **Escenario C.1** *(TS011 / US031)* | Estado de Alertas | Al programar un control sanitario próximo, el sistema genera una notificación pendiente vinculada al animal. | `201 Created` + alerta `PENDING` | Done |
| **Escenario C.2** *(TS011 / US031)* | Estado de Alertas | Una vez que el veterinario completa la atención o aplica la vacuna, la notificación deja de mostrarse como pendiente y pasa a `COMPLETED`. | `200 OK` + alerta actualizada | Done |

**Evidencia de las pruebas sobre Swagger UI (OpenAPI 3), ejecutadas con autenticación Bearer JWT:**

* **Escenario A.1 — Registro exitoso de un bovino (`POST /api/v1/animals` → `201 Created`):**

  <p align="center"><img src="assets/sprint3/img-swagger-animal-creado.png" alt="registro-exitoso-de-animal-201" width="75%"></p>

* **Escenario B.1 — Validación de negocio: arete duplicado / datos inválidos (`POST /api/v1/animals` → `400 Bad Request`):**

  <p align="center"><img src="assets/sprint3/img-swagger-animal-duplicado.png" alt="registro-animal-duplicado-400" width="75%"></p>

* **Escenario B.2 — Vacuna sobre un `animalId` inexistente (`POST /api/v1/vaccines` → `404 Not Found`) y programación de cita con datos inválidos (`POST /api/v1/appointments` → error de validación):**

  <p align="center"><img src="assets/sprint3/img-swagger-vacuna-404.png" alt="vacuna-animal-inexistente-404" width="75%"></p>

  <p align="center"><img src="assets/sprint3/img-swagger-cita-error.png" alt="cita-programada-con-datos-invalidos" width="75%"></p>

* **Escenario B.3 — Acceso denegado a endpoint protegido (`401 Unauthorized` / `403 Forbidden`):**

  <p align="center"><img src="assets/sprint3/img-swagger-permiso-denegado.png" alt="acceso-denegado-401-403" width="75%"></p>

---

#### 5.2.3.6. Execution Evidence for Sprint Review

##### Guía de Prueba Reproducible y Transición de Persistencia (Observación 4.1)

* **Transición desde `json-server` al Backend Productivo:** Durante el Sprint 2 (TB1), la aplicación almacenaba los datos temporalmente en `server/db.json` mediante `json-server` (`vantara-fake-api.onrender.com`). En el Sprint 3, toda la persistencia fue migrada a **Spring Boot + Base de Datos Relacional en la nube**, garantizando integridad referencial entre usuarios, bovinos, citas, historias clínicas, tratamientos y vacunas, además de aislamiento de datos por usuario autenticado.
* **Cuentas de Prueba Precargadas (Entorno de Demostración):**
  * **Rol Ganadero (`RANCHER`):** Correo: `[ganadero@hatarium.com]` | Contraseña: `[123456]` *(Reemplazar con credenciales exactas del DataSeeder)*
  * **Rol Veterinario (`VETERINARIAN`):** Correo: `[veterinario@hatarium.com]` | Contraseña: `[123456]` *(Reemplazar con credenciales exactas del DataSeeder)*
* **Secuencia de Verificación Recomendada (Escenario A Completo):**
  1. Ingresar con la cuenta de **Ganadero**, navegar a *Ganado* y registrar un nuevo bovino (ej. Arete `#105 - Estrella`).
  2. Navegar a *Mis Citas y Salud* y solicitar una cita veterinaria (`RANCHER_REQUEST`) para dicho animal.
  3. Cerrar sesión e ingresar con la cuenta de **Veterinario**; verificar el acceso al portal clínico (`/veterinary/appointments`) y localizar la solicitud pendiente.
  4. Ejecutar el flujo clínico: *Ver cita* $\rightarrow$ *Registrar diagnóstico* $\rightarrow$ *Prescribir tratamiento / Registrar vacuna aplicada*.
  5. Volver a ingresar como **Ganadero** y comprobar que el historial sanitario del bovino muestra el diagnóstico, tratamiento y vacuna con fecha y nombre del veterinario, y que la notificación pendiente fue cerrada.

##### Evidencias Visuales de Ejecución Integrada

* **1. Autenticación JWT y Control de Acceso por Roles (`IAM` – Asmat Alminco, Martin):**
  Validación de inicio de sesión contra Spring Security (`/api/v1/authentication/sign-in`), generación de token JWT y renderizado dinámico del menú lateral según el perfil (`RANCHER` vs. `VETERINARIAN`).

  <p align="center"><img src="assets/sprint3/img-iam-jwt-roles.png" alt="autenticacion-jwt-y-roles" width="75%"></p>

* **2. Gestión de Hato Bovino y Lotes con Persistencia Relacional (`Livestock Management` – Linares Rodríguez, Franco):**
  Registro de animales con validación de arete único y organización por lotes conectada a la base de datos en la nube.

  <p align="center"><img src="assets/sprint3/img-livestock-crud.png" alt="gestion-ganado-y-lotes" width="75%"></p>

* **3. Flujo Sanitario Completo: Citas, Diagnóstico, Tratamiento y Vacunas (`Veterinary & Health` – Meza Tataje, David):**
  Ejecución de extremo a extremo del módulo clínico: bandeja de citas filtrable por origen (`RANCHER_REQUEST` / `TECHNICAL_VISIT`), registro de diagnóstico con nivel de severidad, prescripción médica y actualización del carnet de vacunación visible tanto para el veterinario como para el ganadero.

  <p align="center"><img src="assets/sprint3/img-veterinary-e2e.png" alt="flujo-sanitario-veterinario-completo" width="75%"></p>

* **4. Notificaciones Sanitarias, Perfil y Módulos Complementarios (`Notifications`, `Profile`, `Reproductive`, `Payments`, `Reports` – Taza, Eduardo / Ayllon, Juan / Linares, Franco / Meza, David):**
  Verificación de alertas pendientes que cambian de estado tras la atención médica, control gestacional, gestión de suscripciones e indicadores reales del hato.

  <p align="center"><img src="assets/sprint3/img-notifications-modules.png" alt="notificaciones-y-modulos-complementarios" width="75%"></p>

---

#### 5.2.3.7. Services Documentation Evidence for Sprint Review

Todos los servicios RESTful del Backend en Spring Boot fueron documentados mediante **OpenAPI 3 / Swagger UI (`springdoc-openapi`)**, detallando los esquemas JSON de solicitud/respuesta (`Resources`), parámetros requeridos, códigos de estado HTTP (`200`, `201`, `400`, `401`, `403`, `404`, `409`) y autenticación mediante `Bearer JWT`:

* **Controladores Expuestos en Swagger UI:**
  * **Vaccines** — *Vaccine doses applied to animals*
    * `GET /api/v1/vaccines` — List the vaccine doses, optionally filtered by animal
    * `POST /api/v1/vaccines` — Register a vaccine dose
  * **Appointments** — *Veterinary appointments between ranchers and veterinarians*
    * `GET /api/v1/appointments` — List the appointments
    * `POST /api/v1/appointments` — Schedule an appointment
    * `GET /api/v1/appointments/{id}` — Get an appointment by id
    * `PATCH /api/v1/appointments/{id}` — Update an appointment status, reason or schedule
  * **Reproductive Records** — *Reproductive management endpoints*
    * `GET /api/v1/reproductive-records` — Get reproductive history
    * `POST /api/v1/reproductive-records` — Register pregnancy
    * `POST /api/v1/reproductive-records/{recordId}/weanings` — Register weaning
    * `POST /api/v1/reproductive-records/{recordId}/dry-offs` — Register dry-off
    * `POST /api/v1/reproductive-records/{recordId}/calvings` — Register calving
    * `GET /api/v1/reproductive-records/{recordId}` — Get reproductive record by id
  * **Medications** — *Veterinary medication catalog*
    * `GET /api/v1/medications` — List the medication catalog
  * **Payment transactions** — *Payment transaction attempts*
    * `GET /api/v1/transactions` — List transactions by payment
  * **Treatments** — *Medical treatments prescribed within clinical records*
    * `GET /api/v1/treatments` — List the treatments, optionally filtered by animal
    * `POST /api/v1/treatments` — Prescribe a treatment
  * **Contact** — *Contact form*
    * `POST /api/v1/contact-requests` — Send the contact form
  * **Authentication** — *Sign-up, email verification, sign-in and password recovery*
    * `POST /api/v1/authentication/verify-email` — Verify an email address
    * `POST /api/v1/authentication/sign-up` — Register an account
    * `POST /api/v1/authentication/sign-in` — Sign in
    * `POST /api/v1/authentication/send-verification-code` — Resend the verification code
    * `POST /api/v1/authentication/request-password-recovery` — Request a password recovery
    * `POST /api/v1/authentication/recover-password` — Set a new password
  * **Users** — *Account of the authenticated user*
    * `GET /api/v1/users/{userId}` — Get an account by id
    * `GET /api/v1/users/me` — Get the authenticated account
  * **Roles** — *Roles supported by the platform*
    * `GET /api/v1/roles` — List the roles
  * **Profile Management** — *Personal data and preferences of the authenticated user*
    * `GET /api/v1/profile-management/profiles/me` — Get the profile of the authenticated user
    * `PUT /api/v1/profile-management/profiles/me` — Create or update the profile of the authenticated user
  * **Medical records** — *Clinical records issued by veterinarians*
    * `GET /api/v1/medicalRecords` — List the clinical records, optionally filtered by animal
    * `POST /api/v1/medicalRecords` — Register a clinical record
  * **Payment receipts** — *Payment receipts and PDF documents*
    * `GET /api/v1/receipts` — List receipts by payment
    * `GET /api/v1/receipts/{id}/document` — Download a receipt PDF
  * **Appointment animals** — *Animals attached to veterinary appointments*
    * `GET /api/v1/appointmentAnimals` — List the appointment-animal links, optionally filtered by appointment or animal
    * `POST /api/v1/appointmentAnimals` — Attach an animal to an appointment
  * **Reports** — *Livestock and feeding reports of the authenticated rancher*
    * `GET /api/v1/reports/livestock` — Get the livestock report of the authenticated rancher
    * `GET /api/v1/reports/feeding` — Get the feeding report of the authenticated rancher
  * **Payments** — *Payment checkout and history*
    * `GET /api/v1/payments` — List payments
    * `POST /api/v1/payments` — Create a payment
    * `GET /api/v1/payments/{id}` — Get a payment by ID
  * **notifications-controller**
    * `GET /api/v1/notifications` · `POST /api/v1/notifications` · `GET /api/v1/notifications/{id}` · `PATCH /api/v1/notifications/{id}`
  * **livestock-controller**
    * `GET /api/v1/movements` · `POST /api/v1/movements`
    * `GET /api/v1/lots` · `POST /api/v1/lots` · `GET /api/v1/lots/{id}`
    * `GET /api/v1/feedingPlans` · `POST /api/v1/feedingPlans` · `GET /api/v1/feedingPlans/{id}`
    * `GET /api/v1/feedingLogs` · `POST /api/v1/feedingLogs`
    * `GET /api/v1/animals` · `POST /api/v1/animals` · `GET /api/v1/animals/{id}` · `PATCH /api/v1/animals/{id}` · `DELETE /api/v1/animals/{id}`
* **Enlace a Documentación Interactiva Swagger UI:** `http://13.184.100.191:8080/swagger-ui/index.html` *(IP pública de la instancia EC2; puede variar si la instancia se detiene/inicia sin Elastic IP asignada)*

<p align="center"><img src="assets/sprint3/img-swagger-openapi.png" alt="documentacion-swagger-ui-spring-boot" width="75%"></p>

<p align="center"><img src="assets/sprint3/img-swagger-authorize.png" alt="swagger-ui-authorize-jwt" width="75%"></p>
<p align="center"><em>Autorización Bearer JWT en Swagger UI.</em></p>

---

#### 5.2.3.8. Software Deployment Evidence for Sprint Review

Durante el Sprint 3 se realizó el despliegue en producción del Backend REST API, la Base de Datos Relacional en la nube y la aplicación Web Frontend integrada (v2.0):

**1. Backend REST API (Java / Spring Boot) & Base de Datos Cloud**
* **Plataforma utilizada:** **AWS** (instancia **EC2**, región `us-east-2`) + Base de Datos Relacional Cloud **MySQL**.
* **Pasos realizados para el despliegue:**
  1. Configuración del `Dockerfile` multi-stage con JDK 27 y Maven en la raíz del repositorio `vantara-platform`.
  2. Despliegue en la instancia EC2 y configuración de variables de entorno (`SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME`, `SPRING_DATASOURCE_PASSWORD`, `JWT_SECRET`).
  3. Verificación de generación de esquema relacional y disponibilidad de endpoints REST.
* **URL del Backend en Producción:** `http://77.113.110.44:8080` 

**2. Frontend Web Application v2.0 (Angular 22)**
* **Plataforma utilizada:** Azure
* **Pasos realizados para el despliegue:**
  1. Actualización de `src/environments/environment.ts` apuntando a la URL productiva del backend en Spring Boot (`http://13.184.100.191:8080`).
  2. Despliegue continuo desde la rama `main` de `vantara-webapp` (`npm run build`).
  3. Verificación en navegador de los Escenarios A, B y C en entorno público.
* **URL de la Aplicación Web en Producción:** `https://upc-pre-202620-1asi0729-7800-vantara.github.io/vantara-webapp/` 

<p align="center"><img src="assets/sprint3/img-cloud-deployment.png" alt="despliegue-produccion-backend-frontend" width="75%"></p>

---

#### 5.2.3.9. Team Collaboration Insights during Sprint

##### Project Management
* **Discord:** Canal principal para Daily Standups, alineamiento de contratos DTO entre backend y frontend, y sesiones de *pair-programming*.
* **Google Meet:** Reuniones formales de Sprint Planning 3, revisión de avances semanales (Sprint Review) y retrospectiva.

##### Source Code Management
Se aplicó **Git Flow** (`main`, `develop`, `feature/*`) en los repositorios `vantara-platform`, `vantara-webapp` y `vantara-report`, utilizando **Pull Requests** y el estándar **Conventional Commits** (`feat:`, `fix:`, `docs:`, `refactor:`, `test:`) para garantizar trazabilidad individual de cada integrante.

##### Distribución del trabajo por integrante en el Sprint 3:

| Integrante | Tareas Principales en Sprint 3 (Backend, Integración & Pruebas) |
| :--- | :--- |
| **Meza Tataje, David** | Coordinación del Sprint 3; desarrollo completo en Spring Boot del Bounded Context **Veterinary & Health** (citas, diagnósticos, tratamientos, vacunas); co-desarrollo de **Reports & Analytics**; integración E2E del flujo sanitario y elaboración del informe técnico. |
| **Linares Rodríguez, Franco Orlando** | Desarrollo en Spring Boot del Bounded Context **Livestock Management** (CRUD de bovinos y lotes con validación de arete único); co-desarrollo de **Reports & Analytics** (endpoints de reportes ganaderos y de alimentación) y pruebas Gherkin. |
| **Asmat Alminco, Martin** | Configuración base de Spring Boot, seguridad **IAM** (Spring Security, JWT, permisos `RANCHER`/`VETERINARIAN`), co-desarrollo de **Reproductive Management** y despliegue continuo en la nube. |
| **Taza Curay, Eduardo Miguel** | Desarrollo en Spring Boot de **Notifications & Scheduling** (alertas sanitarias pendientes y cierre automático tras atención) y **Profile Management**. |
| **Ayllon Pauccar, Juan David** | Desarrollo en Spring Boot de **Payments** (planes SaaS e historial de facturación), co-desarrollo de **Reproductive Management** y validación UI/UX de flujos integrados. |

### 5.2.4. Sprint 4

#### 5.2.4.1. Sprint Planning 4

| Campo | Detalle |
| :--- | :--- |
| **Sprint #** | Sprint 4 |
| **Date** | 2026-11-24 |
| **Time** | 08:00 PM |
| **Location** | Reunión virtual mediante Discord |
| **Prepared By** | Meza Tataje, David |
| **Attendees** | Linares Rodríguez, Franco Orlando / Ayllon Pauccar, Juan David / Taza Curay, Eduardo Miguel / Asmat Alminco, Martin / Meza Tataje, David |
| **Sprint 3 Review Summary** | Durante el Sprint 3 se completó la API REST en Spring Boot, la persistencia relacional, la documentación OpenAPI/Swagger y la integración de la Web Application con el backend desplegado. |
| **Sprint 3 Retrospective Summary** | El equipo priorizó cerrar correcciones de diseño y consolidar la versión final sin ampliar innecesariamente el dominio. |
| **Sprint 4 Goal** | Consolidar la versión final de Hatarium mediante un servicio IoT simulado para monitorear pulso y temperatura, generar alertas y reportes, y aplicar las correcciones de diseño pendientes, implementando el IoT tanto en el frontend (vistas de monitoreo y reportes) como en el backend (endpoints de telemetría y detección de anomalías). |
| **Sprint 4 Velocity** | 27 Story Points |
| **Sum of Story Points** | 27 |

#### 5.2.4.2. Aspect Leaders and Collaborators

| Integrante | Responsabilidades principales en Sprint 4 |
| :--- | :--- |
| **Meza Tataje, David** | Coordinación; flujo de anomalías IoT, cita automática e historial sanitario en Veterinary & Health. |
| **Linares Rodríguez, Franco Orlando** | Vista de monitoreo y reportes de telemetría en Reports & Analytics/Livestock Management. |
| **Asmat Alminco, Martin** | Endpoints de telemetría simulada, integración del servicio externo simulado y despliegue. |
| **Taza Curay, Eduardo Miguel** | Notificaciones automáticas ante anomalías y correcciones de UX. |
| **Ayllon Pauccar, Juan David** | Correcciones de diseño y validación de los flujos integrados. |

#### 5.2.4.3. Sprint Backlog 4

El Sprint 4 se enfoca en consolidar la solución. El IoT se presenta como una integración simulada: no se implementa hardware real ni se crea un nuevo Bounded Context.

| ID | Tarea | Descripción | Horas | Responsable | Estado |
| :--- | :--- | :--- | :---: | :--- | :--- |
| **US014** | Monitorear signos vitales | Asignar una pulsera simulada al bovino y mostrar pulso y temperatura en tiempo real. | 5 | Linares / Meza | Done |
| **US015** | Gestionar anomalías | Detectar valores anormales, notificar al ganadero, generar una cita y registrar hora/duración en el historial. | 6 | Meza / Taza | Done |
| **TS008** | API de telemetría simulada | Exponer ingesta, consulta y reportes de lecturas IoT. | 5 | Asmat | Done |
| **US014** | Reportes de telemetría | Generar reportes de las lecturas de pulso y temperatura por animal y rango de fechas. | 4 | Linares | Done |
| **Correcciones UX** | Ajustes finales | Corregir fechas, plurales, colores de alertas y etiquetas internas. | 4 | Ayllon / Taza | Done |
| **Cierre** | Release final | Verificar despliegue final, documentación y videos. | 3 | Todo el equipo | Done |

#### 5.2.4.4. Development Evidence for Sprint Review

| Repositorio | Rama | Commit | Descripción | Fecha |
| :--- | :--- | :--- | :--- | :--- |
| `vantara-platform` | `develop` | Sprint 4 release | `feat: add simulated IoT telemetry endpoints` | 24/11/2026 |
| `vantara-webapp` | `develop` | Sprint 4 release | `feat: add IoT vitals view and telemetry reports` | 24/11/2026 |

<p align="center"><img src="assets/sprint4/img-github-commits.png" alt="historial de commits del Sprint 4" width="75%"></p>

#### 5.2.4.5. Execution Evidence for Sprint Review

Se implementó el servicio IoT en ambas capas: en el **frontend** se desarrollaron las vistas de monitoreo de signos vitales, los reportes de telemetría y las correcciones de diseño; en el **backend** se expusieron los endpoints de ingesta de lecturas, detección de anomalías y generación automática de notificaciones y citas. Las evidencias visuales se presentan a continuación.

* **Monitoreo de signos vitales:**

  <p align="center"><img src="assets/sprint4/img-iot-vitals-1.png" alt="monitoreo simulado de pulso y temperatura" width="75%"></p>

* **Anomalía, notificación y cita automática:**

  <p align="center"><img src="assets/sprint4/img-iot-anomalia-1.png" alt="anomalia IoT y notificacion automatica" width="75%"></p>

  <p align="center"><img src="assets/sprint4/img-iot-anomalia-2.png" alt="cita veterinaria generada automaticamente" width="75%"></p>

* **Reporte por animal y rango de fechas:**

  <p align="center"><img src="assets/sprint4/img-iot-reportes.png" alt="reporte de telemetria por animal y fecha" width="75%"></p>

* **Correcciones de diseño y usabilidad:**

  <p align="center"><img src="assets/sprint4/img-correcciones-ux.png" alt="correcciones de diseño UX" width="75%"></p>

  <p align="center"><img src="assets/sprint4/img-correcciones-ux-2.png" alt="correcciones de diseño UX" width="75%"></p>

  <p align="center"><img src="assets/sprint4/img-correcciones-ux-3.png" alt="correccion de diseño UX 3" width="75%"></p>

  <p align="center"><img src="assets/sprint4/img-correcciones-ux-4.png" alt="correccion de diseño UX 4" width="75%"></p>


#### 5.2.4.6. Services Documentation Evidence for Sprint Review

| Verbo | Endpoint | Descripción |
| :--- | :--- | :--- |
| `POST` | `/api/v1/telemetry/readings` | Ingesta simulada de pulso y temperatura. |
| `GET` | `/api/v1/animals/{animalId}/vitals` | Consulta de signos vitales recientes. |
| `GET` | `/api/v1/telemetry/reports?animalIds=&from=&to=` | Reporte por animales y rango de fechas. |
| `GET` | `/api/v1/notifications` | Consulta de alertas generadas por anomalías. |
| `POST` | `/api/v1/appointments` | Registro de la cita generada ante una anomalía. |

Swagger: `http://77.113.110.44:8080/swagger-ui/index.html`

<p align="center"><img src="assets/sprint4/img-iot-swagger-1.png" alt="documentacion swagger de endpoints IoT" width="75%"></p>

<p align="center"><img src="assets/sprint4/img-iot-swagger-2.png" alt="documentacion swagger de endpoints IoT 2" width="75%"></p>

#### 5.2.4.7. Software Deployment Evidence for Sprint Review

* **Landing Page:** GitHub Pages — `https://upc-pre-202620-1asi0729-7800-vantara.github.io/vantara-website/`
* **Frontend:** Azure Static Web Apps — `https://polite-glacier-00ccb7310.3.azurestaticapps.net/`
* **Backend:** AWS EC2 + MySQL — `http://77.113.110.44:8080`

<p align="center"><img src="assets/sprint4/deploy-backend-final.png" alt="despliegue final de Hatarium" width="75%"></p>


#### 5.2.4.8. Team Collaboration Insights during Sprint

El equipo coordinó mediante Discord y Google Meet, utilizó GitHub Projects para organizar tareas y aplicó Git Flow, Pull Requests y Conventional Commits en `vantara-platform`, `vantara-webapp` y `vantara-report`. Todos los integrantes colaboraron en el IoT simulado y en las correcciones finales.

## 5.3. Validation Interviews

### 5.3.1. Diseño de Entrevistas

#### Entrevista de validación – Ganadero

**1.** Después de navegar por la pantalla de inicio, ¿considera que el resumen de su ganadería (total de animales, lotes, citas y alertas) le permite conocer rápidamente el estado de su ganado? ¿Qué información adicional incluiría?

**2.** Al utilizar el módulo de Ganado, ¿le resultó sencillo encontrar animales y consultar su información mediante el buscador y los filtros de lote, sexo y raza? ¿Qué mejoraría de esta experiencia?

**3.** ¿Considera que la información presentada en el registro y detalle de cada animal es clara y suficiente para llevar un control adecuado de su ganado?

**4.** Después de explorar el módulo de Reproducción, ¿le resultó fácil identificar cuántas hembras están preñadas, vacías, en celo o próximas a dar a luz? ¿La información presentada le ayuda a tomar decisiones?

**5.** ¿Considera que la visualización de los próximos eventos reproductivos y el estado reproductivo del ganado facilita el seguimiento de sus animales? ¿Cambiaría algo de su presentación?

**6.** Al explorar el módulo de Alimentación, ¿le resultó sencillo comprender cómo se organizan los planes alimentarios, las raciones diarias y los alimentos utilizados por cada lote? ¿Considera que la información es suficiente para controlar la alimentación?

**7.** ¿Qué tan fácil le resultó identificar el consumo diario total, la cantidad de animales cubiertos por los planes alimentarios y las posibles alertas de alimentación?

**8.** Después de utilizar el módulo de Citas, ¿le resultó sencillo identificar las próximas atenciones, diferenciar las solicitudes realizadas por usted de las visitas técnicas y consultar el historial de atenciones?

**9.** Al utilizar el módulo de Notificaciones, ¿pudo identificar fácilmente las actividades pendientes y diferenciar las notificaciones por categorías como partos, alimentación, animales y salud? ¿Considera útil la organización presentada?

**10.** Después de interactuar con el prototipo completo de Hatarium, ¿qué tan fácil e intuitivo le pareció utilizar la aplicación? ¿Qué módulo considera más útil y qué cambios realizaría antes de utilizarla en su ganadería?

#### Entrevista de validación – Veterinario

**1.** Después de explorar la pantalla de inicio (Home), ¿considera que los indicadores superiores (Total citas hoy, Vacunas pendientes este mes, Animales en tratamiento crítico, Alertas sanitarias activas) y los resúmenes inferiores le permiten identificar rápidamente situaciones que requieren atención veterinaria?

**2.** Al utilizar el módulo de Historial Sanitario, ¿le resultó sencillo buscar un animal por nombre, arete o lote y consultar sus datos de identificación, raza, sexo, peso y lote asignado? ¿Considera que la organización de esta información es adecuada para su trabajo?

**3.** Dentro de la vista de Historial Sanitario por animal, ¿considera que la separación por pestañas (Diagnósticos, Tratamientos, Vacunas y Citas) y los contadores por bovino facilitan el seguimiento clínico de cada animal?

**4.** Después de explorar el Centro de vacunación, ¿le resultó clara la distribución de los indicadores (Vacunas registradas, Vacunas pendientes, Aplicadas este mes), los filtros de estado y los campos del formulario para registrar una vacuna aplicada?

**5.** En el módulo de Reportes sanitarios, ¿considera que los gráficos (Estado de citas, Gravedad de diagnósticos y Citas por mes) junto con las opciones de exportación (PDF y Excel) permiten interpretar correctamente su actividad clínica? ¿Qué indicador adicional necesitaría?

**6.** Al utilizar el módulo de Citas y visitas técnicas de campo, ¿le resultó sencillo diferenciar las Solicitudes del Ganadero de las Visitas Técnicas, alternar entre Próximas atenciones e Historial y consultar el estado de cada atención?

**7.** ¿Considera que la información mostrada en cada tarjeta de cita (fecha, hora, animal, origen, motivo, lote, veterinario y estado) y los campos del formulario Agendar nueva visita técnica son suficientes para organizar y realizar una visita en campo?

**8.** Respecto a los avisos del sistema —como la campana de notificaciones en la barra superior, las Alertas sanitarias activas en el inicio y la notificación automática al ganadero al agendar una visita—, ¿le resulta claro identificar eventos pendientes y mantener informado al ganadero?

**9.** Durante la navegación por los cinco módulos del menú lateral y la sección de Perfil y configuración, ¿encontró alguna dificultad para localizar información, comprender los indicadores o realizar las acciones disponibles? ¿Qué cambios propondría?

**10.** En general, después de interactuar con Hatarium, ¿considera que el diseño y la organización de sus funcionalidades facilitarían su trabajo veterinario y la comunicación con los ganaderos? ¿Qué mejoraría o agregaría?
### 5.3.2. Registro de Entrevistas

#### Segmento 1: Productores Ganaderos

Entrevista 1

##### Entrevistado: Fernando Julio Güere Calero

##### Edad: 22

##### Distrito: No indicado

<img src="assets/evidencia-entrevista-ganadero4.png" alt="Captura de la entrevista al productor ganadero">

**Imagen 1.** Evidencia visual de la entrevista al productor ganadero.

**Link de la entrevista:** [Entrevista](https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241a860_upc_edu_pe/IQDlp-H6NN2hRqYTQi8qT7_vAbCO6doB3f1poyNA9xOmFfk?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=wa5GnE)

**Tiempo de inicio:** 00:00 | **Duración:** 21:54

**Resumen:** El productor considera que Hatarium presenta la información de forma clara y facilita una revisión rápida de la situación de la ganadería. Valora especialmente la organización del ganado, los filtros de búsqueda, el seguimiento reproductivo y las alertas; entre sus sugerencias, propone añadir indicadores de animales enfermos o en tratamiento, datos diarios de producción y filtros guardados o por estado productivo. También recomienda incorporar fotografías y registros genealógicos, una vista de calendario para los eventos reproductivos, el costo de los alimentos y alertas de inventario, además de recordatorios automáticos por SMS o notificaciones push. Identifica el módulo reproductivo como uno de los más útiles y señala que, para su uso en campo, sería importante contar con funcionamiento sin conexión o sincronización posterior, así como exportar reportes en formatos como PDF, Excel o CSV.

Entrevista 2

##### Entrevistado: Josué laurente Castrejón

##### Edad: 28

##### Distrito: San juan de Lurigancho

<img src="assets/evidencia-entrevista-ganadero1.png" alt="Captura de la entrevista al productor ganadero">

**Imagen 2.** Evidencia visual de la entrevista al productor ganadero.

**Link de la entrevista:** [Entrevista](https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241d483_upc_edu_pe/IQD3lfKeee77RryagwclenrVAZGOfgxbARaQfsR_QpjZ6DE?e=kj2WlP&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)

**Tiempo de inicio:** 00:00 | **Duración:** 21:43

**Resumen:** El ganadero considera que Hatarium es una aplicación fácil de entender, con módulos bien organizados que permiten consultar rápidamente la información del ganado. Destaca la utilidad de la pantalla de inicio, los filtros de búsqueda y el registro detallado de los animales. Valora especialmente los módulos de Ganado y Reproducción, ya que facilitan el seguimiento de las vacas preñadas, los próximos partos y las actividades diarias. También considera útiles los planes de alimentación, las citas veterinarias y las notificaciones. Entre sus sugerencias de mejora, propone incorporar filtros por edad, gráficos de evolución del peso, recordatorios anticipados de partos, cálculos semanales de alimento y alertas de inventario. Finalmente, señala que sería importante optimizar el uso de la aplicación desde dispositivos móviles para facilitar su manejo durante el trabajo en campo.

Entrevista 3

##### Entrevistado: Harold Benigno Fuskord

##### Edad: 23

##### Distrito: Surquillo

<img src="assets/evidencia-validation-ganadero3.png" alt="Captura de la entrevista al productor ganadero">

**Imagen 3.** Evidencia visual de la entrevista al productor ganadero.

**Link de la entrevista:** [Entrevista](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202416272_upc_edu_pe/IQDbro5ibM70RJuoVV1iB6H7AaUw4SwnkK7d6w97eme1PAk?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=cBBpsc)

**Tiempo de inicio:** 00:00 | **Duración:** 6:08 min

**Resumen:** El ganadero considera que Hatarium es una aplicación fácil de entender, con módulos que permiten comprender la solución al instante. Le parece una idea original con la cual se puede empezar en el mundo de la ganadería; cree que ahorra tiempo como profesional en su campo y considera importante poder tener mayor accesibilidad a salud desde una aplicación, debido a la complejidad del asunto. Finalmente, la opción de aletas considera necesaria para poder utilizar la app apropiadamente. Por último, identifica el módulo de Alimentación como el más influyente para él por la cantidad de ganado que debe gestionar. 


#### Segmento 2: Veterinarios Especializados

Entrevista 1

##### Entrevistado:  Silvia Cecilia Rebaza Rosas

##### Edad: 22

##### Distrito: Santiago de Surco

<img src="assets/Registro_Entrevista_vet%231.png">

**Link de la entrevista:** [Entrevista](https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241b645_upc_edu_pe/IQBoHDggU_NmT7mG3mZMtEAAAV8tAQ7yT1W1ngH7YNhdVcs?e=wPORXe)

**Resumen:** En la entrevista, la veterinaria destaca que la aplicación Hatarium presenta una interfaz limpia, fácil de entender y con una buena conexión entre sus diferentes secciones. Asimismo, considera que los formularios del módulo veterinario contienen la información justa y necesaria para registrar las atenciones, sin resultar complicados ni sobrecargados. Entre las principales mejoras que recomienda implementar se encuentra la posibilidad de adjuntar imágenes y videos como evidencia de los síntomas y pruebas realizadas a los animales atendidos, lo que permitiría complementar los registros veterinarios. También señala la importancia de mejorar el sistema de notificaciones, que actualmente aún no se encuentra implementado, para facilitar el seguimiento de citas y otras actividades veterinarias. Adicionalmente, recomienda que sea posible consultar no solo el detalle de cada cita, sino también la información específica del animal asociado a ella. A pesar de estas oportunidades de mejora, considera que Hatarium sería una herramienta de gran utilidad para facilitar su trabajo diario, organizar mejor la información y optimizar la atención veterinaria, por lo que manifiesta su recomendación de utilizar la aplicación.

Entrevista 2

##### Entrevistado: Carlos Mendoza Ramos

##### Edad: 30

##### Distrito: Los Olivos

<img src="assets/entrevista-veterinario-2-validation.png">

**Link de la entrevista:** [Entrevista](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202516291_upc_edu_pe/IQC6xvOcEEaVTZhTP5RocdgwAYmfCcchTOFiTHs9i5UaMTg?e=ea4iU2&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)

**Resumen:** En la entrevista, el médico veterinario de campo destaca que la aplicación Hatarium presenta un diseño limpio, ordenado e intuitivo, lo que facilita ubicar la información rápidamente sin elementos innecesarios y permite dejar atrás el uso tedioso de libretas físicas y hojas de Excel dispersas. Asimismo, valora positivamente los indicadores del panel de inicio para priorizar urgencias y tratamientos críticos antes de salir a ruta, la búsqueda por número de arete o lote en el historial sanitario —resaltando la utilidad de visualizar el peso del bovino para calcular al instante la dosificación exacta de medicamentos—, la trazabilidad del centro de vacunación, las notificaciones automáticas al ganadero al agendar visitas técnicas (con espacio para indicaciones previas como tener al animal en la manga) y la exportación de reportes en PDF y Excel para los dueños de los establos. Entre las principales mejoras que recomienda implementar se encuentra la incorporación de filtros avanzados en los reportes sanitarios (por rango de fechas personalizado y por enfermedades más frecuentes), la inclusión de un campo para el número de colegiatura en el perfil del veterinario para que figure automáticamente en prescripciones y reportes, y la posibilidad de contar con un modo sin conexión (offline) que permita registrar y sincronizar datos en zonas rurales donde no hay señal. Finalmente, afirma que Hatarium optimiza el flujo de trabajo en campo, evita la pérdida de información clínica y mejora la coordinación con los ganaderos.

### 5.3.3. Evaluaciones según heurísticas

CARRERA: Ingeniería de Software <br>
CURSO: Open Source <br>
SECCIÓN: 1ASI0729 <br>
PROFESORES: Todos <br>
AUDITOR: Equipo Vantara (autoevaluación) <br>
CLIENTE(S): Equipo Vantara

- Linares Rodríguez, Franco Orlando U20241B645
- Ayllón Pauccar, Juan David U20241A860
- Taza Curay, Eduardo Miguel u20241D483
- Asmat Alminco, Martín Alejandro u202416272
- Meza Tataje, David u202516291

SITE o APP A EVALUAR: Hatarium (Web App), rol Ganadero

En este ciclo la evaluación heurística se realizó como una autoevaluación: el propio equipo auditó su producto. Para ello se recorrió la aplicación web con una cuenta de rol Ganadero, ejecutando cada tarea de principio a fin, y se contrastó cada pantalla contra las 10 heurísticas de usabilidad de Nielsen. Las capturas de evidencia se encuentran en la carpeta `assets/heuristics-evidence`.

#### TAREAS A EVALUAR:

El alcance de esta evaluación incluye la revisión de las siguientes tareas:

1. Visualización del historial clínico de un animal
2. Listado y filtrado del ganado
3. Cancelación de una cita veterinaria
4. Registro de un evento reproductivo (revisión del módulo Reproducción)
5. Visualización del plan de alimentación
6. Consulta de las notificaciones

No están incluidas en esta versión de la evaluación las siguientes tareas:

1. Registro e inicio de sesión de usuario
2. Gestión de suscripciones y pagos
3. Generación de reportes
4. Funcionalidades exclusivas del rol Veterinario

#### ESCALA DE SEVERIDAD

Los errores serán puntuados tomando en cuenta la siguiente escala de severidad:

| Nivel | Descripción |
|---|---|
| 1 | Problema superficial: puede ser fácilmente superado por el usuario u ocurre con muy poca frecuencia. No necesita ser arreglado a no ser que exista disponibilidad de tiempo. |
| 2 | Problema menor: puede ocurrir un poco más frecuentemente o es un poco más difícil de superar para el usuario. Se le debería asignar una prioridad baja resolverlo de cara al siguiente release. |
| 3 | Problema mayor: ocurre frecuentemente o los usuarios no son capaces de resolverlos. Es importante que sean corregidos y se les debe asignar una prioridad alta. |
| 4 | Problema muy grave: un error de gran impacto que impide al usuario continuar con el uso de la herramienta. Es imperativo que sea corregido antes del lanzamiento. |

| # | Problema | Escala de severidad | Heurística/Principio violado |
|---|---|---|---|
| 1 | El estado de salud de los animales no se muestra de forma confiable: las tarjetas de resumen aparecen vacías y todos los animales figuran como "Saludable" | 3 | Usability: Visibilidad del estado del sistema |
| 2 | Las fechas se presentan en formatos distintos (ISO 8601, dd/MM/yyyy, meses en inglés y en español) | 2 | Usability: Consistencia y estándares |
| 3 | La cancelación de una cita usa un diálogo nativo del navegador sin indicar consecuencias ni solicitar el motivo | 3 | Usability: Prevención de errores |
| 4 | El desglose del estado reproductivo mezcla categorías que se superponen con porcentajes que no suman 100 % | 2 | Usability: Estética y diseño minimalista |
| 5 | Los mensajes de las notificaciones muestran fechas en formato técnico dentro del texto | 2 | Usability: Relación entre el sistema y el mundo real |
| 6 | Textos con jerga interna o errores de redacción: badge "Módulo Operativo", "Sin alertas" en color de advertencia y "1 registros" | 1 | Usability: Relación entre el sistema y el mundo real |

#### DESCRIPCIÓN DE PROBLEMAS:

##### PROBLEMA #1: El estado de salud de los animales no se muestra de forma confiable
Severidad: 3
Heurística violada: Usability — Visibilidad del estado del sistema
Problema:

En la vista Mi Ganado, las tarjetas "Saludables" y "Requieren atención" muestran un guion ("—") con el texto "Datos de Salud", y la columna "Último control" aparece vacía en todas las filas. Además, la columna "Estado" muestra "Saludable" para todos los animales, incluso para aquellos que sí tienen un registro clínico con una alerta. Por ejemplo, la vista Salud del ganado reporta que el animal #018 Estrella tiene "Inflamación localizada" desde el 06 de septiembre de 2026, mientras que el listado de Mi Ganado lo marca como "Saludable". Nielsen indica que el sistema debe mantener al usuario informado sobre lo que ocurre mediante retroalimentación apropiada y veraz. Un ganadero que se guía por el listado puede pasar por alto un animal que requiere atención.

<img src="assets/heuristics-evidence/p1-mi-ganado-salud.png" width="500"/>

<img src="assets/heuristics-evidence/p1-salud-del-ganado.png" width="500"/>

Recomendación:

Calcular el estado de cada animal a partir de su último registro clínico y usar el mismo dato en el listado, el detalle y las tarjetas de resumen. Completar los contadores "Saludables" y "Requieren atención", y mostrar la fecha del último control en la columna correspondiente. Si un animal aún no tiene controles, mostrar "Sin control registrado" en lugar de "Saludable".

##### PROBLEMA #2: Formatos de fecha inconsistentes entre pantallas
Severidad: 2
Heurística violada: Usability — Consistencia y estándares
Problema:

La misma clase de dato se presenta de varias maneras distintas. En el detalle del animal, la fecha de nacimiento aparece en formato ISO (2023-06-10); en el historial clínico aparece como 20/09/2026; en la pestaña Salud del ganado como "20 Sep 2026", con el mes en inglés; y en las tarjetas de Mis citas y salud como "08 DEC 2026", también con el mes en inglés, mientras que en Reproducción se muestra "15 dic. 2026" en español. Siendo la interfaz en español, el usuario debe reinterpretar cada formato y puede confundir el día con el mes. Según Nielsen, los mismos conceptos deben expresarse siempre de la misma manera, siguiendo las convenciones de la plataforma.

<img src="assets/heuristics-evidence/p2-detalle-animal-fecha-iso.png" width="500"/>

<img src="assets/heuristics-evidence/p3-mis-citas-cancelar.png" width="500"/>

Recomendación:

Definir un único formato de fecha para toda la aplicación, por ejemplo "10 jun 2026", y aplicarlo mediante el idioma activo de la aplicación (es / en) para que los meses se traduzcan junto con el resto de la interfaz. Centralizar el formateo en un pipe o utilitario compartido para evitar nuevas diferencias.

##### PROBLEMA #3: Cancelación de cita sin información de consecuencias ni motivo
Severidad: 3
Heurística violada: Usability — Prevención de errores
Problema:

En Mis citas y salud, el botón "Cancelar cita" abre únicamente el diálogo nativo del navegador con el texto "¿Deseas cancelar esta cita?". El diálogo no coincide con el diseño de la aplicación, no indica la fecha ni el veterinario de la cita que se va a cancelar, no advierte que la acción no se puede deshacer y no permite al ganadero indicar un motivo. Al confirmar, el sistema registra siempre el mismo motivo fijo ("Cancelada por el ganadero."), lo que le quita valor a ese dato para el veterinario. En la lista, el botón está junto a cada cita y un solo clic seguido de un "Aceptar" automático puede hacer perder una visita programada. Nielsen recomienda eliminar las condiciones propensas a error o pedir confirmación informada antes de ejecutar acciones de alto impacto.

<img src="assets/heuristics-evidence/p3-mis-citas-cancelar.png" width="500"/>

Recomendación:

Reemplazar el diálogo nativo por un modal propio que resuma la cita (fecha, hora, veterinario y animal), advierta que la acción no se puede revertir, ofrezca un campo opcional para el motivo y presente dos botones claros: "Cancelar cita" y "Volver sin cancelar". Guardar el motivo escrito por el usuario en lugar del texto fijo.

##### PROBLEMA #4: El desglose del estado reproductivo mezcla categorías superpuestas
Severidad: 2
Heurística violada: Usability — Estética y diseño minimalista
Problema:

En Reproducción, el gráfico de dona reparte a las 13 hembras reproductivas en Preñadas (4) y Vacías (9), pero la tabla contigua lista seis categorías con porcentajes: Preñadas 30.8 %, Vacías 69.2 %, En celo 0 %, Problemas reproductivos 0 %, Próximos partos 7.7 % y Requieren seguimiento 7.7 %. Las dos últimas no son estados excluyentes, sino subconjuntos de otras categorías, por lo que la suma de la tabla supera el 100 % y el usuario debe leer una nota al pie para entender por qué. La información adicional compite con la información relevante y obliga a un esfuerzo de interpretación innecesario.

<img src="assets/heuristics-evidence/p4-reproduccion.png" width="500"/>

Recomendación:

Separar visualmente los estados excluyentes (preñada, vacía, en celo, con problemas) de los indicadores derivados (próximos partos, requieren seguimiento), por ejemplo mostrando estos últimos solo en las tarjetas superiores. Así la tabla suma 100 % y la nota explicativa deja de ser necesaria.

##### PROBLEMA #5: Fechas en formato técnico dentro de los mensajes de notificación
Severidad: 2
Heurística violada: Usability — Relación entre el sistema y el mundo real
Problema:

En el centro de notificaciones, la fecha y hora de cada aviso se muestra correctamente ("06 oct 2026, 20:18"), pero el texto del mensaje incorpora fechas con formato ISO, por ejemplo: "Se registró el plan Plan de Alimentación - Gyarados, desde 2026-10-06 hasta 2026-10-12". El mensaje se genera con la fecha sin formatear, de modo que el usuario encuentra dos formatos de fecha en una misma tarjeta. Según Nielsen, el sistema debe hablar el lenguaje del usuario y no el de la base de datos.

<img src="assets/heuristics-evidence/p5-notificaciones.png" width="500"/>

Recomendación:

Formatear las fechas antes de componer el texto de la notificación, utilizando el mismo formato definido para toda la aplicación, por ejemplo: "desde el 6 de octubre hasta el 12 de octubre de 2026".

##### PROBLEMA #6: Textos con jerga interna o errores de redacción en Alimentación
Severidad: 1
Heurística violada: Usability — Relación entre el sistema y el mundo real
Problema:

La pantalla de Alimentación muestra la etiqueta "Módulo Operativo" junto al título, un término de uso interno del equipo que no aporta información al ganadero. La tarjeta "Alertas" muestra "Sin alertas" con tipografía grande y color naranja de advertencia, de modo que una situación sin problemas se presenta con el mismo color que usa la aplicación para señalar riesgos. Además, en otras pantallas se encuentran errores de concordancia como "1 registros" en la pestaña Salud del ganado. Estos detalles no impiden usar la aplicación, pero restan profesionalismo y pueden generar dudas sobre el significado de los colores.

<img src="assets/heuristics-evidence/p6-alimentacion.png" width="500"/>

Recomendación:

Eliminar la etiqueta "Módulo Operativo", usar un color neutro o verde cuando no hay alertas, reservando el naranja para alertas activas, y aplicar plurales según la cantidad ("1 registro", "2 registros").

## 5.4. Video About-the-Product

El Video About-the-Product de Hatarium presenta, con un tono promocional, el modelo de negocio de Vantara y las principales características de la plataforma de gestión ganadera. En el video se muestra un recorrido por los módulos principales —gestión de ganado y lotes, historial clínico veterinario, seguimiento reproductivo, control de alimentación y notificaciones— y se incluye la opinión de un productor ganadero que participó en las entrevistas de validación, evidenciando el valor de la solución para los segmentos objetivo.

<img src="assets/about-the-product.png" width="500"/>

**Evidencia:**

| Tiempo Inicio | Tiempo Fin |
| :---: | :---: |
| 00:00 | 13:02 |

**YouTube:** [About-the-product](https://youtu.be/6qorrOf7LjU)


# Conclusiones y Recomendaciones

## Conclusiones

- Hatarium responde a una necesidad real del sector ganadero, al centralizar la información relacionada con el ganado y su atención veterinaria. A partir de las entrevistas, se identificó que el manejo de información clínica y el seguimiento de los animales pueden resultar dispersos y poco eficientes cuando no existe una herramienta especializada.

- La gestión de historiales clínicos es uno de los principales aportes de la solución. Hatarium permite organizar información relevante de cada animal, facilitando que el veterinario pueda consultar antecedentes y tomar decisiones con mayor información durante una atención.

- El seguimiento de tratamientos y controles veterinarios mejora la continuidad de la atención. La propuesta permite registrar información como tratamientos, vacunas y controles, evitando depender exclusivamente de registros manuales o información dispersa.

- El proyecto se diseñó considerando las necesidades de sus usuarios principales, especialmente veterinarios y productores ganaderos. Las funcionalidades fueron definidas a partir de sus necesidades y posteriormente representadas mediante historias de usuario, flujos, wireframes y mockups.

- El análisis del dominio permitió estructurar mejor la solución. Mediante Event Storming y la identificaación de Bounded Contexts, se logró separar las principales responsabilidades del sistema y representar de manera más clara cómo interactúan los diferentes procesos relacionados con la gestión del ganado y la salud animal.

- El diseño de la interfaz busca facilitar el acceso a información importante sin sobrecargar al usuario. La aplicación de Style Guidelines, jerarquía tipográfica, colores, componentes y principios de diseño permitió construir una propuesta visual consistente y orientada a la usabilidad.

- Los prototipos permiten validar la solución antes de su implementación. Los wireframes muestran la estructura y navegación, mientras que los mockups permiten visualizar la experiencia final con mayor detalle. Los wireflows y user flows complementan esto mostrando cómo el usuario completa tareas concretas dentro del sistema.

- Hatarium tiene potencial para convertirse en una herramienta integral de gestión veterinaria y ganadera. La estructura planteada permite incorporar posteriormente nuevas funcionalidades, como reportes, indicadores de salud, alertas, seguimiento histórico y otras herramientas que ayuden a mejorar la gestión de los animales.

## Recomendaciones

Se recomienda que Vantara priorice el desarrollo y validación de un producto mínimo viable de Hatarium, enfocado inicialmente en las necesidades principales de los ganaderos: registro de animales, organización por lotes, historiales clínicos, control de alimentación, seguimiento reproductivo y alertas sanitarias. Estas funciones deben ser sencillas, accesibles desde dispositivos móviles y adaptadas a contextos donde la conectividad puede ser limitada.

Como siguiente etapa, se recomienda incorporar el módulo para médicos veterinarios, permitiendo consultar historiales autorizados, registrar diagnósticos, tratamientos, vacunas y citas. Antes de ampliar el producto con reportes o funciones avanzadas, se deben realizar entrevistas y pruebas de usabilidad con ganaderos y veterinarios para comprobar que las tareas principales se completan de manera clara y eficiente. Los resultados deben utilizarse para priorizar el backlog y corregir las dificultades encontradas.

Finalmente, se recomienda completar la documentación pendiente de los capítulos de requisitos, diseño, implementación y validación, incluyendo entrevistas, historias de usuario, diagramas, evidencias de desarrollo y resultados de pruebas. También es importante unificar el uso de los nombres AgroCare, Vantara y Hatarium en todo el informe y la página web, además de reforzar la seguridad, los permisos de acceso, las copias de respaldo y la accesibilidad de la plataforma.

# Bibliografía

Agronegocios. (2023, 5 mayo). Cinco apps que le ayudan a gestionar una finca dedicada a las actividades ganaderas. AGRONEGOCIOS. https://www.agronegocios.co/finca/cinco-apps-que-le-ayudan-a-gestionar-una-finca-dedicada-a-las-actividades-ganaderas-3609083


# Video About-the-Team

En este video hemos explicado las actividades realizadas y cómo hemos trabajado en equipo durante el desarrollo de nuestro producto Hatarium. Incluye escenas de las sesiones de trabajo real del equipo, la retrospectiva del grupo y el testimonio ante cámara de cada integrante describiendo las actividades realizadas, los outcomes alcanzados y las competencias desarrolladas a lo largo del proyecto.

<div align="center">
  <img src="assets/about-the-team.png" alt="About The Team" style="max-width: 60%; border-radius: 12px; box-shadow: 0 4px 12px rgba(0,0,0,0.2);">
</div>

**Link del video:** [About-the-Team](https://youtu.be/Z8x_SzgnmT8)

# Anexos

| Recurso | URL |
| :--- | :--- |
| Organización del proyecto | https://github.com/upc-pre-202620-1asi0729-7800-vantara |
| Repositorio del reporte | https://github.com/upc-pre-202620-1asi0729-7800-vantara/vantara-report |
| Repositorio de la Landing Page | https://github.com/upc-pre-202620-1asi0729-7800-vantara/vantara-website |
| Repositorio del Frontend | https://github.com/upc-pre-202620-1asi0729-7800-vantara/vantara-webapp |
| Repositorio del Backend | https://github.com/upc-pre-202620-1asi0729-7800-vantara/vantara-platform |
| Repositorio de la Fake API | https://github.com/upc-pre-202620-1asi0729-7800-vantara/vantara-fake-api |
| Landing Page desplegada | https://upc-pre-202620-1asi0729-7800-vantara.github.io/vantara-website/ |
| Frontend desplegado | https://polite-glacier-00ccb7310.3.azurestaticapps.net/ |
| Backend desplegado (Swagger UI) | http://13.184.100.191:8080/swagger-ui/index.html |
| Video de exposición AV2 | https://upcedupe-my.sharepoint.com/%3Av%3A/g/personal/u202516291_upc_edu_pe/IQA3Q6SFnnKcSqA2dsvJWXjnAQuHNjS4v_lhtnn2gU11NFU?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=bbEqnL |
| Video de exposición TB1 | https://upcedupe-my.sharepoint.com/%3Av%3A/g/personal/u202516291_upc_edu_pe/IQBGTMvD37YeR4EcZPbAdspUAWpLNOw2wADaFhpQJ_WRIh8?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=nvQ6ow |
| Video de exposición TB2 | https://upcedupe-my.sharepoint.com/%3Av%3A/g/personal/u202516291_upc_edu_pe/IQDluUM3KibRRJeNfWaql1d3AaBCzYtiJvZxFvfzsPm2wLE?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=So3d9j |
| Video About-the-Product | https://youtu.be/6qorrOf7LjU |
| Video About-the-Team | https://youtu.be/Z8x_SzgnmT8 |
