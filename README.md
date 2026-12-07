# Regalo sorpresa: aniversario 7 años

Quiz de 3 pistas, cada una más cerca del regalo. Un termómetro se calienta con cada acierto (del frío de Bogotá al calor de tierra caliente). Al final se revela el viaje a un hotel en La Vega. Si falla, puede volver a intentar hasta acertar.

## Personalizar
Edita el bloque `CONFIG` dentro del `<script>` de `index.html`:
- `titulo`, `firma`, `anos`.
- `imagen`: nombre de un archivo de imagen propio (ej. `personaje.png`) subido junto a `index.html`. Vacío = se usa la mascota dibujada.
- `preguntas`: `pista`, `p`, opciones `o`, `correcta` (empieza en 0), `si` (al acertar) y `no` (al fallar).
- `regalo`: título, tres datos (por ejemplo nombre del hotel, fechas, clima) y mensaje.

## Publicar en GitHub Pages
1. Crea un repositorio (ej. `aniversario`) y sube `index.html` (y tu imagen si usas una).
2. Settings → Pages → Source: *Deploy from a branch* → rama `main`, carpeta `/ (root)`.
3. Tu página estará en `https://TU-USUARIO.github.io/aniversario/`.
