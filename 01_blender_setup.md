# Módulo 01 — Blender: Setup

> Una hora de configuración. Te ahorra cientos de horas de pelearte con el programa.

---

## Objetivos

Al terminar este módulo sabrás:

- Configurar Blender con los ajustes correctos para sculpting de ropa
- Instalar los addons esenciales (F2, Screencast Keys)
- Asignar los atajos custom que vas a usar constantemente
- Importar un avatar base como referencia
- Preparar una escena inicial guardada que usarás como punto de partida para cualquier pieza

---

## Prerequisitos

- [Módulo 00 — Fundamentos](00_fundamentos.md) leído y entendido
- Blender 4.4 o superior instalado
- Archivo `.blend` o `.fbx` de un avatar base (Minase o Shinra) a mano

---

## Conceptos clave

### Por qué los ajustes por defecto no sirven

Blender viene configurado para uso general (animación, modelado técnico, render). Para sculpting — y especialmente para sculpting de ropa sobre un avatar base — los defaults son ineficientes:

- La cámara orbita sobre el centro de la escena, no sobre lo que estás viendo
- El viewport shading no muestra bien el detalle del sculpting
- Algunos brushes que vas a usar constantemente (Draw Sharp) vienen configurados al revés
- Los atajos por defecto no cubren la mitad de los brushes que necesitas

Los ajustes de este módulo son estándar en la industria del sculpting, no una preferencia personal.

### Focal length — por qué importa

La longitud focal de la cámara del viewport controla la distorsión de perspectiva.

- **Focal bajo (35–50mm)** — gran angular, distorsiona las proporciones. Útil para ver el conjunto, pero engaña en detalle
- **Focal alto (90–130mm)** — similar al ojo humano, sin distorsión. Esencial para sculpting de precisión

Blender por defecto usa 50mm. Lo vas a subir a 90mm.

### Pack de recursos

Cuando un archivo `.blend` usa texturas o referencias externas, por defecto las enlaza por ruta. Si mueves el archivo o lo mandas a otra persona, las referencias se rompen.

**Pack All Into .blend** (activo) empaqueta todo dentro del archivo. Es el modo que vas a usar siempre.

---

## Herramientas y atajos que vas a asignar

Al terminar este módulo tendrás estos atajos funcionando (asignados manualmente):

| Atajo | Brush / Acción |
|-------|----------------|
| `V` | Draw |
| `G` | Grab |
| `1` | Draw Sharp |
| `2` | Clay Strips |
| `3` | Scrape Fill |
| `6` | Inflate |
| `I` | Inflate (alternativo) |

Además, el **Quick Favorites** (`Q`) con:
- Symmetries (XYZ)
- Mask Extract

---

## Paso a paso

### 1. Preferences — Input

1. Abrir Blender
2. Cerrar la splash screen (click fuera)
3. `Edit → Preferences → Input`
4. Activar:
   - **Emulate 3 Button Mouse** — permite orbitar con Alt+click (útil si usas trackpad o tablet)
   - **Orbit Around Selection** — crítico. Orbitas alrededor de lo que seleccionas, no del centro

### 2. Preferences — Save & Load

1. Ir a la sección **Save & Load**
2. Activar **Auto Save Preferences** (para que estos cambios persistan)

### 3. Addons esenciales

1. En Preferences ir a la pestaña **Get Extensions**
2. Buscar e instalar **F2** — mejora la función `F` (fill faces) y permite Bridge Edge Loops más limpio
3. Buscar e instalar **Screencast Keys** — muestra en pantalla las teclas que presionas. Útil para aprender y para grabar tutoriales

Cerrar Preferences.

### 4. Limpiar escena y configurar viewport

1. Borrar el cubo por defecto: click sobre él + `X` + Enter
2. Cambiar el **Viewport Shading** a **Matcap Attribute**:
   - En la esquina superior derecha del viewport, click en el tercer icono de shading (pequeño círculo)
   - En las opciones, seleccionar **Matcap** y elegir el modo "Attribute"
   - Esto da el look blanco mate clásico de sculpting, ideal para ver volúmenes

