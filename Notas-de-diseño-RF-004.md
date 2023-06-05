En este documento se especifica el endpoint que nuestras aplicaciones cliente (imagine que tenemos aplicaciones web y móvil) utilizarán para cumplir con el requerimiento RF-004:

## API

### **Descripción**

La siguiente es la definición del endpoint que permite crear una Oferta cumpliendo con los criterios de aceptación definidos para el requerimiento RF-004.

<table>
<tr>
<td> Método </td>
<td> POST </td>
</tr>
<tr>
<td> Ruta </td>
<td> <strong>/public/posts/{id}/offers</strong></td>
</tr>
<tr>
<td> Parámetros </td>
<td> id: identificador de la publicación a la que se quiere asociar la oferta.</td>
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
    "description": descripción del paquete a llevar,
    "size": LARGE ó MEDIUM ó SMALL,
    "fragile" : booleano que indica si es un paquete delicado o no,
    "offer": valor en dólares de la oferta para llevar el paquete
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
<td> 404 </td> <td> N/A </td> <td> La publicación a la que se quiere asociar la oferta no existe.</td>
</tr>
<tr>
<td> 412 </td> <td> N/A </td> <td> La publicación es del mismo usuario y no se puede ofertar por ella.</td>
</tr>
<tr>
</tr>
<tr>
<td> 201 </td>
<td>

```json
{
    "data": {
       "id": id de la oferta,
       "userId": id del usuario dueño de la oferta,
       "createdAt": fecha de creación de la oferta,
       "postId": id de la publicación
    },
    "msg": Resumen de la operación *.
}
```
<td> Si la creación de la oferta es exitosa. La utilidad de la oferta queda almacenada en la base de datos del servicio de utilidad.</td>
</td>
</tr>
</table>
