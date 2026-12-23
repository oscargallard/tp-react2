# Portal UPATecO

Aplicación web desarrollada con React y Vite para el Trabajo Práctico de
Programación Web II. Permite enviar consultas a la Universidad Provincial
UPATecO y visualizar su ubicación en Google Maps.

## Funcionalidades

- Formulario de contacto con nombre, correo electrónico y mensaje.
- Validación nativa de los campos del formulario.
- Envío de consultas mediante EmailJS.
- Estados visuales de envío, éxito y error.
- Mapa integrado de Google Maps con la ubicación de UPATecO.
- Diseño adaptable para dispositivos móviles y de escritorio.

## Tecnologías

- React 19
- Vite 8
- EmailJS Browser
- CSS
- GitHub Actions y GitHub Pages

## Requisitos

- Node.js 22 o superior.
- npm 10 o superior.

## Instalación y ejecución local

1. Instalar las dependencias:

   ```bash
   npm ci
   ```

2. Iniciar el servidor de desarrollo:

   ```bash
   npm run dev
   ```

3. Abrir la dirección que muestra Vite en la consola, normalmente
   `http://localhost:5173/tp-react2/`.

## Configuración de EmailJS

El formulario utiliza actualmente valores de ejemplo en `src/App.jsx`. Para
habilitar el envío real:

1. Crear una cuenta y un servicio de correo en
   [EmailJS](https://www.emailjs.com/).
2. Crear una plantilla que utilice las variables `title`, `name`, `email` y
   `message`.
3. Reemplazar los valores de `SERVICE_ID`, `TEMPLATE_ID` y `PUBLIC_KEY` en
   `src/App.jsx`.

Ejemplo:

```js
const SERVICE_ID = "service_id";
const TEMPLATE_ID = "template_id";
const PUBLIC_KEY = "public_key";
```

Sin credenciales válidas de EmailJS, el envío mostrará un mensaje de error.

## Scripts disponibles

| Comando | Descripción |
| --- | --- |
| `npm run dev` | Inicia el servidor de desarrollo. |
| `npm run build` | Genera la versión de producción en `dist`. |
| `npm run preview` | Previsualiza localmente el contenido compilado. |
| `npm run lint` | Ejecuta el análisis de código con Oxlint. |
| `npm run deploy` | Publica manualmente el directorio `dist`. |

## Despliegue en GitHub Pages

La configuración base de Vite usa `/tp-react2/` como ruta para GitHub Pages.

El workflow ubicado en `.github/workflows/deploy.yml` compila e publica
automáticamente la aplicación cuando se realiza un push a la rama `main`.

En GitHub, configurar:

**Settings → Pages → Build and deployment → Source → GitHub Actions**

La aplicación publicada estará disponible en:

```text
https://oscargallard.github.io/tp-react2/
```
