# Proyecto Final — Sudadera completa

> El examen del curso. Aplicar todo lo aprendido en una pieza real y completa, desde cero hasta las texturas exportadas. 20 a 30 horas.

---

## Objetivo

Producir una **sudadera con capucha** completa para el avatar base de tu elección (Minase o Shinra), lista para pasar al pipeline de rigging y Unity.

El resultado final debe estar al nivel de calidad de un producto Finesse real. No un ejercicio — un producto.

---

## Qué entregas

Al finalizar el proyecto, debes tener:

### Archivos Blender
- `sudadera.blend` — archivo maestro con high poly, low poly, UVs y referencias

### Archivos FBX
- `sudadera_low.fbx`
- `sudadera_high.fbx`

### Archivos Substance
- `sudadera_oscura_v0X.spp`
- `sudadera_clara_v0X.spp`
- `sudadera_hue_v0X.spp`

### Texturas exportadas
Total: 9 archivos PNG — 3 variantes × 3 mapas (albedo, normal, metallic), a 2K:

- `/texturas/textura_oscura/sudadera_oscura_{albedo,normal,metallic}.png`
- `/texturas/textura_clara/sudadera_clara_{albedo,normal,metallic}.png`
- `/texturas/textura_color_hue/sudadera_hue_{albedo,normal,metallic}.png`

### Estructura del proyecto

```
proyecto_final_sudadera/
├── blender/
│   └── sudadera.blend
├── fbx/
│   ├── base/
│   │   └── minase_base.fbx  (o shinra_base.fbx)
│   └── produccion/
│       ├── sudadera_low.fbx
│       └── sudadera_high.fbx
├── substance/
│   ├── sudadera_oscura_v01.spp
│   ├── sudadera_clara_v01.spp
│   └── sudadera_hue_v01.spp
├── texturas/
│   ├── textura_oscura/
│   ├── textura_clara/
│   └── textura_color_hue/
└── referencias/
    └── moodboard/
```

---

## Especificaciones técnicas

### Piezas mínimas de la sudadera

- **Cuerpo principal** (torso + mangas + capucha)
- **Cordones** (cordones colgantes de la capucha)
- **Detalle decorativo** (al menos uno: cremallera central, bolsillo canguro, logo en relieve, puño elástico)

### Presupuesto de tris

- **Objetivo total:** 4,000 – 5,000 tris para la sudadera completa
- **Máximo absoluto:** 5,000 tris

Si te pasas, tienes que optimizar. Es parte del ejercicio.

### Material slots

- **Máximo 2 slots** (típicamente: tela + metal de cremallera/herrajes)

### Variantes de color

- **Oscura** — tono dominante <30% brillo
- **Clara** — tono dominante >70% brillo
- **Hue** — base saturada media, color libre al rotar hue en lilToon

### Detalles finales obligatorios

La sudadera debe incluir al menos:

- [ ] Logo de Finesse en alguna zona visible
- [ ] Al menos una costura decorativa (bordes de capucha, cremallera, bolsillo)
- [ ] Desgaste localizado mínimo (ej. codos o bordillo de capucha)

---

## Fases del proyecto (siguiendo el curso)

El proyecto sigue exactamente los módulos del curso. Los tiempos son orientativos.

### Fase 1 — Preparación (1-2 h)

- Seleccionar avatar base (Minase o Shinra)
- Crear estructura de carpetas del proyecto
- Duplicar `setup_finesse_base.blend` como base
- Crear moodboard mínimo con 5-10 referencias reales de sudaderas (buscar en Pinterest, Grailed, etc.)
- Decidir estilo: streetwear, techwear, minimal, athleisure…
- Mantenerlo dentro del tono de voz Finesse: minimal-futurista, premium, sofisticado

### Fase 2 — Blender: Sculpting (8-12 h)

Aplicar el **Módulo 02**:

1. Primitiva inicial para el cuerpo (cilindro recortado)
2. 1ª pasada — silueta general
3. Separar capucha como mesh independiente
4. Añadir cordones como cilindros finos
5. Modelar detalle: cremallera, costuras, puños
6. 2ª pasada — ajuste y refinamiento
7. 3ª pasada — detalles finales de sculpt
8. Solidify aplicado donde corresponde

### Fase 3 — Blender: Retopología (4-6 h)

Aplicar el **Módulo 03**:

1. Malla nueva con Shrinkwrap
2. Retopo manual respetando el presupuesto
3. Edge loops en hombros, codos y capucha
4. Eliminar geometría oculta
5. Verificar normales y limpieza

### Fase 4 — Blender: UVs (2-3 h)

Aplicar el **Módulo 04**:

1. Marcar costuras en zonas invisibles
2. Unwrap
3. Ajustar y empaquetar
4. Verificar con checker

### Fase 5 — Blender: Export (30 min)

Aplicar el **Módulo 05**:

1. Nombres con sufijos `_low` y `_high`
2. Export FBX de ambos

### Fase 6 — Substance: Bake (1 h)

Aplicar el **Módulo 06**:

1. Proyecto nuevo con low
2. Bake con high + Match by Mesh Name
3. Verificar mapas limpios

