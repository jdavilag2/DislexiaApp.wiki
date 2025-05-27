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


## 📋 Requerimientos del Sistema

| **Código** | **Descripción** | **Rol** | **Usuario Funcional** |
|------------|------------------|---------|------------------------|
| RQ-01 | **Autenticación de Usuarios**: El sistema debe permitir el registro, inicio de sesión y recuperación de contraseña. El proceso de registro debe incluir validación de correo y contraseña segura. | @tuequipo | Usuario |
| RQ-02 | **Gestión de Perfiles**: Cada usuario debe tener un perfil asociado, con datos como nombre, edad, tipo de dislexia (si aplica), historial de ejercicios y progreso. | @tuequipo | Usuario |
| RQ-03 | **Base de Datos Segura**: La plataforma debe contar con una base de datos para almacenar usuarios, registros de escritura, resultados de análisis y progreso. Los datos deben ser encriptados y cumplir con normas básicas de protección de datos. | @tuequipo | Usuario |
| RQ-04 | **Captura de Escritura Manuscrita**: El sistema debe permitir cargar imágenes de escritura infantil manuscrita (JPG, PNG) desde la cámara o galería del dispositivo. | @tuequipo | Usuario |
| RQ-05 | **Reconocimiento de Texto (OCR Adaptativo)**: Una vez cargada la imagen, se debe aplicar un OCR entrenado o adaptado para escritura infantil, permitiendo extraer texto y detectar errores comunes asociados a la dislexia. | @tuequipo | Usuario |
| RQ-06 | **Análisis Contextual de Errores**: El sistema debe comparar el texto reconocido con el texto esperado, identificando errores como omisiones, sustituciones, inversiones de letras y otros patrones relevantes en dislexia. | @tuequipo | Usuario |
| RQ-07 | **Generación de Ejercicios Visuales Personalizados**: Basado en el tipo de error detectado, el sistema debe generar ejercicios visuales interactivos adaptados a las necesidades específicas del usuario, usando librerías gráficas con OpenCV. | @tuequipo | Usuario |
| RQ-08 | **Historial y Progreso del Usuario**: El usuario debe poder ver su historial de ejercicios, errores comunes y mejoras a lo largo del tiempo, en forma de gráficas o reportes sencillos. | @tuequipo | Usuario |
| RQ-09 | **Interfaz de Usuario Amigable y Accesible**: La UI debe estar diseñada para niños y/o padres, con íconos grandes, colores suaves, tipografía legible y navegación intuitiva. Debe incluir instrucciones claras para cada sección. | @tuequipo | Usuario |
| RQ-10 | **Compatibilidad y Escalabilidad**: El sistema debe estar desarrollado en tecnologías multiplataforma (ej. Python con interfaz web o móvil), y debe ser escalable para admitir múltiples usuarios simultáneamente. | @tuequipo | Usuario |


