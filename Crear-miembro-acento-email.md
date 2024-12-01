**Descripción:** Crear un nuevo miembro con letras con acento en el campo email

**Funcionalidad Asociada:** Creación y edición de miembros

**Precondiciones:** 

* El usuario está autenticado y tiene permisos para crear miembros. 

**Pasos:** 

* Ingresar al módulo de miembros desde el menú de administración.

* Seleccionar el botón "New Member" para pasar al formulario de registro de miembro. 

* Diligenciar el formulario de acuerdo con los datos solicitados (Nombre, Email, Label, Note), teniendo en cuenta de en el campo Email agregar un valor con letras con acento por ejemplo "áéíóú@hotmail.com". 

* Seleccionar el botón "Save" para guardar el miembro creado. 

**Resultado Esperado:** 

* El sistema reconoce que el valor de Email no es válido y alerta al usuario a través de una mensaje perceptible en la parte inferior al input para hacer la correspondiente corrección, por lo que no permite la creación del miembro.