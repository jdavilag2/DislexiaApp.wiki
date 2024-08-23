
| **ID** | **HU001**                                              |
|--------|--------------------------------------------------------|
| **Nombre**            | Registro de Usuario                                  |
| **Descripción**       | Como usuario, quiero poder registrarme en la aplicación para acceder a sus funciones personalizadas. |
| **Criterios de Aceptación** | - El sistema debe requerir un correo electrónico y contraseña válidos para el registro.<br>- El sistema debe enviar un correo de verificación tras el registro.<br>- El sistema debe informar al usuario si el correo ya está en uso. |

| **ID** | **HU002**                                              |
|--------|--------------------------------------------------------|
| **Nombre**            | Inicio de Sesión                                     |
| **Descripción**       | Como usuario, quiero iniciar sesión en la aplicación para acceder a mis datos guardados. |
| **Criterios de Aceptación** | - El sistema debe requerir un correo electrónico y contraseña válidos.<br>- El sistema debe mostrar un mensaje de error si las credenciales no son correctas.<br>- El sistema debe permitir la recuperación de la contraseña en caso de olvido. |


| **ID**    | HU001                                                   |
|-----------|----------------------------------------------------------|
| **Nombre**| Registro y Autenticación de Usuarios                     |
| **Descripción** | Como usuario, quiero registrarme y autenticarme en la aplicación para acceder a todas sus funcionalidades. |
| **Criterios de Aceptación** | - El correo electrónico debe ser válido y único. <br> - La contraseña debe tener un mínimo de 8 caracteres, incluyendo letras y números. <br> - El sistema debe enviar un correo de verificación tras el registro. <br> - Debe existir un mecanismo para recuperar la contraseña. <br> - El sistema debe bloquear la cuenta tras 5 intentos fallidos. |

| **ID**    | HU002                                                   |
|-----------|----------------------------------------------------------|
| **Nombre**| Carga de Canciones                                       |
| **Descripción** | Como usuario, quiero cargar canciones en la aplicación para procesarlas. |
| **Criterios de Aceptación** | - Debe soportar archivos en formato MP3, WAV y AAC. <br> - El archivo debe tener un tamaño máximo de 100MB. <br> - El sistema debe notificar al usuario si el formato de archivo no es compatible. <br> - El sistema debe validar que el archivo no esté vacío o corrupto. <br> - El sistema debe mostrar un indicador de carga durante la subida. |

| **ID**    | HU003                                                   |
|-----------|----------------------------------------------------------|
| **Nombre**| Selección del Tipo de Separación                         |
| **Descripción** | Como usuario, quiero seleccionar el tipo de separación (voces o instrumentos) para procesar la canción. |
| **Criterios de Aceptación** | - Debe existir una opción clara para elegir entre separar voces o instrumentos. <br> - El sistema debe recordar la selección si el usuario decide procesar otra canción de inmediato. <br> - La opción seleccionada debe ser visible y modificable antes de iniciar el procesamiento. |

| **ID**    | HU004                                                   |
|-----------|----------------------------------------------------------|
| **Nombre**| Procesamiento de la Canción                              |
| **Descripción** | Como usuario, quiero que la aplicación procese la canción seleccionada para separar voces o instrumentos. |
| **Criterios de Aceptación** | - El sistema debe mostrar un indicador de progreso durante el procesamiento. <br> - El usuario debe poder cancelar el procesamiento en cualquier momento. <br> - El sistema debe notificar al usuario si el procesamiento falla. |

| **ID**    | HU005                                                   |
|-----------|----------------------------------------------------------|
| **Nombre**| Reproducción del Resultado                               |
| **Descripción** | Como usuario, quiero reproducir el resultado del procesamiento directamente en la aplicación. |
| **Criterios de Aceptación** | - Los controles de reproducción deben incluir reproducir, pausar y detener. <br> - Debe mostrar detalles del archivo procesado, como nombre, duración y tipo de separación realizada. <br> - El sistema debe notificar al usuario si el archivo no se puede reproducir debido a un error. |

| **ID**    | HU006                                                   |
|-----------|----------------------------------------------------------|
| **Nombre**| Guardar y Compartir Resultados                           |
| **Descripción** | Como usuario, quiero guardar y compartir el archivo procesado en mi dispositivo o redes sociales. |
| **Criterios de Aceptación** | - Debe permitir guardar el archivo en formato MP3 o WAV. <br> - Debe integrarse con plataformas como WhatsApp, Facebook e Instagram para compartir el archivo. <br> - El sistema debe validar que el archivo guardado no esté vacío o corrupto. <br> - Debe permitir renombrar el archivo antes de guardarlo o compartirlo. |

| **ID**    | HU007                                                   |
|-----------|----------------------------------------------------------|
| **Nombre**| Gestión de Archivos                                      |
| **Descripción** | Como usuario, quiero gestionar (eliminar, renombrar) mis archivos procesados dentro de la aplicación. |
| **Criterios de Aceptación** | - Debe permitir ver todos los archivos procesados en una interfaz de gestión. <br> - Debe permitir la eliminación múltiple de archivos con confirmación previa. <br> - El sistema debe advertir al usuario si intenta eliminar un archivo que está en uso. <br> - Debe permitir renombrar archivos con validación para evitar duplicados. |

