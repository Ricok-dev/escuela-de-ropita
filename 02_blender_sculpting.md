# Módulo 02 — Blender: Sculpting

> El módulo más largo del curso. De 8 a 12 horas. La fase donde nace la prenda.

---

## Objetivos

Al terminar este módulo sabrás:

- Elegir la primitiva correcta como punto de partida según la pieza (esfera, cilindro, plano)
- Usar el 3D sketching como método de bloqueo rápido sobre el avatar base
- Dominar los brushes principales (Draw, Grab, Clay Strips, Draw Sharp, Scrape Fill, Inflate)
- Separar piezas con Mask Extract desde la superficie del avatar
- Añadir detalle progresivo en múltiples pasadas (forma → ajuste → detalle)
- Usar Solidify para dar grosor de tela y Mirror con Clipping para simetría limpia
- Entregar un high poly con silueta cerrada listo para retopología

---

## Prerequisitos

- [Módulo 01](01_blender_setup.md) completo con checkpoint aprobado
- Archivo `setup_finesse_base.blend` guardado y funcional
- Conceptos de **Fundamentos** claros (especialmente high poly vs low poly)

---

## Conceptos clave

### El principio de múltiples pasadas

Nadie hace una pieza de una sola pasada. El flujo es siempre:

1. **1ª pasada — silueta general.** Formas grandes, proporciones. Nada de detalle. Se ve feo y está bien
2. **2ª pasada — ajuste.** Correcciones de volumen, intersecciones, fit sobre el avatar
3. **3ª pasada — detalle.** Pliegues, costuras, cremalleras, bordes definidos

**Buscar perfección en la 1ª pasada es el error más común de principiante.** Hace que la pieza quede "congelada" en un estado malo y cueste el doble corregirla. Acepta que la silueta inicial va a ser tosca.

### Regla "si no se ve, no se hace"

Si una parte del modelo va a estar permanentemente tapada por otra pieza (o por el avatar), **no la modeles con detalle**. Ejemplo: el torso del avatar debajo de la sudadera — no necesitas darle pliegues ni costura, solo silueta.

Esto ahorra horas de trabajo y reduce problemas posteriores de clipping.

### Cada pieza = mesh separada

Durante el sculpting cada pieza es un objeto independiente:

- Sudadera → 1 mesh
- Capucha → 1 mesh separado (aunque visualmente esté pegada)
- Cordones → 1 mesh separado
- Cremallera → 1 mesh separado

**Ventaja:** puedes sculpt cada pieza sin afectar a las demás. Puedes ocultar/mostrar por separado. Puedes aplicar Mirror independiente.

Unir las piezas (`Ctrl+J`) es algo que se hace **al final** si conviene, no al principio.

### La ropa deforma al cuerpo

Error de principiante: sculpt la ropa siguiendo exactamente la silueta del cuerpo desnudo del avatar.

La ropa **tiene su propio volumen**. Una sudadera pone varios milímetros de tela sobre el torso. Un pantalón no sigue la curva exacta del muslo. **Si copias la silueta del cuerpo, la prenda se ve pegada, como pintada.**

Referencia: mira fotos de ropa real puesta, no renders de cuerpo desnudo.

---

## Herramientas y atajos

Todos los brushes ya deberían tener sus atajos asignados del módulo 01. Los resumo por uso:

| Brush | Atajo | Uso principal |
|-------|-------|---------------|
| Grab | `G` | Deformar volumen. Mover masas grandes |
| Draw | `V` | Añadir volumen general, esculpir formas |
| Clay Strips | `2` | Construir forma por capas. Buen workhorse |
| Draw Sharp | `1` | Bordes, costuras, líneas definidas |
| Scrape Fill | `3` | Aplanar superficies. Esencial para hard surface |
| Inflate | `6` / `I` | Inflar zonas, separar piezas del body |
| Pinch | `P` | Juntar vértices. Bordes de pliegues |
| Smooth | `Shift` (mantener) | Suavizar. **Usar con presión mínima** |

Otros atajos clave:

| Atajo | Acción |
|-------|--------|
| `M` (Sculpt) | Activar Mask Brush para pintar máscaras |
| `Ctrl+I` | Invertir máscara |
| `A` (Sculpt) | Opciones de máscara (Clear, Smooth, Invert) |
| `R` | Remesh — mover stylus para ajustar resolución |
| `Ctrl+R` | Aplicar Remesh |
| `Q` | Quick Favorites (Symmetrize, Mask Extract) |
| `Alt+Z` | X-ray mode (esencial en Edit Mode) |
| `F` | Ajustar tamaño del brush |
| `Shift+F` | Ajustar fuerza del brush |

