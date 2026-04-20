# Módulo 10 — Substance Painter: Export final

> Generar los sets de texturas listos para Unity. 30 minutos.

---

## Objetivos

Al terminar este módulo sabrás:

- Exportar cada variante como un set de texturas con el formato correcto para lilToon
- Aplicar el naming convention de Finesse para texturas
- Exportar a la resolución adecuada (2K estándar, 4K solo si justificado)
- Organizar los archivos en la estructura correcta del proyecto

---

## Prerequisitos

- [Módulo 09](09_substance_detalles.md) completo
- Las 3 variantes (`.spp`) finalizadas con detalles
- Carpeta `/[proyecto]/texturas/` preparada con subcarpetas para cada variante

---

## Conceptos clave

### Qué mapas exportar para lilToon

lilToon (el shader que usa Finesse en Unity) necesita estos mapas:

| Mapa | Nombre esperado | Descripción |
|------|----------------|-------------|
| **Base Color / Albedo** | `_BaseMap` o `_MainTex` | Color |
| **Normal Map** | `_BumpMap` | Normales (OpenGL) |
| **Metallic** | `_MetallicGlossMap` o `_Metallic` | Metalicidad |
| **Roughness** | (convertido a smoothness) | Rugosidad invertida |

Sobre el canal Roughness vs Smoothness:

- Substance exporta Roughness (0 = espejo, 1 = mate)
- lilToon usa Smoothness (0 = mate, 1 = espejo)
- Se convierte en export: **preset invierte el canal**

### Resolución

- **2K (2048)** — estándar para Finesse. Es lo que exportas por defecto
- **4K (4096)** — solo si la pieza principal necesita más detalle visible (por ejemplo, un estampado grande lleno de texto). Es excepción, no regla
- **Accesorios pequeños** (cordones, detalles) pueden ir a 1K

Regla: **lo mínimo que se vea bien**. 2K es casi siempre la respuesta.

### Naming convention de Finesse

Cada archivo exportado debe seguir este patrón:

```
[pieza]_[variante]_[tipo].[formato]
```

Ejemplos:

- `sudadera_oscura_albedo.png`
- `sudadera_oscura_normal.png`
- `sudadera_oscura_metallic.png`
- `sudadera_clara_albedo.png`
- `sudadera_hue_albedo.png`
- (etcétera)

Consistencia obliga. Unity importa más rápido cuando los nombres son predecibles.

---

## Paso a paso

### Paso 1 — Abrir la primera variante

1. Abre Substance Painter
2. `File → Open → [pieza]_oscura_v0X.spp`
3. Espera a que cargue (puede tardar si hay muchos layers)

### Paso 2 — Export Textures

1. `File → Export textures...` (o `Ctrl+Shift+E`)
2. Se abre la ventana de export

### Paso 3 — Configurar el preset

En la ventana de export:

1. **Output template**: despliega el menú y elige uno
   - Si hay un preset llamado **"Unity Universal Render Pipeline (Metallic Standard)"** o similar → úsalo
   - Si no, crea uno personalizado (paso opcional abajo)
2. **File type**: PNG (preferido) o TGA
3. **Size**: 2048
4. **Padding**: Dilation + default background color (evita bleeding en bordes)

### Paso 3.5 — (Opcional) Crear preset lilToon

Si el preset de Unity genérico no produce los nombres exactos que quieres, crea uno:

1. En la ventana de export, click en **Output templates** (pestaña superior)
2. Click en el botón **+** para crear un template nuevo
3. Nómbralo **"Finesse lilToon"**
4. Añade outputs:
   - **Base Color**: canal RGB = Base Color channel, Alpha = opacidad si aplica
   - **Normal**: canal RGB = Normal OpenGL channel, Alpha = nada
   - **Metallic**: canal R = Metallic, G = Roughness (invertido a Smoothness) — o separar en dos archivos
5. En **File suffix**: define el sufijo que llevará cada archivo:
   - Base: `_albedo`
   - Normal: `_normal`
   - Metallic: `_metallic`
6. Guardar template
7. Usar "Finesse lilToon" como output template en exports futuros

### Paso 4 — Path de export

1. En **Export**, en la parte superior:
2. **Path**: navegar a `/[proyecto]/texturas/textura_oscura/`
3. **File name pattern**: `[mesh_name]_oscura_$textureSet` (si tiene placeholders) o simplemente usar el preset con sufijos automáticos

### Paso 5 — Export

1. Click en **Export**
2. Esperar — tarda 10-30 segundos
3. Al terminar aparece un mensaje de confirmación

Verifica la carpeta: deberías tener los archivos `sudadera_oscura_albedo.png`, `sudadera_oscura_normal.png`, `sudadera_oscura_metallic.png`.

