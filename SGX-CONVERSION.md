# Dale Vida a Tu Idea - SGX.Story

## Qué hace esta app

Es la landing de alta de comienzatunegocio.com ("Comienza Tu Negocio"): un formulario de un solo paso para que un emprendedor reclame su espacio digital. El usuario escribe el nombre de su proyecto, una breve descripción, la categoría principal, su nombre completo y el enlace único que quiere reclamar.

Sus funciones principales, según su código:

- Flujo en tres pantallas dentro del mismo archivo: formulario, pantalla de carga ("Construyendo tu ecosistema...", 1.8 segundos) y pantalla de éxito ("¡Ya estás en vivo!") que muestra el nombre del proyecto y el slug generado automáticamente desde el nombre (minúsculas, espacios a guiones, sin caracteres especiales).
- El botón "Crear mi espacio" y la tecla Enter en cualquier parte lanzan el flujo completo.
- Es una app de DOM puro: HTML, CSS y JavaScript en un solo archivo, con Tailwind por CDN, sin canvas ni WebGL.

## Conversión SGX (qué se le hizo)

Conversión aplicada el 9 de diciembre de 2026, commit `8f380628`.

- **CSS oficial del MCP incluido:** bloque con el CSS exacto del SGX Design System (tokens `:root` y componentes `.sgx-*`) en el head, antes del CSS propio de la app, con la importación oficial de fuentes (Orbitron, Chakra Petch, Exo 2, Share Tech Mono). Sin bloques `@theme` de Tailwind v4: el de fuentes se emitió como `:root` equivalente, porque esta app usa el CDN de Tailwind v3.
- **La app pasó de tema claro a la base oficial:** el cuerpo dejó el fondo casi blanco `#fdfdfd` y el texto `#111827` por `var(--SGX_Black_Base)` y `var(--SGX_Cream)`, y la pila de fuentes del sistema por Exo 2 (`var(--font-body)`).
- **CSS propio migrado a tokens (mismos selectores, valores SGX):** los campos del formulario perdieron el radio de 0.75rem (ahora 0), su fondo pasó a `var(--SGX_Metal_Dark)` y su borde a `var(--panel-line)`; el foco dejó el violeta `#8b5cf6` por `var(--SGX_Yellow)` con halo `rgba(253, 204, 13, 0.15)`; el spinner dejó el violeta por el amarillo oficial y su pista por `rgba(255,249,226,0.15)` (conserva su radio de 50%: es un anillo, como el LED oficial).
- **Header rehecho como Encabezado HUD del MCP**, integrado en el header propio: índice `01` en mono, LED oficial con el color del pilar Story (#32527B), `SGX.Story //` en Chakra Petch junto a la marca de la app, y línea de escaneo animada con el keyframes oficial del sistema. El header pasó de blanco a `#050505` con borde azul metálico.
- **Marca migrada:** el bloque del logo dejó el gradiente violeta a fucsia y la esquina redondeada por gradiente cobre a amarillo SGX (#B87000 a #FDCC0D) sin radio, con el trazo del SVG en negro base. La píldora "Paso 1: Tu Visión" se convirtió en `sgx-status` oficial.
- **Paneles oficiales:** el formulario y la pantalla de éxito ganaron `sgx-panel` (relleno metal translúcido, borde de panel y corte de 45 grados), perdiendo el fondo blanco y el radio de 3xl. Sus títulos ganaron `sgx-type-title-sm` y la caja de datos del éxito pasó a fondo navy `#05080F` con borde azul metálico.
- **Acción principal:** el botón "Crear mi espacio" quedó envuelto en `sgx-glow` y pasó de gris oscuro a amarillo oficial `#FDCC0D` con texto negro base, sin radio.
- **Éxito recoloreado:** el círculo de confirmación dejó el gradiente verde por cobre a amarillo SGX con el check en negro base; el chip del enlace dejó el violeta por texto amarillo sobre metal oscuro.
- **Identidad:** título `SGX.Story // Comienza Tu Negocio`, favicon oficial `sgx-gear.svg` y theme-color #050505.
- Sistema: SGX Design System v2026.10 (MCP de Spatialgineers). La lógica de la app no se modificó; en esta app el JavaScript quedó byte a byte idéntico al original, verificado por hash (sha256 del bloque script).

## Qué quedó sin migrar

- Las utilidades `text-gray-*` restantes de Tailwind (etiquetas y textos secundarios) se ajustaron a grises claros legibles sobre la base oscura (gray-300/gray-400), cercanos a la escala de grises SGX; el DS las remapea solo en Tailwind v4 y esta app usa el CDN v3.
- `sgx-range` y `sgx-field` no se aplicaron a los inputs: la app ya tiene su sistema de campos propio (`.input-field`), migrado en valores a los tokens oficiales; sustituirlo por las clases del DS habría reescrito su CSS de formulario sin ganancia visible.
- El texto "PRESIONA ENTER PARA LANZAR 🚀" conserva su emoji: es texto de contenido de la app, no iconografía del sistema.

## Cómo revertir

El estado previo a la conversión está en el commit anterior de este repo; la conversión es un solo commit.
