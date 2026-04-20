# Módulo 06 — Substance Painter: Bake

> Primer contacto con Substance. Importar el FBX y generar los mapas base para texturizar. 1 hora.

---

## Objetivos

Al terminar este módulo sabrás:

- Crear un proyecto nuevo en Substance Painter con los ajustes correctos
- Importar el low poly con UVs
- Hacer bake de los mapas esenciales (Normal, AO, Curvature, Position, Thickness, World Space Normal, ID)
- Detectar y corregir artefactos de bake (skirts, bleeding, sombras raras)
- Guardar el `.spp` del proyecto para trabajar después

---

## Prerequisitos

- [Módulo 05](05_blender_export.md) completo
- `[pieza]_low.fbx` y `[pieza]_high.fbx` exportados
- Substance Painter instalado y licencia activa

---

## Conceptos clave

### Qué genera un bake

Los mapas de bake son **información sobre la forma del modelo** encapsulada en texturas 2D. Cada mapa es una herramienta diferente para generar materiales procedurales.

| Mapa | Qué contiene | Para qué se usa |
|------|--------------|-----------------|
| **Normal** | Detalle del high poly capturado sobre el low | Simula geometría sin tris extra |
| **World Space Normal** | Dirección de las normales en espacio mundial | Generators que reaccionan a orientación (ej. sombra superior) |
| **AO (Ambient Occlusion)** | Sombras de contacto entre zonas | Profundidad, sucio en huecos |
| **Curvature** | Dónde hay aristas cóncavas/convexas | Efectos de borde: desgaste, pintura acumulada en esquinas |
| **Position** | Posición de cada píxel en el espacio 3D | Generators basados en altura o zona |
| **Thickness** | Grosor estimado del objeto | Materiales translúcidos |
| **ID** | Color por material/parte del mesh | Segmentación para aplicar materiales distintos por zona |

**Los Smart Materials de Substance (que vas a usar en el módulo 07) dependen de estos mapas.** Sin bake correcto, los Smart Materials se ven mal.

### Match by Mesh Name

Del módulo anterior: las meshes del low (`_low`) se emparejan automáticamente con las del high (`_high`) que tengan el nombre base coincidente. Así el bake de cada pieza queda limpio sin contaminación cruzada.

### Cage / Max Frontal Distance

El bake "proyecta rayos" desde el low hacia el high para capturar detalle. La distancia máxima de proyección es el **Max Frontal Distance** (y Max Rear Distance). Si es muy corta, no captura todo el detalle. Si es muy larga, captura detalle de piezas vecinas (contaminación).

Por defecto Substance usa valores sensatos. A veces hay que ajustar.

---

## Paso a paso

### Paso 1 — Crear proyecto nuevo

1. Abrir Substance Painter
2. `File → New`
3. Ajustes:
   - **Template**: PBR - Metallic Roughness (alta)
   - **File (mesh)**: selecciona tu `[pieza]_low.fbx`
   - **Document Resolution**: 2048 (para trabajo)
   - **Normal Map Format**: OpenGL (importante: Unity usa OpenGL, no DirectX)
   - **Compute Tangent Space Per Fragment**: ON
4. Click **OK**

El proyecto se crea. Ves la mesh en el centro, texture set a la derecha, layers a la izquierda.

### Paso 2 — Abrir el bake window

1. En el Texture Set Settings (panel derecho), scroll hasta la sección **Mesh maps**
2. Click en el botón **Bake Mesh Maps**

Se abre la ventana de baking.

### Paso 3 — Asignar el high poly

1. En la ventana de bake, arriba: sección **Common parameters**
2. **Output Size**: 2048 (debe coincidir con el document resolution)
3. **High Definition Meshes**: click en el folder icon y selecciona tu `[pieza]_high.fbx` (o `.obj`)
4. **Max Frontal Distance**: 0.01 (default). Si tu modelo es pequeño y hay contaminación, reduce a 0.005
5. **Max Rear Distance**: 0.01 (default)
6. **Match**: **By Mesh Name**
7. **Average Normals**: ON (si tienes edges duros, probar a desactivar)
8. **Ignore Backface**: ON

### Paso 4 — Seleccionar los mapas a bakear

En la columna izquierda de la ventana, marca:

- [x] **Normal**
- [x] **World Space Normal**
- [x] **ID** (si has asignado colores en Blender, útil; si no, skip)
- [x] **Ambient Occlusion**
- [x] **Curvature**
- [x] **Position**
- [x] **Thickness**

### Paso 5 — Bakear

1. Click en **Bake selected textures** (o **Bake all**)
2. Esperar. Con un high de 1M tris a 2K, tarda entre 30 segundos y 2 minutos

