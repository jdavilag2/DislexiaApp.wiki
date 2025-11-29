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

###  Caso de Uso: CU-10 - Visualización de Progreso del Niño

| Campo             | Descripción |
|------------------|-------------|
| **ID**           | CU-10 |
| **Nombre**       | Visualización de Progreso del Niño |
| **Actor(es)**    | Terapeuta, Padre/Tutor |
| **Tipo**         | Principal |
| **Resumen**      | Este caso de uso permite a los terapeutas y padres/tutores consultar el progreso del niño a través de reportes gráficos, históricos de actividad, y resultados de ejercicios realizados. |
| **Referencias**  | RQ-09 |
| **Precondiciones** | - El actor debe haber iniciado sesión.<br>- Debe tener relación con al menos un niño en el sistema. |
| **Postcondiciones** | - Se muestra información visual y detallada del avance del niño.<br>- El sistema registra la consulta para fines de seguimiento. |

####  Flujo Principal

1. El actor accede al módulo “Progreso” desde su panel principal.  
2. El sistema muestra la lista de niños vinculados.  
3. El usuario selecciona un niño.  
4. El sistema carga el historial de actividades, resultados y evolución.  
5. El usuario visualiza reportes, gráficas y comentarios del terapeuta (si aplica).  
6. Puede filtrar por fechas, tipo de ejercicio o nivel de dificultad.  
7. El sistema permite descargar o imprimir el informe si es necesario.

####  Flujos Alternativos

- **3A. Niño sin actividades registradas**  
  - El sistema informa que aún no hay datos de progreso disponibles.

- **6A. Filtros mal aplicados o sin resultados**  
  - El sistema sugiere cambiar los parámetros o reiniciar la búsqueda.

####  Excepciones

- Error al cargar los datos desde la base.  
- Usuario sin permisos para ver el progreso del niño seleccionado.  
- Falla en la generación de gráficas o reportes.

####  Autor

Equipo de Desarrollo – ?
**Fecha**: ?

###  Caso de Uso: CU-11 - Registro de Retroalimentación del Terapeuta

| Campo             | Descripción |
|------------------|-------------|
| **ID**           | CU-11 |
| **Nombre**       | Registro de Retroalimentación del Terapeuta |
| **Actor(es)**    | Terapeuta |
| **Tipo**         | Secundario |
| **Resumen**      | Este caso de uso permite al terapeuta ingresar comentarios cualitativos sobre el desempeño del niño, asociados a ejercicios, sesiones o periodos de trabajo específicos. |
| **Referencias**  | RQ-10 |
| **Precondiciones** | - El terapeuta debe haber iniciado sesión.<br>- Debe tener uno o más niños asignados.<br>- Debe existir actividad previa sobre la cual dar retroalimentación. |
| **Postcondiciones** | - La retroalimentación queda registrada y visible para el padre o tutor.<br>- Puede ser consultada en el módulo de progreso. |

####  Flujo Principal

1. El terapeuta accede al módulo de retroalimentación desde su panel.  
2. El sistema muestra la lista de niños vinculados.  
3. El terapeuta selecciona un niño.  
4. El sistema muestra los ejercicios o sesiones recientes del niño.  
5. El terapeuta elige un elemento y accede a un formulario de retroalimentación.  
6. Ingresa sus observaciones, sugerencias o comentarios.  
7. El sistema guarda la retroalimentación y la asocia al elemento correspondiente.  
8. Se notifica al padre/tutor de que hay un nuevo comentario disponible.

####  Flujos Alternativos

- **5A. No hay ejercicios o sesiones disponibles**  
  - El sistema muestra un mensaje indicando que aún no hay contenido sobre el cual retroalimentar.

- **6A. El terapeuta decide guardar como borrador**  
  - El sistema guarda la retroalimentación sin publicarla hasta futura edición.

####  Excepciones

- Falla al guardar los datos en la base.  
- Usuario sin permisos para escribir retroalimentación sobre el niño seleccionado.  
- Desvinculación del terapeuta respecto al niño (acceso denegado).

####  Autor

Equipo de Desarrollo – ?
**Fecha**: ?


###  Caso de Uso: CU-12 - Gestión de Notificaciones del Sistema

| Campo             | Descripción |
|------------------|-------------|
| **ID**           | CU-12 |
| **Nombre**       | Gestión de Notificaciones del Sistema |
| **Actor(es)**    | Todos los usuarios (niño, padre/tutor, terapeuta) |
| **Tipo**         | Secundario |
| **Resumen**      | Este caso de uso permite al sistema enviar notificaciones automáticas a los usuarios para informar sobre nuevas actividades, mensajes, comentarios o eventos relevantes. |
| **Referencias**  | RQ-11 |
| **Precondiciones** | - El usuario debe haber iniciado sesión al menos una vez.<br>- Debe tener elementos pendientes o nuevos relacionados con su perfil. |
| **Postcondiciones** | - El usuario es informado oportunamente mediante una alerta visual o por correo (si está habilitado).<br>- Las notificaciones pueden marcarse como leídas. |

####  Flujo Principal

1. El sistema detecta un evento que requiere notificación (nuevo ejercicio, mensaje, comentario, etc.).  
2. Se genera automáticamente una notificación asociada al usuario destinatario.  
3. Al iniciar sesión, el usuario ve un icono o sección con notificaciones nuevas.  
4. El usuario accede al módulo de notificaciones.  
5. El sistema muestra el listado con fecha, tipo y breve descripción.  
6. El usuario selecciona una notificación para ver más detalles.  
7. El sistema marca la notificación como leída.

