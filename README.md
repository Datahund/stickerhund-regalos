# StickerHund: packs de regalo

Packs de stickers que se regalan en la app StickerHund. La app lee `regalos.json` y descarga las imágenes de `packs/<id>/`.

- Cada pack lleva de 3 a 30 imágenes WebP de 512 × 512 (máximo 100 KB; animadas, 500 KB).
- `desde` y `hasta` (AAAA-MM-DD) son las fechas en que se ofrece; vacías, siempre.
- `primero` es el `id` del único pack que se regala al instalar la app. Uno con `desde` 2099-01-01 está guardado, sin fecha todavía.
- `packs` se regalan completos; `colecciones` dan un sticker por día, en orden. Al terminar una sigue la próxima de la lista, al otro día.
- El `id` de un pack ya publicado no se cambia.
- En la lista solo van packs de 30. Splash, Metalero y Mexicano (24) están en pausa: sus imágenes siguen en `packs/`, pero no salen hasta completarse.
