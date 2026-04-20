# Módulo 05 — Blender: Export a Substance

> Sacar el high poly y el low poly en formatos correctos para bake en Substance. 30 minutos.

---

## Objetivos

Al terminar este módulo sabrás:

- Exportar el low poly como FBX con los ajustes correctos para Substance Painter
- Exportar el high poly separado (como FBX o OBJ) para ser usado como fuente de bake
- Usar el naming convention de Finesse para sufijos `_low` y `_high`
- Verificar que el export es correcto antes de cambiar de programa

---

## Prerequisitos

- [Módulo 04](04_blender_uvs.md) completo
- Low poly con UVs desplegadas
- High poly separado en una collection o archivo

---

## Conceptos clave

### Por qué dos archivos separados

Substance Painter hace bake tomando un archivo **low** y un archivo **high** y generando los mapas (Normal, AO, Curvature, etc.) a partir de la diferencia entre ambos.

- El **low** es el que llevas a VRChat
- El **high** solo se usa para el bake. No se entrega a nadie

### Naming convention de Finesse

Para cada pieza:

- `[pieza]_low.fbx` — por ejemplo `sudadera_low.fbx`
- `[pieza]_high.fbx` — por ejemplo `sudadera_high.fbx`

Los sufijos `_low` y `_high` son **obligatorios** porque Substance usa esos sufijos para emparejar meshes en el bake automático por Match by Mesh Name.

### Match by Mesh Name — el truco que ahorra horas

Dentro de los FBX, si una mesh se llama `sudadera_cuerpo_low` y hay otra en el high llamada `sudadera_cuerpo_high`, Substance las empareja automáticamente para el bake. Cada mesh hace bake solo contra su pareja — no se contamina con otras meshes cercanas.

**Sin Match by Mesh Name:** el bake mezcla detalle de piezas distintas y sale sucio. Con Match by Mesh Name: cada pieza queda limpia.

### Better FBX Exporter

El exporter FBX nativo de Blender tiene bugs conocidos. Finesse usa **Better FBX Importer/Exporter** (addon de pago, ~15€). Exporta FBX más limpios con menos problemas de escala, rotación y normales.

Si no tienes Better FBX, el exporter nativo funciona pero requiere más cuidado en los ajustes. Este módulo cubre ambos.

---

## Paso a paso

### Paso 1 — Organizar las meshes antes de exportar

Antes del export, revisa que cada mesh tiene:

- **Nombre correcto con sufijo `_low` o `_high`.** Ejemplos:
  - `sudadera_cuerpo_low`
  - `sudadera_capucha_low`
  - `sudadera_cordones_low`
  - (Y sus equivalentes `_high`)
- **Location 0,0,0 / Rotation 0,0,0 / Scale 1,1,1.** En el panel N → Item, verifica
- **Si location/rotation/scale no están limpios:** `Ctrl+A → All Transforms` para aplicarlos

### Paso 2 — Aplicar modifiers pendientes

Si hay modifiers activos que afectan a la geometría final:

- **Mirror, Subdivision Surface:** aplicar en el low
- **Solidify:** aplicar si se quiere que el bake capture el grosor; dejar si no
- **Shrinkwrap:** ya debería estar aplicado del módulo de retopo

En el high poly: puedes dejar los modifiers como modifiers (no aplicar) — al exportar se evalúan.

### Paso 3 — Colección del low

1. Organiza todas las meshes del **low poly** en una collection llamada `low`
2. Selecciona solo esa collection (click en el nombre en el Outliner + `Select All` con el menú contextual, o seleccionar cada mesh manualmente)

### Paso 4 — Exportar el low como FBX

**Con Better FBX Exporter:**

1. `File → Export → Better FBX (.fbx)`
2. Ajustes clave:
   - **Selected Objects**: ON
   - **Scale**: 1.0
   - **Apply Scale**: FBX All
   - **Forward**: -Z Forward
   - **Up**: Y Up
   - **Apply Unit**: ON
   - **Bake Space Transform**: OFF
   - **Object Types**: Mesh únicamente (desactivar Armature, Camera, Light)
   - **Use Custom Properties**: OFF
3. Nombre del archivo: `[pieza]_low.fbx`
4. Export

**Con el exporter nativo:**

