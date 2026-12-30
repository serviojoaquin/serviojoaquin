# High Security Films
## Landing para una campaña publicitaria con contacto por WhatsApp

**[Ver sitio](https://highsecurityfilms.com.ar)** · **[Ver código](https://github.com/serviojoaquin/highsecurityfilms)** · **[Portfolio de Joaquín Servio](https://joaquinservio.com)**

![Vista de la landing High Security Films publicada en mi portfolio](https://www.joaquinservio.com/_next/image?url=%2Fprojects%2Fhigh-security-films-hero.webp&w=3840&q=86)

| | |
| --- | --- |
| Tipo de proyecto | Trabajo para un negocio de laminados de seguridad y polarizados |
| Mi rol | Desarrollador de la landing de destino de una campaña |
| Objetivo | Llevar al visitante desde la publicidad hasta una consulta por WhatsApp |
| Stack | HTML, CSS, JavaScript; GSAP para animaciones de entrada |
| Entrega | Sitio publicado con dominio propio y páginas de trabajos reales |

## Contexto y problema

High Security Films realizó una campaña publicitaria con una agencia de marketing. Mi participación fue desarrollar la landing a la que llegaban las personas desde esa campaña.

La publicidad debía captar la atención; la web debía continuar ese recorrido, explicar el servicio, aportar elementos de confianza y facilitar que el visitante escribiera por WhatsApp. Esto definió una acción principal concreta: consultar un presupuesto.

## Alcance de mi aporte

Mi aporte fue el desarrollo de la experiencia web: estructura de la landing, adaptación de la interfaz a distintos tamaños de pantalla, navegación, recursos visuales e interacción con los enlaces de contacto. La campaña y su gestión correspondieron a la agencia de marketing. Los trabajos, testimonios y antecedentes comerciales que aparecen en la web son contenido del negocio.

## Recorrido y solución

```mermaid
flowchart LR
  A["Publicidad de la campaña"] --> B["Landing: propuesta y servicio"]
  B --> C["Trabajos reales y niveles de protección"]
  C --> D["Consulta por WhatsApp"]
  B --> D
```

La portada presenta el servicio y un acceso directo al presupuesto. Las secciones siguientes explican para quién es la propuesta, muestran la trayectoria del negocio, permiten explorar niveles de protección y presentan trabajos, fotos y videos. Los llamados a la acción se repiten durante el recorrido para que consultar no dependa de llegar al final de la página.

| Decisión visible en la implementación | Motivo |
| --- | --- |
| Enlaces a WhatsApp con mensaje predefinido | Reducir los pasos necesarios para iniciar una consulta sobre el servicio |
| CTA en portada, secciones y cierre | Mantener disponible la acción principal después de leer distintas partes |
| Páginas específicas por nivel de protección | Permitir profundizar en un trabajo sin concentrar toda la información en la landing |
| Fotos, videos y testimonios del negocio | Dar contexto al servicio con evidencia del trabajo realizado |
| Menú móvil y grillas adaptables | Facilitar la exploración desde celular y escritorio |

## Implementación técnica

El sitio se sirve como archivos estáticos: no necesita compilación ni un backend propio para mostrar contenido o abrir WhatsApp.

- **Multimedia:** el código usa `IntersectionObserver` para cargar y reproducir videos de trabajos cuando entran en pantalla. Los pausa cuando salen de vista y cuando la pestaña queda oculta.
- **Navegación:** el menú mantiene `aria-expanded`, admite cierre con Escape y se cierra al elegir una sección. El script también redirige anclas antiguas a las secciones actuales.
- **Interfaz adaptable:** las hojas de estilo reorganizan las grillas en distintos anchos de pantalla.
- **Movimiento:** GSAP anima la entrada cuando está disponible; existe una alternativa que revela el contenido si esa biblioteca no carga. CSS contempla `prefers-reduced-motion`, aunque eso no constituye una auditoría completa del movimiento generado con JavaScript.
- **Medición existente:** `index.html` contiene Meta Pixel con evento `PageView`. Un evento de visita no demuestra una conversación ni una venta.

### Mapa del código

| Archivo | Responsabilidad |
| --- | --- |
| [index.html](https://github.com/serviojoaquin/highsecurityfilms/blob/main/index.html) | Contenido, secciones, CTA y configuración de medición |
| [styles.css](https://github.com/serviojoaquin/highsecurityfilms/blob/main/styles.css) | Presentación y adaptación a distintos anchos |
| [script.js](https://github.com/serviojoaquin/highsecurityfilms/blob/main/script.js) | Menú, videos, anclas y animaciones |
| `nivel*.html` y `nivel.css` | Páginas de detalle de trabajos y niveles de protección |
| `assets/` | Imágenes, videos y recursos del negocio |

## Cómo ejecutarlo

Clonar el repositorio y servir su raíz con un servidor HTTP estático. Por ejemplo, con Python 3 instalado:

```bash
git clone https://github.com/serviojoaquin/highsecurityfilms.git
cd highsecurityfilms
python -m http.server 3000
```

Abrir `http://localhost:3000`. También se puede usar un servidor estático del editor. No hay dependencias de build que instalar. Google Fonts y GSAP se cargan desde servicios externos.

El HTML conserva la configuración de medición de la campaña. Antes de usar una copia para pruebas o para otro negocio, retirar o sustituir esa configuración y los destinos de contacto.

## Resultado y evidencia

La entrega verificable es una landing publicada, con contenido del negocio, páginas de trabajos y enlaces de consulta por WhatsApp. Se revisaron la portada publicada y la página de detalle N5 Tiguan; las decisiones técnicas anteriores se contrastaron con el código del repositorio.

No se incluyen porcentajes de conversión, cantidad de consultas, ventas ni retorno publicitario: no hay un informe de campaña incorporado a este caso que permita atribuir esos resultados a la web.

Para evaluar el recorrido comercial, el siguiente paso sería medir clics en WhatsApp por origen de campaña y contrastarlos con consultas efectivamente recibidas. Es una propuesta de medición, no un resultado ya obtenido.

## Qué muestra este proyecto

Capacidad para desarrollar una pieza dentro de un proceso comercial compartido con una agencia, organizar contenido alrededor de una acción principal y resolver una experiencia estática con navegación, multimedia y adaptación a celular.

**Desarrollo web: Joaquín Servio / JS Studio.**

