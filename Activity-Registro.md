# Reunión 1 - Vista de Registro

**Fecha**: 5 de octubre de 2024  
**Hora**: 6:00 PM  
**Duración**: 2 hora  

## 1. Objetivos de la Reunión
- Definir los requisitos iniciales y estructura de la pantalla de registro.
- Planificar la integración de la base de datos para el almacenamiento de datos a largo plazo.

## Botones

### Botón Registrarse
- **Acción**: Al hacer clic, valida todos los campos. Si son correctos, almacena la información en la base de datos.

## Próximas Tareas

### Conectar el Registro a base de datos
- Implementar el almacenamiento de datos de registro en la base de datos.
- Probar que los usuarios registrados puedan iniciar sesión posteriormente utilizando sus credenciales almacenadas.

### Probar la Pantalla de Registro
- Realizar pruebas de validación de campos y almacenamiento de datos.

### Optimización de Validaciones
- Mejorar las validaciones en la pantalla de registro, asegurando que los datos ingresados sean correctos antes de ser enviados a la base de datos.

---

# Segunda Reunión - Documentación de la Vista Registro

**Fecha**: 10 de octubre de 2024  
**Hora**: 6:00 PM  
**Participantes**: Jorge Lecaro, Gabriel Escárate, Russell Madariaga, Marcos Silva, Edison Prado, David, Eugenio  

## Descripción General
Se definió la estructura y funcionalidad de la Vista de Registro para la aplicación Vanner. La pantalla de registro permitirá a los usuarios ingresar sus datos personales y de contacto para crear una cuenta dentro de la aplicación. Esta vista será clave para recoger la información necesaria para identificar a los usuarios.

## Campos del Formulario de Registro
El formulario de la vista de Registro contiene los siguientes campos:

- **RUT**:
  - **Tipo de campo**: Texto
  - **Validaciones**: 
    - Unicidad en la base de datos.
    - Sin caracteres especiales (excepto guion).

- **Nombre**:
  - **Tipo de campo**: Texto
  - **Validaciones**: 
    - Solo letras y espacios.
    - Sin caracteres especiales o números.
    - Longitud mínima de 3 caracteres.

- **Apellido Paterno**:
  - **Tipo de campo**: Texto
  - **Validaciones**: 
    - Solo letras y espacios.
    - Sin caracteres especiales o números.

- **Apellido Materno**:
  - **Tipo de campo**: Texto
  - **Validaciones**: 
    - Solo letras y espacios.
    - Sin caracteres especiales o números.

- **Fecha de Nacimiento**:
  - **Tipo de campo**: Fecha
  - **Validaciones**: 
    - Formato de fecha correcto (dd/mm/aaaa).
    - Verificación de que el usuario tiene más de 18 años.

- **Dirección**:
  - **Tipo de campo**: Texto
  - **Validaciones**: 
    - No se permiten caracteres especiales.

- **Número de Contacto**:
  - **Tipo de campo**: Texto
  - **Validaciones**: 
    - Solo dígitos.
    - Longitud correcta (10 dígitos).

- **Correo Electrónico**:
  - **Tipo de campo**: Texto
  - **Validaciones**: 
    - Formato correcto (usuario@dominio.com).
    - Unicidad en la base de datos.

- **Cargo**:
  - **Tipo de campo**: Radio button.

- **Género**:
  - **Tipo de campo**: Texto
  - **Validaciones**: 
    - Obligatorio seleccionar una opción.

- **Contraseña**:
  - **Tipo de campo**: Contraseña
  - **Validaciones**: 
    - Mínimo 10 caracteres.

- **Confirmación de Contraseña**:
  - **Tipo de campo**: Contraseña
  - **Validaciones**: 
    - Debe coincidir con la contraseña ingresada en el campo anterior.

## Funcionalidades Asociadas
- **Validación de datos**: Se implementarán validaciones para cada campo, asegurando que los datos ingresados sean correctos antes de proceder al registro.
- **Almacenamiento en base de datos**: Los datos del formulario serán almacenados en la base de datos, lo que permitirá su uso en futuras autenticaciones y en la creación de perfiles de usuario.
- **Autenticación con base de datos**: El correo y la contraseña serán utilizados para autenticar a los usuarios en la plataforma, y se manejarán errores comunes como correo en uso o contraseña incorrecta.

## Próximos Pasos
- **Conexión a base de datos**: Integrar una base de datos para manejar la creación de cuentas y el almacenamiento de datos de los usuarios.
- **Validación en Tiempo Real**: Implementar la validación en tiempo real de los campos para mejorar la experiencia del usuario.
- **Interfaz de Usuario**: Mejorar el diseño de la interfaz de la vista de registro, manteniendo la coherencia con el resto de la aplicación.

---

# Tercera Reunión - Documentación de la Vista Registro y Avances

**Fecha**: Martes, 15 de octubre de 2024  
**Hora**: N/A  
**Estado**: Reunión no llevada a cabo  

## Descripción General
A pesar de que la tercera reunión no se realizó, el líder del grupo proporcionó las siguientes indicaciones para continuar con el desarrollo:

### Pantalla de Registro y Almacenamiento en base de datos
- Se debe implementar una pantalla de registro que permita a los usuarios ingresar sus datos, los cuales se guardarán directamente en la base de datos.
- Este componente debe incluir las validaciones de datos ya acordadas en reuniones anteriores.

### Revisión de la Vista de Registro
- Se revisó el diseño y la funcionalidad de la vista de registro, asegurando que todos los campos necesarios están implementados.
- Se mencionó la importancia de validar cada campo en tiempo real para mejorar la experiencia del usuario.
