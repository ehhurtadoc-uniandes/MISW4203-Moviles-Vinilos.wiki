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

| HU | Descripción                                      | Asignados                     | Puntos de Historia |
|----|--------------------------------------------------|-------------------------------|--------------------|
| 03 | Consultar el listado de artistas                 | Sergio Barrera, Juan Restrepo | 5                  |
| 04 | Consultar la información detallada de un artista | Edwin Hurtado                 | 5                  |
| 05 | Consultar listado de coleccionistas              | Harold Bartolo                | 5                  |

---

## 2. Objetivos de la Estrategia de Pruebas

### Objetivo General
Validar y verificar el correcto funcionamiento de las funcionalidades desarrolladas durante el Sprint 2 (HU03, HU04 y HU05), garantizando que cumplan con los criterios de aceptación, los requisitos funcionales y los estándares de calidad definidos para la aplicación Vinilos Móviles.

### Objetivos Específicos
- Validar que las funcionalidades entregadas en este sprint operen correctamente desde la perspectiva del usuario final (validación funcional).
- Verificar que la integración entre componentes y la navegación entre pantallas sea coherente, estable y libre de defectos.
- Comprobar que los datos visualizados (artistas y coleccionistas) correspondan correctamente con las respuestas del backend.
- Ejecutar pruebas E2E automatizadas utilizando Espresso / Kraken para simular interacciones reales del usuario.
- Aplicar herramientas estáticas (LINT) para asegurar la calidad del código fuente, estructura, accesibilidad y cumplimiento de buenas prácticas Android.
- Documentar resultados y trazabilidad entre HU, casos de prueba, defectos y resultados de ejecución. 

---

## 3. Alcance de las Pruebas
- Incluye:
  - Validación funcional E2E de las HU03, HU04 y HU05.  
  - Ejecución de pruebas automatizadas con Espresso.  
  - Validación de navegación entre vistas, carga de datos y visualización de información. 
  - Validación estática del código fuente con LINT.  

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
- Suite automatizada de pruebas E2E en Espresso ejecutada sobre las HU03, HU04 y HU05.  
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

**ESTAMOS EN CONTRUCCIÓN**

### Resumen de Ejecución

**ESTAMOS EN CONTRUCCIÓN**

### Cobertura de Pruebas

**ESTAMOS EN CONTRUCCIÓN**

### Evidencias de la ejecución de la Estrategia de Pruebas y de las Pruebas E2E

**ESTAMOS EN CONTRUCCIÓN**

---

## Resultados del Sprint

### Archivo APK instalable

En el siguiente link se encuentra la [carpeta contenedora](https://github.com/ehhurtadoc-uniandes/MISW4203-Moviles-Vinilos/tree/main/APKs%20Release) que contiene los APK para cada sprint, el APK para este sprint es **ESTAMOS EN CONSTRUCCIÓN**

### Release del sprint 2

A continuación, se presenta el link al release del Sprint 2 - [Release 2.0](https://github.com/ehhurtadoc-uniandes/MISW4203-Moviles-Vinilos/releases/tag/2.0.0), el cual contiene el código, pruebas, APK y resultados del desarrollo del Sprint 2.

### Resumen del Sprint 2

**ESTAMOS EN CONTRUCCIÓN**

### Conclusiones del Sprint

**ESTAMOS EN CONTRUCCIÓN**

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
   - Reunión Lunes:
   - Reunión Domingo - Cierre Sprint - Retrospectiva Sprint 2: 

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