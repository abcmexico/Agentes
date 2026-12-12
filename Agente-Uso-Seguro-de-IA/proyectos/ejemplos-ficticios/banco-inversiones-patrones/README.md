# Banco o inversiones: tendencias de queja/operación

**Caso completamente ficticio.** No representa a empresa, cliente, paciente, empleado ni operación real.

## Proceso
Detectar patrones agregados sin decidir sobre una cuenta individual.

## Datos involucrados
Tipo de operación agregado; reales pueden incluir cuentas, saldo, transacciones, perfil y cartera.

## Riesgo
Fraude, información financiera, secreto sectorial y decisión con impacto en cliente.

## Anonimización/disociación
**Disociación: recomendación** para IA externa; requisito adicional puede derivar de regulación, contrato o política. Primero identificar si es banco, casa de bolsa, asesor o fondo.

## Happy path
Se usan series sintéticas sin cuenta ni perfil; cumplimiento confirma plan, DPA, región, retención y uso no individual.

## Señales de alerta
Estados de cuenta, cuentas, movimientos, saldos, carteras, credenciales o alertas de cumplimiento.

## Correcciones recomendadas antes de compartir
Retirar identificadores y transacciones; usar agregados/rangos sintéticos; excluir estrategia, cliente y contraparte. No subir información sujeta a secreto sin autorización.

La persona aplica las correcciones en su sistema autorizado. El agente no abre ni modifica el archivo. Si ya se pegaron datos reales, debe detener el análisis y no repetirlos ni guardarlos.

## Alternativas seguras
Analítica dentro de entorno aprobado, variables sintéticas y agregación.

## Cargo/área que debe aprobar
Cumplimiento, privacidad, seguridad, dueño del dato y legal; revisión de riesgo si afecta clientes.

## Límite
El ejemplo no autoriza un uso real ni determina por sí solo cumplimiento. Verifica fuentes oficiales, contrato, finalidad, producto, plan y jurisdicción. Si falta un control crítico: **PENDIENTE: DETENER Y ESCALAR**.
