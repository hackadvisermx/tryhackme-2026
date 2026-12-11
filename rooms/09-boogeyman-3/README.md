# Boogeyman 3

- **Room:** [Boogeyman 3](https://tryhackme.com/room/boogeyman3)
- **Tema:** threat hunting de Windows con Elastic, Sysmon y Winlogbeat
- **Dificultad:** Medium
- **Estado:** Completada (`100%`), validada en TryHackMe
- **Puntuación:** 450 puntos
- **Entorno:** Kibana/Elastic de la VM de TryHackMe y acceso de análisis por la VPN del laboratorio

## Alcance y seguridad

La room reúne eventos de Windows de varias estaciones y un controlador de dominio en el índice `winlogbeat-*`. La investigación reconstruye una cadena de phishing, ejecución de scripts, persistencia, robo de credenciales, movimiento lateral y despliegue de ransomware. Se omiten las respuestas exactas, hashes, contraseñas, direcciones e indicadores de infraestructura. No se descargó ni ejecutó ningún payload.

## Flujo de análisis

1. **Preparar la búsqueda.** Abrir Discover en Kibana, seleccionar `winlogbeat-*` y fijar el intervalo temporal indicado por la room. Sin ampliar el intervalo, los eventos del incidente no aparecen en los resultados recientes.
2. **Encontrar la entrada.** Buscar el archivo señuelo o una ejecución de `mshta.exe` en eventos de creación de proceso (Sysmon Event ID 1). Revisar `process.command_line`, `process.pid`, `process.parent.pid`, usuario y host.
3. **Reconstruir la primera estación.** Filtrar por el proceso padre para identificar la copia del archivo, la ejecución con `rundll32.exe` y la tarea programada. Correlacionar los eventos de red con el proceso y la hora para identificar la comunicación C2.
4. **Seguir el acceso a credenciales.** Buscar la ejecución de utilidades de bypass UAC y las líneas de comando relacionadas con la descarga y ejecución de herramientas de extracción de credenciales. Tratar hashes y contraseñas como datos sensibles; no copiarlos a las notas públicas.
5. **Reconstruir el movimiento lateral.** Revisar los comandos de enumeración de recursos compartidos y el contenido del script remoto. La ejecución remota con PowerShell permite enlazar la estación inicial con el segundo equipo; `wsmprovhost.exe` sirve como pista de WinRM en el host destino.
6. **Cerrar la línea de tiempo.** Seguir el segundo uso de Mimikatz, el acceso al controlador de dominio y la solicitud de DCSync. Finalmente, filtrar las descargas iniciadas por PowerShell para identificar la acción de ransomware y confirmar el orden de los eventos.
7. **Validar en la room.** Cada respuesta se contrastó con los registros del laboratorio y se envió con pausas entre comprobaciones. TryHackMe aceptó las quince respuestas y otorgó la insignia de finalización.

## Consultas KQL de partida

En Discover, adapta los filtros al intervalo y a los nombres de campo de la vista de datos:

```text
process.command_line : "*.hta*"
process.parent.name : "mshta.exe"
process.name : "rundll32.exe" and event.category : "network"
process.command_line : "*github*" and process.command_line : "*mimikatz*"
process.command_line : "*IT_Automation.ps1*"
process.command_line : "*Invoke-Command*"
host.name : "DC01*" and process.command_line : "*http*"
```

Para revisar las columnas en Discover, agrega `@timestamp`, `host.name`, `user.name`, `process.name`, `process.pid`, `process.parent.name`, `process.parent.pid`, `process.command_line`, `destination.ip` y `destination.port`. Usa la pestaña de documentos para corroborar el contexto completo antes de fijar una conclusión.

## Lecciones

- En una investigación de varios hosts, combinar la hora, el host, el usuario y el proceso padre permite distinguir actividad relacionada de coincidencias casuales.
- `process.command_line` suele exponer el propósito de procesos legítimos usados de forma maliciosa, como `mshta.exe`, `rundll32.exe`, PowerShell y `fodhelper.exe`.
- Los eventos de red atribuidos a un proceso ayudan a conectar ejecución con infraestructura externa.
- WinRM, el acceso a recursos compartidos y las credenciales recuperadas deben documentarse con manejo restringido; no publicar contraseñas ni hashes en un write-up abierto.

## Resultado

TryHackMe confirmó **Boogeyman 3** completada al `100%`, con **450 puntos** y la insignia **Boogeyman Slayer**. La VM se terminó después de validar las respuestas. No se guardaron credenciales, hashes, logs ni artefactos en Git.

## Referencia consultada

- [Boogeyman 3 — TryHackMe Write-Up](https://prosetesting.prose.sh/boogeyman3) — contraste de la secuencia de investigación en ELK y las consultas de partida.
