# Bellevue Sports Media
## Sitio de presentación comercial para una agencia del mundo del deporte

**[Ver sitio](https://www.bellevuesportsmedia.com/)** · **[Ver código](https://github.com/bellevuemediaa/ballevuepag)** · **[Portfolio de Joaquín Servio](https://joaquinservio.com)**

![Vista del sitio Bellevue Sports Media publicada en mi portfolio](https://www.joaquinservio.com/_next/image?url=%2Fprojects%2Fbellevue-sports-media.png&w=3840&q=86)

| | |
| --- | --- |
| Tipo de proyecto | Sitio institucional y portfolio para una agencia deportiva |
| Mi rol | Desarrollo frontend del sitio |
| Objetivo | Darle a la agencia una web para usar al presentarse ante potenciales clientes y marcas |
| Stack | HTML, CSS y JavaScript con módulos ES |
| Entrega | Sitio publicado, páginas por audiencia, portfolio y formulario de consulta |

## Contexto y problema

Bellevue trabaja con identidad, comunicación y contenido para el mundo del deporte. Entre sus actividades están la búsqueda de patrocinios con marcas y la producción de piezas vinculadas a los partidos, como publicaciones posteriores a cada encuentro.

Necesitaba una web que pudiera compartir al presentarse: un lugar para explicar qué hace, a quién ayuda y qué trabajos puede mostrar. El objetivo del sitio era apoyar esa presentación comercial y facilitar una consulta.

## Mi aporte y alcance

Mi participación fue desarrollar la web que presenta a la agencia. La implementación organiza servicios y trabajos, permite recorrer distintas áreas y ofrece un punto de contacto. La búsqueda y negociación de patrocinios, los contenidos deportivos y las piezas gráficas exhibidas son trabajo de Bellevue; el caso de estudio describe mi aporte al sitio.

## Organización de la experiencia

```mermaid
flowchart LR
  A["Presentación de Bellevue"] --> B["Servicios y forma de trabajo"]
  B --> C{"Audiencia"}
  C --> D["Futbolistas"]
  C --> E["Clubes"]
  C --> F["Empresas"]
  C --> G["Marcas"]
  D --> H["Trabajos y consulta"]
  E --> H
  F --> H
  G --> H
```

La portada presenta la propuesta de la agencia. Luego se explican sus capacidades, forma de trabajo y públicos. El portfolio conduce a páginas específicas para futbolistas, clubes, empresas y marcas, de modo que una persona pueda encontrar ejemplos relacionados con su necesidad.

| Decisión de implementación | Aporte a la presentación comercial |
| --- | --- |
| Páginas diferenciadas por audiencia | Ordenar una oferta amplia y mostrar material relevante para cada visitante |
| Servicios con detalles en un diálogo | Permitir ampliar información sin abandonar la portada |
| Portfolio con galerías y enlaces a publicaciones | Mostrar ejemplos concretos del trabajo de la agencia |
| Interfaz en inglés y español | Ofrecer ambas versiones dentro del mismo sitio |
| Formulario que identifica el tipo de contacto | Recibir una consulta con contexto sobre quién escribe y qué necesita |

## Implementación técnica

El proyecto usa HTML, CSS y módulos JavaScript, sin un paso de compilación.

- **Contenido separado de la interfaz:** `data/content.js` define audiencias, servicios, proceso y proyectos. `components.js` los renderiza y escapa caracteres del contenido insertado en HTML.
- **Páginas internas:** `category-page.js` implementa secciones expandibles, historias, galerías y vistas ampliadas según la categoría.
- **Galería de futbolistas:** incluye anterior/siguiente, selección de imagen, pausa y controles de teclado y táctiles. La reproducción automática se detiene al ocultar la pestaña.
- **Idiomas:** `i18n.js` mantiene inglés/español y guarda la elección en `localStorage`. También traduce contenido incorporado dinámicamente.
- **Formulario:** `main.js` envía la consulta a FormSubmit, bloquea envíos simultáneos, aplica un tiempo límite de 15 segundos y muestra mensajes de estado. Si no puede confirmar el envío, conserva los campos y ofrece contacto por correo.
- **Animación:** las transiciones de navegación y los efectos de desplazamiento se implementan con CSS, eventos y `requestAnimationFrame`.

### Mapa del repositorio

| Ruta | Responsabilidad |
| --- | --- |
| [index.html](https://github.com/bellevuemediaa/ballevuepag/blob/main/index.html) | Estructura de la portada y formulario |
| [components.js](https://github.com/bellevuemediaa/ballevuepag/blob/main/components.js) | Renderizado de servicios, audiencias, proceso y proyectos |
| [main.js](https://github.com/bellevuemediaa/ballevuepag/blob/main/main.js) | Navegación, interacción, animaciones y envío de consultas |
| [category-page.js](https://github.com/bellevuemediaa/ballevuepag/blob/main/category-page.js) | Comportamiento de las páginas internas y galerías |
| [i18n.js](https://github.com/bellevuemediaa/ballevuepag/blob/main/i18n.js) | Traducciones y persistencia del idioma |
| `data/` | Contenido y datos de los trabajos |
| `footballers/`, `clubs/`, `companies/`, `brands/` | Páginas por audiencia |
| `styles.css`, `assets/` | Sistema visual y recursos |

## Cómo ejecutarlo

Con Git y Python 3 instalados:

```bash
git clone https://github.com/bellevuemediaa/ballevuepag.git
cd ballevuepag
python -m http.server 3000
```

Abrir `http://localhost:3000`. Usar HTTP local en lugar de abrir `index.html` con `file://`, porque el sitio importa módulos JavaScript. No hay instalación de dependencias ni comando de build.

Para probar una copia sin enviar consultas a la agencia, sustituir primero el destino del formulario y del envío AJAX. El formulario publicado pertenece al sitio comercial.

## Resultado y evidencia

La entrega verificable es un sitio institucional publicado con servicios, portfolio, páginas segmentadas y un canal de consulta. Se revisaron la portada y la página de futbolistas, y se contrastó la descripción técnica con el código público.

Las métricas deportivas, visualizaciones y alcance que aparecen en el portfolio describen el trabajo de Bellevue. No son métricas de desempeño de esta web ni resultados que corresponda atribuir al desarrollo frontend. No se incorporan cifras de leads, acuerdos comerciales o conversiones sin un informe que las respalde.

## Decisiones y próximos pasos

Separar contenido y comportamiento facilita actualizar trabajos sin reescribir toda la interfaz. La traducción en el navegador resuelve dos idiomas en un sitio estático, aunque una evolución podría usar rutas por idioma y metadatos específicos.

Antes de una auditoría de accesibilidad completa, conviene revisar el movimiento: la implementación actual fuerza `motion-full` en algunos recorridos aunque detecta `prefers-reduced-motion`. La existencia de controles y atributos ARIA no implica por sí sola conformidad con un estándar.

El formulario depende de un proveedor externo. La alternativa por correo y los mensajes de error hacen explícito ese límite; la entrega real de consultas debe comprobarse con la agencia.

## Qué muestra este proyecto

Capacidad para traducir una necesidad de presentación comercial en una arquitectura de información, desarrollar una experiencia con múltiples páginas y organizar contenido, interacción, idiomas y estados de un formulario.

**Desarrollo web: Joaquín Servio / JS Studio.**

