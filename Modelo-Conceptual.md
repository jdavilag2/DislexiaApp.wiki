## Modelo Conceptual ##
![Captura de pantalla 2024-08-16 a la(s) 11 10 10 a  m](https://github.com/user-attachments/assets/ad1acd96-20b4-4043-96aa-daa05622d084)

## Diagrama de Modelo Conceptual para TrackSplitter

### Componentes Principales

- **Usuario**
  - Atributos: ID de Usuario, Nombre, Correo Electrónico

- **Canción**
  - Atributos: ID de Canción, Título, Artista, Álbum, Duración (Minutos), Duración (Segundos), Formato

- **Separación**
  - Atributos: ID de Separación, Tipo (Voces, Instrumentos), Fecha de Procesamiento

- **Resultado**
  - Atributos: ID de Resultado, Formato de Archivo, Ruta de Archivo, Calidad

### Relaciones

- **Usuario tiene Canción (Carga)**
  - Un Usuario puede cargar varias Canciones.
  - Una Canción pertenece a un único Usuario.

- **Canción tiene Separación**
  - Una Canción puede tener múltiples Separaciones (voces, instrumentos, etc.).
  - Cada Separación está asociada a una única Canción.

- **Separación genera Resultado**
  - Cada Separación produce un Resultado.
  - Un Resultado está asociado a una única Separación.

### Descripción de las Relaciones

- **Carga**: Un Usuario carga una Canción en la aplicación.
- **Procesamiento**: La Canción seleccionada por el Usuario pasa por un proceso de Separación, en el que se elige separar voces o instrumentos.
- **Resultado**: El resultado del procesamiento es un archivo separado (voces o instrumentos) que el Usuario puede guardar o compartir..

