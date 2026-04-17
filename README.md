# Claridad Odonto — Landing

Landing page para el servicio analítico **Claridad Odonto**, una unidad de Cehta Capital.

Sitio estático de una sola página (HTML + CSS + JS inline, sin build step).
Tamaño total: ~51 KB. Listo para deploy a Vercel / Netlify / GitHub Pages / Cloudflare Pages.

---

## Marca · quick reference

- **Nombre:** Claridad
- **Producto inicial:** Claridad Odonto
- **Línea futura:** Claridad APS (2026) · Claridad Municipal (2027)
- **Tagline principal:** *"La claridad analítica de tus datos de salud."*
- **Propuesta de valor:** Capa analítica que corrige los sesgos metodológicos de los dashboards operacionales estándar (paradoja de Simpson, reconciliación SIDRA/ALACER, productividad por hora).
- **Empresa matriz:** Cehta Capital SpA
- **Contacto comercial:** hola@claridad.cl

### Paleta

| Variable | Hex | Uso |
|---|---|---|
| `--brand` | `#0a6e5e` | Acento principal, CTAs, marca |
| `--brand-dark` | `#085047` | Hover states, énfasis |
| `--brand-soft` | `#e6f5f2` | Backgrounds sutiles |
| `--brand-ink` | `#063a32` | Texto sobre fondo soft |
| `--canvas` | `#fafafa` | Fondo general |
| `--surface` | `#ffffff` | Cards, superficies |
| `--ink` | `#1d1d1f` | Texto primario |

### Tipografía

- **Display** (hero, section titles): [Fraunces](https://fonts.google.com/specimen/Fraunces) — variable serif editorial
- **Sans** (UI, body): system stack (`-apple-system, "SF Pro", Helvetica Neue`)
- **Mono** (datos, feature tags): system mono (`ui-monospace, "SF Mono"`)

---

## Desarrollo local

```bash
# Opción 1 — cualquier servidor estático
npx serve .
# http://localhost:3000

# Opción 2 — Python
python3 -m http.server 3000

# Opción 3 — solo abrir
open index.html
```

---

## Deploy a Vercel

### Opción A — desde GitHub (recomendado)

```bash
git init
git add .
git commit -m "feat: Claridad Odonto landing v1"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/claridad-landing.git
git push -u origin main
```

Luego en [vercel.com/new](https://vercel.com/new) → Import repo → Deploy.
Vercel detecta que es estático, respeta el `vercel.json` con los headers de seguridad.

Tiempo de deploy: ~20 segundos.

### Opción B — Vercel CLI

```bash
npm i -g vercel
vercel login
vercel        # primera vez
vercel --prod # producción
```

### Opción C — GitHub Pages

```bash
# En tu repo en github.com:
# Settings → Pages → Source: Deploy from branch → main / (root) → Save
```

### Opción D — Netlify drop

Arrastra la carpeta completa a [app.netlify.com/drop](https://app.netlify.com/drop). Listo.

---

## Dominio personalizado

Recomendado: `claridad.cl`

En Vercel: **Settings → Domains → Add Domain**.
Vercel muestra los registros DNS a configurar en tu registrador (NIC Chile si es `.cl`).

Alternativas disponibles esperables:
- `getclaridad.com`
- `claridad.app`
- `claridad.health`

**Antes de comprar**: validar marca comercial en INAPI (clase 42 · servicios de software y clase 35 · servicios empresariales).

---

## Estructura del HTML

```
index.html
├── <head>       # meta SEO + Open Graph + fuente Fraunces
├── <nav>        # glass topbar sticky con blur
├── hero         # H1 editorial + mock dashboard preview
├── problem      # Caso real Simpson — before/after
├── stats-strip  # 4 números grandes de la auditoría
├── modulos      # 7 features cards
├── how          # 3 steps
├── audiences    # 3 vistas por rol
├── pricing      # 3 planes (Establecimiento / Red / Servicio)
├── faq          # 7 preguntas expandibles
├── cta-final    # Cierre con fondo oscuro
└── footer       # 4 columnas + legal
```

---

## Decisiones de diseño

1. **Apple clean white como base** — alinea con el dashboard del producto. Coherencia visual entre marketing y producto.
2. **Teal `#0a6e5e` como acento de marca** — distintivo frente a la saturación de SaaS azul. Sugiere salud y rigor sin cliché.
3. **Fraunces para títulos editoriales** — variable serif con personalidad, evita el "AI look" de Inter/Space Grotesk.
4. **Storytelling con datos reales** — la sección Simpson ("MAAO era el referente. Era falso.") usa los números concretos del informe de auditoría. Más convincente que una promesa abstracta.
5. **Sin imágenes externas** — el mock del dashboard es HTML/CSS puro. Carga instantánea, cero dependencias.
6. **Accesibilidad built-in** — focus rings, `prefers-reduced-motion`, jerarquía semántica correcta, contraste AA/AAA verificado.

---

## Próximos pasos sugeridos

- [ ] Validar marca **Claridad** en INAPI (clase 42 + 35)
- [ ] Comprar dominio `claridad.cl` y handles `@claridad.cl` en redes
- [ ] Conectar formulario de "Agendar demo" a Cal.com o HubSpot
- [ ] Reemplazar `#` en el footer por pages reales (Términos, Privacidad)
- [ ] Agregar analytics (Plausible.io recomendado — sin cookies, cumple GDPR/Ley 21.719)
- [ ] Crear handoff de leads hacia CRM (Notion/HubSpot/Pipedrive)
- [ ] Producir demo grabada en Loom para embed en el hero

---

© 2026 Cehta Capital SpA · Santiago, Chile