---

## Paso a paso — workflow general

Esta es la secuencia para cualquier pieza. La aplicas una y otra vez en cada elemento de la prenda.

### Paso 1 — Elegir la primitiva correcta

Pregunta antes de añadir geometría: **¿qué forma base se parece más a lo que quiero crear?**

| Pieza | Primitiva recomendada |
|-------|----------------------|
| Sudadera / camiseta / torso | Cilindro (recortado arriba y abajo) o esfera deformada |
| Capucha | Esfera |
| Mangas | Cilindro |
| Pantalones | Cilindro × 2 (una pierna cada uno) o plano extruido |
| Cinturón / cuello | Cilindro recortado |
| Zapato | Cubo o esfera deformada |
| Hombreras | Media esfera |
| Paneles planos, solapas | Plano |
| Cordones | Cilindro fino |

**Usar la primitiva correcta ahorra horas de sculpting.** No intentes hacer un pantalón desde una esfera — elige cilindro.

### Paso 2 — Añadir y posicionar la primitiva

1. `Shift+A → Mesh → [primitiva]`
2. En el popup de abajo a la izquierda, ajustar parámetros iniciales:
   - Cilindro: **16 vértices** (no 32, demasiado denso para empezar)
   - Esfera: vertices default están bien
3. `G` + eje si aplica (`Z`, `X`, `Y`) — mover a la zona del cuerpo
4. `S` — escalar a tamaño aproximado
5. `R` + eje si aplica — rotar para orientar

### Paso 3 — Recortar si aplica (cilindros)

Para piezas como sudaderas o mangas que son cilindros abiertos:

1. `Tab` para entrar en Edit Mode
2. `Alt+Z` para activar X-ray
3. `3` para selección por caras
4. Seleccionar la tapa de arriba + la tapa de abajo + (si aplica) la cara frontal
5. `X → Delete Faces`
6. `Tab` para volver a Object Mode

El cilindro queda como un tubo abierto — silueta de una manga.

### Paso 4 — Añadir Mirror con Clipping

Si la pieza es simétrica (casi todas lo son):

1. `Q → Mirror` (desde Quick Favorites configurado en módulo 01)
2. En el panel del modifier (lado derecho):
   - **Clipping** activo
   - Ajustar ejes (X por defecto, suele estar bien)

Con Clipping, los vértices del centro se sueldan al eje de simetría — no cruzan al otro lado accidentalmente.

### Paso 5 — Remesh inicial para sculpting

1. Entrar en Sculpt Mode (`Ctrl+Tab → Sculpt`)
2. `R` — mover el stylus hasta que el voxel size esté en ~0.02 (detalle fino) o ~0.04 (detalle medio)
3. `Ctrl+R` — aplicar

Ahora la pieza tiene suficiente geometría para empezar a sculpting.

### Paso 6 — Activar simetría en Sculpt

1. Arriba del viewport, en los iconos XYZ, activar la simetría del eje correcto (normalmente X)

Esto duplica cada trazo al lado opuesto del modelo. Fundamental para piezas simétricas.

### Paso 7 — 1ª pasada: silueta general

Con `Grab` (`G`) y `Clay Strips` (`2`) construyes la silueta básica:

- Ajustar el volumen general a la zona del cuerpo
- Darle proporción correcta (mirar desde vista frontal, lateral y 3/4)
- No añadir detalle. Solo silueta

Si necesitas más geometría durante el proceso: vuelve a aplicar `R → Ctrl+R` con más resolución.

### Paso 8 — 2ª pasada: ajuste

Cuando la silueta convence:

- `Grab` para ajustes finos de posición
- `Inflate` (`6` o `I`) para separar la pieza del body (importante para Mask Extract y para que no haya intersección visual)
- `Smooth` (`Shift`) para suavizar transiciones — presión mínima, es muy agresivo

**Revisa constantemente desde las 4 vistas:** frontal, lateral izquierda, lateral derecha, 3/4.

### Paso 9 — 3ª pasada: detalle

Cuando la forma está cerrada:

- `Draw Sharp` (`1`) para costuras, bordes, líneas decorativas
- `Pinch` (`P`) para definir pliegues marcados
- `Scrape Fill` (`3`) para aplanar zonas con paneles rectos (solapas, cinturones)

