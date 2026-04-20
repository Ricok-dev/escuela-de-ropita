# Módulo 07 — Substance Painter: Materials

> El corazón del texturizado. Aplicar Smart Materials + Easy Diffuse para conseguir acabados profesionales rápido. 3 a 4 horas.

---

## Objetivos

Al terminar este módulo sabrás:

- Usar el sistema de layers de Substance Painter
- Aplicar Smart Materials como base (tela, cuero, metal, suela)
- Personalizar Smart Materials cambiando colores, grain y parámetros
- Usar Easy Diffuse para color base cohesionado entre piezas
- Trabajar con máscaras (manual y por generator)
- Usar Fill Layers con generators para desgaste, sucio y detalle
- Dejar la prenda texturizada con una variante base antes de generar las de color

---

## Prerequisitos

- [Módulo 06](06_substance_bake.md) completo
- `.spp` del proyecto con bake limpio
- Idea clara del acabado que quieres (moodboard, referencias)

---

## Conceptos clave

### Layers, Fills, Masks

Substance Painter funciona con un sistema de layers como Photoshop, pero con comportamiento 3D:

- **Paint Layer** — pintas a mano directamente sobre la superficie. Uso limitado
- **Fill Layer** — llena toda la zona con un material/color. Es lo que vas a usar el 80% del tiempo
- **Smart Material** — un grupo pre-construido de layers que forman un material complejo (ej. "denim usado"). Es el workhorse de Finesse
- **Máscara (Mask)** — define dónde se aplica o no una capa. Se pinta a mano o se genera procedural

### Smart Materials

Un Smart Material es una **receta pre-hecha**. Contiene varios layers combinados que producen un material reconocible. Substance viene con cientos de Smart Materials gratis y puedes descargar más desde Substance 3D Assets.

**Ventaja de Finesse:** no partes de cero cada prenda. Eliges Smart Materials base y los personalizas (color, grain, desgaste). El resultado está en 20 minutos, no en 3 horas.

### Easy Diffuse

Easy Diffuse es un workflow propio que usa Finesse: en lugar de pintar colores a mano, usas un Fill Layer con un color plano como primer layer base. Luego encima aplicas Smart Materials con blending modes y máscaras para dar detalle.

**Resultado:** colores cohesionados entre piezas de una colección. Si todas las piezas parten del mismo Easy Diffuse base, se ven como una colección coherente, no como 5 prendas independientes.

### Generators

Un generator es un procedural que genera una máscara basándose en los mapas de bake. Ejemplos:

- **Mask Editor** — añade sucio, desgaste, damage configurable
- **Dirt** — genera sucio en los huecos (usa el AO)
- **Edge Wear** — desgaste en los bordes (usa la Curvature)
- **Metal Edge Wear** — metal desgastado (usa Curvature + AO)

Los generators son lo que hace Substance mágico. Un generator bien configurado = horas de pintura a mano en 30 segundos.

---

## Herramientas y atajos

### Shortcuts útiles

| Atajo | Acción |
|-------|--------|
| `1` | Render view |
| `2` | 2D View (ver el UV plano) |
| `3` | Split view |
| `F1` | Material view (ver solo base color) |
| `F2` | Individual channels |
| `Space` | Hacer girar el modelo a vista frontal/3-4 |
| `C` | Cycle channel view (ver solo roughness, normal, etc.) |
| `B` | Brush |
| `G` | Fill (cambia de paint a fill brush) |
| `X` | Swap color primary/secondary |
| `Ctrl+Z / Ctrl+Shift+Z` | Undo / Redo |

### Panels clave

- **Shelf** (izquierda/arriba) — biblioteca de todos los assets disponibles (materiales, brushes, alphas, smart materials, smart masks)
- **Layers** (derecha) — stack de capas
- **Properties** (derecha abajo) — parámetros del layer activo
- **Texture Set** (arriba derecha) — si hay más de un material slot, lo cambias aquí

---

## Paso a paso — workflow de texturizado

### Paso 1 — Crear el base color con Easy Diffuse

Primer layer de la prenda: el color base.

