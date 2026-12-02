# Sistema de gestión y seguimiento de solicitudes de clientes para una empresa corredora de seguros

**Integrantes del Scrum Team:**

- Seidy Alanis — Product Owner.
- Walbyn González — Scrum Master.
- Víctor Díaz — Developer (frontend y diseño de interfaz).
- Julián Pérez — Developer (backend).
- Michelle Álvarez — Developer (QA).

## Historial de versiones

Este historial registra las entregas y los cambios importantes del documento. Una versión puede incluir varios commits; no se crea una versión por cada ajuste de un borrador.

| Versión | Semana | Fecha | Autor | Avance realizado |
| --- | --- | --- | --- | --- |
| 0.1 | 2 | 23/09/2026 | Walbyn González | Documentación de la propuesta inicial: problema, sistema propuesto, roles, valor esperado y objetivos. |
| 0.2 | 2 | 26/09/2026 | Walbyn González y Seidy Alanis | Análisis de interesados (registro, mapa Poder–Interés e interesados críticos) y selección del Enfoque Híbrido de desarrollo.|
| 0.3 | 3 | 01/10/2026 | Walbyn González | Definición del Scrum Team y distribución de responsabilidades de gestión, desarrollo, diseño, arquitectura y calidad. |
| 0.4 | 3 | 03/10/2026 | Seidy Alanis | Incorporación del acta de inicio, los factores ambientales (EEFs) y el diseño del Canvas del Proyecto. |
| 0.5 | 4 | 10/10/2026 | Seidy Alanis | Reorganización del documento con base en la guía para conformar el expediente. Además, incluye el Product Goal y las etapas del ciclo de vida. |
| 0.6 | 4 | 10/10/2026 | Seidy Alanis | Planteamiento del primer sprint del proyecto. |
| 0.7 | 4 | 10/10/2026 | Seidy Alanis | Elaboración del backlog inicial, sprint backlog y mecanismo de seguimiento.|
| 0.8 | 5 | 18/10/2026 | Seidy Alanis | Redacción del detalle de las historias de usuario, corrección del backlog y ampliación de actividades en los sprints.|
| 0.9 | 5 | 18/10/2026 | Seidy Alanis | Referencia de los apartados solicitados para esta semana (alcance, product backlog y criterios de aceptación). |
| 0.10 | 6 | 22/10/2026 | Walbyn González | Ampliación y ajuste de los criterios de aceptación dentro de cada historia de usuario, incluyendo validaciones, manejo de errores, conservación de datos, actualización del panel y restricciones de acceso por rol. Simplificación de su redacción y eliminación de la palabra «capacidad» en la planificación de los sprints. |
| 0.11 | 6 | 22/10/2026 | Walbyn González | Elaboración del plan temporal, matriz de estimaciones, cronograma de entregas por sprint, gráfico burndown planificado y estimación de costos del proyecto. |
| 0.12 | 6 | 22/10/2026 | Walbyn González y Seidy Alanis | Incorporación de HU-03 para editar solicitudes, con validación, guardado, cancelación y conservación del seguimiento; renumeración de historias y actualización del backlog, estimaciones y cronograma. |
| 0.13 | 7 | 31/10/2026 | Seidy Alanis | Elaboración del plan de comunicación: matriz de comunicación, eventos, reglas del equipo y escalamiento de impedimentos y conflictos. Ajuste del registro de interesados en la frecuencia de seguimiento de la Gerencia y la estrategia para las compañías aseguradoras. |
| 0.14 | 7 | 31/10/2026 | Seidy Alanis | Configuración del tablero Kanban en Jira: definición de Terminado del desarrollo, columnas y su relación con la DoD, límites WIP por columna y regla para mover una tarjeta a «Hecho». |
| 0.15 | 8 | 10/11/2026 | Walbyn González | Incorporación de la columna «Autor» en el historial de versiones. Corrección de errores ortográficos y de redacción. |
| 0.16 | 8 | 10/11/2026 | Walbyn González | Ajuste de la duración del Sprint 1 de análisis a dos semanas (30/09/2026 – 14/10/2026), con el Product Backlog inicial como entregable, y desplazamiento de los Sprints 2 a 5 para completar diez semanas con entrega final el 09/12/2026. Actualización del plan temporal, la planificación de sprints, el cronograma de entregas y el gráfico burndown. |
| 0.17 | 8 | 10/11/2026 | Walbyn González | Estimación de los costos del proyecto según la duración de los sprints, la dedicación del equipo y la reserva de contingencia. |
| 0.18 | 8 | 10/11/2026 | Walbyn González | Incorporación de la matriz de 17 riesgos y su imagen de probabilidad e impacto; plan de mitigación con respuesta, dueño, fecha de revisión y disparador; acciones completas en los Sprint Backlogs, con bordes, divisiones verticales y encabezados grises. Los criterios de aceptación se mantienen sin cambios. |
| 0.19 | 8 | 11/11/2026 | Walbyn González | Traslado de las 17 mitigaciones al Product Backlog Inicial. |
| 0.20 | 9 | 11/11/2026 | Seidy Alanis | Elaboración del acta de cierre del Sprint 1, que reemplaza los eventos de cierre anteriores, con la estructura de Sprint Review (asistentes, Sprint Goal, cumplimiento de la DoD, retroalimentación, cambios al backlog y estado del release) y de Sprint Retrospective (formato Start/Stop/Continue, evidencia y acciones de mejora con dueño, fecha y verificación). |
| 0.21 | 9 | 18/11/2026 | Seidy Alanis | Ajuste del acta de cierre del Sprint 1: se incorporan la Gerencia y los Administradores como interesados asistentes y su retroalimentación, según el plan de comunicación. |
| 0.22 | 9 | 25/11/2026 | Walbyn González | Definición del equipo Scrum de cinco integrantes, con dos en el Sprint 1 y cinco en los sprints 2 a 5. Presupuesto de ₡1.936.000 con contingencia y selección de los nueve riesgos de prioridad alta. |
| 0.23 | 10 | 25/11/2026 | Walbyn González | Incorporación del registro de cambios con dos solicitudes simuladas a partir del R-13 y propuesta de nueve acuerdos de trabajo verificables. |
| 0.24 | 10 | 26/11/2026 | Walbyn González | Restauración de los 17 riesgos en la matriz, su imagen y el plan de mitigación (el Product Backlog conserva solo los nueve de prioridad alta). Responsables de las tareas de los sprints 2 a 5 y dueños de las mitigaciones según la función de cada integrante del equipo. |
| 0.25 | 10 | 30/11/2026 | Walbyn González | Revisión general de coherencia: ajuste de roles en la Daily, la DoD y el WIP (3 en proceso); incorporación del panel de control y los reportes al alcance y los objetivos; datos semilla para las cuentas iniciales (HU-01); unificación del nombre del Sprint 1; vinculación de RSK-13 con CR-01 y ajuste de CR-02; y separación de decisiones de alcance entre la Product Owner (sprints) y la Gerencia (proyecto). |
| 0.26 | 10 | 01/12/2026 | Walbyn González | Tras incorporarse nuevos integrantes al equipo de desarrollo y de QA, se encontraron inconsistencias y se realizaron los cambios: se agregan las tareas de QA TSK-04.5 y TSK-05.5 (Michelle Álvarez) a los sprints 4 y 5, y se actualizan los puntos de HU-06 a HU-09 (44 SP en total), los sprints 4 y 5 (12 y 10 SP), las estimaciones, el burndown, el cronograma de entregas y el Product Backlog.|
| 0.27 | 10 | 01/12/2026 | Seidy Alanis | Actualización de estados (Sprints 2 a 4 finalizados y Sprint 5 en proceso; HU-01 a HU-07 terminadas). Plan de mitigación con estrategia de respuesta, plan de contingencia, riesgo residual y adquisiciones críticas (proveedor, tipo de contrato y plan de salida). Incorporación de los criterios de calidad y la estrategia de validación. |
| 0.28 | 10 | 01/12/2026 | Seidy Alanis | Incorporación de la matriz RACI por roles; confirmación del Encargado de TI; aceptación del incremento por la Product Owner con retroalimentación de la Gerencia; línea real en el burndown y columna de puntos reales en el cronograma; registro del resultado del puño de cinco de los Working Agreements. |


---

## Tabla de Contenidos

