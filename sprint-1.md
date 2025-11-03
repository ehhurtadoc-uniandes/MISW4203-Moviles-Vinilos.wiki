# Sprint 1 - MISW4203-Moviles-Vinilos

## Integrantes del equipo

| Nº | Nombre y Apellido                     | Código    | Correo                        |
|----|---------------------------------------|-----------|-------------------------------|
| 1  | Edwin Hernán Hurtado Cruz             | 202326341 | eh.hurtado@uniandes.edu.co    |
| 2  | Harold Andrés Bartolo Moscoso         | 202513889 | h.bartolo@uniandes.edu.co     |
| 3  | Sergio Fernando Barrera Molano        | 202517034 | sf.barreram1@uniandes.edu.co  |
| 4  | Juan José Restrepo Bonilla            | 202516633 | jj.restrepob1@uniandes.edu.co |

---

## Tabla de Contenidos

- [Sprint 1 - MISW4203-Moviles-Vinilos](#sprint-1---misw4203-moviles-vinilos)
  - [Integrantes del equipo](#integrantes-del-equipo)
  - [Backlog a ejecutar durante el Sprint 1](#backlog-a-ejecutar-durante-el-sprint-1)
  - [Wireframes](#wireframes)
- [Arquitectura](#arquitectura)
  - [Diagrama de clases](#diagrama-de-clases)
  - [Diagrama de paquetes](#diagrama-de-paquetes)
  - [Diagrama de componentes](#diagrama-de-componentes)
- [Estrategia de Pruebas (EP)](#estrategia-de-pruebas-ep)
  - [1. Contexto del Proyecto](#1-contexto-del-proyecto)
  - [2. Objetivos de la Estrategia de Pruebas](#2-objetivos-de-la-estrategia-de-pruebas)
  - [3. Alcance de las Pruebas](#3-alcance-de-las-pruebas)
  - [4. TNT – Técnicas, Niveles y Tipos de Pruebas](#4-tnt--técnicas-niveles-y-tipos-de-pruebas)
  - [5. Distribución del Esfuerzo](#5-distribución-del-esfuerzo)
  - [6. Recursos Disponibles](#6-recursos-disponibles)
  - [7. Cronograma de Ejecución – Sprint 1 (2 semanas)](#7-cronograma-de-ejecución--sprint-1-2-semanas)
  - [8. Productos Esperados](#8-productos-esperados)
  - [9. Criterios de Aceptación](#9-criterios-de-aceptación)
  - [10. Control y Monitoreo](#10-control-y-monitoreo)
  - [11. Riesgos y Mitigación](#11-riesgos-y-mitigación)
  - [12. Resultados de las Pruebas](#12-resultados-de-las-pruebas)
    - [Escenarios de Prueba E2E por HU](#escenarios-de-prueba-e2e-creados-por-cada-hu)
    - [Resumen de Ejecución](#resumen-de-ejecución)
    - [Cobertura de Pruebas](#cobertura-de-pruebas)
    - [Evidencias de la ejecución de la Estrategia de Pruebas y de las Pruebas E2E](#evidencias-de-la-ejecución-de-la-estrategia-de-pruebas-y-de-las-pruebas-e2e)
- [Resultados del Sprint](#resultados-del-sprint)
  - [Archivo APK instalable](#archivo-apk-instalable)
  - [Release del sprint 1](#release-del-sprint-1)
  - [Resumen del Sprint 1](#resumen-del-sprint-1)
  - [Screenshots y evidencias finales](#screenshot-de-la-implementación-final-del-hu01---consultar-catálogo-de-álbumes---corriendo-en-el-emulador-de-android-studio)
  - [Conclusiones del Sprint](#conclusiones-del-sprint)
- [Historias de Usuario de la Iteración](#historias-de-usuario-de-la-iteración)
- [Reuniones](#reuniones)
- [Retrospectiva](#retrospectiva)

---

### Backlog a ejecutar durante el Sprint 1
<img width="1122" height="888" alt="image" src="https://github.com/user-attachments/assets/2a5202a5-4153-4735-b420-7708f9432c27" />

Link al tablero del repositorio: [Sprint 1](https://github.com/ehhurtadoc-uniandes/MISW4203-Moviles-Vinilos/milestone/1)

### Wireframes

Link a Figma creado: [Figma Navegable Vinilos](https://www.figma.com/design/E2HazRnwXOQlFKPmdF0jKM/Wireframe-Vinilos?node-id=0-1&t=nneC5enkCaYVsMYU-0)

#### HU01 - Consultar catálogo de álbumes
<img width="398" height="854" alt="image" src="https://github.com/user-attachments/assets/a8f93853-49f8-4477-b27a-242ab1e37ef2" /> 

#### HU02 - Consultar la información detallada de un álbum 
<img width="395" height="955" alt="image" src="https://github.com/user-attachments/assets/a3aa6ef5-c75d-4b86-97b7-c240fae9fe91" />  <img width="396" height="958" alt="image" src="https://github.com/user-attachments/assets/e0704f6e-41df-4fc0-a1be-866762549cc9" />

---

## Arquitectura

### Diagrama de clases
<img alt="class_diagram drawio" src="https://github.com/user-attachments/assets/cf688a18-ab4f-43e4-951f-6b1835ebffcb" />

### Diagrama de paquetes
<img alt="package_diagram drawio" src="https://github.com/user-attachments/assets/6855ae49-9cab-41c4-a4ac-b7acd92402e3" />

### Diagrama de componentes
<img alt="component_diagram drawio" src="https://github.com/user-attachments/assets/868e8b91-6a11-4302-bfb8-a70d7dc0bece" />

---

# Estrategia de pruebas (EP)

## 1. Contexto del Proyecto
Nombre: Vinilos Móviles  
Tipo de aplicación: Android nativa (Kotlin Programming Language)
Descripción:
Vinilos Móviles es una aplicación que permite al usuario explorar un catálogo de álbumes musicales, visualizar sus detalles, canciones, artistas, y colecciones asociadas. 

Durante este primer sprint se desarrollan las siguientes Historias de Usuario (HU):

| HU | Descripción                                    | Asignados                     | Puntos de Historia |
|----|------------------------------------------------|-------------------------------|--------------------|
| 01 | Consultar catálogo de álbumes                  | Sergio Barrera, Juan Restrepo | 5                  |
| 02 | Consultar la información detallada de un álbum | Edwin Hurtado, Harold Bartolo | 5                  |

---

## 2. Objetivos de la Estrategia de Pruebas

### Objetivo General
Diseñar e implementar una estrategia de pruebas funcionales automatizadas para la aplicación Vinilos Móviles, enfocada en validar el correcto funcionamiento de las funcionalidades desarrolladas durante el Sprint 1, asegurando la calidad del producto mediante pruebas E2E con Espresso/Kraken y validaciones estáticas mediante LINT.

### Objetivos Específicos
- Diseñar una estrategia de pruebas centrada en las funcionalidades implementadas en el primer sprint (HU01 y HU02), priorizando el enfoque E2E.  
- Ejecutar pruebas de sistema y aceptación mediante Espresso, verificando la correcta interacción de los componentes y la experiencia del usuario final.  
- Incorporar herramientas de validación estática (LINT) para garantizar la calidad del código y el cumplimiento de estándares Android.  
- Documentar resultados de ejecución, hallazgos y evidencias, permitiendo trazabilidad entre historias de usuario, pruebas y defectos detectados.  
- Asegurar la ejecución y control de pruebas dentro del entorno local de los cuatro integrantes del equipo, sin dependencia de infraestructura cloud ni recursos externos.  

---

## 3. Alcance de las Pruebas
- Incluye:
  - Validación funcional E2E de las HU01 y HU02.  
  - Ejecución de pruebas automatizadas con Espresso.  
  - Verificación de interfaz gráfica, navegación, y visualización de datos.  
  - Validación estática del código fuente con LINT.  

- Excluye:
  - Pruebas unitarias o de integración.  
  - Pruebas no funcionales (rendimiento, carga o seguridad).  
  - Validación de APIs externas (Ya se cuenta con el API en Docker de forma Local y/o desplegado en web gracias al apoyo del servidor y dominio de @Harold Bartolo).

---

## 4. TNT – Técnicas, Niveles y Tipos de Pruebas

| Nivel      | Tipo                   | Técnica                      | Objetivo |
|------------|------------------------|------------------------------|----------|
| Sistema    | Funcional / Caja Negra | Pruebas E2E con Espresso     | Validar el comportamiento integral de la app desde la perspectiva del usuario final. |
| Sistema    | Estática               | LINT | Asegurar cumplimiento de estándares de código Android y buenas prácticas. |
| Aceptación | Funcional / Caja Negra | Escenarios de aceptación E2E | Confirmar que las HU01 y HU02 cumplen los criterios de aceptación del producto. |

---

## 5. Distribución del Esfuerzo
Dado que este sprint tiene una duración de 2 semanas, la distribución de esfuerzo se plantea así:

| Nivel de Prueba | Técnica                | Porcentaje de Esfuerzo | Observaciones                                                           |
|-----------------|------------------------|------------------------|-------------------------------------------------------------------------|
| Sistema         | E2E con Espresso       | 80%                    | Pruebas automatizadas que cubren todos los escenarios definidos por HU. |
| Sistema         | LINT (estática)        | 10%                    | Validación del código fuente antes de la integración final.             |
| Aceptación      | Validación final de HU | 10%                    | Confirmación del cumplimiento de los criterios de aceptación.           |

---

## 6. Recursos Disponibles

| Tipo            | Descripción                                        | Restricciones                    |
|-----------------|----------------------------------------------------|----------------------------------|
| Humanos         | 4 desarrolladores (2 por HU + soporte entre pares) | Ejecución local, sin QA dedicado |
| Computacionales | Equipos locales con Android Studio y emuladores    | Sin infraestructura cloud        |
| Económicos      | No aplica                                          | Ejecución y análisis local       |

**El compañero Harold Bartolo realizó la instalación de un servidor en la Web con el BackEnd entregado, de forma que la app se puede instalar en dispositivos móviles y mediante conexión a internet se puede realizar la ejecución del App sin problema.**

---

## 7. Cronograma de Ejecución – Sprint 1 (2 semanas)

| Semana   | Actividades Principales                                                                             |
|----------|-----------------------------------------------------------------------------------------------------|
| Semana 1 | Configuración de entorno, ejecución de LINT, diseño de pruebas y automatización E2E HU01.           |
| Semana 2 | Ejecución de pruebas E2E HU02, consolidación de resultados, registro de hallazgos y reporte final.  |

---

## 8. Productos Esperados
- Suite automatizada de pruebas E2E en Espresso ejecutada sobre las HU01 y HU02.  
- Reporte de resultados de ejecución (casos exitosos, fallidos, evidencias visuales).  
- Reporte de hallazgos y defectos encontrados.  
- Informe de validación estática (LINT).  
- Documento de cierre del Sprint con resumen de cobertura y calidad del producto (Este Wiki).

---

## 9. Criterios de Aceptación
- Se considera que las pruebas del sprint están completadas cuando:
  - Todos los casos E2E definidos se ejecutan exitosamente sin generar errores.  
  - No existen defectos críticos pendientes.  
  - El reporte de LINT no contiene errores de severidad alta.  

---

## 10. Control y Monitoreo
- Seguimiento mediante repositorio Git y tableros colaborativos (GitHub Projects) en la issue.  
- Registro de defectos en Issues con vínculo a la HU correspondiente.  
- Revisión de resultados y evidencias al cierre de cada sprint.  

---

## 11. Riesgos y Mitigación

| Riesgo                                    | Impacto | Mitigación                                                       |
|-------------------------------------------|---------|------------------------------------------------------------------|
| Fallos en el entorno de emulación Android | Medio   | Uso de emuladores iguales y backup de configuración.             |
| Falta de cobertura en algunos flujos      | Medio   | Revisión entre pares y ejecución manual complementaria.          |
| Limitaciones de tiempo (sprint corto)     | Alto    | Priorización de casos críticos E2E y automatización incremental. |

---

## 12. Resultados de las Pruebas

### Escenarios de Prueba E2E creados por cada HU

#### HU01 – Consultar Catálogo de Álbumes

| Nombre de la prueba                                              | Descripción      |
|------------------------------------------------------------------|------------------|
| `testConsultarCatalogoAlbums_ScrollEnLaLista`                    | Verifica que el usuario pueda desplazarse correctamente por la lista de álbumes sin errores de carga ni bloqueos. |
| `testConsultarCatalogoAlbums_VerificaLayoutDeGrid`               | Comprueba que los álbumes se muestren en una cuadrícula (grid) con el diseño esperado. |
| `testConsultarCatalogoAlbums_VerificaTituloEnBarraSuperior`      | Valida que la barra superior muestre el título correcto del catálogo de álbumes. |
| `testConsultarCatalogoAlbums_VerificaQueTengaAlMenosUnAlbum`     | Asegura que el catálogo muestre al menos un álbum disponible al cargar la vista. |
| `testConsultarCatalogoAlbums_RefreshPullToRefresh`               | Comprueba que la acción de “arrastrar para refrescar” actualice correctamente la lista de álbumes. |
| `testConsultarCatalogoAlbums_NavegacionEntreSecciones`           | Valida que el usuario pueda moverse entre diferentes secciones o pestañas desde el catálogo. |
| `testConsultarCatalogoAlbums_VerificaMenuNavegacionInferior`     | Verifica que el menú de navegación inferior se muestre y funcione correctamente en la vista del catálogo. |
| `testConsultarCatalogoAlbums_VerificaQueSeVisualizenDatosDelAlbum` | Comprueba que cada tarjeta de álbum muestre la información esencial (nombre, artista, imagen). |
| `testConsultarCatalogoAlbums_VerificaQueSeCargueLaListaDeAlbums` | Valida que la lista completa de álbumes se cargue correctamente desde la fuente de datos. |

A continuación, se presenta el link para acceder a los resultados de las pruebas de la HU01 [Resultados E2E HU01](https://uniandes-my.sharepoint.com/:u:/g/personal/sf_barreram1_uniandes_edu_co/ET_Uih17u1RKrt8khDKMj_oBcoIRHx_Ntgj5_Qm5EFUcrA?e=IvTD2W)

De la misma forma se generó este video de la ejecución de las pruebas E2E: [Video ejecución E2E HU01](https://uniandes-my.sharepoint.com/:v:/g/personal/sf_barreram1_uniandes_edu_co/EWwTUjncYTBFn4YuZ8RuqTQBXrR5EE0cpjp8C-7OsBDGkw?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=BFp3ri)

---

#### HU02 – Consultar Detalle de un Álbum

| Nombre de la prueba                                              | Descripción      |
|------------------------------------------------------------------|------------------|
| `testConsultarDetalleAlbum_VerificalnformacionBasicaDelAlbum`    | Verifica que los datos principales del álbum (nombre, artista, portada) se muestren correctamente. |
| `testConsultarDetalleAlbum_VerificaTituloEnBarraSuperior`        | Comprueba que la barra superior del detalle muestre el título del álbum seleccionado. |
| `testConsultarDetalleAlbum_NavegacionEntreVariosAlbumes`         | Valida que el usuario pueda navegar entre distintos álbumes sin errores en la transición. |
| `testConsultarDetalleAlbum_VerificaSeccionDelnterpretes`         | Asegura que la sección de intérpretes o artistas asociados al álbum sea visible y correcta. |
| `testConsultarDetalleAlbum_VerificaDescripcionYFechaLanzamiento` | Comprueba que la descripción del álbum y su fecha de lanzamiento se muestren adecuadamente. |
| `testConsultarDetalleAlbum_RegresarALaLista`                     | Verifica que el usuario pueda regresar desde el detalle del álbum a la lista de catálogo sin fallos. |
| `testConsultarDetalleAlbum_VerificaSeccionDePistas`              | Valida que la lista de canciones o pistas del álbum se cargue correctamente. |
| `testConsultarDetalleAlbum_VerificaScrollEnDetalle`              | Comprueba que el desplazamiento vertical dentro del detalle funcione sin errores visuales. |
| `testConsultarDetalleAlbum_NavegacionDesdeListaAlDetalle`        | Valida que al seleccionar un álbum en la lista se abra correctamente su vista detallada. |
| `testConsultarDetalleAlbum_VerificaMenuNavegacionInferiorVisible` | Verifica que el menú de navegación inferior permanezca visible en la pantalla de detalle. |

A continuación, se presenta el link para acceder a los resultados de las pruebas de la HU02 [Resultados E2E HU02](https://uniandes-my.sharepoint.com/:u:/g/personal/sf_barreram1_uniandes_edu_co/EWBe7wUarvFBlE-FDUzu54sBIjcRXEHUJQOl0HC-MAR2Ww?e=v6whbh)

De la misma forma se generó este video de la ejecución de las pruebas E2E: [Video ejecución E2E HU02](https://uniandes-my.sharepoint.com/:v:/g/personal/sf_barreram1_uniandes_edu_co/EY9utcKD_4RDvMmQoXFOJUEBOODQaAwQR55dX9-oR4ykcA?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=9ssPfH)

### Resumen de Ejecución
| HU   | Total de Pruebas | Exitosas | Fallidas | Observaciones |
|------|------------------|----------|----------|----------------|
| HU01 | 9                | 9        | 0        | Todas las pruebas de catálogo son ejecutadas correctamente; interfaz y navegación verificadas. |
| HU02 | 10               | 10       | 0        | Las pruebas del detalle del álbum se ejecutaron sin errores; validaciones de contenido y navegación exitosas. |

### Cobertura de Pruebas
- Total de casos ejecutados: 19  
- Porcentaje de éxito: 100%  
- Defectos críticos detectados: 0  
- Defectos menores: 0  

### Evidencias de la ejecución de la Estrategia de Pruebas y de las Pruebas E2E
- Capturas de pantalla de ejecución de las pruebas para la HU01 / Logs de consola / resultados de Espresso:
<img width="1176" height="476" alt="image" src="https://github.com/user-attachments/assets/7ce7d6a3-fb14-4eed-8a22-dc86554f9ce0" />

A continuación, se presenta el link para acceder a los resultados de las pruebas de la HU01 [Resultados E2E HU01](https://uniandes-my.sharepoint.com/:u:/g/personal/sf_barreram1_uniandes_edu_co/ET_Uih17u1RKrt8khDKMj_oBcoIRHx_Ntgj5_Qm5EFUcrA?e=IvTD2W)

De la misma forma se generó este video de la ejecución de las pruebas E2E: [Video ejecución E2E HU01](https://uniandes-my.sharepoint.com/:v:/g/personal/sf_barreram1_uniandes_edu_co/EWwTUjncYTBFn4YuZ8RuqTQBXrR5EE0cpjp8C-7OsBDGkw?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=BFp3ri)

- Capturas de pantalla de ejecución de las pruebas para la HU02 / Logs de consola / resultados de Espresso:
<img width="1204" height="476" alt="image" src="https://github.com/user-attachments/assets/6e029326-fca7-44f4-9606-a3164e77c08e" />

A continuación, se presenta el link para acceder a los resultados de las pruebas de la HU02 [Resultados E2E HU02](https://uniandes-my.sharepoint.com/:u:/g/personal/sf_barreram1_uniandes_edu_co/EWBe7wUarvFBlE-FDUzu54sBIjcRXEHUJQOl0HC-MAR2Ww?e=v6whbh)

De la misma forma se generó este video de la ejecución de las pruebas E2E: [Video ejecución E2E HU02](https://uniandes-my.sharepoint.com/:v:/g/personal/sf_barreram1_uniandes_edu_co/EY9utcKD_4RDvMmQoXFOJUEBOODQaAwQR55dX9-oR4ykcA?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=9ssPfH)

- Reporte de LINT.  

#### Configuración del entorno de LINT
<img width="838" height="475" alt="image" src="https://github.com/user-attachments/assets/27d47bc1-cbe4-45bd-a895-761ea870236b" />

#### Resultados de la ejecución:
<img width="620" height="320" alt="image" src="https://github.com/user-attachments/assets/80a53a28-7628-4ad5-b92f-b3f2501d5c31" />

**Inspection Results**

Project Default profile  
103 warnings  
6 weak warnings  
178 typos

- Android Lint: Accessibility - 2 warnings
- Android Lint: Correctness - 21 warnings
- Android Lint: Internationalization - 28 warnings
- Android Lint: Performance - 12 warnings
- Android Lint: Productivity - 15 warnings
- Android Lint: Security - 1 warning
- JVM languages - 4 warnings
- Java - 15 warnings
- Kotlin - 5 warnings, 6 weak warnings
- Proofreading - 178 typos

Como se puede evidencia NO se evidenciaron errores críticos / graves para la corrección, lo cual demuestra implementación de buenas practicas en el desarrollo.

---

## Resultados del Sprint

### Archivo APK instalable

En el siguiente link se encuentra la [carpeta contenedora](https://github.com/ehhurtadoc-uniandes/MISW4203-Moviles-Vinilos/tree/main/APKs%20Release) que contiene los APK para este sprint y para los siguientes, el APK para este sprint es [Vinilos 1.0 APK](https://github.com/ehhurtadoc-uniandes/MISW4203-Moviles-Vinilos/blob/main/APKs%20Release/Vinilos_1.0.apk)

### Release del sprint 1

A continuación, se presenta el link al release del Sprint 1 - [Release 1.0](https://github.com/ehhurtadoc-uniandes/MISW4203-Moviles-Vinilos/releases/tag/1.0.0), el cual contiene el código, pruebas, APK y resultados del desarrollo del Sprint 1.

### Resumen del Sprint 1

| Métrica                        | Valor   | Comentario  |
|--------------------------------|---------|-------------|
| HU completadas                 | 2 / 2   | Ambas historias de usuario (HU01 y HU02) fueron completadas en su totalidad. |
| Sub-issues completadas         | 10 / 10 | Cada HU se dividió en 5 sub-issues: interfaz gráfica, modelo, view model, pruebas y documentación; todas finalizadas. |
| Casos de prueba ejecutados     | 19      | Total de pruebas E2E ejecutadas en Espresso. |
| Defectos detectados            | 0       | No se registraron defectos críticos ni menores durante la ejecución. |
| Defectos corregidos            | 0       | No fue necesario aplicar correcciones (se realizaron durante el desarrollo). |
| % de cumplimiento de objetivos | 100%    | Se cumplieron todos los objetivos funcionales, técnicos y de validación establecidos para el sprint. |

### Screenshot de la implementación final del HU01 - Consultar catálogo de álbumes - Corriendo en el emulador de Android Studio

<img width="580" height="977" alt="image" src="https://github.com/user-attachments/assets/229b8ab1-f0f0-40ff-a046-4978eea64671" />

### Screenshot de la implementación final del HU02 - Consultar la información detallada de un álbum - Corriendo en el emulador de Android Studio

<img width="580" height="977" alt="image" src="https://github.com/user-attachments/assets/621fbc52-cfa4-426c-a4f9-30f0852ef08f" /> <img width="580" height="977" alt="image" src="https://github.com/user-attachments/assets/f8c4366c-e72e-41ea-829e-9a1d07bd454e" />

### Adicionalmente se dejaron los accesos para las otras actividades de los futuros sprint linkeados en la barra de navegación

<img width="580" height="977" alt="image" src="https://github.com/user-attachments/assets/bc86434f-f5fc-4c89-8d2c-43ba5de3975d" />

### Screenshot Corriendo en celular Sammsung S24 Ultra

#### HU01 - Consultar catálogo de álbumes
![WhatsApp Image 2025-11-02 at 10 01 05 PM](https://github.com/user-attachments/assets/8010dfab-656b-403a-8e4a-089d5984b972)

#### HU02 - Consultar la información detallada de un álbum 
![WhatsApp Image 2025-11-02 at 10 01 57 PM](https://github.com/user-attachments/assets/2173d291-e640-48df-8d55-561b3cfddf29) ![WhatsApp Image 2025-11-02 at 10 02 20 PM](https://github.com/user-attachments/assets/94252b9e-eb8c-4c8c-93cc-58d79991846d)

#### Espacio para las futuras implementaciones
![WhatsApp Image 2025-11-02 at 10 01 16 PM](https://github.com/user-attachments/assets/7066e53b-0db9-4445-beb9-0f2312e1ab14) ![WhatsApp Image 2025-11-02 at 10 01 28 PM](https://github.com/user-attachments/assets/8789031c-0983-4a27-afae-546948fc343a)

#### Espacio ocupado en el celular
![WhatsApp Image 2025-11-02 at 10 03 11 PM](https://github.com/user-attachments/assets/e40417bd-5852-4157-8a4c-64d067069bab)

**Se destaca que funciona en equipos moviles conectados a internet gracias a que el compañero Harold Bartolo instalo el backend en un servidor con dominio a internet el cual es [Dominio de Harold](https://vynils.khronomarket.com/), así el APK funciona en cualquier dispositivo conectado a internet como cualquier dispositivo en producción.**

---

### Estructura del código generado para el final del Sprint 1:

<img width="435" height="923" alt="image" src="https://github.com/user-attachments/assets/f63ecfd9-d87f-4e14-9239-e8c44543120e" />

### Información del App desde el Emulador

<img width="576" height="758" alt="image" src="https://github.com/user-attachments/assets/2c4fa1d4-07de-4c48-8843-129075591f72" />

Se evidencia que el App Vinilos ocupa 22.77 MB de espacio en disco del celular.

<img width="309" height="680" alt="image" src="https://github.com/user-attachments/assets/bff67f85-2976-4d79-8e99-5470b4260f67" />

La descripción de este peso es:

- App Size: 18.71 MB
- User Data: 53.25 kB
- Cache: 4.00 MB
- Total: 22.77 MB

Por tanto, es una aplicación bastante ligera en cuanto a tamaño en disco.

### Conclusiones del Sprint
- Las funcionalidades de catálogo y detalle de álbumes operan correctamente, cumpliendo los criterios de aceptación definidos.  
- La cobertura de pruebas alcanzó el 100%, garantizando estabilidad y comportamiento esperado en los flujos principales.  
- El uso de Espresso permitió validar eficazmente la navegación, renderización y consistencia visual en dispositivos Android.  
- No se presentaron defectos, lo que refleja una adecuada integración entre el desarrollo, pruebas y documentación técnica.  
- El equipo mantuvo un ritmo estable, completando los 10 sub-issues planificados dentro del tiempo estimado del sprint (2 semanas).  

## Historias de Usuario de la Iteración
| HU   | Descripción                                      | Responsables     |
|------|--------------------------------------------------|------------------|
| HU01 | Consultar catálogo de álbumes                    | Sergio, Juan     |
| HU02 | Consultar la información detallada de un álbum   | Edwin, Harold    |

---

## Reuniones
A continuación, se presentan los links a las reuniones del Sprint 1 (Semana 3 y 4)
- Semana 3:
   - Reunión Lunes: [Video Reunión Lunes Semana 3](https://uniandes-my.sharepoint.com/:v:/r/personal/sf_barreram1_uniandes_edu_co/Documents/4203/Semana%203/Reuni%C3%B3n%20Lunes%20W3%20-%20Moviles.mp4?csf=1&web=1&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=uGwacp)
   - Reunión Viernes: [Video Reunión Viernes Semana 3](https://uniandes-my.sharepoint.com/:v:/g/personal/sf_barreram1_uniandes_edu_co/EUOv3dTpG9hFmuzIDWJQXRoBo4YMVNmcZTGAFFeS_vicBg?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=bJ8nDN)

- Semana 4:
   - Reunión Lunes: [Video Reunión Lunes Semana 4](https://uniandes-my.sharepoint.com/:v:/g/personal/sf_barreram1_uniandes_edu_co/EU9G3QdHTg1Cgy3kXHKbjJYBiM-PJ0PEtBm9qPRxzxgBMQ?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=NeiU5A)
   - Reunión Domingo - Cierre Sprint - Retrospectiva Sprint 1: [Video Reunión Domingo Semana 4](https://uniandes-my.sharepoint.com/:v:/g/personal/sf_barreram1_uniandes_edu_co/EXkU3NslQIRIk2nqhJ2w8CAB_RJfCGlQZFm22KMidAjMgQ?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=he4N7e)

---

## Retrospectiva

### Retrospectiva DAKI - Inception W4

La retrospectiva **DAKI** (Drop, Add, Keep, Improve) es una herramienta que nos permite reflexionar de manera estructurada sobre cómo estamos trabajando y qué podemos hacer para mejorar.  
El objetivo principal es aprender de la experiencia reciente y definir acciones concretas que nos ayuden a ser más eficientes, colaborativos y efectivos como equipo.

<img width="1109" height="1109" alt="image" src="https://github.com/user-attachments/assets/7952aba1-ea3a-4415-b0d5-24b24a314b0a" />

Durante esta actividad, analizaremos nuestro desempeño y clasificaremos nuestras observaciones en cuatro categorías:

- **Drop (Dejar):** cosas que ya no aportan valor y deberíamos abandonar.  
- **Add (Agregar):** ideas, prácticas o herramientas nuevas que vale la pena incorporar.  
- **Keep (Mantener):** aspectos que están funcionando bien y queremos conservar.  
- **Improve (Mejorar):** elementos que podrían optimizarse o perfeccionarse.

Esta retrospectiva busca generar un espacio abierto, participativo y constructivo, donde todas las voces sean escuchadas.  
Más que identificar problemas, el propósito es acordar mejoras reales y sostenibles que impulsen el crecimiento del equipo.

A continuación, se presenta el link de la [Retrospectiva DAKI Sprint 1 - W4](https://miro.com/app/board/uXjVJwhYNQ4=/)

<img width="1510" height="691" alt="image" src="https://github.com/user-attachments/assets/8c293144-986f-4854-a8ca-0c2561f3ee81" />

### Valoración del grupo sobre el desarrollo del Sprint 1

- El equipo demuestra madurez técnica y organizacional, con buena comunicación y cumplimiento.
- Existe autocrítica constructiva orientada a la mejora continua.
- Se evidencia compromiso colectivo y sentido de responsabilidad compartida.
- Nivel de satisfacción general del sprint: Alto (≈ 9/10)
- Áreas prioritarias de mejora para el siguiente sprint: planificación anticipada, eficiencia en revisiones de PR y consolidación de herramientas.

### Conclusiones de la retrospectiva del Sprint 1

- El equipo identificó la necesidad de optimizar la gestión del tiempo y centralizar herramientas para mantener el enfoque.
- Se busca agregar valor estético y técnico al producto, reforzando la experiencia visual y el flujo de trabajo.
- El equipo se valora como colaborativo, responsable y bien coordinado, lo que genera un entorno de trabajo positivo.
- Se apuntará a mejorar la planificación, simplificación de procesos y anticipación de integraciones.