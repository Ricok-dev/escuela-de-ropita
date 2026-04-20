# Módulo 03 — Blender: Retopología

> Convertir el high poly en una malla limpia y eficiente dentro del presupuesto de VRChat. 4 a 6 horas de trabajo.

---

## Objetivos

Al terminar este módulo sabrás:

- Qué es la retopología y por qué es el paso que separa un modelo amateur de uno profesional
- Hacer retopología manual con el workflow de Shrinkwrap + modelado sobre superficie
- Respetar el presupuesto de tris (3,000 – 5,000 por pieza)
- Construir topología que se deforme bien en animación (edge loops en zonas de articulación)
- Eliminar geometría oculta para reducir tris sin pérdida visual
- Respetar el límite de 1–2 material slots por pieza

---

## Prerequisitos

- [Módulo 02](02_blender_sculpting.md) completo
- Tener al menos una pieza en high poly lista (la del ejercicio de sculpting o una propia)
- Familiaridad con Edit Mode de Blender (selección, vértices, caras)

---

## Conceptos clave

### Qué es y por qué se hace

La **retopología** es reconstruir la malla de forma limpia, con baja densidad de polígonos, manteniendo la forma del high poly. El resultado es el **low poly**.

Por qué es necesario:

- **Performance:** VRChat no renderiza high polys de millones de tris en tiempo real
- **Rigging:** una topología limpia se deforma bien en animación. Una topología caótica se rompe
- **UVs y texturas:** las UVs se despliegan sobre el low poly. Si la topología es mala, las UVs son un infierno
- **Bake:** el bake captura el detalle del high sobre el low. Si el low es caótico, el bake se ve mal

**No hay forma de saltarse la retopología.** Quadriflow y remesh automáticos no producen calidad profesional.

### Topología — qué busca

Una buena topología tiene estas propiedades:

- **Quads (cuadriláteros) siempre que sea posible.** Los triángulos son aceptables pero solo en zonas menores
- **Edge loops limpios** — líneas continuas de edges que siguen la forma
- **Loops extra en zonas de articulación** — codos, rodillas, axilas. Para que se deformen sin romperse
- **Densidad uniforme** — no hay zonas con 200 tris y otras con 20. El detalle se distribuye parejo
- **Cero geometría interior** — todo lo que no se ve se elimina

### El presupuesto de Finesse

Repasando lo del módulo 00:

- **3,000 – 5,000 tris por pieza.** 5k es el máximo absoluto. Apuntar a 4k es seguro
- **1–2 material slots por pieza.** Más slots = más draw calls

Durante la retopo tienes el contador de tris en la esquina del viewport (activado en módulo 01 — Statistics). Míralo constantemente.

### Eliminar geometría oculta

Si la prenda cubre una parte del cuerpo y nunca va a verse, **esa parte del cuerpo se elimina en la versión final del avatar con la ropa puesta**. Pero eso se hace después (en Unity, con Modular Avatar).

**Durante la retopo de la prenda, lo que tú eliminas es geometría de la propia prenda que queda tapada por otra pieza.** Ejemplo:

- Si la sudadera tiene un cuello alto que tapa parte del cuello base, la zona interior del cuello (que nunca se ve) no lleva geometría
- Si el pantalón mete el dobladillo dentro del zapato, la zona tapada se elimina

Regla: **si no se ve, no existe.**

---

## Herramientas y atajos

### Modifiers útiles durante retopo

| Modifier | Uso |
|----------|-----|
| **Shrinkwrap** | La malla low se "pega" a la superficie del high. Esencial |
| **Mirror** (con Clipping) | Reflejas la mitad mientras retopás |
| **Solidify** | Temporal, para ver grosor durante el proceso (se quita antes de export) |

### Edit Mode — atajos clave

| Atajo | Acción |
|-------|--------|
| `Tab` | Toggle Edit/Object mode |
| `1 2 3` | Modos de selección: vértice / edge / cara |
| `E` | Extrude |
| `F` | Fill (crear polígono entre vértices/edges seleccionados) |
| `J` | Connect Vertex (crear edge entre dos vértices seleccionados) |
| `Ctrl+R` | Loop cut (insertar loop paralelo a edges) |
| `K` | Knife — cortar libremente |
| `G` | Mover |
| `GG` | Slide — mover edge a lo largo de la superficie (no libre) |
| `Ctrl+B` | Bevel — suavizar un edge |
| `Alt+Z` | X-ray mode (activar para ver vértices ocultos) |
| `L` | Seleccionar isla de mesh conectada |
| `M → Merge` | Fusionar vértices |
| `X → Dissolve Edges` | Eliminar edge sin dejar agujero |
| `Alt+N → Flip / Recalculate` | Corregir normales |

### Addons opcionales

- **RetopoFlow** (de pago) — toolset dedicado a retopo. Más rápido pero no necesario. El método manual con Shrinkwrap es suficiente

---

## Paso a paso — workflow de retopología manual

### Paso 1 — Preparar el high poly

