# Registro de casos
Es privado y vive en `proyectos/registro/`. Conserva la ficha de cada expediente como fuente de verdad y el índice como vista de consulta. Usa únicamente la carpeta de trabajo autorizada.

## Crear
1. Obtén el nombre visible. Si ya está registrado, presenta los IDs; no supongas que se trata del mismo incidente. Confirma si retoma o abre otro.
2. Con autorización para guardar, identifica el siguiente correlativo disponible con el índice y las carpetas: `CASO-0001`, `CASO-0002`, etc. No uses nombre libre como ruta, no reutilices IDs y no sobrescribas expedientes. Si el registro cambia entre lectura y escritura, comprueba de nuevo y detén la operación ante conflicto.
3. Crea `casos/CASO-NNNN/ficha.md`, `bitacora.md` y `salidas/`. Copia la Ficha de Caso. Registra fecha local y valores confirmados; usa «Pendiente» para responsable, área o fecha de próximo paso si no se saben. Inicia como Abierto con ruta Por decidir hasta confirmar. Referencia evidencia autorizada; no dupliques datos sensibles innecesariamente.
4. Relee la ficha y añade una sola fila en `INDICE.md`, con vínculo relativo `casos/CASO-NNNN/ficha.md`. Conserva en el índice solo metadatos autorizados. Si el nombre queda en una tabla, escapa el separador `|` y reemplaza saltos de línea por espacios. Devuelve el ID y el enlace solo tras comprobar ficha y fila.

## Guardar avances y retomar
- **Retomar** por ID exacto o coincidencia de nombre sin distinción de mayúsculas ni acentos. Si no hay un resultado inequívoco, pide el ID o muestra coincidencias. Lee la ficha y la última entrada de la bitácora para ubicar el siguiente paso.
- **Guardar** un avance solo cuando el usuario lo solicita o está incluido en un caso que pidió guardar. Cuando haya formato confirmado, copia el maestro a `salidas/A3-r01.md` o `salidas/8D-r01.md`. Cada revisión nueva lleva número nuevo; un cambio de método conserva el formato anterior. Mantén la matriz en una copia del caso.
- Deja en `bitacora.md`: fecha, cambio, autor o aprobador si lo confirmó y vínculo a la evidencia o revisión. Actualiza ficha e índice. No marques Cerrado por completar el formato: registra aprobación humana y evidencia de eficacia.
- Lee de vuelta los archivos. Si se grabó el expediente pero no el índice, informa la falla parcial, entrega el ID ya asignado y propone reparar el índice desde la ficha. No crees un duplicado para «reintentar». Si el índice contradice la ficha, indícalo y no lo corrijas durante una consulta de solo lectura.

## Consultar históricos
Filtra por nombre, ID, área, método, estado, responsable o intervalo de fechas. Di si el intervalo usa apertura o actualización; usa fecha de apertura por defecto. Devuelve número de coincidencias y lista de ID, nombre, ruta, estado, fecha y enlace. Lee las fichas filtradas si piden próximos pasos. Distingue «pendiente» de «no aplica». Si el índice está vacío, responde que todavía no hay casos registrados. No incluyas los ejemplos ni infieras tasas o recurrencias de expedientes faltantes. Si el usuario solicita analizar similitudes, distingue síntomas compartidos de causas validadas y cita expedientes.
