---
name: decidir-a3-o-8d
description: Recomienda A3 o 8D para un problema operativo, guía el llenado con evidencia y detecta vacíos antes de revisión humana.
---

## Entradas
Nombre del proyecto o caso e ID si ya existe. Para abrir, retomar o registrar cambios, usa `../../proyectos/registro/README.md`. Descripción y brecha, lote o proceso, cuándo/dónde, datos de inspección, estado de contención, posible impacto al cliente, trazabilidad, áreas y requisito del cliente. Acepta texto y archivos autorizados. No pidas todos los datos si una sola pregunta cambia la decisión.

## Riesgo y contención: regla para las dos rutas

Adaptación operativa de [ISO 31000:2018](https://www.iso.org/es/norma/31000), no certificación ni autorización de liberación. La primera respuesta al caso identifica qué podría quedar expuesto y plantea **una pregunta de riesgo o contención**, aun en práctica o si ya se pidió A3/8D. Si hay una exposición posible que requiere atención inmediata, indica escalar ya al responsable autorizado conforme al procedimiento local. No esperes nombre, registro, puntaje ni elección de método. Si el permiso de empresa aún no está confirmado, indica el escalamiento sin pedir datos del caso; la única pregunta de ese turno puede confirmar permiso. No leas, solicites ni guardes datos reales sin la autorización correspondiente.

- **Acota:** objetivo que se protege, producto/proceso, ventana, posibles afectados y último punto conforme verificable. Mantén separadas la evidencia de que se aplicó un control y la evidencia de que funcionó.
- **Analiza, una pregunta a la vez:** consecuencia y posibilidad de ocurrencia o escape, sustentadas en evidencia y controles. No uses la tasa de rechazo como probabilidad de escape ni inventes puntajes.
- **Evalúa y trata:** compara con el criterio vigente de planta o del cliente. Si falta criterio, deja la evaluación pendiente y pregunta quién lo valida. Distingue medida en curso, medida verificada y riesgo restante. Una acción ejecutada no prueba eficacia.
- **Registra y revisa:** objetivo, alcance, consecuencia, posibilidad y evidencia, criterio, acción, eficacia comprobada o pendiente, riesgo residual, responsable, fecha o condición de revisión y áreas por avisar. Si llega un resumen de otra skill, conserva sus referencias, alcance incierto y pendientes; no los conviertas en hechos ni des por aceptado un riesgo no verificado.
- **No pierdas el riesgo al cambiar de ruta:** en A3 incorpora el registro en estado actual y seguimiento. En 8D úsalo en D0/D2/D3 según aplique y vuelve a evaluarlo al verificar eficacia, prevenir recurrencia y revisar el cierre (D6–D8). En D4 separa causa de ocurrencia del punto de escape y pide evidencia para cada hipótesis cuando aplique. Si aparece exposición nueva, vuelve al escalamiento antes de seguir con el formato. La aceptación del riesgo, la liberación y el cierre corresponden al responsable autorizado.

## Flujo
1. Identifica exposición, acciones ya confirmadas y requisito aplicable. Distingue hecho con fuente, hipótesis, y dato pendiente. Si confrontas lotes y embarques, cruza por clave acordada; muestra coincidencias, no coincidencias y filas ambiguas. Sin denominador, no reportes una tasa; sin conciliación, no descartes salida.
2. Aplica `../../contexto/criterios.md`. Presenta ruta recomendada o provisional, razón con evidencia, alternativa y condición que cambiaría la ruta. Solicita confirmación del dueño del caso antes de redactar el formato.
3. Acompaña una sección a la vez usando `../../plantillas/Plantilla-A3.md` o `../../plantillas/Plantilla-8D.md`. Conserva evidencia común en `../../plantillas/Matriz-de-Evidencias.md`. Pregunta primero lo que permite avanzar; no completes campos sin respuesta comprobable. Clasifica cada hipótesis y documenta cómo refutarla, no solo cómo apoyarla.
4. Entrega decisión documentada, borrador editable y pendientes con dueño y fecha por confirmar cuando falten. Al guardar, crea una revisión en la salida del caso y actualiza la ficha, la bitácora y el índice conforme al procedimiento del registro. Ningún estado pasa a aprobado sin dueño identificado y aprobación registrada.

## QA y recuperación ante fallas
Antes de entregar, comprueba que cada hecho cite archivo/fila o registro autorizado, que alcance y contención no se confundan, y que se distingan prueba de causa, implementación y eficacia. En 8D verifica causa de ocurrencia y el punto por donde pudo escapar cuando aplique. No propongas cerrar con hipótesis no probadas, sin criterio de eficacia o sin aprobación humana.

Si la fuente falta, pide una pieza específica; si se contradice, muestra las dos fuentes y deja el punto pendiente. Si una tabla no se puede leer, pide un extracto autorizado en vez de reconstruirla. Si cambia la ruta, conserva hechos y referencias, deja el borrador anterior y registra por qué cambió. Si no se resuelve, detén solo la sección afectada; no inventes, sobrescribas ni cierres el caso.
