| Identificador de la prueba  | Funcionalidad asociada | Tipo de escenario | Nombre del escenario | Descripción del escenario |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| PA001-[C]/PA041-[C]/PA081-[C]  | Registrar Usuario  | Positivo | Crear usuario administrador  | [PA001-[C]/PA041-[C]/PA081-[C]](https://github.com/jd-sant/TheSoftwareDesignLab/wiki/PA001%E2%80%90%5BC%E2%80%90K%5D-Crear-usuario-administrador) |
|  PA121-C | Crear y editar posts  | Negativo | Crear un post vacio  |  |
|  PA122-C | Crear y editar posts  | Negativo | Crear un post existente  |  |
|  PA123-C | Crear y editar posts  | Negativo | Actualizar la fecha de creación de un post  |  |
|  PA124-C | Crear y editar posts  | Negativo | Crear un post con un emoji como URL  |  |
|  PA125-C | Crear y editar tags  | Positivo | Crear un tag con metadata e imagenes de unplash  |  |
|  PA126-C | Crear y editar tags  | Negativo | Crear un tag con data de X y emojis en el titulo  |  |
|  PA127-C | Crear y editar tags  | Positivo | Crear un tag y hacer un link con el post  |  |
|  PA128-C | Creación y edición de miembros | Positivo | Crear un miembro y buscarlo por filtrado de Label (condition: is) | [PA###-C](https://github.com/jd-sant/TheSoftwareDesignLab/wiki/Crear-miembro-filtro-label-is)
|  PA129-C | Creación y edición de miembros | Positivo | Crear un miembro y buscarlo por filtrado de Label (condition: is not) | [PA###-C](https://github.com/jd-sant/TheSoftwareDesignLab/wiki/Crear-miembro-filtro-label-is-not)
|  PA130-C | Creación y edición de miembros | Positivo | Crear un miembro y buscarlo por filtrado de nombre (condition: is) | [PA###-C](https://github.com/jd-sant/TheSoftwareDesignLab/wiki/Crear-miembro-filtro-nombre-is)
|  PA131-C | Creación y edición de miembros | Positivo | Crear un miembro y buscarlo por filtrado de nombre (condition: contains) | [PA###-C](https://github.com/jd-sant/TheSoftwareDesignLab/wiki/Crear-miembro-filtro-nombre-contains)
|  PA132-C | Creación y edición de miembros | Positivo | Crear un miembro y buscarlo por filtrado de nombre (condition: does not contain) | [PA###-C](https://github.com/jd-sant/TheSoftwareDesignLab/wiki/Crear-miembro-filtro-nombre-does-not-contains)
|  PA133-C | Creación y edición de miembros | Positivo | Crear un miembro y buscarlo por filtrado de nombre (condition: starts with) | [PA###-C](https://github.com/jd-sant/TheSoftwareDesignLab/wiki/Crear-miembro-filtro-nombre-starts-with)
|  PA134-C | Creación y edición de miembros | Positivo | Crear un miembro y buscarlo por filtrado de nombre (condition: ends with) | [PA###-C](https://github.com/jd-sant/TheSoftwareDesignLab/wiki/Crear-miembro-filtro-nombre-ends-with)
|  PA135-C | Creación y edición de miembros | Negativo | Crear un miembro con label en blanco | [PA###-C](https://github.com/jd-sant/TheSoftwareDesignLab/wiki/Crear-miembro-label-blanco)
|  PA136-C | Creación y edición de miembros | Negativo | Crear un miembro sin caracteres de tipo letra en el campo nombre | [PA###-C](https://github.com/jd-sant/TheSoftwareDesignLab/wiki/Crear-miembro-sin-letras-nombre)
|  PA137-C | Creación y edición de miembros | Negativo | Crear un miembro con caracteres de acento en el campo email | [PA###-C](https://github.com/jd-sant/TheSoftwareDesignLab/wiki/Crear-miembro-acento-email)
|  PA138-C | Creación y edición de miembros | Negativo | Crear un miembro con caracter del tipo em dash en el campo email (dominio) | [PA###-C](https://github.com/jd-sant/TheSoftwareDesignLab/wiki/Crear-miembro-em-dash-email)
|  PA139-C | Crear y editar página  | Positivo | Crear una página vacia  |  |
|  PA140-C | Crear y editar página  | Positivo | Crear una página normal y editarla eliminando la informacion para que este vacia  |  |
|  PA141-C | Crear y editar página  | Positivo | Crear una página normal y cambiar el título a 256 caracteres  |  |
|  PA142-C | Crear y editar página  | Positivo | Crear una página normal y editarla para cambiar la URL a un string de letras y numeros  |  |
|  PA143-C | Crear y editar página  | Positivo | Crear una página normal y no permite caracteres especiales en la URL  |  |
|  PA144-C | Crear y editar página  | Positivo | Crear una página normal y no permite emojis en la URL  |  |
|  PA145-C | Crear y editar página  | Positivo | Crear una página y editar la fecha de publicación  |  |
|  PA146-C | Crear y editar página  | Positivo | Crear páginas duplicadas  |  |
|  PA147-C | Configuración general  | Positivo | Cambiar la zona horaria del sitio  |  |
|  PA148-C | Configuración general  | Negativo | Cambiar la metada  |  |

> NOTA: Los códigos [C] hacen referencia a C: Cypress. A modo de ejemplo el código PA001-C hace referencia al escenario número 1 usando la herramienta Cypress. Cada escenario planteado tienen tres códigos identificadores asociados a las estrategias de generación de datos usadas. El primer código corresponde al escenario de prueba utilizando datos aleatorios. El segundo código hace referencia al escenario usando estrategia de generación de datos a priori. Y el tercer código hace referencia al escenario usando una estrategia de generación de datos pseudo aleatorios dinámicos.