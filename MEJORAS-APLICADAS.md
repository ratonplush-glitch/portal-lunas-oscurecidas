# Mejoras visuales del Portal de Consultas de Lunas Oscurecidas

## Qué se modificó
- Se actualizó la presentación de la consulta pública para acercarla al diseño de referencia: encabezado verde con línea dorada, logotipos laterales, título dorado, panel gris de consulta, controles alineados y pie verde.
- Se conservó el CAPTCHA actual de Google reCAPTCHA («No soy un robot»).
- Se conservaron los campos completos de resultado: placa, número de certificado, categoría, marca, modelo, color, motor, serie, año, fecha de emisión y propietario.
- Se mantuvo la consulta contra la misma ruta `/api/importar/consulta/:tipo/:valor`.
- Se reforzó la apertura del certificado: el botón «VER CERTIFICADO PDF» abre la URL del PDF adjunto y valida que sea HTTP/HTTPS antes de abrirla.
- Se ajustó la presentación para móviles y para tablas anchas.

## Archivo activo que debes reemplazar
El archivo actualizado es **`consulta.html` en la raíz del proyecto**. El `server.js` de la raíz sirve ese archivo en la ruta `/consulta`.

El proyecto contiene una copia antigua en `frontend/pages/consulta.html`; no la confundas con la página activa del despliegue actual de Vercel.

## Qué se dejó intacto
No se modificaron `server.js`, las rutas API, la conexión a MongoDB, la lectura de PDF, el almacenamiento en Vercel Blob, el CAPTCHA ni la estructura de los registros. El panel administrativo y los datos existentes se conservaron.

## Preparación del proyecto
Se omitieron las carpetas `node_modules` para que el ZIP sea más ligero y pueda subirse a GitHub. Después de extraer el proyecto, ejecuta `npm install` en la raíz si vas a probarlo localmente.

Por seguridad, no se incluyó `backend/.env`, porque contenía credenciales. El archivo `.env.example` muestra las variables del despliegue actual. En Vercel conserva las variables que ya utiliza el proyecto; no reemplaces sus valores por los espacios vacíos del ejemplo.

**Importante:** el archivo `backend/.env` del ZIP original contenía una credencial de Cloudinary. Como esa credencial quedó expuesta en el archivo compartido, se recomienda rotar el secreto de Cloudinary desde su panel, aunque el despliegue actual use Vercel Blob.
