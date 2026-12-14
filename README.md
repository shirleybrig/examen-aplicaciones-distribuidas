# Sistema distribuido para la gestión de países

## 1. Descripción del proyecto

En este proyecto desarrollé una aplicación distribuida que permite administrar información de diferentes países desde una página web. Para realizarlo utilicé Docker, Node.js, React y MySQL, integrando cada tecnología para que los componentes puedan trabajar de manera conjunta.

La aplicación permite registrar nuevos países, consultar la información guardada, modificar datos y eliminar registros cuando sea necesario.

## 2. Herramientas y tecnologías utilizadas

Para construir la aplicación trabajé con las siguientes herramientas:

- **Docker y Docker Compose:** para crear y administrar los contenedores del proyecto.
- **Node.js y Express:** para desarrollar el servidor y las funciones de la API.
- **MySQL:** para almacenar la información de los países.
- **Knex y Objection.js:** para facilitar el trabajo con la base de datos.
- **React y Vite:** para construir la interfaz que utiliza el usuario.
- **Joi:** para comprobar que los datos ingresados cumplan con las validaciones establecidas.

## 3. Organización de la aplicación

La aplicación está dividida en varios componentes que cumplen funciones diferentes:

- **Frontend:** es la parte visual desde donde se pueden consultar y administrar los países.
- **Backend:** recibe las solicitudes de la interfaz, procesa la información y se comunica con la base de datos.
- **Base de datos:** almacena los registros para que puedan consultarse y mantenerse disponibles.

Estos componentes se ejecutan mediante Docker Compose y se comunican a través de una red interna.

## 4. Funcionalidades desarrolladas

Durante el desarrollo implementé las siguientes funciones:

- Mostrar los países registrados en la base de datos.
- Agregar nuevos países mediante un formulario.
- Modificar la información de un país existente.
- Eliminar registros.
- Validar los campos antes de enviar la información.
- Consultar el estado de funcionamiento del backend y la conexión con MySQL.

## 5. Endpoints de la API

Para comunicar el frontend con el backend se desarrollaron los siguientes endpoints:

| Método | Endpoint | Descripción |
|---|---|---|
| GET | /api | Muestra un mensaje de bienvenida. |
| GET | /api/salud | Permite comprobar el estado de los servicios. |
| GET | /api/pais | Consulta todos los países. |
| GET | /api/pais/:id | Busca un país por su identificador. |
| POST | /api/pais | Registra un nuevo país. |
| PUT | /api/pais/:id | Actualiza los datos de un país. |
| DELETE | /api/pais/:id | Elimina un país. |

## 6. Cómo ejecutar el proyecto

Para poner en funcionamiento la aplicación es necesario tener instalado Docker Desktop y configurar las variables de entorno utilizando como referencia el archivo `.env.example`.

Después, desde la carpeta principal del proyecto, se ejecuta el siguiente comando:

```bash
docker compose up -d --build
```

Para comprobar que los contenedores se encuentren funcionando, se utiliza:

```bash
docker compose ps
```

Para iniciar la interfaz web, se abre otra terminal de PowerShell y se ejecutan los siguientes comandos:

```bash
cd frontend
npm install
npm run dev
```

De esta manera, el frontend se ejecuta de forma independiente y puede comunicarse con el backend que ya está funcionando en Docker.

## 7. Direcciones de acceso

Una vez iniciados los servicios, se puede acceder a los siguientes recursos:

- **Aplicación web:** http://localhost:5173/
- **API:** http://localhost:3001/api
- **Estado del sistema:** http://localhost:3001/api/salud
- **Listado de países:** http://localhost:3001/api/pais

## 8. Almacenamiento de la información

Para evitar que la información se pierda al detener o recrear los contenedores, configuré un volumen de Docker llamado `mysql_data`.

Durante las pruebas comprobé que los registros continuaban disponibles después de detener y volver a iniciar los servicios.

## 9. Pruebas realizadas

Para verificar el funcionamiento de la aplicación realicé diferentes pruebas:

- Registro, consulta, modificación y eliminación de países.
- Validación de los campos del formulario.
- Comprobación de la conexión entre el backend y MySQL.
- Detención de la base de datos para comprobar cómo respondía el sistema ante una interrupción.
- Reinicio de la base de datos y comprobación de la recuperación del servicio.
- Verificación de que los registros permanecieran almacenados después de recrear los contenedores.

Estas pruebas me permitieron comprobar que los componentes principales de la aplicación se comunican correctamente y que las funciones desarrolladas trabajan como se esperaba.

## 10. Configuración de seguridad

Las credenciales y variables de configuración se mantienen en el archivo `.env`, mientras que `.env.example` sirve como referencia para configurar el proyecto en otro equipo.

El archivo `.gitignore` evita que se publiquen las credenciales y las carpetas de dependencias innecesarias en el repositorio.