# Módulo 00 — Fundamentos

> Teoría mínima antes de tocar un programa. 30 minutos de lectura que te ahorran semanas de confusión.

---

## Objetivos

Al terminar este módulo sabrás:

- Por qué VRChat impone límites técnicos a la ropa y cuáles son exactamente
- Qué es un "performance rank" y por qué todo lo que hagas debe respetarlo
- La diferencia entre high poly y low poly, y por qué necesitas ambos
- Qué son las UVs y por qué mal hechas arruinan la textura
- Qué mapas de textura existen y qué hace cada uno
- Por qué Finesse usa lilToon y no otros shaders
- Qué avatares base vas a respetar y por qué

---

## Prerequisitos

- Haber usado VRChat al menos como usuario
- Saber lo que es un avatar y haber subido uno en Unity (aunque no entiendas todo)

Si nunca has entrado a VRChat, hazlo antes de seguir. Una hora en el juego explica más contexto que diez páginas de documentación.

---

## 1. El contexto: VRChat y Booth

**VRChat** es una plataforma social VR donde los usuarios usan avatares personalizados. Cada usuario puede llevar su propio avatar, con su propia ropa.

**Booth** es el marketplace japonés donde se distribuye la mayoría de contenido 3D para VRChat — avatares, ropa, accesorios, mundos. Finesse publica ahí.

**Por qué importa para ti:** estás haciendo un producto que otros usuarios compran, descargan y se ponen sobre su avatar. No es un modelo de portfolio ni un render cinematográfico. **Tiene que funcionar en tiempo real, en movimiento, con otros 40 avatares alrededor en el mismo mundo.**

Eso cambia todo. Todas las decisiones técnicas del curso salen de esta restricción.

---

## 2. Performance Rank — la restricción madre

VRChat puntúa cada avatar según su coste de rendimiento. La puntuación va de **Excellent** (mejor) a **Very Poor** (peor).

| Rank | Triángulos totales del avatar |
|------|-------------------------------|
| Excellent | < 32,000 |
| Good | < 70,000 |
| Medium | < 70,000+ |
| Poor / Very Poor | sin límite superior definido |

**Por qué importa:** muchos usuarios de VRChat tienen configurado "ocultar avatares Poor" automáticamente. Si tu ropa empuja al avatar por debajo de Good, el comprador pierde visibilidad ante otros usuarios. **Nadie compra ropa que los demás no ven.**

### Objetivo de Finesse

Que la ropa completa **no baje al avatar por debajo de Good**.

Como un avatar base suele estar entre 30k y 50k tris, el presupuesto para la ropa completa es aproximadamente **20k tris máximo**. Distribuido entre las piezas típicas:

| Pieza | Triángulos objetivo |
|-------|---------------------|
| Sudadera / torso | 3,000 – 5,000 |
| Pantalones | 3,000 – 5,000 |
| Zapatos | 3,000 – 5,000 |
| Cabeza / gorro | 2,000 – 3,000 |
| Accesorio | 1,000 – 2,000 |

Cada pieza que hagas vas a medirla constantemente contra este presupuesto. Si te pasas, se recorta — no es negociable.

---

## 3. High Poly vs Low Poly

Este es el concepto que más cuesta al principio. Vas a trabajar con **dos versiones del mismo modelo**.

### High Poly

- Modelo de altísima densidad de polígonos
- Puede tener millones de triángulos
- Se usa para **esculpir detalle fino** (pliegues, costuras, arrugas)
- **No se entrega a VRChat** — se queda en Blender como fuente de detalle

### Low Poly

- Modelo optimizado para uso real
- Dentro del presupuesto de tris (3k–5k por pieza)
- Se entrega a VRChat y es el que el jugador ve
- **Recibe el detalle del high poly mediante mapas de textura** — no mediante geometría

### Retopología

Es el proceso de construir el low poly a partir del high poly. Puede hacerse manual (vértice a vértice sobre la superficie del high poly) o semiautomática. La retopo manual es la que da los mejores resultados.

### Bake

