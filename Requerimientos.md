## Requerimientos

## **Requerimientos**

| **Código** | **Descripción** | **Rol Responsable** | **Usuario Funcional** |
|------------|-----------------|---------------------|------------------------|
| **RQ-01** | **Autenticación de Usuarios**: El sistema debe permitir a los usuarios registrarse, iniciar sesión y gestionar su cuenta para acceder a las funcionalidades de la plataforma. Debe incluir validación de correo y contraseñas seguras, así como la opción de recuperación de contraseña. | @stfanym | Usuario (Padre/Docente/Especialista) |
| **RQ-02** | **Base de Datos Segura**: Se debe implementar una base de datos para almacenar credenciales, imágenes cargadas, resultados de análisis, historiales y reportes. Debe garantizar la integridad y confidencialidad de la información, con encriptación y copias de seguridad. | @juanfelipedg | Usuario |
| **RQ-03** | **Carga de Imágenes**: El sistema debe permitir cargar fotografías o escaneos de texto manuscrito en formatos JPG, PNG o PDF, con un tamaño máximo de 10MB. En caso de error, debe mostrar mensajes claros y sugerencias para corregirlo. | @juansebastiandg | Usuario |
| **RQ-04** | **Procesamiento OCR**: El sistema debe extraer texto manuscrito mediante un modelo OCR optimizado para escritura infantil. Debe garantizar al menos un 85% de precisión inicial y manejar diferentes caligrafías. | @juanfelipedg | Usuario |
| **RQ-05** | **Análisis de Patrones**: El sistema debe identificar indicadores comunes de dislexia (omisiones, inversiones, confusiones) y generar un diagnóstico preliminar con base en métricas configuradas. | @juanfelipedg | Usuario/Especialista |
| **RQ-06** | **Visualización de Resultados**: El usuario debe poder ver los textos reconocidos, errores detectados y métricas clave en un panel claro y visual. | @stfanym | Usuario |
| **RQ-07** | **Generación de Reportes**: La aplicación debe generar reportes en PDF que incluyan el texto procesado, errores resaltados y recomendaciones básicas, descargables y enviables por correo. | @juansebastiandg | Usuario/Especialista |
| **RQ-08** | **Historial y Seguimiento**: El sistema debe permitir a los usuarios acceder a un historial de análisis anteriores, con fechas, resultados y evolución del progreso. | @stfanym | Usuario/Especialista |
| **RQ-09** | **Interfaz Intuitiva**: La interfaz debe ser clara, amigable y adaptable a dispositivos móviles y de escritorio, con accesibilidad para usuarios con necesidades especiales. | @juansebastiandg | Usuario |
| **RQ-10** | **Infraestructura en la Nube**: La plataforma debe desplegarse en AWS usando servicios como S3 (almacenamiento de imágenes), EC2 (servidor backend), RDS (base de datos relacional) y API Gateway para la comunicación entre módulos. | @juanfelipedg | Administrador/Técnico |
| **RQ-11** | **Seguridad y Cumplimiento**: Todo el sistema debe cumplir con buenas prácticas de seguridad, incluyendo HTTPS, autenticación JWT, y control de acceso a los datos, protegiendo la información sensible de menores. | @juansebastiandg | Administrador |
| **RQ-12** | **Integración del Modelo de IA**: El sistema debe contar con endpoints para enviar imágenes al modelo de detección de dislexia y recibir los análisis en tiempo real. | @juanfelipedg | Usuario/Administrador |
