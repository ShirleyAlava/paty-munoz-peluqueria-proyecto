# Paty Muñoz Peluquería — Proyecto Unidad 2

Sitio web de **Paty Muñoz Peluquería**, negocio de belleza ubicado en Santo Domingo de los Tsáchilas, Ecuador. El sitio fue desarrollado con **HTML y CSS**, aplicando la filosofía **Mobile First** y diseño adaptable (responsive design) para celulares, tablets y computadoras.

**Asignatura:** Fundamentos de Sistemas Web
**Institución:** Universidad de las Fuerzas Armadas ESPE, Sede Santo Domingo
**Integrantes:** Shirley Alava y Alexis Bastidas
**Repositorio:** https://github.com/ShirleyAlava/paty-munoz-peluqueria-proyecto

---

## ¿De qué trata el proyecto?

Paty Muñoz Peluquería ofrece servicios de cabello, uñas, maquillaje, peinados, cejas y pestañas, con atención personalizada de la estilista Paty Muñoz. El proyecto busca darle al negocio un sitio web donde sus clientes puedan:

- Conocer los **servicios y sus precios**.
- Ver **trabajos realizados**, el local por dentro y por fuera.
- Conocer a la **estilista** y su forma de atención.
- Encontrar la **ubicación, el horario y los datos de contacto**.
- **Solicitar una cita** desde el celular o la computadora.

**Objetivo de la Unidad 2:** mejorar la presentación visual, la organización, la usabilidad y la experiencia de navegación del sitio de la Unidad 1, aplicando hojas de estilo CSS y la filosofía Mobile First, con buenas prácticas de diseño web y gestión del proyecto en Git y GitHub.

## ¿Qué se hizo en la Unidad 1?

En la Unidad 1 se eligió la empresa real **Paty Muñoz Peluquería**, se recolectó su información (servicios, precios, horario, ubicación, contacto, redes sociales, fotos y videos del local y de los trabajos) y se construyó la **estructura del sitio solo con HTML**, sin estilos. Esto fue lo que se hizo:

1. **Cinco páginas enlazadas:** inicio, servicios y precios, galería, agendar cita y Conoce a Paty, con un menú de navegación en cada una.
2. **Estructura básica del documento:** `<!DOCTYPE html>`, `<html lang="es">`, `<head>` con `meta charset`, `meta viewport` y `title`, y `<body>`.
3. **Textos:** títulos `h1`, `h2` y `h3`, párrafos, y etiquetas de formato como `strong`, `em`, `mark` y `sup`.
4. **Listas:** listas desordenadas y anidadas para las categorías de servicios, y listas ordenadas (con `type="A"`) para el horario y los pasos para reservar.
5. **Enlaces:** enlaces entre páginas, enlaces internos con anclas (`#quienes`, `#horario`, `#contacto`), enlaces de teléfono (`tel:`), de correo (`mailto:`) y a las redes sociales con `target="_blank"`.
6. **Tabla de precios:** con `caption`, encabezados `th` y celdas combinadas con `colspan` y `rowspan` para agrupar los servicios por categoría.
7. **Multimedia:** imágenes con texto alternativo (`alt`), audio de bienvenida con `<audio>`, videos del local y de un trabajo con `<video>`, y el mapa de Google Maps con `<iframe>`.
8. **Formulario de citas:** organizado con `fieldset` y `legend`, con campos de texto, correo, teléfono (con `pattern`), fecha, hora, número, casillas de verificación, lista desplegable con `select` y `optgroup`, área de comentario y botones de enviar y limpiar, usando validaciones como `required`, `minlength` y `maxlength`.
9. **Repositorio en GitHub:** el proyecto se subió a GitHub trabajando con ramas.

## ¿Qué se hizo en la Unidad 2?

En la **Unidad 1** se construyó la estructura del sitio solo con **HTML**: las 5 páginas con encabezados, párrafos, listas, tabla, imágenes, audio, video, formulario y enlaces, pero sin estilos.

