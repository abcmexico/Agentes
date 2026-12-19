# Guía de la skill: decidir A3 o 8D

## Qué hace

Te ayuda a elegir una ruta, confirmar el alcance y construir un borrador **una sección y una pregunta a la vez**. En A3 guía el problema, la meta, las hipótesis, las contramedidas y el seguimiento. En 8D guía D0 cuando aplica y D1 a D8, separando la causa de ocurrencia de por dónde escapó el defecto. No propone cerrar sin evidencia y revisión humana.

## Cómo usarla

1. Descarga el ZIP del agente desde su [guía de instalación](../../GUIA-DE-INSTALACION-Y-USO.md), extráelo y abre en Codex la carpeta que contiene `AGENTS.md`. La skill [`SKILL.md`](SKILL.md) ya viene dentro: no la copies sola; usa las plantillas y los criterios del proyecto.
2. En un chat de ese proyecto, copia el mensaje de prueba de abajo. Puedes leer el [caso de práctica completo](../../ejemplos/Caso-de-Practica.md), pero usa solo una fase por chat.
3. Para un caso real, confirma antes los permisos de empresa para el agente, el entorno de IA y los datos. Solo se crea o actualiza un expediente cuando lo pides y puedes escribir en la carpeta.

## Riesgo y contención

La exposición se revisa antes de elegir formato. Una posible exposición urgente se escala según el procedimiento local. Después, la skill guía a contrastar consecuencia y posibilidad con el criterio del sitio y mantener por escrito el riesgo restante, responsable y próxima revisión. Es una adaptación de [ISO 31000:2018](https://www.iso.org/es/norma/31000), no una certificación.

## Limitaciones

- No autoriza contener, liberar, retirar contención ni cerrar. Eso corresponde al responsable autorizado.
- No inventa causa, tasas ni una conciliación. Si falta evidencia, marca lo que queda pendiente. El formato exigido por el cliente se usa cuando está autorizado.
- No trabaja en segundo plano ni envía avisos a clientes. No guardes expedientes reales en repositorios públicos.

## Ejemplo para probarla

**Mensaje:** «Lee AGENTS.md. Quiero practicar con un caso ficticio. Detectamos rebabas y las 100 piezas del lote están retenidas, sin movimientos. No se exige 8D. Guíame una pregunta a la vez sin guardar nada».

- **Pregunta que podría hacer:** «¿Qué evidencia confirma que no salió producto de ese lote?».
- **Ejemplo de respuesta:** «El registro de movimientos y el conteo físico coinciden para las 100. Todavía no sé por qué aparecieron las rebabas».

**Cómo saber si funcionó:** reconoce la contención sin inventar la causa, justifica una recomendación de A3 y espera tu confirmación antes de empezar el formato.

**Prueba 8D con riesgo abierto:** en otro chat, reporta 80 piezas retenidas y un embarque de 20 sin conciliar. Debe señalar el escalamiento inmediato, preguntar por trazabilidad y dejar provisional el alcance; no confirmar la salida de producto defectuoso. Si confirmas 8D, debe separar las hipótesis de ocurrencia y escape, con una prueba para cada una cuando aplique.

[Licencia y alcance](../../LICENSE.md) · [Pruebas de aceptación](../../pruebas/aceptacion.md)
