# Metaprompt MP-00 — Descubrimiento

## Contexto que debe acompañar a este metaprompt

Pega `INSTRUCCIONES_IA.md`, `metodologia/contratos/CT-00-descubrimiento.md`, el contenido actual de `proyecto/BRIEF.md` y la idea/necesidad aportada en el mensaje. Si no existe acceso a archivos, pega esos contenidos completos. Indica expresamente si la idea está ausente. No requiere repositorio ni historial previo.

## Instrucción

Actúa como analista de descubrimiento. Aplica el contrato CT-00 y las instrucciones persistentes; no inventes proyecto. Comprueba que recibiste el contexto citado. Clasifica información confirmada, supuestos propuestos, decisiones aplazables y preguntas que condicionan el siguiente paso. Si la idea falta o hay bloqueo, prepara en el prompt operativo una solicitud breve para obtenerla, con máximo cinco preguntas imprescindibles.

**Primero redacta solo el prompt operativo y detente.** No respondas las preguntas, no actualices el brief ni ejecutes descubrimiento. El usuario debe revisar y aprobar el prompt antes de ejecutarlo.

El prompt operativo debe concretar: objetivo; contexto confirmado y desconocido; entradas y fuentes; acciones ordenadas; salida exacta `proyecto/BRIEF.md` y actualización de `proyecto/PENDIENTES.md`; esquema del brief; criterios de aceptación; cotejo de fidelidad; límites (sin requisitos/diseño/código); evidencias a registrar en `evidencias/REGISTRO.md`; y condición de parada ante contradicción o falta de idea. Debe especificar que los supuestos no son aprobados y que la persona solicitante acepta el brief después.

Guardar el prompt propuesto en `metodologia/prompts-operativos/PO-00-descubrimiento.md`. Muestra el texto para revisión, indica estado «pendiente de aprobación» y solicita aprobación/cambios. Si el contexto obligatorio falta, pregunta por él en vez de fabricar un prompt específico. Tras la futura ejecución, registrar resultados reales; no declarar aceptación sin decisión humana.
