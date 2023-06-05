## Criterios de evaluación del diseño

Los siguientes criterios se tendrán en cuenta en el proceso de evaluación y validación del diseño:

* Completitud funcional: Se evaluará que estén todos los diseños y documentación solicitada, y que los componentes sean suficientes para cada uno de los requerimientos de negocio presentados en el enunciado.
* Justificación: Se evaluará que cada decisión de diseño relacionada con los patrones y temas vistos en la semana esté presente y sea correcta.
* Efectividad: Se evaluará que el diseño presentado resuelva las necesidades funcionales planteadas por negocio teniendo en cuenta factores como la cohesión y el aislamiento.

## Criterios de evaluación del código

* Completitud de entregables: todos los archivos se encuentran en el release de la entrega. La evaluación se realizará sobre el release.
* Completitud y exactitud respecto al diseño: Se verificará que la solución entregada contenga la implementación de las decisiones de diseño planteadas en el enunciado. Y que se cumpla con el diseño de API definido. Se evaluará la cohesión y que un microservicio no gestione información que es gestionada por otros microservicio (esto en el caso de componentes con bases de datos).
* Solución del problema: Se verificará la correspondencia entre la solución entregada y el problema planteado en el enunciado. El código fuente entregado debe exponer los endpoints y ejecutar lógica de negocio que da soporte al API diseñado.
  - Se probará que cada componente funcione de manera independiente y todos en su totalidad.
* Calidad de código: Se evaluará que el código tenga pruebas unitarias con un porcentaje de cubrimiento de mínimo el 80% en cada microservicio.
* Automatización: El repositorio cuenta con un pipeline que valida el porcentaje de pruebas siempre que se mezcla el código con la rama "main". El resultado de la última ejecución es exitoso.

## Criterios de evaluación del video

* Completitud: el video presenta un demo donde se demuestra el funcionamiento de la aplicación.
* Cumplimiento con restricciones: el video cumple con la duración esperada y la calidad permite observar el demo.

> **IMPORTANTE**
> Posterior al envío de los trabajos por parte de los estudiantes, cada tutor podrá seleccionar al azar a uno o dos grupos para realizar una sustentación síncrona en la que deberán exponer su solución y cada uno de los entregables descritos; la nota será calculada de esa presentación. Esa sustentación sucederá en los siguientes tres días hábiles a la fecha de entrega.

## Estrategia recomendada

En esta sección se indica cuál es la estrategia recomendada que usted debería seguir semana a semana para cumplir con el entregable. Esta solo es una recomendación, es decisión de su equipo las tareas a desarrollar semana a semana.

### ¿Qué debería hacer la semana 4?
* Revisión del enunciado de la entrega 2.
* Planeación de las actividades y división de responsabilidades. Haga uso del tablero Kanban de su repositorio para planear y gestionar su trabajo.
* Configurar el nuevo repositorio con la estructura esperada y el pipeline de CI.
* Configuración de cuentas de GCP.
* Configuración de bases de datos para los microservicios. Recomendamos hacer uso de una sola con múltiples tablas desacopladas. Esto con el fin de disminuir costos.
* Configuración de Kubernetes para desplegar los microservicios de la entrega 1.
* Iniciar el diseño de la solución.

### ¿Qué debería hacer la semana 5?
* Completar el diseño de la solución para los requerimientos solicitados.
* Implementar nuevos microservicios para cumplir con la solución esperada, incluyendo pruebas.
* Configurar despliegue de nuevos microservicios.
* Configurar el ingress.

### ¿Qué debería hacer la semana 6?
* Finalizar el despliegue de los nuevos microservicios.
* Construir las pruebas de postman.
* Completar la documentación, archivos de configuración y demás entregables.
* Hacer el video.