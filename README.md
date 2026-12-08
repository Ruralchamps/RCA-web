# Web de Rural Champs Academy

Web hecha para GitHub Pages. GitHub la construye y la publica sola cada vez que guardas un cambio.

## Qué archivo cambiar para cada cosa

| Quiero cambiar… | Archivo |
|---|---|
| Días y horas de los grupos | `_data/horarios.yml` |
| Textos de las secciones (RCA, La Sala, Verano, Huerta, Filosofía) | `index.html` |
| Número de WhatsApp, mensaje automático, Instagram | `_config.yml` |
| Colores y estilo | `assets/css/style.css` |
| Logo (gallo) | sube tu PNG como `assets/img/logo.png` |

## Cómo escribir una entrada del blog

1. Entra en la carpeta `_posts` → **Add file → Create new file**.
2. Nombre del archivo: `AAAA-MM-DD-titulo-sin-espacios.md`, por ejemplo `2027-01-15-cronica-premini.md`.
3. Pega esto arriba y escribe debajo:

```
---
layout: post
title: "Título de la entrada"
imagen: /assets/img/nombre-foto.jpg
---

Aquí va el texto. Una línea en blanco separa los párrafos.

## Un subtítulo

- Una lista
- con puntos
```

4. Pulsa **Commit changes**. En 1–2 minutos estará en la web.

La línea `imagen:` es opcional. Para usarla, sube antes la foto a `assets/img/`.
Recuerda pedir permiso a las familias antes de publicar fotos con caras de menores.

## Fotos

Todas las fotos están en `assets/img/` (ya reducidas a 1600 px y sin datos de ubicación).

- **Cambiar una foto:** sube la nueva a `assets/img/` con el **mismo nombre** y se sustituye sola.
- **Foto nueva en el blog:** súbela a `assets/img/` y pon su ruta en la línea `imagen:` de la entrada.
- Antes de subir fotos nuevas, reduce su tamaño (máximo 1600 px de lado) para que la web cargue rápido.
- Recuerda el permiso de imagen de las familias cuando salgan menores.