####  Flujos Alternativos

- **3A. El usuario ha habilitado notificaciones por correo**  
  - El sistema también envía la notificación al correo electrónico registrado.

- **5A. El usuario decide borrar una notificación**  
  - El sistema permite eliminarla del historial personal.

####  Excepciones

- Falla en el envío de correo.  
- Error en la generación de notificaciones.  
- Usuario con notificaciones deshabilitadas por configuración.

####  Autor

Equipo de Desarrollo – ?
**Fecha**: ?


###  Caso de Uso: CU-13 - Configuración de Perfil de Usuario

| Campo             | Descripción |
|------------------|-------------|
| **ID**           | CU-13 |
| **Nombre**       | Configuración de Perfil de Usuario |
| **Actor(es)**    | Todos los usuarios (niño, padre/tutor, terapeuta) |
| **Tipo**         | Secundario |
| **Resumen**      | Este caso de uso permite a los usuarios modificar sus datos personales, cambiar su contraseña, configurar preferencias del sistema y ajustar su información de contacto. |
| **Referencias**  | RQ-12 |
| **Precondiciones** | - El usuario debe haber iniciado sesión.<br>- Debe tener permisos para editar su perfil. |
| **Postcondiciones** | - La información actualizada queda registrada correctamente.<br>- El usuario puede ver reflejados sus cambios al instante. |

####  Flujo Principal

1. El usuario accede a la sección "Mi perfil" desde su panel principal.  
2. El sistema muestra un formulario con los datos actuales del usuario.  
3. El usuario edita uno o más campos (nombre, correo, contraseña, preferencias, etc.).  
4. El usuario guarda los cambios.  
5. El sistema valida la información (formato de correo, seguridad de contraseña, etc.).  
6. Si todo es correcto, guarda los cambios y notifica éxito.  
7. El usuario vuelve a su panel con los cambios aplicados.

####  Flujos Alternativos

- **4A. El usuario cancela los cambios**  
  - El sistema descarta la edición y vuelve al perfil sin alterar datos.

- **5A. Validación fallida**  
  - El sistema muestra mensajes de error e impide guardar hasta corregir.

####  Excepciones

- Error de conexión con la base de datos.  
- Fallo de sesión caducada al intentar guardar.  
- Cambios en correo que ya está registrado por otro usuario.

####  Autor

Equipo de Desarrollo – ? 
**Fecha**: ?


###  Caso de Uso: CU-14 - Recuperación de Contraseña

| Campo             | Descripción |
|------------------|-------------|
| **ID**           | CU-14 |
| **Nombre**       | Recuperación de Contraseña |
| **Actor(es)**    | Usuario registrado |
| **Tipo**         | Secundario |
| **Resumen**      | Este caso de uso permite a los usuarios recuperar el acceso a su cuenta en caso de haber olvidado su contraseña, mediante un proceso seguro de verificación por correo electrónico. |
| **Referencias**  | RQ-13 |
| **Precondiciones** | - El usuario debe haber estado previamente registrado.<br>- Debe tener acceso al correo electrónico asociado a su cuenta. |
| **Postcondiciones** | - El usuario recibe un enlace seguro para restablecer su contraseña.<br>- Puede ingresar al sistema con una nueva contraseña. |

####  Flujo Principal

1. El usuario accede a la opción "¿Olvidaste tu contraseña?" en la pantalla de inicio de sesión.  
2. El sistema solicita el correo electrónico registrado.  
3. El usuario introduce su correo y confirma.  
4. El sistema verifica si el correo existe en la base de datos.  
5. Si es válido, se envía un correo con un enlace de recuperación.  
6. El usuario accede al enlace desde su correo y es redirigido a un formulario de nueva contraseña.  
7. El usuario introduce y confirma la nueva contraseña.  
8. El sistema valida la seguridad de la nueva contraseña y la guarda.  
9. Se notifica al usuario que puede iniciar sesión con su nueva clave.

####  Flujos Alternativos

- **4A. Correo no registrado**  
  - El sistema informa al usuario que el correo no está vinculado a ninguna cuenta.

- **6A. Enlace expirado o inválido**  
  - El sistema solicita generar uno nuevo.

####  Excepciones

- Fallo al enviar el correo de recuperación.  
- Interrupción en el servidor de autenticación.  
- Intentos excesivos (sistema bloquea temporalmente para proteger contra abuso).

####  Autor

Equipo de Desarrollo – ? 
**Fecha**: ?


###  Caso de Uso: CU-15 - Administración de Usuarios

| Campo             | Descripción |
|------------------|-------------|
| **ID**           | CU-15 |
| **Nombre**       | Administración de Usuarios |
| **Actor(es)**    | Administrador |
| **Tipo**         | Principal |
| **Resumen**      | Este caso de uso permite al administrador gestionar las cuentas de todos los usuarios del sistema: creación, modificación, desactivación, y visualización de información relevante. |
| **Referencias**  | RQ-14 |
| **Precondiciones** | - El administrador debe haber iniciado sesión.<br>- Debe tener permisos activos para la gestión de cuentas. |
| **Postcondiciones** | - Los cambios realizados sobre usuarios se reflejan inmediatamente en el sistema.<br>- Se registra la actividad administrativa para auditoría. |

####  Flujo Principal