En la **Unidad 2** se continuó con el mismo sitio y se le dio diseño con **CSS**, aplicando la filosofía **Mobile First**. Esto es lo que se agregó y mejoró:

1. **Hojas de estilo CSS externas:** se creó un archivo CSS por cada página (`index.css`, `servicios.css`, `galeria.css`, `citas.css` y `paty.css`) dentro de la carpeta `styles`, enlazado desde el `<head>` de cada HTML.
2. **Diseño Mobile First:** primero se diseñó para celular y después se adaptó a tablet y computadora con tres media queries, que van al final de cada CSS (481 px, 768 px y 1024 px).
3. **Identidad corporativa:** se definió una paleta de colores en negro, blanco y dorado, tomada del letrero y del logotipo del local, y se guardó en variables dentro de `:root`.
4. **Tipografía:** se usaron dos fuentes de Google Fonts, Poppins para el texto y Great Vibes para el nombre de la marca y los títulos.
5. **Encabezado y menú:** el menú se ordena con Flexbox, se resalta la página en la que está el usuario y, desde tablet, queda fijo arriba al bajar.
6. **Portada con imagen de fondo:** cada página tiene una portada con la foto del local de fondo y el título sobre una caja oscura semitransparente.
7. **Íconos SVG:** se agregó la carpeta `iconos` con 15 íconos en formato SVG, que aparecen en el menú, en los datos de contacto y en los botones del formulario.
8. **Contenido organizado con Grid y Flexbox:** tarjetas de servicios, galería de fotos, pasos numerados, columnas del pie de página y campos del formulario que cambian de una a varias columnas según el tamaño de la pantalla.
9. **Tabla de precios adaptable:** la tabla de servicios cambia el tamaño de letra y el espacio entre celdas en pantallas grandes.
10. **Formulario de citas con estilo:** campos con bordes redondeados, un color al recibir el foco y botones de Enviar y Limpiar con íconos.
11. **Imágenes y medios adaptables:** fotos, videos y mapa con `max-width: 100%`, para que no se desborden en ninguna pantalla.
12. **Pie de página nuevo:** con la marca, el contacto, las redes sociales y el horario, en columnas.
13. **Rutas corregidas:** se arreglaron los enlaces e imágenes entre `index.html` y la carpeta `pages` (uso de `../`).
14. **Trabajo en equipo con Git y GitHub:** cada integrante trabajó en su propia rama y los cambios se integraron con pull requests en `desarrollo`, `pruebas` y `main`.

## Páginas del sitio

| Página | Archivo | Contenido |
|---|---|---|
| Inicio | `index.html` | Portada, quiénes somos, servicios, horario, contacto y mapa |
| Servicios y precios | `pages/servicios.html` | Tabla de servicios con precios y pasos para reservar |
| Galería | `pages/galeria.html` | Fotos de trabajos, audio de bienvenida, foto del local y videos |
| Agendar cita | `pages/citas.html` | Formulario para solicitar una cita |
| Conoce a Paty | `pages/paty.html` | Perfil de la estilista, especialidades y atención |

## Estructura del proyecto

```
paty-munoz-peluqueria-proyecto
├── audio/          Audio de bienvenida
├── iconos/         Íconos SVG del menú y de los contactos
├── imagenes/       Logo, fotos del local, trabajos y retrato
├── pages/          Páginas internas del sitio
│   ├── servicios.html
│   ├── galeria.html
│   ├── citas.html
│   └── paty.html
├── styles/         Una hoja de estilos por cada página
│   ├── index.css
│   ├── servicios.css
│   ├── galeria.css
│   ├── citas.css
│   └── paty.css
├── video/          Videos del local y de trabajos
├── index.html      Página de inicio
└── README.md
```

## Distribución del trabajo

