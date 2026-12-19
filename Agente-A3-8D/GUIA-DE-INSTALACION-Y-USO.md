# Instalar y usar el agente A3/8D en Windows
Ernesto MC Flores · v0.4.1

Si es tu primera vez, sigue primero la [práctica guiada en el README](README.md). Esta guía amplía los pasos para guardar, retomar y consultar.

Consulta también la [guía de la skill A3/8D](skills/decidir-a3-o-8d/README.md) para comprobar el comportamiento con datos ficticios.

## Antes de usarlo en una empresa

Si eres alumno o lector de Ernesto MC Flores, puedes aplicar este agente al trabajo interno **solo con autorización expresa de tu empresa**. Antes de cargar casos reales, valida qué herramienta de IA y qué datos autorizó. Si no cuentas con permiso, usa los ejercicios ficticios. Lee el [permiso de uso interno](PERMISO-USO-INTERNO.md).

## 1. Descargar e instalar
1. Descarga solo [el ZIP del agente](https://github.com/abcmexico/Agentes/raw/refs/heads/main/Agente-A3-8D/Solucion-de-Problemas-A3-o-8D-v0.4.1.zip) desde esta carpeta de GitHub. En la pantalla del archivo, usa el botón de descarga. No descargues el repositorio completo para este piloto: una carpeta superior usa el carácter `|`, que Windows no admite en los nombres de carpeta.
2. En el Explorador de archivos, clic derecho sobre el ZIP → **Extraer todo**. Guárdalo en una ubicación privada con permiso de escritura. Abre la carpeta extraída `Solucion-de-Problemas-con-Evidencia`. Ahí deben verse `AGENTS.md`, `README.md`, `plantillas` y `proyectos`. No abras el ZIP sin extraer ni solo la carpeta de plantillas.
3. En Codex instalado en Windows, abre esa carpeta como proyecto local. Usa el asistente donde tu cuenta admite lectura y escritura en el proyecto. No necesitas instalar un MCP, paquetes, Git ni ejecutar scripts adicionales. Este paquete es Markdown: se invoca leyendo el manual, no depende de que aparezca en un selector de skills. [Guía oficial de skills de OpenAI](https://learn.chatgpt.com/docs/build-skills).

## 2. Verificar con un proyecto de práctica
En un chat de ese proyecto, pega esto:
> Lee AGENTS.md. Quiero abrir y guardar un caso ficticio llamado «Rebaba en lote de práctica». Usa solo la primera fase de ejemplos/Caso-de-Practica.md y explícame qué ruta recomiendas. No avances al llenado hasta que confirme.

Como diste nombre y autorización de guardar, espera un ID, por ejemplo `CASO-0001`, una ficha y una fila en `proyectos/registro/INDICE.md`. Si omites el nombre, debe preguntártelo; si la carpeta no permite escritura, debe reportarlo, no prometer una guarda. Verifica tú que el expediente exista en el Explorador.

Si ya vienes con un caso, la primera pregunta será sobre exposición o contención. Para profundizar tras encauzar el riesgo inmediato, conserva las fuentes y los pendientes del caso, incluido quién revisará el riesgo residual y cuándo.

## 3. Llenar el formato y guardar avances
> Retoma CASO-0001. Confirmo la ruta A3 para la práctica. Guíame por la primera sección y guarda el borrador solo con hechos comprobados. Deja como pendiente lo que no tenga evidencia.

Usa el ID que realmente generó. Si tu caso exige 8D, confirma esa ruta y aplica el formato que exige el cliente o sitio. Puedes pedir: «Muéstrame qué evidencia falta, quién podría confirmarla y qué cambiaría de ruta». El agente no decide liberación, retiro de contención ni cierre. Cada borrador guardado lleva revisión, y el índice no reemplaza la ficha.

## 4. Retomar y consultar desde otro chat
Abre un chat nuevo en **la misma carpeta**:
> Lee AGENTS.md. Retoma CASO-0001. Muéstrame la última revisión, los pendientes y el siguiente paso.

Para buscar varios:
> Lee AGENTS.md. Lista los casos 8D abiertos de Calidad, por fecha de apertura, y enlaza cada ficha. No modifiques nada.

Si el índice está vacío, la respuesta correcta es «sin casos registrados en esta copia». Los ejercicios incluidos no aparecen por defecto en el histórico.

## 5. Si algo no funciona
- **No encuentra AGENTS.md:** confirma que abriste el directorio extraído que contiene ese archivo.
- **No guarda:** verifica que puedes escribir en esa carpeta y que autorizaste la creación del expediente. No subas datos reales para comprobarlo.
- **Faltan casos:** revisa si abriste otra copia o cliente. No mezcles índices ni subas casos para recuperarlos.
- **Tienes una versión nueva:** conserva la copia anterior como respaldo. No sobreescribas la carpeta del registro con un ZIP nuevo. Mantén el historial privado, migra una copia y verifica conteo, enlaces y últimas revisiones antes de reemplazar el original.

Comienza con datos ficticios y usa una carpeta privada por cliente. Un editor a la vez. No agregues casos reales a este repositorio público. Para aceptación funcional consulta [las pruebas](pruebas/aceptacion.md).