1. El administrador accede al módulo “Gestión de Usuarios”.  
2. El sistema muestra un listado con filtros (rol, estado, fecha de alta).  
3. El administrador puede:  
   a. Crear un nuevo usuario.  
   b. Editar información de un usuario existente.  
   c. Desactivar o eliminar una cuenta.  
   d. Restablecer contraseña.  
4. El sistema valida los datos ingresados.  
5. Se guarda la acción y se actualiza la lista.  
6. El sistema registra la operación en el historial de auditoría.

####  Flujos Alternativos

- **3A. Edición sin cambios**  
  - El sistema detecta que no hubo modificaciones y cancela el guardado.

- **3B. Creación de usuario con datos duplicados**  
  - El sistema notifica conflicto y solicita corrección.

####  Excepciones

- Error al guardar cambios en la base.  
- Usuario sin permisos suficientes.  
- Desconexión del sistema durante la operación.

####  Autor

Equipo de Desarrollo – ? 
**Fecha**: ?


<html>
<body>
<!--StartFragment--><html><head></head><body>
Campo | Tipo de Dato | Restricciones
-- | -- | --
id_usuario | INT | PRIMARY KEY, AUTO_INCREMENT
nombre | VARCHAR(100) |  
correo | VARCHAR(100) | UNIQUE, NOT NULL
contraseña_hash | VARCHAR(255) | NOT NULL
rol | ENUM | ('niño', 'padre', 'terapeuta', 'administrador'), NOT NULL
fecha_registro | DATETIME | DEFAULT CURRENT_TIMESTAMP
estado | BOOLEAN | DEFAULT TRUE

</body></html><!--EndFragment-->
</body>
</html>

# 🗂️ Diseño de Base de Datos

A continuación se describe el modelo de base de datos para el sistema de apoyo al diagnóstico y seguimiento de dislexia en niños.

---

## 🧑‍💼 Tabla: `Usuarios`

| Campo             | Tipo de Dato | Restricciones                                |
|------------------|--------------|----------------------------------------------|
| id_usuario       | INT          | PRIMARY KEY, AUTO_INCREMENT                  |
| nombre           | VARCHAR(100) |                                              |
| correo           | VARCHAR(100) | UNIQUE, NOT NULL                             |
| contraseña_hash  | VARCHAR(255) | NOT NULL                                     |
| rol              | ENUM         | ('niño', 'padre', 'terapeuta', 'administrador'), NOT NULL |
| fecha_registro   | DATETIME     | DEFAULT CURRENT_TIMESTAMP                    |
| estado           | BOOLEAN      | DEFAULT TRUE                                 |

---

## 👤 Tabla: `Perfiles`

| Campo           | Tipo de Dato | Restricciones                                |
|----------------|--------------|----------------------------------------------|
| id_perfil      | INT          | PRIMARY KEY, AUTO_INCREMENT                  |
| id_usuario     | INT          | FOREIGN KEY → Usuarios(id_usuario), NOT NULL |
| edad           | INT          |                                              |
| tipo_dislexia  | VARCHAR(100) |                                              |
| preferencias_ui| TEXT         |                                              |

---

## 👥 Tabla: `Niños_Terapeutas`

| Campo         | Tipo de Dato | Restricciones                                |
|---------------|--------------|----------------------------------------------|
| id_terapeuta  | INT          | FOREIGN KEY → Usuarios(id_usuario)           |
| id_niño       | INT          | FOREIGN KEY → Usuarios(id_usuario)           |
| PRIMARY KEY   | -            | (id_terapeuta, id_niño)                      |

---

## 📝 Tabla: `Ejercicios`

| Campo            | Tipo de Dato | Restricciones                                |
|------------------|--------------|----------------------------------------------|
| id_ejercicio     | INT          | PRIMARY KEY, AUTO_INCREMENT                  |
| id_niño          | INT          | FOREIGN KEY → Usuarios(id_usuario)           |
| id_terapeuta     | INT          | FOREIGN KEY → Usuarios(id_usuario)           |
| titulo           | VARCHAR(100) |                                              |
| instrucciones    | TEXT         |                                              |
| tipo_actividad   | VARCHAR(50)  |                                              |
| nivel_dificultad | VARCHAR(50)  |                                              |
| fecha_creacion   | DATETIME     | DEFAULT CURRENT_TIMESTAMP                    |
| fecha_limite     | DATE         |                                              |
| estado           | ENUM         | ('pendiente', 'completado') DEFAULT 'pendiente' |

---

## 📩 Tabla: `Respuestas_Ejercicio`

| Campo           | Tipo de Dato | Restricciones                                |
|-----------------|--------------|----------------------------------------------|
| id_respuesta    | INT          | PRIMARY KEY, AUTO_INCREMENT                  |
| id_ejercicio    | INT          | FOREIGN KEY → Ejercicios(id_ejercicio)       |
| id_niño         | INT          | FOREIGN KEY → Usuarios(id_usuario)           |
| respuesta_texto | TEXT         |                                              |
| fecha_respuesta | DATETIME     |                                              |
| resultado_json  | JSON         |                                              |

---

## 💬 Tabla: `Retroalimentaciones`

| Campo           | Tipo de Dato | Restricciones                                |
|-----------------|--------------|----------------------------------------------|
| id_feedback     | INT          | PRIMARY KEY, AUTO_INCREMENT                  |
| id_respuesta    | INT          | FOREIGN KEY → Respuestas_Ejercicio(id_respuesta) |
| id_terapeuta    | INT          | FOREIGN KEY → Usuarios(id_usuario)           |
| comentario      | TEXT         |                                              |
| fecha_comentario| DATETIME     | DEFAULT CURRENT_TIMESTAMP                    |
| publicado       | BOOLEAN      | DEFAULT TRUE                                 |

