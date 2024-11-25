**Descripción:** Crear un miembro cuyo correo no cumpla con una estructura válida.

**Funcionalidad Asociada:** Creación y edición de miembros.

**Precondiciones:**

* El usuario está autenticado y tiene permisos para crear miembros.

**Pasos:**

* Ingresar al módulo de miembros desde el menú de administración.

* Seleccionar el botón "New Member" para pasar al formulario de creación de miembro.

* Diligenciar el formulario de acuerdo con los datos solicitados (Nombre, Email, Label, Note) con la condición de en email(Correo) asignar un valor con múltiples puntos después del '@' por ejemplo "correo@hotmail.com.co.kl.jp".

* Seleccionar el botón "Save" para intentar guardar el miembro a crear.

**Resultado Esperado:**

* El sistema reconoce que el valor email(Correo) no cumple con una estructura válida y alerta al usuario a través de una mensaje en la parte inferior del input, por lo que no permite la creación del miembro.
