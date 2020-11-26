## Modelo de entidad-relación

https://app.lucidchart.com/invitations/accept/a794ac02-fc8d-4ba9-a89a-ddf8bf929deb
https://app.lucidchart.com/invitations/accept/328e62f8-2727-4195-9ff1-ed39a977b16b

## Modelo Lógico
![](https://github.com/MayraPosada1401/equipo4_JL_PPI2020/blob/master/imagenes(cuadrantes)/modelologico.PNG)

## Inventario de servicios backend

### Comprador 
<table>
      <caption>Nombre: Iniciar sesión Comprador</caption>
      <caption>Objetivo: El usuario ingresa usuario y contraseña para poder autenticarse y acceder a las funcionalidades de la aplicación</caption>

  <tr>
    <th>Método</th>
    <th>Url</th>
    <th>Parámetros</th>
    <th>Datos</th>
  </tr>      

  <tr>
    <td>POST</td>
    <td>/logincomprador</td>
    <td>{
     "usuario" : string,
     "contraseña" : string}
    </td>
    <td>{
     "auth": boolean,
     "status": string,
     "token": string}
     </td>
  </tr>
</table>

<table>
      <caption>Nombre: Registro nuevo Comprador</caption>
      <caption>Objetivo: El usuario si es nuevo puede registrarse y llenar los campos para estar en la página y tener mayor accesibilidad </caption>

  <tr>
    <th>Método</th>
    <th>Url</th>
    <th>Parámetros</th>
    <th>Datos</th>
  </tr>      

  <tr>
    <td>POST</td>
    <td>/registrocomprador</td>
    <td>{ 
    “nombre-apellido”:string;       
    “teléfono”: int,
    “correo”: string,
    “municipio de compra”: string,
    “rol agrario”: string,
    “durante cuánto tiempo ha sido comprador”: date;
    “frecuencia de compra”: string,
    “productos de mayor atención”: string,
    “usuario”: string,
    “contraseña”: string}
    </td>
    <td>{
     "auth": boolean,
     "status": string,
     "token": string}
     </td>
  </tr>
</table>

<table>
      <caption>Nombre: Actualizar Datos Comprador</caption>
      <caption>Objetivo: El usuario tiene la posibilidad de actualizar sus datos, para un mayor informe y registro de seguimiento</caption>

  <tr>
    <th>Método</th>
    <th>Url</th>
    <th>Parámetros</th>
    <th>Datos</th>
  </tr>      

  <tr>
    <td>PUT</td>
    <td>/actualizacióncomprador</td>
    <td>{ 
    “nombre-apellido”:string;       
    “teléfono”: int,
    “correo”: string,
    “municipio de compra”: string,
    “rol agrario”: string,
    “durante cuánto tiempo ha sido comprador”: date;
    “frecuencia de compra”: string,
    “productos de mayor atención”: string,}
    </td>
    <td>{
     "auth": boolean,
     "status": string,
     "token": string}
     </td>
  </tr>
</table>

<table>
      <caption>Nombre: Datos de Compra </caption>
      <caption>Objetivo: El comprador debe de llenar un formulario para que el producto que desea se le sea enviado correctamente y efectuar la compra 
      efectivamente</caption>

  <tr>
    <th>Método</th>
    <th>Url</th>
    <th>Parámetros</th>
    <th>Datos</th>
  </tr>      

  <tr>
    <td>POST</td>
    <td>/datoscompra</td>
    <td>{ 
    “dirección”:string, 
    “identidad”: int,
    "Contacto:”string”}
    </td>
    <td>{
     "auth": boolean,
     "status": string,
     "token": string}
     </td>
  </tr>
</table>

### Capacitador

<table>
      <caption>Nombre: Iniciar sesión Capacitador</caption>
      <caption>Objetivo: El usuario ingresa usuario y contraseña para poder autenticarse y acceder a las funcionalidades de la aplicación</caption>

  <tr>
    <th>Método</th>
    <th>Url</th>
    <th>Parámetros</th>
    <th>Datos</th>
  </tr>      

  <tr>
    <td>POST</td>
    <td>/logincapacitador</td>
    <td>{
     "usuario" : string,
     "contraseña" : string}
    </td>
    <td>{
     "auth": boolean,
     "status": string,
     "token": string}
     </td>
  </tr>
</table>

<table>
      <caption>Nombre: Registro nuevo Capacitador</caption>
      <caption>Objetivo: El usuario si es nuevo puede registrarse y llenar los campos para estar en la pagina y tener mayor accesibilidad </caption>

  <tr>
    <th>Método</th>
    <th>Url</th>
    <th>Parámetros</th>
    <th>Datos</th>
  </tr>      

  <tr>
    <td>POST</td>
    <td>/registrocapacitador</td>
    <td>{
     “nombre-apellido”:string;       
     “teléfono”: int,
     “correo”: string,
     “municipio de enseñanza”: string,
     “rol agrario”: string,
     “durante cuánto tiempo ha enseñado”: date;
     “frecuencia de enseñanza”: string,
     “contenidos de enseñanza”;
     “usuario”: string,
     “contraseña”: string
}
    </td>
    <td>{
     "auth": boolean,
     "status": string,
     "token": string}
     </td>
  </tr>
</table>

<table>
      <caption>Nombre: Actualizar Datos Capacitador</caption>
      <caption>Objetivo: El usuario tiene la posibilidad de actualizar sus datos, para un mayor informe y registro de seguimiento</caption>

  <tr>
    <th>Método</th>
    <th>Url</th>
    <th>Parámetros</th>
    <th>Datos</th>
  </tr>      

  <tr>
    <td>PUT</td>
    <td>/actualizacióncapacitador</td>
    <td>{ 
    “nombre-apellido”:string;       
    “teléfono”: int,
    “correo”: string,
    “municipio de enseñanza”: string,
    “rol agrario”: string,
    “durante cuánto tiempo ha enseñado”: date;
    “frecuencia de enseñanza”: string,
    “contenidos de enseñanza”;
}
    </td>
    <td>{
     "auth": boolean,
     "status": string,
     "token": string}
     </td>
  </tr>
</table>

<table>
      <caption>Nombre: Crear curso</caption>
      <caption>Objetivo: El capacitador publica una información con algunos contenidos de enseñanza</caption>

  <tr>
    <th>Método</th>
    <th>Url</th>
    <th>Parámetros</th>
    <th>Datos</th>
  </tr>      

  <tr>
    <td>POST</td>
    <td>/crearcurso</td>
    <td>{
     “nombre”:string,
     “material”:”multimedia”,
     “descripcion”: string}
    </td>
    <td>{
     "auth": boolean,
     "status": string,
     "token": string}
     </td>
  </tr>
</table>

<table>
      <caption>Nombre: Crear foro</caption>
      <caption>Objetivo: El capacitador desarrolla este punto y crea un foro activo y online para una fecha y hora.</caption>

  <tr>
    <th>Método</th>
    <th>Url</th>
    <th>Parámetros</th>
    <th>Datos</th>
  </tr>      

  <tr>
    <td>POST</td>
    <td>/crearforo</td>
    <td>{
     “fecha”:date,
     “hora”:hour,
     "descripción":string}
    </td>
    <td>{
     "auth": boolean,
     "status": string,
     "token": string}
     </td>
  </tr>
</table>

### Campesino
<table>
      <caption>Nombre: Iniciar sesión Campesino</caption>
      <caption>Objetivo: El usuario ingresa usuario y contraseña para poder autenticarse y acceder a las funcionalidades de la aplicación</caption>

  <tr>
    <th>Método</th>
    <th>Url</th>
    <th>Parámetros</th>
    <th>Datos</th>
  </tr>      

  <tr>
    <td>POST</td>
    <td>/logincampesino</td>
    <td>{
     "usuario" : string,
     "contraseña" : string}
    </td>
    <td>{
     "auth": boolean,
     "status": string,
     "token": string}
     </td>
  </tr>
</table>

<table>
      <caption>Nombre: Registro nuevo Campesino</caption>
      <caption>Objetivo: El usuario si es nuevo puede registrarse y llenar los campos para estar en la pagina y tener mayor accesibilidad </caption>

  <tr>
    <th>Método</th>
    <th>Url</th>
    <th>Parámetros</th>
    <th>Datos</th>
  </tr>      

  <tr>
    <td>POST</td>
    <td>/registrocampesino</td>
    <td>{
     “nombre-apellido”:string;       
     “teléfono”: int,
     “correo”: string,
     “municipio de producción”: string,
     “rol agrario”: string,
     “durante cuánto tiempo ha producido”: date;
     “frecuencia de producción”: string,
     “usuario”: string,
     “contraseña”: string}
    </td>
    <td>{
     "auth": boolean,
     "status": string,
     "token": string}
     </td>
  </tr>
</table>

<table>
      <caption>Nombre: Actualizar Datos Campesino</caption>
      <caption>Objetivo: El usuario tiene la posibilidad de actualizar sus datos, para un mayor informe y registro de seguimiento</caption>

  <tr>
    <th>Método</th>
    <th>Url</th>
    <th>Parámetros</th>
    <th>Datos</th>
  </tr>      

  <tr>
    <td>PUT</td>
    <td>/actualizacióncampesino</td>
    <td>{ 
    “nombre-apellido”:string;       
    “teléfono”: int,
    “correo”: string,
    “municipio de producción”: string,
    “rol agrario”: string,
    “durante cuánto tiempo ha producido”: date;
    “frecuencia de producción”: string}
    </td>
    <td>{
     "auth": boolean,
     "status": string,
     "token": string}
     </td>
  </tr>
</table>

<table>
      <caption>Nombre: Subir Producto </caption>
      <caption>Objetivo: El campesino pública la información del producto para que los compradores accedan a su información </caption>

  <tr>
    <th>Método</th>
    <th>Url</th>
    <th>Parámetros</th>
    <th>Datos</th>
  </tr>      

  <tr>
    <td>POST</td>
    <td>/subirproducto</td>
    <td>{ 
    “nombre del producto”: string;       
    “imagen del producto”: image,
    “imagen del proceso”: image,
    “tipo de producto”: string,
    “precio”: double }
    </td>
    <td>{
     "auth": boolean,
     "status": string,
     "token": string}
     </td>
  </tr>
</table>

<table>
      <caption>Nombre: Valoración curso  </caption>
      <caption>Objetivo: El campesino al acceder a un curso puede dar una valoración según sus gustos  </caption>

  <tr>
    <th>Método</th>
    <th>Url</th>
    <th>Parámetros</th>
    <th>Datos</th>
  </tr>      

  <tr>
    <td>POST</td>
    <td>/valoracióncurso</td>
    <td>{ 
    “estrellas”: calification; 
    “opinión”: string,}
    </td>
    <td>{
     "auth": boolean,
     "status": string,
     "token": string}
     </td>
  </tr>
</table>

<table>
      <caption>Nombre: Pactar precio </caption>
      <caption>Objetivo: El campesino ingresa el precio final del producto tras acordar su precio con el comprador</caption>

  <tr>
    <th>Método</th>
    <th>Url</th>
    <th>Parámetros</th>
    <th>Datos</th>
  </tr>      

  <tr>
    <td>POST</td>
    <td>/chat</td>
    <td>{ 
    “precio”:double}
    </td>
    <td>{
     "auth": boolean,
     "status": string,
     "token": string}
     </td>
  </tr>
</table>