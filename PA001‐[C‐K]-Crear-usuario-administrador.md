**Descripción:** Crear un usuario de tipo administrador para que gestione la plataforma

**Funcionalidad asociada:** Registrar usuario

**Precondiciones:** tener desplegado el aplicativo Ghost desde cero, se recomienda utilizar la imágen de [docker](https://hub.docker.com/_/ghost/) en la versión 5.96. Para eso puede usar el siguiente comando: `$ docker run -d --name some-ghost -e NODE_ENV=development -e url=http://localhost:3001 -p 3001:2368 ghost:5.96
`

**Pasos:**
* Ingresar a la url de Ghost
* Diligenciar el formulario y dar click en el botón de registrar
* Visualizar el dashboard y dar click en el boton de settings
* Editar el título y descripción del sitio
* Dar click en el boton de guardar

**Resultado esperado**
* Visualizar el nuevo título y descripción del sitio