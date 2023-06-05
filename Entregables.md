Con la información del enunciado usted junto a su equipo deben completar los siguientes entregables:

## Entregable 1 - Diseño

Haciendo uso de la información de las historias de usuario y la descripción de los servicios ya implementados en la plataforma, el equipo de trabajo debe construir un documento de arquitectura donde se describen los microservicios y decisiones de diseño que solucionan los tres requerimientos.

> **Importante**: por ningún motivo los microservicios implementados en la primera entrega deben modificarse. Su solución será probada reemplazando cada uno de los microservicios ya implementados por ustedes, con otros que cumplen la misma funcionalidad.

Tenga en cuenta los siguientes lineamientos para el diseño de su solución.

* La solución debe contemplar que el usuario final, solo conocerá **UN punto de acceso al sistema y por lo tanto hará UNA sola petición web por cada requerimiento, y no una secuencia**. El sistema recibirá cada solicitud y se encargará de que todos los componentes trabajen juntos para completar cada objetivo.
* La solución debe contemplar una alta demanda de usuarios, que se incrementará con el tiempo.
* La solución debe contemplar que solo usuarios autenticados y autorizados pueden hacer uso de estos nuevos servicios.
* La solución debe contemplar todo lo que se encuentra implementado. No se deben duplicar funcionalidades.
* Se debe contemplar que cuando no se cumple una condición del sistema, la transacción debe hacer rollback y el sistema debe quedar consistente.

### Modelo de componentes

Implementar un diagrama de componentes de la vista funcional en el que se describen los componentes necesarios (tanto nuevos como anteriormente implementados) para cumplir con los requerimientos. El diagrama debe contener convenciones.

Junto con el modelo usted debe:

1. Documentar cada componente **NUEVO** con la siguiente información:

|||
-- | --
**Componente** | Nombre del componente
**Código/Id del componente** | Debe aparecer en el diagrama
**Tipo** | Tipo de componente: base de datos, servicio, almacenamiento, etc
**Responsabilidad** | Responsabilidad del componente dentro del sistema/aplicación
**Consideraciones de diseño** | Tradeoffs, impacto en el sistema actual, puntos de dolor, etc.
**Integración** | Con cuales componentes se comunica, protocolos, verbos, tipo de comunicación

2. Documentar los patrones con los que resolverá cada requerimiento:

|||
-- | --
**Requerimiento** | Nombre del requerimiento
**Patrón utilizado** | Nombre del patrón utilizado
**Justificación** | Justificación de por qué este patrón puede ser utilizado y para qué se debe usar
**AC favorecidos** | Lista de atributos de calidad que se favorecen al utilizar este patrón en este contexto.
**AC desfavorecidos** | Lista de atributos de calidad que se desfavorecen al utilizar este patrón en este contexto.
**Componentes involucrados** | Lista de los componentes involucrados del modelo para resolver el requerimiento (nombre, código)

2.1. Descripción del proceso paso a paso para cumplir con el requerimiento. Este debe tener en cuenta flujos de excepción y manejo de errores. Puede hacer uso del modelo que considere, le recomendamos hacer uso de uno de secuencia.

Nota: Sea conciso y práctico con su documentación.

### Formato de Entrega:

Un documento PDF con el nombre **diseno_patrones.pdf**, que contenga los puntos antes mencionados en el siguiente orden:

* Modelo de componentes.
* Descripción de nuevos componentes.
* Documentación patrón solución requerimiento 1.
* Explicación del proceso paso a paso de la solución requerimiento 1.
* Documentación patrón solución requerimiento 2.
* Explicación del proceso paso a paso de la solución requerimiento 2.
* Documentación patrón solución requerimiento 3.
* Explicación del proceso paso a paso de la solución requerimiento 3.

## Entregable 2 - Código y despliegue

Basado en el diseño del entregable anterior, debe realizar una implementación funcional de los componentes incluidos en el diseño. Para la implementación de los componentes tenga en cuenta los siguientes lineamientos:

