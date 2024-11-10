**Descripción:** Crear un miembro cuyo email no cumpla con la estructura estándar "nombre_correo@dominio.com".

**Funcionalidad Asociada:** Creación y edición de miembros.

**Precondiciones:** 

* El usuario está autenticado y tiene permisos para crear miembros. 

**Pasos:** 

* Ingresar al módulo de miembros desde el menú de administración.

* Seleccionar el botón "New Member" para pasar al formulario de creación de miembro. 

* Diligenciar el formulario de acuerdo con los datos solicitados (Nombre, Email, Label, Note) con la condición de en email asignar un valor que no cumpla la estructura "nombre_correo@dominio.com". 

* Seleccionar el botón "Save" para intentar guardar el miembro a crear. 

**Resultado Esperado:** 

* El sistema reconoce que el formato de email no cumple la estructura preestablecida y alerta al usuario a través de una mensaje en la parte inferior al input, por lo que no permite la creación del miembro.