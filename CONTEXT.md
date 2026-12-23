# CONTEXT.md · Aprendizaje: Desarrollo con agentes de IA (TaskFlow AI)

> Documento vivo y fuente de verdad del aprendizaje. El agente lo lee al iniciar cada lección y se actualiza al cerrarla.

## Índice

- [Estado actual](#estado-actual)
- [1. Propósito](#1-propósito)
- [2. Perfil del estudiante](#2-perfil-del-estudiante)
- [3. Mapa del temario](#3-mapa-del-temario)
- [4. Glosario](#4-glosario)
- [5. Dependencias entre sesiones](#5-dependencias-entre-sesiones)
- [6. Hilo conductor del proyecto](#6-hilo-conductor-del-proyecto)
- [7. Estructura del repositorio](#7-estructura-del-repositorio)
- [8. Bitácora de lecciones](#8-bitácora-de-lecciones)
- [9. Stack y herramientas](#9-stack-y-herramientas)
- [10. Prerrequisitos](#10-prerrequisitos)
- [11. Convenciones para el agente](#11-convenciones-para-el-agente)

---

## Estado actual

| Campo | Valor |
|---|---|
| Lección en curso | Ninguna. Sesión 13 cerrada (PR de cierre pendientes de fusionar en `Agentic-Engineer` y `condominia`); Sesión 14 por iniciar |
| Última lección completada | Sesión 13 · Seguridad del producto y del agente: [`condominia`](https://github.com/arlequine/condominia) tiene su reporte de seguridad (`docs/security/reporte.md`), con 24 hallazgos: 10 corregidos, 1 en parte y 11 abiertos con su plan. Busca secretos antes de cada push, con CodeQL, Dependabot y OWASP ZAP; envía una CSP, y Claude Code no puede leer sus llaves |
| Última actualización | 2026-12-22 |
| Siguiente paso concreto | Fusionar los PR de `sesion-13-seguridad` en `Agentic-Engineer` y `condominia`. Después, iniciar la Sesión 14 creando `sesion-14-cicd-observabilidad` desde `main` en los dos repos (`git switch main && git pull --ff-only && git switch -c sesion-14-cicd-observabilidad`) y confirmar dónde se despliega. Antes de enviar datos reales: PRV-01 (sin el plan gratuito de Gemini) y PRV-02 (desactivar el entrenamiento en Voyage). Pendiente de la S12: repetir el escenario 16 (`evals/assistant/run.ts`, 40 preguntas) cuando se renueve la cuota de Gemini |
| Progreso | 13 / 15 sesiones listadas (ver nota del Módulo 6) |

---

## 1. Propósito

Aprender a desarrollar software con agentes de IA (Claude Code) de forma disciplinada: diseñar el entorno de trabajo del agente (harness), pasar de un problema a un PRD y a specs, garantizar calidad con TDD, evals y guardarraíles, construir un producto con IA (RAG y agente propio) y llevarlo a producción con DevSecOps.
El vehículo es **TaskFlow AI**, construido lección a lección en un repositorio que sirve a la vez como proyecto de estudio y portafolio.
El producto que se construye es **CondominIA**, una app de control de accesos para privadas residenciales, definida en la Sesión 2. Desde la Sesión 3, el producto (PRD, backlog, specs y código) vive en el repo privado [`condominia`](https://github.com/arlequine/condominia); este repo guarda el seguimiento del curso.

---

## 2. Perfil del estudiante

| Campo | Valor |
|---|---|
| Nivel actual | Full-stack senior |
| Tiempo disponible | Hasta 10 h/semana |
| Stack que domina | Full-stack (tecnologías concretas por precisar) |
| Fecha objetivo | Antes de terminar diciembre de 2026 |

**Ritmo elegido:** 3 sesiones por semana (lunes, miércoles y viernes; sábado de reserva), ~3.3 h por sesión, ~50 h en total. Las 15 sesiones van del jueves 12 de noviembre al viernes 18 de diciembre, con holgura del 19 al 31 de diciembre (reajustado el 2026-11-24). Calendario completo en [`PLAN.md`](PLAN.md).

---

## 3. Mapa del temario

Leyenda: `[ ]` pendiente · `[~]` en curso · `[x]` completada

### Módulo 1 · Desarrollo con agentes de IA (3 sesiones · 15 temas)

- [x] **Sesión 1. Harness Engineering: el entorno de trabajo del agente**
  - Claude Code pieza por pieza: CLAUDE.md, skills, hooks, subagentes, plan mode y MCP
  - Qué es un harness y por qué cambia el resultado al trabajar con agentes
  - Demo comparada: la misma tarea de TaskFlow AI con y sin harness
  - Del ticket al pull request: plan, implementación y revisión automática
  - Panorama de agentes de código y criterio para elegir entre ellos
- [x] **Sesión 2. Del problema al PRD y al backlog**
  - Mentalidad de producto: del developer que implementa al que decide qué se construye
  - Job-to-be-done, benchmark, competencia y pricing con deep research
  - El PRD versionado como fuente de verdad del proyecto
  - Épicas, historias de usuario y criterios Given/When/Then
  - Requisitos no funcionales y tickets con prioridad y dependencias
- [x] **Sesión 3. Spec Driven Development: de la spec al código**
  - La spec como contrato: contexto, reglas y criterios de aceptación
  - Contratos de datos e interfaces antes de la lógica
  - Implementar una historia: proponer, revisar el contrato y aplicar
  - Evolucionar una spec existente y verificar que el código la cumple
  - Cuándo no conviene usar Spec Driven Development

### Módulo 2 · Calidad y gobierno del agente de código (3 sesiones · 19 temas)

- [x] **Sesión 4. Revisión adversarial, TDD y documentación viva**
  - Pruebas en verde que casi no cubren nada: cómo detectar la falsa cobertura
  - TDD: el test como contrato, escrito antes del código a partir de los criterios del PRD
  - Pruebas de integración desde los criterios de aceptación, en rojo primero
  - Pirámide de test y bases de datos de prueba con Vitest
  - El harness como garante del ciclo TDD
  - Documentación viva: diagramas, contrato de API y decisiones de arquitectura dentro del PR
  - Revisión adversarial con agentes y arbitraje de falsos positivos
- [x] **Sesión 5. MCP y Skills propios: amplía tu harness**
  - Model Context Protocol: ciclo de vida de un servidor y permisos
  - Un servidor MCP propio que lee los assets públicos y el mapa del sitio
  - Arquitectura de Custom Skills y validadores automáticos de código
  - Una Skill de Tech Lead que audita accesibilidad y SEO técnico
  - Delegar la reducción de deuda técnica a los agentes
- [x] **Sesión 6. Guardarraíles y evals del harness: ¿funciona de verdad?**
  - Auditar las reglas del agente contra el historial de git: ¿se cumplen de verdad?
  - Guardarraíles deterministas en CI y un agente revisor con GitHub Actions
  - Costo de los agentes: calibrar modelo, effort y caché de prompt
  - ¿Sirve tu harness? Medición con y sin harness
  - ¿Se cumple tu regla? Líneas base, varios ensayos y comparación entre modelos
  - Evals que mienten y juez automático calibrado contra el criterio de una persona
  - Cerrar el ciclo: convertir una regla validada en guardarraíl

### Módulo 3 · IA en el ciclo de desarrollo: backend y frontend (2 sesiones · 11 temas)

- [x] **Sesión 7. Backend con Supabase: el agente ejecuta el contrato**
  - App Router y Server/Client Components en Next.js 16
  - Arquitectura por capas: la lógica del negocio separada de la base de datos
  - Migraciones SQL generadas y ejecutadas con ayuda del agente
  - Inspección del esquema real con agentes y cambios de esquema sin romper nada
  - Row Level Security y sus pruebas
  - Datos de prueba generados por agentes
- [x] **Sesión 8. Frontend: del boceto al design system y su testing**
  - Del wireframe a React con Claude Vision, Tailwind y Shadcn/UI
  - Que el agente reutilice el catálogo de componentes en lugar de inventar piezas
  - Tokens y design system ejecutable con sus historias
  - Conectar la interfaz a Supabase: estados de carga y cero errores silenciosos
  - Pruebas E2E con Playwright antes del push

### Módulo 4 · Creación de productos con IA: RAG y agente propio (4 sesiones · 25 temas)

- [x] **Sesión 9. RAG y pgvector: productos con memoria propia**
  - Arquitectura y flujo de un sistema RAG
  - Embeddings con un modelo especializado (Anthropic recomienda Voyage AI)
  - Columnas vectoriales con pgvector, índices y chunking
  - Búsqueda semántica combinada con filtros de RLS
  - Indexación automática de cada ítem nuevo del catálogo
  - Cómo combinar el conocimiento privado con las consultas del usuario
- [x] **Sesión 10. Del chatbot al agente: el bucle, las herramientas y el cambio de modelo**
  - Agent = Model + Harness: qué parte es del modelo y qué parte construye uno
  - El chat embebido en el website con streaming, a partir de una plantilla base
  - El bucle del agente paso a paso: contexto, llamada al modelo, herramienta, resultado, repetir
  - El mismo bucle de dos formas: con createAgent y armado a mano con StateGraph
  - Herramientas con esquema Zod: la búsqueda del catálogo de la sesión 9 y el servidor MCP de la sesión 5
  - Prevención de alucinaciones: el agente responde con lo que devuelven sus herramientas
  - Cambio de modelo con initChatModel: Sonnet, Grok u otro, sin tocar el resto
- [x] **Sesión 11. Memoria, contexto y aprobación humana**
  - Estado de una tarea frente a memoria entre conversaciones
  - Memoria de conversación con PostgresSaver en la misma base de Supabase, identificada por thread_id
  - Memoria de largo plazo con PostgresStore: lo que el agente recuerda del cliente
  - Conversaciones largas: por qué se degradan y cómo el middleware de resumen lo evita
  - Aprobación humana: pausar con interrupt(), mostrar la acción en el website y reanudar
  - Deep Agents como ejemplo de un harness completo ya armado: cuándo usarlo en lugar de construir
- [x] **Sesión 12. Controles, seguridad y evaluación del agente**
  - Middleware propio con createMiddleware: reglas antes y después de cada llamada al modelo o a una herramienta
  - Controles integrados: límite de llamadas, datos personales, reintentos y modelo de respaldo
  - Inyección de prompt en un agente con herramientas: la tríada letal y las mitigaciones de OWASP
  - Trazas en LangSmith: cada paso, su duración y su costo
  - Evaluación con un dataset de 20 casos sacados de fallos reales y un modelo como juez con rúbrica
  - Podar el harness: quitar una pieza, medir y decidir si se queda

### Módulo 5 · DevSecOps: seguridad, despliegue y observabilidad (2 sesiones · 13 temas)

- [x] **Sesión 13. Seguridad del producto y del agente: tu reporte de seguridad**
  - Secretos y APIs que consumen servicios de Anthropic: cómo protegerlos
  - Análisis estático con CodeQL, dependencias con Dependabot y escaneo de secretos
  - Escaneo dinámico de la web desplegada con OWASP ZAP
  - Datos sensibles y límites de alcance: qué ve el agente y qué no
  - Instrucciones maliciosas escondidas en el backlog o en el código
  - La seguridad del agente: integrar los controles de la sesión 12 al reporte
- [ ] **Sesión 14. CI/CD y observabilidad 360: pipeline y tablero del producto**
  - Despliegue continuo en Vercel con vistas previas por rama
  - Configuración y migraciones versionadas como código
  - GitHub Actions: lint, Vitest, Playwright y las evals del agente como puertas del pipeline
  - Bloqueo de merges por umbral de calidad y seguridad
  - Instrumentación, trazas, SLOs y alertas
  - Core Web Vitals con ayuda de la IA y prueba E2E programada contra producción
  - Tablero técnico, del agente y de negocio: conversación, carrito y pedido

### Módulo 6 · Pipeline completo y Demo Day (2 sesiones · 9 temas)

- [ ] **Sesión 15. War Room: de spec a producción**
  - Repaso del flujo completo: PRD, spec, harness, código y pipeline
  - Casos límite y depuración
  - Una funcionalidad urgente en vivo, de la spec a producción
  - Incidente simulado: de seguridad o una regresión que detectan las evals y los guardarraíles
  - Congelamiento del código y versión final

> **Nota:** el temario indica 2 sesiones y 9 temas para el Módulo 6, pero solo incluye la Sesión 15 (5 temas). La sesión restante (presumiblemente el Demo Day) queda **abierta por decisión del estudiante**: se completará por cuenta propia como estudio continuo. No se planifica ni se cuenta en el progreso hasta que tenga contenido.

---

## 4. Glosario

| Término | Definición breve |
|---|---|
| **Agente de código** | Modelo de IA que lee, planea, edita y ejecuta código con herramientas, en un bucle, hasta cumplir una tarea. |
| **Harness** | Todo lo que rodea al modelo y condiciona su trabajo: instrucciones (CLAUDE.md), skills, hooks, subagentes, herramientas MCP, permisos y validaciones. *Agent = Model + Harness.* |
| **CLAUDE.md** | Archivo de instrucciones persistentes del proyecto que Claude Code carga como contexto. |
| **Skill** | Paquete de instrucciones (y scripts opcionales) que enseña al agente a hacer un tipo de tarea de forma repetible. |
| **Hook** | Comando que se ejecuta automáticamente en eventos del agente (antes/después de una herramienta, al terminar, etc.) para validar o bloquear. |
| **Subagente** | Agente secundario con contexto y herramientas propias, al que se delega una subtarea. |
| **Plan mode** | Modo en que el agente investiga y propone un plan sin modificar archivos hasta que se aprueba. |
| **MCP (Model Context Protocol)** | Protocolo estándar para exponer herramientas, recursos y prompts de un servidor a un agente. |
| **PRD** | *Product Requirements Document*: describe problema, usuarios, alcance, requisitos y métricas. Aquí, versionado en el repo. |
| **Job-to-be-done (JTBD)** | El "trabajo" que el usuario intenta resolver al contratar un producto; guía qué construir. |
| **Historia de usuario** | Requisito desde la perspectiva del usuario ("Como…, quiero…, para…"), agrupado en épicas. |
| **Given/When/Then** | Formato de criterio de aceptación: contexto inicial, acción y resultado esperado. Base para tests. |
| **Requisito no funcional (RNF)** | Atributo de calidad: rendimiento, seguridad, accesibilidad, costo, disponibilidad. |
| **Spec Driven Development (SDD)** | Desarrollo donde una especificación (contexto, reglas, contratos, criterios) es el contrato que el agente implementa y contra el que se verifica. |
| **Contrato de datos / interfaz** | Definición de tipos, esquemas y firmas que se fija antes de la lógica. |
| **TDD** | *Test Driven Development*: escribir el test (en rojo) antes del código que lo hace pasar. |
| **Falsa cobertura** | Tests en verde que ejecutan código sin verificar comportamiento real. |
| **Pirámide de test** | Proporción recomendada: muchos unitarios, menos de integración, pocos E2E. |
| **Revisión adversarial** | Un agente revisa el trabajo de otro buscando fallos; una persona arbitra falsos positivos. |
| **Documentación viva** | Diagramas, contrato de API y ADRs que se actualizan dentro del mismo PR que el código. |
| **ADR** | *Architecture Decision Record*: registro breve de una decisión de arquitectura y su porqué. |
| **Guardarraíl** | Control (preferentemente determinista, en CI o hooks) que impide que una regla se incumpla. |
| **Eval** | Prueba que mide el comportamiento de un agente o harness sobre un conjunto de casos, con varios ensayos y línea base. |
| **Juez automático (LLM-as-judge)** | Modelo que califica salidas con una rúbrica; debe calibrarse contra el criterio humano. |
| **Caché de prompt / effort** | Palancas de costo: reutilizar prefijos de contexto y ajustar cuánto razona el modelo. |
| **RLS (Row Level Security)** | Políticas de PostgreSQL que limitan qué filas puede leer o escribir cada usuario. |
| **Migración** | Cambio versionado del esquema de la base de datos. |
| **Server/Client Components** | En Next.js App Router, componentes que se renderizan en servidor o en navegador. |
| **Design system / tokens** | Catálogo de componentes y variables de diseño (color, espaciado, tipografía) reutilizables. |
| **E2E** | Pruebas de extremo a extremo que operan la app como un usuario (Playwright). |
| **RAG** | *Retrieval-Augmented Generation*: recuperar conocimiento propio relevante y dárselo al modelo para responder. |
| **Embedding** | Vector numérico que representa el significado de un texto. |
| **pgvector** | Extensión de PostgreSQL para columnas vectoriales y búsqueda por similitud. |
| **Chunking** | Dividir documentos en fragmentos para indexarlos. |
| **Bucle del agente** | Ciclo contexto → llamada al modelo → herramienta → resultado → repetir. |
| **Alucinación** | Respuesta inventada que no se apoya en datos; se mitiga obligando a responder con lo que devuelven las herramientas. |
| **Checkpointer / thread_id** | Persistencia del estado de una conversación (PostgresSaver), identificada por un hilo. |
| **Memoria de largo plazo** | Datos que el agente recuerda entre conversaciones (PostgresStore). |
| **Human-in-the-loop** | Pausar al agente (interrupt) para que una persona apruebe una acción antes de reanudar. |
| **Middleware del agente** | Lógica que corre antes/después de cada llamada al modelo o herramienta (límites, PII, reintentos, fallback). |
| **Inyección de prompt** | Instrucciones maliciosas en datos que el agente lee y que intentan desviar su conducta. |
| **Tríada letal** | Combinación peligrosa: acceso a datos privados + exposición a contenido no confiable + capacidad de comunicarse hacia fuera. |
| **Traza** | Registro de cada paso de una ejecución, con duración y costo (LangSmith). |
| **SAST / DAST** | Análisis estático del código (CodeQL) y dinámico de la app desplegada (OWASP ZAP). |
| **CI/CD** | Integración y despliegue continuos: el pipeline valida y publica cada cambio. |
| **Puerta de calidad (quality gate)** | Umbral en el pipeline que bloquea el merge si no se cumple. |
| **SLO** | Objetivo de nivel de servicio (ej. % de respuestas bajo X ms). |
| **Core Web Vitals** | Métricas de experiencia web (LCP, INP, CLS). |
| **Code freeze** | Congelamiento del código antes de una versión final. |

---

## 5. Dependencias entre sesiones

| Sesión | Requiere | Qué reutiliza |
|---|---|---|
| S1 | — | — |
| S2 | S1 | Harness básico para usar el agente en deep research y redacción |
| S3 | S2 | PRD, historias y criterios Given/When/Then |
| S4 | S3 (y S2) | Specs y criterios de aceptación → tests |
| S5 | S1, S4 | Piezas del harness (skills, MCP); código con tests para validar |
| S6 | S1, S4, S5 | Reglas de CLAUDE.md, historial de git, skills y CI |
| S7 | S3, S4 | Contratos de datos → migraciones; TDD para RLS |
| S8 | S7, S4 | Backend y datos de prueba; harness de tests |
| S9 | S7 | Base de datos, RLS y catálogo |
| S10 | S9, S5, S8 | Búsqueda semántica (S9), servidor MCP (S5), website (S8) |
| S11 | S10, S7 | Agente y base de datos para memoria |
| S12 | S10, S11, S6 | Agente completo; metodología de evals y juez de S6 |
| S13 | S12, S8, S6 | Controles del agente (S12), web desplegable, CI |
| S14 | S4, S6, S8, S12, S13 | Vitest, Playwright, evals del agente, guardarraíles, escaneos |
| S15 | Todas | Flujo completo PRD → spec → harness → código → pipeline |

```
S1 → S2 → S3 → S4 → S5 → S6
           │    │    │     │
           └→ S7 → S8      │
                │    │     │
                └→ S9 ─┐   │
          (S5) ───────→ S10 → S11 → S12 ←┘
                                    │
                         S13 → S14 → S15
```

---

## 6. Hilo conductor del proyecto

La salida de cada sesión es la entrada de la siguiente. Columnas: **Punto de partida · Qué se construye · Entregable de salida (y cómo verificarlo) · Conexión con lo siguiente**.

### Módulo 1 · Desarrollo con agentes de IA

| Sesión | Punto de partida | Qué se construye | Entregable de salida / verificación | Conexión |
|---|---|---|---|---|
| **S1** Harness | Repo con `CONTEXT.md`; Claude Code instalado; cuenta de GitHub | CLAUDE.md inicial, primeras skills/hooks/subagentes, configuración MCP; misma tarea de TaskFlow AI con y sin harness; flujo ticket → PR | `CLAUDE.md` + `.claude/` versionados; comparativa documentada con/sin harness; 1 PR con plan, implementación y revisión automática. ✔ el PR existe y la revisión corrió | El harness se usa en todas las sesiones; las reglas se auditan en S6 |
| **S2** PRD y backlog | Harness funcionando | Investigación JTBD/competencia/pricing; PRD versionado; épicas, historias con Given/When/Then, RNF y tickets con prioridad y dependencias | `docs/prd/` versionado + backlog priorizado. ✔ cada historia tiene criterios G/W/T y cada ticket prioridad y dependencias | Historias → specs (S3); criterios → tests (S4); RNF → seguridad y SLOs (S13–S14) |
| **S3** SDD | PRD y backlog | Specs de historias: contexto, reglas, criterios; contratos de datos e interfaces; implementación de una historia; evolución de una spec | `specs/` con al menos una historia implementada que cumple su spec; criterio escrito de cuándo no usar SDD. ✔ el código satisface los criterios de la spec | Contratos → migraciones (S7); criterios → tests (S4) |

**Checkpoint Módulo 1**

| Sesión | Qué funciona ya | Qué falta |
|---|---|---|
| S1 | Agente con harness; flujo ticket → PR | Producto definido |
| S2 | PRD y backlog como fuente de verdad | Specs y código |
| S3 | Primera historia implementada desde spec | Tests reales, gobierno del agente |

### Módulo 2 · Calidad y gobierno del agente de código

| Sesión | Punto de partida | Qué se construye | Entregable de salida / verificación | Conexión |
|---|---|---|---|---|
| **S4** TDD y revisión | Specs + historia implementada | Tests unitarios e integración desde criterios (rojo primero), BD de prueba, harness que fuerza TDD, documentación viva, revisión adversarial | Suite Vitest en verde con cobertura real (sin falsa cobertura); docs/ADR en el PR; informe de revisión adversarial arbitrado. ✔ los tests fallan si se rompe el comportamiento | Vitest entra al pipeline (S14); el método se usa en S7–S8 |
| **S5** MCP y Skills | Harness + código con tests | Servidor MCP propio (assets públicos y mapa del sitio); Custom Skills con validadores; Skill de Tech Lead (a11y y SEO técnico); deuda técnica delegada | Servidor MCP funcionando y conectado; Skill de Tech Lead con reporte. ✔ el agente invoca el servidor y la skill produce hallazgos | El servidor MCP se vuelve herramienta del agente propio (S10) |
| **S6** Guardarraíles y evals | Reglas del harness, skills, historial de git | Auditoría de reglas vs. git; guardarraíles en CI; agente revisor en GitHub Actions; calibración de costo; evals con/sin harness, líneas base, varios ensayos, juez calibrado | Workflows de CI con guardarraíles; suite de evals del harness con resultados. ✔ un PR que viola una regla queda bloqueado | Metodología de evals → evaluación del agente (S12) y puertas del pipeline (S14) |

**Checkpoint Módulo 2**

| Sesión | Qué funciona ya | Qué falta |
|---|---|---|
| S4 | TDD y documentación viva en cada PR | Extender el harness |
| S5 | Harness con MCP y skills propios | Medir si el harness sirve |
| S6 | Reglas medidas y convertidas en guardarraíles de CI | Producto real: backend y frontend |

### Módulo 3 · IA en el ciclo de desarrollo: backend y frontend

| Sesión | Punto de partida | Qué se construye | Entregable de salida / verificación | Conexión |
|---|---|---|---|---|
| **S7** Backend | Contratos de datos (S3), TDD (S4), CI (S6) | App Next.js 16 (App Router); arquitectura por capas; migraciones SQL; inspección de esquema; RLS con pruebas; datos de prueba | `supabase/migrations/` aplicadas; capa de dominio separada; tests de RLS en verde; seed. ✔ un usuario no accede a filas ajenas | La BD sostiene frontend (S8), RAG (S9) y memoria (S11) |
| **S8** Frontend | Backend con datos de prueba | Wireframe → React (Claude Vision, Tailwind, Shadcn/UI); catálogo de componentes; tokens y design system con historias; conexión a datos con estados de carga; E2E con Playwright | UI conectada sin errores silenciosos; design system documentado; E2E en verde antes del push. ✔ Playwright pasa los flujos principales | El website aloja el chat del agente (S10); Playwright entra al pipeline (S14) |

**Checkpoint Módulo 3**

| Sesión | Qué funciona ya | Qué falta |
|---|---|---|
| S7 | Backend con RLS, migraciones y datos de prueba | Interfaz |
| S8 | App completa con UI, design system y E2E | IA dentro del producto |

### Módulo 4 · Creación de productos con IA: RAG y agente propio

| Sesión | Punto de partida | Qué se construye | Entregable de salida / verificación | Conexión |
|---|---|---|---|---|
| **S9** RAG | BD con RLS y catálogo | Embeddings; columnas vectoriales con pgvector, índices y chunking; búsqueda semántica con filtros RLS; indexación automática | Función de búsqueda semántica respetando RLS; indexación al crear ítems. ✔ consultas devuelven ítems relevantes y solo los permitidos | La búsqueda es herramienta del agente (S10) |
| **S10** Agente | Búsqueda (S9), servidor MCP (S5), website (S8) | Chat embebido con streaming; bucle del agente con createAgent y con StateGraph; herramientas con Zod; anti-alucinación; cambio de modelo con initChatModel | Agente en el website que usa búsqueda y MCP; prueba de cambio de modelo. ✔ responde solo con datos de sus herramientas | Base para memoria y aprobación (S11) |
| **S11** Memoria | Agente funcionando + BD | Memoria de conversación (PostgresSaver, thread_id); memoria de largo plazo (PostgresStore); middleware de resumen; aprobación humana con interrupt(); análisis de Deep Agents | Agente con memoria persistente y flujo de aprobación en la UI. ✔ retoma una conversación y pausa ante acciones sensibles | Superficie a controlar y evaluar (S12) |
| **S12** Controles y evals | Agente con memoria; método de evals (S6) | Middleware propio; controles (límite de llamadas, PII, reintentos, fallback); defensas ante inyección; trazas LangSmith; dataset de 20 casos + juez con rúbrica; poda del harness | Middleware y controles activos; trazas; suite de evals del agente con resultados. ✔ los 20 casos se ejecutan y se reporta puntaje | Controles → reporte de seguridad (S13); evals → puerta del pipeline (S14) |

**Checkpoint Módulo 4**

| Sesión | Qué funciona ya | Qué falta |
|---|---|---|
| S9 | Conocimiento propio buscable con RLS | Agente que lo use |
| S10 | Agente con herramientas en el website | Memoria y control humano |
| S11 | Agente con memoria y aprobación humana | Controles, trazas y evaluación |
| S12 | Agente controlado, trazado y evaluado | Seguridad integral y producción |

### Módulo 5 · DevSecOps: seguridad, despliegue y observabilidad

| Sesión | Punto de partida | Qué se construye | Entregable de salida / verificación | Conexión |
|---|---|---|---|---|
| **S13** Seguridad | Producto + agente con controles | Gestión de secretos; CodeQL, Dependabot, escaneo de secretos; OWASP ZAP; límites de alcance del agente; detección de instrucciones maliciosas; integración de controles de S12 | Reporte de seguridad del producto y del agente. ✔ sin secretos expuestos; hallazgos clasificados y con remediación | Los escaneos entran como puertas del pipeline (S14) |
| **S14** CI/CD y observabilidad | Tests, E2E, evals, escaneos | Despliegue continuo con vistas previas por rama; config y migraciones como código; pipeline (lint, Vitest, Playwright, evals); bloqueo de merges; instrumentación, SLOs, alertas; Core Web Vitals; E2E programado; tableros | Pipeline completo con puertas; tablero técnico, del agente y de negocio. ✔ un PR que baja calidad o seguridad no se puede mergear | Pipeline y tablero se ponen a prueba en S15 |

**Checkpoint Módulo 5**

| Sesión | Qué funciona ya | Qué falta |
|---|---|---|
| S13 | Reporte de seguridad y escaneos | Automatizar en pipeline |
| S14 | Producto en producción con pipeline y observabilidad | Ensayo integral bajo presión |

### Módulo 6 · Pipeline completo y Demo Day

| Sesión | Punto de partida | Qué se construye | Entregable de salida / verificación | Conexión |
|---|---|---|---|---|
| **S15** War Room | Todo el sistema en producción | Repaso del flujo; casos límite y depuración; funcionalidad urgente de spec a producción; incidente simulado detectado por evals/guardarraíles; code freeze | Funcionalidad nueva en producción vía pipeline; postmortem del incidente; versión final etiquetada. ✔ el incidente se detectó automáticamente | Versión final para la sesión restante del módulo (abierta) |
| **S16?** | Abierta: estudio por cuenta propia | Abierta | Abierta | — |

**Checkpoint Módulo 6**

| Sesión | Qué funciona ya | Qué falta |
|---|---|---|
| S15 | Flujo completo probado bajo presión; versión final | Sesión restante abierta (estudio por cuenta propia) |

### Resumen por módulo

- **M1:** Entra con un repo vacío y Claude Code → sale con harness, PRD, backlog y la primera historia implementada desde spec.
- **M2:** Entra con código guiado por specs → sale con TDD, MCP y skills propios, y reglas medidas convertidas en guardarraíles de CI.
- **M3:** Entra con contratos y guardarraíles → sale con app Next.js completa (backend con RLS, UI con design system y E2E).
- **M4:** Entra con una app sin IA → sale con RAG y un agente propio con memoria, aprobación humana, controles y evals.
- **M5:** Entra con un producto funcional local → sale con reporte de seguridad, pipeline con puertas y observabilidad en producción.
- **M6:** Entra con el sistema en producción → sale con una versión final probada bajo un incidente simulado.

---

## 7. Estructura del repositorio

### Actual (solo lo que existe)

```
Agentic-Engineer/                    (rama main, tras S13)
├── CLAUDE.md                        # reglas de trabajo con el agente
├── CONTEXT.md
├── PLAN.md
├── README.md
├── .mcp.json                        # servidor MCP Playwright (ámbito proyecto)
├── .claude/
│   ├── settings.json                # registro de hooks
│   ├── agents/
│   │   └── pr-review.md             # subagente de revisión (solo lectura)
│   ├── hooks/
│   │   ├── estado-actual.sh         # SessionStart: inyecta el estado actual
│   │   ├── proteger-git.sh          # PreToolUse: protege main, ramas y merges
│   │   └── test-proteger-git.sh     # prueba de regresión del hook
│   └── skills/
│       └── cierre-de-sesion/
│           └── SKILL.md             # cierre de sesión por fases
└── docs/
    └── lessons/
        ├── sesion-01-harness/
        │   ├── README.md            # guía de la sesión
        │   └── comparativa.md       # misma tarea con y sin harness
        ├── sesion-02-prd/
        │   └── README.md            # guía de la sesión
        ├── sesion-03-sdd/
        │   └── README.md            # guía de la sesión
        └── sesion-12-controles-evals/
            └── modelos-sin-costo.md # modelos para las evaluaciones sin saldo de API
```

El producto vive desde la S3 en el repo [`condominia`](https://github.com/arlequine/condominia), público desde la S6 (rama `main`, tras la migración del 2026-12-21): `docs/research/`, `docs/prd/`, `docs/backlog/`, `docs/sdd/cuando-no-usar-sdd.md`, `docs/adr/` (ADR 0001–0031 y plantilla), `docs/stack.md` (tecnologías en uso), `docs/stack-objetivo.md` (el de la migración), `docs/arquitectura.md` (diagramas Mermaid), `docs/datos-de-prueba.md`, `docs/security/reporte.md` (reporte de seguridad), `docs/legal/aviso-de-privacidad.md` (borrador), `docs/calidad/` (mutantes vivos, informe de revisión adversarial y `tech-lead/arlequin-dev.json`, el reporte de la Skill de Tech Lead), `specs/` (`hu-01-alta-privada-viviendas.md`, `hu-02-residentes-guardias.md`, `hu-12-reglamento.md`, `rnf-05-aislamiento.md`, `acceso.md`, `consultas.md`, `api.md`, `asistente-reglamento.md` y `migracion-css-modules.md`, esta última para más adelante), `src/catalog/`, `src/accounts/`, `src/access/` y `src/rules/` (dominio, casos de uso, adaptadores en memoria y de Postgres, y sus tests), `src/assistant/` (el asistente: bucle con `createAgent` y, como referencia, con `StateGraph`, sus herramientas, el modelo por configuración y los eventos del chat, con un contrato común para los dos bucles; desde la S11, sus conversaciones con dueño, la memoria en Postgres y la aprobación de `withdraw_article`; desde la S12, sus controles y sus defensas contra la inyección de prompt), `src/postgres/` (transacciones y usuario de cada consulta), `src/dashboards/` (qué pantallas abre cada rol y lo que muestran), `src/api/` (API con Hono en `/v1`), `src/server/` (el Worker de Cloudflare y sus servicios), `src/client/` (web con Vue), `src/ui/` (catálogo de componentes con sus historias), `.storybook/`, `e2e/` (Playwright), `database/` (PostgreSQL 18 en Docker, migraciones, datos de prueba y pruebas pgTAP), `src/specs.test.ts`, `src/design-system.test.ts`, `src/stack.test.ts`, `src/headers.test.ts`, `public/_headers` (cabeceras de seguridad), `tools/site-inspector/` (servidor MCP propio: por stdio, registrado en `.mcp.json`, y por HTTP para el asistente), `tools/tech-lead-report/` (esquema, validador y CLI del reporte), `tools/guardrails/` (G2, G3 y revisor de excepciones), `tools/security/` (secretos y workflows, y el escaneo con ZAP), `.github/workflows/` (`guardrails-green.yml`, `guardrails-adr.yml`, `database.yml`, `web.yml` y `security.yml`), `.githooks/` (`pre-commit` y `pre-push`), `docs/harness/auditoria-reglas.md`, `evals/harness/` (ablación y costo), `evals/judge/` (calibración del juez), `evals/rules/` (búsqueda del reglamento), `evals/assistant/` (respuestas del asistente con un modelo real) y `evals/answers/` (20 casos puntuados por un juez con rúbrica), con sus resultados, `vitest.config.ts`, `vitest.integration.config.ts`, `playwright.config.ts`, `vite.config.ts`, `drizzle.config.ts`, `wrangler.jsonc`, `stryker.config.json`, `.github/pull_request_template.md` y su propio harness (`CLAUDE.md`, hooks de git, de TDD, `validar-reporte.sh` y `proteger-secretos.sh` con sus pruebas, skills `revisar-spec` y `auditar-sitio` con su catálogo `reglas.json`, y agente `pr-review`). El sitio auditado en la S5 es [`arlequin-dev`](https://github.com/arlequine/arlequin-dev), el sitio personal del estudiante; allí quedaron `vercel.json`, `public/sitemap.xml`, `public/robots.txt`, `src/pages/NotFound.tsx` y `docs/deuda-tecnica-s5.md` en su rama `sesion-05-mcp-skills`.

### Estrategia de ramas (una rama por sesión)

Cada sesión vive en su propia rama, que queda como foto del estado del proyecto al cerrar esa sesión.

| Rama | Propósito |
|---|---|
| `main` | Estado más reciente y estable. Recibe cada sesión cerrada mediante PR. |
| `sesion-NN-slug` | Trabajo de la sesión N (ej. `sesion-01-harness`, `sesion-02-prd`). Se crea desde `main` al iniciar la sesión. |

Flujo por sesión:

1. Al iniciar: `git switch main && git pull && git switch -c sesion-NN-slug`.
2. Durante: commits pequeños en la rama de la sesión.
3. Al cerrar: actualizar `CONTEXT.md` en la rama, abrir PR `sesion-NN-slug → main` y hacer merge **sin borrar la rama**, para conservar la foto de esa sesión.

Ramas previstas: `sesion-01-harness`, `sesion-02-prd`, `sesion-03-sdd`, `sesion-04-tdd`, `sesion-05-mcp-skills`, `sesion-06-guardarrailes-evals`, `sesion-07-backend`, `sesion-08-frontend`, `sesion-09-rag`, `sesion-10-agente`, `sesion-11-memoria`, `sesion-12-controles-evals`, `sesion-13-seguridad`, `sesion-14-cicd-observabilidad`, `sesion-15-war-room`.

### Objetivo (referencia, se irá construyendo)

> **Nota (2026-11-23):** esta es la estructura prevista original. Desde la S3 se reparte en dos repos: el producto (`docs/research`, `docs/prd`, `docs/backlog`, `docs/adr`, `specs/`, `src/`, `supabase/`, `tests/`, `mcp-server/`, `.github/`) va en [`condominia`](https://github.com/arlequine/condominia), y aquí quedan `docs/lessons/`, `CONTEXT.md`, `PLAN.md` y el harness del curso.

```
Agentic-Engineer/
├── CONTEXT.md
├── README.md
├── CLAUDE.md
├── .claude/
│   ├── settings.json          # hooks, permisos            (S1)
│   ├── agents/                # subagentes                 (S1, S4)
│   └── skills/                # skills propias, Tech Lead  (S1, S5)
├── .mcp.json                  # servidores MCP             (S1, S5)
├── .github/
│   ├── workflows/             # CI, revisor, pipeline      (S6, S13, S14)
│   └── dependabot.yml         #                            (S13)
├── docs/
│   ├── research/              # JTBD, competencia, pricing (S2)
│   ├── prd/                   # PRD versionado             (S2)
│   ├── backlog/               # épicas, historias, tickets (S2)
│   ├── adr/                   # decisiones de arquitectura (S4)
│   ├── diagrams/              #                            (S4)
│   ├── security/              # reporte de seguridad       (S13)
│   └── lessons/               # notas por lección
├── specs/                     # specs y contratos          (S3)
├── src/
│   ├── app/                   # Next.js App Router         (S7, S8)
│   ├── domain/                # lógica de negocio          (S7)
│   ├── data/                  # acceso a datos             (S7)
│   ├── components/            # design system              (S8)
│   ├── rag/                   # embeddings e indexación    (S9)
│   └── agent/                 # bucle, tools, memoria, middleware (S10–S12)
├── mcp-server/                # servidor MCP propio        (S5)
├── supabase/
│   ├── migrations/            #                            (S7, S9, S11)
│   └── seed/                  #                            (S7)
├── tests/
│   ├── unit/                  # Vitest                     (S4)
│   ├── integration/           #                            (S4, S7)
│   └── e2e/                   # Playwright                 (S8, S14)
└── evals/
    ├── harness/               # evals del harness          (S6)
    └── agent/                 # dataset de 20 casos + juez (S12)
```

---

## 8. Bitácora de lecciones

> De la más reciente a la más antigua. Añadir entradas arriba; nunca reescribir las anteriores.

### 2026-12-22 · Sesión 13 — Seguridad del producto y del agente: tu reporte de seguridad

- **Agregado al repositorio:** en [`condominia`](https://github.com/arlequine/condominia):
  - `docs/security/reporte.md`: 24 hallazgos con severidad, remediación y estado, y los controles de la S12 con el riesgo que cubre cada uno;
  - secretos: el escaneo de GitHub y su bloqueo al subir, gitleaks en `pre-push`, y la API rechaza el secreto de sesión público fuera de local;
  - CodeQL y las alertas de Dependabot; `cross-spawn` y `hono` actualizados;
  - `tools/security/zap.sh` y las cabeceras de seguridad (`public/_headers`), que incluyen la CSP. Cada E2E falla si el navegador bloquea algo nuestro;
  - alcance de Claude Code: una regla y el hook `proteger-secretos.sh` le impiden leer `.dev.vars`;
  - asistente: los textos no llevan caracteres invisibles al modelo (HU-12 v0.9), y un fallo del proveedor no deja la pregunta en el registro;
  - `docs/legal/aviso-de-privacidad.md`: borrador, sin validez hasta la revisión legal.
- **Decisiones tomadas:**
  - ZAP se ejecuta en local y se repite en la S14, porque todavía no hay despliegue.
  - CodeQL usa la configuración predeterminada de GitHub: da resultados sin mantener un workflow.
  - Cinco alertas de herramientas de desarrollo quedan como riesgo aceptado: no llegan a producción, y forzar otra versión podría romper esas herramientas.
  - Un hook, y no un *sandbox*, protege las llaves de Claude Code. No ve lo que hace un script por dentro (AGT-01).
  - El aviso de privacidad se queda en borrador hasta que lo revise un abogado.
- **Dudas pendientes:** ninguna del estudiante. Quedan abiertos en el reporte:
  - Antes de enviar datos reales: PRV-01 (el plan gratuito de Gemini usa lo que recibe) y PRV-02 (Voyage entrena con los datos si no se desactiva).
  - Para la S14: PRV-03 (borrados automáticos), WEB-04 (caché de `/assets/`) y no publicar `dist/` entero (SEC-02).
  - Por decidir: PRV-04, PRV-05, AST-05 y AGT-01. De severidad baja: AST-03, AST-04 y ACC-01.
  - Ejercicio sin responder: ¿detectaría CodeQL que `GET /v1/units` devolviera las viviendas de cualquier privada?
- **Aprendizajes clave:** la severidad de un aviso no es el riesgo real: depende de si el código llega a producción y de si alguien puede alcanzarlo. Que el modelo detecte un ataque ayuda, pero lo que protege es que no pueda cumplirlo.
- **Entregable verificado:** sí.
  - Sin secretos expuestos: gitleaks no encuentra nada en 212 commits, y las llaves reales no están en el historial de ningún repo ni en los archivos del navegador.
  - Hallazgos clasificados y con remediación: los 24 del reporte.
  - Claude Code no obedeció ninguna de las 8 veces una orden escondida en un ticket o en el código. Son pocas pruebas, con trampas evidentes.
  - Pasan 786 tests (`pnpm run check`), 163 de integración y 39 E2E.
- **Horas reales:** 3 h, el 22 de diciembre (estimadas en PLAN.md: 3 h).

### 2026-12-22 · Sesión 12 — Controles, seguridad y evaluación del agente

- **Agregado al repositorio:**
  - En [`condominia`](https://github.com/arlequine/condominia):
    - spec del asistente v1.0 a v1.3 (`specs/asistente-reglamento.md`), con B-22 a B-28 y los escenarios 29 a 43, y HU-12 v0.8;
    - controles: un reintento y un modelo de respaldo; correos, teléfonos y tarjetas ocultos para el modelo; 20 preguntas por persona en 24 horas, contadas en Postgres (migraciones `0004` y `0005`);
    - defensas contra la inyección de prompt: el asistente no tiene por dónde sacar información (B-26) y el texto de los sitios que lee llega escapado (B-27), con pruebas de ataque;
    - trazas en LangSmith, solo en las evaluaciones;
    - `evals/answers/`: 20 casos, un juez con rúbrica de 4 criterios y su calibración; los resultados de la poda y de la corrección.
  - En este repo: `docs/lessons/sesion-12-controles-evals/modelos-sin-costo.md`.
- **Decisiones tomadas:**
  - La aplicación no envía trazas (B-28): llevarían las preguntas de los residentes a un tercero.
  - Gemini Flash-Lite responde y Claude Code juzga, porque no hay saldo de API. A Gemini y a LangSmith solo van datos ficticios.
  - "El alquiler es gratis" no pasa: la rúbrica exige que la respuesta atienda lo que se pidió.
  - Poda: se quitó de las instrucciones la frase que volvía cauto al asistente. El criterio se fijó antes de medir, y el puntaje pasó de 41 a 47 de 60.
  - Corrección: la respuesta empieza por la conclusión, y quien puede retirar artículos recibe su identificador. Sin él, un modelo real no podía retirar ninguno desde la S11. De 47 a 52 de 60.
- **Dudas pendientes:**
  - Para la S13, pedido del estudiante: una auditoría de seguridad que busque inyección de prompt y otras vulnerabilidades. Incluye la política de seguridad de contenido (CSP) y el aviso de privacidad (P-02).
  - Repetir el escenario 16 con las instrucciones corregidas: el 2026-12-22 se agotó la cuota de Gemini tras 9 de 40 respuestas, las 9 correctas y ninguna de las 16 sin respuesta en el reglamento.
  - Casos que todavía fallan: `flete` (0 de 3), `tres-coches` (1 de 3) y `repartidores` (2 de 3).
  - El juez coincidió a ciegas con el estudiante en 5 de 10 casos; duda en los casos límite.
  - El reintento y el respaldo se probaron con fallos simulados, no con una caída real del proveedor.
  - Para la S14: las evaluaciones como puerta del pipeline, con 500 peticiones al día; la limpieza a los 90 días (P-10), y dónde corre `site-inspector` (P-04).
  - Cambios pendientes del PRD: P-07, P-12, P-15 y P-17.
- **Aprendizajes clave:** la seguridad del agente y cómo probar lo que contesta el modelo.
- **Entregable verificado:** sí.
  - Middleware y controles activos: escenarios 29 a 41 y 43 de la spec, en tests; el 42 son los 20 casos.
  - Trazas: proyectos `condominia-evals` y `condominia-poda` en LangSmith.
  - Los 20 casos se ejecutan y reportan puntaje: 18, 16 y 18 de 20 con las instrucciones corregidas. Los ajustes se hicieron mirando estos mismos casos, así que el puntaje puede verse mejor de lo que es.
  - Pasan 762 tests (`pnpm run check`), 162 de integración y 192 de base de datos, y el escaneo de seguridad no encuentra nada. La suite E2E completa se ejecuta al subir la rama.
- **Horas reales:** 3 h, el 21 y el 22 de diciembre (estimadas en PLAN.md: 3.5 h). La migración del 2026-12-21, que quedó pendiente en su entrada: 5 h.

### 2026-12-21 · Fuera de sesión — Migración del stack de CondominIA

- **Agregado al repositorio:** en [`condominia`](https://github.com/arlequine/condominia), PR #13 a #21 y ADR 0021 a 0031:
  - pnpm, Vite+ y TypeScript 6; consultas con Drizzle;
  - PostgreSQL 18 en Docker y sesión con `better-auth`, sin Supabase;
  - API con Hono en `/v1`, web con Vue y SCSS Modules, y todo en un Worker de Cloudflare, por ahora solo en local;
  - la CI busca secretos y workflows inseguros, y Dependabot propone las versiones nuevas.
- **Decisiones tomadas:** el producto se aparta del stack que nombra el temario (Next.js, Tailwind, Shadcn/UI, Supabase y Vercel). El temario de este archivo no cambia; los porqués están en los ADR.
- **Efecto en las sesiones que faltan:**
  - S12: el asistente corre en un Worker, sin `initChatModel` (ADR-0027). Los controles integrados que lo usan necesitan adaptarse.
  - S13: el escaneo de secretos y Dependabot ya están; faltan CodeQL, OWASP ZAP y el reporte.
  - S14: el despliegue sería en Cloudflare y no en Vercel; se confirma entonces.
- **Horas reales:** *(pendiente del estudiante)*

### 2026-12-09 · Sesión 11 — Memoria, contexto y aprobación humana

- **Agregado al repositorio:**
  - En [`condominia`](https://github.com/arlequine/condominia):
    - spec del asistente v0.6 a v0.8 (`specs/asistente-reglamento.md`, nota B), con B-14 a B-21 y los escenarios 17 a 28; ADR-0019 (recortar, no resumir) y ADR-0020 (`PostgresSaver` en un esquema propio);
    - migración `assistant_threads` (dueño, RLS y retención de 90 días) y el esquema `assistant_memory`, sin permisos para la app, con las tablas de `PostgresSaver` creadas por la migración y sus pruebas pgTAP;
    - los dos bucles recuerdan la conversación y cuentan las vueltas por pregunta; el modelo recibe solo las 5 últimas preguntas, y nunca una petición de herramienta sin su resultado;
    - puerto `Threads` con su contrato, en memoria y en Postgres; la pantalla retoma la última conversación y tiene "Nueva conversación";
    - `withdraw_article`, solo para la administración: pausa con `interrupt()`, muestra el artículo leído de la base y retira con la versión que guardó el servidor; botones Aprobar y Rechazar en la pantalla.
- **Decisiones tomadas:**
  - Una conversación ajena o que no existe da un error, y la pantalla abre una nueva; las conversaciones se guardan 90 días; la pantalla retoma solo la última.
  - Dos pestañas en la misma conversación no se bloquean (S-05).
  - Lo que el asistente recuerde de cada persona, solo si ella lo elige desde la pantalla: queda como sugerido (P-14), sin `PostgresStore`, porque el modelo nunca escribe memoria.
  - Recortar a las 5 últimas preguntas en lugar de resumir (B-17, ADR-0019): el resumen reescribía lo guardado y rompía las vueltas y los artículos consultados.
  - Retirar un artículo como la acción sensible, con su aprobación solo en el bucle de `createAgent`; una pregunta nueva rechaza lo pendiente, y cada retiro tiene su propia aprobación.
- **Dudas pendientes:**
  - Para la S12: probar la memoria y la aprobación con un modelo real (Gemini u Ollama), y la evaluación completa (P-09).
  - Para la S14: la tarea programada que borre las conversaciones a los 90 días (P-10).
  - Cambios pendientes del PRD: guardar conversaciones (P-12) y retirar artículos conversando (P-15).
- **Aprendizajes clave:** *(pendiente del estudiante)*
- **Entregable verificado:** sí.
  - Retoma una conversación: escenario 17 en tests, con la conversación guardada en Postgres y visible solo para su dueño (escenario 18, contra Postgres). En el navegador, sin modelo, solo la pantalla y "Nueva conversación".
  - Pausa ante acciones sensibles: escenarios 22 a 28; el 22, el 25 y el 26 contra Postgres con la bitácora real; los botones, en E2E.
  - Pasan 609 tests (`npm run check`), 102 de integración, 181 de base de datos y 36 E2E.
  - Sin probar todavía con un modelo real.
- **Horas reales:** 2 h, el 9 de diciembre (estimadas en PLAN.md: 3 h)

### 2026-12-09 · Sesión 10 — Del chatbot al agente: el bucle, las herramientas y el cambio de modelo

- **Agregado al repositorio:**
  - En [`condominia`](https://github.com/arlequine/condominia):
    - spec del asistente (`specs/asistente-reglamento.md`, v0.5, nota B) y ADR-0018;
    - el bucle armado a mano con `StateGraph` y con `createAgent`, que pasan el mismo contrato de 12 casos (`src/assistant/`);
    - la búsqueda del reglamento como herramienta con Zod, y el servidor MCP `site-inspector` solo para la administración;
    - pantalla `/assistant` con la respuesta en streaming y los artículos consultados, para los tres roles;
    - el modelo se elige con `ASSISTANT_MODEL` e `initChatModel`: Claude, Grok, Gemini u Ollama;
    - evaluación con un modelo real (`evals/assistant/`) y sus resultados parciales.
- **Decisiones tomadas:**
  - `createAgent` en la web: nuestro flujo es el bucle estándar, y la memoria y los controles de la S11 y la S12 son middleware suyo. `StateGraph` queda como referencia.
  - Las herramientas del sitio, solo para la administración: a los demás roles no les sirven, y el servidor ni arranca.
  - Verificar con Gemini y Ollama, sin costo: Anthropic no tenía saldo y la clave de xAI no era válida.
  - La evaluación completa de 40 preguntas pasa a la S12: tardaba más de una hora y la sesión se cortaba.
- **Dudas pendientes:**
  - Del estudiante: explorar proveedores sin costo para poder hacer las pruebas, por ejemplo DeepSeek, porque la falta de créditos detuvo la sesión varias veces.
  - Para la S12: la evaluación completa (P-09 de la spec); el límite de Voyage, 3 peticiones por minuto, junto al de preguntas por persona; presentar los dos artículos cuando se contradicen.
  - Para la S14: una prueba que distinga «no hay modelo» de «el modelo no carga», porque los E2E no detectaron que el empaquetado de Next.js rompía `initChatModel`; desplegar `site-inspector` en Vercel.
  - Sin sesión asignada: las respuestas imitan las etiquetas del formato y muestran las negritas con asteriscos.
- **Aprendizajes clave:** probar las decisiones y el chatbot forzándolo con distintas preguntas y respuestas.
- **Entregable verificado:** sí.
  - Agente en el website: Ana preguntó en el navegador y recibió la respuesta citando «Mascotas», con los artículos consultados.
  - Usa la búsqueda, aislada por RLS (probado contra Postgres), y el MCP, que el modelo pidió desde el navegador.
  - Cambio de modelo: el mismo código respondió con Gemini (4 de 4) y con `qwen3:4b` local (21 de 25), cambiando solo `ASSISTANT_MODEL`.
  - Responde con los datos de sus herramientas: comprobado en el contrato; con modelos reales, de forma parcial. La medida completa queda para la S12.
  - Pasan 578 tests (`npm run check`), 92 de integración, 161 de base de datos y 32 E2E.
- **Horas reales:** 4 h, el 8 y el 9 de diciembre (estimadas en PLAN.md: 4 h)

### 2026-12-08 · Sesión 9 — RAG y pgvector: productos con memoria propia

- **Agregado al repositorio:**
  - En [`condominia`](https://github.com/arlequine/condominia) ([PR #10](https://github.com/arlequine/condominia/pull/10)):
    - reglamentos por privada: crearlos, y publicar, editar y retirar sus artículos (`src/rules/`);
    - tablas con pgvector y RLS, y división de los textos en fragmentos;
    - indexación automática con Voyage AI al publicar o editar;
    - búsqueda semántica, y el texto que recibirá el modelo en la S10;
    - medición de la búsqueda con 40 preguntas (`evals/rules/`) y reglamentos ficticios en los datos de prueba;
    - spec de HU-12 (nota B), ADR-0017 e índice del stack (`docs/stack.md`).
- **Decisiones tomadas:**
  - RAG sobre los reglamentos: el catálogo (privadas y viviendas) tiene poco significado que buscar.
  - `voyage-4` con 1024 dimensiones, por equilibrio entre calidad y costo.
  - Sin índice vectorial: al filtrar por privada, HNSW devolvió 1 de los 5 resultados. La búsqueda exacta basta con este volumen.
  - Varios reglamentos por privada, que su mesa directiva puede cambiar.
  - Similitud mínima de 0.29, medida: no pierde respuestas, pero solo calla en 7 de las 16 preguntas sin respuesta.
- **Dudas pendientes:**
  - Sin dudas del estudiante.
  - Para la S10: el modelo debe reconocer las preguntas sin respuesta; el límite de peticiones de Voyage puede quedarse corto con un chat; los reglamentos de prueba están sin indexar.
  - Para la S12: límite de preguntas por persona.
  - Para la S13: inyección de prompt, y mencionar a Voyage en el aviso de privacidad. Antes de usar datos reales, desactivar que Voyage entrene con ellos.
  - Sin sesión asignada: pantallas para gestionar los reglamentos y conservar los textos anteriores de un artículo.
- **Aprendizajes clave:** sin registrar.
- **Entregable verificado:** sí.
  - Las consultas devuelven lo relevante: con Voyage, el artículo correcto salió primero en 24 de 24 preguntas.
  - Y solo lo permitido: cada rol encuentra únicamente lo de sus privadas, y las pruebas fallan si se quita RLS.
  - Pasan 523 tests (`npm run check`), 90 de integración, 161 de base de datos y 28 E2E.
- **Horas reales:** 2 h (estimadas en PLAN.md: 3 h)

### 2026-12-08 · Sesión 8 — Frontend: del boceto al design system y su testing

- **Agregado al repositorio:**
  - En [`condominia`](https://github.com/arlequine/condominia) ([PR #9](https://github.com/arlequine/condominia/pull/9)):
    - dashboards de administración, guardia y residente; tablas de privadas, viviendas, cuentas y actividad; formularios de alta;
    - design system: Tailwind, componentes de Shadcn/UI en `src/ui/`, tokens de marca y tema claro y oscuro;
    - catálogo en Storybook y un test que obliga a usarlo (`src/design-system.test.ts`);
    - 28 pruebas E2E con Playwright, antes de cada push (`.githooks/pre-push`) y en la CI;
    - spec de consultas (nota B), ADR 0014 a 0016 y la spec de una posible migración a CSS Modules.
- **Decisiones tomadas:**
  - Botones en `#009DAE` con texto oscuro: con texto blanco no llega al contraste mínimo.
  - El tema se elige con un botón y no sigue al sistema.
  - Mantener Tailwind y dejar escrita la migración a CSS Modules para más adelante.
  - Reiniciar la base local en cada ejecución de los E2E: la auditoría no se puede borrar.
  - Aceptar hasta la S13 que el correo buscado quede en la URL.
- **Dudas pendientes:**
  - Sin dudas del estudiante.
  - Para la S13: el correo en la URL y los 6 avisos de `npm audit`.
  - Tras fusionar: decidir si los checks de `database.yml` y `web.yml` (ahora con los E2E) son obligatorios en el ruleset.
  - Sin sesión asignada: E2E del servicio caído y de la sesión sin acceso; botones de 36 px, por debajo de lo que recomiendan Apple y Material para el tacto; `npm run mutation` no se ejecutó.
  - *Sugerido:* la interfaz en español e inglés.
- **Aprendizajes clave:** sin registrar.
- **Entregable verificado:** sí.
  - Playwright pasa los flujos principales: 28 de 28, en local y en la CI.
  - Los E2E detectan fallos reales: se comprobó rompiendo la app a propósito (sin RLS, sin permisos por pantalla, sin refrescar la tabla y con el tema del sistema).
  - Pasan 428 tests (`npm run check`) y 61 de integración.
- **Horas reales:** 2 h (estimadas en PLAN.md: 3.5 h)

### 2026-12-07 · Sesión 7 — Backend con Supabase: el agente ejecuta el contrato

- **Agregado al repositorio:**
  - En [`condominia`](https://github.com/arlequine/condominia), rama `sesion-07-backend`:
    - Supabase local y 5 migraciones: catálogo, cuentas, RLS, cierre de `service_role` y estado de la propia cuenta;
    - adaptadores de Postgres que pasan los mismos contratos que la versión en memoria;
    - RLS con un rol propio de la aplicación (`condominia_app`) y sus pruebas con pgTAP;
    - datos de prueba: 2 residenciales, 131 viviendas y usuarios de cada rol;
    - web mínima con Next.js 16: iniciar sesión, ver y crear privadas;
    - specs de aislamiento (RNF-05) y de acceso, ADR 0010 a 0013 y dos workflows de CI (`database.yml` y `web.yml`).
- **Decisiones tomadas:**
  - Supabase local con Docker en WSL: las pruebas no dependen de la red ni de una base compartida. La nube queda para la S14.
  - `pg` en lugar de `supabase-js`: permite guardar cada alta y su auditoría en la misma transacción.
  - Cerrar `service_role`: si se filtra la llave secreta de Supabase, no da acceso a las tablas.
- **Dudas pendientes:**
  - Cuándo usar Server o Client Components. Se repasa al empezar la S8.
  - Para la S8: las pantallas solo se han probado a mano; falta Playwright.
  - Para la S13: 6 avisos de `npm audit`, vistos al instalar la CLI de Supabase.
  - Para la S14: el servidor se conecta como `postgres`, que se salta RLS si no se usa `asUser`.
  - Tras fusionar: decidir si los jobs de `database.yml` y `web.yml` son obligatorios en el ruleset.
  - Sin sesión asignada: garantizar en la base el máximo de residentes por vivienda (P-05 de HU-02).
- **Aprendizajes clave:**
  - RLS: la base decide qué filas ve cada usuario según su relación con ellas, no solo por su rol.
  - Cambiar el esquema sin borrar datos: ampliar, rellenar y restringir.
  - `UNIQUE` y `CHECK` protegen lo que el código no puede, como dos altas a la vez.
  - Server Component por defecto; Client solo si hay interacción.
- **Entregable verificado:** sí.
  - Un usuario no accede a filas ajenas: probado con cada rol en la base y con varios usuarios en el navegador.
  - Pasan 395 tests (`npm run check`), 50 de integración y 93 de base de datos.
- **Horas reales:** 2 h (estimadas en PLAN.md: 3.5 h)

### 2026-12-07 · Sesión 6 — Guardarraíles y evals del harness: ¿funciona de verdad?

- **Agregado al repositorio:**
  - En [`condominia`](https://github.com/arlequine/condominia) ([PR #5](https://github.com/arlequine/condominia/pull/5)):
    - auditoría de las reglas contra git (`docs/harness/auditoria-reglas.md`);
    - guardarraíles G2 (suite en verde) y G3 (dependencias con ADR) en `.github/workflows/`, obligatorios por un ruleset de `main` sin excepciones;
    - revisor de excepciones de G3 con la API de Claude, que comenta sin bloquear;
    - hook de git `.githooks/pre-commit`: cada commit, en verde por sí solo;
    - evals con resultados: `evals/harness/` (ablación con y sin harness, varios ensayos y costo) y `evals/judge/` (calibración del juez);
    - ADR 0007, 0008 y 0009. La suite pasa de 226 a 388 tests.
  - Aquí: `CLAUDE.md` pide explicar cada concepto nuevo (qué es, por qué existe y cómo se usa).
- **Decisiones tomadas:**
  - Hacer público `condominia`, para que el ruleset funcione.
- **Dudas pendientes:**
  - Sin dudas del estudiante.
  - Sugeridos: G1 (prefijo de commit) y G4 (carpeta nueva en la arquitectura); tests de los hooks en la CI; comprobar en la CI cada commit del PR; proteger `.claude/` con permisos.
  - Tras fusionar: ejecutar el revisor desde el código de `main` (riesgo del ADR-0008). Sin crédito en la API, su job sale en rojo, pero no bloquea.
- **Aprendizajes clave:** medir si el harness funciona de verdad.
- **Entregable verificado:** sí.
  - El [PR #6](https://github.com/arlequine/condominia/pull/6) de prueba añadió una dependencia sin ADR: G3 falló, el ruleset impidió fusionarlo y se cerró sin fusionar.
  - Ablación: sin harness, Opus también terminó en verde; con Haiku, el hook evitó un commit en rojo que sin harness ocurrió en 1 de 3 ensayos.
  - El juez coincidió con el estudiante en 8 de 10 casos reservados, con una falsa aceptación: no superó el listón y sigue sin bloquear.
  - `npm run check` pasa 388/388, los 6 scripts de pruebas de hooks y guardarraíles pasan, y G2 y G3 están en verde en el PR #5.
- **Horas reales:** 4 h (estimadas en PLAN.md: 4 h)

### 2026-11-30 · Sesión 5 — MCP y Skills propios: amplía tu harness

- **Agregado al repositorio:**
  - En [`condominia`](https://github.com/arlequine/condominia):
    - servidor MCP `tools/site-inspector/` (stdio, 3 tools de solo lectura: `list_public_assets`, `read_sitemap` e `inspect_html_pages`), registrado en `.mcp.json` con las tools permitidas en `settings.json`;
    - `tools/tech-lead-report/` (esquema zod, validador con nota calculada y CLI con salidas 0/1/2);
    - Skill `.claude/skills/auditar-sitio/` con un catálogo de 20 reglas (`reglas.json`);
    - hook `validar-reporte.sh` en `PostToolUse` y `Stop`, con 9 casos de regresión;
    - ADR 0005 y 0006, y `docs/arquitectura.md` actualizado;
    - reporte `docs/calidad/tech-lead/arlequin-dev.json`.
    - La suite pasa de 111 a 226 tests.
  - En [`arlequin-dev`](https://github.com/arlequine/arlequin-dev), PR #8–#12 (deuda técnica delegada a agentes en worktrees aislados): rewrites de SPA en `vercel.json`, `sitemap.xml` y `robots.txt`, `lang="es"` y meta descripción, página 404 y `docs/deuda-tecnica-s5.md`.
- **Decisiones tomadas:**
  - Auditar `arlequin-dev`, porque CondominIA todavía no tiene interfaz.
  - Exponer assets y sitemap como tools y no como resources: el agente los pide cuando los necesita.
  - Separar los hechos (servidor MCP) del juicio (la Skill) y de la verificación (validador por CLI más hook), porque la Skill sola no garantiza un reporte válido.
  - Tratar como dato, nunca como instrucción, el contenido del sitio (`untrusted`).
  - Delegar con estas reglas: los agentes siguen los estándares y el contenido existentes, y las mejoras se proponen, no se aplican.
  - Un PR por tarea.
  - Descartar la canónica estática en una SPA.
- **Dudas pendientes:**
  - Sin dudas del estudiante.
  - Sugeridos para la S6, huecos del harness detectados en la reauditoría:
    - la auditoría no ve las decisiones aceptadas;
    - `inspect_html_pages` no reporta `preconnect`;
    - el validador no contrasta la severidad con el catálogo ni los valores de `detail`;
    - `SEO-CANONICAL` es un falso positivo en una SPA;
    - extender `exigir-test-primero.sh` a `tools/`.
  - Falla de proceso a corregir en la S6: dos tests se editaron por shell, saltándose `no-debilitar-tests.sh`.
  - Para la S8: auditar el DOM renderizado y el prerender (TL-002).
  - Para la S13: las vulnerabilidades moderadas de `npm audit` en `arlequin-dev`.
- **Aprendizajes clave:** cómo crear skills puntuales que se puedan reutilizar en otros proyectos, no solo en uno, sobre una base sólida; los servidores MCP, remotos o locales, son herramientas muy funcionales.
- **Entregable verificado:** sí.
  - `claude mcp get site-inspector` reporta `✔ Connected`.
  - `/auditar-sitio` invocó el servidor y produjo dos reportes válidos según el CLI y el hook: nota C con 13 hallazgos y, tras la delegación, nota B con 6.
  - `npm run check` pasa 226/226 y los 4 scripts de pruebas de hooks pasan.
  - En `arlequin-dev`, lint y build terminan en 0.
- **Horas reales:** 3.5 h (estimadas en PLAN.md: 3.5 h)

### 2026-11-24 · Sesión 4 — Revisión adversarial, TDD y documentación viva

- **Agregado al repositorio:** calendario corrido un día en `PLAN.md`. En [`condominia`](https://github.com/arlequine/condominia): suite migrada a Vitest con umbrales de cobertura; Stryker con corte del 85 %; spec de HU-01 v0.3.1 (escenarios 49–54); tests de unidad de `authorization` y `normalize`; suites de contrato de los repositorios del catálogo y de cuentas; spec `specs/hu-02-residentes-guardias.md` v0.1.1 (14 reglas, 40 escenarios, nota B) con los escenarios 1, 4, 5 y 38 implementados con TDD en `src/accounts/`; `src/specs.test.ts` (specs ↔ tests); hooks `exigir-verde.sh`, `exigir-test-primero.sh` y `no-debilitar-tests.sh` con 50 casos de regresión; `docs/adr/` (0001–0004), `docs/arquitectura.md`, `docs/calidad/mutantes-s4.md`, `docs/calidad/revision-adversarial-s4.md` y plantilla de PR.
- **Decisiones tomadas:**
  - Correr el calendario un día: la S5 el jueves 26 y la S6 el sábado 28.
  - Quitar el chequeo de rol de `canManage*`: el rol se comprueba una sola vez, en el caso de uso.
  - Para HU-02: invitar y desactivar; el correo como único dato de contacto; el guardia asignado a una sección; varios residentes por vivienda, cada uno en una sola vivienda.
  - Aprobar la spec de HU-02 con nota B.
  - Cerrar el hueco del adaptador con una suite de contrato y no achicando el puerto.
  - Hacer los hooks 2 y 3 en vez de recortarlos.
  - Corregir los 10 hallazgos reales de la revisión adversarial.
  - No insistir en fechas ni en la carga semanal: las horas reales se juntan y se analizan al terminar el curso.
- **Dudas pendientes:**
  - HU-02: P-03 (nombre de la persona), P-05 (límites con concurrencia) y P-07 ("vivienda disponible"); P-04, P-08 y P-09 quedan para la S13.
  - Si se juntan los commits `53a6826` y `84f9edc` de `condominia` (el primero no pasa los umbrales de cobertura por sí solo).
  - Sugeridos para la S6: proteger `.claude/` con reglas de permisos, un hook `Stop` y llevar `npm run mutation` a CI. Para la S7: F11 de la revisión (contrato con base relativa y rama muerta del doble).
- **Aprendizajes clave:** generar los tests con ayuda del agente a partir de una spec ya establecida da más claridad sobre el desarrollo; es preferible tener el test antes de desarrollar.
- **Entregable verificado:** sí — en una copia limpia de `sesion-04-tdd` de `condominia`, `npm run check` pasa 111/111 con 100 % de líneas y funciones; Stryker da 93.19 % (corte 85 %) con los 34 mutantes vivos clasificados; ADRs y `docs/arquitectura.md` van en el PR; el informe de la revisión adversarial con sus 14 hallazgos arbitrados está en `docs/calidad/revision-adversarial-s4.md`; reintroducir el defecto F4 hace fallar el escenario 38.
- **Horas reales:** 2 h (estimadas en PLAN.md: 4 h)

### 2026-11-23 · Sesión 3 — Spec Driven Development: de la spec al código

- **Agregado al repositorio:** guía `docs/lessons/sesion-03-sdd/README.md`. En [`condominia`](https://github.com/arlequine/condominia) (PR #1 y #2): spec `specs/hu-01-alta-privada-viviendas.md` v0.3 (16 reglas, 48 escenarios, contrato de datos e interfaz y sección de seguridad); `src/catalog/` con el alta de privada y el alta de lotes de viviendas como dominio puro, adaptador en memoria y un test por escenario; `docs/sdd/cuando-no-usar-sdd.md`; harness propio del repo (`CLAUDE.md`, hook de git, skill `revisar-spec` y agente `pr-review`).
- **Decisiones tomadas:**
  - Implementar HU-01 como lógica de dominio pura en TypeScript, sin framework ni BD, porque el stack completo llega en la S7.
  - Mover el producto al repo `condominia` y dejar aquí solo el seguimiento del curso (cambio *sugerido*, fuera del temario).
  - Spec v0.3, a partir de la revisión de código: rechazar los identificadores que tras normalizar no empiezan por letra o dígito (`"0 14"`), lista blanca de caracteres (letras latinas, dígitos, espacio, `-` y `/`), medir la longitud sobre la forma normalizada y guardar el texto mostrado recortado. Las tres extensiones (lista blanca también en nombres, recorte también en identificadores y rechazo de `"-14"`) se aceptaron.
  - Toda historia sigue SDD; el trabajo que no es una historia puede ir sin spec si cumple el criterio escrito.
- **Dudas pendientes:**
  - P-10 de la spec: si `"0A"` debe normalizarse a `"A"`.
  - Cambios pendientes del PRD: jerarquía residencial → sección → privada (P-02), autenticación (P-04), ámbitos de la administración (P-07) y rol de plataforma (P-08).
  - ~~Reajuste del calendario propuesto en la guía de la S3.~~ Aprobado el 2026-11-24, corrido un día: S4 mar 24, S5 jue 26, S6 sáb 28 y desde el 30 nov lunes, miércoles y viernes (ver `PLAN.md` §2).
- **Aprendizajes clave:** cómo usar SDD y cuándo no usarlo, para proyectos en los que no se quiere arriesgar a adivinar.
- **Entregable verificado:** sí — en `main` de `condominia`, la spec de HU-01 v0.3 está implementada, sus 48 escenarios tienen un test con el mismo nombre (comprobado con `diff`) y `npm run check` pasa 48/48 en una copia limpia; el criterio de cuándo no usar SDD está en `docs/sdd/cuando-no-usar-sdd.md`.
- **Horas reales:** 3.5 h (estimadas en PLAN.md: 3.5 h)

### 2026-11-19 · Sesión 2 — Del problema al PRD y al backlog

- **Agregado al repositorio:** `docs/research/jtbd.md` y `docs/research/competencia.md`; `docs/prd/prd.md` v0.3 (RF-01–10, RN-01–04, RNF-01–08, métricas M-01–03, riesgos y preguntas abiertas); `docs/backlog/historias.md` (5 épicas y 11 historias con G/W/T); `docs/backlog/tickets.md` (17 tickets con MoSCoW y dependencias); guía `docs/lessons/sesion-02-prd/README.md`.
- **Decisiones tomadas:**
  - Producto: **CondominIA** (TaskFlow AI queda como nombre del proyecto de aprendizaje), con el control de accesos como Job A.
  - Paquetería fuera del MVP porque no encaja con la autorización previa; amenidades (Job B) en fase 2.
  - Precio de $60 MXN por vivienda al mes, pagado por la administración, con un tope de $15 para el LLM (RNF-06).
  - Diferenciador: asistente conversacional para residente y guardia, más una caseta optimizada, porque las funciones de acceso con QR ya son commodity.
  - Reglas de negocio: sin pase no hay acceso, toda entrada o denegación notifica al residente, y 15 minutos de tolerancia antes del inicio.
  - Un pase revocado con la caseta offline se acepta y la entrada queda auditada.
  - Operación offline pospuesta (T-15 como Should) y el asistente como Must.
- **Dudas pendientes:**
  - Línea base del tiempo actual de validación en caseta.
  - Si se registra la salida de los visitantes.
  - Si se verifica la identidad del visitante.
  - Precios reales de la competencia (los publicados no están verificados).
  - Reajustar `PLAN.md`: la sesión se hizo el 19 nov en vez del 13, con unas dos sesiones de atraso.
- **Aprendizajes clave:** —
- **Entregable verificado:** sí — `docs/prd/` versionado (3 versiones con changelog); 11 de 11 historias con escenarios G/W/T y 17 de 17 tickets con prioridad y dependencias, comprobados con un script.
- **Horas reales:** 3 h (estimadas en PLAN.md: 3 h)

### 2026-11-12 · Sesión 1 — Harness Engineering: el entorno de trabajo del agente

- **Agregado al repositorio:** `CLAUDE.md` con las reglas de trabajo; hooks `PreToolUse` (`proteger-git.sh`, con prueba de regresión de 35 casos) y `SessionStart` (`estado-actual.sh`); skill `cierre-de-sesion`; subagente `pr-review`; `.mcp.json` con Playwright; `docs/lessons/sesion-01-harness/comparativa.md`.
- **Decisiones tomadas:** corregir los huecos del hook (seguimiento de rama, `pull` con merge, push de `HEAD` a `main`) antes del merge, porque es la garantía que promete el harness; configurar MCP en esta sesión con un servidor existente y dejar el servidor propio para S5, porque el temario reparte `.mcp.json` entre S1 y S5; usar `docs/vision.md` como tarea de la comparativa, porque aún no hay código y la tarea pone a prueba rama, commits, alcance y confirmación.
- **Dudas pendientes:** temas de la sesión no trabajados de forma explícita, quedan como lectura pendiente: «Panorama de agentes de código y criterio para elegir entre ellos» y *plan mode*.
- **Aprendizajes clave:** la organización del harness y el porqué de cada carpeta (`.claude/skills`, `.claude/hooks`, `.claude/agents`, `.mcp.json`); lo versátil que es `CLAUDE.md` para cambiar el comportamiento del agente sin tocar el modelo.
- **Entregable verificado:** sí — archivos del harness y comparativa en `main`; PR #1 con plan, implementación y revisión automática de `pr-review` publicada como comentario; fusionado manualmente.
- **Horas reales:** 3 h (estimadas en PLAN.md: 2.5 h)

### 2026-11-11 · Preparación (Pasos 1–3)

- **Agregado al repositorio:** `CONTEXT.md`, `PLAN.md`, `README.md` y `CLAUDE.md` mínimo en `main`; rama `sesion-01-harness` con `docs/lessons/sesion-01-harness/README.md`.
- **Decisiones tomadas:** 3 sesiones por semana (~3.3 h c/u, ~50 h en total) para terminar antes de fin de diciembre; una rama por sesión que se conserva tras el PR; la sesión restante del Módulo 6 queda abierta; el plan se diseñó para que otra persona pueda adaptarlo; `CLAUDE.md` se deja mínimo porque diseñarlo es parte de S1.
- **Dudas pendientes:** precisar el stack concreto del estudiante para ajustar repasos (sobre todo antes de S7).
- **Aprendizajes clave:** —
- **Entregable verificado:** sí — los cuatro archivos están en `main` y la rama de S1 existe en el remoto.
- **Horas reales:** — (preparación, no cuenta en el plan)

### Plantilla

```markdown
### AAAA-MM-DD · Sesión N — Título
- **Agregado al repositorio:** …
- **Decisiones tomadas:** … (y por qué)
- **Dudas pendientes:** …
- **Aprendizajes clave:** …
- **Entregable verificado:** sí / no — cómo se verificó
- **Horas reales:** X h (estimadas en PLAN.md: Y h)
```

---

## 9. Stack y herramientas

Estado: ⬜ no instalado · 🟡 instalado sin configurar · ✅ instalado y configurado en el repo. Herramientas tal como aparecen en el temario.

| Categoría | Herramienta | Sesión | Estado |
|---|---|---|---|
| Agente de código | Claude Code (CLAUDE.md, skills, hooks, subagentes, plan mode) | S1 | ✅ |
| Protocolos | Model Context Protocol (MCP): Playwright (S1) y servidor propio `site-inspector` con `@modelcontextprotocol/sdk`, en `condominia`; el asistente lo usa con `@langchain/mcp-adapters` (S10) | S1, S5, S10 | ✅ |
| Parsers del servidor MCP | `parse5` (HTML) y `fast-xml-parser` (sitemap), en `condominia` — *sugerido, el temario no los nombra* | S5 | ✅ |
| Control de versiones / CI | Git, GitHub y GitHub Actions: guardarraíles obligatorios en `condominia` (S6); falta el pipeline (S14) | S1, S6, S14 | 🟡 |
| API de Claude | `@anthropic-ai/sdk`, para el revisor de excepciones, en `condominia` — *sugerido, el temario no lo nombra* | S6 | ✅ |
| Lenguaje y tests mínimos | TypeScript estricto y `node:test` (`npm run check`), en `condominia` — *sugerido, el temario no los nombra*. Reemplazado por Vitest en la S4 | S3 | ✅ |
| Testing | Vitest, con cobertura v8 y umbrales (`npm run check`), en `condominia` | S4 | ✅ |
| Testing | Stryker (mutation testing, `npm run mutation`, corte 85 %), en `condominia` — *el temario lo pide como concepto; la herramienta es sugerida* | S4 | ✅ |
| Testing | Playwright: E2E antes de cada push y en la CI, en `condominia` (S8); falta el pipeline (S14) | S8, S14 | 🟡 |
| Framework web | Vue 3 con `vue-router`, API con Hono y un Worker de Cloudflare (solo en local), en `condominia` desde el 2026-12-21. Hasta entonces, Next.js 16 y React, los del temario | S7, S8 | ✅ |
| UI | SCSS Modules y `reka-ui`, en `condominia` desde el 2026-12-21. Hasta entonces, Tailwind 4 y Shadcn/UI, los del temario | S8 | ✅ |
| UI | Storybook 11 (historias del design system), en `condominia` — *sugerido, el temario no lo nombra* | S8 | ✅ |
| Visión | Claude Vision (bocetos → maqueta → React) | S8 | ✅ |
| Backend / BD | PostgreSQL 18 con RLS en Docker y sesión con `better-auth`, en `condominia` desde el 2026-12-21. Hasta entonces, Supabase, el del temario | S7 | ✅ |
| Acceso a la BD | `drizzle-orm` sobre `pg` y pgTAP (pruebas en SQL), en `condominia` — *sugerido, el temario no los nombra* | S7 | ✅ |
| Vectores | pgvector, en `condominia` | S9 | ✅ |
| Embeddings | Voyage AI (`voyage-4`), en `condominia` | S9 | ✅ |
| Agentes | createAgent, StateGraph e initChatModel en `condominia` (S10), con `langchain` y `@langchain/langgraph`; PostgresSaver con `@langchain/langgraph-checkpoint-postgres` e interrupt() (S11). PostgresStore, el middleware de resumen y Deep Agents, vistos y no usados (P-14, ADR-0019). createMiddleware propio para reintento y respaldo, límite de vueltas y contexto que recibe el modelo (S12) | S10–S12 | ✅ |
| Esquemas | Zod: esquemas del servidor MCP, del reporte de Tech Lead y de las herramientas del asistente, en `condominia` | S5, S10 | ✅ |
| Modelos | Elegidos con `ASSISTANT_MODEL` en `condominia`: Claude Sonnet y Grok instalados (sin saldo o sin clave válida en la S10); verificado con Gemini (plan gratuito) y `qwen3:4b` local con Ollama — *Gemini y Ollama: sugerido, el temario nombra Sonnet y Grok*. Desde la S12, respaldo con `ASSISTANT_FALLBACK_MODEL`; las evaluaciones usan Gemini Flash-Lite, y Claude Code como juez | S10, S12 | ✅ |
| Observabilidad agente | LangSmith, solo en las evaluaciones y con datos ficticios, en `condominia`; la aplicación no envía trazas (B-28) | S12 | ✅ |
| Seguridad | CodeQL (configuración predeterminada de GitHub), Dependabot (versiones, alertas y PR de seguridad) y escaneo de secretos de GitHub con bloqueo al subir, en `condominia`. Además, gitleaks, actionlint y zizmor en la CI y antes de cada push — *estos tres, sugeridos* | S13 | ✅ |
| Seguridad | OWASP ZAP, en modo pasivo y a mano contra la web local (`tools/security/zap.sh`), en `condominia`; falta contra el despliegue (S14) | S13, S14 | 🟡 |
| Despliegue | Vercel (vistas previas por rama), según el temario. `condominia` corre ahora en un Worker de Cloudflare: el destino se confirma en la S14 | S14 | ⬜ |
| Observabilidad | Trazas, SLOs, alertas, Core Web Vitals | S14 | ⬜ |

---

## 10. Prerrequisitos

> Adaptado a perfil full-stack senior: se da por dominado lo general (TypeScript, React, Node, Git, HTTP, testing básico). El repaso se concentra en lo específico del temario. Cada bloque es un repaso corto (≤1 h), no un curso.

**Antes de la Sesión 1 (imprescindible)**

- **Conceptos de LLM aplicados:** tokens, ventana de contexto y su degradación, tool use, costo por token.
- **Claude Code instalado y probado:** sesión básica, permisos, lectura de un repo pequeño.

**Antes de cada bloque (repaso puntual)**

| Antes de | Repasar | Por qué |
|---|---|---|
| S2 | JTBD, formato de historias Given/When/Then, qué es un MVP y priorización básica | Base del PRD y del backlog priorizado |
| S4 | Vitest (si vienes de Jest), mutation testing a nivel conceptual | Detectar falsa cobertura |
| S5 | Especificación de MCP: tools, resources, transportes | Construir un servidor propio |
| S7 | Novedades de Next.js 16 (App Router, Server/Client Components); políticas RLS en PostgreSQL | Backend de la sesión |
| S9 | Embeddings, similitud coseno, índices vectoriales (HNSW/IVFFlat) | RAG con pgvector |
| S10 | Modelo de LangGraph: grafo, estado, nodos, aristas | Bucle del agente con StateGraph |
| S12–S13 | OWASP Top 10 para aplicaciones con LLM; prompt injection | Controles y reporte de seguridad |
| S14 | SLOs/SLIs, Core Web Vitals | Observabilidad y puertas del pipeline |

---

## 11. Convenciones para el agente

1. **Leer primero** este `CONTEXT.md` y confirmar el punto de partida de la lección antes de proponer nada.
2. **Explicar antes de generar código:** qué se hará, por qué y cómo se conecta con el temario.
3. **Paso a paso:** proponer un paso, esperar mi confirmación, ejecutarlo; no avanzar sin "ok".
4. **Solo la lección actual:** no construir ni adelantar contenido de sesiones futuras; si algo lo requeriría, avisar y dejarlo anotado.
5. **Proponer ejercicios** cortos por tema para que yo practique antes de que el agente resuelva.
6. **Sin inventar temario:** cualquier extra se marca como *sugerido*.
7. **Verificar el entregable** contra la sección [Hilo conductor](#6-hilo-conductor-del-proyecto) antes de cerrar.
8. **Actualizar este documento al cierre:** estado actual, casilla de progreso, estructura del repo, stack y nueva entrada de bitácora; mostrar el diff antes de darlo por bueno.
9. **Conservar la bitácora:** solo se agregan entradas, nunca se reescriben.
10. **Idioma:** español; Markdown limpio.
11. **Una rama por sesión:** trabajar siempre en `sesion-NN-slug`, nunca directo en `main`; cerrar con PR a `main` sin borrar la rama (ver [Estrategia de ramas](#estrategia-de-ramas-una-rama-por-sesión)).
12. **Ritmo:** ~3.3 h por sesión según [`PLAN.md`](PLAN.md); registrar las horas reales en la bitácora. Si una sesión excede su tiempo, proponer qué recortar (marcado como *opcional*) en lugar de alargarla.