| **ID**   | **Nombre del Caso de Uso**                  | **Actor Principal**       | **Descripción**                                                                                   | **Requerimientos Asociados** |
|---------|----------------------------------------------|---------------------------|---------------------------------------------------------------------------------------------------|------------------------------|
| CU-01   | Registro de Usuario                          | Usuario no registrado     | Permite crear una cuenta mediante correo, contraseña y selección de rol.                         | RQ-01                       |
| CU-02   | Inicio de Sesión                             | Usuario registrado        | Permite acceder al sistema validando correo y contraseña.                                         | RQ-01                       |
| CU-03   | Ver Ejercicios Disponibles                   | Niño                      | Muestra al niño los ejercicios asignados por el terapeuta o el sistema.                          | RQ-02                       |
| CU-04   | Realizar Ejercicio                           | Niño                      | Permite resolver un ejercicio, registrar sus respuestas y obtener retroalimentación.             | RQ-03                       |
| CU-05   | Revisar Progreso del Niño                    | Padre/Tutor, Terapeuta    | Permite visualizar el avance, resultados y estadísticas del niño.                                | RQ-04                       |
| CU-06   | Crear y Asignar Ejercicios                   | Terapeuta                 | Permite crear ejercicios personalizados y asignarlos a niños específicos.                        | RQ-05                       |
| CU-07   | Enviar Comentario o Retroalimentación        | Terapeuta, Padre/Tutor    | Permite enviar comentarios sobre el desempeño del niño.                                           | RQ-06                       |
| CU-08   | Visualizar Comentarios Recibidos             | Niño, Padre/Tutor         | Permite ver retroalimentación enviada por adultos responsables.                                  | RQ-06                       |
| CU-09   | Agendar Cita con Terapeuta                   | Padre/Tutor               | Permite solicitar y programar una sesión con un terapeuta.                                       | RQ-07                       |
| CU-10   | Confirmar o Reprogramar Cita                 | Terapeuta                 | Permite gestionar citas agendadas por tutores.                                                    | RQ-08                       |
| CU-11   | Visualizar Calendario de Actividades         | Todos los usuarios        | Muestra un calendario con ejercicios, citas y actividades programadas.                           | RQ-09                       |
| CU-12   | Gestión de Notificaciones del Sistema        | Todos los usuarios        | Envía y muestra alertas sobre novedades, comentarios, tareas o recordatorios.                    | RQ-11                       |
| CU-13   | Configuración de Perfil de Usuario           | Todos los usuarios        | Permite editar información personal, cambiar contraseña o configurar preferencias.               | RQ-12                       |
| CU-14   | Recuperación de Contraseña                   | Usuario registrado        | Permite recuperar el acceso en caso de olvido de la contraseña mediante correo.                  | RQ-13                       |
| CU-15   | Administración de Usuarios                   | Administrador             | Permite gestionar usuarios: creación, edición, bloqueo o eliminación.                            | RQ-14                       |



###  Caso de Uso: CU-01 - Registro de Usuario

| Campo             | Descripción |
|------------------|-------------|
| **ID**           | CU-01 |
| **Nombre**       | Registro de Usuario |
| **Actor(es)**    | Usuario no registrado |
| **Tipo**         | Principal |
| **Resumen**      | Este caso de uso permite a los nuevos usuarios crear una cuenta en el sistema proporcionando sus datos personales, correo electrónico y contraseña. |
| **Referencias**  | RQ-01 |
| **Precondiciones** | - El usuario no debe tener una cuenta registrada.<br>- Debe contar con acceso a internet y un correo electrónico válido. |
| **Postcondiciones** | - El usuario queda registrado en el sistema.<br>- Se envía un correo para verificar la cuenta antes de permitir el acceso. |

####  Flujo Principal

1. El usuario accede a la opción “Registrarse” desde la pantalla inicial.  
2. El sistema presenta un formulario de registro.  
3. El usuario completa los campos requeridos:  
   - Nombre  
   - Correo electrónico  
   - Contraseña  
   - Rol (niño, padre/tutor, terapeuta)  
4. El usuario acepta los términos y condiciones y envía el formulario.  
5. El sistema valida los datos ingresados (formato de correo, seguridad de contraseña, etc.).  
6. Si son válidos, crea la cuenta y envía un correo de verificación.  
7. Se muestra un mensaje indicando que debe confirmar su cuenta vía correo electrónico.

####  Flujos Alternativos

- **5A. Correo ya registrado**  
  - El sistema informa que el correo ya está en uso y sugiere iniciar sesión o recuperar acceso.

- **5B. Contraseña débil**  
  - El sistema solicita ingresar una contraseña más segura.

####  Excepciones

- Falla en el envío del correo de verificación.  
- Error de conexión a la base de datos.  
- El usuario cierra el navegador antes de completar el proceso.

####  Autor

Equipo de Desarrollo – Proyecto Dislexia  
**Fecha**: Mayo 2025

###  Caso de Uso: CU-02 - Inicio de Sesión

