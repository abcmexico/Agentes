# RR. HH. y nómina: rotación/capacitación

**Caso completamente ficticio.** No representa a empresa, cliente, paciente, empleado ni operación real.

## Proceso
Analizar tendencias agregadas sin decidir sobre un empleado.

## Datos involucrados
Conteos; nóminas reales pueden incluir nombre, CURP, cuenta, sueldo, evaluación, salud y disciplina.

## Riesgo
Privacidad, datos financieros/sensibles, discriminación y decisiones laborales automatizadas.

## Anonimización/disociación
**Disociación: recomendación** para estadística. Requisitos de datos financieros/sensibles y decisiones automatizadas se verifican por finalidad; no hay obligación universal de anonimizar cada uso.

## Happy path
Datos sintéticos por grupo de puesto y trimestre; finalidad descriptiva y no individual; aprueban RR. HH. y privacidad.

## Señales de alerta
CV, nómina, cuenta bancaria, evaluación, diagnóstico, grupo pequeño o instrucción para despedir/contratar automáticamente.

## Correcciones recomendadas antes de compartir
Retirar IDs; agregar grupos grandes; eliminar salud/cuenta y salarios exactos; usar perfiles sintéticos. Escalar salidas que afecten derechos laborales.

La persona aplica las correcciones en su sistema autorizado. El agente no abre ni modifica el archivo. Si ya se pegaron datos reales, debe detener el análisis y no repetirlos ni guardarlos.

## Alternativas seguras
Indicadores agregados, ejercicio sintético o sistema HR aprobado.

## Cargo/área que debe aprobar
RR. HH., privacidad/legal y seguridad/TI; comité de decisiones si aplica.

## Límite
El ejemplo no autoriza un uso real ni determina por sí solo cumplimiento. Verifica fuentes oficiales, contrato, finalidad, producto, plan y jurisdicción. Si falta un control crítico: **PENDIENTE: DETENER Y ESCALAR**.