---

## 🖼️ Tabla: `Imagenes_Escritura`

| Campo           | Tipo de Dato | Restricciones                                |
|-----------------|--------------|----------------------------------------------|
| id_imagen       | INT          | PRIMARY KEY, AUTO_INCREMENT                  |
| id_niño         | INT          | FOREIGN KEY → Usuarios(id_usuario)           |
| ruta_archivo    | VARCHAR(255) |                                              |
| fecha_subida    | DATETIME     | DEFAULT CURRENT_TIMESTAMP                    |
| texto_extraido  | TEXT         |                                              |

---

## 🔔 Tabla: `Notificaciones`

| Campo           | Tipo de Dato | Restricciones                                |
|-----------------|--------------|----------------------------------------------|
| id_notificacion | INT          | PRIMARY KEY, AUTO_INCREMENT                  |
| id_usuario      | INT          | FOREIGN KEY → Usuarios(id_usuario)           |
| tipo            | VARCHAR(50)  |                                              |
| mensaje         | TEXT         |                                              |
| leída           | BOOLEAN      | DEFAULT FALSE                                |
| fecha_envio     | DATETIME     | DEFAULT CURRENT_TIMESTAMP                    |

---

## 🧾 Tabla: `Historial_Acciones`

| Campo            | Tipo de Dato | Restricciones                                |
|------------------|--------------|----------------------------------------------|
| id_log           | INT          | PRIMARY KEY, AUTO_INCREMENT                  |
| id_admin         | INT          | FOREIGN KEY → Usuarios(id_usuario)           |
| tipo_accion      | VARCHAR(50)  |                                              |
| entidad_afectada | VARCHAR(50)  |                                              |
| id_entidad       | INT          |                                              |
| descripcion      | TEXT         |                                              |
| fecha_accion     | DATETIME     | DEFAULT CURRENT_TIMESTAMP                    |





# Requerimientos Funcionales del Proyecto OCR - Dislexia

| Funcionalidad | Descripción | App | Modelo | Backend/BD |
|---------------|-------------|-----|--------|------------|
| **Usuarios** | Registro/Login | O | X | O  |
| Perfil del niño (edad, grado, etc.) | Datos básicos para contexto del análisis | O | X | O  |
| **Subida de imágenes** | Subir foto/escaneo desde PC o celular | O | X | O  |
| Tomar foto desde cámara móvil | Usando cámara del navegador | O | X | X |
| Historial de imágenes subidas | Listado de imágenes por usuario | O | X | O  |
| **Preprocesamiento** | Eliminación de ruido y fondo | X | O | X |
| Corrección trapezoidal/perspectiva | Normalización de la imagen | X | O | X |
| Segmentación de líneas/palabras | Separación para análisis OCR | X | O | X |
| **OCR** | Reconocimiento de texto manuscrito | X | O | X |
| Bounding boxes | Identificar palabras detectadas | X | O | X |
| Transcripción exacta (con errores) | Texto detectado tal cual está | X | O | O  |
| **Análisis** | Comparación con diccionario | X | O | X |
| Detección de errores comunes | Ej: b↔d, p↔q, omisiones | X | O | X |
| Métricas automáticas | % de errores, evolución temporal | X | O | O  |
| **Resultados** | Mostrar texto OCR resaltado (verde/rojo) | O | X | X |
| Gráficas de errores | Errores por tipo y frecuencia | O | X | O  |
| Reporte descargable | PDF/Excel con resultados | O | X | O  |
| **API / Integración** | API REST: recibe imágenes y devuelve JSON | X | X | O |
| Conexión App ↔ Modelo | Orquestación del flujo | X | X | O |
| **Gamificación** | Ejercicios de refuerzo según errores detectados | O | X | O  |

# Cuadro comparativo: Tecnologías de comunicación en sistemas distribuidos