| Integrante | HTML | CSS |
|---|---|---|
| Shirley Alava | `index.html`, `pages/servicios.html`, `pages/paty.html` | `index.css`, `servicios.css`, `paty.css` y carpeta `iconos` |
| Alexis Bastidas | `pages/galeria.html`, `pages/citas.html` | `galeria.css`, `citas.css` |

## Diseño

### Paleta de colores

Basada en la identidad de la peluquería: el letrero negro del local, la letra blanca del logotipo y el dorado como color de acento.

| Variable | Color | Uso |
|---|---|---|
| `--color-oscuro` | `#111111` | Menú, portada y pie de página |
| `--color-texto` | `#1e1e1e` | Texto principal |
| `--color-texto-suave` | `#5c5c5c` | Textos de ayuda y pies de foto |
| `--color-borde` | `#e7e3dc` | Bordes de tarjetas y campos |
| `--color-fondo` | `#faf7f2` | Fondo de la página |
| `--color-blanco` | `#ffffff` | Tarjetas y secciones claras |
| `--color-principal` | `#b08a4f` | Dorado de botones, líneas y menú activo |
| `--color-enlace` | `#8a6a35` | Enlaces |
| `--color-suave` | `#f3e8d6` | Franja de enlaces internos y resaltados |

### Tipografía

- **Poppins**: texto general del sitio.
- **Great Vibes**: nombre de la marca y títulos de las portadas.

## Filosofía Mobile First

Los estilos base de cada archivo CSS están pensados para celulares pequeños (hasta 480 px). Luego se agregan, al final de cada hoja de estilos, tres media queries que adaptan el diseño a pantallas más grandes:

| Media query | Dispositivo | Cambios principales |
|---|---|---|
| `@media (min-width: 481px)` | Celular grande | Logo más grande, más espacio en la portada y pie de página en dos columnas |
| `@media (min-width: 768px)` | Tablet | Menú en una fila y fijo arriba, contenido en dos columnas |
| `@media (min-width: 1024px)` | Computadora | Tarjetas, fotos y pie de página en tres o cuatro columnas |

### Técnicas CSS utilizadas

- Selectores de etiqueta, clase y descendientes, y pseudoclases `:hover`, `:focus`, `:first-child`, `:last-child` y `:nth-child()`.
- Modelo de caja con `box-sizing: border-box`, `margin`, `padding`, `border` y `border-radius`.
- **Flexbox** para el menú, los botones y los bloques de texto con imagen.
- **CSS Grid** para las tarjetas de servicios, la galería y las columnas del pie de página.
- Fondos con `background-image`, `background-size: cover` y colores `rgba` para la portada.
- Unidades relativas (`%`, `rem`, `vw`) y la función `clamp()` para el tamaño de los títulos.
- `max-width: 100%` en imágenes, videos y mapa para evitar desbordamientos horizontales.
- `position: sticky` para mantener el menú visible en tablet y computadora.

## Gestión con Git y GitHub

El proyecto se trabajó con las siguientes ramas:

| Rama | Uso |
|---|---|
| `main` | Versión final del sitio |
| `pruebas` | Revisión del sitio en celular, tablet y computadora antes de pasar a `main` |
| `desarrollo` | Integración del trabajo de los dos integrantes |
| `feature-shirley` | Trabajo individual de Shirley Alava |
| `feature-alexis` | Trabajo individual de Alexis Bastidas |

Flujo de trabajo: cada integrante trabajó en su rama `feature`, integró sus cambios en `desarrollo` mediante pull requests, luego se pasó a `pruebas` para revisar el sitio y, finalmente, a `main`.

## Cómo ver el sitio

1. Clonar el repositorio:
   ```
   git clone https://github.com/ShirleyAlava/paty-munoz-peluqueria-proyecto.git
   ```
2. Abrir el archivo `index.html` en el navegador o con la extensión Live Server de Visual Studio Code.
3. Para probar el diseño adaptable, presionar **F12** y luego **Ctrl + Shift + M**, y revisar anchos de 360 px, 768 px y 1280 px.