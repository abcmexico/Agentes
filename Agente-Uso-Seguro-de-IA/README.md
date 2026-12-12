# Agente de Uso Seguro de IA para Información Sensible

**Ernesto MC Flores · v0.1.1 · paquete para revisión**

Agente local para Codex en Windows. Ayuda a personal de negocio y cumplimiento a evaluar si un caso puede usar IA, qué datos deben protegerse, qué requisitos verificar y quién debe decidir. México es la base; si interviene otra jurisdicción, lo señala y escala.

## Resultado
Evaluación conversacional, una pregunta por turno, seguida de una ficha Markdown con riesgo, requisito o recomendación, opciones, controles, fuentes fechadas y cargo/área aprobadora.

## Sectores
Call center, cadena de laboratorios, banco/inversiones, auditoría financiera, auditoría de procesos, manufactura, servicios de seguridad, distribución de energéticos y recursos humanos/nómina. Cada ejemplo ficticio contiene happy path, señales de alerta, correcciones, alternativas y aprobador.

## Privacidad
No pegues datos reales ni adjuntes archivos. El agente solo solicita categorías y contexto general. Si recibe datos identificables por error, detiene el análisis, no los repite ni guarda y pide una descripción genérica. No conecta cuentas ni carga datos. La navegación es de solo lectura y usa búsquedas genéricas en fuentes oficiales.

Una cuenta Business puede dar controles contractuales, pero no es permiso general para cargar información del cliente. No-entrenamiento, retención, historial y borrado son conceptos distintos.

## Instalación desde GitHub
Este agente se publica como carpeta propia dentro de [abcmexico/Agentes](https://github.com/abcmexico/Agentes), en `Agente-Uso-Seguro-de-IA/`. Para instalarlo en Windows, copia el [prompt de instalación](INSTALACION.md) en una conversación de Codex o Claude que pueda ejecutar PowerShell local. El instalador clona primero el repositorio en `Downloads` y copia únicamente esta carpeta a `Documentos\ChatGPT\Agente-uso-seguro-de-IA`; detecta las rutas de Windows y crea el destino si falta. Si el destino ya existe, se detiene sin sobrescribirlo.

La instalación desde GitHub requiere que la carpeta ya esté en la rama pública del repositorio. Abrir el paquete en Codex para Windows requiere seleccionar la carpeta que contiene directamente `AGENTS.md`. Claude puede ejecutar el instalador si su entorno tiene acceso al PowerShell local; una conversación web sin ese acceso debe proporcionar el bloque PowerShell para que la persona lo ejecute.

## Inicio rápido
Después de instalar, inicia sin datos reales: “Evalúa un caso hipotético. Sector: manufactura. Finalidad: analizar tendencias de scrap. Datos: métricas agregadas y sintéticas, sin nombres ni parámetros. Herramienta y controles por confirmar. Hazme una pregunta a la vez.”

## Carpetas
- contexto: marco, clasificación, fuentes y matriz de plataformas. Incluye la [guía de anonimización y uso de IA por sector](contexto/Anonimizacion_y_uso_de_IA_por_sector.md), una referencia fechada para call center, laboratorios, manufactura y otros escenarios. Verifica las fuentes vigentes antes de cada evaluación.
- skills: procedimientos del agente.
- memoria: rutina de aprendizaje con aprobación humana.
- proyectos: ficha y nueve escenarios ficticios. Cada caso está en una subcarpeta con contexto y un ejemplo sintético de lo recomendable y lo inadecuado.
- pruebas: criterios de aceptación para revisión humana.

Paquete para revisión. La ejecución conversacional en Codex para Windows aún requiere validación; consulta [estado de pruebas](pruebas/estado-de-pruebas-v0.1.1.md) antes de atribuirle comportamiento verificado. Licencia: CC BY-NC 4.0 para usos no comerciales, con permiso adicional de uso interno empresarial si al menos una persona de la organización tomó un curso impartido por Ernesto MC Flores; sin promesas de funcionamiento ni permiso de comercialización. Consulta [LICENSE.md](LICENSE.md) y [PERMISO-USO-INTERNO.md](PERMISO-USO-INTERNO.md).

