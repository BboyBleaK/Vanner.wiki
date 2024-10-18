

# Reunión 1 - Detalles del Login

**Fecha**: 5 de octubre de 2024  
**Hora**: 6:00 PM  
**Asistentes**: Jorge Lecaro, Gabriel Escárate, Russell Madariaga, Marcos Silva, Edison Prado, David, Eugenio  
**Duración**: 2 hora

## 1. Objetivos de la Reunión

- Definir el funcionamiento básico del login en la aplicación Vanner.
- Establecer el diseño inicial para la vista de login.
- Acordar los siguientes pasos para la implementación de la autenticación.

## 2. Decisiones Tomadas

### Flujo de Login
- Se implementará una página de login sencilla con los siguientes campos:
  - **Nombre de usuario**: Campo de texto, obligatorio, con un límite de 10 caracteres en minúsculas.
  - **Contraseña**: Campo de contraseña, obligatorio, con un límite de 10 caracteres.
  - Opción de **recuperación de contraseña** en caso de ser olvidada.
  - Botón de **Iniciar Sesión** que valide las credenciales ingresadas.

### Credenciales para Pruebas
- **Usuario**: admin
- **Contraseña**: 1234

### Redirección
- Si el login es exitoso, el usuario será redirigido a la pantalla de inicio (Home).
- Si el login falla, se mostrará un mensaje de error en la misma página.

### Autenticación a largo plazo
- En esta fase inicial, el login solo validará los datos localmente para pruebas.
- Posteriormente, se integrará una base de datos para autenticar mediante cuentas de Google y almacenar los datos de los usuarios.

### Próximos Pasos
- Implementar la pantalla de **registro**, permitiendo a los usuarios crear una cuenta.
- Diseñar y construir la pantalla de **Home** para usuarios autenticados.

---

# Reunión 2 - Actualizaciones del Login y Base de Datos

**Fecha**: 10 de octubre de 2024  
**Hora**: 6:00 PM  
**Asistentes**: Jorge Lecaro, Gabriel Escárate, Russell Madariaga, Marcos Silva, Edison Prado, David, Eugenio
**Duración**: 2 hora

## 1. Objetivos de la Reunión

- Revisar el estado de la implementación del login.
- Definir los siguientes pasos para la conexión del login con la base de datos.
- Presentar un mockup de la vista de login para la clase de Android Studio.

## 2. Decisiones Tomadas

### Estado del Login Actual
- Se implementó un login básico que permite iniciar sesión con las credenciales de prueba:
  - **Usuario**: admin
  - **Contraseña**: 1234
- La vista incluye los siguientes elementos:
  - Campo de **nombre de usuario** con restricciones de 10 caracteres en minúsculas.
  - Campo de **contraseña** con un límite de 10 caracteres.
  - Campo de **Recuperación de contraseña** en caso de ser olvidada.
  - Botón **Iniciar Sesión** que redirige a la pantalla de **Home** si las credenciales son correctas.

### Pruebas Realizadas
- El equipo realizó pruebas funcionales básicas, confirmando que el login se comporta como se esperaba.
- El mockup de esta versión fue presentado el viernes 11 de octubre en la clase de Android Studio.

### Próximos Pasos
- Implementar el **login conectado a Base de datos**.
- Crear la **pantalla de registro** que almacene la información de nuevos usuarios en la Base de datos.
- Mostrar el **perfil del usuario** después de iniciar sesión exitosamente.

### Discusión sobre Usuarios Externos
- El equipo discutió cómo manejar el acceso de usuarios que no pertenecen a la empresa.
- Se consideró limitar el registro a personas dentro de la empresa, pero no se tomó una decisión definitiva.

---

# Reunión 3 - Implementación del Login con Firebase

**Fecha**: (Reunión no realizada)  
**Instrucciones recibidas**: A través del líder del grupo  
**Duración**: N/A

## 1. Objetivos de la Tarea

- Implementar la **autenticación de usuarios** mediante Firebase.
- Desarrollar la **pantalla de registro** y guardar los datos de los usuarios en Firebase.
- Mostrar el **perfil del usuario** una vez que se haya autenticado correctamente.

## Instrucciones Recibidas

### Conectar el Login a Firebase
- El primer objetivo será integrar Firebase Authentication con la pantalla de login para permitir el inicio de sesión mediante las credenciales almacenadas en Firebase.
- **Usuario** y **contraseña** deben seguir las restricciones:
  - **Usuario**: 10 caracteres en minúsculas.
  - **Contraseña**: 10 caracteres, con las reglas de Firebase (incluyendo combinación de caracteres seguros).

### Mostrar Perfil del Usuario
- Después de iniciar sesión exitosamente, el sistema debe mostrar la pantalla de **perfil del usuario**.
- El perfil incluirá información básica del usuario, como el nombre de usuario y otros datos registrados.
- Esta pantalla será la base para el futuro desarrollo de funcionalidades de personalización del perfil.

### Discusión sobre el Registro de Usuarios Externos
- Se discutió la posibilidad de limitar el registro a usuarios dentro de la empresa, pero aún no se tomó una decisión firme.
- Se plantea la necesidad de establecer un mecanismo para controlar el acceso de usuarios externos.

## Próximos Pasos

### Implementar la Pantalla de Registro
- Crear la pantalla para que nuevos usuarios puedan registrarse.
- Validar que los datos del formulario de registro se guarden correctamente en Firebase.

### Desarrollar la Pantalla de Perfil
- Diseñar y mostrar la pantalla de perfil del usuario después de iniciar sesión.
- Definir los campos que se mostrarán en el perfil, basándose en los datos registrados en Firebase.