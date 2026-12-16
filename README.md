# AI Visibility Audit · ¿Te recomienda la IA?

**Skill para agentes de IA que audita si tu negocio aparece cuando un cliente le pregunta a ChatGPT, Claude, Perplexity o Gemini por tu servicio.**

Cada vez más gente no busca en Google: le pregunta a una IA *"¿cuál es la mejor [servicio] en [ciudad]?"*. Si no apareces ahí, no existes para ese cliente. Esta skill lo mide y te dice qué hacer.

> *La herramienta amplifica. El criterio decide.*

---

## Qué entrega

1. **Score de visibilidad (0–100)**, con la fórmula a la vista.
2. **Tabla de resultados** por pregunta y por asistente.
3. **Mapa de competidores**: quién se lleva las recomendaciones y qué fuentes lo sostienen.
4. **Errores o datos falsos** que la IA dice sobre tu marca.
5. **Plan de acción en 3 niveles**:
   - **Rápido (esta semana):** crawlers de IA, `llms.txt`, schema, Google Business.
   - **Contenido (30 días):** páginas que respondan las preguntas reales de tus clientes.
   - **Autoridad (60–90 días):** presencia en las fuentes que la IA cita.
6. **Banco de 12–15 preguntas** para repetir la auditoría y medir el avance.

## Qué NO hace (y lo dice)

- No consulta ChatGPT, Gemini ni Perplexity por ti. Te prepara las preguntas para que las corras y pegues las respuestas.
- No inventa resultados ni promete posiciones garantizadas: nadie controla qué recomienda una IA.

---

## Instalación

### Claude.ai
1. Descarga `ai-visibility-audit.zip` desde [Releases](../../releases), o comprime la carpeta `skills/ai-visibility-audit`.
2. Ve a **Settings → Capabilities → Skills** y sube el `.zip`.
3. Escribe: *"Audita si ChatGPT recomienda a mi negocio [nombre] en [ciudad]"*.

### Claude Code
```bash
/plugin marketplace add keventronin/ai-visibility-audit
/plugin install ai-visibility-audit@kevent-ai-visibility
```

### Otros agentes (Cursor, Codex, Copilot, Gemini CLI…)
Copia `skills/ai-visibility-audit/` en el directorio de skills de tu agente.

---

## English

An agent skill (standard `SKILL.md`) that audits whether a business shows up when customers ask ChatGPT, Claude, Perplexity or Gemini for a recommendation. It outputs a visibility score, a competitor share-of-voice map, flagged inaccuracies, and a three-tier AEO/GEO action plan. Written in Spanish for Latin American businesses.

---

## Comunidad

¿Quieres aprender a venderla como servicio a tus clientes y crear tus propias skills?
👉 **[comunidad.keventtorres.com](https://comunidad.keventtorres.com/)**

Hecho por **Kevent Torres** · [keventtorres.com](https://keventtorres.com) · Licencia MIT
