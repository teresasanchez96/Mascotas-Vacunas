# 🐾 Mascotas y Vacunas

Aplicación Android para gestionar mascotas y llevar un seguimiento de sus vacunas y vacunaciones. Permite a los usuarios registrar su cuenta, iniciar sesión y administrar su propia información de forma segura.

El proyecto está dividido en dos partes principales:

- **Frontend:** aplicación Android desarrollada con Kotlin y Jetpack Compose.
- **Backend:** API REST desarrollada con Spring Boot, encargada de gestionar la comunicación entre la aplicación y la base de datos.

## ✨ Funcionalidades principales

### 👤 Usuarios y autenticación

- Registro de nuevos usuarios.
- Inicio de sesión mediante autenticación JWT.
- Protección de contraseñas mediante BCrypt.
- Consulta y modificación de los datos de la cuenta.
- Cambio de contraseña con verificación de la contraseña actual.
- Acceso exclusivo a los datos de cada usuario.

### 🐶 Gestión de mascotas

- Registro, consulta, modificación y eliminación de mascotas.
- Asociación de cada mascota a su usuario.
- Añadir, visualizar, sustituir y eliminar fotografías de las mascotas.

### 💉 Gestión de vacunas

- Consulta y gestión de vacunas.

### 📋 Gestión de vacunaciones

- Registro, consulta, modificación y eliminación de vacunaciones.
- Asociación de las vacunaciones a las mascotas.
- Añadir, visualizar, sustituir y eliminar fotografías de las etiquetas de vacunación.

### 🔔 Recordatorios y validaciones

- Recordatorios visuales de vacunaciones próximas, correspondientes al día actual o atrasadas.
- Validación de las fechas de administración y restricción de fechas futuras.

## 🛠️ Tecnologías utilizadas

### Frontend – Android

- **Lenguaje:** Kotlin
- **UI:** Jetpack Compose y Material 3
- **IDE:** Android Studio
- **Arquitectura:** MVVM
- **Comunicación con la API:** Retrofit y OkHttp
- **Inyección de dependencias:** Hilt
- **Almacenamiento de datos:** DataStore
- **Construcción:** Gradle

### Backend – API REST

- **Lenguaje:** Java 17
- **Framework:** Spring Boot
- **Seguridad:** Spring Security y JWT
- **Persistencia:** Spring Data JPA e Hibernate
- **Base de datos:** MariaDB
- **Protección de contraseñas:** BCrypt

## 📁 Estructura del proyecto

```text
Mascotas-Vacunas/
│
├── Frontend/                 # Aplicación Android
│   └── mascotasyvacunas/
│       ├── authentication/   # Autenticación y cuenta
│       ├── core/             # Inyección de dependencias
│       ├── home/             # Pantalla principal
│       ├── mascotas/         # Gestión de mascotas
│       ├── navigation/       # Navegación
│       ├── ui/               # Tema y estilos
│       ├── utils/            # Utilidades
│       ├── vacunaciones/     # Gestión de vacunaciones
│       └── vacunas/          # Gestión de vacunas
│
├── Backend/                  # API REST
│   └── mascotasvacunas/
│       ├── config/           # Configuración
│       ├── controller/       # Controladores REST
│       ├── dto/              # Objetos de transferencia
│       ├── entity/           # Entidades
│       ├── exception/        # Excepciones
│       ├── repository/       # Acceso a datos
│       ├── security/         # Seguridad
│       └── service/          # Lógica de negocio
│
└── README.md
```

## 🚀 Instalación y ejecución

### 1. Requisitos previos

Instalar JDK 17, IntelliJ IDEA, Android Studio, Docker Desktop y Git. También se necesita DBeaver u otra herramienta de gestión de bases de datos para crear y comprobar la base de datos MariaDB.

### 2. Clonar el repositorio

