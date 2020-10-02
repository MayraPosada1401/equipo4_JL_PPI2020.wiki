## Modelo de entidad-relación

https://app.lucidchart.com/invitations/accept/a794ac02-fc8d-4ba9-a89a-ddf8bf929deb
https://app.lucidchart.com/invitations/accept/328e62f8-2727-4195-9ff1-ed39a977b16b

## Inventario de servicios backend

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