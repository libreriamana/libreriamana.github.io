# Dignas · Tienda de biblias

## Agregar o cambiar un producto (desde GitHub)
1. Sube la foto a `fotos/` con el nombre de su referencia, por ejemplo `BIB-006.jpg` (vertical, unos 300 KB).
2. En `productos.json`, copia un bloque `{ ... }`, pégalo separado por una coma y cambia los datos.

- `referencia`: única (BIB-006...). No se reutiliza.
- `precio`: sin puntos ni signo (89000).
- `disponible`: `"si"` o `"no"` (aparece como agotado).
- `color`: color de la portada mientras no haya foto.

Sin foto, la página muestra una portada dibujada.

## Publicar
Settings → Pages → Branch: `main` / `(root)` → Save.
