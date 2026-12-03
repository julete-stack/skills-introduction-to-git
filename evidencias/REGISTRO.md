# Registro de ejecuciones, verificaciones y aprobaciones

Registra eventos reales, preservando los fallidos. El estado inicial no se modifica retroactivamente; los eventos posteriores se añaden a la tabla.

| Evento | Actividad/versión | Fecha | Entradas/versiones | Prompt operativo / aprobación previa | Acción autorizada / ejecutor | Salidas | Verificación y evidencia | Resultado (técnico) | Decisión de aceptación |
|---|---|---|---|---|---|---|---|---|---|
| A00-001 | A00 / descubrimiento inicial | 2026-12-03 | `INSTRUCCIONES_IA.md`; `metodologia/contratos/CT-00-descubrimiento.md`; brief y pendientes existentes; mensajes disponibles del solicitante. | Prompt operativo A00 presentado en la conversación y aprobado explícitamente por el solicitante antes de la ejecución. | Ejecutar únicamente A00: reflejar que no se aportó necesidad, actualizar brief y pendiente, sin inventar producto ni avanzar a otra fase. Ejecutor: asistente. | `proyecto/BRIEF.md`; `proyecto/PENDIENTES.md`; este registro. | Cotejo documental de los artefactos actualizados contra la información disponible y CT-00. No se creó NEC porque no hay necesidad concreta. | Ejecución documental realizada. Descubrimiento bloqueado: sigue pendiente la respuesta a PEN-001. | Pendiente de revisión y aceptación humana; no se declara A00 aceptada ni se autoriza A01. |

Cada evento debe distinguir generación, aprobación del prompt, ejecución, comprobación técnica, autorización externa y aceptación final. Enlaces a NEC/REQ/DEC/CAM/PRU/EVI; incorpora ubicación y versión de evidencias cuando existan. No inventes verificaciones ni resultados.
