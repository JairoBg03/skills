# Skills — Librería de skills para agentes IA

Librería personal de skills reutilizables en formato **Agent Skills** (`SKILL.md`): instrucciones, plantillas y guías que cualquier agente de IA puede cargar para ejecutar un flujo de trabajo profesional completo, sin depender de un solo IDE ni de un solo stack.

| Skill | Qué hace | Stack base |
|-------|----------|------------|
| [`landing-pages`](landing-pages/SKILL.md) | Landing pages profesionales con diseño propio y animaciones, del brief al deploy. Anti look genérico de IA | Astro + Tailwind v4 + GSAP + Lenis |
| [`web-systems`](web-systems/SKILL.md) | Sistemas web completos tipo Rappi / Uber / Netflix / reservas / marketplace, del discovery al deploy | Next.js + PostgreSQL + Drizzle + Better Auth |
| [`dashboards`](dashboards/SKILL.md) | Dashboards interactivos tipo Power BI dentro del producto: cross-filtering, drill-down, layouts por usuario | Apache ECharts (agnóstico de stack) |
| [`architecture-audit`](architecture-audit/SKILL.md) | Auditoría de arquitectura multi-stack contra la arquitectura declarada, con plan de remediación por ROI | Agnóstico (TS/JS, Python, Java, C#, Go, PHP, Ruby) |

El índice para agentes está en [AGENTS.md](AGENTS.md).

## Anatomía de una skill

```
{skill-name}/
├── SKILL.md      # la skill: frontmatter (name, description con trigger) + patrones críticos + flujo
├── assets/       # plantillas y código listo para copiar (briefs, blueprints, tokens)
└── references/   # guías de apoyo que la skill enlaza (el agente las lee bajo demanda)
```

Todo es Markdown plano: no hay dependencias, no hay instalación de paquetes. "Instalar" una skill = poner su carpeta donde tu agente la lea.

---

## Instalación en Claude Code (CLI, VS Code, JetBrains, Desktop)

Claude Code descubre skills en dos lugares — el mecanismo es el mismo en todas sus variantes:

- **Personales** (disponibles en TODOS tus proyectos): `~/.claude/skills/`
  - Windows: `C:\Users\<tu-usuario>\.claude\skills\`
  - macOS/Linux: `~/.claude/skills/`
- **De proyecto** (compartidas con el equipo vía git): `.claude/skills/` dentro del repo del proyecto

### Opción A — Toda la librería (recomendado)

Si `~/.claude/skills` no existe aún, clona el repo directamente como esa carpeta:

```powershell
# Windows (PowerShell)
git clone https://github.com/JairoBg03/skills.git "$env:USERPROFILE\.claude\skills"
```

```bash
# macOS / Linux
git clone https://github.com/JairoBg03/skills.git ~/.claude/skills
```

Actualizar después es un `git pull` dentro de esa carpeta.

Si la carpeta ya existe con otras skills, clona a un lado y copia las carpetas:

```powershell
git clone --depth 1 https://github.com/JairoBg03/skills.git "$env:TEMP\skills"
Copy-Item -Recurse "$env:TEMP\skills\*" "$env:USERPROFILE\.claude\skills\" -Exclude ".git"
```

### Opción B — Una skill suelta

```powershell
# Windows (PowerShell) — ejemplo: solo landing-pages
git clone --depth 1 https://github.com/JairoBg03/skills.git "$env:TEMP\skills"
Copy-Item -Recurse "$env:TEMP\skills\landing-pages" "$env:USERPROFILE\.claude\skills\landing-pages"
```

```bash
# macOS / Linux
git clone --depth 1 https://github.com/JairoBg03/skills.git /tmp/skills
cp -r /tmp/skills/landing-pages ~/.claude/skills/landing-pages
```

### Opción C — Por proyecto (para compartir con tu equipo)

Copia las skills que el proyecto necesite a `.claude/skills/` dentro del repo y commitea:

```bash
mkdir -p .claude/skills
cp -r ~/.claude/skills/web-systems .claude/skills/
git add .claude/skills && git commit -m "chore: add web-systems skill"
```

Cualquiera que abra ese repo con Claude Code tendrá la skill disponible, sin instalar nada.

### Cómo se activan

- **Automático**: el `description` de cada SKILL.md incluye su trigger — cuando tu pedido coincide ("crea una landing", "audita mi arquitectura", "arma un dashboard"), el agente carga la skill solo.
- **Explícito**: pídelo directamente — "usa la skill web-systems" — o invócala como comando si tu versión las expone como `/skill-name`.

---

## Instalación en cualquier otro IDE / agente (Cursor, Copilot, Windsurf, Codex, Gemini…)

Las skills son Markdown: cualquier agente que lea archivos puede usarlas. El patrón universal son **dos pasos**:

1. **Copia las skills al proyecto** (o déjalas en una ruta fija), por ejemplo en `.agents/skills/`:

```bash
git clone --depth 1 https://github.com/JairoBg03/skills.git .agents/skills
```

2. **Agrega un puntero en el archivo de instrucciones de tu herramienta** que diga CUÁNDO leer CADA skill:

| Herramienta | Archivo de instrucciones |
|-------------|--------------------------|
| Cursor | `.cursor/rules/skills.mdc` (o `AGENTS.md`, que ya soporta) |
| GitHub Copilot | `.github/copilot-instructions.md` |
| Windsurf | `.windsurf/rules/skills.md` |
| Codex CLI | `AGENTS.md` (este repo ya incluye uno) |
| Gemini CLI | `GEMINI.md` |
| Claude Code (alternativa) | `CLAUDE.md` |

Contenido del puntero — el mismo texto sirve para todas (ajusta la ruta):

```markdown
## Skills disponibles

Antes de escribir código, revisa si el pedido coincide con una skill y, si coincide,
LEE su SKILL.md completo y aplica su flujo y patrones (sigue también los enlaces
a references/ y assets/ que el SKILL.md indique):

- Crear landing page / página de ventas → .agents/skills/landing-pages/SKILL.md
- Sistema web completo (delivery, marketplace, catálogo, reservas, SaaS) → .agents/skills/web-systems/SKILL.md
- Dashboard / analytics / KPIs / gráficas → .agents/skills/dashboards/SKILL.md
- Auditoría de arquitectura / deuda arquitectónica → .agents/skills/architecture-audit/SKILL.md

Regla: la skill manda sobre la preferencia del modelo. Si la skill define un flujo
(brief antes de código, discovery antes de modelar), se respeta en ese orden.
```

Eso es todo. No hay paso 3: el valor está en que el agente LEA el SKILL.md en el momento correcto — el archivo de instrucciones solo le enseña cuándo.

### Consejos por entorno

- **Cursor**: si usas `.cursor/rules/`, crea la regla con `alwaysApply: true` (es un índice barato; las skills pesadas se leen solo al activarse).
- **Copilot**: `copilot-instructions.md` se inyecta en cada chat del repo — mantén ahí solo el índice de arriba, nunca el contenido de las skills.
- **Equipos mixtos** (unos con Claude Code, otros con Cursor): copia las skills UNA vez a `.claude/skills/` y apunta las reglas de Cursor/Copilot a esa misma ruta. Una sola fuente de verdad, cero duplicación.

---

## Actualizar la librería

```bash
cd <carpeta-donde-clonaste>   # ej. ~/.claude/skills
git pull
```

## Agregar una skill nueva

1. Crea la carpeta `{skill-name}/` con `SKILL.md` (+ `assets/` y `references/` si aporta).
2. El `description` del frontmatter DEBE incluir el trigger (cuándo activarse).
3. Regístrala en la tabla de [AGENTS.md](AGENTS.md).

## Licencia

Apache-2.0 — ver el frontmatter de cada skill.
