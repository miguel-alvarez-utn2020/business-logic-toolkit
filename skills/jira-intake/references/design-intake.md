# Design intake — pasar el diseño visual a un change

Cómo se le indica a un change el diseño que le corresponde, de dónde se lee y qué
produce. Reutilizable por `/from-jira` y por un propose suelto. La lógica de token
para adjuntos de Jira vive en `jira-read` (`references/jira-token-setup.md`); esto es
la capa de diseño por encima.

## Cómo se indica: parámetro `--design <ref>`

Una tarea puede o no llevar diseño. Si lleva, el humano lo indica con `--design <ref>`.
`<ref>` es una de tres formas:

| ref | fuente | cuándo conviene |
|-----|--------|-----------------|
| URL de Figma (`https://…figma.com/…`) | **conector Figma (MCP)** | diseño vive en Figma, querés leer en vivo |
| path local (`.html`, `.png`, `.jpg`, `.pdf`, o carpeta) | **`Read`** | más barato/ágil; export local, sin depender del conector |
| `jira` (o sin `--design`) | **`jira-read`** (adjuntos del ticket) | el diseño ya está adjunto en la tarea |

Se soportan las dos vías a propósito: el conector Figma es cómodo pero cuesta llamadas;
un **export local (sobre todo HTML)** suele ser más barato, más rápido y más exacto.

## De dónde se lee según la ref

1. **URL de Figma** → MCP de Figma: `get_design_context` (estructura, tokens, variables) +
   `get_screenshot` (visual). Requiere el conector Figma autorizado; si no lo está, avisá y
   ofrecé pasar un export local en su lugar.
2. **Path local:**
   - **`.html`** → `Read` el markup + CSS. **Preferido:** trae colores, tipografía, espaciados y
     medidas **exactas** (del CSS), no estimadas. Ideal cuando exportás el diseño a HTML.
   - **imágenes** (`.png/.jpg/.webp`) → `Read` (visual). Colores/medidas son aproximados.
   - **`.pdf`** → `Read` directo (procesa varias páginas).
   - **carpeta** → leer los archivos de diseño que contenga (varias pantallas).
3. **`jira` / sin ref** → `jira-read`: descargar y leer los adjuntos leíbles del ticket.

## Qué produce: el DESIGN DIGEST

De la fuente leída, armá un **digest compacto** (no vuelques el archivo entero) con:

- **Pantallas / estados**: qué vistas y estados muestra el diseño (vacío, carga, error, éxito).
- **Componentes**: elementos y su jerarquía (header, lista, card, botón, sheet…).
- **Tokens**: colores, tipografía, espaciados — **exactos si vienen de HTML/Figma; aproximados si es imagen**.
- **Medidas / layout**: tamaños, grillas, posiciones relevantes.
- **Interacción / flujo**: navegación entre pantallas, transiciones, gestos.
- **Fuente**: la ref usada (URL Figma / path / adjunto) — para trazabilidad y re-lectura.

## Dónde entra el digest

- **Readiness gate** (`sdd-readiness-model.md`): el diseño **resuelve dimensiones** (Criterios de
  aceptación, Alcance, Objetivo) que el texto no trae. Un ticket con texto pobre pero diseño claro
  puede cruzar el umbral legítimamente.
- **Change-Brief**: agregá `design_ref` (la fuente) + el digest.
- **`change-author`**: usa el digest en `design.md` (decisiones de UI ancladas a colores/medidas reales,
  citando la fuente) y en los **scenarios** (comportamiento visual observable). Adaptá siempre a las
  convenciones del proyecto (`docs/conventions.md`): tokens del theme, no hardcode.

## Regla de fidelidad

- Si la tarea **lleva diseño** pero no pasaste `--design` ni hay adjunto legible → **no inventes la UI**:
  bajá la confianza de las dimensiones visuales, decílo, y pedí el diseño (ref o adjunto).
- Colores/medidas de una **imagen** son aproximados: para specs exactas, preferí HTML/Figma o confirmá
  con el archivo vectorial / quien mandó el asset.
- El digest describe lo que el diseño MUESTRA; no deduzcas comportamiento que el diseño no implica.
