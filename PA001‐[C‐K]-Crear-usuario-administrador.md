**Descripción:** Crear un usuario de tipo administrador para que gestione la plataforma

**Funcionalidad asociada:** Registrar usuario

**Precondiciones:** tener desplegado el aplicativo Ghost desde cero, se recomienda utilizar la imágen de [docker](https://hub.docker.com/_/ghost/) en la versión 5.96. Para eso puede usar el siguiente comando: `$ docker run -d --name some-ghost -e NODE_ENV=development -e url=http://localhost:3001 -p 3001:2368 ghost:5.96
`

**Pasos:**
* Ingresar a la url de Ghost
* Diligenciar el formulario y dar click en el botón de registrar

**Resultado esperado**
* Visualizar la página de dashboard