[Semana 1](#semana-1)

- [1. Acta de inicio (Project Charter)](#1-acta-de-inicio-project-charter)
  - [Planteamiento del problema](#planteamiento-del-problema)
  - [Proyecto propuesto](#proyecto-propuesto)
    - [Administrador](#administrador)
    - [Colaborador](#colaborador)
  - [Valor esperado](#valor-esperado)
  - [Objetivos](#objetivos)
    - [Objetivo general](#objetivo-general)
    - [Objetivos específicos](#objetivos-específicos)
  - [Alcance y límites generales](#alcance-y-límites-generales)
    - [Inclusiones (Dentro del Alcance)](#inclusiones-dentro-del-alcance)
    - [Exclusiones (Fuera del Alcance)](#exclusiones-fuera-del-alcance)

- [2. Product Goal](#2-product-goal)

- [3. Scrum Team](#3-scrum-team)
  - [Asignación de responsabilidades de Scrum](#asignación-de-responsabilidades-de-scrum)
  - [Distribución de funciones técnicas](#distribución-de-funciones-técnicas)

[Semana 2](#semana-2)

- [4. Contexto organizacional](#4-contexto-organizacional)
  - [Factores Ambientales de la Empresa (EEFs)](#factores-ambientales-de-la-empresa-eefs)
    - [Factores Internos](#factores-internos)
    - [Factores Externos](#factores-externos)
  - [Canvas del Proyecto](#canvas-del-proyecto)

- [5. Mapa de interesados](#5-mapa-de-interesados)
  - [Identificación de los interesados](#identificación-de-los-interesados)
  - [Registro de interesados](#registro-de-interesados)
  - [Valoración del poder y el interés](#valoración-del-poder-y-el-interés)
  - [Mapa Poder–Interés](#mapa-poderinterés)
  - [Interesados críticos](#interesados-críticos)

- [6. Restricciones](#6-restricciones)

[Semana 3](#semana-3)

- [1. Ciclo de vida del proyecto](#1-ciclo-de-vida-del-proyecto)
  - [Enfoque de Desarrollo del Proyecto](#enfoque-de-desarrollo-del-proyecto)
  - [Etapas del ciclo de vida](#etapas-del-ciclo-de-vida)

- [2. Primer Sprint](#2-primer-sprint)
    - [Plan del Sprint — Sprint #1](#plan-del-sprint--sprint-1)
      - [1. Información General](#1-información-general)
      - [2. Meta del Sprint (Sprint Goal)](#2-meta-del-sprint-sprint-goal)
      - [3. Sprint Backlog (Tareas de Análisis)](#3-sprint-backlog-tareas-de-análisis)
      - [4. Plan de Ejecución y Estrategia](#4-plan-de-ejecución-y-estrategia)
      - [5. Criterios de Aceptación Globales y Definición de Terminado (DoD)](#5-criterios-de-aceptación-globales-y-definición-de-terminado-dod)
    - [Acta de cierre del Sprint 1](#acta-de-cierre-del-sprint-1)
      - [Acta de Sprint Review — Sprint 1](#acta-de-sprint-review--sprint-1)
      - [Sprint Retrospective — Sprint 1](#sprint-retrospective--sprint-1)

[Semana 4](#semana-4)

- [1. Product Backlog Inicial](#1-product-backlog-inicial)

- [2. Especificación Detallada de Historias de Usuario](#2-especificación-detallada-de-historias-de-usuario)
    - [HU-01: Autenticación y Control de Acceso](#hu-01-autenticación-y-control-de-acceso)
    - [HU-02: Registro Centralizado de Solicitudes](#hu-02-registro-centralizado-de-solicitudes)
    - [HU-03: Edición de Solicitudes](#hu-03-edición-de-solicitudes)
    - [HU-04: Actualización de Estados y Seguimiento](#hu-04-actualización-de-estados-y-seguimiento)
    - [HU-05: Búsqueda y Filtros de Trámites](#hu-05-búsqueda-y-filtros-de-trámites)
    - [HU-06: Gestión de Usuarios (Módulo Administrador)](#hu-06-gestión-de-usuarios-módulo-administrador)
    - [HU-07: Panel de Control y Visibilidad General (Módulo Administrador)](#hu-07-panel-de-control-y-visibilidad-general-módulo-administrador)
    - [HU-08: Bitácora de Observaciones y Comentarios](#hu-08-bitácora-de-observaciones-y-comentarios)
    - [HU-09: Módulo de Reportes y Exportación](#hu-09-módulo-de-reportes-y-exportación)


- [3. Planificación de Sprints del Proyecto](#3-planificación-de-sprints-del-proyecto)
  - [Sprint 1 — Análisis de Requerimientos y Reglas de Negocio](#sprint-1--análisis-de-requerimientos-y-reglas-de-negocio)
  - [Sprint 2 — Autenticación y Módulo de Registro de Solicitudes](#sprint-2--autenticación-y-módulo-de-registro-de-solicitudes)
  - [Sprint 3 — Gestión de Estados, Seguimiento y Búsqueda con Filtros](#sprint-3--gestión-de-estados-seguimiento-y-búsqueda-con-filtros)
  - [Sprint 4 — Módulo de Administración de Usuarios y Panel de Control](#sprint-4--módulo-de-administración-de-usuarios-y-panel-de-control)
  - [Sprint 5 — Bitácora Avanzada, Reportes y Cierre del Sistema](#sprint-5--bitácora-avanzada-reportes-y-cierre-del-sistema)
- [4. Mecanismos de Seguimiento y Control](#4-mecanismos-de-seguimiento-y-control)


[Semana 5](#semana-5)

- [Declaración de Alcance](#declaración-de-alcance)
- [Product Backlog Priorizado](#product-backlog-priorizado)
- [Criterios de Aceptación](#criterios-de-aceptación)

[Semana 6](#semana-6)

- [Plan temporal](#plan-temporal)
- [Estimaciones](#estimaciones)
- [Cronograma de entregas](#cronograma-de-entregas)
- [Costos](#costos)

[Semana 7](#semana-7)

- [Plan de comunicación](#plan-de-comunicación)
  - [1. Matriz de comunicación](#1-matriz-de-comunicación)
  - [2. Eventos de comunicación](#2-eventos-de-comunicación)
  - [3. Reglas del equipo](#3-reglas-del-equipo)
  - [4. Escalamiento de impedimentos y conflictos](#4-escalamiento-de-impedimentos-y-conflictos)

- [Criterios de calidad](#criterios-de-calidad)

- [Tablero Kanban en Jira](#tablero-kanban-en-jira)
  - [Definición de Terminado (DoD) del desarrollo](#definición-de-terminado-dod-del-desarrollo)
  - [Columnas del tablero](#columnas-del-tablero)
  - [Límite WIP por columna](#límite-wip-por-columna)
  - [Regla para mover una tarjeta a "Hecho"](#regla-para-mover-una-tarjeta-a-hecho)

- [Estrategia de validación](#estrategia-de-validación)

[Semana 8](#semana-8)

- [Matriz de riesgos](#matriz-de-riesgos)
- [Plan de mitigación](#plan-de-mitigación)

[Semana 9](#semana-9)

- [Matriz de responsabilidades (RACI)](#matriz-de-responsabilidades-raci)
- [Acta de Sprint Review y Sprint Retrospective](#acta-de-sprint-review-y-sprint-retrospective)

[Semana 10](#semana-10)

- [Registro de Solicitudes de Cambio](#registro-de-solicitudes-de-cambio)
- [Acuerdos de trabajo (Working Agreements)](#acuerdos-de-trabajo-working-agreements)


---

## Semana 1

## 1. Acta de inicio (Project Charter)

### Planteamiento del problema

Una empresa corredora de seguros recibe diariamente solicitudes y consultas de sus clientes relacionadas con sus pólizas y servicios por diferentes medios, como llamadas telefónicas, correos electrónicos, presencial y WhatsApp. Al utilizar varios canales, se vuelve más difícil mantener las solicitudes organizadas y darles un seguimiento adecuado, debido a que no se cuenta con un mecanismo que permita conocer fácilmente el estado de cada solicitud, quién es el responsable y cuánto tiempo lleva siendo atendida.

Esta situación puede generar dificultades para llevar un control adecuado de las solicitudes y para disponer de información clara sobre el proceso de atención al cliente. Además, puede provocar retrasos, solicitudes repetidas o que algunos casos que requieren seguimiento no sean identificados oportunamente.

Por esta razón, surge la necesidad de analizar cómo se gestionan actualmente las solicitudes de los clientes, identificar las principales dificultades del proceso y buscar una alternativa que permita mejorar su organización, seguimiento y atención, tomando en cuenta las necesidades de los clientes y de las personas involucradas en el proceso.

### Proyecto propuesto

Desarrollar un sistema web para la gestión y seguimiento de solicitudes de clientes de una empresa corredora de seguros. El sistema permitirá centralizar en un solo lugar las solicitudes que actualmente pueden recibirse por diferentes medios, facilitando su registro, organización y seguimiento.

La propuesta contemplará el registro de cada solicitud con información como los datos del cliente, tipo de consulta o solicitud, número de póliza, fecha de ingreso, canal por el cual fue recibida, colaborador responsable, aseguradora responsable de atender, prioridad y estado. El colaborador que registre la solicitud quedará automáticamente asignado como responsable de su gestión. Los estados podrían incluir opciones como recibido, pendiente de requisito, enviado a aseguradora y finalizado, permitiendo conocer de manera rápida en qué situación se encuentra cada caso.

El sistema contará con dos roles principales:

#### Administrador

- Gestionar usuarios.
- Consultar el estado general de los trámites mediante un panel de control con indicadores.
- Generar reportes de los trámites y exportarlos a PDF o Excel.
- Registrar solicitudes.
- Gestionar los trámites registrados.
- Actualizar los estados.
- Registrar observaciones o actualizaciones del trámite.
- Consultar y filtrar solicitudes para dar seguimiento.

#### Colaborador

- Registrar solicitudes.
- Gestionar los trámites registrados.
- Actualizar los estados.
- Registrar observaciones o actualizaciones del trámite.
- Consultar y filtrar solicitudes para dar seguimiento.

Además, el sistema permitirá consultar y filtrar las solicitudes para facilitar la búsqueda de casos específicos y dar seguimiento a aquellos que aún se encuentren pendientes. También se podrán registrar observaciones o actualizaciones realizadas durante la atención, de manera que exista un historial básico de cada solicitud.

La solución estará orientada a facilitar el trabajo de las personas encargadas de la atención al cliente, proporcionando una herramienta que permita mantener la información organizada, reducir la pérdida de seguimiento y disponer de información más clara sobre las solicitudes recibidas.

### Valor esperado

Se espera que el sistema permita mejorar la organización y el seguimiento de las solicitudes de los clientes, centralizando la información en una sola plataforma y facilitando el control de cada trámite.

Con la implementación del sistema se espera:

- Mantener las solicitudes organizadas y centralizadas.
- Conocer el estado actual de cada trámite.
- Identificar fácilmente al colaborador responsable de cada solicitud.
- Facilitar el seguimiento de los trámites pendientes.
- Mantener un registro de las observaciones y actualizaciones realizadas.
- Facilitar la consulta y búsqueda de solicitudes mediante filtros.
- Reducir el riesgo de que una solicitud quede sin seguimiento.
- Proporcionar al administrador información general sobre el estado de los trámites, mediante un panel de control y reportes exportables.

### Objetivos

#### Objetivo general

Desarrollar un sistema web para la gestión y seguimiento de solicitudes de clientes de una empresa corredora de seguros, que facilite el registro, control y consulta de los trámites recibidos por los diferentes medios de atención.

#### Objetivos específicos

1. Analizar el proceso actual de recepción y seguimiento de las solicitudes de los clientes, identificando las principales dificultades del proceso.

2. Definir los requerimientos del sistema web de acuerdo con las necesidades de los administradores y colaboradores.

3. Desarrollar un sistema web para el registro, gestión y seguimiento de las solicitudes de los clientes.

4. Implementar mecanismos de búsqueda y filtrado que faciliten la localización de solicitudes según diferentes criterios.

5. Ofrecer al administrador un panel de control con indicadores y reportes exportables a PDF y Excel para supervisar el estado general de los trámites.

### Alcance y límites generales

Con base en la descripción y roles definidos en el [proyecto propuesto](#proyecto-propuesto), el alcance del proyecto comprende:

#### Inclusiones (Dentro del Alcance)

* **Gestión de solicitudes:** Registro y edición de los datos de trámites ingresando datos del cliente, tipo de consulta, número de póliza, fecha, canal de ingreso, aseguradora responsable, prioridad y estado inicial.
* **Asignación automática:** El usuario que registra la solicitud queda asignado automáticamente como el colaborador responsable.
* **Seguimiento y bitácora:** Actualización de estados del trámite (*recibido, pendiente de requisito, enviado a aseguradora, finalizado*) y registro de observaciones/actualizaciones.
* **Búsqueda y filtrado:** Motor de búsqueda con filtros por diversos criterios para localizar casos y dar seguimiento a trámites pendientes.
* **Gestión de accesos y roles:**
  * **Colaborador:** Funciones operativas de registro, gestión de trámites, actualización de estados, observaciones y consultas con filtros.
  * **Administrador:** Acceso total a todas las funciones del sistema, consulta del estado general de las solicitudes y módulo para la gestión de usuarios.
* **Panel de control y reportes (exclusivo del Administrador):** Panel con indicadores y gráficos del estado general de los trámites, y generación de reportes con filtros exportables a PDF y Excel.

#### Exclusiones (Fuera del Alcance)

* **Acceso a clientes finales:** El sistema es para uso exclusivo del personal interno de la corredora; no contempla usuarios ni portal de consulta para clientes externos.
* **Integraciones automáticas con aseguradoras o mensajería:** No incluye conexión API automatizada con sistemas de aseguradoras ni envío/recepción automática de mensajes (WhatsApp API, SMS, etc.).
* **Gestión financiera o de cobros:** No abarca facturación, pagos ni cobros de pólizas.


## 2. Product Goal

Centralizar el registro y el historial de solicitudes en una plataforma web que permita a administradores y colaboradores consultar el responsable y el estado actualizado de cada trámite registrado, para reducir el riesgo de que los casos pendientes queden sin seguimiento.

## 3. Scrum Team

El Scrum Team tiene cinco integrantes. Seidy Alanis es el Product Owner, Walbyn González es el Scrum Master, y Víctor Díaz, Julián Pérez y Michelle Álvarez son los Developers.

### Asignación de responsabilidades de Scrum

| Responsabilidad | Integrante asignado | Funciones principales |
| --- | --- | --- |
| **Product Owner** | Seidy Alanis | Definir el objetivo del producto; mantener actualizada la lista de tareas pendientes del producto; aclarar los requisitos de registro, seguimiento y consulta de solicitudes con los interesados; revisar que las funcionalidades respondan a las necesidades del negocio. |
| **Scrum Master** | Walbyn González | Ofrece asesoramiento sobre los procesos y metodologías al propietario del producto, a los desarrolladores y a las partes interesadas. Además, actúa como agente de cambio y facilita el desarrollo organizacional. |
| **Developers** | Víctor Díaz, Julián Pérez y Michelle Álvarez | Planificar el trabajo de cada Sprint; analizar, diseñar, desarrollar y probar las funcionalidades; integrar los componentes del sistema y cumplir los criterios de calidad acordados en la Definición de Terminado. |

### Distribución de funciones técnicas

Los Developers se distribuyen el trabajo de frontend y diseño de interfaz, backend y pruebas. Seidy Alanis aclara los requisitos y Walbyn González facilita la coordinación del equipo.

| Función técnica | Responsable principal | Actividades en el proyecto |
| --- | --- | --- |
| **Integración de frontend y backend** | Víctor Díaz y Julián Pérez | Construir e integrar las interfaces, la lógica del sistema y el acceso a la base de datos; corregir errores y entregar funcionalidades completas. |
| **Frontend y diseño de interfaz** | Víctor Díaz | Diseñar prototipos y flujos de navegación e implementar las pantallas de registro, consulta y seguimiento de solicitudes, filtros y formularios; adaptar las interfaces a distintos dispositivos. |
| **Backend** | Julián Pérez | Implementar la lógica de solicitudes, cambios de estado, asignación de responsables, observaciones, autenticación y permisos de Administrador y Colaborador. Definir y documentar el modelo de datos. |
| **QA** | Michelle Álvarez, con apoyo de Víctor Díaz y Julián Pérez | Definir criterios de aceptación; diseñar y ejecutar pruebas de registro, filtros, estados y permisos; registrar defectos y comprobar sus correcciones. |
| **Documentación técnica** | Equipo desarrollador | Mantener actualizados los requisitos, las decisiones técnicas, los resultados de pruebas y las instrucciones de uso del sistema. |

## Semana 2

## 4. Contexto organizacional

Una empresa corredora de seguros recibe diariamente solicitudes y consultas de sus clientes relacionadas con sus pólizas y servicios por diferentes medios, como llamadas telefónicas, correos electrónicos, presencial y WhatsApp. Al utilizar varios canales, se vuelve más difícil mantener las solicitudes organizadas y darles un seguimiento adecuado, debido a que no se cuenta con un mecanismo que permita conocer fácilmente el estado de cada solicitud, quién es el responsable y cuánto tiempo lleva siendo atendida.

### Factores Ambientales de la Empresa (EEFs)

Los Factores Ambientales de la Empresa son condiciones internas y externas que no están bajo el control directo del equipo de desarrollo, pero que influyen, condicionan y orientan las decisiones del proyecto.

#### Factores Internos

* **Cultura operacional y canales dispersos:** La corredora atiende clientes por teléfono, correo, WhatsApp y presencialmente sin un flujo estandarizado. El sistema debe adaptarse a esta realidad multicanal para facilitar su adopción.
* **Infraestructura de TI:** La elección de tecnologías, el servidor de alojamiento (*hosting*) y la base de datos deberán ajustarse a la infraestructura disponible y a las condiciones que se confirmen con la empresa.
* **Estructura organizacional:** Definición clara de permisos y roles de trabajo (Administrador y Colaborador) según las funciones de la empresa.

#### Factores Externos

* **Normativa legal y privacidad:** Manejo de datos sensibles de clientes y pólizas sujeto a la legislación vigente de protección de datos personales (*Ley N° 8968*).
* **Entorno con Aseguradoras:** Las compañías aseguradoras operan con sus propias plataformas y tiempos. El sistema registrará el envío del trámite a la aseguradora correspondiente sin requerir integraciones API directas.
* **Expectativas de los clientes:** Los clientes no interactúan con el sistema, pero esperan respuestas rápidas cuando consultan a su colaborador por los canales tradicionales.

---


### Canvas del Proyecto

El Canvas del Proyecto sintetiza los aspectos fundamentales de gobernanza, alcance, interesados y restricciones para el desarrollo del sistema de gestión de solicitudes de la Corredora de Seguros:

![Canvas del Proyecto](Imagenes/canva-proyecto.png)

## 5. Mapa de interesados

### Identificación de los interesados

- Empresa corredora de seguros.
- Gerencia de la corredora.
- Administradores.
- Colaboradores.
- Clientes de la corredora.
- Compañías aseguradoras.
- Equipo desarrollador.
- Encargado/área de TI.

### Registro de interesados

Las actitudes y puntuaciones son estimaciones iniciales pendientes de validar.

| Interesado | Rol / relación | Necesidad | Poder (1–5) | Interés (1–5) | Actitud | Estrategia |
| --- | --- | --- | --- | --- | --- | --- |
| 1. Empresa corredora de seguros | Organización donde se implementará el sistema y principal beneficiaria. | Centralizar las solicitudes y mejorar la continuidad de la atención. | 5 | 5 | Favorable. | Gestionar de cerca: validar el beneficio y la adecuación del sistema a sus procesos mediante sus representantes. |
| 2. Gerencia de la corredora | Autoriza decisiones, alcance y recursos del proyecto. | Conocer el avance y controlar el alcance y los recursos. | 5 | 5 | Favorable. | Gestionar de cerca: acordar prioridades y revisar avances cada dos semanas. |
| 3. Administradores | Gestionan usuarios, definen permisos y supervisan el flujo general de los trámites. | Gestionar usuarios, configurar roles y consultar el estado general de las solicitudes. | 4 | 5 | Favorable. | Gestionar de cerca: validar permisos, estados y consultas. |
| 4. Colaboradores | Registran y gestionan diariamente las solicitudes recibidas por los diversos canales. | Registrar y dar seguimiento a los casos sin duplicar trabajo. | 3 | 5 | Mixta: valoran el seguimiento, pero podrían percibir una mayor carga de registro. | Gestionar de cerca: consultar sus requerimientos de captura, validar la facilidad de las pantallas y capacitarlos en el uso del sistema. |
| 5. Clientes de la corredora | Beneficiarios externos; consultan el avance de sus trámites por medios tradicionales (llamadas, mensajes) sin acceso al sistema. | Recibir atención y seguimiento oportunos sobre sus solicitudes. | 2 | 3 | Favorable. | Mantener informados: asegurar que el sistema brinde datos precisos y actualizados para que el colaborador les responda con rapidez. |
| 6. Compañías aseguradoras | Entidades externas; reciben las solicitudes canalizadas por la corredora mediante sus propias plataformas oficiales. | Recibir la información completa para tramitar las solicitudes en sus plataformas. | 3 | 2 | Neutral. | Monitorear: no interactúan con el sistema; solo se registra a qué aseguradora se envía cada trámite. |
| 7. Equipo desarrollador | Diseña, desarrolla y documenta el sistema. | Contar con requisitos claros y un alcance viable. | 3 | 5 | Favorable. | Mantener informado e involucrar continuamente en las decisiones técnicas. |
| 8. Encargado/área de TI | Apoya la implementación, operación y soporte técnico. | Garantizar funcionamiento, seguridad y soporte. | 4 | 4 | Favorable, sujeto a la viabilidad técnica. | Gestionar de cerca: consultar restricciones técnicas y validar las condiciones de operación. |

### Valoración del poder y el interés

Se utiliza la escala **1 = muy bajo, 2 = bajo, 3 = medio, 4 = alto y 5 = muy alto**.

- **Poder:** capacidad para autorizar, detener o modificar decisiones del proyecto.
- **Interés:** grado en que el resultado del proyecto afecta o importa al interesado.

Las puntuaciones del registro se justifican de la siguiente manera:

- **Empresa corredora de seguros — Poder 5, interés 5:** es la organización beneficiaria y determina si se implementa el sistema. Su autoridad se ejerce mediante sus representantes.
- **Gerencia de la corredora — Poder 5, interés 5:** autoriza recursos y decisiones de alcance, y necesita mejorar el control de las solicitudes. Se distingue de la empresa por su función de decisión; no representa una autoridad adicional independiente.
- **Administradores — Poder 4, interés 5:** aportan criterios para definir permisos, estados y supervisión de trámites. El sistema afecta directamente sus tareas de control.
- **Colaboradores — Poder 3, interés 5:** son los usuarios operativos clave encargados de ingresar la información. Aunque no aprueban recursos, su disposición a utilizar el sistema determina su adopción y éxito operativo.
- **Clientes de la corredora — Poder 2, interés 3:** no interactúan con el sistema ni poseen usuarios en la plataforma. Su interés es medio ya que se enfoca en recibir respuestas oportunas a través de las consultas que realicen al colaborador por los canales tradicionales (llamadas, WhatsApp, correo o presencial).
- **Compañías aseguradoras — Poder 3, interés 2:** operan de forma independiente a la plataforma y reciben las solicitudes por sus propios canales oficiales, por lo que no interactúan con el software de la corredora.
- **Equipo desarrollador — Poder 3, interés 5:** propone soluciones y determina su viabilidad técnica, pero no aprueba por sí solo recursos o cambios de alcance. Su interés es muy alto porque es responsable de construir el sistema.
- **Encargado/área de TI — Poder 4, interés 4:** puede condicionar la implementación según la infraestructura y el soporte disponibles.

### Mapa Poder–Interés

El mapa ubica a los ocho interesados según las puntuaciones del registro. El **poder aumenta hacia arriba** y el **interés hacia la derecha**. Para formar los cuadrantes, se agrupan los valores **1 a 3 como bajos o medios** y los valores **4 a 5 como altos**. Los pares indican **(poder, interés)**.

![Mapa Poder-Interés de la empresa corredora de seguros](Imagenes/mapa_poder-interes.png)


### Interesados críticos

Con base en el mapa Poder–Interés, se determinan tres interesados críticos y la forma en que se involucrarán.

#### **- Gerencia de la corredora (Alto poder y alto interés)**

Autoriza recursos, aprueba el alcance y requiere visibilidad del control de solicitudes.

**Involucramiento:** 

- Reuniones de avance cada dos semanas y demostraciones funcionales. 
- Validar el flujo de estados de solicitudes, revisar avances del cronograma y aprobar las entregas de cada etapa. 


#### **- Colaboradores (Bajo poder y alto interés)**

Son los usuarios operativos finales que ingresan las solicitudes; su adopción determina el éxito del sistema.

**Involucramiento:** 

- Sesiones de diseño cada dos semanas y pruebas continuas de usabilidad.
- Validar prototipos de las pantallas de registro, simplificar la actualización de estados e impartir capacitaciones del uso de la plataforma.


#### **- Encargado/área de TI (Alto poder y alto interés)**

Participará en la validación de la factibilidad técnica, las condiciones de infraestructura y la seguridad de la información.

**Involucramiento:** 

- Mesas de trabajo técnicas al inicio, a mitad del desarrollo y previo al despliegue.
- Acordar el servidor de alojamiento, definir la gestión de base de datos y respaldos, e implementar mecanismos seguros de autenticación.

## 6. Restricciones

* **Infraestructura de TI:** La elección de tecnologías, el servidor de alojamiento (*hosting*) y la base de datos deberán ajustarse a la infraestructura disponible y a las condiciones que se confirmen con la empresa.
* **Acceso a clientes finales:** El sistema es para uso exclusivo del personal interno de la corredora; no contempla usuarios ni portal de consulta para clientes externos.
* **Integraciones automáticas con aseguradoras o mensajería:** No incluye conexión API automatizada con sistemas de aseguradoras ni envío/recepción automática de mensajes (WhatsApp API, SMS, etc.).
* **Gestión financiera o de cobros:** No abarca facturación, pagos ni cobros de pólizas.

---

## Semana 3

## 1. Ciclo de vida del proyecto

### Enfoque de Desarrollo del Proyecto


Debido a las características del proyecto, se requerirá un enfoque híbrido, combinando la previsibilidad y el control de la gestión predictiva con la flexibilidad e iteración de la gestión adaptativa:

**Predictivo (Control, Arquitectura y Reglas de Negocio):** Se empleará para definir formalmente la base del sistema antes del desarrollo masivo. Permitirá establecer la arquitectura de base de datos, las restricciones de infraestructura que se confirmen con la empresa (seguridad, autenticación y respaldos) y la matriz formal de roles y permisos (Administrador vs. Colaborador). Esto facilitará el cumplimiento de las reglas del negocio y el control del alcance, tiempo y presupuesto.


**Adaptativo (Desarrollo incremental del sistema):** Se aplicará mediante ciclos iterativos (sprints) para construir e integrar las interfaces, la lógica de negocio y el almacenamiento de datos, con pruebas de las funcionalidades. Debido a que las solicitudes ingresarán por múltiples canales (WhatsApp, correo, llamadas y atención presencial), la capa visual se validará de forma incremental con los Colaboradores. Esto permitirá ajustar filtros, botones y vistas para optimizar la usabilidad y facilitar la adopción del sistema.


En conclusión, el componente predictivo asegurará la gobernanza, la seguridad y los permisos de acceso del sistema, mientras que el componente adaptativo otorgará la flexibilidad necesaria para diseñar e iterar las pantallas web a la medida de la operación diaria de los colaboradores.

### Etapas del ciclo de vida

| Etapa | Trabajo y resultado esperado |
| --- | --- |
| Inicio | Definir el problema, la propuesta, el Product Goal y el equipo. |
| Análisis inicial — Sprint 1 | Revisar la idea, los roles, los datos y las reglas del sistema para preparar el Product Backlog inicial. |
| Desarrollo incremental — Sprints 2 a 5 | Seleccionar trabajo del backlog y construir, integrar, probar y revisar funcionalidades. La distribución se definirá al priorizar el backlog. |
| Entrega y cierre | Consolidar el expediente, el informe final y la demostración del sistema. |

El análisis inicial se ejecuta como el primer sprint dentro de los cinco sprints contemplados en el proyecto. Tal como establece la dinámica metodológica, es necesario iniciar este ciclo de trabajo para analizar la idea del negocio antes de disponer de la lista definitiva de requerimientos (Product Backlog).

## 2. Primer Sprint

**Estado:** Sprint finalizado y completado.

### Plan del Sprint — Sprint #1

#### 1. Información General
* **Nombre del Sprint:** Sprint 1 — Análisis de Requerimientos y Reglas de Negocio
* **Fecha de Inicio:** 30/09/2026 (Semana 3)
* **Fecha de Fin:** 14/10/2026 (Semana 5)
* **Duración:** 2 semanas
* **Equipo:** 2 personas (Seidy Alanis y Walbyn González) / 11 SP

#### 2. Meta del Sprint (Sprint Goal)
> Analizar la problemática de atención de solicitudes en la corredora de seguros y definir la estructura inicial del sistema para preparar la lista de requerimientos que conformará el Product Backlog.

#### 3. Sprint Backlog (Tareas de Análisis)

<table border="1" cellpadding="10" cellspacing="0" style="width: 100%; border-collapse: collapse; table-layout: fixed; border: 1px solid #8b949e;">
  <colgroup>
    <col style='width: 12%;' />
    <col style='width: 58%;' />
    <col style='width: 10%;' />
    <col style='width: 20%;' />
  </colgroup>
  <thead>
    <tr>
      <th bgcolor="#d0d0d0" scope="col" style="border: 1px solid #8b949e; padding: 10px; background-color: #d0d0d0 !important; color: #24292f !important; text-align: left;">ID</th>
      <th bgcolor="#d0d0d0" scope="col" style="border: 1px solid #8b949e; padding: 10px; background-color: #d0d0d0 !important; color: #24292f !important; text-align: left;">Historia de Usuario / Tarea</th>
      <th bgcolor="#d0d0d0" scope="col" style="border: 1px solid #8b949e; padding: 10px; background-color: #d0d0d0 !important; color: #24292f !important; text-align: left;">Estimaci&#243;n</th>
      <th bgcolor="#d0d0d0" scope="col" style="border: 1px solid #8b949e; padding: 10px; background-color: #d0d0d0 !important; color: #24292f !important; text-align: left;">Responsable</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>TASK-01</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>An&#225;lisis del Problema:</strong> Estudio de la recepci&#243;n dispersa de solicitudes (WhatsApp, correo, llamadas, presencial) para definir la centralizaci&#243;n del tr&#225;mite.</td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>3 SP</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;">Seidy Alanis</td>
    </tr>
    <tr>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>TASK-02</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>Definici&#243;n de Campos:</strong> Identificaci&#243;n de los 9 datos del registro (<em>cliente, consulta, n&#250;mero de p&#243;liza, fecha, canal, aseguradora, prioridad, estado y responsable</em>).</td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>3 SP</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;">Seidy Alanis</td>
    </tr>
    <tr>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>TASK-03</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>Roles y Asignaci&#243;n:</strong> Definici&#243;n de la matriz de permisos (<em>Administrador vs. Colaborador</em>) y la regla de asignaci&#243;n autom&#225;tica del responsable.</td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>3 SP</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;">Walbyn Gonz&#225;lez</td>
    </tr>
    <tr>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>TASK-04</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>Flujo de Estados:</strong> Propuesta y documentaci&#243;n del flujo de estados (<em>recibido, pendiente de requisito, enviado a aseguradora, finalizado</em>).</td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>2 SP</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;">Walbyn Gonz&#225;lez</td>
    </tr>
  </tbody>
</table>


#### 4. Plan de Ejecución y Estrategia
* **Arquitectura/Diseño:** Análisis conceptual y diagramación del flujo de datos multicanal. Definición del modelo de datos preliminar, entidad de solicitudes y matriz de roles.
* **Dependencias:** Requisito previo de recopilación de información operativa inicial efectuada durante la propuesta del proyecto.
* **Riesgos Identificados:** Ambigüedad en la obligatoriedad y formatos de entrada para cada campo de la solicitud.

#### 5. Criterios de Aceptación Globales y Definición de Terminado (DoD)
Para considerar este Sprint de análisis como Terminado, se debió cumplir con:
* Especificación completa de los 9 datos clave de la solicitud y su tipo de asignación (manual vs. automática).
* Matriz de permisos funcionales entre los roles de Administrador y Colaborador definida.
* Regla de negocio de asignación automática formalmente documentada.
* Documento de especificación de requerimientos revisado y validado por la Product Owner.
* Product Backlog inicial elaborado, con las historias de usuario identificadas, priorizadas y estimadas.


### Acta de cierre del Sprint 1

#### Acta de Sprint Review — Sprint 1

* **Fecha:** 14/10/2026.
* **Duración:** 1 hora.
* **Asistentes:**
  * **Equipo:** Seidy Alanis (Product Owner) y Walbyn González (Scrum Master), quienes realizaron las tareas de análisis del sprint.
  * **Interesados:** representantes de la Gerencia de la corredora y de los Administradores, quienes revisaron el incremento analítico y dieron su retroalimentación.
* **Sprint Goal:** Analizar la problemática de atención de solicitudes en la corredora de seguros y definir la estructura inicial del sistema para preparar la lista de requerimientos que conformará el Product Backlog.
* **¿Se cumplió?** Sí. Se completaron las cuatro tareas de análisis (11 SP) y se elaboró el Product Backlog inicial.

**Tareas mostradas y cumplimiento de la DoD del Sprint 1:**

| Tarea | SP | Qué se revisó | Criterio de la DoD | ¿Cumple? |
| --- | :---: | --- | --- | --- |
| TASK-01: Análisis del problema | 3 | Recepción dispersa de solicitudes por WhatsApp, correo, llamadas y atención presencial, y la necesidad de centralizarlas. | Especificación revisada y validada por la Product Owner. | Sí |
| TASK-02: Definición de campos | 3 | Los nueve datos del registro y su tipo de asignación (manual o automática). | Especificación completa de los 9 datos clave. | Sí |
| TASK-03: Roles y asignación | 3 | Matriz de permisos entre Administrador y Colaborador, y regla de asignación automática del responsable. | Matriz de permisos definida y regla de asignación documentada. | Sí |
| TASK-04: Flujo de estados | 2 | Los cuatro estados del trámite: recibido, pendiente de requisito, enviado a aseguradora y finalizado. | Especificación revisada por la Product Owner. | Sí, con validación preliminar |
| Product Backlog inicial | — | Historias de usuario identificadas, priorizadas y estimadas. | Product Backlog inicial elaborado. | Sí |

**Retroalimentación recibida:**
* La Product Owner aprobó el incremento analítico después de comprobarlo contra los criterios de aceptación.
* La Gerencia confirmó que centralizar las solicitudes responde al problema de atención de la corredora y pidió mantener informado el avance en cada sprint.
* Un Administrador validó la matriz de permisos y la regla de asignación automática del responsable.
* Se observó que los formatos y la obligatoriedad de algunos campos aún no estaban definidos con suficiente detalle. Este era el riesgo identificado en el plan del sprint: ambigüedad en la obligatoriedad y los formatos de entrada.
* El flujo de estados queda validado de forma preliminar y se confirmará antes de desarrollar su historia de usuario.

**Cambios al Product Backlog acordados:**
* Se acepta el Product Backlog inicial como base para planificar el Sprint 2.
* Para el Sprint 2 se seleccionan HU-01 «Autenticación y control de acceso» (8 SP) y HU-02 «Registro centralizado de solicitudes» (5 SP), que suman 13 SP.
* Se acuerda detallar los criterios de aceptación de cada historia con validaciones de datos, formatos y obligatoriedad de campos.

**Estado del release frente al Cronograma de Entregas:**
* **Puntos pendientes planificados al cierre del Sprint 1:** 44 SP.
* **Puntos pendientes reales:** 44 SP (55 iniciales − 11 de análisis completados).
* El avance coincide con el [burndown planificado](#cronograma-de-entregas). El hito del 14/10/2026 (revisión del acta, el alcance, las reglas de negocio y el backlog inicial) se cumplió en la fecha prevista.

#### Sprint Retrospective — Sprint 1

* **Fecha y duración:** 14/10/2026, 30 minutos, después de la Sprint Review.
* **Participantes:** Seidy Alanis y Walbyn González.
* **Formato usado:** Start / Stop / Continue.

**Seguimiento de las acciones del Sprint anterior:** no aplica. El Sprint 1 es el primer sprint del proyecto.

**Qué funcionó bien y qué no:**

| | Observación | Evidencia |
| --- | --- | --- |
| **Continue** | La comunicación constante y fluida entre Seidy y Walbyn facilitó tomar decisiones rápidas sobre los permisos y las reglas del negocio. | La matriz de permisos y la regla de asignación automática (TASK-03) se aprobaron en la Sprint Review sin cambios. |
| **Continue** | Repartir las tareas de análisis según el rol de cada integrante: la Product Owner analizó el problema y los datos de la solicitud, y el Scrum Master definió los permisos y el flujo de estados. | Las cuatro tareas se repartieron entre ambos integrantes (TASK-01 y TASK-02 para Seidy; TASK-03 y TASK-04 para Walbyn) y se completaron los 11 SP. |
| **Start** | Definir con más detalle las validaciones de entrada, los formatos exactos y la obligatoriedad de los campos antes de programar las interfaces. | El riesgo «ambigüedad en la obligatoriedad y formatos de entrada» se identificó en el plan del sprint y seguía abierto al cierre. |
| **Stop** | Dejar definiciones como preliminares sin una fecha para confirmarlas. | El flujo de estados (TASK-04) quedó validado solo de forma preliminar. |

**Acciones de mejora:**

| # | Acción | Dueño | Fecha | Cómo se verificará |
| --- | --- | --- | --- | --- |
| 1 | Redactar criterios de aceptación detallados y especificaciones claras de validación de datos en cada historia de usuario del Product Backlog. | Walbyn González | 22/10/2026 | Cada historia incluye criterios de validación, manejo de errores, conservación de datos y restricciones por rol, y la Product Owner los revisa antes de que una tarea pase a «En proceso». |
| 2 | Confirmar los cuatro estados del trámite antes de desarrollar la historia de seguimiento. | Seidy Alanis | 28/10/2026, antes del Sprint 3 | La HU-04 incluye los cuatro estados confirmados y el registro del estado anterior, el nuevo estado, el autor, la fecha y la hora. |

**Acciones incorporadas al Sprint Backlog siguiente:** la acción 1 se incorpora al Sprint 2 como actividad de preparación, antes de TSK-02.1 y TSK-02.4. La acción 2 se completa antes de iniciar el Sprint 3. Ninguna suma puntos de historia, por lo que el Sprint 2 mantiene sus 13 SP.



## Semana 4

El **Product Backlog** del proyecto se construyó a partir de los hallazgos y requerimientos consolidados durante el **Sprint 1 (Iteración de Incepción / Análisis)**, en el cual se analizaron la problemática de la corredora, las reglas del negocio, la matriz de permisos y la estructura de datos clave.

---


## 1. Product Backlog Inicial

El *Product Backlog* reúne todas las funcionalidades estimadas en Puntos de Historia (SP) según su complejidad técnica y de negocio, priorizadas para el desarrollo del sistema de gestión y seguimiento de solicitudes.

| ID | Historia de usuario / mitigación | Prioridad | Estimación | Sprint Asignado | Estado |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **HU-01** | Autenticación segura y control de acceso por roles | Alta | 8 SP | Sprint 2 | Terminado |
| **HU-02** | Registro centralizado de solicitudes de clientes | Alta | 5 SP | Sprint 2 | Terminado |
| **HU-03** | Edición de solicitudes registradas | Alta | 3 SP | Sprint 3 | Terminado |
| **HU-04** | Actualización de estados y seguimiento de solicitudes | Alta | 3 SP | Sprint 3 | Terminado |
| **HU-05** | Búsqueda y filtros de solicitudes de clientes | Media | 3 SP | Sprint 3 | Terminado |
| **HU-06** | Gestión y administración de usuarios del sistema | Alta | 6 SP | Sprint 4 | Terminado |
| **HU-07** | Panel de control y visualización de métricas de solicitudes | Baja | 6 SP | Sprint 4 | Terminado |
| **HU-08** | Registro de historial y observaciones cronológicas de la solicitud | Media | 4 SP | Sprint 5 | En proceso |
| **HU-09** | Generación y exportación de reportes de trámites de atención | Baja | 6 SP | Sprint 5 | En proceso |
| **RSK-01** | Actualización de permisos de sesiones abiertas | Alta | Por estimar | Sin asignar | Pendiente |
| **RSK-04** | Revisión de cambios en campos y reglas | Alta | Por estimar | Sin asignar | Pendiente |
| **RSK-07** | Coordinación de cambios en la base de datos | Alta | Por estimar | Sin asignar | Pendiente |
| **RSK-09** | Guardado conjunto del estado y su historial | Alta | Por estimar | Sin asignar | Pendiente |
| **RSK-11** | Control de límites y reintentos de correo | Alta | Por estimar | Sin asignar | Pendiente |
| **RSK-13** | Prevención de solicitudes duplicadas por reintento. Detalle en [PBI-CR-01](#ítem-de-product-backlog-para-cr-01) | Alta | Por estimar | Sprint 5 (simulado, vía CR-01) | Pendiente |
| **RSK-15** | Control de ediciones simultáneas | Alta | Por estimar | Sin asignar | Pendiente |
| **RSK-16** | Revocación de sesiones de cuentas desactivadas | Alta | Por estimar | Sin asignar | Pendiente |
| **RSK-17** | Evaluación de la biblioteca de exportación | Alta | Por estimar | Sin asignar | Pendiente |

---

## 2. Especificación Detallada de Historias de Usuario

A continuación se detalla cada una de las Historias de Usuario que componen el Product Backlog del sistema:

---

### HU-01: Autenticación y Control de Acceso

1. **Título**
   "Autenticación segura y control de acceso por roles"

2. **Estructura**

   Como colaborador o administrador de la corredora de seguros quiero iniciar sesión en el sistema web con mis credenciales únicas para acceder de forma segura a las funciones y pantallas correspondientes según mi rol asignado, protegiendo los datos confidenciales de las solicitudes de los clientes.

3. **Criterios de Aceptación**
   * Dado que el usuario ingresa a la plataforma con un correo y contraseña válidos registrados en el sistema, cuando hace clic en el botón "Iniciar Sesión", entonces el sistema valida las credenciales y lo redirige al panel principal correspondiente a su rol (Administrador o Colaborador).
   * Dado que el usuario introduce credenciales incorrectas o un correo no registrado, cuando intenta iniciar sesión, entonces el sistema muestra un mensaje de error claro indicando que los datos son incorrectos y deniega el acceso.
   * Dado que el usuario inicia sesión como colaborador, cuando el sistema carga la interfaz principal, entonces el menú muestra únicamente las opciones autorizadas para su rol y oculta los apartados exclusivos del administrador; si intenta ingresar por URL directa a dichas secciones restringidas, el sistema bloquea el acceso y muestra una advertencia de permisos insuficientes.
   * Dado que una persona no ha iniciado sesión, cuando intenta acceder directamente a una pantalla protegida o consultar sus datos, entonces el sistema deniega el acceso y no entrega información de solicitudes ni usuarios.
   * Dado que un usuario tiene una sesión activa, cuando selecciona "Cerrar sesión" e intenta volver a consultar una pantalla protegida, entonces el sistema solicita autenticarse nuevamente y rechaza las consultas con la sesión cerrada.

4. **Estimación y Prioridad (Metadata de Gestión)**
   * **Prioridad:** Alta
   * **Estimación:** 8 puntos de historia *(Porque tiene una complejidad alta al incluir autenticación, seguridad de contraseñas, gestión de sesiones y control de acceso según los roles).*

5. **Notas Adicionales o Anexos**
   * **Notas Técnicas:** Utilizar hashing seguro de contraseñas mediante bcrypt y control de sesiones mediante tokens seguros. Mientras el módulo de gestión de usuarios (HU-06) no esté disponible en el Sprint 4, las cuentas iniciales (al menos un Administrador y un Colaborador) se crean con datos semilla (*seed*) en la base de datos, con su contraseña almacenada mediante bcrypt, para poder probar el inicio de sesión y los permisos por rol desde el Sprint 2.

---

### HU-02: Registro Centralizado de Solicitudes

1. **Título**
   "Registro centralizado de solicitudes de clientes"

2. **Estructura**

   Como colaborador/administrador de la corredora de seguros quiero registrar una nueva solicitud ingresando los datos del cliente y del trámite en un formulario web para centralizar la información en un solo lugar y evitar la pérdida de seguimiento de los casos que ingresan por diversos medios (WhatsApp, correo, llamadas o presencial).

3. **Criterios de Aceptación**
   * Dado que el colaborador/administrador se encuentra en el formulario de nueva solicitud, cuando completa los campos obligatorios (nombre del cliente, número de póliza, tipo de consulta, canal de recepción, aseguradora responsable y prioridad) y presiona "Guardar", entonces el sistema almacena la información correctamente en la base de datos y muestra un mensaje de éxito.
   * Dado que el colaborador/administrador crea una nueva solicitud, cuando el sistema procesa el registro, entonces asigna automáticamente al usuario que ha iniciado sesión como el colaborador responsable del trámite y le define el estado inicial como "Recibido".
   * Dado que el colaborador intenta guardar la solicitud dejando campos obligatorios vacíos (como el número de póliza o el tipo de consulta), cuando presiona "Guardar", entonces el sistema detiene el registro y resalta en rojo los campos faltantes que deben completarse.
   * Dado que un usuario completa un campo obligatorio únicamente con espacios, cuando intenta guardar la solicitud, entonces el sistema rechaza el registro e identifica el campo que debe corregirse.
   * Dado que una solicitud se guardó correctamente, cuando el usuario recarga la página y consulta su detalle, entonces se conservan los datos ingresados, el responsable asignado, la fecha de ingreso y el estado inicial "Recibido".
   * Dado que ocurre un fallo de comunicación o almacenamiento, cuando el usuario intenta guardar una solicitud, entonces el sistema informa que no se pudo confirmar el guardado y no muestra un mensaje de éxito. Al restablecerse el servicio, la consulta del registro debe reflejar únicamente los cambios efectivamente guardados.

4. **Estimación y Prioridad (Metadata de Gestión)**
   * **Prioridad:** Alta
   * **Estimación:** 5 puntos de historia *(Porque tiene una complejidad intermedia, ya que requiere crear formularios, validar datos, registrar solicitudes y asignar automáticamente al responsable).*

5. **Notas Adicionales o Anexos**
   * **Notas Técnicas:** Validar que el campo del número de póliza cumpla con el formato numérico esperado y que las listas desplegables (aseguradoras, canales, prioridades) provengan directamente de las tablas maestras del sistema.

---

### HU-03: Edición de Solicitudes

1. **Título**
   "Edición de solicitudes registradas"

2. **Estructura**

   Como colaborador o administrador de la corredora de seguros, quiero editar los datos de una solicitud registrada para corregir o actualizar su información sin perder el seguimiento del trámite.

3. **Criterios de Aceptación**
   * Dado que el colaborador o administrador consulta una solicitud registrada, cuando selecciona "Editar", entonces el sistema abre el formulario con los datos actuales del cliente, número de póliza, tipo de consulta, canal de recepción, aseguradora y prioridad.
   * Dado que el usuario modifica los datos de una solicitud, cuando presiona "Guardar cambios" y los campos son válidos, entonces el sistema actualiza el mismo registro, muestra una confirmación y conserva los cambios al consultar nuevamente la solicitud.
   * Dado que el usuario edita una solicitud, cuando intenta guardar campos obligatorios vacíos, con solo espacios o con valores inválidos, entonces el sistema impide la actualización, indica qué debe corregirse y conserva los últimos datos guardados.
   * Dado que el usuario abrió una solicitud para editarla, cuando selecciona "Cancelar", entonces el sistema descarta los cambios del formulario y conserva la información guardada anteriormente.
   * Dado que el usuario guarda cambios en los datos de una solicitud, cuando el sistema actualiza el registro, entonces conserva su identificador, fecha de ingreso, responsable, estado e historial, sin crear otra solicitud ni reiniciar su seguimiento.

4. **Estimación y Prioridad (Metadata de Gestión)**
   * **Prioridad:** Alta
   * **Estimación:** 3 puntos de historia *(considerando la reutilización del formulario y las validaciones de HU-02).*

5. **Notas Adicionales o Anexos**
   * **Notas Técnicas:** Reutilizar el formulario y las validaciones del registro; validar los permisos en el servidor y actualizar la misma solicitud sin modificar su identificador, fecha de ingreso, responsable, estado ni historial. Los cambios de estado se gestionan en HU-04.

---
### HU-04: Actualización de Estados y Seguimiento

1. **Título**
   “Actualización de estados y seguimiento de solicitudes”

2. **Estructura**

   Como colaborador o administrador, quiero cambiar el estado de una solicitud para reflejar la fase actual en la que se encuentra el trámite (Recibido, Pendiente de requisito, Enviado a aseguradora, Finalizado).

3. **Criterios de Aceptación**
   * Dado que el colaborador/administrador ingresa al apartado de solicitudes, cuando el sistema carga la información, entonces muestra las solicitudes registradas con sus datos principales y el estado actual de cada trámite.
   * Dado que el colaborador/administrador visualiza una solicitud registrada, cuando selecciona un nuevo estado mediante la lista desplegable (Recibido, Pendiente de requisito, Enviado a aseguradora o Finalizado), entonces el sistema actualiza el estado de la solicitud.
   * Dado que el colaborador/administrador modifica el estado de una solicitud, cuando el sistema guarda el cambio correctamente, entonces muestra un mensaje de confirmación indicando que el estado fue actualizado.
   * Dado que un usuario cambia el estado de una solicitud, cuando el cambio se guarda y se consulta nuevamente el trámite, entonces aparece el nuevo estado y queda registrado el estado anterior, el nuevo estado, el autor y la fecha y hora del cambio.

4. **Estimación y Prioridad (Metadata de Gestión)**
   * **Prioridad:** Alta
   * **Estimación:** 3 puntos de historia

5. **Notas Adicionales o Anexos**
   * **Notas Técnicas:** Garantizar que los cambios de estado queden registrados en la base de datos conservando la trazabilidad del usuario que realizó la modificación.

---

### HU-05: Búsqueda y Filtros de Trámites

1. **Título**
   “Búsqueda y filtros de solicitudes de clientes”

2. **Estructura**
   Como colaborador o administrador de la corredora de seguros, quiero buscar y filtrar las solicitudes registradas por cliente, número de póliza, estado, aseguradora o canal de ingreso para localizar los trámites de manera rápida y facilitar el seguimiento de los casos pendientes.

3. **Criterios de Aceptación**
   * Dado que el colaborador/administrador se encuentra en el apartado de solicitudes, cuando ingresa el nombre de un cliente o número de póliza en el campo de búsqueda, entonces el sistema muestra las solicitudes que coinciden con la información ingresada.
   * Dado que el colaborador/administrador necesita consultar solicitudes específicas, cuando selecciona uno o varios filtros disponibles (estado, aseguradora o canal de ingreso), entonces el sistema muestra únicamente los trámites que cumplen con los criterios seleccionados.
   * Dado que el colaborador/administrador realiza una búsqueda y no existen solicitudes que coincidan con los criterios ingresados, cuando el sistema procesa la consulta, entonces muestra un mensaje indicando que no se encontraron resultados.
   * Dado que existen solicitudes con distintos estados y aseguradoras, cuando el usuario combina ambos filtros, entonces se muestran únicamente las solicitudes que cumplen simultáneamente las dos condiciones.
   * Dado que el usuario aplicó una búsqueda y filtros, cuando borra el texto y restablece los filtros, entonces vuelve a visualizar el listado de solicitudes disponible para su rol sin las restricciones anteriores.

4. **Estimación y Prioridad (Metadata de Gestión)**
   * **Prioridad:** Media
   * **Estimación:** 3 puntos de historia

5. **Notas Adicionales o Anexos**
   * **Notas Técnicas:** Implementar consultas a la base de datos que permitan combinar diferentes filtros y utilizar listas desplegables para los estados, aseguradoras y canales de ingreso.

---

### HU-06: Gestión de Usuarios (Módulo Administrador)

1. **Título**
   “Gestión y administración de usuarios del sistema”

2. **Estructura**

   Como administrador de la corredora de seguros, quiero crear, editar y desactivar usuarios del sistema para mantener actualizada la información del personal y controlar los accesos según las funciones que desempeña cada colaborador.

3. **Criterios de Aceptación**
   * Dado que el administrador se encuentra en el módulo de gestión de usuarios, cuando completa los datos obligatorios de un nuevo usuario (nombre, correo electrónico y rol) y presiona "Guardar", entonces el sistema registra al usuario, muestra un mensaje de confirmación y envía automáticamente un correo electrónico al colaborador con las instrucciones e información para acceder a la plataforma.
   * Dado que el administrador necesita modificar la información de un usuario registrado, cuando selecciona la opción "Editar", realiza los cambios correspondientes y presiona "Guardar", entonces el sistema actualiza la información del usuario correctamente y muestra un mensaje de confirmación.
   * Dado que el administrador necesita desactivar el acceso de un colaborador, cuando selecciona la opción "Desactivar" y confirma la acción, entonces el sistema cambia el estado del usuario a inactivo e impide que pueda iniciar sesión, sin eliminar su información registrada en la base de datos.
   * Dado que el administrador se encuentra en el formulario de registro o edición de usuarios, cuando intenta guardar sin completar los campos obligatorios (nombre, correo electrónico o rol), entonces el sistema impide la acción y muestra un mensaje de advertencia, resaltando los campos que deben completarse.
   * Dado que el administrador intenta registrar o modificar un usuario utilizando una dirección de correo electrónico que ya existe en la plataforma, cuando presiona "Guardar", entonces el sistema detiene el registro y muestra un mensaje de advertencia indicando que el correo electrónico ya se encuentra registrado.
   * Dado que un usuario inicia sesión con el rol de Colaborador, cuando navega por el sistema, entonces no se muestra el módulo de gestión de usuarios; si intenta acceder mediante un enlace directo o una ruta alterna, el sistema bloquea el acceso, muestra un mensaje de permisos insuficientes e impide consultar, crear, editar o desactivar usuarios.
   * Dado que un usuario tiene solicitudes y observaciones registradas, cuando el administrador lo desactiva, entonces ese usuario no puede iniciar sesión y sus solicitudes y observaciones conservan la identificación de su autor o responsable.

4. **Estimación y Prioridad (Metadata de Gestión)**
   * **Prioridad:** Alta
   * **Estimación:** 5 puntos de historia

5. **Notas Adicionales o Anexos**
   * **Notas Técnicas:** Restringir el acceso al módulo exclusivamente al rol Administrador. A nivel de base de datos, aplicar borrado lógico (*soft delete*) para conservar el historial de los usuarios desactivados y configurar la columna de correo electrónico con restricción única (*UNIQUE constraint*). Asimismo, integrar un servicio transaccional (SMTP/Mailer) para gestionar el envío automático de accesos. Las cuentas iniciales creadas con datos semilla en el Sprint 2 (HU-01) pasan a administrarse desde este módulo.

---

### HU-07: Panel de Control y Visibilidad General (Módulo Administrador)

1. **Título**
   “Panel de control y visualización de métricas de solicitudes”

2. **Estructura**

   Como administrador de la corredora de seguros, quiero visualizar un panel de control con indicadores y gráficos del estado general de los trámites, para monitorear la eficiencia operativa, identificar cuellos de botella y supervisar la carga de trabajo del equipo.

3. **Criterios de Aceptación**
   * Dado que el usuario con rol de Administrador ingresa al sistema, cuando accede al panel de control principal, entonces el sistema despliega de forma clara e intuitiva los indicadores clave de rendimiento (solicitudes totales, solicitudes abiertas, en proceso con aseguradora y finalizadas).
   * Dado que el administrador consulta la información del panel, cuando selecciona un rango de fechas específico o un filtro por colaborador o aseguradora, entonces el sistema actualiza dinámicamente las gráficas e indicadores mostrando únicamente la información correspondiente al filtro aplicado.
   * Dado que un usuario con rol de Colaborador intenta ingresar a la dirección web o sección del panel de control general, cuando el sistema valida sus permisos de acceso, entonces le restringe el paso e informa que la vista es exclusiva para el nivel administrativo.
   * Dado que una solicitud cambia del estado "Recibido" a "Finalizado", cuando el administrador vuelve a cargar el panel de control, entonces el total de solicitudes finalizadas aumenta en uno y el total general de solicitudes se mantiene igual.
   * Dado que no existen solicitudes para los filtros seleccionados, cuando el administrador consulta el panel, entonces los contadores muestran cero y las gráficas informan la ausencia de datos sin presentar un error.

4. **Estimación y Prioridad (Metadata de Gestión)**
   * **Prioridad:** Baja
   * **Estimación:** 5 puntos de historia

5. **Notas Adicionales o Anexos**
   * **Notas Técnicas:** Restringir la vista y sus consultas exclusivamente al rol Administrador. Optimizar las consultas a la base de datos mediante agregaciones para garantizar una rápida carga de los contadores y utilizar una librería de gráficos para la renderización visual.

---

### HU-08: Bitácora de Observaciones y Comentarios

1. **Título**
   “Registro de historial y observaciones cronológicas de la solicitud”

2. **Estructura**

   Como colaborador o administrador de la corredora de seguros, quiero agregar notas y observaciones cronológicas a una solicitud registrada, para mantener un historial detallado de las gestiones realizadas y permitir que cualquier miembro del equipo conozca el avance del caso.

3. **Criterios de Aceptación**
   * Dado que un usuario autenticado se encuentra en la vista detallada de una solicitud, cuando redacta un comentario en el campo de observaciones y presiona "Agregar nota", entonces el sistema guarda la entrada, muestra un mensaje de confirmación y la despliega en el historial de forma cronológica.
   * Dado que una observación ha sido registrada exitosamente en el sistema, cuando cualquier usuario autorizado consulte la bitácora de la solicitud, entonces el sistema muestra el nombre del autor, la fecha, la hora exacta del registro y el contenido de la nota de forma inalterable.
   * Dado que el usuario intenta guardar una observación, cuando la nota está en blanco, supera el límite de caracteres permitido o sucede un error que impide guardarla, entonces el sistema no confirma el registro, muestra un mensaje indicando el motivo y conserva el texto ingresado para que el usuario pueda corregirlo o volver a intentarlo.
   * Dado que el usuario guardó una observación correctamente, cuando cierra el detalle de la solicitud y vuelve a abrirlo, entonces la observación continúa visible en el historial con el mismo contenido.

4. **Estimación y Prioridad (Metadata de Gestión)**
   * **Prioridad:** Media
   * **Estimación:** 3 puntos de historia

5. **Notas Adicionales o Anexos**
   * **Notas Técnicas:** Diseñar la bitácora como una tabla o entidad relacionada (1 a muchos) asociada a la solicitud, registrando automáticamente el ID del usuario en sesión y el sello de tiempo (*timestamp*). Garantizar que los registros de la bitácora sean de solo lectura (*append-only*) para preservar la trazabilidad.

---

### HU-09: Módulo de Reportes y Exportación

1. **Título**
   “Generación y exportación de reportes de trámites de atención”

2. **Estructura**

   Como administrador de la corredora de seguros, quiero generar reportes consolidados de los trámites registrados y exportarlos en formatos estándar (PDF/Excel), para analizar el rendimiento del servicio, respaldar la información y tomar decisiones gerenciales fundamentadas.

3. **Criterios de Aceptación**
   * Dado que el administrador se encuentra en el módulo de reportes, cuando define los parámetros de consulta (rango de fechas, estado del trámite, colaborador o aseguradora) y presiona "Generar reporte", entonces el sistema consulta la información y muestra una vista previa tabulada de los datos solicitados.
   * Dado que el administrador tiene desplegada la vista previa de un reporte, cuando selecciona la opción "Exportar a Excel" o "Exportar a PDF", entonces el sistema procesa la solicitud y descarga automáticamente un archivo estructurado con el resumen detallado de la información.
   * Dado que la búsqueda aplicada por el administrador no arroja registros dentro del período o parámetros seleccionados, cuando presiona "Generar reporte", entonces el sistema muestra un mensaje informativo indicando que no se encontraron coincidencias para la generación del documento.
   * Dado que el administrador genera un reporte con filtros y lo exporta a PDF y Excel, cuando abra cada archivo, entonces los registros y sus datos coinciden con la vista previa mostrada anteriormente y respetan los filtros seleccionados.
   * Dado que el administrador selecciona una fecha inicial posterior a la fecha final, cuando intenta generar un reporte, entonces el sistema indica que el rango es inválido e impide generar o exportar el reporte hasta corregirlo.

4. **Estimación y Prioridad (Metadata de Gestión)**
   * **Prioridad:** Baja
   * **Estimación:** 5 puntos de historia

5. **Notas Adicionales o Anexos**
   * **Notas Técnicas:** Limitar la generación y exportación de reportes al rol Administrador. Integrar librerías del lado del servidor para la generación de archivos PDF y hojas de cálculo (Excel/CSV), procesando las consultas de manera eficiente.

---



## 3. Planificación de Sprints del Proyecto

A continuación se detalla la distribución del trabajo a lo largo de los Sprints del proyecto, considerando **2 semanas para cada sprint**, tanto para el Sprint 1 de análisis como para los sprints de desarrollo, y el desglose de tareas técnicas.

---

#### Sprint 1 — Análisis de Requerimientos y Reglas de Negocio

 [Ver detalle](#2-primer-sprint)
* **Estado:** Finalizado y completado.
* **Duración:** 2 semanas (30/09/2026 – 14/10/2026) | (11 SP analíticos)
* **Meta del Sprint:** Analizar la problemática de atención de solicitudes en la corredora y definir la estructura inicial del sistema y reglas de negocio.

---

#### Sprint 2 — Autenticación y Módulo de Registro de Solicitudes
* **Estado:** Finalizado y completado.
* **Duración:** 2 semanas (14/10/2026 – 28/10/2026) | (13 SP)
* **Meta del Sprint:** Implementar el módulo de autenticación con control de roles y el formulario funcional de registro centralizado de solicitudes con asignación automática.

**Sprint Backlog (Desglose de Tareas Técnicas):**

<table border="1" cellpadding="10" cellspacing="0" style="width: 100%; border-collapse: collapse; table-layout: fixed; border: 1px solid #8b949e;">
  <colgroup>
    <col style='width: 12%;' />
    <col style='width: 14%;' />
    <col style='width: 44%;' />
    <col style='width: 10%;' />
    <col style='width: 20%;' />
  </colgroup>
  <thead>
    <tr>
      <th bgcolor="#d0d0d0" scope="col" style="border: 1px solid #8b949e; padding: 10px; background-color: #d0d0d0 !important; color: #24292f !important; text-align: left;">ID Tarea</th>
      <th bgcolor="#d0d0d0" scope="col" style="border: 1px solid #8b949e; padding: 10px; background-color: #d0d0d0 !important; color: #24292f !important; text-align: left;">Historia de Usuario</th>
      <th bgcolor="#d0d0d0" scope="col" style="border: 1px solid #8b949e; padding: 10px; background-color: #d0d0d0 !important; color: #24292f !important; text-align: left;">Descripci&#243;n de la Tarea T&#233;cnica</th>
      <th bgcolor="#d0d0d0" scope="col" style="border: 1px solid #8b949e; padding: 10px; background-color: #d0d0d0 !important; color: #24292f !important; text-align: left;">Estimaci&#243;n</th>
      <th bgcolor="#d0d0d0" scope="col" style="border: 1px solid #8b949e; padding: 10px; background-color: #d0d0d0 !important; color: #24292f !important; text-align: left;">Responsable</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>TSK-02.1</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>HU-01</strong> (8 SP)</td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;">Dise&#241;ar maquetaci&#243;n y formulario de inicio de sesi&#243;n (Frontend)</td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>2 SP</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;">V&#237;ctor D&#237;az</td>
    </tr>
    <tr>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>TSK-02.2</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>HU-01</strong> (8 SP)</td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;">Implementar endpoint de autenticaci&#243;n y hashing bcrypt (Backend), y crear las cuentas iniciales con datos semilla</td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>3 SP</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;">Juli&#225;n P&#233;rez</td>
    </tr>
    <tr>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>TSK-02.3</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>HU-01</strong> (8 SP)</td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;">Configuraci&#243;n de middleware RBAC, tokens JWT y protecci&#243;n de rutas</td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>3 SP</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;">Juli&#225;n P&#233;rez</td>
    </tr>
    <tr>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>TSK-02.4</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>HU-02</strong> (5 SP)</td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;">Crear formulario de registro de solicitudes con validaciones</td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>2 SP</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;">V&#237;ctor D&#237;az</td>
    </tr>
    <tr>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>TSK-02.5</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>HU-02</strong> (5 SP)</td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;">Implementar registro, asignaci&#243;n autom&#225;tica y estado inicial &quot;Recibido&quot;</td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>2 SP</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;">Juli&#225;n P&#233;rez</td>
    </tr>
    <tr>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>TSK-02.6</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>HU-02</strong> (5 SP)</td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;">Pruebas de registro y conservaci&#243;n de datos en base de datos</td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>1 SP</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;">Michelle &#193;lvarez</td>
    </tr>
    <tr>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>TOTAL</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>HU-01 + HU-02</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>Suma total de Puntos del Sprint 2</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>13 SP</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>Equipo Completo</strong></td>
    </tr>
  </tbody>
</table>


---

#### Sprint 3 — Gestión de Estados, Seguimiento y Búsqueda con Filtros
* **Estado:** Finalizado y completado.
* **Duración:** 2 semanas (28/10/2026 – 11/11/2026) | (9 SP)
* **Meta del Sprint:** Desarrollar la bandeja de solicitudes para editar sus datos, actualizar estados y buscar trámites mediante filtros.

**Sprint Backlog (Desglose de Tareas Técnicas):**

<table border="1" cellpadding="10" cellspacing="0" style="width: 100%; border-collapse: collapse; table-layout: fixed; border: 1px solid #8b949e;">
  <colgroup>
    <col style='width: 12%;' />
    <col style='width: 14%;' />
    <col style='width: 44%;' />
    <col style='width: 10%;' />
    <col style='width: 20%;' />
  </colgroup>
  <thead>
    <tr>
      <th bgcolor="#d0d0d0" scope="col" style="border: 1px solid #8b949e; padding: 10px; background-color: #d0d0d0 !important; color: #24292f !important; text-align: left;">ID Tarea</th>
      <th bgcolor="#d0d0d0" scope="col" style="border: 1px solid #8b949e; padding: 10px; background-color: #d0d0d0 !important; color: #24292f !important; text-align: left;">Historia de Usuario</th>
      <th bgcolor="#d0d0d0" scope="col" style="border: 1px solid #8b949e; padding: 10px; background-color: #d0d0d0 !important; color: #24292f !important; text-align: left;">Descripci&#243;n de la Tarea T&#233;cnica</th>
      <th bgcolor="#d0d0d0" scope="col" style="border: 1px solid #8b949e; padding: 10px; background-color: #d0d0d0 !important; color: #24292f !important; text-align: left;">Estimaci&#243;n</th>
      <th bgcolor="#d0d0d0" scope="col" style="border: 1px solid #8b949e; padding: 10px; background-color: #d0d0d0 !important; color: #24292f !important; text-align: left;">Responsable</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>TSK-03.1</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>HU-03</strong> (3 SP)</td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;">Adaptar el formulario de registro para cargar, editar, validar y guardar los datos de una solicitud</td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>2 SP</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;">V&#237;ctor D&#237;az y Juli&#225;n P&#233;rez</td>
    </tr>
    <tr>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>TSK-03.2</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>HU-03</strong> (3 SP)</td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;">Probar edici&#243;n, cancelaci&#243;n y conservaci&#243;n de los datos de seguimiento</td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>1 SP</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;">Michelle &#193;lvarez</td>
    </tr>
    <tr>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>TSK-03.3</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>HU-04</strong> (3 SP)</td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;">Desarrollar interfaz de actualizaci&#243;n de estados por lista desplegable</td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>1 SP</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;">V&#237;ctor D&#237;az</td>
    </tr>
    <tr>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>TSK-03.4</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>HU-04</strong> (3 SP)</td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;">Implementar l&#243;gica backend para actualizaci&#243;n de estado y registro autom&#225;tico del historial de cambios de estado</td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>2 SP</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;">Juli&#225;n P&#233;rez</td>
    </tr>
    <tr>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>TSK-03.5</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>HU-05</strong> (3 SP)</td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;">Dise&#241;ar componentes de barra de b&#250;squeda y filtros din&#225;micos</td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>1 SP</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;">V&#237;ctor D&#237;az</td>
    </tr>
    <tr>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>TSK-03.6</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>HU-05</strong> (3 SP)</td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;">Construir consultas SQL optimizadas para filtros combinados</td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>2 SP</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;">Juli&#225;n P&#233;rez</td>
    </tr>
    <tr>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>TOTAL</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>HU-03 + HU-04 + HU-05</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>Suma total de Puntos del Sprint 3</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>9 SP</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>Equipo Completo</strong></td>
    </tr>
  </tbody>
</table>


---

#### Sprint 4 — Módulo de Administración de Usuarios y Panel de Control
* **Estado:** Finalizado y completado.
* **Duración:** 2 semanas (11/11/2026 – 25/11/2026) | (12 SP)
* **Meta del Sprint:** Implementar las funcionalidades exclusivas del Administrador para la gestión del personal y la visualización del panel general de métricas.

**Sprint Backlog (Desglose de Tareas Técnicas):**

<table border="1" cellpadding="10" cellspacing="0" style="width: 100%; border-collapse: collapse; table-layout: fixed; border: 1px solid #8b949e;">
  <colgroup>
    <col style='width: 12%;' />
    <col style='width: 14%;' />
    <col style='width: 44%;' />
    <col style='width: 10%;' />
    <col style='width: 20%;' />
  </colgroup>
  <thead>
    <tr>
      <th bgcolor="#d0d0d0" scope="col" style="border: 1px solid #8b949e; padding: 10px; background-color: #d0d0d0 !important; color: #24292f !important; text-align: left;">ID Tarea</th>
      <th bgcolor="#d0d0d0" scope="col" style="border: 1px solid #8b949e; padding: 10px; background-color: #d0d0d0 !important; color: #24292f !important; text-align: left;">Historia de Usuario</th>
      <th bgcolor="#d0d0d0" scope="col" style="border: 1px solid #8b949e; padding: 10px; background-color: #d0d0d0 !important; color: #24292f !important; text-align: left;">Descripci&#243;n de la Tarea T&#233;cnica</th>
      <th bgcolor="#d0d0d0" scope="col" style="border: 1px solid #8b949e; padding: 10px; background-color: #d0d0d0 !important; color: #24292f !important; text-align: left;">Estimaci&#243;n</th>
      <th bgcolor="#d0d0d0" scope="col" style="border: 1px solid #8b949e; padding: 10px; background-color: #d0d0d0 !important; color: #24292f !important; text-align: left;">Responsable</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>TSK-04.1</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>HU-06</strong> (6 SP)</td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;">Dise&#241;ar pantallas CRUD de gesti&#243;n de usuarios (Crear/Editar/Desactivar)</td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>2 SP</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;">V&#237;ctor D&#237;az</td>
    </tr>
    <tr>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>TSK-04.2</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>HU-06</strong> (6 SP)</td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;">Implementar l&#243;gica de borrado l&#243;gico (<em>soft delete</em>) y env&#237;o de credenciales SMTP</td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>3 SP</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;">Juli&#225;n P&#233;rez</td>
    </tr>
    <tr>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>TSK-04.3</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>HU-07</strong> (6 SP)</td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;">Dise&#241;ar componentes visuales y gr&#225;ficos interactivos del panel de control</td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>2 SP</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;">V&#237;ctor D&#237;az</td>
    </tr>
    <tr>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>TSK-04.4</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>HU-07</strong> (6 SP)</td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;">Programar consultas agregadas en base de datos para contadores del Dashboard</td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>3 SP</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;">Juli&#225;n P&#233;rez</td>
    </tr>
    <tr>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>TSK-04.5</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>HU-06</strong> y <strong>HU-07</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;">Probar altas, ediciones y desactivaci&#243;n de usuarios, permisos por rol, correo de acceso, indicadores del panel y acceso exclusivo del administrador</td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>2 SP</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;">Michelle &#193;lvarez</td>
    </tr>
    <tr>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>TOTAL</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>HU-06 + HU-07</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>Suma total de Puntos del Sprint 4</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>12 SP</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>Equipo Completo</strong></td>
    </tr>
  </tbody>
</table>


---

#### Sprint 5 — Bitácora Avanzada, Reportes y Cierre del Sistema
* **Estado:** En proceso.
* **Duración:** 2 semanas (25/11/2026 – 09/12/2026) | (10 SP)
* **Meta del Sprint:** Integrar el historial de observaciones cronológicas, la generación de reportes gerenciales y realizar el cierre del proyecto.
* **Nota:** Si se confirma la solicitud de cambio CR-01 (mitigación RSK-13), se incorporará a este sprint tras estimarla; los puntos pendientes y el burndown se ajustarán en ese momento.

**Sprint Backlog (Desglose de Tareas Técnicas):**

<table border="1" cellpadding="10" cellspacing="0" style="width: 100%; border-collapse: collapse; table-layout: fixed; border: 1px solid #8b949e;">
  <colgroup>
    <col style='width: 12%;' />
    <col style='width: 14%;' />
    <col style='width: 44%;' />
    <col style='width: 10%;' />
    <col style='width: 20%;' />
  </colgroup>
  <thead>
    <tr>
      <th bgcolor="#d0d0d0" scope="col" style="border: 1px solid #8b949e; padding: 10px; background-color: #d0d0d0 !important; color: #24292f !important; text-align: left;">ID Tarea</th>
      <th bgcolor="#d0d0d0" scope="col" style="border: 1px solid #8b949e; padding: 10px; background-color: #d0d0d0 !important; color: #24292f !important; text-align: left;">Historia de Usuario</th>
      <th bgcolor="#d0d0d0" scope="col" style="border: 1px solid #8b949e; padding: 10px; background-color: #d0d0d0 !important; color: #24292f !important; text-align: left;">Descripci&#243;n de la Tarea T&#233;cnica</th>
      <th bgcolor="#d0d0d0" scope="col" style="border: 1px solid #8b949e; padding: 10px; background-color: #d0d0d0 !important; color: #24292f !important; text-align: left;">Estimaci&#243;n</th>
      <th bgcolor="#d0d0d0" scope="col" style="border: 1px solid #8b949e; padding: 10px; background-color: #d0d0d0 !important; color: #24292f !important; text-align: left;">Responsable</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>TSK-05.1</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>HU-08</strong> (4 SP)</td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;">Desarrollar secci&#243;n de notas y observaciones de solo lectura (<em>append-only</em>)</td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>1 SP</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;">V&#237;ctor D&#237;az</td>
    </tr>
    <tr>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>TSK-05.2</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>HU-08</strong> (4 SP)</td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;">Integrar sellos de tiempo autom&#225;ticos y trazabilidad de autor en bit&#225;cora</td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>2 SP</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;">Juli&#225;n P&#233;rez</td>
    </tr>
    <tr>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>TSK-05.3</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>HU-09</strong> (6 SP)</td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;">Dise&#241;ar interfaz para par&#225;metros de consulta y vista previa de reportes</td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>2 SP</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;">V&#237;ctor D&#237;az</td>
    </tr>
    <tr>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>TSK-05.4</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>HU-09</strong> (6 SP)</td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;">Programar motor backend de exportaci&#243;n a formatos est&#225;ndar (PDF/Excel)</td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>3 SP</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;">Juli&#225;n P&#233;rez</td>
    </tr>
    <tr>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>TSK-05.5</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>HU-08</strong> y <strong>HU-09</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;">Probar notas de la bit&#225;cora, filtros y vista previa de reportes, y archivos exportados a PDF y Excel</td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>2 SP</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;">Michelle &#193;lvarez</td>
    </tr>
    <tr>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>TOTAL</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>HU-08 + HU-09</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>Suma total de Puntos del Sprint 5</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>10 SP</strong></td>
      <td style="border: 1px solid #8b949e; padding: 10px; vertical-align: top; overflow-wrap: anywhere;"><strong>Equipo Completo</strong></td>
    </tr>
  </tbody>
</table>


---


---

## 4. Mecanismos de Seguimiento y Control

Para garantizar la visibilidad del avance diario y el control de impedimentos durante las iteraciones de dos semanas, el equipo utiliza los siguientes mecanismos:

1. **Tablero Kanban Digital (Visualización de Flujo):**
   * **Por Hacer (*To Do*):** Historias/tareas seleccionadas para el Sprint actual.
   * **En Proceso (*In Progress*):** Tareas en desarrollo activo por los Developers (Víctor, Julián y Michelle).
   * **En Pruebas/Revisión (*QA / Review*):** Tareas terminadas que están siendo probadas funcionalmente contra sus Criterios de Aceptación.
   * **Hecho (*Done*):** Funcionalidades completamente integradas que cumplen con la Definición de Terminado (DoD).

2. **Reuniones de Sincronización Diaria (*Daily Scrum*):**
   * Sesiones breves de 10 a 15 minutos entre los Developers (Víctor, Julián y Michelle), con el Scrum Master como facilitador, para revisar el avance y detectar bloqueos técnicos. En el Sprint 1, solo entre Seidy y Walbyn.

3. **Métricas de Rendimiento (*Burn-down Chart* / Control de Puntos):**
   * Seguimiento al consumo de Puntos de Historia (SP) a lo largo del Sprint de dos semanas para asegurar que la meta se complete dentro del plazo acordado.



---

## Semana 5

En esta sección se consolida formalmente el alcance del proyecto, el *Product Backlog* priorizado y la especificación detallada de los criterios de aceptación, tomando como base las definiciones establecidas previamente en el Acta de Inicio y los análisis del proceso de la corredora de seguros:

### Declaración de Alcance
El alcance detallado del sistema web se encuentra formalmente delimitado en los [alcances del proyecto](#inclusiones-dentro-del-alcance), enfocándose exclusivamente en el uso interno de la empresa corredora de seguros sin contemplar portales externos ni pasarelas de pago.

### Product Backlog Priorizado
La lista oficial de requerimientos priorizados se detalla a continuación en el apartado de [product backlog](#1-product-backlog-inicial).

### Criterios de Aceptación
Las especificaciones de cada funcionalidad se encuentran documentadas en la [especificación detallada de las historias de usuario](#2-especificación-detallada-de-historias-de-usuario).

---

## Semana 6

## Plan temporal

El proyecto se organiza en cinco sprints, siguiendo la planificación establecida anteriormente:

- **Inicio previsto:** 30/09/2026.
- **Sprint 1 de análisis:** dos semanas, del 30/09/2026 al 14/10/2026.
- **Sprints 2 a 5 de desarrollo:** dos semanas cada uno, del 14/10/2026 al 09/12/2026.
- **Duración total prevista:** diez semanas: dos de análisis y ocho de desarrollo.
- **Entrega final prevista:** 09/12/2026.
- **Equipo:** Seidy Alanis, Walbyn González, Víctor Díaz, Julián Pérez y Michelle Álvarez.

Cada participante dedica **10 horas semanales**. En el Sprint 1 de análisis participan Seidy Alanis (Product Owner) y Walbyn González (Scrum Master), con **40 horas** entre ambos. En los Sprints 2 a 5 participan los cinco integrantes, con **100 horas por sprint** y **400 horas de desarrollo**. Se presupuestan **440 horas en total**.

## Estimaciones

Se conservan los puntos de historia (SP) del Product Backlog. Representan el tamaño relativo de cada funcionalidad según su esfuerzo, complejidad e incertidumbre. No equivalen a horas y siguen la escala de Fibonacci.

| ID | Historia de usuario | Puntos | Prioridad | Dependencias principales |
| --- | --- | --- | --- | --- |
| HU-01 | Autenticación y control de acceso | 8 | Alta | Roles y estructura inicial de usuarios definidos en el análisis. |
| HU-02 | Registro centralizado de solicitudes | 5 | Alta | HU-01 para identificar al usuario responsable. |
| HU-03 | Edición de solicitudes registradas | 3 | Alta | HU-01 y HU-02; reutilización del formulario y sus validaciones. |
| HU-04 | Actualización de estados y seguimiento | 3 | Alta | HU-01 y HU-02; solicitudes registradas y estructura básica del historial. |
| HU-05 | Búsqueda y filtros de trámites | 3 | Media | HU-01 y HU-02; datos de prueba para comprobar los filtros. |
| HU-06 | Gestión de usuarios | 6 | Alta | HU-01; servicio de correo disponible para la invitación contemplada en la historia. |
| HU-07 | Panel de control | 6 | Baja | HU-02 y HU-04; datos y estados disponibles para calcular indicadores. |
| HU-08 | Bitácora de observaciones y comentarios | 4 | Media | HU-01, HU-02 y el historial de cambios de estado en HU-04. |
| HU-09 | Reportes y exportación | 6 | Baja | HU-01, HU-02, HU-04 y criterios de consulta de HU-05. |
| **Total** | **9 historias de desarrollo** | **44** | | |

El desarrollo suma **44 SP**, distribuidos en cuatro sprints: 13, 9, 12 y 10 SP. Los 11 SP de análisis del Sprint 1 se contabilizan por separado. Los puntos de las tareas técnicas ya están incluidos en sus historias.

Para esta propuesta se contemplan **cinco sprints: uno de análisis y cuatro de desarrollo**. Los 44 SP se distribuyen en los cuatro sprints de desarrollo con 13, 9, 12 y 10 SP, respectivamente. Esta distribución representa un **promedio planificado de 11 SP por sprint**: (13 + 9 + 12 + 10) ÷ 4. Las estimaciones de la matriz y las duraciones del cronograma sirven de base para proyectar las entregas y los costos del proyecto.

## Cronograma de entregas

El siguiente gráfico burndown compara los puntos que se planificó tener pendientes al cierre de cada sprint con los puntos pendientes reales. La línea amarilla representa la planificación y la línea azul punteada, el avance real registrado hasta el cierre del Sprint 4. El valor real del Sprint 5 se registrará a su cierre, el 09/12/2026.

![Burndown planificado y real: puntos pendientes por sprint](Imagenes/burndown-release.svg)

<table style="width: 100%; border-collapse: collapse; table-layout: fixed;">
  <thead>
    <tr>
      <th style="width: 50%; padding: 12px 32px 12px 16px; text-align: left;">Momento de revisión</th>
      <th style="width: 25%; padding: 12px 16px; text-align: center;">Puntos pendientes<br>planificados (SP)</th>
      <th style="width: 25%; padding: 12px 16px; text-align: center;">Puntos pendientes<br>reales (SP)</th>
    </tr>
  </thead>
  <tbody>
    <tr><td style="padding: 12px 32px 12px 16px;">Inicio del proyecto (30/09/2026)</td><td style="padding: 12px 16px; text-align: center;">55</td><td style="padding: 12px 16px; text-align: center;">55</td></tr>
    <tr><td style="padding: 12px 32px 12px 16px;">Cierre del Sprint 1 (14/10/2026)</td><td style="padding: 12px 16px; text-align: center;">44</td><td style="padding: 12px 16px; text-align: center;">44</td></tr>
    <tr><td style="padding: 12px 32px 12px 16px;">Cierre del Sprint 2 (28/10/2026)</td><td style="padding: 12px 16px; text-align: center;">31</td><td style="padding: 12px 16px; text-align: center;">31</td></tr>
    <tr><td style="padding: 12px 32px 12px 16px;">Cierre del Sprint 3 (11/11/2026)</td><td style="padding: 12px 16px; text-align: center;">22</td><td style="padding: 12px 16px; text-align: center;">22</td></tr>
    <tr><td style="padding: 12px 32px 12px 16px;">Cierre del Sprint 4 (25/11/2026)</td><td style="padding: 12px 16px; text-align: center;">10</td><td style="padding: 12px 16px; text-align: center;">10</td></tr>
    <tr><td style="padding: 12px 32px 12px 16px;">Cierre del Sprint 5 (09/12/2026)</td><td style="padding: 12px 16px; text-align: center;">0</td><td style="padding: 12px 16px; text-align: center;">En curso</td></tr>
  </tbody>
</table>

El proyecto inicia con **55 SP pendientes: 11 de análisis y 44 de desarrollo**. Al cierre del Sprint 1 se planifica completar los 11 SP de análisis, por lo que **quedan 44 SP pendientes**. Los siguientes sprints reducen ese total hasta llegar a cero. Cada historia se planifica completa dentro de su sprint. Las fechas y entregables de los cinco sprints se detallan a continuación.

<table style="width: 100%; border-collapse: collapse;" border="1" cellpadding="10">
  <thead><tr><th>Sprint</th><th>Período</th><th>Historia / trabajo</th><th>SP</th><th>Entregable esperado</th><th>Hito de revisión</th></tr></thead>
  <tbody>
    <tr>
      <td rowspan="1" style="vertical-align: middle; text-align: center;"><strong>Sprint 1</strong><br><br></td>
      <td rowspan="1" style="vertical-align: middle;">30/09/2026 – 14/10/2026</td>
      <td><strong>Análisis y documentación inicial</strong></td><td style="text-align: center;">11</td><td>Acta de inicio, proyecto propuesto, alcance, roles, reglas de negocio y Product Backlog inicial.</td><td><strong>14/10/2026</strong><br>Revisión del acta, alcance, reglas de negocio y backlog inicial.</td>
    </tr>
    <tr>
      <td rowspan="2" style="vertical-align: middle; text-align: center;"><strong>Sprint 2</strong><br><br></td>
      <td rowspan="2" style="vertical-align: middle;">14/10/2026 – 28/10/2026</td>
      <td><strong>HU-01: Autenticación y control de acceso</strong></td><td style="text-align: center;">8</td><td>Inicio y cierre de sesión, validación de credenciales, permisos por rol y bloqueo de accesos no autorizados.</td><td><strong>28/10/2026</strong><br>Revisión de credenciales, cierre de sesión y restricciones de acceso.</td>
    </tr>
    <tr>
      <td><strong>HU-02: Registro centralizado de solicitudes</strong></td><td style="text-align: center;">5</td><td>Registro con validaciones, conservación de datos, responsable automático y estado inicial «Recibido».</td><td><strong>28/10/2026</strong><br>Revisión de registro, validaciones, guardado y asignación automática.</td>
    </tr>
    <tr>
      <td rowspan="3" style="vertical-align: middle; text-align: center;"><strong>Sprint 3</strong><br><br></td>
      <td rowspan="3" style="vertical-align: middle;">28/10/2026 – 11/11/2026</td>
      <td><strong>HU-03: Edición de solicitudes</strong></td><td style="text-align: center;">3</td><td>Formulario de edición con validaciones, guardado y cancelación, conservando el seguimiento.</td><td><strong>11/11/2026</strong><br>Revisión de edición, cancelación y conservación de datos.</td>
    </tr>
    <tr>
      <td><strong>HU-04: Estados y seguimiento</strong></td><td style="text-align: center;">3</td><td>Consulta y actualización de estados, historial automático de cambios y trazabilidad.</td><td><strong>11/11/2026</strong><br>Revisión de cambios de estado y trazabilidad.</td>
    </tr>
    <tr>
      <td><strong>HU-05: Búsqueda y filtros</strong></td><td style="text-align: center;">3</td><td>Búsqueda por cliente o póliza y filtros combinados por estado, aseguradora y canal.</td><td><strong>11/11/2026</strong><br>Revisión de búsquedas, filtros y consultas sin resultados.</td>
    </tr>
    <tr>
      <td rowspan="2" style="vertical-align: middle; text-align: center;"><strong>Sprint 4</strong><br><br></td>
      <td rowspan="2" style="vertical-align: middle;">11/11/2026 – 25/11/2026</td>
      <td><strong>HU-06: Gestión de usuarios</strong></td><td style="text-align: center;">6</td><td>Creación, edición y desactivación de usuarios, validaciones, correo de acceso y restricciones al colaborador.</td><td><strong>25/11/2026</strong><br>Revisión de usuarios, validaciones, correo y permisos.</td>
    </tr>
    <tr>
      <td><strong>HU-07: Panel de control</strong></td><td style="text-align: center;">6</td><td>Panel administrativo con indicadores, gráficas y filtros por fecha, colaborador y aseguradora.</td><td><strong>25/11/2026</strong><br>Revisión de indicadores, filtros y acceso exclusivo del administrador.</td>
    </tr>
    <tr>
      <td rowspan="2" style="vertical-align: middle; text-align: center;"><strong>Sprint 5</strong><br><br></td>
      <td rowspan="2" style="vertical-align: middle;">25/11/2026 – 09/12/2026</td>
      <td><strong>HU-08: Bitácora de observaciones</strong></td><td style="text-align: center;">4</td><td>Notas validadas y conservadas en orden cronológico, con autor, fecha y hora.</td><td><strong>09/12/2026</strong><br>Revisión de notas, validaciones y conservación del historial.</td>
    </tr>
    <tr>
      <td><strong>HU-09: Reportes y exportación</strong></td><td style="text-align: center;">6</td><td>Reportes administrativos con filtros, vista previa y exportación a PDF y Excel.</td><td><strong>09/12/2026</strong><br>Revisión de filtros, fechas, vista previa y archivos exportados.</td>
    </tr>
  </tbody>
</table>

**Cierre del proyecto:** revisión de la integración del sistema y de la documentación final.

Los hitos son fechas propuestas de revisión. Cada entrega se comprobará con los criterios de aceptación de sus historias y la Definición de Terminado. La autenticación y el registro permiten desarrollar el seguimiento; los datos de solicitudes y estados sirven de base para el panel y los reportes.

## Costos

<div style="display: block; width: 100%; box-sizing: border-box; border: 1px solid #cccccc; border-radius: 6px; padding: 8px 16px; margin: 12px 0;"><strong>Tarifa ilustrativa por hora: ₡4.000</strong></div>

Para estimar los costos del proyecto consideramos el trabajo del equipo, las herramientas y la infraestructura necesaria en cada sprint. Los cuatro sprints de desarrollo tienen el mismo costo estimado porque duran dos semanas y mantienen la misma dedicación del equipo. El sprint de análisis dura dos semanas y se presupuesta con la participación del Product Owner y del Scrum Master.

**Costo estimado por sprint de desarrollo:**

| Componente | Base de cálculo o supuesto | Costo por sprint |
| --- | --- | --- |
| Mano de obra del equipo | 5 integrantes × 10 horas/semana × 2 semanas × ₡4.000 | ₡400.000 |
| Herramientas | Uso previsto de herramientas gratuitas, sin licencias pagadas. | ₡0 adicionales |
| Infraestructura de desarrollo | Uso de computadoras, conexión existentes y entorno local, sin compras ni contrataciones adicionales presupuestadas. | ₡0 adicionales |
| **Total por sprint de desarrollo** | **Mano de obra + herramientas + infraestructura** | **₡400.000** |

Para el desarrollo utilizaremos las computadoras y la conexión disponibles, junto con herramientas gratuitas, por lo que no presupuestamos gastos adicionales en estos recursos. Los servicios de hosting, dominio, correo y base de datos de producción quedan pendientes de cotización y se agregarán al presupuesto cuando se definan.

**Costo del release = costo por sprint × sprints de desarrollo necesarios.**

**₡400.000 × 4 sprints = ₡1.600.000.**

El cálculo toma los cuatro sprints de desarrollo definidos en la propuesta, con una duración de dos semanas cada uno y la misma dedicación del equipo.

| Concepto | Base de cálculo | Costo estimado |
| --- | --- | --- |
| Sprint 1 de análisis (2 integrantes) | 2 integrantes × 10 horas por semana por integrante × 2 semanas × ₡4.000 por hora | ₡160.000 |
| Sprints 2 a 5 de desarrollo (5 integrantes) | 5 integrantes × 10 horas por semana por integrante × 2 semanas por sprint × 4 sprints × ₡4.000 por hora | ₡1.600.000 |
| **Costo base: análisis + desarrollo** | **₡160.000 + ₡1.600.000** | **₡1.760.000** |
| Reserva de contingencia propuesta | 10% del costo base, para correcciones y ajustes de integración | ₡176.000 |
| **Presupuesto del proyecto** | **Costo base + contingencia** | **₡1.936.000** |

El proyecto requiere **440 horas** (40 de análisis y 400 de desarrollo). A ₡4.000 por hora, la mano de obra cuesta ₡1.760.000. Con la reserva de contingencia del 10 % (₡176.000), el **presupuesto total es de ₡1.936.000**.

Un sprint adicional de dos semanas con las cinco personas costaría ₡400.000 en mano de obra.

**Presupuesto fijo y alcance flexible:** Proponemos ₡1.936.000 como límite inicial para el análisis y desarrollo bajo los supuestos anteriores. Si el trabajo pendiente supera ese monto, el Product Owner propondrá qué historias de menor prioridad, como HU-07 y HU-09, se posponen, y la Gerencia decidirá sobre ese cambio al alcance del proyecto para entregar primero las funcionalidades terminadas de mayor valor. Mantendremos los criterios de aceptación y la Definición de Terminado. Si se requieren servicios pagados, revisaremos su impacto antes de contratarlos y acordaremos si se ajusta el alcance o se aprueba un aumento del presupuesto.

---


## Semana 7

## Plan de comunicación

El plan de comunicación define qué información recibe cada interesado, con qué frecuencia, por qué medio y quién la transmite. Se basa en el [Mapa de interesados](#5-mapa-de-interesados): los de alto poder y alto interés se gestionan de cerca, y el resto se mantiene informado o se monitorea. La frecuencia y los canales se validarán con la Gerencia de la corredora.

### 1. Matriz de comunicación

| Interesado | Poder / Interés | Información que necesita | Evento | Frecuencia | Canal | Responsable |
| --- | --- | --- | --- | --- | --- | --- |
| Gerencia de la corredora | 5 / 5 | Avance del cronograma, entregas, riesgos, cambios de alcance y presupuesto. | Sprint Review. | Cada dos semanas. | Reunión virtual o presencial y correo con resumen. | Seidy Alanis |
| Empresa corredora de seguros | 5 / 5 | Beneficio esperado y aprobación de las entregas. | Sprint Review e informe de cierre. | Cada dos semanas / al cierre del proyecto. | Por medio de la Gerencia. | Seidy Alanis |
| Administradores | 4 / 5 | Permisos, estados de las solicitudes, panel de control y reportes. | Sprint Review y validación funcional. | Cada dos semanas. | Reunión y demostración del sistema. | Walbyn González |
| Colaboradores | 3 / 5 | Prototipos de pantallas, fechas de pruebas y capacitación. | Sesión de diseño y pruebas de usabilidad. | Cada dos semanas. | Reunión presencial y WhatsApp para coordinar. | Seidy Alanis |
| Encargado/área de TI | 4 / 4 | Requisitos técnicos, hosting, base de datos, respaldos y seguridad. | Mesa de trabajo técnica. | Al inicio, a mitad del desarrollo y antes del despliegue. | Reunión y correo. | Walbyn González |
| Equipo desarrollador | 3 / 5 | Avance diario, bloqueos y prioridades del sprint. | Daily Scrum, Sprint Planning, Sprint Review y Retrospectiva. | Diaria / cada dos semanas. | WhatsApp del equipo y tablero Kanban. | Equipo desarrollador |
| Clientes de la corredora | 2 / 3 | Estado de su trámite (de forma indirecta). | Sin comunicación directa del proyecto. | — | Por medio del colaborador, por los canales tradicionales. | — |
| Compañías aseguradoras | 3 / 2 | Ninguna del proyecto. | Sin comunicación directa del proyecto. | — | — | — |

Los clientes y las compañías aseguradoras no reciben comunicación directa del proyecto, ya que no interactúan con el sistema. Los clientes se mantienen informados por medio de los colaboradores. Las compañías aseguradoras tampoco participan en el proyecto: el sistema solo registra a qué aseguradora se envía cada trámite, y este se gestiona en la plataforma propia de cada aseguradora.

### 2. Eventos de comunicación

| Evento | Frecuencia y duración | Participantes | Propósito |
| --- | --- | --- | --- |
| Sprint Planning | Inicio de cada sprint, 1 hora. | Product Owner y equipo. | Definir la meta del sprint y el Sprint Backlog. |
| Daily Scrum | Diaria, de 10 a 15 minutos. | Developers (Víctor, Julián y Michelle), con el Scrum Master como facilitador. | Revisar qué se hizo, qué se hará y qué bloquea el avance. |
| Sprint Review | Cierre de cada sprint, 1 hora. | Product Owner, equipo, Gerencia y Administradores. | Demostrar el incremento y validarlo contra los criterios de aceptación. |
| Sprint Retrospective | Cierre de cada sprint, 30 minutos. | Scrum Team completo (los cinco integrantes). | Identificar mejoras del proceso de trabajo. |
| Informe de avance | Cada dos semanas, por correo, después de la Sprint Review. | Product Owner hacia la Gerencia. | Informar las historias terminadas, los puntos de historia consumidos (burndown), los riesgos y los próximos pasos. |

### 3. Reglas del equipo

**Tiempos de respuesta:**

- **WhatsApp del equipo:** respuesta el mismo día.
- **Correo electrónico:** máximo 24 horas hábiles.
- **Impedimentos que bloquean el trabajo:** se comunican el mismo día, sin esperar a la siguiente Daily Scrum.
- **Tablero Kanban:** se actualiza en el momento en que una tarea cambia de estado, no al final del sprint.

**Dónde se decide qué:**

| Tipo de decisión | Dónde se toma | Quién decide |
| --- | --- | --- |
| Prioridad del backlog y alcance del sprint | Sprint Planning | Product Owner |
| Cambios al alcance de todo el proyecto (el definido en el acta de inicio) | Sprint Review | Gerencia |
| Decisiones técnicas del desarrollo | Daily Scrum o reunión técnica del equipo | Equipo desarrollador |
| Infraestructura, hosting y seguridad | Mesa de trabajo técnica | Equipo desarrollador y Encargado de TI |
| Aceptación de un incremento | Sprint Review | Product Owner (con retroalimentación de la Gerencia) |
| Cambios de presupuesto o fechas | Sprint Review | Gerencia |
| Mejoras al proceso de trabajo | Sprint Retrospective | Equipo desarrollador |

Todo acuerdo tomado por WhatsApp o en una reunión se registra por escrito, mediante un correo o un comentario en el tablero Kanban, para que quede evidencia de la decisión.

### 4. Escalamiento de impedimentos y conflictos

**Impedimentos:**

1. **Nivel 1 — Desarrollador:** intenta resolver el impedimento por su cuenta. Plazo: 1 día.
2. **Nivel 2 — Scrum Master:** recibe el impedimento en la Daily Scrum o por WhatsApp y facilita su eliminación. Plazo: 2 días.
3. **Nivel 3 — Product Owner:** si el impedimento afecta el alcance o las prioridades, decide si se ajusta el Sprint Backlog.
4. **Nivel 4 — Gerencia o Encargado de TI:** si el impedimento afecta el presupuesto, las fechas, los recursos o la infraestructura.

**Conflictos:**

1. Las personas involucradas conversan directamente para buscar un acuerdo dentro de las siguientes 24 horas.
2. Si no se llega a un acuerdo, el Scrum Master media la conversación.
3. Si el conflicto es de alcance de un sprint o de prioridad, la decisión final la toma el Product Owner; si afecta el alcance de todo el proyecto, la toma la Gerencia. Si es técnico, se elige la opción de menor riesgo y se documenta la decisión.
4. El conflicto y su resolución se revisan en la Sprint Retrospective para evitar que se repita.



## Criterios de calidad

Los criterios de calidad definen las condiciones que debe cumplir el sistema en su conjunto, además de los criterios de aceptación de cada historia de usuario. Cada criterio es verificable y se comprueba al probar las historias de usuario con las que se relaciona.

| ID | Criterio de calidad | Cómo se verifica | Relación |
| --- | --- | --- | --- |
| CC-01 | **Seguridad de las contraseñas:** ninguna contraseña se almacena en texto legible. | Al revisar la tabla de usuarios, todas las contraseñas aparecen cifradas con bcrypt. | HU-01 |
| CC-02 | **Control de acceso por rol:** un Colaborador no puede consultar ni modificar funciones exclusivas del Administrador. | En las pruebas por rol, el 100 % de los intentos de un Colaborador de entrar a gestión de usuarios, panel de control o reportes, incluso por URL directa, es rechazado. | HU-01, HU-06, HU-07, HU-09 |
| CC-03 | **Rendimiento:** las consultas responden en un tiempo aceptable con un volumen representativo de datos. | El listado y la búsqueda de solicitudes cargan en menos de 5 segundos en las pruebas de volumen. | HU-05 |
| CC-04 | **Trazabilidad:** cada cambio de estado queda registrado de forma completa. | En el 100 % de los cambios de estado probados se registran el estado anterior, el nuevo estado, el autor, la fecha y la hora, incluso al simular una interrupción. | HU-04 |
| CC-05 | **Conservación de los datos:** la información confirmada no se pierde y no se confirma lo que no se guardó. | Los datos guardados se mantienen al recargar la página; ante una falla simulada, el sistema no muestra un mensaje de éxito. | HU-02, HU-03, HU-08 |
| CC-06 | **Validación de las entradas:** el sistema no acepta datos incompletos o inválidos. | Los formularios rechazan campos obligatorios vacíos o con solo espacios e indican qué debe corregirse. | HU-02, HU-03, HU-06 |
| CC-07 | **Privacidad de la información:** los datos sensibles se protegen conforme a la Ley N° 8968. | Ningún registro de errores ni archivo compartido contiene contraseñas o tokens completos, y solo los usuarios autenticados consultan datos de clientes. | HU-01 |

## Tablero Kanban en Jira

### Definición de Terminado (DoD) del desarrollo

Una tarea o historia de usuario se considera terminada cuando:

1. El código está completo y funciona sin errores.
2. Cumple todos los criterios de aceptación de su historia de usuario.
3. Fue probada por un integrante distinto de quien la desarrolló, preferentemente quien tiene la función de QA (Michelle Álvarez).
4. Está integrada en la rama principal sin afectar las funcionalidades existentes.
5. La documentación técnica relacionada está actualizada.

### Columnas del tablero

| Columna | Significado | Relación con la DoD |
| --- | --- | --- |
| **Por hacer** | Tareas del Sprint Backlog seleccionadas en el Sprint Planning que aún no se han iniciado. | Todavía no cumplen ningún punto de la DoD. |
| **En proceso** | Tareas que un integrante está desarrollando. | Se trabaja en el punto 1: código completo y funcionando. |
| **En pruebas / revisión** | Tareas con el código terminado que un integrante distinto de quien las desarrolló prueba contra los criterios de aceptación. | Se verifican los puntos 2 y 3: criterios de aceptación y prueba por otro integrante. |
| **Hecho** | Tareas integradas y documentadas. | Cumplen los puntos 1 a 5 de la DoD. |

### Límite WIP por columna

| Columna | Límite WIP | Justificación |
| --- | :---: | --- |
| **Por hacer** | Sin límite | Contiene las tareas comprometidas para el sprint; su cantidad ya está limitada por los puntos planificados en el Sprint Planning. |
| **En proceso** | 3 | Equivale a una tarea activa por cada uno de los tres Developers; limita el trabajo simultáneo para facilitar su finalización. |
| **En pruebas / revisión** | 2 | Evita que se acumulen tareas sin probar. Si la columna está llena, el equipo prueba lo pendiente antes de iniciar una tarea nueva. |
| **Hecho** | Sin límite | Es la columna final; acumula el trabajo terminado del sprint. |

### Regla para mover una tarjeta a "Hecho"

Una tarjeta solo pasa de **En pruebas / revisión** a **Hecho** cuando:

1. Un integrante distinto de quien desarrolló la tarea, preferentemente quien tiene la función de QA, la probó y confirmó que cumple los criterios de aceptación.
2. Se cumplen todos los puntos de la Definición de Terminado.
3. Se deja un comentario en la tarjeta con el resultado de la prueba.

Si la prueba falla, la tarjeta regresa a **En proceso** con un comentario que describe el error. Una historia de usuario se considera terminada cuando todas sus tareas están en **Hecho**, y su aceptación final se realiza en la Sprint Review.


### Enlace al tablero de Jira

https://walbyngonzalez-1793296365243.atlassian.net/jira/software/projects/TASK/boards/1/backlog?atlOrigin=eyJpIjoiMGI0MDkwZTg0ZTdkNDg0ZWIyODIxOGI3MmVlN2EyNDUiLCJwIjoiaiJ9

## Estrategia de validación

La estrategia de validación define cómo se comprueba que cada incremento cumple los criterios de aceptación de sus historias de usuario, los [criterios de calidad](#criterios-de-calidad) y la Definición de Terminado antes de entregarse.

| Tipo de validación | Qué se comprueba | Responsable | Cuándo | Evidencia |
| --- | --- | --- | --- | --- |
| **Pruebas funcionales** | Que la historia cumple cada uno de sus criterios de aceptación, incluidos los casos de error y las restricciones por rol. | Michelle Álvarez (QA), u otro integrante distinto de quien desarrolló la tarea. | Cuando la tarjeta está en «En pruebas / revisión». | Comentario en la tarjeta con el resultado de cada criterio. |
| **Pruebas de calidad** | Que se cumplen los criterios de calidad relacionados con la historia (CC-01 a CC-07). | Michelle Álvarez (QA), con apoyo de Julián Pérez en las pruebas de base de datos. | Junto con las pruebas funcionales de cada historia. | Comentario en la tarjeta con el criterio de calidad verificado. |
| **Pruebas de integración** | Que la funcionalidad nueva, integrada en la rama principal, no afecta a las funcionalidades existentes. | Víctor Díaz y Julián Pérez. | Al integrar cada historia en la rama principal. | Registro de la integración en el repositorio y comentario en la tarjeta. |
| **Pruebas de usabilidad** | Que los colaboradores pueden registrar, consultar y actualizar solicitudes sin dificultad. | Seidy Alanis, con los colaboradores de la corredora. | En las sesiones de diseño cada dos semanas. | Observaciones registradas y ajustes incorporados al Product Backlog. |
| **Validación del incremento** | Que el incremento del sprint responde a las necesidades del negocio. | Product Owner, Gerencia y Administradores. | En la Sprint Review de cada sprint. | Acta de la Sprint Review con la aceptación o las observaciones. |

**Un incremento se considera validado cuando:** todas sus historias están en «Hecho», cumplen el 100 % de sus criterios de aceptación y los criterios de calidad relacionados. Además, la Product Owner lo acepta en la Sprint Review, con la retroalimentación de la Gerencia.

---

## Semana 8

## Matriz de riesgos

**Escala:** probabilidad e impacto de 1 a 3 (bajo, medio y alto). **Prioridad = probabilidad × impacto:** baja (1–2), media (3–4) y alta (6–9).

Se consolidan 17 riesgos de implementación y uso. Cada uno identifica una situación que puede afectar al sistema; las comprobaciones funcionales habituales permanecen en los criterios de aceptación. Los riesgos se numeran consecutivamente del R-01 al R-17. Las valoraciones son iniciales y deben validarse con el equipo. Se propone probabilidad alta para R-07 porque varios módulos comparten la base de datos y los cambios durante el desarrollo pueden afectar a los formularios y consultas que dependen de ella.

| ID | Registro del riesgo | Probabilidad | Impacto | Prioridad |
| --- | --- | :---: | :---: | --- |
| R-01 | Permisos anteriores que siguen activos: si cambia el rol de una persona mientras tiene sesión abierta, podría conservar funciones de administrador que ya no le corresponden. | 2 | 3 | Alta (6) |
| R-02 | Formato del reporte desajustado: los nombres o las observaciones extensas podrían cortarse al exportar a PDF, aunque estén completos en el sistema. | 1 | 1 | Baja (1) |
| R-03 | Pérdida de información: una falla grave en la base de datos podría borrar solicitudes e historial y detener su seguimiento. | 1 | 3 | Media (3) |
| R-04 | Cambios tardíos en lo solicitado: la corredora podría cambiar campos o reglas después de desarrollar los formularios, obligando a repetir trabajo. | 3 | 2 | Alta (6) |
| R-05 | Diferencias entre dispositivos: una pantalla diseñada en computadora podría dejar campos, filtros o botones fuera de la pantalla en algunos celulares. | 1 | 2 | Baja (2) |
| R-06 | Consultas lentas al crecer los datos: una búsqueda que funciona con pocos casos podría tardar demasiado cuando se acumulen solicitudes. | 2 | 1 | Baja (2) |
| R-07 | Cambios incompatibles entre las partes del sistema: una modificación en la base de datos podría dejar desactualizados los formularios o las consultas de otro módulo. | 3 | 3 | Alta (9) |
| R-08 | Catálogos desactualizados: las listas desplegables de aseguradoras, canales de recepción o prioridades podrían no incluir una opción necesaria para registrar una solicitud y requerir una actualización puntual. | 3 | 1 | Media (3) |
| R-09 | Interrupción durante un cambio de estado: una falla de conexión con la base de datos podría guardar el nuevo estado sin guardar su historial, dejando el caso inconsistente. | 2 | 3 | Alta (6) |
| R-10 | Datos escritos con formatos distintos: nombres con tildes, espacios o pólizas con ceros iniciales podrían no encontrarse si la búsqueda interpreta esos datos de otra manera. | 2 | 2 | Media (4) |
| R-11 | Límites del proveedor de correo: el servicio contratado o gratuito podría bloquear envíos por cuota y dejar invitaciones pendientes aunque las cuentas ya estén creadas. | 2 | 3 | Alta (6) |
| R-12 | Fechas interpretadas de forma distinta: si el servidor y la corredora usan horarios diferentes, los movimientos cercanos a medianoche podrían aparecer en otro día en el historial, el panel y los reportes. | 2 | 2 | Media (4) |
| R-13 | Solicitudes duplicadas por reintento: si la respuesta tarda o se pierde después de guardar, el usuario podría reenviar el formulario y registrar dos veces el mismo trámite. | 2 | 3 | Alta (6) |
| R-14 | Contraseñas expuestas en registros de prueba: al investigar errores de acceso, el equipo podría guardar por accidente credenciales en mensajes o archivos compartidos. | 1 | 3 | Media (3) |
| R-15 | Ediciones simultáneas: dos colaboradores podrían modificar el mismo caso y el último guardado sobrescribir los cambios del primero. | 2 | 3 | Alta (6) |
| R-16 | Sesión activa de una cuenta desactivada: aunque se impidan nuevos accesos, una sesión emitida antes de la desactivación podría seguir consultando información. | 2 | 3 | Alta (6) |
| R-17 | Dependencia de una biblioteca de exportación: la herramienta para crear PDF y Excel podría no funcionar en el servidor elegido o requerir una licencia no presupuestada. | 2 | 3 | Alta (6) |

La imagen ubica los riesgos del registro según su probabilidad e impacto. Verde: aceptar; amarillo: vigilar; rojo: atender primero.

![Matriz de probabilidad e impacto con los 17 riesgos del proyecto](Imagenes/matriz-riesgos.svg)

## Plan de mitigación

Se atienden primero los riesgos de prioridad alta. Las mitigaciones de los nueve riesgos de prioridad alta se registran por su nombre e ID RSK como filas del [Product Backlog Inicial](#1-product-backlog-inicial); las de prioridad media y baja permanecen solo en esta tabla, donde se presenta el detalle de cada respuesta. Ninguna está asignada a los sprints, salvo RSK-13, que se activó en el caso simulado del [Registro de Solicitudes de Cambio](#registro-de-solicitudes-de-cambio) (CR-01). Si otro riesgo ocurre y requiere atención, la acción correspondiente se incorporará al Sprint Backlog. Las fechas de revisión son previstas y las acciones quedan pendientes de ejecución. Cada riesgo indica su estrategia de respuesta (evitar, mitigar, transferir o aceptar), el plan de contingencia que se aplica si el riesgo ocurre y el riesgo residual esperado después de aplicar la acción.

| Riesgo | Estrategia y acción | Dueño | Fecha de revisión | Disparador | Plan de contingencia | Riesgo residual |
| --- | --- | --- | --- | --- | --- | :---: |
| R-01 | **Mitigar (RSK-01):** Al cambiar un rol, renovar los permisos de la sesión y comprobar el cambio sin cerrar el navegador. | Julián Pérez | 18/11/2026 | Una cuenta conserva funciones de administrador después de cambiarla a colaborador. | Cerrar manualmente las sesiones del usuario afectado y revisar las acciones realizadas con el rol anterior. | Bajo |
| R-02 | **Aceptar (RSK-02):** Preparar una muestra con textos largos y ajustar los saltos de línea y de página del PDF. | Julián Pérez | 02/12/2026 | En la muestra exportada aparecen textos cortados o superpuestos. | Entregar el reporte en Excel, que conserva el texto completo, mientras se corrige el formato del PDF. | Bajo |
| R-03 | **Mitigar (RSK-03):** Programar copias de seguridad y ensayar la recuperación en una base separada. | Julián Pérez | 11/11/2026 | La base de datos pierde información o no puede recuperarse con la copia disponible. | Restaurar la última copia de seguridad y volver a registrar las solicitudes posteriores a partir de sus canales de origen. | Bajo |
| R-04 | **Mitigar (RSK-04):** Confirmar campos y reglas con ejemplos antes de desarrollar; registrar y estimar las solicitudes de cambio. | Seidy Alanis | 11/11/2026 | Se solicita cambiar una regla o un campo ya desarrollado. | Tramitar el cambio en el Registro de Solicitudes de Cambio; la Product Owner reprioriza y pospone historias de menor prioridad si es necesario. | Medio |
| R-05 | **Aceptar (RSK-05):** Revisar formularios, filtros y gráficos en los navegadores y tamaños de pantalla acordados con la corredora. | Víctor Díaz | 11/11/2026 | En un dispositivo previsto para el uso no se puede utilizar un campo, filtro o botón necesario. | Usar temporalmente una computadora para esa función mientras se corrige la pantalla. | Bajo |
| R-06 | **Aceptar (RSK-06):** Probar las consultas con un volumen representativo, mostrar resultados por páginas y revisar los campos de búsqueda. | Julián Pérez | 11/11/2026 | La carga del listado supera cinco segundos en las pruebas de volumen. | Limitar la búsqueda por rango de fechas y agregar índices a los campos más consultados. | Bajo |
| R-07 | **Mitigar (RSK-07):** Acordar la estructura de datos, guardar los cambios de la base en scripts y probarlos en un entorno compartido antes de integrarlos. | Julián Pérez | 11/11/2026 | Un módulo deja de guardar o consultar después de cambiar la estructura de datos. | Revertir el último script aplicado y volver a la versión integrada anterior hasta corregir el módulo afectado. | Medio |
| R-08 | **Mitigar (RSK-08):** Confirmar con la corredora las opciones de los catálogos de aseguradoras, canales y prioridades, y acordar quién solicita y realiza sus actualizaciones. | Seidy Alanis | 11/11/2026 | Al registrar una solicitud se necesita una opción que no aparece en una lista desplegable. | Registrar la solicitud con la opción más cercana, anotar el dato correcto en las observaciones y solicitar al equipo de desarrollo la actualización del catálogo. | Bajo |
| R-09 | **Evitar (RSK-09):** Guardar el estado y su historial en una sola operación y simular una interrupción entre ambos pasos. | Julián Pérez | 11/11/2026 | Al simular la interrupción, el estado y el último movimiento del historial no coinciden. | Corregir manualmente el estado del caso y registrar una observación que explique la corrección. | Bajo |
| R-10 | **Mitigar (RSK-10):** Acordar el tratamiento de tildes y espacios y conservar las pólizas como identificadores; preparar ejemplos de búsqueda. | Seidy Alanis | 11/11/2026 | Un caso existente no aparece por diferencias de escritura o por perder ceros de la póliza. | Localizar el caso con otros filtros (estado, aseguradora o canal) y corregir el dato mal escrito. | Bajo |
| R-11 | **Mitigar (RSK-11):** Confirmar la cuota del servicio, registrar envíos fallidos y permitir reintentos sin crear otra cuenta. | Julián Pérez | 18/11/2026 | El proveedor rechaza un envío por límite o indisponibilidad. | Enviar el acceso manualmente desde el correo de la corredora; si el problema persiste, cambiar de proveedor según el plan de salida de AD-03. | Medio |
| R-12 | **Evitar (RSK-12):** Definir una zona horaria común y preparar casos cercanos a medianoche para historial, panel y reportes. | Julián Pérez | 25/11/2026 | Un movimiento aparece en un día distinto al esperado en el historial, el panel o el reporte. | Corregir la hora de los registros afectados con la diferencia horaria conocida y volver a generar los reportes. | Bajo |
| R-13 | **Evitar (RSK-13):** Bloquear el botón durante el envío y controlar en el servidor que un reintento del mismo envío no cree otra solicitud. | Julián Pérez | 11/11/2026 | Un doble clic o un reintento tras perder la respuesta crea más de una solicitud. | Finalizar el trámite duplicado con una observación que remita al original e informar al Administrador para que lo excluya al interpretar el panel y los reportes. | Bajo |
| R-14 | **Evitar (RSK-14):** Excluir contraseñas y tokens de los registros y revisar los archivos de diagnóstico antes de compartirlos. | Michelle Álvarez | 11/11/2026 | Se encuentra una contraseña o un token completo en un registro o archivo compartido. | Cambiar de inmediato la contraseña o revocar el token expuesto y eliminar el archivo compartido. | Bajo |
| R-15 | **Mitigar (RSK-15):** Detectar si la solicitud cambió desde que se abrió y pedir recargar antes de aceptar un guardado desactualizado. | Julián Pérez | 11/11/2026 | La prueba con dos sesiones reemplaza silenciosamente un cambio reciente. | Avisar a ambos colaboradores y volver a ingresar el cambio perdido a partir de la información del trámite. | Bajo |
| R-16 | **Mitigar (RSK-16):** Revocar las sesiones al desactivar una cuenta y verificar que sus consultas posteriores sean rechazadas. | Julián Pérez | 18/11/2026 | Una sesión abierta antes de desactivar la cuenta todavía permite consultar información. | Cerrar desde el servidor todas las sesiones activas de la cuenta y revisar la información consultada. | Bajo |
| R-17 | **Mitigar (RSK-17):** Revisar licencia y requisitos y realizar una prueba corta de PDF y Excel en el servidor previsto antes de desarrollar la exportación completa. | Julián Pérez | 25/11/2026 | La prueba falla en el servidor o la licencia impide el uso previsto. | Reemplazar la biblioteca por otra de código abierto según el plan de salida de AD-04; mientras tanto, exportar en CSV. | Bajo |

### Adquisiciones críticas

Se consideran críticas las adquisiciones cuya falla detiene el sistema o una de sus funciones principales. Los proveedores indicados son propuestas iniciales y se confirmarán con el Encargado de TI y la Gerencia antes de contratar.

| ID | Proveedor propuesto | Tipo de contrato | Plan de salida |
| --- | --- | --- | --- |
| AD-03 · Correo electrónico (SMTP) | Servicio de correo transaccional con cuota gratuita (por ejemplo, Brevo o SendGrid), o el correo corporativo de la corredora. | Términos de servicio del proveedor (contrato de adhesión), plan gratuito o suscripción mensual sin permanencia. | El sistema usa el protocolo estándar SMTP y guarda las credenciales en la configuración, no en el código. Para cambiar de proveedor se actualiza la configuración y se reenvían las invitaciones pendientes desde el registro de envíos fallidos. |
| AD-04 · Exportación a PDF y Excel | Biblioteca de código abierto con licencia permisiva (MIT, BSD o Apache), elegida según el lenguaje del backend. | Licencia de software libre, sin costo ni contrato con un proveedor. | La exportación se concentra en un solo módulo del backend. Si la biblioteca deja de funcionar o cambia su licencia, se reemplaza solo ese módulo y se repiten las pruebas de HU-09 con los mismos filtros. |
| AD-05 · Hosting y base de datos | Servidor de la empresa, si el Encargado de TI lo confirma; si no, un proveedor de nube con base de datos administrada (por ejemplo, Render o DigitalOcean). | Suscripción mensual por consumo, sin permanencia mínima. | La base de datos es relacional estándar (SQL) y los cambios de estructura se guardan en scripts. Se mantienen copias de seguridad periódicas en formato exportable; para migrar se restaura la última copia en el nuevo servidor y se verifica la integridad de las solicitudes y el historial antes de apuntar el dominio. |
| AD-06 · Dominio web | Registrador de dominios a nombre de la corredora. | Registro anual renovable. | El dominio se registra a nombre de la empresa, no de un integrante del equipo. Para cambiar de registrador se solicita el código de transferencia y se actualizan los registros DNS. |

---

## Semana 9

### Matriz de responsabilidades (RACI)

La matriz RACI indica la participación de cada rol del equipo y de los interesados clave en las actividades principales del proyecto. Cada actividad tiene un único responsable de aprobarla (A).

**R** = Responsable (realiza la actividad) · **A** = Aprueba (rinde cuentas por el resultado) · **C** = Consultado (aporta información antes de decidir) · **I** = Informado (conoce el resultado) · **—** = No participa

| Actividad | Product Owner | Scrum Master | Developers | QA | Interesados |
| --- | :---: | :---: | :---: | :---: | :---: |
| Definir y priorizar el Product Backlog | A/R | C | C | C | C |
| Planificar el sprint y su Sprint Backlog | A | C | R | R | I |
| Definir y cumplir la Definition of Done | C | C | A/R | R | I |
| Estimar las historias | C | C | A/R | R | I |
| Facilitar los eventos Scrum y eliminar impedimentos | I | A/R | C | C | — |
| Diseñar e implementar las interfaces | C | I | A/R | I | — |
| Implementar la lógica, la base de datos y la seguridad | C | I | A/R | I | C |
| Probar las historias y registrar defectos | I | I | R | A/R | — |
| Validar la usabilidad de las pantallas | A/R | I | C | C | C |
| Integrar las funcionalidades en la rama principal | I | I | A/R | C | — |
| Aceptar el incremento en la Sprint Review | A/R | C | I | I | C |
| Informar el avance a la Gerencia | A/R | C | I | I | I |
| Gestionar los riesgos y sus mitigaciones | R | A | R | R | C |
| Definir la infraestructura, el hosting y los respaldos | I | C | R | — | A |
| Aprobar cambios de alcance del proyecto, presupuesto o fechas | R | C | I | I | A |

**Nota:** Developers: Víctor Díaz (frontend) y Julián Pérez (backend). Interesados: Gerencia, Encargado de TI, Administradores y Colaboradores; el Encargado de TI aprueba la infraestructura y la Gerencia, los cambios de alcance, presupuesto o fechas.

### Acta de Sprint Review y Sprint Retrospective
El acta de cierre del Sprint 1, con la Sprint Review y la Sprint Retrospective, se detalla en el apartado [Acta de cierre del Sprint 1](#acta-de-cierre-del-sprint-1).

---

## Semana 10

### Registro de Solicitudes de Cambio

**Caso simulado · R-13, solicitudes duplicadas por reintento (prioridad alta, 6).** Una persona registra un trámite. El servidor lo guarda, pero la confirmación se pierde. La persona vuelve a enviarlo y aparecen dos trámites para la misma solicitud. El equipo evalúa dos respuestas a ese mismo incidente.

**Flujo: solicitante → evaluación → decisión → registro.**

1. **Solicitud.** Un cliente, un interesado o un integrante del equipo presenta el cambio a la Product Owner, con el motivo y un ejemplo del problema.
2. **Evaluación.** El equipo de desarrollo revisa el impacto en alcance, tiempo, costo, calidad y riesgo. Si el cambio cabe en un sprint en curso, la Product Owner y el equipo de desarrollo comprueban que se puede asumir sin comprometer su objetivo.
3. **Decisión.** La Product Owner decide el alcance de los sprints: aprueba, difiere o rechaza los cambios que se resuelven dentro del Product Backlog y de los sprints, y documenta el motivo. La Gerencia decide el alcance de todo el proyecto, tal como está definido en el acta de inicio, y autoriza los cambios de presupuesto o de fechas. Si la solicitud modifica el alcance del proyecto, la Product Owner la presenta a la Gerencia en la Sprint Review.
4. **Registro.** El Scrum Master registra la decisión, el responsable y el sprint previsto. La Product Owner incorpora los cambios aprobados al Product Backlog, los vincula con su ID de cambio y comunica el resultado en la Sprint Review.

<table style="width: 100%; border-collapse: collapse; table-layout: fixed;">
  <thead>
    <tr>
      <th scope="col" bgcolor="#d0d0d0" style="border: 1px solid #8b949e; padding: 8px; vertical-align: top; overflow-wrap: anywhere; width: 6%; background-color: #d0d0d0; color: #24292f; text-align: left;">ID</th>
      <th scope="col" bgcolor="#d0d0d0" style="border: 1px solid #8b949e; padding: 8px; vertical-align: top; overflow-wrap: anywhere; width: 10%; background-color: #d0d0d0; color: #24292f; text-align: left;">Fecha</th>
      <th scope="col" bgcolor="#d0d0d0" style="border: 1px solid #8b949e; padding: 8px; vertical-align: top; overflow-wrap: anywhere; width: 12%; background-color: #d0d0d0; color: #24292f; text-align: left;">Solicitante</th>
      <th scope="col" bgcolor="#d0d0d0" style="border: 1px solid #8b949e; padding: 8px; vertical-align: top; overflow-wrap: anywhere; width: 21%; background-color: #d0d0d0; color: #24292f; text-align: left;">Descripción</th>
      <th scope="col" bgcolor="#d0d0d0" style="border: 1px solid #8b949e; padding: 8px; vertical-align: top; overflow-wrap: anywhere; width: 24%; background-color: #d0d0d0; color: #24292f; text-align: left;">Impacto</th>
      <th scope="col" bgcolor="#d0d0d0" style="border: 1px solid #8b949e; padding: 8px; vertical-align: top; overflow-wrap: anywhere; width: 19%; background-color: #d0d0d0; color: #24292f; text-align: left;">Decisión</th>
      <th scope="col" bgcolor="#d0d0d0" style="border: 1px solid #8b949e; padding: 8px; vertical-align: top; overflow-wrap: anywhere; width: 8%; background-color: #d0d0d0; color: #24292f; text-align: left;">Responsable</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border: 1px solid #8b949e; padding: 8px; vertical-align: top; overflow-wrap: anywhere;"><strong>CR-01</strong></td>
      <td style="border: 1px solid #8b949e; padding: 8px; vertical-align: top; overflow-wrap: anywhere;">25/11/2026</td>
      <td style="border: 1px solid #8b949e; padding: 8px; vertical-align: top; overflow-wrap: anywhere;">Colaborador de la corredora</td>
      <td style="border: 1px solid #8b949e; padding: 8px; vertical-align: top; overflow-wrap: anywhere;"><strong>Recuperar la confirmación</strong><br>Al reenviar el mismo formulario, devolver el número guardado y conservar un solo trámite.</td>
      <td style="border: 1px solid #8b949e; padding: 8px; vertical-align: top; overflow-wrap: anywhere;"><strong>Alcance</strong> · Registro de HU-02.<br><strong>Tiempo</strong> · Sprint 5, sujeto a estimación.<br><strong>Costo</strong> · ₡0 adicional si cabe en las horas previstas.<br><strong>Riesgo</strong> · Reduce duplicados por reintento.</td>
      <td style="border: 1px solid #8b949e; padding: 8px; vertical-align: top; overflow-wrap: anywhere;"><strong>Aprobada en la simulación</strong><br>Sprint 5<br>Evita duplicar el envío y recupera el número de trámite.</td>
      <td style="border: 1px solid #8b949e; padding: 8px; vertical-align: top; overflow-wrap: anywhere;">Juli&#225;n P&#233;rez (Backend)</td>
    </tr>
    <tr>
      <td style="border: 1px solid #8b949e; padding: 8px; vertical-align: top; overflow-wrap: anywhere;"><strong>CR-02</strong></td>
      <td style="border: 1px solid #8b949e; padding: 8px; vertical-align: top; overflow-wrap: anywhere;">25/11/2026</td>
      <td style="border: 1px solid #8b949e; padding: 8px; vertical-align: top; overflow-wrap: anywhere;">Administración de la corredora</td>
      <td style="border: 1px solid #8b949e; padding: 8px; vertical-align: top; overflow-wrap: anywhere;"><strong>Mostrar «Guardando…»</strong><br>Mostrar el mensaje «Guardando…» durante el proceso y un aviso claro si vence la espera.</td>
      <td style="border: 1px solid #8b949e; padding: 8px; vertical-align: top; overflow-wrap: anywhere;"><strong>Alcance</strong> · Formulario de HU-02.<br><strong>Tiempo</strong> · Por estimar, con pruebas de espera.<br><strong>Costo</strong> · Por estimar.<br><strong>Riesgo</strong> · Mejora el aviso al usuario durante la espera.</td>
      <td style="border: 1px solid #8b949e; padding: 8px; vertical-align: top; overflow-wrap: anywhere;"><strong>Diferida en la simulación</strong><br>Sprint por definir<br>Es una mejora del aviso al usuario y no afecta la integridad de los datos. Se reevaluará si las pruebas muestran que la espera confunde a los usuarios.</td>
      <td style="border: 1px solid #8b949e; padding: 8px; vertical-align: top; overflow-wrap: anywhere;">V&#237;ctor D&#237;az (Frontend)</td>
    </tr>
  </tbody>
</table>

#### Ítem de Product Backlog para CR-01

**PBI-CR-01 · Confirmar un envío repetido sin duplicar el trámite.** Este ítem especifica el cambio aprobado en el escenario simulado. Está vinculado a **HU-02** y desarrolla la mitigación **RSK-13**: al aprobarse CR-01, la fila de RSK-13 del Product Backlog pasa al Sprint 5. Su estimación se confirma en el refinamiento; hasta entonces el Sprint 5 mantiene sus 10 SP. Si se confirma, se incorporará al sprint tras estimarlo y los puntos pendientes y el burndown se ajustarán en ese momento.

- **Criterio de aceptación 1.** Si el servidor guarda un trámite y se pierde la confirmación, al reenviar el mismo intento el sistema devuelve el número del trámite guardado y existe un solo registro.
- **Criterio de aceptación 2.** Si el usuario inicia una solicitud distinta, el sistema la procesa como un nuevo trámite.
- **Aplicación y verificación.** La persona responsable de backend incorpora la protección en el registro. El equipo simula un doble clic, una confirmación perdida y un envío nuevo. El Scrum Master registra el resultado de las pruebas en CR-01.

### Acuerdos de trabajo (Working Agreements)

| ID | Acuerdo | Cómo se verifica |
| --- | --- | --- |
| WA-01 | Usamos WhatsApp para avisos y respondemos los mensajes que requieren acción durante el mismo día hábil. | Revisamos la hora del aviso y la primera respuesta. |
| WA-02 | Registramos en el tablero las decisiones que afectan una tarea antes de cerrar el día hábil. | La tarjeta indica la decisión y su responsable. |
| WA-03 | En el Daily compartimos el avance, el siguiente paso y los bloqueos que afectan el objetivo del sprint. | Cada bloqueo identificado queda anotado con una persona responsable de darle seguimiento. |
| WA-04 | Actualizamos el estado de una tarea en el tablero el día en que cambia. | El historial de la tarjeta refleja el cambio ese día. |
| WA-05 | Damos una primera revisión a cada pull request dentro de un día hábil desde que se solicita. | Las marcas de tiempo muestran cuándo se pidió y cuándo se dio la revisión. |
| WA-06 | Movemos una tarjeta a «Hecho» cuando cumple los criterios de aceptación y la Definición de Terminado. | La tarjeta incluye evidencia de las pruebas y de la revisión. |
| WA-07 | Registramos quién tomó cada decisión y por qué. La Product Owner decide la prioridad del producto y el equipo de desarrollo acuerda la implementación. | El registro de la decisión incluye el responsable, el motivo y la fecha. |
| WA-08 | Si el desacuerdo sigue abierto al siguiente Daily, el Scrum Master lo lleva al equipo y a la Product Owner. Si afecta fechas o presupuesto, lo escalan a Gerencia. | El registro indica cuándo se escaló, a quién y qué se acordó hacer. |
| WA-09 | Presentamos los cambios que afectan el alcance, el tiempo o el costo por medio del Registro de Solicitudes de Cambio antes de incorporarlos al sprint. | La tarea vinculada tiene un ID de solicitud y una decisión registrada. |

**Validación por puño de cinco.** El equipo votará cada acuerdo por separado de 0 a 5. Si alguien marca 0 o 1, el Scrum Master le pide que explique qué ajuste permitiría aumentar su apoyo. El equipo conversa y vuelve a votar los acuerdos que tengan alguna puntuación inferior a 3. Cada regla se cierra cuando todas las personas marcan al menos 3.

**Revisión propuesta:** 09/12/2026, en la Retrospective del Sprint 5. El equipo revisará la evidencia de cumplimiento y actualizará los acuerdos que lo requieran.

**Resultado del puño de cinco:**

| Acuerdo | Seidy | Walbyn | Víctor | Julián | Michelle | Estado |
| --- | :---: | :---: | :---: | :---: | :---: | --- |
| WA-01 | 5 | 4 | 4 | 5 | 4 | Cerrado |
| WA-02 | 4 | 5 | 4 | 4 | 5 | Cerrado |
| WA-03 | 5 | 5 | 4 | 4 | 4 | Cerrado |
| WA-04 | 4 | 4 | 5 | 5 | 4 | Cerrado |
| WA-05 | 4 | 5 | 4 | 4 | 4 | Cerrado |
| WA-06 | 5 | 4 | 5 | 4 | 4 | Cerrado |
| WA-07 | 4 | 4 | 4 | 5 | 5 | Cerrado |
| WA-08 | 4 | 5 | 4 | 5 | 4 | Cerrado |
| WA-09 | 5 | 4 | 5 | 4 | _ | Cerrado |
