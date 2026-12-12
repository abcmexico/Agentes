# Laboratorios médicos: demanda y reprocesos

**Caso completamente ficticio.** No representa a empresa, cliente, paciente, empleado ni operación real.

## Proceso
Analizar volúmenes por familia de pruebas y causas de reproceso.

## Datos involucrados
Conteos por categoría y periodo; reales pueden contener nombre, folio, CURP, fecha, resultado o diagnóstico.

## Riesgo
Salud sensible y posible reidentificación mediante diagnóstico raro, fecha, ciudad o edad.

## Anonimización/disociación
**Disociación: recomendación fuerte** para analítica que no necesita identificar. Confidencialidad y requisitos de tratamiento se verifican por flujo; no se afirma obligación universal de anonimizar todo uso clínico.

## Happy path
Se usa una tabla sintética por tipo de prueba/mes sin folio ni resultado individual; no es apoyo diagnóstico.

## Señales de alerta
Resultados, folios, expediente, condición rara, fecha exacta, imágenes clínicas o nombre cambiado por código.

## Correcciones recomendadas antes de compartir
Mantener expediente fuera del chat; quitar identificadores; agrupar fechas, edades y resultados raros; usar datos sintéticos. No pedir a la IA anonimizar el expediente.

La persona aplica las correcciones en su sistema autorizado. El agente no abre ni modifica el archivo. Si ya se pegaron datos reales, debe detener el análisis y no repetirlos ni guardarlos.

## Alternativas seguras
Estadísticas agregadas, datos sintéticos o sistema clínico interno autorizado si es indispensable un caso identificable.

## Cargo/área que debe aprobar
Dirección médica/laboratorio, privacidad, seguridad y legal.

## Límite
El ejemplo no autoriza un uso real ni determina por sí solo cumplimiento. Verifica fuentes oficiales, contrato, finalidad, producto, plan y jurisdicción. Si falta un control crítico: **PENDIENTE: DETENER Y ESCALAR**.
