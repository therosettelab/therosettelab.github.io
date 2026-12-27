# Rosette Lab Notes · tu blog de investigación

Blog en inglés hecho con [Quarto](https://quarto.org) y publicado gratis en GitHub Pages. Cada vez que guardas un cambio en GitHub, el blog se actualiza solo en 1 a 3 minutos.

## Qué hay en esta carpeta

| Archivo o carpeta | Para qué sirve |
|---|---|
| `_quarto.yml` | Nombre del blog, dirección web, menú y redes sociales |
| `index.qmd` | Portada con la lista de entradas |
| `about.qmd` | Página «About» |
| `posts/` | Una carpeta por entrada. La primera es `posts/2026-12-cnib-2026-poster/` |
| `_plantillas/nueva-entrada.qmd` | Plantilla para cada entrada nueva (no se publica) |
| `_templates/` | Diseño de la portada tipo revista y del archivo de entradas |
| `styles/` | Colores y letras (`light.scss` modo claro, `dark.scss` modo oscuro) |
| `images/logo.svg` | Logo provisional: reemplázalo por tu logo de rosa de circuito con el mismo nombre |
| `fonts/` | Tipografías del blog (licencia libre SIL OFL) |
| `.github/workflows/publish.yml` | La «receta» que publica el blog automáticamente |

## Publicarlo por primera vez (unos 20 minutos, sin instalar nada)

1. Crea tu cuenta en [github.com](https://github.com). Si tu usuario es `therosettelab`, tu blog quedará en `https://therosettelab.github.io`. Si eliges otro usuario, cambia `site-url` en `_quarto.yml` por `https://TU-USUARIO.github.io`.
2. Crea un repositorio nuevo (botón **New**) llamado `therosettelab.github.io` (o `TU-USUARIO.github.io`), márcalo como **Public** y no agregues README.
3. (Si usas GitHub Desktop: en «Create Repository» deja Git ignore y License en None.) En la página del repositorio vacío, entra a **uploading an existing file** y arrastra **todo el contenido** de esta carpeta (no la carpeta misma). Luego **Commit changes**.
   - En Mac la carpeta `.github` está oculta. En Finder presiona **Cmd + Shift + .** para verla y arrástrala también.
   - Si aun así no se sube: en el repositorio usa **Add file → Create new file**, escribe el nombre `.github/workflows/publish.yml`, pega el contenido de ese archivo y haz **Commit changes**.
4. Ve a **Settings → Pages → Build and deployment → Source** y elige **GitHub Actions**.
5. Abre la pestaña **Actions** y espera la palomita verde. Si la primera vez falló porque aún no hacías el paso 4, entra al flujo y pulsa **Re-run all jobs**.
6. Abre `https://therosettelab.github.io`. ¡Listo!

## La entrada del póster CNIB 2026

- **No se sube a GitHub.** Su carpeta está en `.gitignore`: la ves en tu Mac con la vista previa, pero no se sube ni aparece en el blog publicado. Si algún día quieres publicarla, borra su línea en `.gitignore`.
- **Fechas:** la entrada muestra *Presented: October 2026* (fecha del congreso, campo `date`) y *Written up: December 2026* (campo `date-modified`). Para el día exacto, cambia `date: 2026-10-15`.
- **Póster (imagen principal):** ya está conectado como imagen de la portada y del inicio de la entrada. Exporta tu PDF a JPEG desde Vista Previa (Archivo → Exportar…, formato JPEG, 150 ppp) y guárdalo como `poster.jpg` en `posts/2026-12-cnib-2026-poster/`, reemplazando la imagen provisional. Copia también el PDF como `poster.pdf` para el botón de descarga, o borra la línea `[Download the poster (PDF)]` si no lo quieres. La ilustración de los ojos (`cover.png`) ahora aparece en la sección «The idea».
- **What I learned:** está en primera persona; ajústala a lo que tú viviste.
- **Opcional:** pon tu nombre completo en `posts/_metadata.yml` (`author`) y en `about.qmd`, y cambia `citation: false` a `citation: true`.

## Escribir una entrada nueva

### Opción A · Desde el navegador (como en Blogger)

1. En tu repositorio entra a la carpeta `posts/` y elige **Add file → Create new file**.
2. Escribe el nombre `2027-01-nombre-corto/index.qmd` (la barra `/` crea la carpeta).
3. Pega el contenido de `_plantillas/nueva-entrada.qmd`, llénalo y haz **Commit changes**.
4. Para imágenes: entra a esa carpeta y usa **Add file → Upload files**.
5. Mientras diga `draft: true`, la entrada no se publica. Cámbialo a `false` cuando esté lista.

### Opción B · Editor visual en tu Mac (se ve como Word)

1. Instala [VS Code](https://code.visualstudio.com), su extensión **Quarto** y [GitHub Desktop](https://desktop.github.com).
2. Con GitHub Desktop, clona tu repositorio.
3. Abre la entrada en VS Code y usa el comando **Quarto: Edit in Visual Mode** (Cmd + Shift + P para buscarlo). Verás títulos, negritas e imágenes como en un documento normal.
4. En GitHub Desktop: **Commit** y después **Push**. El blog se actualiza solo.
5. Si quieres ver la vista previa en tu Mac antes de subir, instala Quarto desde [quarto.org](https://quarto.org/docs/get-started/) y usa **Quarto: Preview** en VS Code.

## La portada tipo revista

La portada del blog siempre muestra la entrada más reciente, con el estilo de la Gaceta. Sus textos salen de estos campos del encabezado de la entrada:

| Campo | Qué es | Ejemplo |
|---|---|---|
| `cover-kicker` | Palabra enorme de arriba | `CNIB 2026` |
| `cover-deck` | Frase entre paréntesis | `(Mexico's national congress of biomedical engineering, in Oaxaca)` |
| `cover-headline` | Titular; lo que va entre `[[ ]]` sale en color | `My first poster: AI to spot [[asymmetric optic discs]]` |
| `cover-tease` | Línea bajo la imagen | `One framework, two worlds` |
| `cover-section` | Sección | `Conference` |
| `cover-issue` | Número de la entrada | `1` |
| `cover-caption` y `cover-credit` | Pie de foto y crédito | `The image shows…` / `Illustration: Rosette Lab.` |

La imagen es la del campo `image`. Se ve mejor si tiene fondo azul marino oscuro (#0a1228), como la de la primera entrada.

## Formato básico

| Escribes | Se ve |
|---|---|
| `## Título de sección` | Un subtítulo |
| `**texto**` | **negrita** |
| `*texto*` | *cursiva* |
| `[texto](https://enlace.com)` | un enlace |
| `![Pie de figura](imagen.png)` | una imagen de la misma carpeta |
| `- elemento` | una lista |
| `[@mader2011]` | una cita de tu archivo `references.bib` |

## Referencias con Zotero

1. En Zotero, clic derecho en la colección de la entrada → **Export Collection…** → formato **BibTeX**.
2. Guárdalo como `references.bib` dentro de la carpeta de esa entrada.
3. Cita con `[@clave]`. Recomendado: el complemento **Better BibTeX** para tener claves estables, como `mader2011`.

## Notebooks de Python

Para una entrada con código y gráficas, guarda tu notebook **ya ejecutado** como `index.ipynb` dentro de una carpeta de `posts/`. La primera celda debe ser de tipo **Raw** con este encabezado:

```
---
title: "Baseline model on public fundus images"
date: 2027-02-10
categories: [deep learning, ophthalmology]
---
```

Quarto lo publica con sus resultados tal como están, sin volver a ejecutarlo. Evita bloques de código ejecutable dentro de archivos `.qmd`, porque el servidor de GitHub que publica el blog no tiene Python.

## Cambiar colores, nombre o redes

- Colores: primeras líneas de `styles/light.scss` y `styles/dark.scss`. `$rl-bright` es el color de los titulares sobre fondo oscuro; para el azul de la Gaceta usa `#7cc4f2`.
- Nombre, menú y redes sociales: `_quarto.yml`.