3. **Viewport Overlays:**
   - Click en el icono de los dos círculos superpuestos (arriba del viewport)
   - Desactivar **Floor** (el grid del suelo — distrae en sculpting)
   - Activar **Statistics** (muestra el contador de triángulos — lo vas a mirar constantemente)

4. **Focal length:**
   - `N` para abrir el panel lateral del viewport
   - Pestaña **View**
   - Cambiar **Focal Length** a **90mm**

### 5. Pack de recursos

1. `File → External Data → Automatically Pack Resources → ON`

### 6. Asignar atajos custom de brushes

Esto es lo más tedioso. Se hace una vez y ya está para siempre.

Por cada brush de la tabla de arriba:

1. Entrar en **Sculpt Mode** (con algún objeto seleccionado; puedes crear una esfera temporal con `Shift+A → Mesh → UV Sphere`)
2. En el panel izquierdo de brushes, **click derecho** sobre el brush deseado
3. Seleccionar **Assign Shortcut**
4. Presionar la tecla que corresponde (ver tabla)
5. Repetir para cada brush

**Importante con Clay Strips:** además del atajo, en el panel derecho **Tool → Stroke → Radius**, activar **Size Pressure** (hace que el tamaño responda a la presión del stylus si usas tableta).

### 7. Arreglar Draw Sharp

Draw Sharp viene configurado como **sustractivo** por defecto (hace surcos hacia dentro). Para sculpting de detalles positivos (bordes, costuras) lo quieres **aditivo**:

1. Seleccionar Draw Sharp (tecla `1`)
2. En el toolbar superior del viewport, buscar el icono `+` / `−`
3. Click para cambiar a `+` (aditivo)

**Atención:** este cambio **no persiste entre sesiones**. Cada vez que abras Blender hay que volver a invertirlo. O guardar una copia personalizada del brush.

### 8. Quick Favorites

El menú Quick Favorites (`Q`) es personalizable. Vas a añadirle dos operaciones que usarás mucho:

**En Sculpt Mode:**

1. Click en el menú **Symmetry** (los iconos XYZ arriba del viewport)
2. Click derecho sobre uno de ellos
3. **Add to Quick Favorites**
4. Repetir con **Mask → Mask Extract** (Mask menu arriba)

**En Object Mode:**

1. `Ctrl+Tab` o cambiar manualmente a Object Mode
2. Add Modifier → Generate → click derecho en **Mirror** → Add to Quick Favorites
3. Repetir con **Subdivision Surface** y **Solidify**

### 9. Importar avatar base

1. `File → Import → FBX` (si tienes `.fbx`) o `File → Append` (si tienes `.blend`)
2. Navegar al archivo del avatar base (Minase o Shinra)
3. Importar

El avatar debería aparecer en el centro de la escena. Si viene con armature y texturas, está bien — vas a trabajar sobre él como referencia visual.

### 10. Organizar y guardar

1. Seleccionar todos los objetos del avatar
2. `M → New Collection` → nombre: `body_base`
3. En el Outliner, click en el ojo para ocultar/mostrar la collection (útil cuando estés trabajando sobre el avatar)

4. `Ctrl+S` → guardar como `setup_finesse_base.blend` en la carpeta del proyecto

Este archivo es tu plantilla. Cada prenda nueva empieza duplicando este archivo — no vuelves a configurar Blender desde cero.

---

## Ejercicio independiente