Una vez tienes high y low poly, "horneas" (bake) el detalle del high sobre el low en forma de mapas de textura. Resultado: el low poly se ve casi tan detallado como el high sin el coste de polígonos.

**Regla de oro:** nunca trabajes el high poly sin pensar en cómo vas a hacer su low poly. Un high poly con detalle imposible de retopar es un high poly mal hecho.

---

## 4. UVs — desplegar la superficie

Un modelo 3D es una superficie tridimensional. Una textura es una imagen plana 2D. **Las UVs son el mapa que indica qué parte de la imagen 2D va sobre cada triángulo del modelo 3D.**

Imagínalo como pelar una naranja intentando dejar la cáscara plana. Los cortes que haces (las "costuras") determinan cómo queda el desplegado.

### Reglas básicas

- **Costuras en zonas no visibles** — por dentro de la manga, axila, interior de la pierna. Nunca en el centro del pecho
- **Empaquetado eficiente** — aprovechar el espacio del cuadrado UV. No dejar huecos grandes
- **Mismo espacio = mismo tamaño de textura** — si una pieza ocupa mucho UV, su textura se ve más nítida
- **Sin overlaps** — dos triángulos no pueden ocupar el mismo lugar en el UV (salvo técnicas avanzadas que no vas a usar aquí)

Malas UVs = textura estirada, bordes visibles, pixelado desigual. Un modelo con mala UV es irrecuperable sin rehacerlas.

---

## 5. Mapas de textura

Cada pieza lleva varios mapas que juntos forman su aspecto visual. Los que te importan:

| Mapa | Qué hace |
|------|----------|
| **Albedo / Diffuse** | Color base de la superficie (lo que "ves") |
| **Normal Map** | Simula detalle 3D sin geometría extra (pliegues, costuras) |
| **Roughness** | Qué tan mate o brillante es (0 = espejo, 1 = mate total) |
| **Metallic** | Si el material es metálico (0 o 1 generalmente) |
| **AO (Ambient Occlusion)** | Sombras de contacto, da profundidad |

Los **mapas de bake** (Normal, AO, Curvature, Position, Thickness) se generan en Substance a partir del high y low poly. Son insumos internos del programa — no se exportan tal cual.

Los **mapas finales** (Albedo, Normal, Roughness, Metallic) son los que exportas al final del proceso y cargas en Unity.

---

## 6. Resolución de textura

- **2K (2048×2048)** — estándar para ropa VRChat. Es lo que vas a usar por defecto
- **4K (4096×4096)** — solo para la pieza principal de la colección si necesita más detalle visible
- **1K (1024×1024)** — accesorios pequeños donde no se aprecia diferencia

Cada vez que doblas la resolución, multiplicas por 4 el peso en VRAM del comprador. No abuses.

---

## 7. lilToon — el shader de Finesse

Un **shader** es el programa que decide cómo se dibuja cada píxel del modelo en pantalla, usando los mapas de textura como input.

**lilToon** es el shader estándar en Booth para ropa VRChat. Gratis, bien mantenido, estética anime/toon controlada.

### Por qué lilToon y no otro

- **Estándar de industria en Booth** — cualquier comprador ya lo tiene instalado
- **Hue shift integrado** — permite cambiar el color con un slider en tiempo real, sin textura extra. Esto es lo que usa Finesse para la tercera variante de color (la "hue dinámica")
- **Buen rendimiento** — optimizado para VRChat
- **Compatible con los efectos de la escena** — luz, sombras, reflejos, todo funciona como esperas

### Las 3 variantes de color de Finesse

Toda prenda Finesse se entrega en tres variantes:

1. **Oscura** — textura dedicada (export desde Substance)
2. **Clara** — textura dedicada (export desde Substance)
3. **Hue dinámica** — una textura base + hue shift de lilToon. El usuario la ajusta al color que quiera desde un slider en VRChat

Esto ahorra tiempo (solo texturas para 2 de las 3 variantes) y da flexibilidad al comprador.

---

## 8. Avatares base de Finesse

