# Solución de Problemas con Evidencia | A3 o 8D
Ernesto MC Flores · **v0.4.1**

Este agente te ayuda a decidir entre A3 y 8D, llenar el formato una sección a la vez y retomar tu expediente en otro chat. No trabaja en segundo plano. Si es tu primera vez, empieza por el caso ficticio.

## 1. Descárgalo y ábrelo en Windows

1. Descarga [solo el ZIP v0.4.1](https://github.com/abcmexico/Agentes/raw/refs/heads/main/Agente-A3-8D/Solucion-de-Problemas-A3-o-8D-v0.4.1.zip). No uses el botón de descargar todo el repositorio.
2. En el Explorador de archivos, haz clic derecho sobre el ZIP y elige **Extraer todo**. Guárdalo en una carpeta privada en la que puedas escribir.
3. Abre **Codex en Windows** y selecciona la carpeta extraída **que contiene `AGENTS.md`**. Si ves otra carpeta con el mismo nombre por dentro, abre esa. No necesitas instalar un MCP, Git ni ejecutar scripts. Si todavía no tienes Codex, consulta [cómo obtener Codex](https://openai.com/codex/).

## 2. Haz tu primera prueba con un caso ficticio

**Escenario.** Aparecen rebabas en 8 de 80 piezas inspeccionadas. El almacén confirma que las 100 piezas del lote están retenidas y no hubo movimientos. No se exige 8D. Tu objetivo es decidir cómo investigar, no adivinar la causa.

Pega esto en el chat de la carpeta que abriste:

> Lee AGENTS.md. Es mi primera vez. Quiero practicar con el caso ficticio de rebabas, solo con la primera fase de ejemplos/Caso-de-Practica.md. Hazme una pregunta a la vez, da una pista si no sé y espera mi respuesta. No guardes ni llenes un formato hasta que te lo pida.

| Paso | Cómo te acompaña el agente | Qué puedes decir |
| --- | --- | --- |
| Elegir la ruta | Te pregunta si el lote está localizado o si pudo llegar al cliente. Distingue hechos de dudas. | «El ejemplo confirma que las 100 piezas están retenidas. No se exige 8D». |
| Empezar el formato | Recomienda A3 por el alcance conciliado y espera tu confirmación. Luego te guía solo por la primera sección. | «Confirmo A3 para esta práctica. Ayúdame a describir el problema sin inventar una causa». |
| Guardar y retomar | Te pide un nombre si falta. Si autorizas guardar, devuelve el ID y la ruta de la ficha tras verificar que existen. | «Guarda la práctica como Rebaba X-17. Dime cuál es el siguiente paso». |

**Comprueba que funcionó:** abre otro chat en **la misma carpeta** y di: «Lee AGENTS.md. Retoma [pega el ID real]. Dime qué registramos, qué falta confirmar y qué sigue. No cambies nada». Debe recuperar el caso sin que repitas la historia. Si no da un ID, comprueba que le autorizaste guardar y que la carpeta admite escritura. También puedes verificar el expediente en `proyectos/registro/`.

**Para practicar el 8D:** inicia un caso distinto usando **solo la segunda fase** del mismo archivo. Hay 80 piezas retenidas y un embarque de 20 sin identificación legible. Debe recomendar escalar para evaluar la contención y proponer 8D, sin afirmar que esas 20 piezas pertenecen al lote o que ya llegó producto defectuoso al cliente.

## 3. Pasa a un caso real solo con permiso de tu empresa

Si eres alumno o lector de Ernesto MC Flores, podrás usarlo en el trabajo interno **solo con autorización expresa de tu empresa** para el agente, la herramienta de IA y los datos. Usa una copia privada por cliente o ámbito. No pegues ni subas datos reales sin ese permiso. Consulta el [permiso de uso interno](PERMISO-USO-INTERNO.md).

Cuando tengas autorización, empieza sin adjuntar archivos:

> Lee AGENTS.md. Tengo un caso real de empresa. Antes de compartir datos, confirma conmigo el alcance del permiso. Guíame con una pregunta a la vez para elegir entre A3 y 8D. Si no tengo un dato, dime qué evidencia autorizada podría buscar.

El agente guía el formato y registra evidencia. **El responsable humano decide** sobre contención, liberación y cierre. Si hay posible exposición, escala al responsable de inmediato; no esperes al formato.

## Riesgo y contención, tanto en A3 como en 8D

El agente pregunta por exposición antes de elegir formato. Si hace falta, señala el escalamiento inmediato. Después ordena el análisis con [ISO 31000:2018](https://www.iso.org/es/norma/31000): consecuencia, posibilidad, criterio del sitio, eficacia y riesgo residual con responsable y revisión. Si falta evidencia o autorización, no declara el riesgo aceptado.

## Recursos

- [Guía de la skill A3/8D](skills/decidir-a3-o-8d/README.md): instalación, límites, casos y comportamiento esperado.

- [Guía ampliada: guardar, consultar y resolver problemas de instalación](GUIA-DE-INSTALACION-Y-USO.md).
- [Caso ficticio de rebabas](ejemplos/Caso-de-Practica.md).
- [Plantilla A3](plantillas/Plantilla-A3.md) · [Plantilla 8D](plantillas/Plantilla-8D.md) · [Matriz de evidencias](plantillas/Matriz-de-Evidencias.md).
- [Pruebas de aceptación](pruebas/aceptacion.md).

## Historial de versiones

- **v0.4.1 · 2026-12-19:** guía individual de la skill, con pruebas A3 y 8D; sin cambiar su comportamiento.

- **v0.4.0 · 2026-12-19:** primera pregunta de riesgo, contención, evaluación y revisión del riesgo restante en las dos rutas.

- **v0.3.0 · 2026-12-05:** instalación y primera práctica en el README; acompañamiento de una pregunta por turno, con pistas y ruta para casos reales autorizados.
- **v0.2:** plantillas A3/8D, registro y recuperación de expedientes, y permiso para uso interno autorizado.

La prueba de mesa no sustituye la validación interactiva en Codex para Windows. Conserva registros privados, con un editor a la vez.

## Licencia y responsabilidad

[CC BY-NC 4.0 y aviso sin garantías](LICENSE.md). El material se entrega tal cual, sujeto a los límites previstos por la ley.