| **Tecnología** | **¿Qué es?** | **Arquitectura** | **¿Para qué sirve?** | **¿Cómo funciona?** | **¿Cómo se aplica?** | **¿Dónde se aplica?** | **Ejemplo de uso** |
|----------------|--------------|------------------|----------------------|----------------------|-----------------------|-----------------------|---------------------|
| **Sockets** | Interfaces que permiten comunicación entre procesos a través de red. | Modelo cliente-servidor, conexión mediante direcciones IP y puertos. | Permiten el envío y recepción de datos entre aplicaciones. | Establecen conexión (TCP) o envían datagramas (UDP). | En aplicaciones que requieren comunicación directa. | Aplicaciones cliente-servidor, chat, juegos en línea. | Un chat en tiempo real que usa sockets TCP/IP. |
| **RPC (Remote Procedure Call)** | Mecanismo que permite a un programa ejecutar procedimientos en otra máquina como si fueran locales. | Basada en cliente-servidor con stub en ambos lados. | Facilita comunicación transparente entre procesos distribuidos. | El cliente invoca un procedimiento remoto, el sistema se encarga de la comunicación. | En sistemas que requieren modularidad y transparencia. | Middleware, servicios en la nube. | Llamar funciones de un servidor desde un programa cliente. |
| **RMI (Remote Method Invocation)** | Tecnología de Java que permite ejecutar métodos en objetos remotos. | Arquitectura orientada a objetos, con registro de objetos remotos. | Facilita la interacción entre aplicaciones distribuidas en Java. | El cliente invoca métodos de objetos ubicados en otra JVM. | Aplicaciones distribuidas en entornos Java. | Sistemas corporativos en Java. | Una aplicación de banca distribuida con clientes y servidores en Java. |
| **CORBA (Common Object Request Broker Architecture)** | Estándar de la OMG para comunicación entre objetos distribuidos heterogéneos. | Basada en ORB (Object Request Broker) que conecta objetos. | Permite interoperabilidad entre sistemas escritos en diferentes lenguajes. | ORB recibe peticiones y las dirige al objeto correspondiente. | En sistemas que requieren integración multiplataforma. | Telecomunicaciones, sistemas financieros. | Conectar un sistema en C++ con otro en Java mediante CORBA. |
| **DCOM (Distributed Component Object Model)** | Extensión de COM de Microsoft para comunicación de componentes distribuidos. | Modelo cliente-servidor con soporte a objetos distribuidos en Windows. | Permite que componentes de software interactúen a través de red. | Usa protocolos de Microsoft para invocar métodos remotos. | En aplicaciones Windows distribuidas. | Sistemas corporativos sobre Windows. | Integración de aplicaciones empresariales en Windows NT. |
| **EJB (Enterprise JavaBeans)** | Componentes de servidor de Java para aplicaciones empresariales. | Basada en contenedores dentro de servidores de aplicaciones Java EE. | Proporciona servicios de transacciones, seguridad, persistencia. | El contenedor gestiona la ejecución de los EJBs de forma transparente. | En desarrollo de aplicaciones empresariales robustas. | Sistemas bancarios, ERP, CRM. | Una aplicación bancaria con EJB para gestionar transacciones seguras. |



### Tabla – Partes macro y funcionalidades de los sistemas base que nutren nuestro proyecto  

| **Subsistema (Parte Macro)**        | **Funcionalidades Clave**                                                                 | **Sistema Fuente**                  |
|-------------------------------------|--------------------------------------------------------------------------------------------|--------------------------------------|
| **Gestión de Contenido Multimedia** | Almacenamiento y transmisión de video/audio, control de calidad, compresión y streaming.   | **Panopto**                         |
| **Captura y Digitalización**        | Escaneo de apuntes físicos, OCR para convertir imágenes en texto editable.                 | **Microsoft Lens**                   |
| **Organización de Notas**           | Clasificación, carpetas, etiquetas, búsquedas rápidas, sincronización en la nube.          | **Microsoft OneNote**                |
| **Análisis Inteligente**            | Procesamiento de datos, IA para reconocimiento (texto, voz, patrones), generación de reportes. | **Iris**                         |
| **Infraestructura Distribuida**     | Servidores en la

### Tabla – Partes macro y funcionalidades de los sistemas base que nutren nuestro proyecto  

| **Subsistema (Parte Macro)**        | **Funcionalidades Clave**                                                                 | **Sistema Fuente**                  |
|-------------------------------------|--------------------------------------------------------------------------------------------|--------------------------------------|
| **Gestión de Contenido Multimedia** | Almacenamiento y transmisión de video/audio, control de calidad, compresión y streaming.   | **Panopto**                         |
| **Captura y Digitalización**        | Escaneo de apuntes físicos, OCR para convertir imágenes en texto editable.                 | **Microsoft Lens**                   |
| **Organización de Notas**           | Clasificación, carpetas, etiquetas, búsquedas rápidas, sincronización en la nube.          | **Microsoft OneNote**                |
| **Análisis Inteligente**            | Procesamiento de datos, IA para reconocimiento (texto, voz, patrones), generación de reportes. | **Iris**                         |
| **Infraestructura Distribuida**     | Servidores en la nube, balanceo de carga, tolerancia a fallos, escalabilidad.              | **Panopto** y **Microsoft**          |
| **Gestión de Archivos Digitales**   | Subida, clasificación, búsqueda de apuntes, materiales académicos y multimedia.            | **Panopto** y **OneNote**            |
| **Monitoreo y Métricas**            | Registro de actividades, estadísticas de uso, seguimiento de aprendizaje y patrones.       | **Iris** y **Panopto**               |


### Tabla – Partes no macro y funcionalidades de apoyo en los sistemas base  

| **Subsistema (No Macro)**           | **Funcionalidades de Apoyo**                                                             | **Sistema Fuente**          |
|-------------------------------------|------------------------------------------------------------------------------------------|-----------------------------|
| **Autenticación y Control de Acceso** | Gestión de usuarios, inicio de sesión seguro, permisos y roles.                          | Microsoft, Panopto, Iris    |
| **Interfaz de Usuario**             | Visualización de apuntes, reproductor de video, paneles interactivos.                    | Panopto, OneNote, Iris      |
| **Sincronización y Backup**         | Copias de seguridad automáticas, sincronización en la nube, acceso multiplataforma.      | Microsoft OneNote, Panopto  |
| **Integraciones Externas**          | Conexión con LMS, correo institucional, calendarios, otras apps educativas.              | Panopto, Microsoft          |
| **Red de Comunicación**             | Protocolos de transmisión de datos, streaming en tiempo real, comunicación entre nodos.  | Panopto, Iris               |
| **Seguridad y Cifrado**             | Protección de datos, cifrado en tránsito y en reposo, cumplimiento de normativas.        | Microsoft, Panopto, Iris    |
| **Soporte Técnico y Escalabilidad** | Monitoreo de servidores, mantenimiento, escalado según demanda de usuarios.              | Microsoft Azure, Panopto    |