Clonar el repositorio desde [GitHub](https://github.com/teresasanchez96/Mascotas-Vacunas).

### 3. Crear la base de datos

Abrir Docker Desktop e iniciar el contenedor local de MariaDB. Para crear el contenedor, se utiliza la imagen de MariaDB mediante Docker, asignándole el nombre `mariadb_contenedor`, configurando el puerto `3306` y vinculando una carpeta local con el directorio `/var/lib/mysql` del contenedor para conservar los datos.

Una vez iniciado, acceder a MariaDB desde DBeaver y crear una base de datos vacía llamada `mascotasvacunasdb`. La base de datos debe estar creada antes de poner en marcha la API.


### 4. Configurar y ejecutar el backend

Abrir la carpeta `Backend` en IntelliJ IDEA como proyecto Maven y esperar a que se carguen las dependencias.

En el archivo `src/main/resources/application.properties` se encuentra la configuración de conexión a la base de datos y de JWT, que utiliza variables de entorno para obtener las credenciales y la clave secreta.

Antes de ejecutar la API, es necesario configurar las siguientes variables de entorno:

- `DB_HOST`: servidor de MariaDB.
- `DB_PORT`: puerto de conexión.
- `DB_NAME`: nombre de la base de datos.
- `DB_USER`: usuario de MariaDB.
- `DB_PASSWORD`: contraseña de MariaDB.
- `JWT_SECRET`: clave secreta utilizada para firmar y validar los tokens JWT.

En IntelliJ IDEA, estas variables se configuran desde **Run → Edit Configurations**, seleccionando `MascotasVacunasApiApplication` y añadiéndolas en **Environment variables**.

En producción, las variables correspondientes se configuran de forma segura en Railway. Las credenciales y la clave secreta no se incluyen directamente en el código fuente.

Comprobar que existe la carpeta `Backend/datos-prueba`, con las subcarpetas `mascotas` y `vacunaciones` y sus correspondientes imágenes.

Ejecutar `MascotasVacunasApiApplication` desde IntelliJ IDEA utilizando `Backend` como directorio de trabajo. De esta forma, la aplicación encuentra las imágenes a partir de las rutas relativas indicadas en el código.

### 5. Carga de datos de demostración

La primera vez que se inicia la API, Hibernate crea las tablas necesarias en la base de datos. A continuación, `DatosPruebaConfig` carga los datos de demostración: una cuenta de prueba, cinco mascotas, siete vacunas y siete vacunaciones. También copia las fotografías y las etiquetas a las carpetas `uploads` correspondientes.

Si los datos ya están cargados, el programa no vuelve a insertarlos.

**Credenciales de la cuenta de prueba:**

- **Correo:** `usuario_prueba@gmail.com`
- **Contraseña:** `Clave123!`

### 6. Configurar el proyecto Android

Abrir el proyecto Android en Android Studio y sincronizar Gradle.

La URL del backend se configura en el archivo `app/build.gradle.kts` mediante `BuildConfig`, definiendo una dirección para cada tipo de compilación:

- **debug:** utiliza `http://10.0.2.2:8080/` para acceder a la API local desde el emulador de Android.
- **release:** utiliza la URL pública HTTPS de la API desplegada en Railway.

Para seleccionar el entorno desde Android Studio, abrir **Build → Select Build Variant** y elegir `debug` o `release`.

El archivo `Constantes.kt` obtiene la dirección mediante `BuildConfig.BASE_URL`, por lo que el resto del código utiliza la misma constante sin necesidad de modificar manualmente la URL.

### 7. Ejecutar la aplicación

Ejecutar la aplicación en el emulador o dispositivo e iniciar sesión con la cuenta de prueba indicada anteriormente.

Para comprobar el funcionamiento con el backend local, seleccionar la variante `debug`. Para utilizar la API desplegada en Railway, seleccionar la variante `release`.

Desde la aplicación se puede comprobar que aparecen las mascotas, las vacunas, las vacunaciones y sus imágenes.

### 8. Comprobación final

Para comprobar que la instalación ha quedado correcta, consultar las tablas `usuarios`, `mascotas`, `vacunas` y `vacunaciones` desde DBeaver.

## ☁️ Despliegue

La API REST está desplegada en Railway y conectada a una base de datos MariaDB alojada en la misma plataforma.

Para conservar las fotografías de las mascotas y las etiquetas de vacunación, se ha configurado un volumen persistente en el servicio del backend, montado en la ruta `/app/uploads`. De esta forma, los archivos almacenados no se pierden al realizar nuevos despliegues.

**URL base de la API desplegada en Railway:**

https://mascotas-vacunas-despliegue-production-final.up.railway.app

La API se comunica con la aplicación Android mediante peticiones HTTP. Los endpoints protegidos requieren autenticación mediante JWT, por lo que acceder directamente a la URL desde un navegador no muestra una página web, sino una respuesta indicando que se necesita autenticación.

## 👤 Autor

**Teresa Sánchez Moreno**

[GitHub](https://github.com/teresasanchez96)
