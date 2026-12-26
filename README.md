# StickerHund: packs de regalo

Packs de stickers que se regalan en la app StickerHund. La app lee `regalos.json` y descarga las imágenes de `packs/<id>/`.

- Cada pack lleva de 3 a 30 imágenes WebP de 512 × 512 (máximo 100 KB; animadas, 500 KB).
- `desde` y `hasta` (AAAA-MM-DD) son las fechas en que se ofrece; vacías, siempre.
- `packs` se regalan completos; `colecciones` dan un sticker por día, en orden.
- El `id` de un pack ya publicado no se cambia.
