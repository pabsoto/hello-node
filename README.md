# hello-node — Docker + Node.js

Estudiante: Pablo Eduardo Soto Flores

## Descripción

Aplicación mínima en Node.js que levanta un servidor HTTP con el módulo nativo `http`
y responde con el mensaje "¡Hola desde Docker y Node.js!" en el puerto 3000.
La aplicación fue empaquetada en una imagen Docker basada en `node:20-alpine`
y ejecutada dentro de un contenedor, mapeando el puerto 8080 de la máquina
anfitriona al puerto 3000 del contenedor.

## Comando para construir la imagen

\`\`\`bash
docker build -t hello-node:1.0 .
\`\`\`

## Comando para ejecutar el contenedor

\`\`\`bash
docker run -d --name hello-node-container -p 8080:3000 hello-node:1.0
\`\`\`

## Evidencia

### docker images

![docker images](screenshots/dockerimage.jpg)

### docker run

![docker images](screenshots/dockerrun.jpg)

### docker ps

![docker ps](screenshots/dockerps.jpg)

### Aplicación funcionando en el navegador

![navegador](screenshots/navegador.jpg)