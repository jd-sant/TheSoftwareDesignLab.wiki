**Descripción:** Crear un miembro cuya nota no cumpla con el límite de longitud de caracteres permitidos.

**Funcionalidad Asociada:** Creación y edición de miembros.

**Precondiciones:** 

* El usuario está autenticado y tiene permisos para crear miembros. 

**Pasos:** 

* Ingresar al módulo de miembros desde el menú de administración.

* Seleccionar el botón "New Member" para pasar al formulario de creación de miembro. 

* Diligenciar el formulario de acuerdo con los datos solicitados (Nombre, Email, Label, Note) con la condición de en nota(Note) asignar un valor superior a 500 caracteres. 

* Seleccionar el botón "Save" para intentar guardar el miembro a crear. 

**Resultado Esperado:** 

* El sistema reconoce que el valor nota(Note) no cumple con el límite de caracteres permitidos(500) y alerta al usuario a través de una mensaje en la parte inferior al textarea, por lo que no permite la creación del miembro.