Cuando termina, cada mapa aparece visualizado en la ventana.

### Paso 6 — Inspeccionar los mapas

**Normal map** — verificar:
- Predominantemente azul-violáceo
- El detalle del high se ve reflejado (costuras, pliegues, relieves)
- No hay zonas blancas raras, líneas horizontales o sombras cuadradas

**AO** — verificar:
- Zonas oscuras en los huecos y contactos
- Zonas claras en las superficies expuestas
- No hay manchas negras raras (indicarían contaminación)

**Curvature** — verificar:
- Aristas convexas se ven claras
- Aristas cóncavas se ven oscuras
- Superficie plana gris medio

### Paso 7 — Cerrar la ventana y ver el resultado

1. Click en **Return to painting**
2. La mesh ahora se ve con los mapas aplicados (cambia visualmente)

### Paso 8 — Guardar el proyecto

1. `File → Save As`
2. Nombre: `[pieza]_v01.spp`
3. Ubicación: `/[proyecto]/substance/`
4. Save

---

## Artefactos comunes y cómo arreglarlos

### "Hay líneas o costuras muy marcadas en el Normal Map"

Causa: las UVs cortan en zonas donde normales difieren mucho. Posibles arreglos:
- Añadir costuras en zonas donde haya transiciones de normal raras
- Desactivar **Average Normals** y probar de nuevo
- Volver a Blender y verificar normales (Alt+N → Recalculate Outside)

### "El Normal capturó detalle de una pieza vecina que no le corresponde"

El Max Frontal/Rear Distance es demasiado grande, o Match by Mesh Name no funcionó.
- Verifica que los nombres `_low` y `_high` coinciden exactamente
- Reduce Max Frontal/Rear a 0.005 o menos
- Re-bake

### "Hay 'skirts' — bandas amarillas/rojas en los bordes de las islas UV"

Normal. Es el **padding** para evitar bleeding al muestrear el borde. Si es excesivo:
- Aumenta el padding ligeramente en los ajustes de bake
- Verifica que las islas tienen suficiente margen entre ellas en el UV

### "AO se ve todo uniforme, sin variación"

El AO no detectó los huecos. Posibles causas:
- El high es igual al low (te faltó high detail)
- El Max Distance es muy pequeño y los rayos no llegan a los huecos
- Revisa que el high poly cargado es el correcto (no el low por error)

### "Curvature está todo gris sin información"

El high probablemente no tiene bordes marcados. Revisa en Blender que el high tiene suficiente detalle en las aristas.

---

## Ejercicio independiente

Bake completo de la **capucha**:

1. Exporta desde Blender `capucha_low.fbx` y `capucha_high.fbx`
2. Crea un proyecto Substance nuevo con el low a 2K
3. Bake con el high como source
4. Inspecciona todos los mapas
5. Si hay artefactos, ajusta Max Distance o UVs y re-bake
6. Guarda como `capucha_v01.spp`

**Tiempo estimado:** 45 min – 1 hora.

---

## Checkpoint

- [ ] Proyecto Substance creado con Normal Format OpenGL
- [ ] Low poly importado correctamente (se ve la mesh en el viewport)
- [ ] High poly seleccionado en el bake window
- [ ] Match by Mesh Name activado
- [ ] Los 7 mapas seleccionados bakeados
- [ ] Normal map se ve limpio (sin líneas ni manchas raras)
- [ ] AO muestra sombras coherentes en huecos
- [ ] Curvature muestra aristas
- [ ] Proyecto guardado como `.spp`

---

## Errores comunes

### "Al crear el proyecto, Substance dice 'UVs not found'"

El FBX exportado no llevaba UVs. Vuelve al módulo 05 y re-exporta.

### "Las normales se ven invertidas (el modelo parece 'abombado hacia dentro')"

Normal Format está en DirectX. Cámbialo a OpenGL en los settings del Texture Set (para nueva textura) o desde `Edit → Project Configuration`.

### "El modelo aparece muy pequeño / muy grande"

Problema de escala en el export de Blender. Revisa los ajustes de Apply Scalings (módulo 05).

### "No puedo cambiar la resolución del texture set"

Substance permite cambiarla: Texture Set Settings → Size. Si te da error al subir a 4K, reinicia Substance — a veces hay que relanzar después de cambiar size.

---

## Profundización

- [Guía oficial de bake en Substance](https://substance3d.adobe.com/documentation/spdoc/baking-172818419.html)
- Canal de YouTube oficial de Adobe Substance 3D — tutoriales cortos muy bien explicados

---

**Siguiente:** [07 — Substance Painter: Materials](07_substance_materials.md)
