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
| **Criterios de Aceptación** | - El procesamiento debe completarse en menos de 5 minutos para archivos de hasta 5 minutos de duración. <br> - El sistema debe mostrar un indicador de progreso durante el procesamiento. <br> - El usuario debe poder cancelar el procesamiento en cualquier momento. <br> - El sistema debe notificar al usuario si el procesamiento falla. |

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

| **ID**    | HU008                                                   |
|-----------|----------------------------------------------------------|
| **Nombre**| Interfaz de Usuario                                      |
| **Descripción** | Como usuario, quiero una interfaz intuitiva que me guíe fácilmente a través del proceso de separación. |
| **Criterios de Aceptación** | - La interfaz debe ser fácil de navegar con indicaciones claras en cada paso. <br> - La interfaz debe utilizar colores y tipografías que faciliten la lectura. <br> - La interfaz debe ser coherente y accesible en todos los dispositivos soportados. |

| **ID**    | HU009                                                   |
|-----------|----------------------------------------------------------|
| **Nombre**| Compatibilidad en Dispositivos                           |
| **Descripción** | Como usuario, quiero que la aplicación funcione en mi dispositivo Android o iOS sin problemas. |
| **Criterios de Aceptación** | - La aplicación debe ser compatible con las versiones más comunes de Android e iOS. <br> - La aplicación debe funcionar sin errores en la mayoría de los dispositivos testeados. |
