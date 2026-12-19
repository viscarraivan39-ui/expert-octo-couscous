# Bugs y lecciones

Libreta de errores: síntoma, causa, arreglo y **qué no reintroducir**.
Agregar nuevos arriba, con el número siguiente. No borrar entradas viejas.

---

### BUG-011 — Commit de cierre de sesión quedó en HEAD detached, sin llegar a `main` (2026-12-19)
- **Síntoma:** al abrir esta sesión, `git status` mostraba `HEAD detached from refs/heads/main`
  con un commit encima (`67306d1`, el changelog del sync del 2026-12-17) que `main` y
  `origin/main` no tenían. Ese commit nunca se pusheó.
- **Causa:** la sesión del 2026-12-17 hizo `git commit` estando en un HEAD detached (el checkout
  inicial del contenedor no deja parado en `main`) y nunca movió la rama ni hizo push, así que el
  commit quedó colgando — se habría perdido en el próximo cleanup del contenedor.
- **Arreglo:** se confirmó con `git merge-base --is-ancestor main HEAD` que era un fast-forward
  limpio (sin divergencia) y se corrió `git checkout -B main HEAD` para mover `main` a ese commit
  antes de agregar el commit de esta sesión y pushear ambos.
- **No reintroducir:** al empezar cualquier sesión, revisar `git status`/`git branch` antes de
  commitear; si `HEAD` está detached, no commitear ahí — hacer `git checkout -B main` (verificando
  antes que sea fast-forward, sin perder commits de `main`) o `git switch main` si no hay commits
  nuevos encima, y recién después commitear y pushear a `main`.

### BUG-010 — Transcripción manual de CSV en base64 mete errores de un carácter (2026-11-03)
- **Síntoma:** al sincronizar el catálogo, 3 links de afiliado y 1 nombre de producto salieron
  "distintos" entre la hoja y `data/productos.json` (ej. `1cjZa1X` vs `1ciZa1X`, `1ZwJN8X` vs
  `1zwJN8X`, `2SHfgLV` vs `2SHfgLW`), lo que parecía indicar 3 cambios reales en la hoja.
- **Causa:** `download_file_content` devuelve el CSV como base64; para decodificarlo hubo que
  copiar ese base64 a mano a un archivo (el resultado del tool no se puede volcar directo a disco),
  y esa transcripción manual de un blob largo metió 3 errores de un carácter. Un cuarto caso
  ("Inalámbrico" → "Inlámbrico") sí fue el glitch real de exportación CSV de BUG-009.
- **Arreglo:** se cruzaron los 4 casos con `search_files` (que trae un snippet de texto plano de
  toda la hoja, sin pasar por base64) y se confirmó que `data/productos.json` ya coincidía con la
  hoja real; no se tocó nada.
- **No reintroducir:** cuando haya que decodificar un `download_file_content` en base64 a mano,
  no confiar en una sola transcripción larga. Cualquier "diferencia" encontrada entre la hoja y
  `data/productos.json` se cruza con `read_file_content` o `search_files` (ambos devuelven texto,
  no base64) antes de reescribir el catálogo o reportarla como cambio real — la transcripción
  manual de blobs largos es en sí misma una fuente de falsos positivos, además del glitch de
  codificación ya documentado en BUG-009.

### BUG-009 — Falso positivo de cambio al sincronizar catálogo (2026-10-31)
- **Síntoma:** al leer la hoja con `download_file_content` (exportada a CSV), dos nombres de
  producto salieron con tildes rotas ("Inlalámbrico" en vez de "Inalámbrico", "Electrico" sin
  tilde en vez de "Eléctrico"), lo que parecía indicar que esos dos productos habían cambiado
  de nombre en la hoja.
- **Causa:** no fue un cambio real en la hoja, sino un glitch de codificación puntual en esa
  exportación CSV de Google Drive (el resto de las ~50 palabras con tilde del mismo archivo
  decodificaron bien). Se confirmó comparando con `read_file_content` (la vista en texto plano
  de la misma hoja), que mostró los nombres correctos, iguales a los que ya estaban en
  `data/productos.json`.
- **Arreglo:** no se tocó nada — una vez descartado el glitch, los 57 productos de la hoja
  coincidían 1:1 (mismo orden, mismos campos) con `data/productos.json`, así que no había nada
  que sincronizar.
- **No reintroducir:** si al comparar la hoja contra `data/productos.json` aparece una diferencia
  rara que solo afecta tildes/acentos en uno o dos nombres (y no al resto del archivo), no asumir
  que es un cambio real del dueño. Cruzar con `read_file_content` (u otra forma de leer la hoja)
  antes de reescribir el catálogo o reportarlo como cambio.

