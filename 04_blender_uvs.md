# Módulo 04 — Blender: UVs

> Desplegar la malla low en un mapa 2D para que Substance pueda pintar sobre ella. 2 a 3 horas.

---

## Objetivos

Al terminar este módulo sabrás:

- Marcar costuras (seams) en zonas invisibles para que el desplegado quede limpio
- Desplegar la malla (unwrap) con buena relación densidad-tamaño
- Empaquetar UVs aprovechando el espacio disponible
- Validar que no hay overlaps ni estiramientos
- Exportar el FBX con UVs correctas para Substance

---

## Prerequisitos

- [Módulo 03](03_blender_retopologia.md) completo
- Low poly limpio, con normales correctas, dentro del presupuesto de tris
- Shrinkwrap aplicado y Mirror aplicado (si aplica)

---

## Conceptos clave

### Qué es una UV y qué hace una costura

Cada vértice del modelo 3D tiene una coordenada 2D asociada — su posición en el "desplegado". El conjunto de esas coordenadas es el **UV map**.

Una **costura (seam)** es un corte en el modelo que le dice al unwrap "por aquí puedes separar la malla para aplanarla". Sin costuras, no hay forma de aplanar una superficie cerrada (imagina intentar desenvolver una pelota en una sola pieza sin cortarla — imposible).

### Dónde poner las costuras

Regla de oro: **donde no se vean**.

- Por dentro de la manga (línea interior desde axila hasta el puño)
- Por debajo del brazo (desde axila hasta la cintura)
- Interior de la pierna (entre muslos y tobillo)
- Detrás del cuello / en la nuca
- Bajo el arco del pie
- Detrás de la capucha (centro posterior)

**Nunca** en el pecho, frente, centro de la espalda visible, cara exterior de las mangas.

### Densidad uniforme — Texel Density

Cuando despliegas, algunas partes quedan más grandes en el espacio UV y otras más pequeñas. Eso determina la nitidez de la textura:

- Parte grande en UV = más píxeles = textura más nítida
- Parte pequeña en UV = menos píxeles = textura pixelada

**Objetivo:** densidad uniforme en toda la prenda. Si una zona tiene 200 píxeles/cm y otra tiene 50, se nota a la vista en VRChat.

La única excepción: **partes poco visibles pueden tener menos densidad** a propósito para ganar espacio. Ejemplo: interior de la capucha, detrás del cuello.

### Overlaps — prohibidos para bake

Dos triángulos no pueden ocupar la misma zona del espacio UV. Si ocurre, el bake falla (dos partes del modelo pintan la misma zona de textura con info diferente).

Hay una técnica avanzada (**UDIMs** o overlaps simétricos offset) que permite overlaps a propósito. **No la vas a usar aquí.**

### El espacio UV — 0 a 1

El espacio UV va de 0 a 1 en ambos ejes. Todo tu desplegado debe caber dentro de ese cuadrado. Si algo sale de él, en VRChat se repite o se corta.

---

## Herramientas y atajos

### Atajos principales (Edit Mode)

| Atajo | Acción |
|-------|--------|
| `Ctrl+E → Mark Seam` | Marcar selección como costura |
| `Ctrl+E → Clear Seam` | Quitar costura |
| `U → Unwrap` | Desplegar |
| `U → Smart UV Project` | Desplegado automático (no recomendado para entrega final) |
| `A` (dentro del UV Editor) | Seleccionar todo en UV |
| `G / R / S` (en UV Editor) | Mover / Rotar / Escalar islas UV |
| `L` (sobre una isla) | Seleccionar la isla conectada |
| `P` (en UV Editor) | Pin — fijar vértices UV al reempacar |

### Workspace recomendado

Para trabajar UVs, usa el workspace **UV Editing** (pestaña arriba, junto a Layout, Modeling, etc.). Te abre dos viewports: malla 3D a la derecha, UV 2D a la izquierda.

### Addons útiles

