# Dignas · Tienda de biblias

## Agregar o cambiar un producto (desde GitHub)
1. Sube las fotos a `fotos/`: `BIB-006.jpg`, `BIB-006-2.jpg`... (verticales, unos 300 KB). Para cambiar una foto de ejemplo, sube la tuya con el mismo nombre.
   En `productos.json` van en orden: `"fotos": ["fotos/BIB-006.jpg", "fotos/BIB-006-2.jpg"]`.
2. En `productos.json`, copia un bloque `{ ... }`, pégalo separado por una coma y cambia los datos.

- `referencia`: única (BIB-006...). No se reutiliza.
- `precio`: sin puntos ni signo (89000).
- `disponible`: `"si"` o `"no"` (aparece como agotado).
- `color`: color de la portada mientras no haya foto.

Sin foto, la página muestra una portada dibujada.

## Publicar
Settings → Pages → Branch: `main` / `(root)` → Save.