1. Cierra Blender completamente
2. Vuelve a abrirlo
3. **Verifica que todas las preferencias persisten** (Orbit Around Selection, Auto Save, etc.)
4. **Verifica que los addons siguen activos** (F2, Screencast Keys)
5. **Verifica que los atajos custom de brushes funcionan** (presiona `V`, `G`, `1`, `2`, `3`, `6` en Sculpt Mode)
6. Abre tu archivo `setup_finesse_base.blend`
7. Verifica que el avatar base se muestra correctamente
8. Orbita alrededor de la cabeza del avatar — debería orbitar sobre la cabeza, no sobre el centro de la escena (esto confirma **Orbit Around Selection**)

Si alguna cosa falla, revisa la sección correspondiente antes de seguir.

---

## Checkpoint

Para considerar el módulo aprobado, debes tener **todo lo siguiente** funcionando:

- [ ] Preferences: Emulate 3 Button Mouse activo
- [ ] Preferences: Orbit Around Selection activo
- [ ] Preferences: Auto Save Preferences activo
- [ ] Addon F2 instalado y activo
- [ ] Addon Screencast Keys instalado y activo
- [ ] Viewport Shading en Matcap Attribute
- [ ] Statistics visible en el viewport (ves el número de tris en la esquina)
- [ ] Focal length a 90mm
- [ ] Automatically Pack Resources activo
- [ ] Atajos de brushes `V G 1 2 3 6 I` funcionando en Sculpt Mode
- [ ] Draw Sharp configurado como aditivo
- [ ] Quick Favorites con Symmetry + Mask Extract + Mirror + Subdivision Surface + Solidify
- [ ] Avatar base importado y en una collection `body_base`
- [ ] Archivo guardado como `setup_finesse_base.blend`

No avances al módulo 02 sin esto. Todas las técnicas siguientes asumen este setup.

---

## Errores comunes

### "Los atajos no persisten entre sesiones"

Te faltó **Auto Save Preferences**. Vuelve a Preferences y actívalo. Luego `Ctrl+S` en Preferences para guardar manualmente una vez.

### "Al orbitar, la cámara va a un punto random"

No activaste **Orbit Around Selection**. Es el error más común y el que más te va a frustrar. Actívalo y verás la diferencia inmediatamente.

### "Draw Sharp sigue sustrayendo"

O no pulsaste bien el icono `+`/`−`, o lo has vuelto a abrir y se reseteó. Blender no guarda el estado de este toggle entre sesiones — es un bug conocido. Tenlo presente: cada vez que abras el archivo, primer paso antes de usar Draw Sharp es verificar que está en `+`.

### "El avatar base se ve negro o con texturas raras"

Dos causas posibles:

1. **Matcap activo** — en Matcap shading no ves texturas, solo volumen. Normal. Cambia temporalmente a **Solid** o **Material Preview** para ver colores si quieres. Vuelve a Matcap para sculpting
2. **Texturas no empaquetadas** — si importaste por FBX y el archivo referenciaba texturas externas que no están, se ve negro. Activa **Automatically Pack Resources** y vuelve a importar desde la fuente

### "Blender crashea al abrir mi archivo"

Probablemente el avatar base es muy pesado. Soluciones:

- En el Outliner, ocultar el rig/armature del avatar mientras trabajas
- Bajar temporalmente la subdivision del avatar si tiene un modifier
- Trabajar con una copia low del avatar (duplica el avatar → aplica un Decimate modifier al 30% → oculta el original)

---

## Profundización

Toda la teoría de este módulo está también en:

- [.notas/DICCIONARIO_3D.md](../.notas/DICCIONARIO_3D.md) — sección **Blender — Setup recomendado para sculpting** y **Blender — Atajos de Sculpting**

Si quieres entender por qué cada brush hace lo que hace antes de empezar a usarlos en serio, lee ahora la sección **Blender — Técnicas de Sculpting** del diccionario. No es obligatorio — también lo vas a aprender haciendo en el módulo 02.

---

**Siguiente:** [02 — Blender: Sculpting](02_blender_sculpting.md)

Antes de pasar, asegúrate de haber pasado el checkpoint completo. Si tu Blender no está correctamente configurado, el módulo 02 se vuelve tres veces más difícil.