### BUG-008 — Instrucción de sync de catálogo desactualizada (2026-10-29)
- **Síntoma:** la tarea programada de sync de catálogo pide editar un array
  `PRODUCTS_CHILE_MANUAL` hardcodeado dentro de `index.html`, pero ese array
  ya no existe ahí (se movió a `data/productos.json` el 2026-10-27; en
  `index.html` solo queda `let PRODUCTS_CHILE_MANUAL = [];` que se llena con
  `fetch('/data/productos.json')`).
- **Causa:** la instrucción de la tarea programada no se actualizó cuando se
  hizo el refactor.
- **Arreglo:** el sync de catálogo (manual o automático) edita
  `data/productos.json`, nunca `index.html`.
- **No reintroducir:** no volver a poner el catálogo hardcodeado dentro de
  `index.html`. Si una instrucción de sync menciona `PRODUCTS_CHILE_MANUAL`
  "dentro del script de index.html", tratarlo como desactualizado y
  sincronizar `data/productos.json` igual.
- **Nota aparte:** en este mismo sync, el link de afiliado de "Freidora
  Electrica Eoland" en la hoja volvió a aparecer como `meli.la/1cjZa1X`
  después de que el 2026-10-27 se había "corregido" a `meli.la/1ciZa1X`. Puede
  ser que Iván esté alternando entre los dos por error de tipeo — si vuelve a
  cambiar, vale la pena preguntarle cuál es el link real en vez de asumir.

### BUG-007 — Código fuente descargable desde el sitio (2026-09-29)
- **Síntoma:** `/lib/*.js` y `/scripts/*` respondían 200: cualquiera podía leer prompts, lógica de crons y una copia vieja de las claves de las guías de Profe Emi (`scripts/guias/claves-m1.mjs`).
- **Causa:** Vercel sirve como archivo estático todo lo que está en la raíz del repo.
- **Arreglo:** `redirects` en `vercel.json` para `/lib/`, `/scripts/` y `/sql/` (se aplican antes que los estáticos; las funciones siguen importando esos archivos).
- **No reintroducir:** una carpeta nueva con código de servidor se agrega a esos `redirects`. No usar `.vercelignore` para carpetas que importan las funciones.

### BUG-006 — Producto Destacado sin generar: modelo retirado (2026-09-29, `f67f5c6`)
- **Síntoma:** las reseñas diarias dejaron de generarse.
- **Causa:** Groq y NVIDIA retiraron `llama-3.3-70b`, fijo en el código.
- **Arreglo:** `lib/llmChat.js` con lista de modelos de respaldo (igual que Geeknoticias).
- **No reintroducir:** nunca un modelo único en duro.

### BUG-005 — Profe Emi viejo con inyección de prompt (2026-08-05, `b918906`)
- **Síntoma:** `profe-emi.html` armaba el system prompt en el navegador (incluida la respuesta
  correcta, visible en Network) y no validaba roles antes de mandar a Groq.
- **Arreglo:** se apagó con redirects 301 a profeemi.cl (ya corregido allá).
- **No reintroducir:** el prompt de sistema se arma siempre en el servidor. No revivir estas rutas.

### BUG-004 — AdSense: "contenido de bajo valor" (2026-07-30, `9078776`)
- **Síntoma:** AdSense rechazó el sitio.
- **Causa:** solo tarjetas de productos, sin texto original; además, ticker de actividad falso y testimonios inventados.
- **Arreglo:** sección de metodología, guías de compra reales, reseñas diarias (`/resenas`); se quitó lo falso.
- **No reintroducir:** nada de actividad ni testimonios inventados.

### BUG-003 — Página pegada en "Cargando ofertas…" (2026-07-22, `dfddcb9`)
- **Síntoma:** no se mostraba ninguna oferta.
- **Causa:** comillas escapadas con `\` dentro de un `onclick` → SyntaxError que abortaba todo el script.
- **Arreglo:** corregida la sintaxis; se verificó con Chrome headless.
- **No reintroducir:** después de tocar JS inline, abrir la página y revisar la consola.

### BUG-002 — Mercado Libre responde 403 (2026-07-20 → 2026-09-29)
- **Síntoma:** el cron de ofertas guardaba listas vacías; luego fallaba siempre.
- **Causa:** la API pública de ML pasó a exigir OAuth y después siguió respondiendo 403.
- **Arreglo final:** se desconectó el automático (`0ffd029`); catálogo manual desde Google Sheets.
- **No reintroducir:** no reconectar ML automático sin que Iván lo pida.

### BUG-001 — Todos los deploys fallaban (2026-09-29, `0ffd029`)
- **Síntoma:** cada deploy en Vercel terminaba en error.
- **Causa:** `vercel.json` → `functions` nombraba `api/profe-emi-voz.js`, que ya no existía.
- **Arreglo:** se quitó la entrada.
- **No reintroducir:** al borrar un archivo de `api/`, revisar `vercel.json`.
