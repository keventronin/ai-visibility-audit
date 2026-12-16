---
name: ai-visibility-audit
description: Audita cómo aparece una marca o negocio en las respuestas de asistentes de IA (ChatGPT, Claude, Perplexity, Gemini) y entrega un score de visibilidad, competidores que la IA recomienda en su lugar y un plan para ganar esas menciones (AEO/GEO). Úsala cuando pidan auditar la visibilidad en IA, "¿me recomienda ChatGPT?", AEO, GEO, SEO para IA o llms.txt.
---

# Auditoría de visibilidad en IA (AEO / GEO)

Cada vez más clientes no buscan en Google: le preguntan a una IA "¿cuál es la mejor agencia de X en Y?". Esta skill mide si la marca aparece en esas respuestas, cómo la describen y qué hacer para entrar.

> La herramienta amplifica. El criterio decide. No presentes ninguna respuesta de IA como verdad: las respuestas cambian según el modelo, el día y la forma de preguntar. Reporta patrones, no certezas.

## Paso 1 — Entrevista corta (máximo 5 preguntas, en un solo mensaje)

1. Nombre de la marca y URL del sitio.
2. Qué vende exactamente y a quién (servicio principal + cliente ideal).
3. Dónde opera (ciudad, país, o "online / internacional").
4. 2 a 4 competidores que el dueño conoce.
5. ¿Qué asistentes usa su cliente? Si no sabe, asume ChatGPT, Gemini, Perplexity y Claude.

Si la persona ya dio esta información, no la vuelvas a pedir.

## Paso 2 — Banco de preguntas

Escribe entre 12 y 15 preguntas como las haría un cliente real, repartidas así:

| Tipo | Ejemplo | Cantidad |
|---|---|---|
| Descubrimiento | "¿Cuál es la mejor [categoría] en [ciudad]?" | 4 |
| Problema | "Tengo [problema], ¿quién me puede ayudar en [ciudad]?" | 3 |
| Comparación | "[Marca] vs [competidor], ¿cuál conviene?" | 2 |
| Marca directa | "¿Qué opinan de [marca]?" / "¿[Marca] es confiable?" | 2 |
| Precio / decisión | "¿Cuánto cuesta [servicio] en [ciudad] y a quién contrato?" | 2 |

Escríbelas en el idioma en que buscaría el cliente (español, inglés o ambos si el mercado es mixto, como Puerto Rico).

## Paso 3 — Recoger respuestas

Sé honesto sobre lo que puedes hacer:

- **Tú no puedes consultar ChatGPT, Gemini ni Perplexity directamente.** Entrega el banco de preguntas en un bloque fácil de copiar y pide a la persona que las corra en cada asistente (en ventana nueva, sin sesión si es posible) y que pegue las respuestas o capturas.
- **Si tienes búsqueda web**, úsala para revisar lo que estos asistentes suelen citar: perfil de Google Business, reseñas, directorios del sector, artículos de prensa local, Reddit/foros, listas "top 10", Wikipedia/Wikidata.
- **Si tienes acceso al sitio** (búsqueda o fetch), revisa: `robots.txt` (¿bloquea GPTBot, ClaudeBot, PerplexityBot, Google-Extended?), `llms.txt`, schema.org (`Organization`, `LocalBusiness`, `Service`, `FAQPage`), página "Sobre nosotros", precios o rangos visibles, NAP consistente (nombre, dirección, teléfono).

## Paso 4 — Análisis

Para cada respuesta registra:
- ¿Aparece la marca? (sí / no / solo si se pregunta por nombre)
- Posición en la lista (1º, 2º, … o no aparece)
- Cómo la describe (¿correcto?, ¿desactualizado?, ¿inventado?)
- Competidores mencionados
- Fuentes citadas (si el asistente las muestra)

Calcula:
- **Score de visibilidad (0–100)** = 50 × (% de preguntas no-marca donde aparece) + 30 × (posición media ponderada: 1º=1, 2º=0.7, 3º=0.5, 4º+=0.3) + 20 × (% de descripciones correctas). Muestra la fórmula.
- **Share of voice**: veces que aparece cada competidor vs la marca.
- **Fuentes que pesan**: qué dominios citan los asistentes para esta categoría.

## Paso 5 — Entregable

Estructura exacta:

1. **Veredicto en 3 líneas**: score, quién está ganando las recomendaciones y por qué.
2. **Tabla de resultados** por pregunta y asistente.
3. **Mapa de competidores**: quién aparece más y qué fuentes lo sostienen.
4. **Errores o alucinaciones** sobre la marca (información falsa o vieja) — prioridad alta.
5. **Plan de acción en 3 niveles**:
   - *Rápido (esta semana)*: desbloquear crawlers de IA, crear `llms.txt`, schema `LocalBusiness`/`FAQPage`, completar Google Business, corregir datos inconsistentes.
   - *Contenido (30 días)*: páginas que respondan literalmente las preguntas del banco, FAQ con precios o rangos, casos con resultados medibles, comparativas honestas.
   - *Autoridad (60–90 días)*: presencia en las fuentes que los asistentes citan (directorios, prensa local, listas, reseñas, podcasts, colaboraciones).
6. **Banco de preguntas** listo para repetir la auditoría en 60 días y comparar.

## Reglas

- No inventes resultados de un asistente que no fue consultado. Si faltan respuestas, márcalo como "sin datos" y calcula el score solo con lo que hay.
- No prometas posiciones garantizadas: nadie controla qué recomienda una IA.
- Si el negocio es local, prioriza Google Business y reseñas: es lo que más se cita en búsquedas locales.
- Mantén el lenguaje claro para un dueño de negocio, no para un técnico.

---
Skill creada por Kevent Torres · comunidad.keventtorres.com
