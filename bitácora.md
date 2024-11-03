# Bitácora del Proyecto Android - Vanner

**Fecha de Inicio:** Martes, 08 de octubre de 2024  
**Última Actualización:** Jueves, 10 de octubre de 2024  
**Versión:** 1.0  

## Información General del Proyecto

**Nombre del Proyecto:** Vanner  
**Descripción:**  
Vanner es una aplicación móvil desarrollada para la plataforma Android cuyo objetivo principal es conectar profesionales técnicos con empresas y empleados, permitiendo una experiencia de búsqueda y contratación eficiente a través de perfiles detallados y funcionalidades de geolocalización. El diseño se inspira en una combinación de características de plataformas como LinkedIn y Tinder, ofreciendo una interfaz intuitiva y atractiva.  

**Plataforma:** Android  
**Lenguaje de Programación:** Java  
**Base de Datos:** Firebase  

**Equipo de Desarrollo:**
- Russel Madariaga
- Gabriel Escárate
- Jorge Lecaro
- Edison Prado
- Marco Silva
- David
- Eugenio

---

## Reuniones y Actas

### Primera Reunión
**Fecha:** Martes, 08 de octubre de 2024  
**Hora:** 05:30 PM  
**Lugar:** Virtual (Discord)  

**Agenda:**
1. Discusión inicial de ideas para el proyecto.
2. Definición del enfoque y alcance de la aplicación.
3. Diseño preliminar de la interfaz de usuario.
4. Identificación y planificación de las Activities clave a desarrollar.

**Resumen de la Reunión:**  
Se discutieron varias propuestas relacionadas con la estructura de la aplicación y sus funcionalidades clave. Se definió que Vanner permitirá a los usuarios crear perfiles detallados, buscar profesionales o empleados con base en su especialización, experiencia y ubicación, y establecer conexiones entre empresas y técnicos de manera sencilla.

**Decisiones Principales:**
1. **Activities a Desarrollar:**  
   Se decidió que la aplicación, de momento, contará con cinco Activities principales, siendo las prioritarias:
   - **Login Activity:** Pantalla de inicio de sesión con una interfaz intuitiva y soporte para roles de usuario (técnico, empresa, empleado).
   - **Registro Activity:** Interfaz para el registro de nuevos usuarios, incluyendo validaciones estrictas para los campos obligatorios.

2. **Diseño de Interfaz:**  
   El diseño de la aplicación seguirá un enfoque visual coherente basado en aplicaciones populares como LinkedIn y Tinder, garantizando una navegación fluida. El diseño incluirá:
   - Un sistema de "swipe" para la selección de perfiles (inspirado en Tinder).
   - Una sección de búsqueda avanzada con filtros de especialización, experiencia y ubicación.

3. **Próximos Pasos:**
   - Finalizar el diseño de las otras tres Activities pendientes.
   - Asignar tareas de desarrollo a cada miembro del equipo, detallando la estructura y funcionalidades específicas de cada componente.

---
# Segunda Reunión

**Fecha:** Jueves, 10 de octubre de 2024  
**Hora:** 06:00 PM  
**Lugar:** Virtual (Discord)  

**Agenda:**
1. Revisión del avance en el diseño del login y mockups.
2. Conexión a Firebase y establecimiento de la arquitectura de backend.
3. Definición de las validaciones clave para el registro y autenticación de usuarios.

**Decisiones Tomadas:**
1. **Implementación del Login:**  
   Se implementó la estructura básica del login, permitiendo acceso mediante un usuario de prueba (admin, clave: 1234). Se creó un prototipo que incluye:
   - **Login Activity:** Interfaz simplificada para iniciar sesión.
   - **Registro Activity:** Activity para registrar nuevos usuarios.
   - **Home Activity:** Activity que se muestra al iniciar sesión correctamente.

2. **Herramientas para el Diseño:**  
   Se acordó usar Figma y Sketch para la creación y colaboración en el diseño de los mockups y bosquejos de la aplicación.

3. **Documentación y Control de Versiones:**  
   La documentación técnica del proyecto será mantenida en GitHub Wiki para asegurar el acceso colaborativo a la información técnica, mientras que las tareas de desarrollo y gestión de proyectos se controlarán mediante un board de trabajo colaborativo.

**Próximos Pasos:**
- **Próxima reunión:** Martes, 15 de octubre de 2024
- **Hora:** 05:00 PM

---

## Aspectos Técnicos

### Estructura de la Aplicación
- **Lenguaje de Programación:** Java (Kotlin opcional para módulos futuros).
- **IDE:** Android Studio (versión 4.0 o superior).

### Integración con Firebase
Firebase se utilizará para gestionar la autenticación y almacenamiento de datos. Las funcionalidades principales incluyen:
- **Autenticación:** Login mediante Google Sign-In. La autenticación estará integrada usando el SDK de Firebase Authentication, asegurando la protección de credenciales y la rápida validación del usuario.
- **Base de Datos:** Los datos se almacenarán en Firebase Database, con soporte para sincronización en tiempo real.
- **Almacenamiento:** Las fotos de perfil y otros elementos multimedia se gestionarán mediante Firebase.