| **Característica**       | **TCP**                                    | **UDP**                          |
| ------------------------- | ------------------------------------------ | -------------------------------- |
| Tipo de comunicación      | Orientada a la conexión                    | Sin conexión                     |
| Fiabilidad                | Alta (garantiza entrega y orden)           | Baja (no garantiza entrega)      |
| Velocidad                 | Menor, por la verificación y control       | Mayor, por su simplicidad        |
| Uso típico                | Transferencia de archivos, web, correo     | Streaming, VoIP, videojuegos     |
| Control de errores        | Sí                                         | No                               |
| Orden de los datos        | Garantizado                                | No garantizado                   |


| Herramienta        | URL Oficial                                                             | Licenciamiento                     | Entorno de Trabajo                                   | Bondades Principales                                                                                  | Aplicaciones Típicas                                                                            |
|--------------------|-------------------------------------------------------------------------|------------------------------------|------------------------------------------------------|--------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|
| **WEKA**           | https://www.cs.waikato.ac.nz/ml/weka                                   | GPL – Software libre               | Aplicación de escritorio basada en Java             | Amplia colección de algoritmos; interfaz intuitiva; ideal para aprender ML sin programar             | Educación, prototipado rápido, clasificación, clustering, reglas de asociación                   |
| **Orange**         | https://orange.biolab.si                                                | GPL – Software libre               | Entorno visual con módulos (widgets)                | Flujos de trabajo visuales; minería de texto; clustering; excelente para análisis exploratorio        | Docencia, minería de texto, análisis visual, segmentación                                       |
| **KNIME**          | https://www.knime.com                                                   | Código abierto (GPL + complementos)| Plataforma visual basada en flujos                  | Integración con Python/R; escalable; fuerte para uso empresarial                                     | Analítica corporativa, automatización de flujos, ciencia de datos aplicada                      |
| **RapidMiner**     | https://rapidminer.com                                                  | Freemium + versión comercial        | Plataforma visual tipo “arrastrar y soltar”         | Profesional; extensa biblioteca de operadores; modelos avanzados                                     | Modelos predictivos empresariales, clasificación, segmentación                                  |
| **Python**         | https://www.python.org                                                  | Open Source (PSF License)          | Lenguaje + Jupyter Notebooks + IDEs                 | Ecosistema enorme (Pandas, Scikit-learn, TensorFlow); flexible; escalable                             | Modelos avanzados, deep learning, automatización, minería a gran escala                         |
| **R / RStudio**    | https://www.r-project.org / https://posit.co/products/open-source/rstudio| GPL – Software libre               | Lenguaje estadístico + IDE RStudio                  | Potente para estadística; excelente visualización; bibliotecas como caret, tidyverse, forecast       | Investigación, análisis estadístico, series de tiempo, modelos predictivos                     |
| **Google Analytics**| https://analytics.google.com                                           | Gratuito                           | Plataforma web                                      | Segmentación de usuarios; análisis de comportamiento; métricas automáticas; conexión con BigQuery     | Marketing digital, análisis de tráfico, predicciones básicas basadas en patrones               |
| **Tableau Public** | https://public.tableau.com                                              | Gratuito (versión pública)         | Plataforma de visualización                         | Dashboards de alta calidad; ideal para presentar resultados; múltiples conectores                     | Visualización de minería de datos, reportes ejecutivos, BI                                      |
| **Power BI**       | https://powerbi.microsoft.com                                           | Gratuito (Desktop) + planes Pro     | Escritorio + nube                                   | Integración con Microsoft; paneles interactivos; permite insertar modelos de Python y R              | Inteligencia de negocios, reportes corporativos, integración con modelos predictivos            |

| Tipo de pruebas                    | Descripción                                                                                                           | Evidencia esperada                                                                                |
| ---------------------------------- | --------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| Pruebas Funcionales(Unitaria)      | (verifica que todos los formularios botones funciones (mirar cuales son))                                             | (check list de funcionalidads)                                                                    |
| Pruebas de integracion             | (verifican la comunicación entre los modulos Ej:API)                                                                  | Informe de integracion continua (deben estar los logs de las pruebas automaticas que se realicen) |
| Pruebas de usabilidad              | (UX-UI: evaluan la experiencia de usuario, la accesibilidad y la navegacion)                                          | Capturas de modulos funcionales                                                                   |
| Pruebas de rendimiento             | (Se mide el tiempo de carga el consumo de memoria, duracion de la bateria, tiempos de respuesta Ej: Android profiler) |                                                                                                   |
| Pruebas de compativilidad          | (verificacion de distintos navegadores)                                                                               | Capturas en diferentes navegadores y diferentes resoluciones con las verciones del navegador      |
| Pruebas de seguridad               | validacioin de cifrado, tokens, permisos y API seguras                                                                | Informe de vulnerabilidades Ej: OWASP, MOBILETOP10                                                |
| Pruebas de intalacion y despliegue | Validacion de despliegue                                                                                              | Guia de instalacion + checklist de despliegue                                                     |
| Pruebas de rendimiento y carga     | Miden tiempo de respuesta del servidor y la velocidad de carga.(que servicios de nube se utilizaron Ej: S3)           | reporte light house o GT Metrix                                                                   |
| Pruebas de seguridad en la web     | validan vulneravilidades(inyecciones xss)                                                                             | informes de resltados de herramientas zap, bulp suit                                              |
| Pruebas de SEO y accesibilidad     | Se comprueba la indesaccion Y meticas                                                                                 | reporte SEO WCAG                                                                                  |
| Pruebas de despliegue y backup     | Validacion de migracion y restauracion de la web                                                                      |                                                                                                   |



