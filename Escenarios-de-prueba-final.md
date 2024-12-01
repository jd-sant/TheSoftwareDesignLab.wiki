| Identificador de la prueba  | Funcionalidad asociada | Tipo de escenario | Nombre del escenario | Descripción del escenario |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| PA001-[C]/PA041-[C]/PA081-[C]  | Registrar Usuario  | Positivo | Crear usuario administrador  | [PA001-[C]/PA041-[C]/PA081-[C]](https://github.com/jd-sant/TheSoftwareDesignLab/wiki/PA001%E2%80%90%5BC%E2%80%90K%5D-Crear-usuario-administrador) |
|   | Crear y editar posts  | Negativo | Crear un post vacio  |  |
|   | Crear y editar posts  | Negativo | Crear un post existente  |  |
|   | Crear y editar posts  | Negativo | Actualizar la fecha de creación de un post  |  |
|   | Crear y editar posts  | Negativo | Crear un post con un emoji como URL  |  |
|   | Crear y editar tags  | Positivo | Crear un tag con metadata e imagenes de unplash  |  |
|   | Crear y editar tags  | Negativo | Crear un tag con data de X y emojis en el titulo  |  |
|   | Crear y editar tags  | Positivo | Crear un tag y hacer un link con el post  |  |
| | Creación y edición de miembros | Positivo | Crear un miembro y buscarlo por filtrado de Label (condition: is) | [PA###-C](https://github.com/jd-sant/TheSoftwareDesignLab/wiki/Crear-miembro-filtro-label-is)
| | Creación y edición de miembros | Positivo | Crear un miembro y buscarlo por filtrado de Label (condition: is not) | [PA###-C](https://github.com/jd-sant/TheSoftwareDesignLab/wiki/Crear-miembro-filtro-label-is-not)
| | Creación y edición de miembros | Positivo | Crear un miembro y buscarlo por filtrado de nombre (condition: is) | [PA###-C](https://github.com/jd-sant/TheSoftwareDesignLab/wiki/Crear-miembro-filtro-nombre-is)
| | Creación y edición de miembros | Positivo | Crear un miembro y buscarlo por filtrado de nombre (condition: contains) | [PA###-C](https://github.com/jd-sant/TheSoftwareDesignLab/wiki/Crear-miembro-filtro-nombre-contains)
| | Creación y edición de miembros | Positivo | Crear un miembro y buscarlo por filtrado de nombre (condition: does not contain) | [PA###-C](https://github.com/jd-sant/TheSoftwareDesignLab/wiki/Crear-miembro-filtro-nombre-does-not-contains)
| | Creación y edición de miembros | Positivo | Crear un miembro y buscarlo por filtrado de nombre (condition: starts with) | [PA###-C](https://github.com/jd-sant/TheSoftwareDesignLab/wiki/Crear-miembro-filtro-nombre-starts-with)
| | Creación y edición de miembros | Positivo | Crear un miembro y buscarlo por filtrado de nombre (condition: ends with) | [PA###-C](https://github.com/jd-sant/TheSoftwareDesignLab/wiki/Crear-miembro-filtro-nombre-ends-with)
| | Creación y edición de miembros | Negativo | Crear un miembro con label en blanco | [PA###-C](https://github.com/jd-sant/TheSoftwareDesignLab/wiki/Crear-miembro-label-blanco)
| | Creación y edición de miembros | Negativo | Crear un miembro sin caracteres de tipo letra en el campo nombre | [PA###-C](https://github.com/jd-sant/TheSoftwareDesignLab/wiki/Crear-miembro-sin-letras-nombre)
| | Creación y edición de miembros | Negativo | Crear un miembro con caracteres de acento en el campo email | [PA###-C](https://github.com/jd-sant/TheSoftwareDesignLab/wiki/Crear-miembro-acento-email)
| | Creación y edición de miembros | Negativo | Crear un miembro con caracter del tipo em dash en el campo email (dominio) | [PA###-C](https://github.com/jd-sant/TheSoftwareDesignLab/wiki/Crear-miembro-em-dash-email)
|   | Crear y editar página  | Positivo | Crear una página vacia  |  |
|   | Crear y editar página  | Positivo | Crear una página normal y editarla eliminando la informacion para que este vacia  |  |
|   | Crear y editar página  | Positivo | Crear una página normal y cambiar el título a 256 caracteres  |  |
|   | Crear y editar página  | Positivo | Crear una página normal y editarla para cambiar la URL a un string de letras y numeros  |  |
|   | Crear y editar página  | Positivo | Crear una página normal y no permite caracteres especiales en la URL  |  |
|   | Crear y editar página  | Positivo | Crear una página normal y no permite emojis en la URL  |  |
|   | Crear y editar página  | Positivo | Crear una página y editar la fecha de publicación  |  |
|   | Crear y editar página  | Positivo | Crear páginas duplicadas  |  |

> NOTA: Los códigos [C] hacen referencia a C: Cypress. A modo de ejemplo el código PA001-C hace referencia al escenario número 1 usando la herramienta Cypress. Cada escenario planteado tienen tres códigos identificadores asociados a las estrategias de generación de datos usadas. El primer código corresponde al escenario de prueba utilizando datos aleatorios. El segundo código hace referencia al escenario usando estrategia de generación de datos a priori. Y el tercer código hace referencia al escenario usando una estrategia de generación de datos pseudo aleatorios dinámicos.