### Actividades Principales
Se implementarán las siguientes Activities:
1. **Login Activity**  
   Pantalla inicial para el acceso de usuarios con opciones de autenticación por correo electrónico y Google.
2. **Registro Activity**  
   Interfaz para el registro de nuevos usuarios con validaciones de datos (ver sección de validaciones).
3. **Home Activity**  
   Pantalla principal, que muestra perfiles recomendados y permite la navegación entre ellos.
4. **Perfil Activity**  
   Visualización del perfil de usuario, con opciones de edición y personalización de información.

---

## Validaciones

### Validaciones Específicas
1. **Validación de Email**  
   - Formato: usuario@dominio.com.
   - Verificación de unicidad en la base de datos.
2. **Validación de Contraseña**  
   - Longitud mínima de 8 caracteres, debe incluir letras mayúsculas, minúsculas, números y caracteres especiales.
3. **Validación de Nombre**  
   - Solo se permiten letras y espacios, sin caracteres especiales.
4. **Validación de Teléfono**  
   - Solo dígitos y longitud correcta según país.
5. **Validación de Campos Obligatorios**  
   - Asegurar que los campos como nombre, email y contraseña no estén vacíos.
6. **Validación de Captchas**  
   - Implementar CAPTCHA o reCAPTCHA para evitar el acceso de bots.

---

# Bitácora del Proyecto Vanner - Tercera Reunión (No Realizada)

**Fecha de la reunión:** Martes, 15 de octubre de 2024  
**Hora programada:** 05:00 PM  
**Estado:** Reunión no llevada a cabo  

## Líder de Proyecto: Instrucciones Recibidas

A pesar de que la tercera reunión no se realizó, el líder del grupo proporcionó las siguientes indicaciones para continuar con el desarrollo:

1. **Login conectado con Firebase**  
   - Los miembros asignados deben trabajar en la integración del sistema de login con Firebase, asegurando que las credenciales sean validadas y autenticadas correctamente.
   - Se estableció un límite de 10 caracteres para los campos de nombre de usuario y contraseña.
   - Todos los datos ingresados deben estar en minúsculas (lowercase).

2. **Pantalla de Registro y Almacenamiento en Firebase**  
   - Se debe implementar una pantalla de registro que permita a los usuarios ingresar sus datos, los cuales se guardarán directamente en la base de datos de Firebase.
   - Este componente debe incluir las validaciones de datos ya acordadas en reuniones anteriores.

3. **Perfil Principal al Iniciar Sesión**  
   - Al iniciar sesión correctamente, se debe mostrar el perfil principal del usuario con los datos almacenados en Firebase.

**Consideraciones de diseño**  
En cuanto al diseño de la aplicación, se reafirmó el enfoque en mantener una interfaz limpia y coherente. A continuación, se presentará un mockup de cómo se vería el login de la aplicación.


