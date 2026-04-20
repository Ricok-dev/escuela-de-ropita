# Módulo 08 — Substance Painter: Variantes de color

> Las 3 variantes estándar de Finesse: oscura, clara y hue dinámico. 1 a 2 horas.

---

## Objetivos

Al terminar este módulo sabrás:

- Duplicar un proyecto Substance para crear la variante opuesta (oscura → clara)
- Ajustar colores manteniendo el mismo detalle y acabado entre variantes
- Preparar la textura base de la variante hue dinámico para que funcione con lilToon en Unity
- Mantener consistencia visual entre las tres variantes de la prenda

---

## Prerequisitos

- [Módulo 07](07_substance_materials.md) completo
- Una variante completamente texturizada (oscura **o** clara, la que hayas elegido)
- Proyecto `.spp` bien organizado por folders

---

## Conceptos clave

### Las 3 variantes de Finesse — por qué son así

Toda colección Finesse se distribuye con **3 variantes de color fijas**:

| Variante | Cómo se produce | Qué entrega |
|----------|-----------------|-------------|
| **Oscura** | Texturizada en Substance | Set de texturas propio |
| **Clara** | Texturizada en Substance | Set de texturas propio |
| **Hue dinámico** | Textura base en Substance + hue shift de lilToon en Unity | Set de texturas + configuración lilToon |

**Lógica:**
- Oscura y clara son los dos extremos tonales que cubren el 70% de casos de uso
- Hue dinámico permite al comprador elegir cualquier color con un slider en VRChat
- Resultado: 3 opciones que cubren "casi todo" con el mínimo esfuerzo de producción

### Por qué hue shift en lugar de más texturas

Cada variante extra = más trabajo en Substance + más peso de descarga para el comprador + más mantenimiento si hay actualización.

Con lilToon, el usuario tiene un slider que rota el hue. Una sola textura base → infinitos colores en tiempo real. **Ahorra horas de producción y da más flexibilidad.**

### Qué textura usar como base del hue shift

La variante base del hue debe ser un color que responda bien al hue shift. La regla:

- **Colores saturados con hue medio funcionan mejor.** Verdes, azules, rojos puros
- **Colores pastel o desaturados** no dan buen resultado al hue shift (se ven lavados)
- **Negros y blancos** son inmunes al hue shift (no rotan)

Recomendación de Finesse: usar un **azul saturado medio** o un **verde tech** como base del hue. Ambos rotan bien por el espectro completo.

---

## Paso a paso

### Paso 1 — Cerrar el archivo actual y duplicar

Antes de empezar: guarda la variante actual.

1. `Ctrl+S` en el proyecto actual
2. **Cerrar Substance**

En el explorador de archivos:

1. Ve a la carpeta `/[proyecto]/substance/`
2. Copia `[pieza]_v02.spp` (o la versión que tengas)
3. Pégalo en la misma carpeta
4. Renómbralo a `[pieza]_clara_v01.spp` (o `_oscura_v01` dependiendo de cuál tengas y cuál quieras generar)

### Paso 2 — Abrir la copia y ajustar el Easy Diffuse

1. Abre el archivo renombrado
2. Verás el mismo texturizado que la variante original
3. **Localiza el Easy Diffuse base** (el primer Fill Layer con el color plano)
4. Cambia su color:
   - De oscura a clara: de #1a1a1a → #e8e8e8 (aproximadamente)
   - De clara a oscura: de #e8e8e8 → #1a1a1a
5. El resto de layers y generators siguen funcionando igual

### Paso 3 — Ajustar contrastes si aplica

Cambiar solo el Easy Diffuse a veces no basta. Revisa:

- **¿Los sucios/desgastes tienen suficiente contraste?** En la variante clara, los sucios se ven más porque destacan sobre fondo claro. Puede que haya que bajarlos
- **¿Los detalles metálicos se siguen viendo?** Un metal oscuro sobre fondo oscuro se confunde. Ajusta tono
- **¿El Smart Material de tela se ve saturado de más?** Bájale saturación si el color del Easy Diffuse cambió mucho

Iterar 10-20 minutos hasta que la variante nueva se vea tan cohesionada como la original.

### Paso 4 — Exportar inmediatamente (opcional)

Si tu workflow es "acabar una variante y exportar antes de la siguiente", hazlo ahora y vuelve en el módulo 10.

Si prefieres exportar todas al final: guarda `[pieza]_clara_v01.spp` y cierra.

### Paso 5 — Crear la tercera variante: hue base

1. Duplica de nuevo el archivo original (el oscuro o el claro, uno de los dos)
2. Renombra a `[pieza]_hue_v01.spp`
3. Abre