1. Selecciona el objeto high poly
2. Si tiene modificadores sin aplicar (Mirror, Subdivision, Solidify): decide si aplicarlos
   - **Mirror:** aplicar solo si la pieza ya está terminada y no vas a modificarla
   - **Subdivision Surface:** aplicar si aumenta el detalle que quieres capturar
   - **Solidify:** **no aplicar todavía** en el high poly si la pieza no lo necesita (Solidify duplica la geometría y complica el bake)
3. Esconde o mueve a otra collection para tenerlo como referencia limpia

### Paso 2 — Crear la malla low desde cero

1. `Shift+A → Mesh → Plane`
2. Escalar pequeño y posicionar cerca de la superficie del high poly
3. `Tab` (Edit Mode)
4. Borrar los vértices (`A → X → Vertices`) — queda un objeto vacío
5. Añadir modifier **Shrinkwrap**:
   - Target: el objeto high poly
   - Offset: 0 (o muy pequeño, 0.0001, para evitar z-fighting)
   - Wrap Method: **Nearest Surface Point**
6. Añadir modifier **Mirror** (con Clipping) si la pieza es simétrica
7. **Orden de los modifiers:** Mirror primero, Shrinkwrap después

Ahora cada vértice que añadas se pega automáticamente a la superficie del high poly.

### Paso 3 — Construir la malla

Con Edit Mode, empiezas a poner vértices y conectarlos formando quads:

**Métodos principales:**

- **Extruir desde un edge:** seleccionar un edge → `E` → arrastrar → formar el siguiente quad
- **F para llenar caras:** seleccionar 4 vértices en el orden correcto → `F` → crea un quad
- **Polybuild tool:** herramienta específica de retopo (en la barra lateral izquierda, icono de diamante con vértices). Click sobre la superficie añade vértices, Ctrl+Click conecta

**Flujo recomendado:**

1. Decide **por dónde empezar** — una arista natural de la pieza (la cintura de la sudadera, el borde de la manga)
2. Coloca una tira de vértices siguiendo esa arista
3. Extruye progresivamente formando quads cuadrados (no muy alargados ni muy deformes)
4. Ve avanzando zona por zona
5. Donde hay articulación (codo, axila, rodilla) → **mete 2-3 loops extra** muy cerca entre sí. Esto permite que la zona se doble sin romperse

### Paso 4 — Densidad correcta

Vas a ir viendo el contador de tris en Statistics. Pregúntate:

- **¿Tengo la densidad uniforme?** Si una parte tiene quads de 1cm y otra de 5cm, ajusta
- **¿Estoy cerca del presupuesto?** Si pasas de 5k tris, tienes que simplificar

Si te pasas de tris:

- Elimina loops innecesarios (selecciona un loop con `Alt+Click` en un edge → `X → Dissolve Edges`)
- Reduce densidad en zonas sin detalle visible (parte trasera lisa, por ejemplo)

### Paso 5 — Edge loops en zonas de articulación

Para que la ropa se deforme bien:

- **Hombros / axilas:** 2-3 loops paralelos muy cercanos. Así el brazo puede subir sin que la manga se estire linealmente
- **Codos:** igual, 2-3 loops juntos
- **Rodillas:** igual
- **Cuello:** un par de loops en la base del cuello

Regla general: **donde hay movimiento, hay loops.**

### Paso 6 — Eliminar geometría oculta

Con el low ya construido:

1. Visualizar qué partes van a estar permanentemente tapadas
2. En Edit Mode, seleccionar esa geometría con `Alt+Z` (X-ray) + box select
3. `X → Faces`

Ejemplos típicos:

- Cara interior del cuello de una sudadera (tapada por el cuello del avatar)
- Parte superior del pantalón que queda debajo de la sudadera
- Interior de una capucha (si nunca se baja)

**Atención:** no borres nada si tienes dudas. Puedes eliminar en Unity después con más contexto.

### Paso 7 — Aplicar Shrinkwrap

Cuando el low está completo:

1. Salir de Edit Mode
2. En el panel de modifiers: click en el menú del Shrinkwrap → **Apply**
3. Ahora la malla no depende del high poly — es independiente

**Importante:** antes de aplicar Shrinkwrap, asegúrate de que el high poly está en su posición final y escalado correcto. Después de aplicar no puedes rehacerlo sin reconstruir la malla.

### Paso 8 — Verificar normales

Normales mal orientadas arruinan el bake y el render:

1. Edit Mode
2. `A` (seleccionar todo)
3. `Alt+N → Recalculate Outside`
4. **Verifica:** activa Face Orientation en Viewport Overlays (debajo de View) — las caras azules están bien, las rojas están al revés

Si hay caras rojas que Recalculate no arregla:
- Selecciona solo esas caras
- `Alt+N → Flip`

### Paso 9 — Limpiar merges

Revisar que no haya vértices dobles:

1. Edit Mode, seleccionar todo
2. `Mesh menu → Clean Up → Merge by Distance`
3. En el popup, dejar la distancia por defecto (0.0001)
4. Enter