| Campo             | Descripción |
|------------------|-------------|
| **ID**           | CU-02 |
| **Nombre**       | Inicio de Sesión |
| **Actor(es)**    | Usuario registrado |
| **Tipo**         | Principal |
| **Resumen**      | Este caso de uso permite a los usuarios previamente registrados acceder al sistema utilizando su correo electrónico y contraseña. El sistema verifica las credenciales y, si son válidas, permite el acceso al entorno personalizado del usuario. |
| **Referencias**  | RQ-01 |
| **Precondiciones** | - El usuario debe haberse registrado previamente en el sistema.<br>- Debe tener acceso a internet y a la aplicación o plataforma del sistema. |
| **Postcondiciones** | - El usuario queda autenticado y es redirigido a su panel principal.<br>- Se inicia una sesión segura en el sistema. |

####  Flujo Principal

1. El usuario accede a la pantalla de inicio de sesión.  
2. El sistema solicita:  
   - Correo electrónico  
   - Contraseña  
3. El usuario introduce sus credenciales y pulsa el botón “Iniciar sesión”.  
4. El sistema valida las credenciales:  
   - Verifica si el correo está registrado.  
   - Verifica si la contraseña es correcta y corresponde al correo.  
5. Si las credenciales son válidas, el sistema autentica al usuario.  
6. Se redirige al usuario a su panel o área personalizada según su perfil (niño, terapeuta, padre, etc.).  
7. Se registra la hora de inicio de sesión para auditoría y análisis.

####  Flujos Alternativos

- **4A. Correo no registrado**  
  - El sistema informa que el correo no se encuentra en la base de datos y sugiere registrarse.

- **4B. Contraseña incorrecta**  
  - El sistema informa que la contraseña es incorrecta y permite intentarlo nuevamente.

- **4C. Usuario no verificado**  
  - Si el usuario no ha confirmado su correo tras el registro, se solicita verificar antes de permitir el acceso.

####  Excepciones

- Fallo de conexión a internet.  
- Caída del servidor de autenticación o base de datos.  
- Ataques de fuerza bruta (el sistema bloquea intentos excesivos y alerta al usuario).

####  Autor

Equipo de Desarrollo – Proyecto Dislexia  
**Fecha**: Mayo 2025

###  Caso de Uso: CU-03 - Recuperación de Contraseña

| Campo             | Descripción |
|------------------|-------------|
| **ID**           | CU-03 |
| **Nombre**       | Recuperación de Contraseña |
| **Actor(es)**    | Usuario registrado |
| **Tipo**         | Secundario |
| **Resumen**      | Este caso de uso permite a los usuarios que han olvidado su contraseña restablecerla mediante un enlace enviado a su correo electrónico registrado. |
| **Referencias**  | RQ-02 |
| **Precondiciones** | - El usuario debe haber registrado previamente un correo electrónico válido.<br>- El usuario debe tener acceso a su correo electrónico. |
| **Postcondiciones** | - El usuario ha establecido una nueva contraseña.<br>- Se notifica al usuario sobre el cambio de contraseña exitoso. |

####  Flujo Principal

1. El usuario accede a la opción “¿Olvidaste tu contraseña?” en la pantalla de inicio de sesión.  
2. El sistema solicita al usuario que ingrese su correo electrónico registrado.  
3. El usuario introduce su correo y confirma la solicitud.  
4. El sistema verifica si el correo está registrado.  
5. Si es válido, el sistema envía un correo con un enlace seguro de recuperación.  
6. El usuario accede al enlace desde su correo.  
7. El sistema muestra un formulario para establecer una nueva contraseña.  
8. El usuario ingresa y confirma la nueva contraseña.  
9. El sistema guarda la nueva contraseña y redirige al usuario a la pantalla de inicio de sesión.

####  Flujos Alternativos

- **4A. Correo no registrado**  
  - El sistema informa que el correo no se encuentra en la base de datos y ofrece volver al inicio de sesión o registrarse.

