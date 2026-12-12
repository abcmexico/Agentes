# Instalación desde GitHub en Windows

El agente está en [abcmexico/Agentes](https://github.com/abcmexico/Agentes), dentro de `Agente-Uso-Seguro-de-IA/`. El instalador conserva una copia clonada del repositorio en `Downloads` y copia solo la carpeta del agente al destino predeterminado `Documentos\ChatGPT\Agente-uso-seguro-de-IA`.

El proceso requiere Git para Windows y acceso local a PowerShell. Detecta automáticamente las ubicaciones conocidas de Documentos y Descargas, incluidas las carpetas redirigidas. Si el destino ya existe, se detiene sin modificarlo. Si la carpeta del agente aún no está en GitHub, también se detiene sin crear una instalación incompleta.

## Prompt para Codex o Claude

Copia el prompt completo y pégalo en una conversación de Codex o Claude. Para ejecutar la instalación, esa sesión debe tener acceso al PowerShell de este equipo. Si solo es una conversación web sin acceso al equipo, debe entregarte el bloque PowerShell para que lo ejecutes tú y no afirmar que instaló el agente.

````text
Instala en este equipo Windows el agente público Agente de Uso Seguro de IA.

Origen: https://github.com/abcmexico/Agentes.git
Subcarpeta dentro del repositorio: Agente-Uso-Seguro-de-IA
Destino predeterminado: carpeta conocida Documentos\ChatGPT\Agente-uso-seguro-de-IA

Usa PowerShell. Primero detecta automáticamente las rutas conocidas de Documentos y Descargas, incluyendo ubicaciones redirigidas. Clona el repositorio en una carpeta nueva dentro de Descargas y, desde esa copia local, copia únicamente la subcarpeta Agente-Uso-Seguro-de-IA al destino. Crea las carpetas de destino que falten.

Antes de copiar, confirma que el clon contiene AGENTS.md, README.md, contexto y skills. Si Git no está instalado, la clonación falla, la subcarpeta no existe o falta un archivo requerido, detente, explica el motivo y no crees una instalación parcial. Si el destino final ya existe, no lo sobrescribas: muestra la ruta y pregunta qué hacer.

Ejecuta y muestra en PowerShell el siguiente bloque. No uses información real de clientes. No conectes cuentas, no cambies configuraciones, no publiques cambios y no afirmes que terminó hasta comprobar que el destino contiene AGENTS.md.

```powershell
$ErrorActionPreference = 'Stop'

$repoUrl = 'https://github.com/abcmexico/Agentes.git'
$agentFolder = 'Agente-Uso-Seguro-de-IA'
$documents = [Environment]::GetFolderPath([Environment+SpecialFolder]::MyDocuments)
if ([string]::IsNullOrWhiteSpace($documents)) {
    if ([string]::IsNullOrWhiteSpace($env:USERPROFILE)) { throw 'Windows no devolvió la ruta de Documentos ni existe USERPROFILE.' }
    $documents = Join-Path $env:USERPROFILE 'Documents'
}

$downloads = $null
$shellFoldersKey = 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\User Shell Folders'
try {
    $shellFolders = Get-ItemProperty -LiteralPath $shellFoldersKey -ErrorAction Stop
    $downloadsProperty = $shellFolders.PSObject.Properties['{374DE290-123F-4565-9164-39C4925E467B}']
    if ($downloadsProperty -and -not [string]::IsNullOrWhiteSpace([string]$downloadsProperty.Value)) {
        $downloads = [Environment]::ExpandEnvironmentVariables([string]$downloadsProperty.Value)
    }
} catch { }
if ([string]::IsNullOrWhiteSpace($downloads)) {
    if ([string]::IsNullOrWhiteSpace($env:USERPROFILE)) { throw 'Windows no devolvió la ruta de Descargas ni existe USERPROFILE.' }
    $downloads = Join-Path $env:USERPROFILE 'Downloads'
}
New-Item -ItemType Directory -Path $downloads -Force | Out-Null

$targetParent = Join-Path $documents 'ChatGPT'
$destination = Join-Path $targetParent 'Agente-uso-seguro-de-IA'
if (Test-Path -LiteralPath $destination) {
    throw "El destino ya existe; no se modificó: $destination. Revisa esa carpeta y decide manualmente si deseas actualizarla."
}

if (-not (Get-Command git -ErrorAction SilentlyContinue)) {
    throw 'Git no está instalado o no está en PATH. Instala Git para Windows y vuelve a intentarlo.'
}

$cloneName = 'Agentes-instalacion-' + (Get-Date -Format 'yyyyMMdd-HHmmss')
$clonePath = Join-Path $downloads $cloneName
while (Test-Path -LiteralPath $clonePath) {
    $cloneName = 'Agentes-instalacion-' + (Get-Date -Format 'yyyyMMdd-HHmmss') + '-' + [guid]::NewGuid().ToString('N').Substring(0,8)
    $clonePath = Join-Path $downloads $cloneName
}

Write-Output "Clonando el repositorio en: $clonePath"
git clone --depth 1 -- $repoUrl $clonePath
if ($LASTEXITCODE -ne 0) { throw "Falló git clone. Revisa la conexión y la salida de Git. No se instaló el agente." }

$source = Join-Path $clonePath $agentFolder
$required = @('AGENTS.md','README.md','contexto','skills')
if (-not (Test-Path -LiteralPath $source -PathType Container)) {
    throw "La carpeta $agentFolder todavía no existe en la copia pública de GitHub. No se instaló el agente."
}
foreach ($item in $required) {
    if (-not (Test-Path -LiteralPath (Join-Path $source $item))) {
        throw "Falta el elemento requerido '$item' en $source. No se instaló el agente."
    }
}

New-Item -ItemType Directory -Path $targetParent -Force | Out-Null
New-Item -ItemType Directory -Path $destination | Out-Null
Copy-Item -Path (Join-Path $source '*') -Destination $destination -Recurse -Force
if (-not (Test-Path -LiteralPath (Join-Path $destination 'AGENTS.md') -PathType Leaf)) {
    throw "La copia no quedó completa; revisa manualmente: $destination"
}

Write-Output "Instalación copiada en: $destination"
Write-Output "Copia fuente conservada en Descargas: $clonePath"
Write-Output 'Abre esa carpeta en Codex para Windows para iniciar el agente.'
```
````

## Después de instalar

Abre en Codex para Windows la carpeta `Documentos\ChatGPT\Agente-uso-seguro-de-IA`, que contiene directamente `AGENTS.md`. Lee también `README.md` y `AGENTS.md`. Inicia con un caso ficticio o categorías generales; no pegues datos reales ni adjuntes archivos.

No requiere conectar cuentas ni instalar conectores. La verificación web requiere navegación disponible; de lo contrario, el agente marcará la revisión como pendiente. La matriz de plataformas es una referencia fechada; las fuentes oficiales deben verificarse de nuevo en cada evaluación.

## Mantenimiento

Guarda solo lecciones generales desidentificadas con aprobación humana en `memoria/LECCIONES_APROBADAS.md`. Para actualizar, revisa primero la carpeta instalada; el instalador no sobrescribe una instalación existente.
