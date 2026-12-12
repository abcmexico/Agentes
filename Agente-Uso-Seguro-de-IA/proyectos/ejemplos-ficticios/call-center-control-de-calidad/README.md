# Call center: calidad de atención con revisión humana

**Caso completamente ficticio.** No representa a empresa, cliente, paciente, empleado ni operación real.

## Proceso
La IA revisaría grabaciones o transcripciones para producir una referencia de calidad que una persona revisaría. La salida no determina automáticamente el desempeño, empleo o disciplina de un agente.

## Datos involucrados
Audio y transcripciones podrían contener voz, identidad del cliente y del agente, teléfono, folio, cuenta, quejas o datos de salud/finanzas. Si se necesita identificar a alguien para el flujo de revisión está por confirmar.

## Riesgo
Identificación de cliente/agente, datos financieros o de salud en la conversación, reutilización fuera del propósito y evaluación injusta de una persona.

## Anonimización/disociación
**Disociación: recomendación** cuando la identidad no sea necesaria para la revisión. Base, aviso, grabación, contrato, permiso y propósito se verifican aparte; no se afirma que toda llamada deba anonimizarse.

## Happy path
Se prueba la rúbrica con un diálogo completamente sintético sin audio, folios ni identidades. Una persona revisa el resultado. Antes de cualquier llamada real, se confirman propósito, necesidad de identidad, producto/plan, contrato/DPA, retención, acceso y borrado; lo revisan Atención, Privacidad y Seguridad.

## Señales de alerta
Audio/transcripción reales, identificadores, cuentas, fecha exacta o detalles sensibles; usar una puntuación como decisión laboral automática; asumir que apagar entrenamiento borra la grabación.

## Correcciones recomendadas antes de compartir
Empezar con diálogos sintéticos. Si se evalúa una llamada real en un entorno que haya sido autorizado, minimizar identificadores y detalles que no hagan falta antes del envío; no subir muestras a este agente para que las limpie.

La persona aplica las correcciones en su sistema autorizado. El agente no abre ni modifica el archivo. Si ya se pegaron datos reales, debe detener el análisis y no repetirlos ni guardarlos.

## Alternativas seguras
Diálogo sintético para revisar la rúbrica; analítica agregada para tendencias; o entorno empresarial autorizado si Legal/Privacidad/Seguridad verifican que el audio/transcripción sea necesario y que los controles y contratos lo permitan.

## Cargo/área que debe aprobar
Dueño del call center, Recursos Humanos si la salida puede influir en personal, privacidad, seguridad/TI y legal si hay grabación, transferencia o cláusula.

## Límite
El ejemplo no autoriza un uso real ni determina por sí solo cumplimiento. Verifica fuentes oficiales, contrato, finalidad, producto, plan y jurisdicción. Si falta un control crítico: **PENDIENTE: DETENER Y ESCALAR**.
