# Fases, actividades y dependencias

Las actividades pueden repetirse por incremento/cambio, manteniendo las puertas de aprobación. `→` indica dependencia de artefacto aceptado.

| ID | Fase / actividad | Objetivo | Responsable de decidir | Entradas mínimas (productor) | Salidas principales | Revisión / finalización |
|---|---|---|---|---|---|---|
| A00 | Descubrimiento | Capturar necesidad y separar hechos, supuestos, incógnitas | Solicitante/representante de negocio | Idea inicial, incluso vacía | `proyecto/BRIEF.md`, pendientes, NEC | Confirmar fidelidad del brief; pendientes explícitos |
| A01 | Preparación y plan | Definir alcance provisional, responsables, riesgos, flujo y entorno mínimo | Responsable de proyecto/solicitante | A00 aceptada | plan, mapa de trabajo, riesgos, entorno por decidir | Revisar dependencias y que nada técnico se presuma |
| A02 | Requisitos | Convertir alcance en requisitos y criterios comprobables | Responsable de negocio | A00 y A01 aceptadas | requisitos priorizados y trazables | Revisión de cobertura, claridad y aceptación |
| A03 | Diseño y decisiones | Comparar opciones y registrar diseño/decisiones necesarias | Responsables de negocio y técnicos según decisión | A02 aceptada; restricciones confirmadas | diseño, DEC, estrategia de verificación | Revisar alternativas, riesgos y trazabilidad |
| A04 | Implementación incremental | Producir un cambio pequeño conforme a requisitos/diseño aprobados | Responsable técnico; negocio para cambio de alcance | A02/A03 y prompt aprobados | código/documentos del incremento, pruebas pertinentes | Revisar cambios y verificaciones; aceptación del incremento |
| A05 | Calidad, integración y entrega | Comprobar conjunto, empaquetar y entregar con autorización | Responsable de entrega y responsable de negocio | incrementos aceptados y estrategia de A03 | informe de pruebas, paquete/notas, evidencia de entrega si autorizada | Evidencias reales, defectos tratados y aceptación explícita |
| A06 | Evolución y mantenimiento | Evaluar incidencias/cambios y repetir ciclo afectado | Responsable de negocio; técnico para solución | entrega aceptada o necesidad nueva | solicitudes, impacto, cambios trazables | Aprobación de alcance y verificación del cambio; vuelve a A02/A03/A04/A05 |
| A07 | Cierre | Confirmar estado final, deuda, operación/archivo y lecciones | Responsable de negocio | entrega o decisión de cancelar; pendientes conciliados | acta de cierre, inventario, pendientes/deuda transferidos | Aceptación de cierre; no afirmar aquello que no se verificó |

## Dependencias

A00 → A01 → A02 → A03 → A04 → A05 → A06 cuando haya evolución → A07. A06 puede reabrir A02 (requisito), A03 (diseño), A04 (cambio) y A05 (verificación/entrega); registra el motivo y no crea ciclos dentro de una actividad. A07 también puede seguir a cancelación documentada después de resolver qué información es suficiente para cerrar.

Las actividades A04-A06 se repiten por incremento. Tareas transversales: trazabilidad, decisiones, gestión de riesgos/cambios, documentación, registro de evidencias, seguridad/privacidad/calidad aplicables. No requieren una tecnología elegida para empezar A00-A02.

Responsables concretos son pendientes hasta ser nombrados. Si una entrada falta, ORQUESTADOR identifica su productor o solicita decisión; ninguna actividad inventa aprobaciones.