### Paso 6 — Repetir para las otras variantes

Cerrar el archivo actual y:

1. Abrir `[pieza]_clara_v0X.spp`
2. Export textures con path `/[proyecto]/texturas/textura_clara/`
3. Mismo preset, mismo settings
4. Export

Y luego:

1. Abrir `[pieza]_hue_v0X.spp`
2. Export a `/[proyecto]/texturas/textura_color_hue/`
3. Export

### Paso 7 — Verificar los archivos exportados

En cada carpeta de variante debería haber:

- `[pieza]_[variante]_albedo.png`
- `[pieza]_[variante]_normal.png`
- `[pieza]_[variante]_metallic.png`

Total: 3 variantes × 3 mapas = **9 archivos por pieza**.

Abre al menos un Albedo en un visor de imágenes para verificar:

- Se ve la textura desplegada correctamente
- Los colores corresponden a la variante
- No hay bordes negros donde debería haber padding

Abre el Normal:

- Fondo azul-violáceo predominante
- Detalle visible del sculpt

### Paso 8 — Estructura final de archivos

```
[proyecto]/
└── texturas/
    ├── textura_oscura/
    │   ├── sudadera_oscura_albedo.png
    │   ├── sudadera_oscura_normal.png
    │   └── sudadera_oscura_metallic.png
    ├── textura_clara/
    │   ├── sudadera_clara_albedo.png
    │   ├── sudadera_clara_normal.png
    │   └── sudadera_clara_metallic.png
    └── textura_color_hue/
        ├── sudadera_hue_albedo.png
        ├── sudadera_hue_normal.png
        └── sudadera_hue_metallic.png
```

Si tienes más piezas en la colección, cada una tiene su juego de 9 archivos en las mismas carpetas.

---

## Checkpoint

- [ ] Las 3 variantes exportadas (oscura, clara, hue)
- [ ] Cada variante con sus 3 mapas (Albedo, Normal, Metallic)
- [ ] Archivos con naming convention correcto
- [ ] Archivos organizados en `/texturas/textura_[variante]/`
- [ ] Resolución final a 2K (o 4K justificado)
- [ ] Normal map verificado (azul-violáceo dominante, no rojizo/verde)
- [ ] Albedo verificado (sin bordes negros, colores correctos)

---

## Errores comunes

### "El Normal se ve raro en Unity — como si estuviera invertido"

Normal Format es DirectX, no OpenGL. Causas:
- En el proyecto Substance original (al crearlo) no elegiste OpenGL. Solución: `Edit → Project Configuration → Normal Map Format: OpenGL` y re-export
- En Unity el import está marcado como DirectX. Solución: seleccionar el normal en Unity → en el inspector, marcar **Normal Map** type → Flip Green Channel si sigue mal

### "Los archivos no se llaman como esperaba"

Revisa el preset de export. El **File name pattern** y los sufijos de cada output template son los que controlan el nombre final. Ajusta y re-exporta.

### "El export tarda mucho"

Con 2K y prenda con muchos layers, 30 segundos es normal. Si tarda 5+ minutos, probablemente:
- El document está en 4K sin necesidad — baja a 2K
- Hay layers inutilizados acumulados — limpia el `.spp`

### "Los colores exportados no coinciden con lo que veía en Substance"

Causa posible: color space. Sustance muestra con iluminación aplicada. El archivo exportado es el color "crudo" sin luz. Para compararlo:
- Abre el PNG en Photoshop o un visor que no aplique gamma
- Ver en Substance en **F1** (material view) — muestra el color sin luces

### "Quiero cambiar algo después del export"

Vuelve al `.spp`, modifica, re-exporta. Unity detecta el cambio en los archivos y los reimporta automáticamente.

---

## Profundización

- Los presets de export de Substance son potentes. Para producciones grandes con muchas piezas, invertir 30 min en crear un preset bien configurado ahorra horas
- [Documentación oficial de Substance Export](https://substance3d.adobe.com/documentation/spdoc/exporting-textures-172818577.html)
- Alternativa: **Substance Export Nodes** — permite conectar canales y hacer conversiones avanzadas (ej. generar un canal propio combinando varios). Útil para setups custom

**Después de exportar, el pipeline sigue:**

El siguiente paso no es parte de este curso: rigging en Blender. La prenda modelada y texturizada va a Blender para weight painting, luego a Unity para el setup con Modular Avatar, VRCFury, lilToon y los demás componentes. Todo eso está en el pipeline completo:

[.notas/plantillas/PIPELINE_VRC_CLOTHING.md](../.notas/plantillas/PIPELINE_VRC_CLOTHING.md) — fase 3 en adelante.

---

**Siguiente:** [99 — Proyecto Final](99_proyecto_final.md)
