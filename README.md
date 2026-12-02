# Fratella: landing page

Landing page responsive de **Fratella**, mobile food and drink bar para eventos en Guayaquil y Samborondón (cumpleaños, baby showers, matiné, matrimonios pequeños y eventos corporativos).

Sitio publicado: https://fratella.netlify.app

## Páginas

| Archivo | Contenido |
|---|---|
| `index.html` | Inicio con las 9 secciones: Hero, Prueba social (carrusel de eventos), Problema, Solución, Beneficios, Testimonios, Cómo funciona, Preguntas frecuentes y Reservas con formulario a WhatsApp. |
| `catalogo.html` | Catálogo con 5 categorías: Food cart, Piqueos y tablas, Decoración, Cócteles y Kids. |
| `assets/styles.css` | Estilos compartidos por las dos páginas. |
| `assets/img/` | Fotografías en formato WebP. |
| `robots.txt`, `sitemap.xml` | Indexación en buscadores. |

## Cómo verla en tu computadora

Los enlaces entre páginas usan rutas desde la raíz (`/`), así que hay que abrirla con un servidor local y no con doble clic:

```bash
python -m http.server 8000
```

Luego abre http://localhost:8000

## Cómo publicar

Es un sitio estático: no necesita compilación. En Netlify se publica la carpeta completa tal como está.

## Pendiente

- Al comprar el dominio `fratellaec.com`, cambiar `https://fratella.netlify.app` por el dominio nuevo en `canonical`, etiquetas Open Graph, datos estructurados (JSON-LD), `sitemap.xml` y `robots.txt`.

## Créditos

- Fotografías de eventos, comida y marca: Fratella.
- Algunas fotos de stock provienen de [Pexels](https://www.pexels.com) (ver `assets/img/CREDITOS.txt`).
- Tipografías: Playfair Display y DM Sans (Google Fonts).

Todos los derechos reservados sobre el logo y las fotografías de Fratella.
