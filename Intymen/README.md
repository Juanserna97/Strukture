# Documentación del prompt de underwear 3D

Este prompt está diseñado para reconstruir en 3D un producto de ropa interior de manera hiperrealista, usando únicamente las imágenes de referencia adjuntas.

## Archivos de prompt
- Prompt de video render: `Intymen/render.md`
- Prompt de mockup 3D: `Intymen/mockup.md`

## Objetivo
- `Intymen/render.md`: generar una animación 360° de la prenda con estilo comercial premium.
- `Intymen/mockup.md`: generar un mockup 3D detallado de la prenda con enfoque en geometría, material y presentación.
- Mantener el diseño EXACTO del producto mostrado en las referencias.
- Preservar geometría, silueta, costuras, logo, tela, textura y proporciones.
- Fondos blancos puros y aspecto de estudio fotográfico en el video render.

## Requerimiento clave
- Deben anexarse imágenes de referencia reales del producto.
- Las imágenes adjuntas son la única fuente de verdad para el modelo y la textura.
- Si faltan detalles, inferir conservadoramente sin cambiar el diseño.

## Qué incluir en las referencias
- Vistas frontal, lateral y trasera de la prenda.
- Detalles de costuras, cintura, pouch y aperturas de piernas.
- Textura de la tela y apariencia del material.
- Cualquier marca o logo visible.

## Nota importante
No se debe rediseñar ni reinterpretar la prenda. El prompt exige reconstrucción fiel del mismo underwear presentado en las imágenes de referencia.

## Observaciones
- `Intymen/render.md` es el prompt específico para generar un video render 360° de la prenda.
- `Intymen/mockup.md` es el prompt específico para crear un mockup 3D detallado de la prenda.