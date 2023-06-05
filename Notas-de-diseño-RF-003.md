En este documento se especifica el endpoint que nuestras aplicaciones cliente (imagine que tenemos aplicaciones web y móvil) utilizarán para cumplir con el requerimiento RF-003:

## API

### **Descripción**

La siguiente es la definición del endpoint que permite crear una Publicación cumpliendo con los criterios de aceptación definidos para el requerimiento RF-003.


<table>
<tr>
<td> Método </td>
<td> POST </td>
</tr>
<tr>
<td> Ruta </td>
<td> <strong>/public/posts</strong> </td>
</tr>
<tr>
<td> Parámetros </td>
<td> N/A </td>
</tr>
<tr>
<td> Encabezados </td>
<td><code>Authorization: Bearer token</code></td>
</tr>
<tr>
<td> Cuerpo </td>
<td>

```json
{
    "plannedStartDate": fecha planeada de salida del origen en formato ISO,
    "plannedEndDate": fecha planeada de llegada en formato ISO,
    "origin": {
       "airportCode": código del aeropuerto de origen,
       "country": nombre del país de origen
    },
    "destiny": {
       "airportCode": código del aeropuerto de origen,
       "country": nombre del país de origen
    },
    "bagCost": costo de envío de maleta en dólares
}
```
</td>
</tr>
</table>

### **Respuestas**

<table>
<tr>
<td> Código </td> <td> Cuerpo </td> <td> Descripción </td>
</tr>
<tr>
<td> 400 </td> <td> N/A </td> <td> En el caso que alguno de los campos no esté presente en la solicitud.</td>
</tr>
<tr>
<td> 401 </td> <td> N/A </td> <td> El token no es válido o está vencido.</td>
</tr>
<tr>
<td> 412 </td>
<td> 

```json
{
    "msg": "Las fechas no son válidas"
}
```
</td> <td> En el caso que la fecha de inicio y fin no sean válidas; fechas en el pasado o no consecutivas. O en caso que la fecha de inicio sea mayor a 30 días de la fecha actual. </td>
</tr>
<tr>
<td> 412 </td>
<td>

```json
{
    "msg": "El usuario ya tiene una publicación para la misma fecha"
}
```
</td>
<td> Si el usuario ya tiene otra publicación para la misma fecha y el mismo trayecto.</td>
</tr>
<tr>
<td> 201 </td>
<td>

```json
{
    "data": {
       "id": id de la publicación,
       "userId": id del usuario que crea la publicación,
       "createdAt": fecha de creación de la publicación en formato ISO,
       "route": {
          "id": id del trayecto,
          "createdAt": fecha de creación del trayecto en formato ISO,
          "expireAt": último día de validez del trayecto en formato ISO.
       }
    },
    "msg": Resumen de la operación *.
}
```
<td> Si la creación de la publicación es exitosa.</td>
</td>
</tr>
</table>

> * El resumen de la operación puede contener aún más detalle de la transacción, por ejemplo: "El valor de la maleta es descartado por qué ya existe un trayecto activo con otro valor".