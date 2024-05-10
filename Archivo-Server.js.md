Para crear el archivo `server.js` en tu proyecto, sigue estos pasos:

1. En Visual Studio Code, ve al Explorador de archivos (el icono de los dos documentos en la barra lateral izquierda).

2. Haz clic con el botón derecho en el espacio en blanco en el Explorador de archivos y selecciona `New File`.

3. Escribe `server.js` y presiona Enter.

4. Ahora deberías tener un nuevo archivo `server.js` en tu proyecto. Haz clic en él para abrirlo.

5. En `server.js`, puedes comenzar a escribir tu servidor Express. Aquí tienes un ejemplo de un servidor Express básico:

```javascript
const express = require('express');
const app = express();
const port = 3000;

app.get('/', (req, res) => {
  res.send('Hola Mundo!');
});

app.listen(port, () => {
  console.log(`Servidor corriendo en http://localhost:${port}`);
});
```

Este código crea un nuevo servidor Express que escucha en el puerto 3000. Cuando visitas http://localhost:3000 en tu navegador, deberías ver el mensaje 'Hola Mundo!'.