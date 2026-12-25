# YM Bakery's — Sitio web

Sitio de una página para **YM Bakery's**, repostería artesanal por encargo en
Cotuí, República Dominicana.

## Estructura

- `index.html` — página principal (HTML y CSS en un solo archivo, sin JavaScript).
- `assets/img/` — logo, favicon y fotos de productos usadas por la página.

## Características

- Diseño responsive con modo oscuro según la preferencia del sistema
  (`prefers-color-scheme`) y respeto a `prefers-reduced-motion`.
- Pedidos por WhatsApp con mensajes prellenados por producto
  (`wa.me/18298352169`), además de teléfono, Instagram
  ([@ym_bakerys](https://www.instagram.com/ym_bakerys)) y enlace de ubicación.
- Menú con precios en pesos dominicanos (RD$). **Verificar los precios antes
  de publicar cambios**: la lista proviene de la versión anterior del sitio.
- SEO básico: meta descripción, Open Graph/Twitter Card y datos estructurados
  `Bakery` (schema.org).
- Imágenes locales con carga diferida (`loading="lazy"`) fuera de la portada.

## Ejecutar localmente

```bash
python3 -m http.server 8080
```

Luego abre `http://localhost:8080` en el navegador.

## Contacto del negocio

- WhatsApp / teléfono: 829-835-2169
- Ubicación: Pueblo Nuevo, C/Jesús María Peña, Cotuí, Rep. Dominicana
- Atención: lunes a sábado por pedidos; domingo abierto
