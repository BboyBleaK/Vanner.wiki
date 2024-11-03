# Proyecto Vanner: Objetivo y Planteamiento

## Objetivo del Proyecto
El objetivo de **Vanner** es crear una aplicación móvil para Android que funcione tanto como un buscador de trabajo como un buscador de trabajadores. La aplicación se centrará en facilitar la búsqueda de empleo para personas que desean trabajar y la búsqueda de empleados para empresas o individuos que necesitan contratar profesionales técnicos. 

![img](https://github.com/user-attachments/assets/14755dde-ec0c-408d-9173-07b3b4c776c7)

### Objetivos Específicos
- **Facilitar la comunicación entre empleadores y trabajadores**: A través de una interfaz sencilla, los usuarios podrán interactuar y hacer preguntas previas a la contratación.
- **Garantizar la seguridad y autenticación**: Implementar una autenticación segura mediante Firebase, garantizando la protección de los datos de los usuarios.
- **Permitir la creación de perfiles detallados**: Cada usuario podrá añadir información relevante sobre su experiencia, habilidades y especializaciones.

## Documentación Front-end

### Diseño de la Interfaz

La pantalla de login en Vanner presenta una interfaz simple y amigable para los usuarios, con los siguientes elementos principales:

![img](https://github.com/user-attachments/assets/b16b110d-daab-4545-846a-a81c1737d6f3)

- **Campos de Usuario y Contraseña**:
  - Un campo para ingresar el nombre de usuario o correo electrónico.
  - Un campo para la contraseña, que estará oculta por defecto.
- **Botón de Inicio de Sesión**: Un botón que permite al usuario iniciar sesión después de completar los campos necesarios.
- **Opción de Registro**: Un enlace para redirigir al usuario a la pantalla de registro en caso de que aún no tenga una cuenta.
- **Opciones de Recuperación de Contraseña**: Botón o enlace que permite a los usuarios recuperar su contraseña en caso de olvido.

## Documentación Back-end

![Codigo](https://github.com/user-attachments/assets/4296e194-886f-4c80-8eb3-f2ccb07e4f26)

- **edtCorreo** y **edtPassword**: `EditText` para capturar el correo y la contraseña ingresados por el usuario.
- **btnLogin** y **btnRegistro**: Botones para iniciar sesión y para registrarse.
- **mAuth**: Instancia de `Firebase Authentication` para autenticar al usuario.
- **mDatabase**: Referencia a `Firebase Realtime Database` para interactuar con la base de datos.

![Codigo](https://github.com/user-attachments/assets/f46d8f22-4468-499d-a6d0-4647d5c0011f)

- Carga el layout de la actividad (`activity_main.xml`) que contiene los elementos visuales.

![Codigo](https://github.com/user-attachments/assets/a59c58cb-9585-440e-afad-009f0ac07416)

- Define la acción para el botón de inicio de sesión. Obtiene el correo y la contraseña ingresados.

![Codigo](https://github.com/user-attachments/assets/271ac545-4f63-4858-a403-1865bba79203)

- Intenta autenticar al usuario con el correo y la contraseña usando `Firebase Authentication`. 
- Si es exitoso, llama al método `verificarCargoYRedirigir`, pasando el ID del usuario y el correo.
- Si la autenticación falla, muestra un mensaje de error con la descripción del problema.

![Codigo](https://github.com/user-attachments/assets/42e963df-8d44-4198-90b1-8ba59bce764c)

- Este método busca en la base de datos Firebase el nodo `usuarios`, obteniendo los datos del usuario con el ID `userId`.
- Obtiene el valor del campo `cargo`, que determina el rol del usuario (puede ser "empresa" o "usuario común").

![Codigo](https://github.com/user-attachments/assets/59d5a5f0-87e6-472b-9297-49030b2b1f7d)

- Si el cargo es "empresa", crea un `Intent` para redirigir al usuario a la actividad `ControlEmpresa`, enviando el correo electrónico como dato adicional.

![Codigo](https://github.com/user-attachments/assets/a77df609-687e-433c-b62a-0b17ff4df48b)

- Si el usuario no es "empresa", obtiene otros datos del perfil (como `rut`, `nombre`, `apellido paterno`, etc.) y los envía a la actividad `VistaPrueba`.
- Termina la actividad actual (`MainActivity`) con `finish()` después de redirigir al usuario.
