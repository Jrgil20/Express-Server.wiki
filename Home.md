Welcome to the animated-parakeet wiki!

Sistema de inicio de sesión básico utilizando HTML, CSS y JavaScript con Express.js en el lado del servidor. 
pasos generales:

1. **Crea el servidor con Express.js**
   - [Inicializa un nuevo proyecto node.js](/Jrgil20/animated-parakeet/wiki/inicializa-nuevo-proyecto-node.js)
   - [Instala Express.js.](https://github.com/Jrgil20/animated-parakeet/wiki/instalar-Express.js)
   - Crea un nuevo archivo de servidor, [por ejemplo](https://github.com/Jrgil20/animated-parakeet/wiki/Archivo-Server.js), `server.js`.
   - [En este archivo](https://github.com/Jrgil20/animated-parakeet/wiki/server.js), importa Express y configura un servidor básico.

2. **Crea las rutas de inicio de sesión y registro**
   - Crea una ruta POST para el registro (`/register`).
   - Crea una ruta POST para el inicio de sesión (`/login`).
   - Por ahora, estas rutas solo devolverán un mensaje de éxito.

3. **Crea el HTML para las páginas de inicio de sesión y registro**
   - Crea un archivo `register.html` con un formulario para el registro.
   - Crea un archivo `login.html` con un formulario para el inicio de sesión.
   - Ambos formularios deben enviar una solicitud POST a las rutas correspondientes en tu servidor Express.

4. **Crea el CSS para las páginas de inicio de sesión y registro**
   - Crea un archivo CSS para dar estilo a tus páginas.

5. **Crea el JavaScript para manejar las solicitudes de inicio de sesión y registro**
   - Crea un archivo JavaScript que se ejecutará en el navegador.
   - Este archivo debe capturar los eventos de envío de los formularios y enviar una solicitud POST al servidor.
