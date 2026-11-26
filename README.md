# Generador de intervenciones integrales

App web de una sola página (sin servidor ni base de datos). Genera intervenciones completas (ficha, marco, agenda, sesiones, guía del facilitador y manual del participante) con la API de Gemini y las exporta a PDF y Word. Se puede instalar en el celular como app.

## Archivos (todos van en la raíz del repositorio, sin carpetas)

| Archivo | Para qué sirve |
|---|---|
| `index.html` | La aplicación completa |
| `vercel.json` | Configuración de Vercel (cabeceras de seguridad) |
| `manifest.webmanifest` | Datos para instalarla como app |
| `sw.js` | Permite abrirla aunque haya mala conexión |
| `icon-192.png` y `icon-512.png` | Íconos de la app |
| `README.md` | Estas instrucciones |

## Paso 1. Subir los archivos a GitHub

1. Entra a github.com e inicia sesión.
2. Toca **+** (arriba a la derecha) y luego **New repository**.
3. Nombre del repositorio: `generador-intervenciones`. Elige **Private** si no quieres que sea público (Vercel funciona con ambos). Toca **Create repository**.
4. En la página del repositorio vacío toca **uploading an existing file**.
5. Arrastra o selecciona los 7 archivos de esta carpeta (en el celular: toca **choose your files** y selecciónalos uno por uno o todos a la vez). Importante: súbelos sueltos, no dentro de una carpeta ni en un .zip, porque GitHub no descomprime archivos.
6. Baja y toca **Commit changes**.
7. Comprueba que en la lista del repositorio se vean los 7 archivos en la raíz.

## Paso 2. Publicar en Vercel

1. Entra a vercel.com e inicia sesión con **Continue with GitHub**.
2. Toca **Add New…** y luego **Project**.
3. Si te lo pide, autoriza a Vercel a leer tus repositorios (puedes dar acceso solo a `generador-intervenciones`).
4. Junto a `generador-intervenciones` toca **Import**.
5. En la configuración deja así:
   - **Framework Preset:** Other
   - **Root Directory:** `./`
   - **Build Command:** vacío
   - **Output Directory:** vacío
   - **Install Command:** vacío
6. Toca **Deploy**. Tarda menos de un minuto.
7. Cuando termine verás tu dirección, por ejemplo `https://generador-intervenciones.vercel.app`. Ábrela.

## Paso 3. Primer uso

1. En la app, en **Conexión con Gemini**, pega tu clave de API (se crea en https://aistudio.google.com/app/apikey).
2. Modelo: `gemini-2.5-flash` por defecto. Si Google lo retira, escribe el nombre de un modelo vigente que veas en AI Studio.
3. Para instalarla como app: en Chrome toca el menú ⋮ y luego **Instalar app** (o **Añadir a la pantalla de inicio**). En iPhone, en Safari: **Compartir** y luego **Añadir a pantalla de inicio**.

## Pasar tus proyectos guardados a la nueva dirección

Los proyectos se guardan en el navegador y solo se ven en la dirección donde se crearon. Si ya tienes intervenciones guardadas en otra dirección (por ejemplo `127.0.0.1`):

1. Abre la app en la dirección **anterior**.
2. En **Proyectos guardados** toca **Exportar copia**. Se descarga `proyectos-intervenciones.json`.
3. Abre la app en la dirección **nueva** de Vercel.
4. Toca **Importar copia** y elige ese archivo.
5. Abre el proyecto en **Proyectos guardados**. Si aparece el aviso “Este proyecto usa el formato anterior”, toca **Actualizar al formato nuevo**; si aparece “Generación incompleta”, toca **Retomar generación**.

El archivo de copia no incluye tu clave de API.

## Cómo actualizar la app más adelante

1. En GitHub abre el repositorio, toca **Add file** y luego **Upload files**.
2. Sube el nuevo `index.html` con el mismo nombre (reemplaza al anterior) y toca **Commit changes**.
3. Vercel publica solo en 1 o 2 minutos. Cierra y vuelve a abrir la app para ver los cambios.

## Seguridad y privacidad

- La clave de API **no está en el código ni en GitHub**: cada persona escribe la suya y queda guardada solo en su navegador. No la pegues en ningún archivo del repositorio.
- Lo que escribas o adjuntes se envía a Google (Gemini) para generar el contenido. Evita datos personales sensibles de niños o familias sin la autorización que exija el protocolo de tu organización.
- Si compartes la dirección con otras personas, cada una debe usar su propia clave de API y tendrá sus propios proyectos guardados en su dispositivo.

## Límites a tener en cuenta

- La cuota gratuita de Gemini es pequeña (por ejemplo, 20 solicitudes diarias en algunos modelos). Usa el modo **Ahorro** y, si se agota, espera a que se renueve o activa la facturación en Google AI Studio.
- El PDF se genera con **Guardar como PDF** del diálogo de impresión. El Word se descarga como archivo `.doc`.