1. En el panel Layers, click en **Add Fill Layer** (icono de cubo con flecha)
2. En Properties:
   - Base Color: el color principal de la prenda
   - Desactiva Height, Metal, Normal, Roughness (para que este layer solo afecte al color)
3. Esto es tu **Easy Diffuse base**. Guarda el valor de color exacto — lo usarás igual en otras piezas de la colección

**Valores típicos de Easy Diffuse para Finesse:**

- Dark variant: #0a0a0a – #2a2a2a (negros y grises muy oscuros)
- Light variant: #e0e0e0 – #f0f0f0 (off-whites, greys claros)
- Accent color: variable según colección (normalmente un tono saturado: rojo, azul eléctrico, naranja)

### Paso 2 — Aplicar Smart Material de tela

Encima del Easy Diffuse:

1. Shelf → pestaña **Materials** → filtrar por "fabric" o "cotton"
2. Seleccionar un Smart Material apropiado (ej. "Fabric Cotton", "Fabric Denim Clean")
3. Arrastrar al panel Layers, encima del Easy Diffuse

El Smart Material aplica textura, grain y detalles. Combinado con el Easy Diffuse del paso anterior, mantiene tu color pero añade el material correcto.

### Paso 3 — Personalizar el Smart Material

Click en el grupo del Smart Material → se expande en varios layers. Puedes:

- Cambiar el color base del Smart Material para tintarlo
- Modificar el grain scale (más o menos textura de tela)
- Ajustar el roughness
- Cambiar blending modes de sub-layers para que el Easy Diffuse pase más o menos

**Truco clave:** para que el Easy Diffuse de abajo domine, pon el Smart Material en modo **Overlay** o **Multiply** con opacidad 50-70%. El material añade textura sin cambiar el color.

### Paso 4 — Aplicar materiales por zona

Si la prenda tiene varias partes con materiales distintos (ej. sudadera de tela + cremalleras de metal):

**Opción A — Material ID bake:**

1. Si exportaste el modelo con materiales separados en Blender, el bake de **ID** asigna un color por zona
2. Click derecho sobre un Smart Material en Layers → **Add mask with color selection** → elegir el ID color

**Opción B — Máscara manual:**

1. Click derecho sobre el Smart Material → **Add black mask** (mask todo, el material no se ve)
2. Seleccionar el brush de pintura de máscara
3. Pintar en blanco solo la zona donde quieres que aplique

**Opción C — Polygon Fill:**

Muy útil para zonas delimitadas por UVs:

1. Añadir una máscara al layer
2. Herramienta **Polygon Fill** (barra superior, icono de polígonos)
3. Modo: Mesh fill / UV island fill
4. Click sobre la isla UV que quieres masked

### Paso 5 — Añadir sucio / desgaste con generators

Para dar profundidad y hacer que no se vea plano:

1. Añadir un **Fill Layer** nuevo encima (color oscuro, o más saturado/desaturado según efecto)
2. Click derecho → **Add black mask**
3. Click derecho sobre la máscara → **Add generator**
4. En Properties → Generator → elegir:
   - **Dirt** para mugre en huecos
   - **Mask Editor** (genérico, muy configurable)
   - **Metal Edge Wear** para desgaste tipo metálico
5. Ajustar los sliders del generator hasta el efecto deseado

### Paso 6 — Añadir detalles a mano (opcional)

Solo si hay algo muy específico que ningún generator da:

1. Añadir un Paint Layer
2. Brush apropiado (puede ser un alpha de costura, un logo, etc.)
3. Pintar directamente sobre el modelo

Para Finesse, **el 90% del trabajo se hace con Fill Layers + generators**. Pintura manual se reserva para detalles finales (módulo 09).

### Paso 7 — Iterar y ajustar

Texturizar es iterativo. Espera hacer varias pasadas:

1. Primera pasada: color base + material principal (20 min)
2. Segunda pasada: materiales secundarios por zona (30 min)
3. Tercera pasada: generators de sucio/desgaste (30 min)
4. Cuarta pasada: ajuste final de contrastes y saturación (15 min)

### Paso 8 — Organizar los layers

Al acabar, tu stack de layers tendrá 10-20 capas. Organízalas:

