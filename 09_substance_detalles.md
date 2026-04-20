# Módulo 09 — Substance Painter: Detalles finales

> La fase que separa una prenda "funcional" de una prenda "Finesse". Logos, estampados, costuras, desgaste específico. 2 a 3 horas.

---

## Objetivos

Al terminar este módulo sabrás:

- Añadir logos, estampados y prints usando alphas y Photoshop
- Pintar costuras visibles con brushes específicos
- Crear desgaste localizado en zonas de fricción (codos, bordillos, bolsillos)
- Trabajar con layers de detalle que no interfieran con las variantes
- Dejar la prenda lista para export

---

## Prerequisitos

- [Módulo 08](08_substance_variantes.md) completo
- Las 3 variantes guardadas
- Logos o estampados preparados en Photoshop (si aplica) como imágenes PNG con fondo transparente

---

## Conceptos clave

### Qué va en esta fase

Los "detalles finales" son los elementos que hacen que la prenda se reconozca como parte de una marca específica. No son el material en sí — eso ya está. Son los **toques de identidad**:

- Logos de la marca (Finesse, nombre de la colección)
- Estampados frontales o traseros
- Costuras decorativas visibles
- Pequeños desgastes específicos donde "tiene sentido" que estén (codos, bordes de bolsillos, suela)
- Etiquetas
- Textos

### Alphas — imágenes en blanco y negro para pintar

Un **alpha** es una imagen en blanco y negro que usas como "stamp" para pintar detalles. Blanco = se pinta, negro = no se pinta.

Substance trae una biblioteca enorme de alphas (costuras, texturas, símbolos). También puedes importar los tuyos desde Photoshop.

### Hacer los detalles una sola vez para las 3 variantes

**Problema:** si añades el logo en el archivo oscuro, tienes que repetirlo en clara y hue. 3× el trabajo.

**Solución:** trabajar los detalles en una carpeta de layers dedicada, al final del stack, y copiarla tal cual a las otras dos variantes. Como los detalles suelen ser color neutro (blanco, negro, metalic) o fijo (un logo con color brand), quedan igual entre variantes.

---

## Paso a paso

### Paso 1 — Preparar los assets en Photoshop

Si tienes logos o estampados específicos:

1. Abre Photoshop
2. Crea un archivo cuadrado (ej. 1024x1024)
3. Diseña el logo/estampado con **fondo transparente**
4. Exporta como PNG con transparencia
5. Alternativa: imagen JPG blanco/negro para usar como alpha

Guarda en `/[proyecto]/photoshop/` o `/[proyecto]/referencias/logos/`.

### Paso 2 — Importar alphas a Substance

1. En Substance, **Assets shelf** (panel izquierdo)
2. Click en el botón de "+" para importar assets
3. **Import resources**
4. Selecciona tus PNG/JPG
5. **Import as**: Alpha (si es blanco/negro) o Texture (si tiene color)
6. **Import into**: current session o current project
7. Import

Los archivos ahora aparecen en el shelf.

### Paso 3 — Crear carpeta de detalles finales

En el panel Layers:

1. Click derecho en el top del stack → **Add group**
2. Nómbralo **"Details"** o **"Final Details"**
3. Esta carpeta va arriba del stack — afecta a todo

Toda la fase 9 se hace dentro de esta carpeta. Así puedes duplicarla a las otras variantes.

### Paso 4 — Añadir un logo

Dentro de la carpeta Details:

1. **Add Fill Layer**
2. En Properties:
   - Base Color: color del logo (blanco, negro, metal, brand color)
   - Otros canales: desactivar o ajustar según lo que sea el logo
3. Click derecho en el layer → **Add black mask**
4. Con la máscara seleccionada, activa el **Brush tool**
5. En **Properties del brush** → Alpha → arrastra tu logo desde el Assets shelf
6. Ajusta:
   - **Size** del brush al tamaño deseado del logo
   - **Flow** al 100%
   - **Spacing** alto (50-100) para evitar que repinte al soltar
7. **Stamping**: click en **Symmetry off** si no quieres que se duplique
8. Stamp una sola vez sobre el modelo donde va el logo (por ejemplo, el pecho izquierdo)

### Paso 5 — Ajustar el logo stampado

Si el logo queda mal posicionado o torcido:

1. `Ctrl+Z` para deshacer
2. Stamp de nuevo ajustando rotación y tamaño

Si necesitas precisión: usa el **2D view** (tecla `2`) — ves el UV plano y puedes colocar el logo con exactitud.

### Paso 6 — Estampado grande (trasero, frontal completo)

Para estampados que ocupan gran parte de una zona:

**Opción A — Projection:**

1. Fill layer con base color neutral
2. Black mask
3. Con la máscara: brush + alpha del estampado
4. **Projection**: **Tri-planar** o **UV**
5. Stamp — el estampado se proyecta sobre la superficie

**Opción B — Direct texture:**

1. Fill layer
2. En Base Color en lugar de color plano, asigna una textura
3. Asigna **UV** como projection
4. Black mask para delimitar dónde aplica

### Paso 7 — Añadir costuras visibles

Para costuras decorativas que queden como detalle marcado:

1. Fill layer
2. Base Color: color del hilo de costura (puede ser neutro, o brand color)
3. Normal/Height: valor negativo pequeño (para que la costura se hunda levemente) o positivo (sobresalga)
4. Black mask
5. Con la máscara + brush: usa un alpha de costura (Substance trae varios en la biblioteca)
6. Pinta las líneas donde quieres costuras (bordes de bolsillos, costuras de manga, línea central)

### Paso 8 — Desgaste localizado

