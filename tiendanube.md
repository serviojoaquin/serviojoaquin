# Vidriera de productos conectada a Tiendanube

**Prototipo técnico de integración de datos · HTML, CSS, JavaScript y función serverless**

**[Ver código](https://github.com/serviojoaquin/tien-nube)** · **[Portfolio de Joaquín Servio](https://joaquinservio.com)**

## Problema y alcance

Este proyecto explora cómo mostrar productos de una tienda existente dentro de una web propia, manteniendo la compra en la tienda original. El visitante puede ver nombre, imagen y precio y abrir la ficha del producto para continuar allí.

Es una demo técnica. La implementación obtiene información del HTML público de una tienda Tiendanube y la expone mediante un endpoint propio. No utiliza la API oficial autenticada de Tiendanube ni implementa carrito, cobro o gestión de pedidos.

La demo original usa esta fuente: [productos de desarrolloweb4.mitiendanube.com](https://desarrolloweb4.mitiendanube.com/productos/). Su disponibilidad depende de esa tienda y de que conserve un HTML compatible con el parser.

## Por qué lo incluyo en mi portfolio técnico

Complementa los trabajos de presentación comercial con una integración entre servidor y cliente: transformación de datos, normalización de URLs, caché, respuestas de error y estados de interfaz. Permite revisar código y ejecutar pruebas sin depender de una demo pública activa.

## Arquitectura

```mermaid
flowchart LR
  A["Tienda: HTML público"] --> B["GET /api/products"]
  B --> C["Parser y normalización"]
  C --> D["Caché temporal"]
  D --> E["Respuesta JSON"]
  E --> F["Frontend: catálogo"]
  F --> G["Ficha original para comprar"]
```

| Capa | Implementación |
| --- | --- |
| Presentación | `index.html` y `styles.css` |
| Interacción | `app.js`: consulta del endpoint, tarjetas y estados |
| Función serverless | `api/products.js`: obtiene y transforma el HTML de origen |
| Desarrollo local | `server.ps1`: servidor HTTP local con implementación equivalente del endpoint |
| Pruebas | `products.test.mjs`: pruebas del contrato de la función JavaScript |

## Decisiones técnicas

**Un endpoint del mismo sitio.** El navegador consulta `/api/products`; el servidor obtiene la página externa y devuelve un formato uniforme. Así la interfaz no necesita conocer los selectores HTML de la tienda.

**Normalización antes de renderizar.** La función convierte enlaces relativos y URLs que empiezan con `//`, decodifica entidades HTML, elige la imagen de mayor ancho declarada en `srcset` y descarta entradas sin nombre o enlace. Si falta precio devuelve `Consultar`.

**Caché de cinco minutos.** La función mantiene productos en memoria y emite `Cache-Control: s-maxage=300, stale-while-revalidate=600`. La caché en memoria vive por instancia de la función; no es una base de datos ni un almacenamiento compartido garantizado.

**Estados visibles.** El frontend distingue carga, lista vacía y error; bloquea el botón de actualización durante una consulta y comprueba que la respuesta sea JSON. El botón Comprar abre la ficha de la tienda original.

**Pruebas sin llamadas reales.** Las pruebas sustituyen la respuesta externa por fixtures y aíslan la caché por escenario. Evalúan respuestas del endpoint, sin requerir credenciales, una tienda disponible ni cambios al código de producción.

## Contrato del endpoint

`GET /api/products` devuelve un objeto con `products`, `cached` y `source`. Cada producto contiene `name`, `price`, `image` y `link`.

Si el origen falla, la función responde con estado HTTP `502`, `products: []` y campos `error` y `detail`. Un HTML que no contiene tarjetas reconocidas produce una lista vacía: el parser actual no distingue una tienda vacía de un cambio incompatible en su estructura.

## Ejecutar las pruebas

Con Node.js 20 o posterior instalado, desde la raíz del repositorio:

```bash
node --test products.test.mjs
```

No se necesitan paquetes adicionales. La suite cubre:

- Normalización de nombre, precio, URL e imagen.
- Reutilización de la caché sin repetir la consulta.
- Respuesta con catálogo vacío.
- Enlace alternativo y precio ausente.
- Descarte de entradas incompletas.
- Error HTTP de la tienda.
- Fallo de conexión.

Las siete pruebas pasaron sobre la implementación documentada. Son pruebas de la función JavaScript con datos controlados; no certifican el sitio externo, el servidor PowerShell ni la interfaz completa.

## Ejecutar la demo local

Con Git y Windows PowerShell:

```powershell
git clone https://github.com/serviojoaquin/tien-nube.git
cd tien-nube
powershell -File .\server.ps1
```

Abrir `http://localhost:3000`. Si ese puerto está ocupado:

```powershell
$env:PORT=3011
powershell -File .\server.ps1
```

Si una política local impide ejecutar scripts, usar un entorno autorizado para ejecutarlos. Para probar la función preparada para Vercel se necesita un entorno que ejecute `api/products.js`; un servidor de archivos estáticos por sí solo no implementa ese endpoint.

El archivo PowerShell es una alternativa de desarrollo en Windows, no el runtime de la función serverless.

## Límites actuales y evolución

| Límite del prototipo | Evolución propuesta |
| --- | --- |
| Extrae HTML mediante expresiones regulares y selectores de una tienda concreta | Usar una integración oficial autorizada o un parser más robusto con fixtures de cambios de HTML |
| El buscador desplaza al catálogo; no filtra productos | Implementar búsqueda real y estados sin coincidencias |
| Descuentos, precio anterior y etiquetas de envío incluyen contenido fijo de demostración | Obtener esas condiciones de una fuente confiable o retirarlas antes de publicar una tienda |
| No hay carrito, autenticación ni checkout propio | Mantener el checkout original o integrar esos flujos con un alcance separado |
| No hay validación exhaustiva de esquema ni de protocolos de los enlaces | Validar datos y destinos antes de renderizarlos |
| No hay timeout explícito para la consulta al origen | Agregar cancelación y control del tiempo de espera |
| No se incluye una demo pública activa verificada | Ejecutar localmente y validar el despliegue antes de publicitar un enlace |

## Resultado verificable

El repositorio ofrece un contrato JSON, una interfaz que lo consume, una alternativa de ejecución local y siete pruebas reproducibles. El valor demostrable está en la integración y el manejo de estados. No se presentan ventas, conversiones ni uso productivo como resultados de esta demo.

**Proyecto de Joaquín Servio / JS Studio.**

