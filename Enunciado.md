La fecha límite de esta entrega es el domingo 5 de marzo 11:59 PM GMT - 5. Siga las instrucciones a continuación para crear los entregables que serán calificados en el proceso de evaluación.

## Objetivo

- Evaluar el conocimiento de los estudiantes para implementar y desplegar una aplicación de microservicios haciendo uso de un orquestador de contenedores, siguiendo buenas prácticas de desarrollo y calidad de código.

## Prerrequisitos

Para cumplir con las actividades del proyecto es necesario que cuente con ciertas y tecnologías y accesos.

* [Postman](https://www.postman.com/)
* [Git](https://git-scm.com/). No olvide configurar su usuario de git para que las entregas estén marcadas con este.
* Docker
* Cuenta GCP con el bono asignado para el curso. Recuerde configurar las alertas para evitar cobros adicionales.
* Gcloud y Kubectl instalado en su máquina, para ello debió haber completado los tutoriales de Kubernetes de la semana 3.
* Un registro de contenedores para el proyecto.

**Nota**: les recomendamos definir una estrategia de ambientes con su equipo. De esa forma pueden aprovechar mejor los cupones.

## Trabajo a realizar

El equipo fundador se ha reunido con el equipo de ingeniería para ultimar detalles sobre los siguientes pasos en la construcción de nuestra plataforma. En esta reunión se ha llegado a la conclusión de trabajar en algunos requerimientos de suma importancia y de baja complejidad, adecuadas para este ciclo del desarrollo. Los requerimientos son:

### Descripción de los requerimientos

A continuación encontrará las historias que deben ser completadas en esta entrega, con los criterios de aceptación de cada una de ellas.
|||
| :---   | :---- |
| Código | RF-003 |
| Historia | Como usuario deseo crear publicaciones para que otros usuarios puedan ofertar por ellas. |
|Criterios de aceptación |- El usuario brinda los datos de la publicación y el trayecto que hará.<br>- Se valida si el trayecto ya existe o no, sino existe se crea con los valores indicados y se usa ese para la creación de la publicación. Si existe, se debe verificar si está activo o no: sino esta activo se crea con los valores indicados y se usa para la publicación, si está activo se usa el activo y se descartan los datos brindados.<br>- La publicación queda asociada al usuario de la sesión. <br>- La plataforma solo permite crear publicaciones cuando la fecha de inicio de viaje se encuentra entre la fecha actual y máximo 30 días en el futuro. <br>- Si el usuario ya tiene otra publicación para la misma fecha y el mismo trayecto se rechaza la creación.<br>- Solo un usuario autenticado puede realizar esta operación.<br>- En cualquier caso de error la información al finalizar debe ser consistente.|

|||
| :---   | :---- |
| Código | RF-004 |
| Historia | Como usuario deseo ofertar sobre alguna publicación de otro usuario para poder contratar un servicio. |
|Criterios de aceptación |- El usuario brinda la información de la oferta que desea hacer y el identificador de la publicación a la que se realiza.<br>- Se valida que la publicación existe, solo se puede crear una oferta en una publicación existente.<br>- La oferta queda asociada al usuario de la sesión.<br>- El usuario no debe poder ofertar en sus publicaciones.<br>- Se calcula y se almacena la utilidad (score) de la oferta.<br>- Solo un usuario autenticado puede realizar esta operación.<br>- En cualquier caso de error la información al finalizar debe ser consistente.|

|||
| :---   | :---- |
| Código | RF-005 |
| Historia | Como usuario deseo consultar una de mis publicaciones con todas las ofertas que han realizado otros usuarios, para elegir la mejor. |
|Criterios de aceptación |- El usuario brinda el identificador de la publicación que desea consultar y retorna la información de la publicación, sus ofertas, y el trayecto asociado.<br>- Las ofertas se encuentran ordenadas de forma descendente por la utilidad que brindan.<br>- El valor de la utilidad se encuentra en la respuesta junto con el detalle de cada oferta.<br>- Si el usuario no es el dueño de la publicación se debe presentar un error. Solo el propietario debe ver la información de sus propias publicaciones. |

### Su objetivo como equipo

El objetivo de su equipo en esta entrega es documentar, diseñar, implementar y desplegar los componentes necesarios para cumplir con estos requerimientos mencionados anteriormente. Cabe resaltar que **debe hacer uso del conjunto de microservicios ya implementados y los patrones de diseño vistos durante estas semanas.**

Cómo puede observar en los requerimientos tenemos una nueva entidad en nuestro sistema, la entidad Utilidad (Score). Por lo tanto, es necesario construir cómo parte de la solución un nuevo microservicio para gestionar la información de esta entidad. El diseño del API y los datos a almacenar en la base de datos, son decisión de su equipo.

Nota: El concepto de utilidad y cómo se calcula lo puede encontrar en la página Home.
 
### Restricciones para el desarrollo

- Todos los microservicios construidos en la entrega 1 se deben utilizar.
- Ninguno de los microservicios construidos en la entrega 1 se puede modificar en su naturaleza: No se puede modificar la entidad y campos con los que trabajan, y tampoco se pueden agregar nuevas llamadas (acoplamientos) a otros microservicios. Lo único que se puede agregar son nuevas acciones tipo DELETE para eliminar registros si lo consideran necesario.
- Cada requerimiento debe cumplir con un diseño de API ya definido. El cual puede encontrar relacionado en la siguiente tabla:

|Requerimiento|Link|
| :---   | :---- |
| RF-003 |[Link](https://github.com/MISW-4301-Desarrollo-Apps-en-la-Nube/entrega-2-proyecto-202311/wiki/Notas-de-dise%C3%B1o-RF-003)|
| RF-004 |[Link](https://github.com/MISW-4301-Desarrollo-Apps-en-la-Nube/entrega-2-proyecto-202311/wiki/Notas-de-dise%C3%B1o-RF-004)|
| RF-005 |[Link](https://github.com/MISW-4301-Desarrollo-Apps-en-la-Nube/entrega-2-proyecto-202311/wiki/Notas-de-dise%C3%B1o-RF-005)|

Los entregables esperados los encontrará detallados en la página Entregables.