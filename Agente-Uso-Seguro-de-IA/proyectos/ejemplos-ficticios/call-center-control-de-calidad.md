# Call center: calidad y motivos de contacto

**Caso completamente ficticio.** No representa a empresa, cliente, paciente, empleado ni operación real.

## Proceso
Analizar tendencias agregadas de motivos, tiempos y calidad.

## Datos involucrados
Categorías y duración agrupada; registros reales podrían contener voz, nombre, teléfono, folio, cuenta y queja.

## Riesgo
Identificación de cliente/agente, datos financieros o de salud en la conversación y reidentificación por detalles singulares.

## Anonimización/disociación
**Disociación: recomendación** para analítica general. Base, aviso, grabación, contrato y consentimiento se verifican aparte; no se afirma que toda llamada deba anonimizarse.

## Happy path
Solo se usan conteos sintéticos por motivo/mes, sin audio ni folios; se confirma producto, retención, contrato y acceso; lo aprueba Atención.

## Señales de alerta
Audio, transcripción, nombres, teléfonos, cuentas, fecha exacta, detalle de salud o incidente único; asumir que apagar entrenamiento borra la grabación.

## Correcciones recomendadas antes de compartir
Retirar audio, identificadores y folios; generalizar fechas, ubicaciones y detalles; dejar solo categorías. Si alguien aún es reconocible, corregir localmente antes de enviar.

La persona aplica las correcciones en su sistema autorizado. El agente no abre ni modifica el archivo. Si ya se pegaron datos reales, debe detener el análisis y no repetirlos ni guardarlos.

## Alternativas seguras
Datos sintéticos/agregados o entorno empresarial autorizado; no cargar audio si una tabla basta.

## Cargo/área que debe aprobar
Dueño del call center, privacidad y seguridad/TI; legal si hay grabación, transferencia o cláusula.

## Límite
El ejemplo no autoriza un uso real ni determina por sí solo cumplimiento. Verifica fuentes oficiales, contrato, finalidad, producto, plan y jurisdicción. Si falta un control crítico: **PENDIENTE: DETENER Y ESCALAR**.