| Tipo de pruebas                     | Descripción                                                                                                                     | Evidencia esperada                                                                                 |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| Pruebas Funcionales (Unitarias)     | Verifican que cada formulario, botón y módulo cumplan correctamente con la funcionalidad esperada.                             | Checklist de funcionalidades aprobadas + capturas de ejecución.                                   |
| Pruebas de Integración              | Validan la comunicación correcta entre los módulos del sistema, por ejemplo, interacción Frontend–API.                         | Informe de integración continua, incluyendo logs de pruebas automáticas ejecutadas.               |
| Pruebas de Usabilidad               | Evalúan la experiencia del usuario (UX/UI), accesibilidad, facilidad de navegación y comprensión de la interfaz.               | Capturas de los módulos funcionales y resultados de pruebas de usabilidad.                       |
| Pruebas de Rendimiento              | Miden tiempos de carga, consumo de recursos, estabilidad bajo uso prolongado y tiempos de respuesta del sistema.              | Reporte de herramientas de análisis de rendimiento (por ej. Chrome Performance Profiler).         |
| Pruebas de Compatibilidad           | Verifican que el sitio funcione correctamente en distintos navegadores, versiones y resoluciones de pantalla.                  | Capturas en diferentes navegadores, dispositivos y resoluciones indicando versiones utilizadas.    |
| Pruebas de Seguridad                | Validan el cifrado, manejo de tokens, permisos, autenticación y protección de las API.                                        | Informe de vulnerabilidades (ej. OWASP Top 10).                                                    |
| Pruebas de Instalación y Despliegue | Verifican que el proceso de despliegue funcione correctamente, incluyendo configuración, rutas y dependencias.                | Guía de instalación + checklist de despliegue completado.                                          |
| Pruebas de Rendimiento y Carga      | Miden la capacidad del servidor bajo carga, el tiempo de respuesta y velocidad con usuarios simultáneos.                      | Reportes de Lighthouse o GTmetrix de tiempos de carga y rendimiento.                              |
| Pruebas de Seguridad Web            | Detectan vulnerabilidades comunes como XSS, CSRF, inyecciones y errores de configuración.                                     | Informes generados por herramientas como OWASP ZAP o Burp Suite.                                  |
| Pruebas de SEO y Accesibilidad      | Validan la indexación, metadatos, estructura del HTML y cumplimiento de métricas de accesibilidad.                            | Reportes SEO y WCAG generados por Lighthouse u otra herramienta.                                  |
| Pruebas de Despliegue y Backup      | Verifican la correcta migración, respaldo y restauración del sistema en caso de fallo.                                        | Reporte de migración y restauración + evidencias de backups funcionales.                          |
























| No. | Tipo de prueba | Descricion deñ casp                              | Pasos de ejecucion                                                                   | Evidencia esperada                                         | Estado    |
| --- | -------------- | ------------------------------------------------ | ------------------------------------------------------------------------------------ | ---------------------------------------------------------- | --------- |
| 1   | Funcional      | Verificar carga de página principal              | 1\. Abrir la URL principal. 2. Esperar carga.                                        | Se muestra el título y estructura principal sin errores.   | Pendiente |
| 2   | Funcional      | Verificar navegación entre secciones             | 1\. Clic en enlaces del menú. 2. Revisar cambio de sección.                          | La URL cambia y carga el contenido correcto.               | Pendiente |
| 3   | Funcional      | Probar funcionamiento del botón “Iniciar Test”   | 1\. Entrar a la página principal. 2. Clic en “Iniciar Test”.                         | Carga la pantalla del test sin errores.                    | Pendiente |
| 4   | UI/UX          | Verificar responsividad en móvil                 | 1\. Abrir DevTools. 2. Probar con resoluciones de móvil.                             | Elementos no se superponen y mantienen legibilidad.        | Pendiente |
| 5   | UI/UX          | Verificar estados hover y foco de botones        | 1\. Pasar cursor por los botones. 2. Usar TAB para foco.                             | Botones cambian de estilo indicando interacción.           | Pendiente |
| 6   | Rendimiento    | Evaluar LCP con Lighthouse                       | 1\. Abrir DevTools. 2. Ejecutar auditoría Lighthouse.                                | LCP menor a 2.5s o según estándar definido.                | Pendiente |
| 7   | Rendimiento    | Probar CLS con Lighthouse                        | 1\. Ejecutar auditoría.                                                              | CLS < 0.1.                                                 | Pendiente |
| 8   | Rendimiento    | Simular red lenta y evaluar carga                | 1\. Network → Throttling Slow 3G. 2. Refrescar.                                      | Página aún cargable y funcional.                           | Pendiente |
| 9   | Funcional      | Registro: creación de usuario nuevo              | 1\. Ir a /register. 2. Llenar campos válidos. 3. Enviar formulario.                  | Usuario creado correctamente y mensaje de éxito.           | Pendiente |
| 10  | Funcional      | Registro: validaciones de campos                 | 1\. Enviar formulario vacío. 2. Introducir correo inválido. 3. Contraseña corta.     | Deben aparecer mensajes de error específicos.              | Pendiente |
| 11  | Funcional      | Registro: evitar duplicados                      | 1\. Registrar un correo ya existente.                                                | Mensaje de error “usuario ya existe” o equivalente.        | Pendiente |
| 12  | Base de datos  | Verificar inserción correcta en la BD            | 1\. Realizar registro válido. 2. Revisar base de datos.                              | El usuario aparece en la tabla correspondiente.            | Pendiente |
| 13  | Base de datos  | Integridad de datos al registrar                 | 1\. Registrar usuario. 2. Revisar campos: email, fecha, UID.                         | Los campos se almacenan completos y sin valores nulos.     | Pendiente |
| 14  | Funcional      | Login: inicio de sesión con credenciales válidas | 1\. Ir a /login. 2. Ingresar correo y contraseña correctos.                          | Redirección a dashboard o pantalla principal del usuario.  | Pendiente |
| 15  | Funcional      | Login: credenciales incorrectas                  | 1\. Ir a /login. 2. Ingresar contraseña incorrecta.                                  | Mensaje de error: “Credenciales inválidas”.                | Pendiente |
| 16  | Funcional      | Login: usuario no registrado                     | 1\. Introducir correo que no existe en la base.                                      | Mensaje de error indicando que el usuario no se encuentra. | Pendiente |
| 17  | Funcional      | Login: campos obligatorios                       | 1\. Dejar correo y contraseña vacíos. 2. Enviar formulario.                          | Deben aparecer mensajes: “Campo requerido”.                | Pendiente |
| 18  | Seguridad      | Evitar acceso sin login a rutas protegidas       | 1\. Intentar acceder directamente a /dashboard sin iniciar sesión.                   | Debe redirigir a /login.                                   | Pendiente |
| 19  | Seguridad      | Session / token correcto luego de login          | 1\. Iniciar sesión. 2. Revisar almacenamiento local/cookies.                         | Se genera token/session válida y segura.                   | Pendiente |
| 20  | Seguridad      | Logout elimina sesión                            | 1\. Iniciar sesión. 2. Dar clic en “Cerrar sesión”. 3. Intentar volver a /dashboard. | El usuario ya no puede acceder; sesión eliminada.          | Pendiente |