### Paso 10 — Añadir grosor con Solidify

La ropa tiene grosor. Sin Solidify, el modelo se ve como una hoja de papel:

1. Object Mode
2. `Q → Solidify` (desde Quick Favorites)
3. Ajustar **Thickness**:
   - Ropa fina (camiseta): 0.002 – 0.005
   - Ropa media (sudadera): 0.005 – 0.010
   - Ropa gruesa (chaqueta, abrigo): 0.010 – 0.020

Aplicar el modifier más adelante — por ahora déjalo como modifier para poder ajustar.

---

## Técnicas específicas por tipo de pieza

### Sudadera / camiseta

**Primitiva:** cilindro (16 vertices, recortado arriba + abajo + frente si es con cremallera).

**Flujo:**
1. Cilindro recortado en el torso
2. Mirror con Clipping
3. Sculpt para ajustar al volumen del torso (no seguir la silueta exacta — dar volumen de tela)
4. En 2ª pasada, separar mangas como meshes independientes (`P → Selection` en Edit Mode)
5. Capucha como esfera separada si la prenda es hoodie
6. Solidify al final

**Detalle típico de 3ª pasada:**
- Costuras centrales verticales (Draw Sharp)
- Pliegues en axilas y cintura (Clay Strips suave)
- Cordones de capucha (cilindros finos separados)

### Pantalones

**Primitiva:** cilindro × 2 (una por pierna) o plano extruido.

**Flujo:**
1. Un cilindro para una pierna, recortado arriba y abajo
2. Mirror + Clipping para la otra pierna
3. Sculpt ajustando al muslo y gemelo (con volumen de tela, no pegado al cuerpo)
4. Cintura: ajustar la parte superior para que conecte visualmente (la cintura real suele ser pieza aparte)

**Detalle típico:**
- Bolsillos como paneles planos (Scrape Fill + Draw Sharp)
- Costura lateral de la pierna (Draw Sharp)
- Pliegues en rodilla y entrepierna

### Capucha

**Primitiva:** esfera.

**Flujo:**
1. Esfera posicionada detrás/sobre la cabeza
2. Alt+Z, seleccionar la mitad inferior, borrar — queda media esfera
3. Grab para darle forma de capucha (más ancha detrás, abierta delante)
4. Solidify después

**Detalle:**
- Borde frontal marcado (Draw Sharp)
- Pliegues en la parte superior si queda caída

### Zapatos

**Primitiva:** cubo (empezar simple) o esfera deformada.

**Flujo:**
1. Cubo escalado para cubrir el pie
2. Remesh para ganar geometría
3. Sculpt agresivo con Clay Strips para dar forma de zapato
4. Separar la suela como mesh independiente (Scrape Fill para aplanar la base)

### Accesorios (cinturones, mochilas, correas)

Varía según pieza. Regla general: **elegir la primitiva más simple que se parezca** y deformar. No complicarlo.

---

## Técnica clave — Mask Extract para crear piezas desde el body

Útil cuando quieres que una pieza siga exactamente la forma del avatar (por ejemplo una camiseta ajustada):

1. Seleccionar el avatar base en Sculpt Mode
2. `M` — activar mask brush
3. Pintar la zona que quieres convertir en prenda (ej. todo el torso)
4. `Q → Mask Extract`
5. En el diálogo: **desactivar Extract as Solid** — solo quieres el plano, no sólido con grosor
6. Click en Extract

Se genera una mesh nueva con la forma exacta de lo que pintaste.

7. Con la nueva mesh seleccionada, Sculpt Mode → `I` (Inflate) → separarla ligeramente del body
8. Suavizar bordes con Smooth

**Esta técnica es el atajo de oro para ropa ajustada.** No intentes sculpt esa silueta desde una esfera — es mucho más lento.

---

## Técnica clave — Separar mangas/capuchas con Mask Slice

Similar a Mask Extract pero sirve para dividir una mesh existente:

1. Sculpt Mode sobre la mesh a dividir
2. `Ctrl+Shift+LMB` drag — pintar máscara rectangular (o con brush `M` a mano) sobre la zona
3. `Mask menu → Mask Slice to New Object`

La zona seleccionada se convierte en un objeto nuevo, separado. El resto queda intacto.

Útil para separar capucha de sudadera, mangas del cuerpo, o cualquier división que quieras hacer después del sculpt.

---

## Ejercicio independiente

Crea desde cero una **capucha** sobre el avatar base:

1. Importa `setup_finesse_base.blend`
2. Añade una esfera detrás de la cabeza del avatar
3. Borra la mitad inferior en Edit Mode
4. Añade Mirror con Clipping
5. Entra en Sculpt Mode y aplica simetría X
6. **1ª pasada:** Grab + Clay Strips para darle forma de capucha (cubre la cabeza, abierta al frente, caída detrás)
7. **2ª pasada:** ajusta para que no toque exactamente el cráneo (un par de cm de separación)
8. **3ª pasada:** Draw Sharp para marcar el borde frontal + pliegues suaves
9. Añade Solidify (thickness 0.008)
10. Guarda como `ejercicio_capucha_v01.blend`

**Tiempo estimado:** 2–3 horas.

Si te sale una capucha reconocible como tal, con separación del cráneo y borde frontal definido, has entendido el flujo.

---

## Checkpoint

Para considerar el módulo aprobado:

- [ ] Has creado al menos una pieza desde cero usando el flujo de 3 pasadas
- [ ] Entiendes cuándo usar cada primitiva inicial
- [ ] Usas Mirror con Clipping por defecto en piezas simétricas
- [ ] Sabes aplicar Remesh progresivamente durante el sculpt
- [ ] Usas los brushes principales con sus atajos sin mirar
- [ ] Has probado Mask Extract al menos una vez
- [ ] Has probado separar una mesh con `P → Selection` o Mask Slice
- [ ] Ejercicio de la capucha completado
- [ ] Tu mesh final tiene Solidify y silueta cerrada (no hay agujeros visibles)

Para el **proyecto final** vas a necesitar todo esto a la vez. Si alguna técnica no te sale fluida, repite el ejercicio antes de avanzar.

---

## Errores comunes

### "Mi pieza se ve plana, como una hoja de papel"

Te falta **Solidify**. Añádelo. Si ya lo tienes, sube el Thickness.

### "La silueta es rara, no se parece a ropa"

Probablemente estás siguiendo la silueta del cuerpo desnudo. La ropa tiene su propio volumen. Mira referencias de ropa real puesta.

### "El brush no reacciona / no pinta nada"

Tres causas:

1. Estás pintando en el lado del mirror (espejo). Orbita al otro lado
2. No tienes suficiente geometría. Aplica Remesh (`R → Ctrl+R`)
3. La simetría está mal configurada y estás pintando en un eje invisible

### "Se ve un `escalón` o `cresta` donde se juntan las dos mitades del mirror"

Te falta **Clipping** en el Mirror modifier. Actívalo.

### "Remesh pierde el detalle que ya había hecho"

Normal. Remesh reconstruye la malla. Por eso se hace temprano (antes de detalle fino) y con cuidado después. Si necesitas más geometría después del detalle: usa **Dyntopo** o subdivide localmente con `Ctrl+R` en Edit Mode.

### "Smooth destruye mi forma"

El Smooth de Blender es muy agresivo. Tócalo con presión mínima — casi sin apoyar el stylus. O baja la fuerza del brush con `Shift+F`.

### "Draw Sharp hace surcos hacia dentro en vez de hacia fuera"

No invertiste el brush a aditivo. Revisa el módulo 01, paso 7.

### "Mi pieza intersecta con el body del avatar en varios puntos"

Usa **Inflate** (`6`) con el brush pequeño para separar la pieza del body. Hazlo suave y progresivo.

---

## Profundización

El diccionario tiene las técnicas avanzadas por tipo de pieza explicadas con más detalle:

- [.notas/DICCIONARIO_3D.md](../.notas/DICCIONARIO_3D.md):
  - **Blender — Workflow para formas orgánicas (pelo, tela, pliegues)**
  - **Blender — Piezas separadas encima del cuerpo base (ropa/armadura)**
  - **Blender — Mask Extract y técnicas de retopo ligero**
  - **Blender — Panels, shields y técnicas de Edit Mode avanzado**
  - **Blender — Shoulder pads, faldas y técnicas de piezas curvas**
  - **Blender — Piezas de ropa/armor: técnicas avanzadas**

Recomiendo leer al menos las dos primeras secciones antes del proyecto final.

**Cursos complementarios:** si quieres profundizar en sculpting general (no específico de ropa VRChat), hay un curso de Blender 4.4+ que cubre sculpting de personaje completo. Los videos 06 al 17 están directamente alineados con lo que haces aquí.

---

**Siguiente:** [03 — Blender: Retopología](03_blender_retopologia.md)
