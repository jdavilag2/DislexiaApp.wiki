###  Caso de Uso: CU-01 - Registro de Usuario

- **ID**: CU-01  
- **Nombre**: Registro de Usuario  
- **Actor(es)**: Usuario (nuevo)  
- **Tipo**: Principal  
- **Resumen**: Este caso de uso permite a un nuevo usuario registrarse en el sistema proporcionando información personal básica, como nombre, correo electrónico y contraseña segura. La información será validada antes de ser almacenada en la base de datos del sistema.  
- **Referencias**: RQ-01, RQ-02  
- **Precondiciones**:  
  - El usuario no debe estar autenticado en el sistema.  
  - El usuario debe tener acceso a internet y un dispositivo compatible.  

- **Postcondiciones**:  
  - El usuario queda registrado correctamente y puede iniciar sesión.  
  - La información queda almacenada en la base de datos cifrada.  

####  Flujo Principal:

1. El usuario accede a la pantalla de registro desde la página de inicio.
2. El sistema presenta un formulario de registro solicitando:
   - Nombre completo
   - Correo electrónico
   - Contraseña (mínimo 8 caracteres, al menos una mayúscula y un número)
   - Confirmación de contraseña
3. El usuario completa todos los campos requeridos.
4. El sistema valida los datos:
   - Que el correo tenga formato válido y no esté registrado.
   - Que la contraseña cumpla con los requisitos.
   - Que la contraseña y su confirmación coincidan.
5. El sistema envía un correo de verificación al correo proporcionado.
6. El usuario verifica su cuenta mediante el enlace en el correo.
7. El sistema almacena los datos en la base de datos y muestra un mensaje de éxito.
8. El usuario es redirigido a la pantalla de inicio de sesión.

####  Flujos Alternativos:

- **4A. Correo ya registrado**  
  - El sistema informa que el correo ya está en uso y solicita otro.

- **4B. Contraseña no válida**  
  - El sistema informa los requisitos que no se cumplen.

- **5A. Fallo al enviar correo**  
  - El sistema informa al usuario que hubo un problema con el envío y ofrece reintentar.

- **6A. Usuario no verifica correo**  
  - El sistema mantiene al usuario como "no verificado" y no permite inicio de sesión hasta que se confirme.

####  Excepciones:

- Fallo en conexión con la base de datos.
- Fallo en el envío del correo por pérdida de conexión a internet.
- Validaciones del lado cliente omitidas por manipulación del navegador (controladas del lado servidor).

####  Autor:  
Equipo de Desarrollo – Proyecto Dislexia  
**Fecha**: Mayo 2025