- Agrupa layers relacionados en **folders** (click derecho → Group Layers)
- Nómbralos descriptivamente: "Base Color", "Main Fabric", "Metal Zipper", "Wear Pass", etc.
- Esto te salva la vida cuando tengas que modificar algo después

### Paso 9 — Guardar

`Ctrl+S` — save.

Guarda versiones si vas a experimentar: `[pieza]_v02.spp`, `_v03.spp`, etc.

---

## Workflow específico para variantes

**No hagas las 3 variantes de color todavía.** En este módulo texturizas solo **una variante** (la oscura o la clara — elige una). Las otras se hacen en el módulo 08 duplicando y ajustando este archivo.

Recomendación: empezar por la **variante oscura** si la prenda tiene detalle de desgaste/textura, porque los contrastes se ven más claros sobre fondo oscuro.

---

## Ejercicio independiente

Texturiza la **capucha** del ejercicio:

1. Abre `capucha_v01.spp`
2. Aplica un Easy Diffuse base (color: elige uno — por ejemplo #1a1a1a para oscura)
3. Aplica un Smart Material de tela (Cotton, Denim, o similar)
4. Si hay zonas con cordones/herrajes, mask manualmente y aplica un material metálico
5. Añade un layer de sucio con generator Mask Editor
6. Añade un layer de desgaste en bordes con Edge Wear
7. Iterar hasta que te convenza
8. Organiza layers en folders
9. Guarda como `capucha_v02.spp`

**Tiempo estimado:** 2-3 horas.

---

## Checkpoint

- [ ] La prenda tiene un Easy Diffuse base de color plano identificable
- [ ] Al menos un Smart Material aplicado encima con textura de material (tela, cuero, metal)
- [ ] Si hay múltiples materiales por zona, están correctamente segmentados con máscaras
- [ ] Al menos un generator aplicado (Dirt, Edge Wear, o similar)
- [ ] Los layers están organizados en folders con nombres descriptivos
- [ ] Ninguna zona se ve "plana" (todo tiene algo de variación/textura)
- [ ] El archivo guardado con versionado (`_v02.spp` o posterior)

---

## Errores comunes

### "El Smart Material aplicado se ve todo uniforme, sin detalle"

Puede ser:
- El bake está mal (vuelve a revisar en módulo 06)
- El Smart Material espera resolución mayor — prueba subir a 4K temporalmente
- Los layers del Smart Material tienen opacidad muy baja

### "El Easy Diffuse no se ve — el Smart Material tapa todo"

Cambia el blending mode del Smart Material a **Overlay** o **Multiply**. O baja su opacidad.

### "Pinté una máscara y no pasa nada"

- ¿El layer con esa máscara tiene Base Color o contenido que se pueda ver?
- ¿La máscara está en el layer correcto? (verifica que estás editando el mask, no el layer)
- En Substance: blanco en máscara = se ve, negro = oculto

### "Los generators no detectan bordes"

El Curvature o AO del bake está mal. Vuelve al módulo 06 y re-bake con ajustes correctos.

### "Substance va muy lento al iterar"

- Reduce el document resolution a 2K mientras trabajas (lo subes solo al exportar si necesitas 4K)
- Cierra proyectos viejos abiertos
- Si usas una GPU AMD: Substance tiene algún bug histórico con AMD. Actualizar drivers suele ayudar

### "El color se ve diferente en 2D view vs 3D view"

Normal — el 3D view tiene iluminación aplicada. El 2D view muestra los píxeles crudos. Para ver sin iluminación, usa **F1** (Material view) que muestra sin luces.

---

## Profundización

- [Substance 3D Assets](https://substance3d.adobe.com/assets) — biblioteca de Smart Materials gratis con licencia Substance
- Canal YouTube "FlippedNormals" — tutoriales profundos de Substance Painter
- Canal "Substance 3D" oficial — tutoriales cortos y directos

Dos libros de recetas de materiales vale la pena revisar:

- **Adobe Substance 3D Community Assets** (gratis con licencia)
- **Gumroad packs** — hay artistas que venden packs de Smart Materials muy específicos (ropa técnica, denim, cuero worn, etc.)

---

**Siguiente:** [08 — Substance Painter: Variantes de color](08_substance_variantes.md)