- **5A. Fallo al enviar el correo**  
  - El sistema informa que hubo un error al enviar el correo y sugiere intentar más tarde.

- **7A. Enlace expirado o inválido**  
  - El sistema informa que el enlace no es válido o ha expirado y ofrece reenviar el correo.

####  Excepciones

- Fallo de conexión a internet.  
- Caída del servicio de correo electrónico.  
- Manipulación del enlace de recuperación (token inválido).

####  Autor

Equipo de Desarrollo – Proyecto Dislexia  
**Fecha**: Mayo 2025

###  Caso de Uso: CU-04 - Cierre de Sesión

| Campo             | Descripción |
|------------------|-------------|
| **ID**           | CU-04 |
| **Nombre**       | Cierre de Sesión |
| **Actor(es)**    | Usuario autenticado |
| **Tipo**         | Secundario |
| **Resumen**      | Este caso de uso permite a los usuarios cerrar su sesión activa en el sistema de forma segura, protegiendo el acceso a sus datos personales. |
| **Referencias**  | RQ-03 |
| **Precondiciones** | - El usuario debe haber iniciado sesión previamente.<br>- Debe existir una sesión activa. |
| **Postcondiciones** | - La sesión del usuario es finalizada.<br>- El sistema redirige a la pantalla de inicio o login. |

####  Flujo Principal

1. El usuario selecciona la opción “Cerrar sesión” desde el menú o panel principal.  
2. El sistema solicita confirmación para cerrar sesión.  
3. El usuario confirma la acción.  
4. El sistema finaliza la sesión del usuario.  
5. El usuario es redirigido a la pantalla de inicio de sesión o página principal del sistema.

####  Flujos Alternativos

- **2A. Cancelación del cierre**  
  - Si el usuario cancela la acción, se mantiene la sesión activa y se regresa al panel.

####  Excepciones

- Fallo de conexión con el servidor al intentar cerrar sesión.  
- Error interno al invalidar la sesión (se muestra un mensaje de error y se sugiere reintentar).

####  Autor

Equipo de Desarrollo – ?
**Fecha**: ?

###  Caso de Uso: CU-05 - Actualización de Perfil de Usuario

| Campo             | Descripción |
|------------------|-------------|
| **ID**           | CU-05 |
| **Nombre**       | Actualización de Perfil de Usuario |
| **Actor(es)**    | Usuario autenticado |
| **Tipo**         | Secundario |
| **Resumen**      | Este caso de uso permite a los usuarios modificar la información de su perfil personal, como nombre, correo electrónico, contraseña u otra información específica según su rol en el sistema. |
| **Referencias**  | RQ-04 |
| **Precondiciones** | - El usuario debe haber iniciado sesión en el sistema.<br>- El usuario debe tener un perfil previamente creado. |
| **Postcondiciones** | - La información del perfil queda actualizada correctamente.<br>- El sistema notifica los cambios realizados. |

####  Flujo Principal

1. El usuario accede a la sección “Perfil” o “Mi cuenta” desde el menú principal.  
2. El sistema muestra la información actual del perfil.  
3. El usuario selecciona la opción “Editar perfil”.  
4. El sistema habilita los campos modificables (nombre, correo, contraseña, etc.).  
5. El usuario actualiza la información y confirma los cambios.  
6. El sistema valida la nueva información.  
7. Si los datos son válidos, el sistema actualiza el perfil en la base de datos.  
8. El sistema notifica al usuario que los cambios se guardaron correctamente.

####  Flujos Alternativos

- **6A. Datos inválidos o incompletos**  
  - El sistema informa sobre los campos incorrectos y solicita corregir antes de continuar.

- **5A. Cancelación de cambios**  
  - Si el usuario cancela antes de guardar, el sistema descarta las modificaciones y regresa a la vista del perfil sin cambios.

####  Excepciones

- Fallo de conexión con la base de datos.  
- Error interno al guardar los cambios (se muestra un mensaje de error y se sugiere intentar más tarde).  
- Cambio de correo ya registrado por otro usuario.

