# Sprint 2 - MISW4203-Moviles-Vinilos

## Integrantes del equipo

| Nº | Nombre y Apellido                     | Código    | Correo                        |
|----|---------------------------------------|-----------|-------------------------------|
| 1  | Edwin Hernán Hurtado Cruz             | 202326341 | eh.hurtado@uniandes.edu.co    |
| 2  | Harold Andrés Bartolo Moscoso         | 202513889 | h.bartolo@uniandes.edu.co     |
| 3  | Sergio Fernando Barrera Molano        | 202517034 | sf.barreram1@uniandes.edu.co  |
| 4  | Juan José Restrepo Bonilla            | 202516633 | jj.restrepob1@uniandes.edu.co |

---

## Tabla de Contenidos

- [Sprint 2 - MISW4203-Moviles-Vinilos](#sprint-2---misw4203-moviles-vinilos)  
  - [Integrantes del equipo](#integrantes-del-equipo)  
  - [Backlog a ejecutar durante el Sprint 2](#backlog-a-ejecutar-durante-el-sprint-2)  
  - [Wireframes](#wireframes)  
  - [HU003 - Consultar el listado de artistas](#hu003---consultar-el-listado-de-artistas)  
  - [HU004 - Consultar la información detallada de un artista](#hu004---consultar-la-información-detallada-de-un-artista)  
  - [HU005 - Consultar listado de coleccionistas](#hu005---consultar-listado-de-coleccionistas)  
  - [Arquitectura](#arquitectura)  
    - [Diagrama de clases](#diagrama-de-clases)  
    - [Diagrama de paquetes](#diagrama-de-paquetes)  
    - [Diagrama de componentes](#diagrama-de-componentes)  
  - [Estrategia de pruebas (EP)](#estrategia-de-pruebas-ep)  
    - [1. Contexto del Proyecto](#1-contexto-del-proyecto)  
    - [2. Objetivos de la Estrategia de Pruebas](#2-objetivos-de-la-estrategia-de-pruebas)  
    - [3. Alcance de las Pruebas](#3-alcance-de-las-pruebas)  
    - [4. TNT – Técnicas, Niveles y Tipos de Pruebas](#4-tnt--técnicas-niveles-y-tipos-de-pruebas)  
    - [5. Distribución del Esfuerzo](#5-distribución-del-esfuerzo)  
    - [6. Recursos Disponibles](#6-recursos-disponibles)  
    - [7. Cronograma de Ejecución – Sprint 2 (2 semanas)](#7-cronograma-de-ejecución--sprint-2-2-semanas)  
    - [8. Productos Esperados](#8-productos-esperados)  
    - [9. Criterios de Aceptación](#9-criterios-de-aceptación)  
    - [10. Control y Monitoreo](#10-control-y-monitoreo)  
    - [11. Riesgos y Mitigación](#11-riesgos-y-mitigación)  
    - [12. Resultados de las Pruebas](#12-resultados-de-las-pruebas)  
  - [Resultados del Sprint](#resultados-del-sprint)  
  - [Historias de Usuario de la Iteración](#historias-de-usuario-de-la-iteración)  
  - [Reuniones](#reuniones)  
  - [Retrospectiva](#retrospectiva)  
    - [Retrospectiva DAKI - Inception W6](#retrospectiva-daki---inception-w6)
    - [Resultados retrospectiva Sprint 2](#resultados-retrospectiva--sprint-2)


---

### Backlog a ejecutar durante el Sprint 2

Durante este segundo sprint se desarrollan las siguientes Historias de Usuario (HU):

| HU | Descripción                                      | Asignados                     | Puntos de Historia |
|----|--------------------------------------------------|-------------------------------|--------------------|
| 03 | Consultar el listado de artistas                 | Sergio Barrera, Juan Restrepo | 5                  |
| 04 | Consultar la información detallada de un artista | Edwin Hurtado                 | 5                  |
| 05 | Consultar listado de coleccionistas              | Harold Bartolo                | 5                  |

<img width="1127" height="1248" alt="image" src="https://github.com/user-attachments/assets/16415a26-e69c-4fe7-a0f6-202f595e8285" />

Link al tablero del repositorio: [Sprint 2](https://github.com/ehhurtadoc-uniandes/MISW4203-Moviles-Vinilos/milestone/2)

### Wireframes

Link a Figma creado: [Figma Navegable Vinilos](https://www.figma.com/design/E2HazRnwXOQlFKPmdF0jKM/Wireframe-Vinilos?node-id=0-1&t=nneC5enkCaYVsMYU-0)

### HU003 - Consultar el listado de artistas 
<img width="398" height="857" alt="image" src="https://github.com/user-attachments/assets/b9f174d3-5ecc-4d64-b45a-84e924c8d3ca" /> 

### HU004 - Consultar la información detallada de un artista 
<img width="395" height="935" alt="image" src="https://github.com/user-attachments/assets/059bf830-a14b-4695-b784-1e8e8eac8e9f" /> 

### HU005 - Consultar listado de coleccionistas 
<img width="397" height="856" alt="image" src="https://github.com/user-attachments/assets/6837ca78-865d-4e58-8131-317ac783c333" /> 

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

Durante este segundo sprint se desarrollan las siguientes Historias de Usuario (HU):

| HU | Descripción                                      | Asignados                     | Puntos de Historia | Descripcion de la HU   |
|----|--------------------------------------------------|-------------------------------|--------------------|------------------------|
| 03 | Consultar el listado de artistas                 | Sergio Barrera, Juan Restrepo | 5                  | Permite al usuario ver el listado de artistas disponibles en una tabla ordenada y clara, mostrando una foto del artista y una breve descripción para facilitar la navegación y selección. La HU asegura también la correcta navegación hacia y desde las diferentes secciones del aplicativo. |
| 04 | Consultar la información detallada de un artista | Edwin Hurtado                 | 5                  | Permite al usuario visualizar toda la información detallada de un artista específico, incluyendo su biografía, premios y álbumes asociados. La HU asegura también la correcta navegación hacia y desde la lista de artistas, así como entre las diferentes secciones del detalle. |
| 05 | Consultar listado de coleccionistas              | Harold Bartolo                | 5                  | Permite al usuario acceder al listado completo de coleccionistas registrados en la aplicación mediante una tabla ordenada y clara, mostrando una breve descripción para facilitar la navegación y selección. La HU asegura también la correcta navegación hacia y desde las diferentes secciones del aplicativo. |

Por tanto, se tendrán un total de 05 Historias de Usuario (HU) para ejecutar las pruebas así:

| HU | Descripción                                      | Asignados                     | Puntos de Historia |
|----|--------------------------------------------------|-------------------------------|--------------------|
| 01 | Consultar catálogo de álbumes                    | Sergio Barrera, Juan Restrepo | 5                  |
| 02 | Consultar la información detallada de un álbum   | Edwin Hurtado, Harold Bartolo | 5                  |
| 03 | Consultar el listado de artistas                 | Sergio Barrera, Juan Restrepo | 5                  |
| 04 | Consultar la información detallada de un artista | Edwin Hurtado                 | 5                  |
| 05 | Consultar listado de coleccionistas              | Harold Bartolo                | 5                  |

---

## 2. Objetivos de la Estrategia de Pruebas

### Objetivo General
Validar y verificar el correcto funcionamiento de las funcionalidades desarrolladas durante el Sprint 1 (HU01 uy HU02) y Sprint 2 (HU03, HU04 y HU05), garantizando que cumplan con los criterios de aceptación, los requisitos funcionales y los estándares de calidad definidos para la aplicación Vinilos Móviles.

### Objetivos Específicos
- Validar que las funcionalidades entregadas en este sprint operen correctamente desde la perspectiva del usuario final (validación funcional) siendo un incremento a las HU previamente desarrolladas en el Sprint 1.
- Verificar que la integración entre componentes y la navegación entre pantallas sea coherente, estable y libre de defectos.
- Comprobar que los datos visualizados (artistas y coleccionistas) correspondan correctamente con las respuestas del backend.
- Ejecutar pruebas E2E automatizadas utilizando Espresso / Kraken para simular interacciones reales del usuario.
- Aplicar herramientas estáticas (LINT) para asegurar la calidad del código fuente, estructura, accesibilidad y cumplimiento de buenas prácticas Android.
- Documentar resultados y trazabilidad entre HU, casos de prueba, defectos y resultados de ejecución.
- Realizar análisis de desempeño mediante actividades de perfilamiento del aplicativo Android en 03 celulares fisicos y 01 virtual.

---

## 3. Alcance de las Pruebas
- Incluye:
  - Validación funcional E2E de las HU01, HU02, HU03, HU04 y HU05.  
  - Ejecución de pruebas automatizadas con Espresso.  
  - Validación de navegación entre vistas, carga de datos y visualización de información. 
  - Validación estática del código fuente con LINT.  
  - Análisis de desempeño para las HU de Spring 1 y Spring 2.

- Excluye:
  - Pruebas unitarias (bajo nivel) o de integración.  
  - Pruebas no funcionales (rendimiento, carga o seguridad).  
  - Validación de APIs externas (Ya se cuenta con el API en Docker de forma Local y/o desplegado en web gracias al apoyo del servidor y dominio de @Harold Bartolo).

---

## 4. TNT – Técnicas, Niveles y Tipos de Pruebas

| Nivel      | Tipo                   | Técnica                      | Objetivo |
|------------|------------------------|------------------------------|----------|
| Sistema    | Funcional / Caja Negra | Pruebas E2E con Espresso     | Validar el comportamiento integral de la app desde la perspectiva del usuario final. |
| Sistema    | Estática               | LINT                         | Verificar el cumplimiento de estándares de código Android y aplicación de buenas prácticas de programación. |
| Aceptación | Funcional / Caja Negra | Escenarios de aceptación E2E | Confirmar que cada HU cumplen los criterios de aceptación del producto. |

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

## 7. Cronograma de Ejecución – Sprint 2 (2 semanas)

| Semana   | Actividades Principales                                                                             |
|----------|-----------------------------------------------------------------------------------------------------|
| Semana 1 | Revisión de resultados del Sprint 2, actualización de la estrategia de pruebas, ejecución de pruebas regresivas E2E y ajuste de scripts existentes.           |
| Semana 2 | Pruebas E2E de nuevas HU, validación de criterios de aceptación, ejecución de LINT y consolidación del informe final.  |

---

## 8. Productos Esperados
- Suite automatizada de pruebas E2E en Espresso ejecutada sobre las HU01, HU02, HU03, HU04 y HU05.
- Reporte de resultados de ejecución (Casos exitosos, fallidos, evidencias (Logs y pantallazos visuales).
- Reporte de hallazgos y defectos encontrados.
- Resultados del análisis LINT del código fuente.
- Documento de cierre del Sprint con resumen de cobertura y calidad del producto (Este Wiki).

---

## 9. Criterios de Aceptación
- Todos los casos E2E definidos se ejecutan exitosamente sin generar errores.  
- No existen defectos críticos pendientes al cierre del sprint.  
- El reporte de LINT no presenta errores de severidad alta.  
- Cada HU cumple los criterios funcionales definidos.

---

## 10. Control y Monitoreo
- Seguimiento mediante repositorio Git y tableros colaborativos (GitHub Projects) en la issue correspondiente.  
- Registro de defectos para trazabilidad en la Issue correspondiente a la HU.  
- Revisión colectiva de resultados y evidencias al cierre de cada sprint.  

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

**HUs Sprint 1**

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

---

**HUs Sprint 2**

#### HU03 – Consultar el listado de artistas

| Nombre de la prueba | Descripción |
|---------------------|-------------|
| `testConsultarListadoArtistas_VerificaQueSeCargueLaLista` | Valida que la lista de artistas se cargue correctamente desde la fuente de datos al iniciar la vista. |
| `testConsultarListadoArtistas_ScrollEnLaLista` | Verifica que el usuario pueda desplazarse por la lista de artistas sin errores ni bloqueos. |
| `testConsultarListadoArtistas_VerificaPullToRefresh` | Comprueba que la acción de “pull to refresh” actualice correctamente el listado de artistas. |
| `testConsultarListadoArtistas_VerificaDatosDelArtista` | Asegura que cada tarjeta o elemento muestre la información esencial del artista (nombre, detalles básicos). |
| `testConsultarListadoArtistas_NavegacionEntreSeccionesDesdeArtistas` | Verifica que el usuario pueda navegar adecuadamente hacia otras secciones desde la vista de artistas. |
| `testConsultarListadoArtistas_VerificaImagenArtista` | Comprueba que cada artista tenga asociada y visible su imagen correspondiente. |
| `testConsultarListadoArtistas_VerificaTituloEnBarraSuperior` | Valida que la barra superior muestre el título correcto de la sección de artistas. |
| `testConsultarListadoArtistas_VerificaLayoutLineal` | Confirma que los artistas se presenten en un layout lineal con el diseño esperado. |
| `testConsultarListadoArtistas_VerificaDescripcionArtista` | Comprueba que la descripción del artista esté presente y visible correctamente. |
| `testConsultarListadoArtistas_VerificaQueTengaAlMenosUnArtista` | Asegura que la lista contenga al menos un artista al cargarse la vista. |
| `testConsultarListadoArtistas_VerificaMenuNavegacionInferior` | Valida que el menú de navegación inferior se muestre y funcione correctamente desde la sección de artistas. |
| `testConsultarListadoArtistas_NavegaASeccionArtistas` | Comprueba que al seleccionar la sección de artistas desde la navegación, se acceda correctamente a esta vista. |
| `testConsultarListadoArtistas_VerificaNombreArtistaNoVacio` | Garantiza que el nombre de cada artista no esté vacío y se visualice adecuadamente. |

---

#### HU04 – Consultar la información detallada de un artista

| Nombre de la prueba | Descripción |
|---------------------|-------------|
| `testConsultarListadoArtistas_VerificaQueSeCargueLaLista` | Valida que la lista de artistas se cargue correctamente desde la fuente de datos al iniciar la vista. |
| `testConsultarListadoArtistas_ScrollEnLaLista` | Verifica que el usuario pueda desplazarse por la lista de artistas sin errores ni bloqueos. |
| `testConsultarListadoArtistas_VerificaPullToRefresh` | Comprueba que la acción de “pull to refresh” actualice correctamente el listado de artistas. |
| `testConsultarListadoArtistas_VerificaDatosDelArtista` | Asegura que cada tarjeta o elemento muestre la información esencial del artista (nombre, detalles básicos). |
| `testConsultarListadoArtistas_NavegacionEntreSeccionesDesdeArtistas` | Verifica que el usuario pueda navegar adecuadamente hacia otras secciones desde la vista de artistas. |
| `testConsultarListadoArtistas_VerificaImagenArtista` | Comprueba que cada artista tenga asociada y visible su imagen correspondiente. |
| `testConsultarListadoArtistas_VerificaTituloEnBarraSuperior` | Valida que la barra superior muestre el título correcto de la sección de artistas. |
| `testConsultarListadoArtistas_VerificaLayoutLineal` | Confirma que los artistas se presenten en un layout lineal con el diseño esperado. |
| `testConsultarListadoArtistas_VerificaDescripcionArtista` | Comprueba que la descripción del artista esté presente y visible correctamente. |
| `testConsultarListadoArtistas_VerificaQueTengaAlMenosUnArtista` | Asegura que la lista contenga al menos un artista al cargarse la vista. |
| `testConsultarListadoArtistas_VerificaMenuNavegacionInferior` | Valida que el menú de navegación inferior se muestre y funcione correctamente desde la sección de artistas. |
| `testConsultarListadoArtistas_NavegaASeccionArtistas` | Comprueba que al seleccionar la sección de artistas desde la navegación, se acceda correctamente a esta vista. |
| `testConsultarListadoArtistas_VerificaNombreArtistaNoVacio` | Garantiza que el nombre de cada artista no esté vacío y se visualice adecuadamente. |

---

#### HU05 – Consultar listado de coleccionistas

| Nombre de la prueba | Descripción |
|---------------------|-------------|
| `testConsultarListadoColeccionistas_NavegaASeccionColeccionistas` | Verifica que se pueda acceder correctamente a la sección de coleccionistas desde la navegación. |
| `testConsultarListadoColeccionistas_VerificaDatosDelColeccionista` | Comprueba que cada tarjeta muestre los datos esenciales del coleccionista. |
| `testConsultarListadoColeccionistas_VerificaTituloEnBarraSuperior` | Valida que la barra superior muestre el título correcto de la sección. |
| `testConsultarListadoColeccionistas_VerificaQueTengaAlMenosUnColeccionista` | Asegura que la lista contenga al menos un coleccionista al cargarse. |
| `testConsultarListadoColeccionistas_VerificaNombreColeccionistaNoVacio` | Comprueba que el nombre del coleccionista no esté vacío y se muestre correctamente. |
| `testConsultarListadoColeccionistas_VerificaLayoutLineal` | Verifica que la lista se presente en un layout lineal como se espera. |
| `testConsultarListadoColeccionistas_ScrollEnLaLista` | Verifica que el usuario pueda desplazarse correctamente a través de la lista. |
| `testConsultarListadoColeccionistas_VerificaQueSeCargueLaLista` | Valida que la lista completa de coleccionistas se cargue correctamente desde la fuente de datos. |
| `testConsultarListadoColeccionistas_VerificaMenuNavegacionInferior` | Comprueba que el menú inferior se visualice y funcione bien dentro de la vista. |
| `testConsultarListadoColeccionistas_VerificaPullToRefresh` | Valida que el gesto de “pull to refresh” actualice correctamente la lista. |
| `testConsultarListadoColeccionistas_NavegacionEntreSeccionesDesdeColeccionistas` | Verifica que pueda navegarse adecuadamente hacia otras secciones desde la vista de coleccionistas. |

### Resumen de Ejecución

| HU   | Total de Pruebas | Exitosas | Fallidas | Observaciones |
|------|------------------|----------|----------|----------------|
| HU01 | 9                | 9        | 0        | Todas las pruebas de catálogo son ejecutadas correctamente; interfaz y navegación verificadas. |
| HU02 | 10               | 10       | 0        | Las pruebas del detalle del álbum se ejecutaron sin errores; validaciones de contenido y navegación exitosas. |
| HU03 | 13               | 13       | 0        | Todas las pruebas de catálogo son ejecutadas correctamente; interfaz y navegación verificadas. |
| HU04 | 14               | 14       | 0        | Las pruebas del detalle del artista se ejecutaron sin errores; validaciones de contenido y navegación exitosas. |
| HU05 | 11               | 11       | 0        | Todas las pruebas de catálogo de coleccionistas son ejecutadas correctamente; interfaz y navegación verificadas. |

### Cobertura de Pruebas

- Total de casos ejecutados: 57 
- Porcentaje de éxito: 100%  
- Defectos críticos detectados: 0  
- Defectos menores: 0  

### Evidencias de la ejecución de la Estrategia de Pruebas y de las Pruebas E2E

**HUs del Sprint 1**

- Capturas de pantalla de ejecución de las pruebas para la HU01 / Logs de consola / resultados de Espresso:
<img width="1176" height="476" alt="image" src="https://github.com/user-attachments/assets/7ce7d6a3-fb14-4eed-8a22-dc86554f9ce0" />

A continuación, se presenta el link para acceder a los resultados de las pruebas de la HU01 [Resultados E2E HU01](https://uniandes-my.sharepoint.com/:u:/g/personal/sf_barreram1_uniandes_edu_co/ET_Uih17u1RKrt8khDKMj_oBcoIRHx_Ntgj5_Qm5EFUcrA?e=IvTD2W)

De la misma forma se generó este video de la ejecución de las pruebas E2E: [Video ejecución E2E HU01](https://uniandes-my.sharepoint.com/:v:/g/personal/sf_barreram1_uniandes_edu_co/EWwTUjncYTBFn4YuZ8RuqTQBXrR5EE0cpjp8C-7OsBDGkw?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=BFp3ri)

- Capturas de pantalla de ejecución de las pruebas para la HU02 / Logs de consola / resultados de Espresso:
<img width="1204" height="476" alt="image" src="https://github.com/user-attachments/assets/6e029326-fca7-44f4-9606-a3164e77c08e" />

A continuación, se presenta el link para acceder a los resultados de las pruebas de la HU02 [Resultados E2E HU02](https://uniandes-my.sharepoint.com/:u:/g/personal/sf_barreram1_uniandes_edu_co/EWBe7wUarvFBlE-FDUzu54sBIjcRXEHUJQOl0HC-MAR2Ww?e=v6whbh)

De la misma forma se generó este video de la ejecución de las pruebas E2E: [Video ejecución E2E HU02](https://uniandes-my.sharepoint.com/:v:/g/personal/sf_barreram1_uniandes_edu_co/EY9utcKD_4RDvMmQoXFOJUEBOODQaAwQR55dX9-oR4ykcA?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=9ssPfH)

**HUs del Sprint 2**

- Capturas de pantalla de ejecución de las pruebas para la HU03/ Logs de consola / resultados de Espresso:
<img width="1227" height="538" alt="image" src="https://github.com/user-attachments/assets/47284740-d967-4198-b2e4-f26b9c5e9c7e" />

A continuación, se presenta el link para acceder a los resultados de las pruebas de la HU03:  
[Resultados E2E HU03](https://uniandes-my.sharepoint.com/:u:/g/personal/sf_barreram1_uniandes_edu_co/IQADkdI67NNrTIwI_5QFUjaSAeFvxOHPiYF0kRtMt_WP33w?e=uTizLr)

De la misma forma se generó el video de la ejecución de las pruebas E2E:  
[Video ejecución E2E HU03](https://uniandes-my.sharepoint.com/:v:/g/personal/sf_barreram1_uniandes_edu_co/IQDl2R1M5ZUJT679HWExalP8ATOdSPVfMqL4V3fgVBYk1iE?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=wUHsn5)

- Capturas de pantalla de ejecución de las pruebas para la HU04 / Logs de consola / resultados de Espresso:
<img width="1172" height="558" alt="image" src="https://github.com/user-attachments/assets/b837a872-7d0e-4bbe-a8e8-6d003003bb04" />

A continuación, se presenta el link para acceder a los resultados de las pruebas de la HU04:  
[Resultados E2E HU04](https://uniandes-my.sharepoint.com/:u:/g/personal/sf_barreram1_uniandes_edu_co/IQDupOaXia8gSYlnWtaxoUkNAXQ_OIVj1_BAJEH-UyDhJtA?e=8g63sR)

De la misma forma se generó el video de la ejecución de las pruebas E2E:  
[Video ejecución E2E HU04](https://uniandes-my.sharepoint.com/:v:/g/personal/sf_barreram1_uniandes_edu_co/IQCuTMVW9RUcTqUM4fcpGP7TARxmoG3GsDiDd0JDFG6Fk_Y?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=mno31v)

- Capturas de pantalla de ejecución de las pruebas para la HU05 / Logs de consola / resultados de Espresso:
<img width="1176" height="535" alt="image" src="https://github.com/user-attachments/assets/397383dc-e2fb-47f1-8f7e-62890bb1e120" />

A continuación, se presenta el link para acceder a los resultados de las pruebas de la HU05:  
[Resultados E2E HU05](https://uniandes-my.sharepoint.com/:u:/g/personal/sf_barreram1_uniandes_edu_co/IQC0mEEu9j77QKya96XgvlHEAWwpKkIkWryTKor66ILQCVU?e=PTpUse)

De la misma forma se generó el video de la ejecución de las pruebas E2E:  
[Video ejecución E2E HU05](https://uniandes-my.sharepoint.com/:v:/g/personal/sf_barreram1_uniandes_edu_co/IQAnkAbT3EXnTbhwjCDFKVxLAeB0HrUbPgKfxX6zRR7MWjo?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=2RXkAB)

----

- Reporte Análisis de Desempeño / Perfilamiento del App

Se realizó el perfilamiento del aplicativo desde Android Studio con el equipo simulado, el cual tiene Medium Phone API 36.1 / Android 16, para el cual obtuvimos los siguientes resultados del análisis de desempeño.

**Ejecución de Live Telemetry**
<img width="1920" height="1032" alt="Screenshot 2025-11-16 195712" src="https://github.com/user-attachments/assets/c4e9a2bb-5302-46ee-a9a8-486e5d3ffbd6" />

<img width="1920" height="1032" alt="Screenshot 2025-11-16 195725" src="https://github.com/user-attachments/assets/eb61b132-01d3-479d-a817-4faa5d585d1c" />

Podemos evidenciar el uso de memoria RAM, la cual en este caso es 163 MB, la realizar cambio entre las distintas actividades (ventanas) del aplicativo podemos observar cambios leves en el consumo del aplicativo.

**Ejecución de Track Memory Consumption**
<img width="1920" height="1032" alt="Screenshot 2025-11-16 201146" src="https://github.com/user-attachments/assets/936c3dc7-f031-43e3-a4e4-4d21b03bfbd0" />

<img width="1920" height="1032" alt="Screenshot 2025-11-16 201321" src="https://github.com/user-attachments/assets/146a184c-8c84-4021-904f-da47ef69f9e4" />

<img width="1920" height="1032" alt="Screenshot 2025-11-16 201527" src="https://github.com/user-attachments/assets/565b2a2a-4fd3-441a-9eac-99c0c49dfd1c" />

<img width="1920" height="1032" alt="Screenshot 2025-11-16 201714" src="https://github.com/user-attachments/assets/e687fe47-ca5a-489a-8023-d50dd1553f8e" />

Podemos observar que el mayor consumo es de variables tipo Int[], por cada actividad se evidencio un incremento aproximado de 50.000 a locaciones, seguido de ArrayList[] con 3.000 a locaciones, con esto en mente, podemos evidenciar que el uso del aplicación no genera un impacto alto en la creación de variables, ya que el incremento en la navegación por las distintas actividades es inferior al 10% del total del uso del app.

<img width="1920" height="1032" alt="Screenshot 2025-11-16 201917" src="https://github.com/user-attachments/assets/64bcbf26-5153-4ee4-8932-750bce4f9646" />

En la imagen anterior podemos evidenciar el incremento en la ubicación de memoria y uso de RAM, en este caso se realizó una prueba manual de navegración por las distintas actividades de la aplicación, podemos observar que el "Thread Main" es quien tiene el mayor consumo, seguido de "main()" y "run()"

**Ejecución de Capture System Activities (System Trace)** 

<img width="1920" height="1032" alt="Screenshot 2025-11-16 202206" src="https://github.com/user-attachments/assets/3c71e978-8037-46a1-a36f-db151fc42922" />

En la imagen anterior podemos observar la ejecución de actividades, donde evidenciamos el mayor delay en los frames de la actividad, con un total de 263ms, realizando el análisis, este fue una petición al back, y posterior la presentación de la información.

**Ejecución de App Inspection - Connection View**
<img width="1920" height="1032" alt="Screenshot 2025-11-16 202337" src="https://github.com/user-attachments/assets/e23a7974-dd15-47e3-acfc-d9c643c112ff" />

<img width="1920" height="1032" alt="Screenshot 2025-11-16 202356" src="https://github.com/user-attachments/assets/b7b59343-c5d0-43e6-9109-bf60d07b76cb" />

<img width="1920" height="1032" alt="Screenshot 2025-11-16 202413" src="https://github.com/user-attachments/assets/14bd9e19-7d22-4396-bbf0-c488348b5ce1" />

<img width="1920" height="1032" alt="Screenshot 2025-11-16 202434" src="https://github.com/user-attachments/assets/d4ad90de-0720-4b5d-aaa4-c9ef2bc66da8" />

En las imágenes anterior podemos observar las peticiones a la red cuando se realiza la navegación por las distintas actividades del aplicativo, cabe resaltar que la aplicación realiza el consumo del backend ubicado en el servidor del compañero Harold Bartolo que se encuentra en línea, lo cual podría impactar en el total de las peticiones (ya que no es una prueba local), lo cual representa una medición en producción, sin embargó, podemos evidenciar que el consumo de red es mínimo (inferior a 4KB/s) y en general las peticiones toman un máximo de 380 ms y en promedio 200ms en ser resueltas.

**Ejecución de Analyze Memory Usage**

<img width="1920" height="1032" alt="Screenshot 2025-11-16 202555" src="https://github.com/user-attachments/assets/7873be81-7ae6-4920-8977-93d1ceb70be1" />

En la imagen anterior podemos realizar la revisión del uso total de memoria RAM, identificando que de forma general lo que más consumo de memoria RAM implica en el aplicativo es las imágenes (Bitmap) las cuales son una estructura de datos que representa una imagen en memoria, compuesta por una matriz de píxeles (pixel map / bitmap), las cuales se presentan al usuario, seguido por los EmojiCompat (a veces lo verás escrito como EmojiCompact por error) la cual es una biblioteca de Android que permite que una aplicación muestre emojis actualizados incluso en dispositivos que no tienen soporte nativo para las versiones más recientes de Unicode.

----

**Perfilamiento mediante 03 celulares físicos**

Para realizar este perfilamiento se realizó la ejecución y debug en los siguientes 03 equipos físicos:

- Samsung S24 Ultra / samsung SM-S9228B / API level: 36.0-ext19
- Xiaomi Redmi Note 13 / Xiaomi 23129RA5FL / API level: 35-ext19
- Xiaomi Redmi Note 8 Pro / Xiaomi Redmi Note 8 Pro / API level: 30

En estos dispositivos se realizó el análisis de desempeño, mediante la navegación manual de forma intensiva por todas las actividades y links, validando las siguientes características de desempeño durante la ejecución:

- Uso de RAM total
- Tiempo de respuesta peticiones red.

A continuación, se presenta los resultados obtenidos con los distintos equipos físicos:

#### Samsung S24 Ultra / samsung SM-S9228B / API level: 36.0-ext19

<img width="1599" height="899" alt="image" src="https://github.com/user-attachments/assets/80abda47-c48a-4e0e-b708-201c1704d639" />

<img width="1920" height="1032" alt="Screenshot 2025-11-17 004040" src="https://github.com/user-attachments/assets/a49f0a12-8df1-44c3-ba4e-80b821ca4c31" />

<img width="1920" height="1032" alt="Screenshot 2025-11-17 004304" src="https://github.com/user-attachments/assets/4d7105cf-82a7-4781-8661-c5a4990b9941" />

#### Xiaomi Redmi Note 13 / Xiaomi 23129RA5FL / API level: 35-ext19

<img width="1280" height="720" alt="image" src="https://github.com/user-attachments/assets/f5ea7241-4ed8-4c4c-a260-186ce1752f93" />

<img width="1920" height="1032" alt="Screenshot 2025-11-17 004926" src="https://github.com/user-attachments/assets/30821dfd-5534-4cdb-a070-5c3900030691" />

<img width="1920" height="1032" alt="Screenshot 2025-11-17 005154" src="https://github.com/user-attachments/assets/e34175a3-ec7b-43cf-9d14-4dcf8d812fc5" />

#### Xiaomi Redmi Note 8 Pro / Xiaomi Redmi Note 8 Pro / API level: 30

<img width="1280" height="720" alt="image" src="https://github.com/user-attachments/assets/a5efc3e4-d616-4198-9f0e-342fe8053315" />

<img width="1920" height="1032" alt="Screenshot 2025-11-17 010708" src="https://github.com/user-attachments/assets/6b21fafe-b84a-4d8a-b4a4-004e9ae8fe6e" />

<img width="1920" height="1032" alt="Screenshot 2025-11-17 010816" src="https://github.com/user-attachments/assets/f26f6a3f-9aad-4689-9ad4-06555898d019" />

A continuación, se presentan los datos obtenidos del perfilamiento de la aplicación en estas variables medidas:

| Celular                  | RAM Usada   | Tiempo de respuesta en red | Observación |
|--------------------------|-------------|----------------------------|-------------|
| Samsung S24 Ultra        | 440 MB      | Min: 191 ms, Max: 661 ms   | Mayor consumo de RAM, mayor fluidez en la navegación del usuario |
| Xiaomi Redmi Note 13     | 415 MB      | No fue posible obtener info | A pesar de tener activado debug no permitió obtener los datos de uso de red |
| Xiaomi Redmi Note 8 Pro  | 250 MB      | Min: 111 ms, Max: 560ms    | Menor consumo de RAM, bastante fluido |

Es posible que el consumo bajo de RAM en el dispositivo Xiaomi Redmi Note 8 Pro se deba a la versión del API level que tiene, dado que esta 05 niveles por detrás de los otros dispositivos.

----

- Reporte de LINT.  

#### Configuración del entorno de LINT
<img width="659" height="373" alt="image" src="https://github.com/user-attachments/assets/56c13ca3-edfe-49ee-a1c8-cd63fbbb31d8" />

#### Resultados de la ejecución:
<img width="906" height="725" alt="image" src="https://github.com/user-attachments/assets/56dc85c9-22e6-4613-9656-d74941cb5b7f" />

**Inspection Results**

Project Default profile  
26 errores
124 warnings
9 weak warnings
254 typos

- Android Lint: Accessibility 2 warnings
- Android Lint: Correctness 26 errors 21 warnings
- Android Lint: Internationalization 29 warnings
- Android Lint: Performance 29 warnings
- Android Lint: Productivity 15 warnings
- Android Lint: Security 1 warning
- JVM languages 4 warnings
- Java 13 warnings
- Kotlin 10 warnings 9 weak warnings
- Proofreading 254 typos

Realizando revisión de los 26 errores detectados se evidencia:
<img width="1828" height="821" alt="image" src="https://github.com/user-attachments/assets/9e026d10-a432-4ac6-880c-9fa821c84d03" />

Todos los errores son por no tener una traducción a lenguaje español en _strings.xml_ de las palabras usadas, por tanto, no son considerados errores críticos que afecten el uso del aplicativo.

Como se puede evidencia NO se evidenciaron errores críticos / graves para la corrección, lo cual demuestra implementación de buenas prácticas en el desarrollo.

---

## Resultados del Sprint

### Archivo APK instalable

En el siguiente link se encuentra la [carpeta contenedora](https://github.com/ehhurtadoc-uniandes/MISW4203-Moviles-Vinilos/tree/main/APKs%20Release) que contiene los APK para cada sprint, el APK para este sprint es [APK_2.0.APK](https://github.com/ehhurtadoc-uniandes/MISW4203-Moviles-Vinilos/blob/main/APKs%20Release/Vinilos_2.0.apk)

### Release del sprint 2

A continuación, se presenta el link al release del Sprint 2 - [Release 2.0](https://github.com/ehhurtadoc-uniandes/MISW4203-Moviles-Vinilos/releases/tag/2.0.0), el cual contiene el código, pruebas, APK y resultados del desarrollo del Sprint 2.

### Resumen del Sprint 2

| Métrica                        | Valor   | Comentario  |
|--------------------------------|---------|-------------|
| HU completadas                 | 3 / 3   | Ambas historias de usuario (HU03, HU04 y HU05) fueron completadas en su totalidad. |
| Sub-issues completadas         | 15 / 15 | Cada HU se dividió en 5 sub-issues: interfaz gráfica, modelo, view model, pruebas y documentación; todas finalizadas. |
| Fixes de errores               | 2 / 2   | Creadas para aplicar el patrón repository correctamente en el app. |
| Casos de prueba ejecutados     | 57      | Total de pruebas E2E ejecutadas en Espresso de las HUs del Sprint 1 y 2 |
| Análisis de Desempeño          | 5 / 5   | Se realizó mediante la perfilación del desempeño del App, usando Live Telemetry, Track Memory Consumption, Capture System Activities (System Trace), App Inspection - Connection View y Analyze Memory Usage |
| Defectos detectados            | 0       | No se registraron defectos críticos ni menores durante la ejecución. |
| Defectos corregidos            | 0       | No fue necesario aplicar correcciones (se realizaron durante el desarrollo). |
| Perfilamiento celulares        | 3/3     | Se realizo perfilamiento en 03 celulares físicos. |
| % de cumplimiento de objetivos | 100%    | Se cumplieron todos los objetivos funcionales, técnicos y de validación establecidos para el sprint. |

#### Implementación final de la HU03 - Consultar el listado de artistas

<img width="414" height="915" alt="Screenshot 2025-11-16 203150" src="https://github.com/user-attachments/assets/f91f35d3-26a4-449d-a528-318222343535" />

#### Implementación final de la HU04 - Consultar la información detallada de un artista

<img width="411" height="915" alt="Screenshot 2025-11-16 203202" src="https://github.com/user-attachments/assets/58af1c2a-d390-439f-9100-62c9400b8f4b" />

<img width="411" height="914" alt="Screenshot 2025-11-16 203219" src="https://github.com/user-attachments/assets/96d70c65-9732-4c97-ba5b-768385125ad0" />

#### Implementación final de la HU05 - Consultar listado de coleccionistas

<img width="413" height="916" alt="Screenshot 2025-11-16 203230" src="https://github.com/user-attachments/assets/23c5b083-39b7-40b5-8402-91f0a82f93ce" />

**Se destaca que funciona en equipos moviles fisicos conectados a internet gracias a que el compañero Harold Bartolo instalo el backend en un servidor con dominio a internet el cual es [Dominio de Harold](https://vynils.khronomarket.com/), así el APK funciona en cualquier dispositivo conectado a internet como cualquier dispositivo en producción.**

---

### Estructura del código generado para el final del Sprint 2:

<img width="435" height="926" alt="image" src="https://github.com/user-attachments/assets/db4a4722-6290-449a-b42e-85ef7174d336" />

### Información del App desde el Emulador

<img width="381" height="851" alt="image" src="https://github.com/user-attachments/assets/3521a7fc-248b-4859-aaa8-a81732aad262" />

Se evidencia que el App Vinilos ocupa 27.90 MB de espacio en disco del celular.

La descripción de este peso es:

- App Size: 14.25 MB
- User Data: 57.34 kB
- Cache: 13.59 MB
- Total: 27.90 MB

Por tanto, es una aplicación bastante ligera en cuanto a tamaño en disco.

### Conclusiones del Sprint 2

- Las funcionalidades establecidas para el sprint 2 se cumplieron mediante el cumpliendo de todos los criterios de aceptación definidos.  
- Se identifico mediante el perfilamiento del aplicativo que el mayor consumo de RAM es generado por las imágenes que se presentan al usuario.
- Se identifico mediante el perfilamiento que el aplicativo tiene un consumo mínimo de red para consultas al backend, y en promedio estas peticiones se responden en 200ms lo cual favorece la navegación fluida al usuario.
- La cobertura de pruebas alcanzó el 100%, garantizando estabilidad y comportamiento esperado en los flujos principales.  
- El uso de Espresso permitió validar eficazmente la navegación, renderización y consistencia visual en dispositivos Android.  
- No se presentaron defectos críticos, lo que refleja una adecuada integración entre el desarrollo, pruebas y documentación técnica.  
- El equipo mantuvo un ritmo estable, completando los 15 sub-issues planificados dentro del tiempo estimado del sprint (2 semanas).  
- El uso de celulares físicos permite validar el funcionamiento y la interfaz del usuario ya con equipos físicos, validando el perfilamiento del dispositivo, identificando posibles excesos de consumo en RAM, demora en peticiones en red, etc.

---

## Historias de Usuario de la Iteración
| HU   | Descripción                                            | Responsables  |
|------|--------------------------------------------------------|---------------|
| HU03 | Consultar el listado de artistas                       | Sergio, Juan  |
| HU04 | Consultar la información detallada de un artista       | Edwin         |
| HU05 | Consultar listado de coleccionistas                    | Harold        |

---

## Reuniones
A continuación, se presentan los links a las reuniones del Sprint 2 (Semana 5 y 6)
- Semana 5:
   - Reunión Martes: [Video Reunión Martes Semana 5](https://uniandes-my.sharepoint.com/:v:/g/personal/sf_barreram1_uniandes_edu_co/EaWuu2Be4BlBuToWyCxwKVwBxcvP9An5NVlQ03Jz8U1gXA?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=UCdbFp)
   - Reunión Domingo: [Video Reunión Domingo Semana 5](https://uniandes-my.sharepoint.com/:v:/g/personal/sf_barreram1_uniandes_edu_co/EUGQTqioS3pJtOy7NtYvIYcBhgUs6UErldoIKlU907M3pA?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=vXrZGb)

- Semana 6:
   - Reunión Lunes: [Video Reunión Lunes Semana 6](https://uniandes-my.sharepoint.com/:v:/g/personal/sf_barreram1_uniandes_edu_co/IQDDkM3NQnI3QYEgPHRQc6IFAaMOeoLg2wGl-NRKUfdcyME?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=OJ9bAw)
   - Reunión Domingo - Cierre Sprint - Retrospectiva Sprint 2: [Video Reunión Domingo Semana 6 - Cierre Sprint 2](https://uniandes-my.sharepoint.com/:v:/g/personal/sf_barreram1_uniandes_edu_co/IQDVy95fZoZeRL4QT5sc7ZwiAUUft4QnHEgUEbAFG4Uyp-I?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=7W4klu)

---

## Retrospectiva

### Retrospectiva DAKI - Inception W6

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

### Resultados retrospectiva Sprint 2

**ESTAMOS EN CONTRUCCIÓN**