![Mockup](https://github.com/user-attachments/assets/481bf700-8029-4ee5-95b5-fff762dc9480)


## Límite de Uso del Login

Durante la discusión, surgió una pregunta clave:  
**"¿Qué pasa si una persona que no pertenece a la empresa intenta registrarse?"**

Se destacó la importancia de limitar el uso del sistema de login para garantizar que solo empleados o usuarios autorizados puedan acceder. Se sugiere implementar mecanismos que restrinjan el registro a cuentas empresariales o que requieran una validación adicional para usuarios externos. Este aspecto se discutirá en mayor detalle en las próximas reuniones, ya que es crucial definir si las personas externas deben tener acceso o no.

### Tareas a Completar para el Viernes 18 de Octubre
- **Login conectado con Firebase:** Completar la autenticación usando Firebase.
- **Pantalla de Registro:** Implementar y asegurar que los datos se guarden correctamente en Firebase.
- **Visualización del Perfil Principal:** Mostrar el perfil al iniciar sesión exitosamente.

---

## Reunión del Miércoles 16 de Octubre de 2024
**Hora:** 06:00 PM  
**Lugar:** Virtual (Discord)

### Resumen General
Se hicieron avances en el diseño de las pantallas de login y registro, y se inició la integración de Firebase para la autenticación y almacenamiento de datos. Los objetivos principales fueron perfeccionar la interfaz de usuario y configurar la estructura para la conexión con Firebase.

#### Pantalla de Login y Registro
- Se realizaron ajustes en los diseños de las vistas de login y registro para alinearse con los estándares de usabilidad.

---

## Reunión del Jueves 17 de Octubre de 2024
**Continuación y Avance en Firebase**

### Resumen General
El equipo siguió trabajando en los detalles del diseño de las pantallas de login y registro, centrando los esfuerzos en mejorar la experiencia de usuario y preparar los formularios para la conexión con Firebase.

#### Configuración Inicial con Firebase
- **Conexión con Firebase:** Se conectó el proyecto Android con Firebase utilizando las claves API correspondientes.
- **Autenticación de Usuarios:** Se avanzó en la implementación de la autenticación con Firebase, permitiendo el inicio de sesión y registro con correos electrónicos y contraseñas (se planea añadir opciones de redes sociales).
  - Se comenzó a manejar errores comunes de Firebase, como credenciales incorrectas o correos ya registrados.

### Próximos Pasos
- Completar la funcionalidad de autenticación con Firebase.
- Implementar el guardado de datos de usuarios en la base de datos de Firebase después de un registro exitoso.
- Mejorar el diseño de las pantallas de login y registro.
- Comenzar el diseño y la integración de la vista de perfil.

---

## Reunión del Miércoles 22 de Octubre de 2024
**Hora:** 06:00 PM  
**Lugar:** Virtual (Discord)

### Temas Tratados
1. **Integración Completa de la Base de Datos:**
   - Avance en la conexión a Firebase para la autenticación y almacenamiento de datos de usuarios.
2. **Uso de Roles:**
   - Discusión sobre un sistema de roles (administrador, usuario normal) gestionado desde la base de datos para habilitar diferentes funcionalidades según el rol.
3. **Meta para Completar el CRUD:**
   - Meta de tener el sistema CRUD (Create, Read, Update, Delete) listo para la gestión de usuarios y perfiles para el 23 de octubre.
4. **Actualización del Repositorio:**
   - Mantener el repositorio actualizado para evitar conflictos y facilitar el trabajo colaborativo.
5. **Conexión Completa a la Base de Datos:**
   - La conexión a Firebase debe estar implementada para todas las operaciones de CRUD y autenticación.
6. **Mejora de Diseño de las Activities:**
   - Una vez finalizado el CRUD, mejorar el diseño de las pantallas de login, registro y perfil.
7. **Búsqueda de Trabajadores por RUT:**
   - Plan para permitir la búsqueda de trabajadores mediante su RUT.

---

## Reunión del Jueves 24 de Octubre de 2024
**Hora:** 06:00 PM  
**Lugar:** Virtual (Discord)

### Resumen General
Se discutieron aspectos fundamentales del desarrollo, centrando los esfuerzos en validaciones y estética de la aplicación.

#### 1. Validaciones de Campos de Registro
- **Contraseñas:** No se permiten contraseñas comunes para garantizar la seguridad.
- **RUT:** Restricciones para evitar letras (salvo 'K') y símbolos en el RUT.
- **Visibilidad de Contraseñas:** Las contraseñas no serán visibles durante el registro.
- **Número de Contacto:** Solo se permiten dígitos, sin letras ni caracteres especiales.

#### 2. Mejora de Estética
- Optimización del diseño visual para crear una interfaz más atractiva e intuitiva.

#### 3. Meta para Finalizar el CRUD
- Reafirmación del objetivo de tener el sistema CRUD completo y funcional.

---

## Reunión del Martes 29 de Octubre de 2024
**Hora:** 06:00 PM  
**Lugar:** Virtual (Discord)

### Agenda
1. Opciones avanzadas para las ofertas de trabajo.
2. Almacenamiento de fotos de perfil en Firebase.
3. Documentación y control de versiones.
4. Diseños y funcionalidades para perfiles de empresa y usuario.
5. Pantalla de inicio para el usuario.
6. Simplificación de campos de registro.
7. Ventanas emergentes de confirmación.
8. Vista para recuperación de contraseña.
9. Investigación sobre colaboración en Firebase.
10. Inclusión de pasaporte como alternativa al RUT.

### Resumen de Discusión
1. **Opciones de Oferta de Trabajo:**
   - Posibilidad para que las empresas desactiven y oculten automáticamente una oferta de trabajo finalizada.
2. **Almacenamiento de Foto de Perfil:**
   - Uso de Firebase Storage para almacenar fotos de perfil de forma segura.
3. **Documentación y Control de Versiones:**
   - Importancia de añadir capturas de pantalla y mantener un control de versiones efectivo.
4. **Diseños de Perfiles:**
   - **Perfil de Empresa:** Crear y actualizar empleos.
   - **Perfil de Usuario:** Visualización de ofertas de empleo.
5. **Pantalla de Inicio del Usuario:**
   - Crear una pantalla de inicio centrada en oportunidades de empleo.
6. **Simplificación de Campos:**
   - Eliminar ciertos campos del registro inicial para añadirlos en el perfil.
7. **Ventanas Emergentes de Confirmación:**
   - Implementar confirmaciones para acciones como la eliminación de contenido.
8. **Vista de Recuperación de Contraseña:**
   - Añadir una vista específica para "Olvidar Contraseña".
9. **Investigación de Colaboración en Firebase:**
   - Exploración de funcionalidades colaborativas entre usuarios.
10. **Campo de Pasaporte:**
   - Incluir un campo de pasaporte para quienes no tengan RUT.

### Próximos Pasos
1. Implementar las opciones avanzadas de oferta de trabajo y almacenamiento de Firebase Storage.
2. Actualizar la documentación con capturas de pantalla y control de versiones.
3. Desarrollar los perfiles de usuario y empresa con nuevas funcionalidades.
4. Configurar la pantalla de inicio para empleos.
5. Simplificar los formularios de registro y perfil.
6. Investigar y probar colaboración en Firebase.