####  Autor

Equipo de Desarrollo – ?
**Fecha**: ?

###  Caso de Uso: CU-06 - Selección de Rol de Usuario

| Campo             | Descripción |
|------------------|-------------|
| **ID**           | CU-06 |
| **Nombre**       | Selección de Rol de Usuario |
| **Actor(es)**    | Usuario registrado |
| **Tipo**         | Principal |
| **Resumen**      | Este caso de uso permite al usuario seleccionar su rol principal en el sistema (niño, padre, terapeuta, etc.) durante el primer ingreso o cuando se habilite la opción de cambiarlo, para personalizar la experiencia y funcionalidades disponibles. |
| **Referencias**  | RQ-05 |
| **Precondiciones** | - El usuario debe haber iniciado sesión.<br>- El usuario no debe haber seleccionado un rol previamente o debe tener permiso para cambiarlo. |
| **Postcondiciones** | - El rol seleccionado queda registrado.<br>- El sistema adapta la interfaz y funcionalidades según el rol. |

####  Flujo Principal

1. El usuario inicia sesión en el sistema.  
2. Si no tiene rol asignado o puede cambiarlo, el sistema muestra una pantalla con las opciones de rol disponibles.  
3. El usuario selecciona uno de los roles (niño, padre, terapeuta, etc.).  
4. El sistema solicita confirmación de la elección.  
5. El usuario confirma.  
6. El sistema registra el rol seleccionado en la base de datos.  
7. El usuario es redirigido al panel correspondiente a su rol, con funciones adaptadas.

####  Flujos Alternativos

- **4A. El usuario cancela la selección**  
  - El sistema regresa a la pantalla de selección de rol sin aplicar cambios.

- **3A. Rol no disponible**  
  - Si el rol está restringido por el sistema, se muestra un mensaje y se desactiva su selección.

####  Excepciones

- Fallo al cargar las opciones de rol.  
- Error al guardar el rol seleccionado.  
- Usuario sin permisos para cambiar el rol (se muestra advertencia).

####  Autor

Equipo de Desarrollo – ?
**Fecha**: ?

###  Caso de Uso: CU-07 - Navegación por Contenido Personalizado

| Campo             | Descripción |
|------------------|-------------|
| **ID**           | CU-07 |
| **Nombre**       | Navegación por Contenido Personalizado |
| **Actor(es)**    | Usuario autenticado (niño, padre, terapeuta) |
| **Tipo**         | Principal |
| **Resumen**      | Este caso de uso permite a los usuarios acceder y navegar por el contenido personalizado según su rol, como ejercicios, reportes, recomendaciones o paneles de seguimiento. |
| **Referencias**  | RQ-06 |
| **Precondiciones** | - El usuario debe haber iniciado sesión.<br>- Debe tener un rol previamente asignado. |
| **Postcondiciones** | - El usuario accede correctamente al contenido correspondiente a su rol.<br>- El sistema registra la actividad de navegación para seguimiento. |

####  Flujo Principal

1. El usuario accede a su panel principal tras iniciar sesión.  
2. El sistema carga la interfaz correspondiente a su rol.  
3. El usuario selecciona una opción de navegación (ejercicios, reportes, actividades, seguimiento, etc.).  
4. El sistema muestra el contenido vinculado a esa opción.  
5. El usuario interactúa con el contenido (visualiza, descarga, responde, etc.).  
6. El sistema registra la actividad realizada.

####  Flujos Alternativos

- **3A. Opción aún no disponible**  
  - El sistema informa que la opción está en desarrollo o restringida para el usuario actual.

- **4A. Error al cargar contenido**  
  - El sistema muestra un mensaje de error y ofrece volver al menú principal.

####  Excepciones

- Fallo en la conexión al servidor o base de datos.  
- Problemas de compatibilidad con el dispositivo del usuario.  
- Usuario sin permisos para acceder a ciertos módulos.

