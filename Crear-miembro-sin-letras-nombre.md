**Descripción:** Crear un nuevo miembro sin letras [A-Z] en el campo name

**Funcionalidad Asociada:** Creación y edición de miembros

**Precondiciones:** 

* El usuario está autenticado y tiene permisos para crear miembros. 

**Pasos:** 

* Ingresar al módulo de miembros desde el menú de administración.

* Seleccionar el botón "New Member" para pasar al formulario de registro de miembro. 

* Diligenciar el formulario de acuerdo con los datos solicitados (Nombre, Email, Label, Note), teniendo en cuenta de en el campo Name agregar un valor sin letras por ejemplo "./**". 

* Seleccionar el botón "Save" para guardar el miembro creado. 

**Resultado Esperado:** 

* El sistema reconoce que el valor de Name no es válido y alerta al usuario a través de una mensaje perceptible en la parte inferior al input para hacer la correspondiente corrección, por lo que no permite la creación del miembro.