1. `File → Export → FBX (.fbx)`
2. Ajustes:
   - **Include**: Selected Objects ON
   - **Transform**:
     - Scale: 1.00
     - Apply Scalings: FBX All
     - Forward: -Z Forward
     - Up: Y Up
     - Apply Unit: ON
     - Use Space Transform: ON
   - **Geometry**:
     - Smoothing: Face
     - Apply Modifiers: ON
     - Loose Edges: OFF
   - **Armature**: todos desactivados (no se exporta rig aquí)
3. Export

### Paso 5 — Exportar el high como FBX (u OBJ)

1. Ocultar la collection `low`, mostrar la del `high`
2. Seleccionar las meshes del high
3. Mismo flujo que el low pero exportando a `[pieza]_high.fbx`

**Alternativa OBJ:** para high poly muy denso, OBJ a veces va más rápido. Substance acepta ambos. Usa lo que prefieras.

Si exportas OBJ:

1. `File → Export → Wavefront (.obj)`
2. **Selected Only**: ON
3. **Apply Modifiers**: ON
4. **Triangulate Faces**: OFF (conservar quads del high para mejor bake)
5. **Smoothing Groups**: ON

### Paso 6 — Verificar los FBX exportados

Antes de cambiar de programa, es bueno verificar que los FBX salieron bien:

1. Abre un Blender nuevo (File → New → General)
2. Importa el `[pieza]_low.fbx`
3. Comprueba:
   - La mesh se importa sin warnings
   - La escala es correcta (mismo tamaño que en el original)
   - Las UVs están presentes (Edit Mode → UV workspace → no está vacío)
   - Los nombres de las meshes tienen el sufijo `_low`

Si algo falla, corrige en el archivo original y vuelve a exportar.

### Paso 7 — Organizar los archivos

En la carpeta del proyecto, siguiendo la estructura de Finesse:

```
[proyecto]/fbx/
├── base/
│   └── avatar_base_minase.fbx
├── produccion/
│   ├── sudadera_low.fbx
│   ├── sudadera_high.fbx
│   ├── pantalon_low.fbx
│   └── pantalon_high.fbx
```

---

## Checkpoint

- [ ] Todas las meshes del low poly tienen nombre con sufijo `_low`
- [ ] Todas las meshes del high poly tienen nombre con sufijo `_high`
- [ ] Todas las meshes tienen transforms limpios (0,0,0 / 0,0,0 / 1,1,1)
- [ ] `[pieza]_low.fbx` exportado
- [ ] `[pieza]_high.fbx` exportado (o `.obj`)
- [ ] Los FBX verificados: escala correcta, UVs presentes, sin warnings al importar
- [ ] Archivos organizados en `/fbx/produccion/` del proyecto

---

## Errores comunes

### "Substance me dice que no encuentra UVs al importar"

Exportaste sin marcar la opción de incluir UVs, o el exporter nativo tiene el bug ocasional. Solución:
- Vuelve a exportar con Better FBX
- O con el nativo: asegurate de que Geometry → Loose Edges está OFF y que las UVs están aplicadas en Blender

### "La escala en Substance es diferente a Blender"

El Apply Scalings está mal. Usa **FBX All** (Better FBX) o activa **Apply Unit** (nativo).

### "Las meshes aparecen rotadas 90° en Substance"

Ajustes de Forward/Up incorrectos. Usa `-Z Forward` + `Y Up`.

### "El bake en Substance sale con líneas/artefactos raros"

Probablemente Match by Mesh Name no emparejó bien. Revisa:
- Los sufijos `_low` y `_high` son **exactamente** iguales en ambos archivos (cuidado con mayúsculas)
- Cada mesh del high tiene su pareja en el low

### "El high es demasiado pesado y Substance crashea al importar"

Reduce la densidad del high antes de exportar:
- Aplica Decimate modifier al high (ratio 0.5) si tiene demasiados tris
- Un high de 500k a 2M tris es suficiente. 10M tris es innecesario

---

## Profundización

- Documentación oficial de Substance sobre bake: [substance3d.adobe.com/documentation](https://substance3d.adobe.com/documentation)
- Better FBX Exporter: estándar de facto en producción profesional. La inversión se amortiza en 2-3 proyectos

---

**Siguiente:** [06 — Substance Painter: Bake](06_substance_bake.md)