Ahora ajusta el Easy Diffuse a un color que responda bien al hue shift:

4. Cambia el color del Easy Diffuse a un azul saturado medio (ej. #2060a0) o verde tech (#20a060) — lo que prefieras como base
5. Revisa que los generators y detalles siguen funcionando

**Importante:** esta textura base no es el color final que verá el comprador. Es el input para el hue shift de lilToon. Lo que importa es que al rotar el hue del shader en Unity, se pueda generar cualquier color.

### Paso 6 — Ajustar el hue para que sea "neutro" al shift

Un truco: si el hue base es demasiado saturado, el hue shift a algunos colores queda raro. Baja ligeramente la saturación del Easy Diffuse para que tenga "margen de maniobra" al rotar.

Recomendación: saturation alrededor de 60-70%, no 100%.

### Paso 7 — Comparar las 3 variantes lado a lado

Abre las 3 `.spp` en ventanas separadas (o en pestañas de Substance).

Compara:

- **Estilo coherente:** parece el mismo objeto en 3 colores, no 3 objetos distintos
- **Detalle consistente:** sucios, desgastes y generators dan resultado equivalente en las 3
- **Material legible:** en cada variante, puedes identificar el material (tela, metal) claramente

Si alguna variante se ve "floja" o "rara" respecto a las otras, vuelve a ajustar.

### Paso 8 — Guardar las 3

- `[pieza]_oscura_v01.spp`
- `[pieza]_clara_v01.spp`
- `[pieza]_hue_v01.spp`

Los tres en `/[proyecto]/substance/`.

---

## Ejercicio independiente

De la capucha texturizada en el módulo 07:

1. Si tenías la versión oscura, genera la clara. Si tenías la clara, genera la oscura
2. Genera la variante hue base (con un color saturado como azul tech)
3. Compara las 3 y ajusta hasta que se vean cohesionadas
4. Guarda los 3 archivos con nombres correctos

**Tiempo estimado:** 45 min – 1 h 30 min.

---

## Checkpoint

- [ ] Archivo `.spp` de la variante oscura guardado
- [ ] Archivo `.spp` de la variante clara guardado
- [ ] Archivo `.spp` de la variante hue guardado
- [ ] Las 3 variantes se ven cohesionadas (mismo estilo, no parecen 3 diseños distintos)
- [ ] La variante hue usa un color saturado medio (no blanco/negro, no pastel)
- [ ] Los detalles (sucio, desgaste, materiales) son legibles en las 3 variantes

---

## Errores comunes

### "La variante clara se ve 'lavada' o sin detalle"

Los sucios/desgastes no destacan sobre fondo claro. Soluciones:
- Subir la opacidad/fuerza de los generators en la variante clara
- Cambiar el color del layer de sucio a algo más oscuro
- Añadir un AO-based dirt extra para recuperar profundidad

### "La variante oscura se ve plana, sin detalle"

Pasa lo contrario: sobre fondo oscuro los detalles oscuros se pierden. Soluciones:
- Subir el brillo de los highlights/wear
- Añadir edge wear más pronunciado
- El metal y los bordes claros deben destacar más

### "El hue shift en Unity no rota bien"

El color base es muy desaturado o es blanco/negro. Vuelve a Substance y re-texturiza con un color saturado medio (no menos del 60% saturación).

### "Las 3 variantes se ven como 3 modelos completamente distintos"

Cambiaste más cosas aparte del Easy Diffuse. Revisa:
- Solo el color base debe cambiar entre variantes
- Los Smart Materials, generators y layers de detalle deben ser idénticos
- Cualquier ajuste que hiciste en un archivo tiene que aplicarse a los otros 2

### "Tengo que hacer el mismo cambio en las 3 variantes"

Sí, es el coste de este workflow. Si te encuentras con muchos ajustes post-variantes, considera:

1. Volver al proyecto original
2. Hacer el cambio ahí
3. Re-duplicar y regenerar las 3 variantes

Es más rápido que editar 3 archivos en paralelo.

---

## Profundización

- Documentación de lilToon sobre hue shift: buscar "lilToon color adjustment" en la doc oficial
- Ver ejemplos de productos Finesse existentes (colección 1.0) — cómo se ven las 3 variantes en VRChat

Finesse ha iterado mucho en este workflow. Los colores base del Easy Diffuse ya están definidos en la colección 1.0. Puedes consultarlos y reutilizarlos:

- Dark: ~#1a1a1a
- Light: ~#e8e8e8
- Hue base: ~#2060a0 (blue tech) o variación

---

**Siguiente:** [09 — Substance Painter: Detalles finales](09_substance_detalles.md)