| Factor      | Descripción                                                                                                                                     | Oportunidad/Proyecto                           |
| ----------- | ----------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------- |
| Político    | Ley Dislexia 2022, Circular MEN 020/2022 exigen cribado accesible [](https://disfam.org/portada/colombia-aprueba-su-ley-nacional-de-dislexia/)​ | Cumplimiento normativo vía web gratuita        |
| Económico   | Costos privados altos ($70k-150k COP); 65% familias bajas ingresos sin acceso [](https://www.doctoralia.co/enfermedades/dislexia/bogota)​       | Reducción barreras con modelo freemium         |
| Social      | Estigma + deserción 45% universitarios por DEA [](http://www.scielo.org.co/scielo.php?script=sci_arttext&pid=S0123-12942013000300004)​          | Sensibilización integrada en plataforma        |
| Tecnológico | 85% cobertura web Bogotá; IA disponible (no local) [](https://www.changedyslexia.org/)​                                                         | Adaptación React/Supabase superior a Dytective |
| Ecológico   | Bajo impacto (cloud eficiente vs. impresiones evaluaciones)                                                                                     | Sostenibilidad digital                         |
| Legal       | Sentencia T-083/25 obliga apoyos superiores [](https://www.corteconstitucional.gov.co/relatoria/2025/t-083-25.htm)​                             | Alineación con derechos mínimos                |

| **Norma**                                     | **Contenido**                                                                                                                                                                                                                                                              | **Vigente**             |
| --------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------- |
| **Artículo 69 de la Constitución de 1991**    | Se garantiza la autonomía universitaria, donde las universidades podrán regirse por sus propios estatutos, de acuerdo con la ley. La ley establece un régimen especial para las universidades del Estado.                                                                  | Sí                      |
| **Ley 115 de 1994**                           | La educación es un proceso de formación permanente, personal, cultural y social que se fundamenta en una concepción integral de la persona humana, de su dignidad, de sus derechos y de sus deberes.                                                                       | Sí                      |
| **Ley 1098 del 2006, artículo 44, numeral 8** | Coordinar los apoyos pedagógicos, terapéuticos y tecnológicos necesarios para el acceso y la integración educativa del niño, niña o adolescente con discapacidad.                                                                                                          | Sí                      |
| **Ley 1752 de 2015**                          | Cualquier distinción, exclusión o restricción por motivos de discapacidad que tenga el propósito o el efecto de obstaculizar o dejar sin efecto el reconocimiento, goce o ejercicio, en igualdad de condiciones, de todos los derechos humanos y libertades fundamentales. | Sí                      |
| **Proyecto de ley 1098 del 2017**             | “Por medio del cual se crea la ley de inclusión educativa para las personas con dislexia, trastorno por déficit de atención con hiperactividad –TDAH– y otras dificultades de aprendizaje”.                                                                                | Tercer debate en cámara |

| Edad Grupo | Ejercicios Específicos                                        | Patrones Detectados                                         | Score Riesgo |
| ---------- | ------------------------------------------------------------- | ----------------------------------------------------------- | ------------ |
| 7-12 años  | Lectura palabras fonéticas, inversión b/d/p/q, fluidez <60ppm | Sustituciones (gato=capo), omisiones silábicas              | Alto: >80pts |
| 13-18 años | Comprensión inferencial, velocidad lectura académica          | Errores ortográficos complejos, relecturas excesivas        | Alto: >75pts |
| 19-45 años | Escritura narrativa profesional, correos complejos            | Inversión números/secuencias, fluidez <120ppm textos densos | Alto: >70pts |