Finesse produce ropa compatible con ~15 avatares base por colección. De esos, dos son los principales y los que usarás durante el curso:

| Avatar | Género visual | Uso |
|--------|---------------|-----|
| **Minase** | Masculino | Base principal para piezas masculinas |
| **Shinra** | Femenino | Base principal para piezas femeninas |

Toda prenda se modela primero sobre uno de estos dos. La adaptación a los otros ~13 avatares es otra fase (fuera del alcance del curso).

**Por qué respetar el avatar base:** si modelas una prenda con proporciones inventadas, no va a encajar en nada. El avatar base es la referencia de proporciones y el punto de partida siempre.

---

## 9. Tipos de prenda de Finesse

Una colección completa suele tener estas 5 piezas:

| Pieza | Rango típico |
|-------|--------------|
| Cabeza / gorro / capucha | Accesorio del head |
| Torso / sudadera / chaqueta | Pieza principal (la más visible) |
| Pantalones | Second pieza en visibilidad |
| Zapatos | Acabado |
| Accesorio extra | Cinturón, mochila, joyería |

No toda colección tiene las 5 — algunas tienen 3 o 4. Pero el marco mental es este.

Durante el curso vas a hacer **una sudadera completa** (la pieza principal) como proyecto final. Es la pieza más educativa: combina volumen orgánico (tela), hard surface (cremalleras, cordones) y detalle fino (costuras, logos).

---

## 10. Restricciones de Finesse que vas a respetar siempre

Estas reglas no se discuten durante el curso. Salen del estándar de calidad de la marca:

- **3,000 – 5,000 tris por pieza** (máximo 5k)
- **1–2 material slots por pieza** (más slots = más draw calls = peor rendimiento)
- **3 variantes de color siempre** (oscura, clara, hue dinámico)
- **Smart Materials + Easy Diffuse** como base en Substance
- **lilToon como shader final**
- **Costuras de UV en zonas no visibles**
- **Retopología limpia y manual** (no Quadriflow automático en la entrega final)

---

## Checkpoint del módulo

Antes de pasar al módulo 01, deberías poder responder sin mirar:

1. ¿Cuál es el rango de tris objetivo por pieza de ropa de Finesse?
2. ¿Qué es un performance rank y cuál es el objetivo de Finesse?
3. ¿Cuál es la diferencia entre high poly y low poly?
4. ¿Qué es el bake y para qué sirve?
5. ¿Cuáles son las 3 variantes de color estándar y cómo se producen?
6. ¿Por qué Finesse usa lilToon?
7. ¿Cuáles son los dos avatares base principales?

Si alguna respuesta no la tienes clara, vuelve a leer la sección correspondiente. Sin estos conceptos, el módulo 01 no va a tener sentido.

---

## Errores comunes en esta fase

- **"Ya entenderé los tris cuando empiece a modelar."** No. Empezar a modelar sin el presupuesto claro garantiza que te pases y tengas que rehacer todo
- **"El high poly es el modelo final."** No. El high poly es una herramienta para capturar detalle en texturas. El low poly es lo que se entrega
- **"lilToon es opcional, uso el que quiera."** Técnicamente sí, comercialmente no. Si tu producto no usa lilToon, el 90% de compradores no te va a comprar
- **"Ya optimizo al final."** Mala idea. Si el modelo nace mal, optimizar al final significa rehacerlo

---

## Profundización

Si quieres más teoría 3D genérica antes de pasar a Blender:

- [.notas/DICCIONARIO_3D.md](../.notas/DICCIONARIO_3D.md) — sección **Conceptos clave 3D** y **Terminología VRChat / Finesse**
- Documentación oficial de VRChat sobre performance ranks: [creators.vrchat.com/avatars/avatar-performance-ranking-system/](https://creators.vrchat.com/avatars/avatar-performance-ranking-system/)

No te metas todavía con tutoriales de Blender. Primero haz el módulo 01 con el setup correcto — los tutoriales random en YouTube enseñan con setups por defecto que no funcionan para ropa VRChat.

---

**Siguiente:** [01 — Blender Setup](01_blender_setup.md)
