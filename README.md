# librosvitales
Sitio oficial de Libros Vitales

## Agregar una entrada al Cuaderno

Creá un archivo Markdown en `_posts/` con el nombre `AAAA-MM-DD-titulo.md`, usando la fecha de publicación y un título corto sin espacios. Copiá esta cabecera y escribí el texto debajo.

```yaml
---
layout: entrada
title: "Título de la entrada"
categories: ["Reseñas"]
tags: ["literatura", "lectura"]
permalink: /cuaderno/titulo/
---
```

En las reseñas podés agregar `book_author` para el nombre del autor del libro y `genre` para el género que aparece en la tarjeta. Usá un enlace permanente distinto para cada entrada. GitHub Pages publica desde `gh-pages`. El Cuaderno ordena las entradas de la más nueva a la más antigua y la portada toma las tres primeras.