####  Autor

Equipo de Desarrollo – ?
**Fecha**: ?

###  Caso de Uso: CU-08 - Comunicación entre Usuarios

| Campo             | Descripción |
|------------------|-------------|
| **ID**           | CU-08 |
| **Nombre**       | Comunicación entre Usuarios |
| **Actor(es)**    | Terapeuta, Padre/Tutor |
| **Tipo**         | Secundario |
| **Resumen**      | Este caso de uso permite a los terapeutas y padres/tutores intercambiar mensajes dentro del sistema, con el objetivo de dar seguimiento al progreso del niño o coordinar actividades. |
| **Referencias**  | RQ-07 |
| **Precondiciones** | - Ambos usuarios deben estar registrados y haber iniciado sesión.<br>- Debe existir una relación terapeuta-padre en el sistema. |
| **Postcondiciones** | - El mensaje es enviado y queda registrado en el historial de comunicación.<br>- El receptor es notificado. |

####  Flujo Principal

1. El usuario (terapeuta o padre) accede al módulo de mensajería.  
2. El sistema muestra la lista de usuarios disponibles para comunicación.  
3. El usuario selecciona un destinatario.  
4. El sistema carga la conversación existente o muestra un nuevo hilo.  
5. El usuario redacta y envía un mensaje.  
6. El sistema guarda el mensaje y notifica al destinatario.  
7. El receptor puede leer y responder desde su interfaz de mensajes.

####  Flujos Alternativos

- **2A. No hay usuarios disponibles**  
  - El sistema informa que no existen contactos asignados o disponibles.

- **6A. Error al enviar el mensaje**  
  - El sistema muestra un error y permite reintentar.

####  Excepciones

- Fallos de conexión a internet.  
- Usuario sin permisos para enviar mensajes.  
- El destinatario ha sido desvinculado o eliminado del sistema.

####  Autor

Equipo de Desarrollo – ?
**Fecha**: ?

###  Caso de Uso: CU-09 - Gestión de Ejercicios Personalizados

| Campo             | Descripción |
|------------------|-------------|
| **ID**           | CU-09 |
| **Nombre**       | Gestión de Ejercicios Personalizados |
| **Actor(es)**    | Terapeuta |
| **Tipo**         | Principal |
| **Resumen**      | Este caso de uso permite a los terapeutas crear, asignar y editar ejercicios personalizados para cada niño, adaptando el contenido a las necesidades específicas del usuario. |
| **Referencias**  | RQ-08 |
| **Precondiciones** | - El terapeuta debe haber iniciado sesión.<br>- Debe tener al menos un niño asignado a su perfil. |
| **Postcondiciones** | - El ejercicio queda creado o modificado correctamente.<br>- El niño ve el nuevo contenido en su panel personalizado. |

####  Flujo Principal

1. El terapeuta accede al módulo de gestión de ejercicios.  
2. El sistema muestra la lista de niños asignados.  
3. El terapeuta selecciona un niño y visualiza sus ejercicios existentes.  
4. El terapeuta selecciona “Nuevo ejercicio” o “Editar”.  
5. El sistema muestra un formulario para configurar el ejercicio (título, instrucciones, nivel, tipo de actividad, fecha límite, etc.).  
6. El terapeuta completa la información y guarda los cambios.  
7. El sistema valida y registra el nuevo ejercicio.  
8. El ejercicio aparece en el panel del niño.

####  Flujos Alternativos

- **3A. Niño sin ejercicios previos**  
  - El sistema muestra un mensaje indicando que aún no hay ejercicios asignados.

- **6A. Datos incompletos o inválidos**  
  - El sistema solicita correcciones antes de guardar.

####  Excepciones

- Error al guardar en la base de datos.  
- Falta de conexión con el servidor.  
- Intento de asignar ejercicio a un niño no vinculado.

####  Autor

Equipo de Desarrollo – ?
**Fecha**: ?