1. Este proyecto se trabajará única y exclusivamente en los repositorios brindados por la dirección del curso. Si no ha sido agregado, favor comuníquese con el tutor por medio de slack.
2. Utilice un nuevo repositorio de GitHub para almacenar el código fuente de todos los componentes, no utilice el de la primera entrega, se le brindará un segundo repositorio. Todo el código debe quedar sobre la rama master, no se calificará en otras ramas.
3. Cada componente será un microservicio y tendrá una base de datos independiente si la requiere. La base de datos debe estar en un proveedor de nube, revise los tutoriales para comprender cómo configurarlo en el caso que trabaje con postgres.
4. Cada microservicio puede ser construido en python, nodejs o java. Valide con su tutor la tecnología que desea usar en el caso que no use la recomendada por el curso (flask).
5. Continue con la misma estructura de carpetas que veníamos trabajando en la entrega anterior.
6. Cada componente está formado por el código fuente, sus pruebas unitarias, un archivo README.md con la descripción del componente y el archivo Dockerfile.
- El código debe contar con pruebas unitarias que cubran al menos 80% del código de cada microservicio. La ejecución de las pruebas se validará únicamente sobre su ejecución en el pipeline.
7. Debe haber un archivo README.md en la raíz que indique la estructura de las carpetas y cómo hacer el despliegue.
8. En la raíz del proyecto se deben encontrar una carpeta con el nombre deployment. Dentro de la carpeta se deben encontrar tres archivos de despliegue de Kubernetes:
  - **k8s-base-layer-deployment.yaml** que despliega los microservicios de la entrega 1.
  - **k8s-new-services-deployment.yaml** que despliega los componentes que cubren los requerimientos de la entrega 2.
  - **k8s-ingress-deloyment.yaml** que despliega el ingress para todos los microservicios.
9. En la raíz del proyecto se debe encontrar un archivo yaml con el nombre config.yaml con la siguiente estructura. (Este archivo es necesario para las pruebas por parte del equipo calificador y su entrega es obligatoria).
```
team: <nombre del equipo>
board: <link al dashboard de tareas del equipo>
url: <url del ingress de la aplicación>
user-management:
  folder: <nombre de la carpeta>
  authors:
    - <usuario uniandes>
post-management:
  folder: <nombre de la carpeta>
  authors:
    - <usuario uniandes>
offer-management:
  folder: <nombre de la carpeta>
  authors:
    - <usuario uniandes>
route-management:
  folder: <nombre de la carpeta>
  authors:
    - <usuario uniandes>
... otros componentes
```
10. En la raíz del proyecto se debe encontrar un archivo de colección de postman <collection-api.json> con el que se prueban todos los endpoints en el ingress: tanto los nuevos como los entregados en la entrega 1.
11. En la raiz del proyecto se debe encontrar la configuración del pipeline de github, el cual ejecuta las pruebas y valida un mínimo de cubrimiento del 80% por componente.
   - [Código de ejemplo de configuración de pipeline de github](https://github.com/MISW-4301-Desarrollo-Apps-en-la-Nube/entrega-1-proyecto-202311)
   - [Resultado de la ejecución de las pruebas donde se valida el 80% de la cobertura de código](https://github.com/MISW-4301-Desarrollo-Apps-en-la-Nube/entrega-1-proyecto-202311/actions/runs/3977139009/jobs/6818039021)
12. El repositorio cuenta con el release "Entrega 2" sobre la rama master. La calificación será única y exclusivamente sobre este release.
13. En el ingress deben estar publicados tanto los endpoints que responden a los requerimientos del enunciado, como los endpoints de los servicios de la entrega 1. Se validarán que TODOS los endpoints estén presentes, sin excepción.
```
../posts/*
../offers/*
../routes/*
../users/*
../public/posts
../public/posts/{id}
../public/posts/{id}/offers
```
> Importante: para la calificación se evaluará el despliegue del proyecto sobre otro ambiente y sé comparará con el que esté en ejecución por parte del equipo (campo url del config.yaml). Por lo tanto, si no es posible alcanzar su endpoint no será posible efectuar la calificación, esto implica que debe dejar encendido su ambiente con todos sus componentes durante el periodo de calificación. A los equipos se les comunicará cuando ya pueden dar de baja a sus componentes.

### Formato de Entrega:

Link del release Entrega 2 del repositorio.

## Entregable 3 - Showcase

Se debe entregar un video donde se presente al equipo que trabajó en la entrega, una descripción del repositorio y un demo de cómo funciona la aplicación en conjunto con la ejecución de pruebas con postman. La duración del video debe estar entre cinco y diez minutos.

### Formato de Entrega:

Un solo archivo mp4 con el nombre sustentacion.mp4 donde describa los puntos antes mencionados. En caso de encontrarse más archivos, se tomará únicamente el que cumpla con el nombre como la entrega.