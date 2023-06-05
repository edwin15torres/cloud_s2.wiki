En este documento se especifica el endpoint que nuestras aplicaciones cliente (imagine que tenemos aplicaciones web y móvil) utilizarán para cumplir con el requerimiento RF-005:

## API

### **Descripción**

La siguiente es la definición del endpoint que permite consultar una Publicación cumpliendo con los criterios de aceptación definidos para el requerimiento RF-005.

<table>
<tr>
<td> Método </td>
<td> GET </td>
</tr>
<tr>
<td> Ruta </td>
<td> <strong>/public/posts/{id}</strong> </td>
</tr>
<tr>
<td> Parámetros </td>
<td> id: identificador de la publicación a consultar </td>
</tr>
<tr>
<td> Encabezados </td>
<td><code>Authorization: Bearer token</code></td>
</tr>
<tr>
<td> Cuerpo </td><td>N/A</td>
</tr>
</table>

### **Respuestas**

<table>
<tr>
<td> Código </td> <td> Cuerpo </td> <td> Descripción </td>
</tr>
<tr>
<td> 401 </td> <td> N/A </td> <td> El token no es válido o está vencido.</td>
</tr>
<tr>
<td> 404 </td> <td> N/A </td> <td> La publicación no existe.</td>
</tr>
<tr>
<td> 403 </td> <td> N/A </td> <td> El usuario no tiene permiso para ver el contenido de esta publicación.</td>
</tr>
<tr>
</tr>
<tr>
<td> 200 </td>
<td>

```json
{
    "data": {
        "id": identificador de la publicación,
        "route": {
            "id": identificador del trayecto,
            "origin": {
                "airportCode": código del aeropuerto de origen,
                "country": nombre del país de origen
            },
            "destiny": {
                "airportCode": código del aeropuerto de destino,
                "country": nombre del país de destino
            },
            "bagCost": costo de envío de maleta
        },
        "plannedStartDate": fecha en que se planea el inicio del viaje en formato ISO,
        "plannedEndDate": fecha en que se planea la finalización del viaje en formato ISO,
        "createdAt": fecha de creación de la publicación en formato ISO,
        "offers": [
            {
                "id": identificador de la oferta,
                "userId": identificador del usuario que hizo la oferta,
                "description": descripción del paquete a llevar,
                "size": LARGE ó MEDIUM ó SMALL,
                "fragile": booleano que indica si es un paquete delicado o no,
                "offer": valor en dólares de la oferta para llevar el paquete,
                "score": utilidad que deja llevar este paquete en la maleta,
                "createdAt": fecha de creación de la publicación en formato ISO
            }
        ]
    }
}
```
<td> Objeto con todos los datos de una publicación.</td>
</td>
</tr>
</table>
