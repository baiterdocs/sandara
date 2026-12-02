# SANDARA — guía para usar este repositorio con ChatGPT

Repositorio de trabajo de **sandara.pe**, la tienda de joyería de Lima. Contiene:

- **Simulaciones locales** de las páginas (`sim/`, `sim-intuitivo/`, `sim-anise*/`, `index_simulacion*.html`, `inicio.html`, etc.).
- **Código para Wix** (Velo y custom code) en `wix/`.
- **Documentos de marca y producto**: `PRODUCT.md`, `DESIGN.md`, `REVISION-CODIGO-BRANDING.md`.
- **Skills de agente** en `.agents/skills/` (diseño de interfaces, contraste, Wix API, etc.).
- **Scripts** de producción de fotos y video en `scripts/` y `work/`.

> ChatGPT no "instala" un repositorio como una app. Hay tres formas de usarlo, según lo que necesites. Elige una.

---

## Opción A — ChatGPT Codex en la nube (recomendada para cambios de código)

Codex en ChatGPT trabaja directamente sobre el repositorio de GitHub.

1. Sube el repositorio a GitHub (o confirma que ya está en `https://github.com/baiterdocs/sandara`).
2. En ChatGPT, abre **Codex** y conecta tu cuenta de GitHub con acceso a ese repositorio.
3. Selecciona el repositorio `baiterdocs/sandara` y la rama con la que vas a trabajar (por ejemplo, `main` o `diseno/home-artboard`).
4. Escribe la tarea. Menciona los archivos clave para que Codex los lea primero:

   ```text
   Lee PRODUCT.md y DESIGN.md antes de tocar nada. Trabaja en sim-intuitivo/index.html.
   ```

5. Revisa el diff que Codex propone antes de hacer merge. Los cambios de Wix **no se publican solos**: se aplican a mano en el editor de Wix.

**Notas:**
- Los videos `.mp4` están en `.gitignore`. Si clonas desde GitHub, **no vendrán**. Si necesitas un video para la simulación, pídelo a Luis o cópialo a mano.
- Codex no tiene las credenciales de Wix ni de Meta. No las pegues en el chat.

---

## Opción B — Proyecto o GPT personalizado en ChatGPT (para conversar y revisar)

Sirve para pedir ideas de copy, revisar la marca o analizar una pieza sin ejecutar código.

1. En ChatGPT, crea un **Proyecto** (o un **GPT personalizado** en *Explorar GPT → Crear*).
2. Sube estos archivos como fuentes de conocimiento:
   - `PRODUCT.md`
   - `DESIGN.md`
   - `REVISION-CODIGO-BRANDING.md`
   - `wix/ENTREGA.md`
   - `sandara-v3-preview/PROMPT-CLAUDE.md` (instrucciones de composición de portada)
   - Opcional: `.agents/skills/impeccable/SKILL.md` y `.agents/skills/wix-docs/SKILL.md`
3. En **Instrucciones**, pega esto:

   ```text
   Eres el asistente de Sandara, una joyería de autor de Lima (Perú).
   - Responde siempre en español peruano, tuteando a la persona.
   - Respeta PRODUCT.md y DESIGN.md: plata 950/925 elaborada en Sandara; acero con doble enchapado de oro de 18 k; bisutería como "Selección Sandara" sin nombrar proveedores.
   - No recomiendes pasarelas de pago. El pago es manual (Yape, Plin o transferencia) coordinado por WhatsApp.
   - Antes de afirmar cómo funciona la API de Wix, indica que debe verificarse en la documentación oficial.
   ```

4. Pregunta lo que necesites: "Escribe la descripción de Dije Trébol con plata 950", "revisa este texto de portada", etc.

**Limitación:** ChatGPT no ve el repositorio en vivo. Cada vez que cambien los archivos, vuelve a subirlos.

---

## Opción C — Repositorio clonado en tu Mac + Codex CLI

Si quieres que el agente trabaje en tu copia local:

```bash
git clone https://github.com/baiterdocs/sandara.git
```

```bash
cd sandara
```

```bash
npm install
```

El proyecto no tiene dependencias externas: `npm install` solo prepara los scripts (`npm run preview`, `npm test`, `npm run sim:intuitivo`, etc.). Necesitas Node.js 18 o más y `python3`.

Para trabajar con Codex:

```bash
npm install -g @openai/codex
```

```bash
codex
```

Codex lee el contexto del proyecto desde la carpeta en la que lo abres. Empieza pidiendo: `Lee PRODUCT.md y DESIGN.md y resume las reglas de marca`.

---

## Ver las simulaciones en tu navegador

Desde la carpeta del repositorio:

```bash
npm run preview
```

Abre `http://localhost:8765/index_simulacion.html` (o `inicio.html`, `coleccion.html`, `atelier.html`, `ayuda.html`).

Cada variante de simulación tiene su propio servidor:

```bash
npm run sim:intuitivo
```

Luego abre `http://127.0.0.1:8794`. Las otras variantes son `npm run sim:anise` (puerto 8790), `npm run sim:anise-v1` (8791) y `npm run sim:anise-crema` (8792).

## Pruebas

```bash
npm test
```

Las pruebas revisan la lógica de compra en `wix/backend/compra-rapida.web.js`. No sustituyen la prueba real en Wix.

---

## Qué NO está en el repositorio

- **Publicación en Wix.** Lo publica Luis desde el editor de Wix. Los archivos del repo son código preparado o simulaciones, no prueban que algo esté publicado.
- **Credenciales.** Claves de API, tokens de Meta, Google o Wix nunca van en el repo ni en el chat.
- **Videos pesados.** Están excluidos de git (`*.mp4`).
- **Carpetas locales.** `.firecrawl/` y `.claude/settings.local.json` están excluidos a propósito.
- **Binario de impeccable.** Se descarga solo la primera vez (`.agents/skills/impeccable/scripts/bin/`).

## Antes de publicar cualquier cambio

1. Compara la simulación con el sitio publicado.
2. Revisa en `wix/ENTREGA.md` los pendientes de cada módulo.
3. Guarda como **borrador** en Wix y pide a Luis que revise antes de publicar.
