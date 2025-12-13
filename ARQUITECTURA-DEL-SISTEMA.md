# Arquitectura del Sistema – Inmotech

El diagrama de arquitectura representa la estructura general del sistema Inmotech y la interacción entre sus componentes principales, incluyendo el cliente web, el servidor de la aplicación, la base de datos y los servicios externos.

## 1. Cliente (PC del Usuario)

El usuario accede al sistema desde un equipo personal a través de:

- **Navegador web**, desde el cual interactúa con la aplicación.
- **Conexión a Internet**, que permite la comunicación con el servidor.

## 2. Servidor Web / Aplicación

Es el núcleo del sistema y se encarga de procesar las solicitudes del usuario. Incluye:

- **Servidor HTTP (Apache)** para la recepción y respuesta de solicitudes HTTP/HTTPS.
- **Lógica de la aplicación**, que gestiona las funcionalidades del sistema.
- **Interfaz de base de datos**, que permite la comunicación con el motor de datos.
- **Servidor de imágenes / servicio externo (ej. Flickr)** para la gestión de recursos gráficos.
- **Integración con servicios externos**, como la API de **Google Maps** para funciones de geolocalización.

## 3. Servidor de Base de Datos

Componente dedicado al almacenamiento y gestión de la información del sistema:

- **Motor de base de datos** (MySQL).
- **Almacenamiento en la nube (Azure Storage)** para archivos, respaldos y recursos adicionales.

## 4. Comunicación entre Componentes

- El **cliente** se comunica directamente con el **servidor web**.
- El **servidor web** realiza operaciones de lectura y escritura en la **base de datos**.
- Los **servicios externos** se integran mediante **APIs**, según la funcionalidad requerida.


Esta arquitectura permite una separación clara de responsabilidades, facilita la escalabilidad del sistema y soporta la integración con servicios externos.  
<img width="997" height="468" alt="image" src="https://github.com/user-attachments/assets/34d4604d-12ae-4e6d-acdc-331743dbf2bc" />