- **UV Toolkit** (gratis, se instala desde Get Extensions) — añade herramientas útiles como align, distribute, texel density check
- **Magic UV** — otro toolkit. Opcional

---

## Paso a paso

### Paso 1 — Entrar al workspace UV Editing

1. Click en la pestaña **UV Editing** arriba
2. A la izquierda aparece el UV Editor (vacío por ahora)
3. A la derecha el viewport 3D en Edit Mode automáticamente

### Paso 2 — Marcar costuras

Con Edit Mode y modo Edge (`2`):

1. **Seleccionar los edges donde irán las costuras** — usar `Alt+Click` sobre un edge para seleccionar un loop continuo
2. `Ctrl+E → Mark Seam`
3. Los edges marcados se ven **rojos**

**Costuras típicas en una sudadera:**

- Line por el interior de cada manga (desde axila hasta puño)
- Línea por debajo de cada brazo (desde axila hasta cintura)
- Línea horizontal en la cintura (separar el torso del borde inferior si el borde tiene dobladillo)
- Línea en el cuello (para separar la parte interior de la exterior si el cuello es alto)
- Línea central posterior en la capucha si aplica

**Costuras típicas en pantalones:**

- Línea interior de cada pierna (entrepierna hasta tobillo)
- Línea en la cintura
- Línea en el dobladillo inferior si lo hay

### Paso 3 — Unwrap

1. En el viewport 3D, `A` para seleccionar toda la mesh
2. `U → Unwrap`
3. En el popup:
   - **Angle Based** (default) suele funcionar mejor que Conformal
   - Margin: 0.01 (espacio entre islas)
4. Enter

El UV Editor ahora muestra el desplegado. Si las costuras están bien puestas, ves islas razonables.

### Paso 4 — Inspeccionar el resultado

**Revisar lo siguiente en el UV Editor:**

- ¿Hay islas gigantes que no caben bien?
- ¿Hay estiramiento? (activa **UV Stretch** en el menú del UV Editor — las zonas amarillas/rojas están estiradas)
- ¿Las islas están dentro del cuadrado 0-1?

### Paso 5 — Ajustar manualmente

Si algo no cuadra:

**Islas mal orientadas:**
- Seleccionar la isla con `L`
- Rotar con `R + 90` (o el ángulo que necesites)

**Islas con estiramiento:**
- Añadir más costuras en esa isla
- Re-unwrap

**Islas muy pequeñas o muy grandes:**
- Escalar la isla individual (`L` + `S`) para igualar densidad
- Usar la herramienta "Average Islands Scale" (`Ctrl+A` en UV Editor) para auto-igualar

### Paso 6 — Empaquetar (Pack Islands)

Con todas las islas revisadas:

1. `A` en el UV Editor (seleccionar todo)
2. `UV menu → Pack Islands`
3. En el popup:
   - Margin: 0.005 – 0.01 (separación entre islas)
   - Rotate: ON (permite rotar islas para encajar mejor)

Pack Islands acomoda automáticamente las islas en el espacio 0-1.

### Paso 7 — Validar densidad

1. En el UV Editor, activa **UV Stretch** (menú del editor)
2. Las zonas deben ser verdes (sin estiramiento) o amarillas leves
3. Si hay rojo → esa zona va a pixelar

Con el addon UV Toolkit:

1. Selecciona todas las islas
2. Usa "Texel Density Check" — te da un valor numérico
3. Compara entre piezas de la misma colección — todas deben tener TD similar

**Valor de TD objetivo para ropa VRChat a 2K:** aproximadamente 10–15 pixels/cm

### Paso 8 — Corregir overlaps

1. `UV menu → Select → Select Overlap`
2. Si selecciona algo → hay overlaps. Corrígelos moviendo las islas
3. Si no selecciona nada → OK

### Paso 9 — Comprobar UV con textura de prueba

Para ver si el desplegado es correcto visualmente:

1. En el UV Editor, menú superior de imagen → **New Image**
2. Nombre: "checker", tamaño 1024x1024
3. En Generated Type: **UV Grid**
4. Volver al viewport 3D
5. Cambiar Shading a **Material Preview** (arriba a la derecha, icono de bola pintada)
6. Aplicar un material temporal con la textura checker
7. **Verificar:**
   - Los cuadritos se ven cuadrados en toda la prenda (no estirados)
   - Las letras/números son legibles en todas las zonas
   - No hay cuadros gigantes junto a cuadros diminutos (densidad uniforme)

### Paso 10 — Guardar

`Ctrl+S` — guardar el archivo. Las UVs quedan embebidas en la mesh.

---

## UVs múltiples — 1 o 2 UV maps

Blender permite tener varios UV maps por mesh. Para ropa VRChat:

- **1 UV map es lo estándar.** Usa uno solo siempre que puedas
- **2 UV maps** solo si necesitas una textura de detalle tileable aparte (poco común). Si tu prenda no lo necesita, no compliques

---

## Ejercicio independiente

Despliega las UVs de la **capucha** del módulo anterior:

1. Abre `ejercicio_capucha_retopo_v01.blend`
2. Entra en Edit Mode con la mesh low
3. Identifica dónde irían las costuras menos visibles (probablemente: centro posterior, borde inferior interior)
4. Marca las costuras
5. Unwrap
6. Verifica con UV Stretch que no hay rojo
7. Empaqueta con Pack Islands
8. Aplica checker de prueba y confirma visualmente
9. Guarda como `ejercicio_capucha_uv_v01.blend`

**Tiempo estimado:** 1-2 horas.

---

## Checkpoint

- [ ] Tu mesh low tiene costuras marcadas en zonas no visibles
- [ ] El unwrap está hecho (el UV Editor muestra islas)
- [ ] Todas las islas caben dentro del espacio 0-1
- [ ] No hay overlaps (Select Overlap no selecciona nada)
- [ ] El UV Stretch muestra verde/amarillo mayoritario (no rojo)
- [ ] Pack Islands ejecutado — las islas están acomodadas eficientemente
- [ ] Checker de prueba confirma cuadros uniformes en toda la prenda
- [ ] Archivo guardado

---

## Errores comunes

### "Al hacer Unwrap sale un desastre — islas enormes, estiradas"

Te faltan costuras. El unwrap necesita "cortes" para poder aplanar. Añade más costuras y repite.

### "Hay overlaps después de Pack Islands"

Puede pasar si algunas islas son muy grandes y no caben sin superponerse. Soluciones:
- Reducir el margin
- Escalar las islas más grandes
- Dividir islas grandes añadiendo más costuras

### "El checker se ve cuadrado en unas zonas y muy pequeño en otras"

Densidad desigual. Usa Average Islands Scale (`Ctrl+A` en UV Editor) o ajusta manualmente islas pequeñas escalándolas.

### "Las islas están fuera del cuadrado 0-1"

Selecciona todo y escálalas hasta caber. O vuelve a correr Pack Islands.

### "Tengo un UV estirado en una zona pero no sé cómo arreglarlo"

Posibilidades:
- Añadir una costura adicional en esa zona
- Mover vértices UV manualmente en el UV Editor
- Desseleccionar esa isla, hacer un unwrap local solo de esa isla con más costuras

### "El Pack Islands deja mucho espacio vacío"

Normal si las islas son grandes y pocas. Para ropa no suele ser problema. Si quieres aprovechar más, activa Rotate en el Pack y baja el margin.

---

## Profundización

Las UVs son una de las áreas donde más se nota la experiencia. Tutoriales específicos:

- Buscar "UV unwrapping clothing character" en YouTube
- El canal "Grant Abbitt" tiene una serie básica muy clara de UVs

**Herramientas avanzadas** (no necesarias aquí):

- **RizomUV** (de pago) — el estándar pro para UVs. Muy potente. Curva de aprendizaje
- **UV Packmaster** (addon de Blender, de pago) — empaquetador más inteligente que el nativo

---

**Siguiente:** [05 — Blender: Export a Substance](05_blender_export.md)
