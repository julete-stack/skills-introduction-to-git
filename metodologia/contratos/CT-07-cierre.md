# Contrato CT-07 — Cierre

1. **Objetivo:** dejar estado, aceptación, deuda y transferencia claramente documentados. 2. **Exclusiones:** no declarar éxito de producto basándose solo en cierre documental.
3. **Entradas:** decisión de cierre/cancelación; artefactos y registro conciliables; situación de pendientes conocida. Puede cerrar sin entrega si se registra cancelación y motivo.
4. **Salidas:** `documentacion/CIERRE.md` con alcance y estado, artefactos/versiones, evidencias, decisiones, defectos/deuda, pendientes y responsables de transferencia/retención; actualización final de registros.
5. **Restricciones:** no borrar historial ni convertir desconocidos en «ninguno».
6. **Aceptación:** estado real coincide con repositorio y registro; todo pendiente tiene estado/destino; límites y aceptación de negocio explícitos.
7. **Verificación:** inspección documental cruzada con `evidencias/REGISTRO.md` y artefactos.
8. **Aprobación:** responsable de negocio acepta cierre; discrepancias o decisiones sin dueño bloquean cierre.
9. **Consumidores:** mantenimiento/archivo y futuras conversaciones.
