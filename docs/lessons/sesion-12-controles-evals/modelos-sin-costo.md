# Modelos sin costo para las evaluaciones del asistente

Investigación del 2026-12-21, para los 20 casos con juez de la Sesión 12.

## Recomendación

| Papel | Modelo | Por qué |
|---|---|---|
| **Asistente** | `google-genai:gemini-3.5-flash-lite` | Gratis, la llave ya está configurada, no exige cambiar código y acertó 8 de 8 en nuestra prueba |
| **Juez** | Claude, con `claude -p` | Usa la suscripción de Claude Code en lugar de saldo de API, y `evals/judge/cli-judge.ts` ya lo hace desde la S6. Es de otro proveedor que el asistente. Consume el límite de uso de la suscripción |
| **Juez alternativo** | `gemma-4-31b-it`, con la llave de Gemini | Gratis. Detectó una respuesta inventada en la única prueba que hicimos; tardó 21 s |
| **Plan B** | DeepSeek (`deepseek-flash`) | No es gratis, pero una ejecución costaría cerca de un centavo de dólar |

**Condición:** en el plan gratuito, Google usa el contenido para mejorar sus productos. Sirve para el reglamento inventado de `evals/rules/`, nunca para preguntas de residentes reales.

## Qué necesitamos

Medido con nuestro agente y Gemini Flash-Lite en 8 preguntas, con una búsqueda simulada de 5 fragmentos:

| | 8 preguntas (medido) | 20 casos (estimado) |
|---|---|---|
| Llamadas al modelo | 15 | 38, más 20 del juez |
| Tokens de entrada | 7,093 | 18,000 |
| Tokens de salida | 422 | 1,100 |

Los tokens no incluyen al juez. Son 8 preguntas y una sola ejecución: indican que el modelo es viable, no miden su calidad.

## Comparación

| Opción | Límite gratuito | ¿Alcanza para 20 casos? | Cambio en el código |
|---|---|---|---|
| **Gemini Flash-Lite** | 500 peticiones al día, confirmado el 2026-12-22 al agotarlas; se reportan 15 por minuto | Sí: unas 12 ejecuciones al día | Ninguno |
| **Gemini Flash** | Reportan 5 por minuto y 20 al día | No. En la S10 se agotó en la quinta pregunta; hoy no respondió a tiempo o dio error 503 | Ninguno |
| **Groq** (`gpt-oss-120b`, Qwen) | 10 por minuto, 100 al día y 200,000 tokens al día ¹ | Sí, una ejecución al día | Cuenta, paquete y ADR |
| **OpenRouter** (modelos `:free`) | 50 al día; 1,000 si se han comprado 10 créditos | Justo: 38 llamadas sin el juez | Cuenta, paquete y ADR |
| **DeepSeek** | Sin plan gratuito publicado. Los blogs se contradicen sobre un crédito inicial | Sí, pagando muy poco ² | Cuenta, paquete y ADR |
| **Ollama** (`qwen3.5:4b`) | Sin límite | Sí, más lento | Ninguno, pero hoy no está instalado en WSL ni responde |
| **Mistral y Cerebras** | Según fuentes recientes, ya no tienen un plan gratuito permanente | No | — |
| **Claude por API** | La llave es válida; no comprobé si tiene saldo | Solo con saldo | Ninguno |
| **Grok** | La llave configurada no es válida | No | Ninguno |

¹ De la página oficial de Groq, pero no pudimos confirmar que esa tabla sea la del plan gratuito. Varios blogs de diciembre dan las mismas cifras para él.

² Precio oficial por millón de tokens: $0.15 de entrada y $0.60 de salida; el doble en horas pico. Admite herramientas. No comprobamos la recarga mínima ni su política de datos.

La tarjeta de este equipo (RTX 4050, 6 GB) admite modelos locales de unos 4 mil millones de parámetros. En la S10, `qwen3:4b` acertó 21 de 25.

## El otro cuello de botella: Voyage

Sin método de pago, la búsqueda permite **3 peticiones por minuto**, sea cual sea el modelo. Por eso la evaluación tardaba más de una hora.

- **Propuesta sin costo:** guardar en disco los vectores del reglamento y de las preguntas ficticias. La primera ejecución sería lenta y las siguientes, rápidas.
- **Alternativa:** registrar un método de pago. Los primeros 200 millones de tokens son gratis, y necesitamos muchísimos menos.

## LangSmith

El plan Developer es gratuito, con 5,000 trazas al mes que se conservan 14 días. Una ejecución de 20 casos gastaría unas 20 trazas, o 40 si también se registra el juez.

## Pasos para la mañana

1. Mirar los límites reales de tu proyecto en [AI Studio](https://aistudio.google.com/rate-limit).
2. Crear la cuenta de [LangSmith](https://smith.langchain.com) y guardar la llave en `condominia/.dev.vars` como `LANGSMITH_API_KEY=...`. No se pega en el chat.
3. Decidir el modelo del asistente, el del juez y cómo resolver el límite de Voyage.

## Fuentes

- Oficiales: [precios de Gemini](https://aistudio.google.com/docs/pricing), [límites de Gemini](https://aistudio.google.com/docs/rate-limits), [límites de Groq](https://console.groq.com/docs/rate-limits), [herramientas en Groq](https://console.groq.com/docs/tool-use), [precios de DeepSeek](https://api-docs.deepseek.com/quick_start/pricing), [límites de OpenRouter](https://openrouter.ai/docs/api-reference/limits), [límites de Voyage](https://www.mongodb.com/docs/voyageai/management/rate-limits/), [precios de Voyage](https://docs.voyageai.com/docs/pricing), [precios de LangSmith](https://www.langchain.com/pricing) y [su facturación](https://docs.langchain.com/langsmith/usage-and-billing).
- De terceros, sin confirmar: [límites de Gemini Flash y Flash-Lite](https://imisofts.com/blog/gemini-api-free-tier-limits/), [plan gratuito de Groq](https://luciqa.com/blog/groq-free-tier-rate-limits/), [crédito de DeepSeek](https://apidog.com/blog/is-deepseek-free/), [Mistral y Cerebras](https://swapbiswas.com/blog/free-ai-api-key/) y [modelos para 6 GB](https://localaimaster.com/vram/best-ollama-models-6gb-vram).