Te dice cuántos vértices fusionó. Suele ser unos cuantos.

### Paso 10 — Aplicar Mirror (opcional por ahora)

Si la pieza es simétrica y ya está terminada:

1. Apply Mirror modifier

**Si vas a necesitar ajustar la pieza más adelante, no lo apliques todavía.**

---

## Material slots — máximo 1 o 2

Cada material slot en Blender se traduce en un draw call en VRChat. Regla de Finesse: **máximo 2 slots por pieza**.

Verificar:

1. Object Data Properties (icono de mesh verde)
2. Pestaña **Material Properties** (bola roja)
3. Ver la lista de slots

Si hay más de 2:

- Decidir cuáles agrupar. Ejemplo: tela principal + metal de cremalleras = 2 slots. Todo lo demás se une a uno de esos dos
- Seleccionar las caras de un slot en Edit Mode → cambiar su slot assignment al que toque

---

## Ejercicio independiente

Retopoá la **capucha** del ejercicio del módulo 02:

1. Abre el archivo `ejercicio_capucha_v01.blend`
2. Aplica los modifiers necesarios al high poly (Mirror, Subdivision) o déjalos como están si la forma ya convence
3. Crea una malla nueva con Shrinkwrap apuntando al high poly
4. Construye la retopo manual siguiendo la forma de la capucha
5. **Objetivo de tris: 1,500 – 2,500** (una capucha no necesita 5k)
6. Mete 2 loops en la zona del borde frontal para que se deforme bien
7. Elimina la geometría interior (si la capucha siempre está puesta, el interior no se ve)
8. Aplica Shrinkwrap y Mirror
9. Verifica normales
10. Guarda como `ejercicio_capucha_retopo_v01.blend`

**Tiempo estimado:** 2-3 horas.

---

## Checkpoint

Para considerar el módulo aprobado:

- [ ] Tu pieza tiene una malla low construida desde cero con Shrinkwrap
- [ ] El contador de tris está dentro del presupuesto de la pieza
- [ ] La topología es mayoritariamente quads
- [ ] Hay edge loops extra en al menos una zona de articulación
- [ ] Has eliminado geometría oculta (al menos algo)
- [ ] Tienes máximo 2 material slots
- [ ] Las normales están todas orientadas hacia fuera (Face Orientation azul)
- [ ] No hay vértices duplicados (has corrido Merge by Distance)
- [ ] Shrinkwrap está aplicado
- [ ] Mirror aplicado si la pieza lo requiere

---

## Errores comunes

### "Los vértices no se pegan a la superficie del high poly"

El Shrinkwrap no está bien configurado o no está activo. Revisa:
- Target está asignado al objeto high poly correcto
- Wrap Method es Nearest Surface Point
- El modifier está activado (ícono del ojo)

### "Mi mesh low cruza a través del high poly en algunos puntos"

Usa un **Offset** pequeño en el Shrinkwrap (0.001) para que el low quede ligeramente por fuera del high. Evita z-fighting en el bake.

### "Tengo ngones (polígonos de 5+ lados)"

Los ngones no están totalmente prohibidos pero son problemáticos. Conviértelos a quads:
- Selecciona el ngón
- `Ctrl+F → Face menu → Triangulate Faces` si quieres triangular
- O añade un loop con `Ctrl+R` para partirlo en quads

### "Me paso del presupuesto de tris"

Estrategias:
- Eliminar loops en zonas sin detalle (parte plana lisa de la prenda)
- Reducir densidad general
- Simplificar zonas que no van a deformarse

### "La topología tiene quads muy deformes (triángulos alargados, cuadriláteros torcidos)"

Pasa con el flujo manual. Soluciones:
- Usa `GG` (slide) para ajustar vértices sin romper la superficie
- Añade o quita loops para redistribuir densidad
- Acepta imperfecciones pequeñas — no hace falta perfección geométrica

### "El bake después sale con artefactos"

Varias causas, pero las más frecuentes son:
- Normales mal orientadas (revisa con Face Orientation)
- Shrinkwrap no aplicado
- Geometría doble (Merge by Distance no corrido)
- Low demasiado cerca del high (sube el Offset)

---

## Profundización

Para retopología avanzada:

- [.notas/DICCIONARIO_3D.md](../.notas/DICCIONARIO_3D.md):
  - **Blender — Mask Extract y técnicas de retopo ligero**
  - **Blender — Edit Mode: conexiones, loops y selección por islas**

**Tutoriales recomendados:**

- Buscar "retopology clothing blender" en YouTube. Cualquier tutorial de retopo de ropa de personaje sirve — la técnica es universal
- El canal "CG Cookie" tiene cursos profundos de topología

**Herramienta de pago opcional:** si haces mucha ropa y quieres acelerar, **RetopoFlow** es la referencia. No es necesario para el curso — con Shrinkwrap manual es suficiente.

---

**Siguiente:** [04 — Blender: UVs](04_blender_uvs.md)