### Fase 7 — Substance: Materials (3-4 h)

Aplicar el **Módulo 07**:

1. Easy Diffuse base
2. Smart Material principal (tela — cotton, jersey, o french terry)
3. Smart Material secundario (metal para cremallera)
4. Generators: Dirt + Edge Wear mínimo
5. Organizar layers en folders

Empezar por la variante **oscura** (más fácil para ver contrastes).

### Fase 8 — Substance: Variantes (1-2 h)

Aplicar el **Módulo 08**:

1. Duplicar proyecto → variante clara
2. Duplicar proyecto → variante hue (color saturado medio)
3. Ajustar contrastes en cada variante

### Fase 9 — Substance: Detalles finales (2-3 h)

Aplicar el **Módulo 09**:

1. Logo Finesse en pecho o manga
2. Costuras decorativas visibles en cremallera, capucha y bolsillo
3. Desgaste localizado en codos o bordes
4. Todo en carpeta "Details" copiada a las 3 variantes

### Fase 10 — Substance: Export (30 min)

Aplicar el **Módulo 10**:

1. Exportar 3 variantes con preset correcto
2. Verificar naming y ubicación

---

## Rúbrica de evaluación

El proyecto se evalúa contra estos criterios. Cada uno vale un tercio del total.

### Técnica (33%)

- [ ] **Presupuesto de tris respetado** — dentro de 4,000-5,000 tris
- [ ] **Material slots máximo 2**
- [ ] **Normales correctas** (sin caras rojas en Face Orientation)
- [ ] **UVs sin overlaps**, densidad razonablemente uniforme
- [ ] **Bake limpio** sin artefactos visibles en los mapas
- [ ] **Normal map formato OpenGL**
- [ ] **Archivos organizados** con naming correcto

### Acabado (33%)

- [ ] **Silueta reconocible** — se ve como una sudadera desde cualquier ángulo
- [ ] **Volumen de tela, no pegada al cuerpo**
- [ ] **3 variantes cohesionadas** — parecen el mismo producto en 3 colores
- [ ] **Detalles visibles pero no invasivos** (logo, costuras, desgaste)
- [ ] **Materiales legibles** — se distingue tela de metal, zona nueva de zona gastada
- [ ] **Estética alineada con Finesse** — minimal-futurista, no fast-fashion genérico

### Profesionalidad (33%)

- [ ] **Archivos entregados completos** (Blender + FBX + SPP + texturas)
- [ ] **Estructura de carpetas correcta** y consistente
- [ ] **Versionado en los archivos clave** (`_v01`, `_v02`)
- [ ] **Moodboard presente** en referencias
- [ ] **Tiempo de producción razonable** (no más de 35 horas totales — si tardaste más, hay ineficiencias que revisar)

### Umbrales

- **Aprobado:** 70% de los items ✓
- **Nivel Finesse:** 90% de los items ✓
- **Nivel publishable:** 100% + validación de criterio subjetivo de marca

---

## Siguientes pasos — qué hacer con lo que produjiste

Al acabar el proyecto final **no tienes un producto vendible todavía**. Tienes las texturas y el modelo. Falta:

1. **Rigging** — Weight painting con Data Transfer o Surface Deform
2. **Adaptación a otros avatares** — como mínimo la otra base principal (Shinra si hiciste sobre Minase, o viceversa)
3. **Setup en Unity** — Modular Avatar, VRCFury, lilToon configurado, PhysBones en cordones
4. **QA en VRChat** — subir a mundo privado, revisar clipping, probar PhysBones
5. **Export final** — `.unitypackage` por avatar
6. **Marketing** — fotos con full body tracking en VRChat
7. **Publicación en Booth**

Todo esto está en el pipeline maestro:

[.notas/plantillas/PIPELINE_VRC_CLOTHING.md](../.notas/plantillas/PIPELINE_VRC_CLOTHING.md) — fase 3 en adelante.

El pipeline es más workflow que técnica. Si has completado el curso, ya tienes el 60% del trabajo de un producto Finesse hecho. El otro 40% (rigging + Unity + marketing + Booth) se aprende siguiendo la checklist del pipeline.

---

## Feedback y siguiente iteración

Cuando termines el proyecto final:

1. **Publica el resultado para feedback** (enseñar al profesor, comunidad, etc.)
2. **Identifica 3 cosas que harías diferente** si empezaras de cero
3. **Aplícalas en la siguiente prenda** — no intentes arreglar esta

La mejora viene del volumen de trabajo, no de perfeccionar una pieza hasta el infinito. **Mejor 10 prendas aprendiendo que 1 prenda perfecta.**

---

## Cierre del curso

Si has llegado hasta aquí y tienes el proyecto final completo: **tienes el skill técnico para producir ropa de nivel Finesse.**

Lo que falta ahora no se aprende leyendo — se aprende haciendo. Producir. Publicar. Recibir feedback. Iterar.

Bienvenido al pipeline real.

---

**Volver al:** [README del curso](README.md)
**Ir al pipeline de producción:** [PIPELINE_VRC_CLOTHING.md](../.notas/plantillas/PIPELINE_VRC_CLOTHING.md)