Los generators del módulo 07 dan desgaste genérico. Aquí añades desgaste **donde narrativamente tiene sentido**:

- **Codos:** ropa usada tiene desgaste en codos
- **Bolsillos:** bordes rozados por usar el bolsillo
- **Cuello interior:** manchas sutiles por contacto con piel
- **Suela de zapato:** desgaste en la zona de fricción

Técnica:

1. Fill layer con color ligeramente más claro y desaturado que el base
2. Black mask
3. Pinta a mano en las zonas específicas con brush suave
4. Baja la opacidad del layer al 30-50% para que sea sutil

### Paso 9 — Etiquetas, textos, detalles muy pequeños

Para elementos diminutos (etiqueta interior con texto, número de serie, marca de lavado):

1. Prepara la imagen en Photoshop con legibilidad a pequeño tamaño
2. Importa como alpha o texture
3. Fill layer → black mask → stamp

**Atención:** a 2K de textura, elementos muy pequeños se pixelan. Si el detalle es crítico, considera subir a 4K solo para la pieza principal.

### Paso 10 — Copiar detalles a las otras variantes

Cuando la carpeta "Details" está terminada en una variante:

1. `Ctrl+S` (guardar)
2. En el panel Layers, **click derecho en la carpeta "Details"** → **Copy**
3. Cierra este `.spp`
4. Abre la variante clara (por ejemplo)
5. Navega al top del stack
6. **Click derecho → Paste**
7. La carpeta entera se pega con todos sus layers y máscaras
8. Guarda
9. Repite con la variante hue

**Si algún detalle no queda bien en otra variante** (por ejemplo, un logo blanco sobre fondo claro no se ve): ajusta el color base del layer específico en esa variante. No reinventes, solo cambia el color.

### Paso 11 — Revisión final

Antes de pasar al export:

1. **Comprueba las 3 variantes**
2. En cada una: gira el modelo por completo, mira desde varios ángulos
3. Pregúntate:
   - ¿Se nota que es una prenda Finesse? (branding visible pero no invasivo)
   - ¿Los detalles tienen el mismo nivel en las 3 variantes?
   - ¿Hay algo "raro" — estiramientos, desalineaciones, artefactos?
4. Corrige lo que encuentres

---

## Ejercicio independiente

Añade detalles finales a la capucha:

1. Abre la variante oscura
2. Añade un pequeño logo al frontal izquierdo (usar un alpha simple — si no tienes de Finesse, usa cualquier símbolo textual)
3. Añade una costura decorativa en el borde frontal de la capucha
4. Añade un leve desgaste en la parte superior (simulando roce contra el pelo)
5. Copia la carpeta Details a las otras dos variantes
6. Ajusta si algún detalle no queda bien en alguna variante
7. Guarda las 3

**Tiempo estimado:** 1-2 horas.

---

## Checkpoint

- [ ] Al menos un logo o marca de Finesse aplicado en la prenda
- [ ] Al menos una costura visible añadida (decorativa o funcional)
- [ ] Al menos un desgaste localizado (no solo generators genéricos)
- [ ] Todos los detalles están dentro de una carpeta "Details" bien organizada
- [ ] La carpeta "Details" está copiada tal cual en las 3 variantes (oscura, clara, hue)
- [ ] Las 3 variantes se revisaron desde varios ángulos y no tienen errores visibles

---

## Errores comunes

### "Stampé el logo y se ve pixelado"

El alpha tiene resolución baja o el document está a 2K. Opciones:
- Prepara el alpha a 2K o 4K
- Sube el document size a 4K solo para esta pieza
- Reduce el tamaño del stamp (lo pequeño se pixela menos que lo grande a la misma resolución)

### "El logo queda torcido porque la UV en esa zona está rotada"

Pasa. Dos opciones:
- Usa projection **Tri-planar** en vez de UV — el logo se proyecta desde el espacio 3D y se ve recto desde la vista
- Ajusta la rotación del alpha en el brush (Properties → Rotation)

### "La costura pintada se ve doble por la simetría"

Tienes simetría activada en el brush. Desactívala (icono de simetría arriba del viewport).

### "Al copiar la carpeta Details a otra variante, se ve diferente"

Puede ser porque algún layer usa colores que contrastan distinto con el nuevo base color. Ajusta los colores de los layers afectados en la variante donde no funcionan.

### "No encuentro alphas de costura en la biblioteca de Substance"

Shelf → filtrar por "stitch" o "seam". Si no hay, descarga gratis desde:
- Substance 3D Assets (con licencia)
- Gumroad: muchos artistas venden packs de alphas de costura a precios bajos

### "Los detalles son muy sutiles y no se ven en VRChat"

En VRChat la iluminación es variable y los detalles muy sutiles se pierden. Reglas:
- Los logos deben ser visibles desde 2m de distancia
- Las costuras decorativas: subir contraste respecto al base
- Textos muy pequeños: asumir que no van a leerse. Usar solo como detalle "sentido" no legible

---

## Profundización

- Para logos profesionales: trabajarlos en Illustrator (vectorial) y exportar a PNG de alta resolución
- Biblioteca oficial de alphas: [substance3d.adobe.com/assets](https://substance3d.adobe.com/assets) → filtrar por Alpha
- Tutorial recomendado: buscar "substance painter logo stamp" — hay videos de 5 min que explican todo el proceso

Cuando tengas varias piezas de la misma colección, todas deben compartir **el mismo pack de detalles finales**: el mismo logo, el mismo estilo de costura, el mismo tipo de desgaste. Esto es lo que hace que se vea como "colección" y no como piezas sueltas.

---

**Siguiente:** [10 — Substance Painter: Export final](10_substance_export.md)
