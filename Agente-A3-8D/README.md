# Solución de Problemas con Evidencia | A3 o 8D
Piloto 0.2 · Ernesto MC Flores

Asistente de proyecto, a demanda. Usa una skill para recomendar A3 u 8D, guiar el llenado y conservar el expediente. No hace seguimiento en segundo plano ni requiere conectores.

## Para alumnos y lectores de Ernesto MC Flores

Puedes practicar con el caso ficticio o aplicar el agente a casos reales dentro de tu empresa, **siempre con autorización expresa de la empresa** y usando únicamente datos y herramientas de IA aprobados. Consulta el [permiso de uso interno](PERMISO-USO-INTERNO.md).

## Plantillas listas para copiar
- [A3 editable](plantillas/Plantilla-A3.md)
- [8D editable](plantillas/Plantilla-8D.md)
- [Matriz de evidencias](plantillas/Matriz-de-Evidencias.md)
- [Ficha del expediente](plantillas/Ficha-de-Caso.md)

## Instalación en Windows
Consulta la [guía paso a paso](GUIA-DE-INSTALACION-Y-USO.md).

## Prueba rápida
Descomprime el ZIP y abre la carpeta raíz en Codex. Trabaja siempre sobre la misma carpeta si quieres conservar el histórico entre sesiones.

1. **Nuevo:** «Lee AGENTS.md. Quiero abrir un caso nuevo. Usa como evidencia ficticia la primera fase de ejemplos/Caso-de-Practica.md». El asistente pregunta el nombre, pide permiso de guardar si no está dado y devuelve el ID y los archivos guardados.
2. **Retomar:** en otro chat abierto en esa misma carpeta: «Lee AGENTS.md y retoma [ID]. Dime dónde nos quedamos y cuál es la decisión pendiente».
3. **Consultar:** «Lee AGENTS.md. Lista los 8D abiertos de Calidad y muéstrame sus próximos pasos, con enlaces a los expedientes». Para probar antes de crear casos, lee [el ejemplo de histórico ficticio](ejemplos/Historico-Ficticio.md), que no cuenta como registro real.

## Qué vive en cada carpeta
- `contexto/`: criterios y fuentes.
- `skills/`: procedimiento reutilizable.
- `plantillas/`: formatos maestros editables al copiarlos; no se llenan sobre los maestros.
- `proyectos/registro/`: [índice](proyectos/registro/INDICE.md) y expediente por caso. El historial refleja solo lo registrado en esta copia.
- `memoria/`: criterios transversales aprobados; no contiene expedientes.
- `pruebas/`: casos de aceptación manual.

Usa una copia privada por cliente o ámbito autorizado. No subas el registro a un repositorio público. El registro no es una base de datos compartida: esta versión es para un editor a la vez. La reproducibilidad depende de mantener la carpeta y dar a la plataforma acceso de lectura y escritura. Si no puede escribir, el asistente devuelve un borrador sin afirmar que lo guardó.

Estructura y enlaces verificados. Prueba conversacional en Codex de Windows pendiente.

## Licencia y responsabilidad

[CC BY-NC 4.0 y aviso sin garantías](LICENSE.md). El material se entrega tal cual, sujeto a los límites previstos por la ley.
