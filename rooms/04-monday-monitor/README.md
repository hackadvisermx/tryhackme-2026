# Monday Monitor

- **Room:** [Monday Monitor](https://tryhackme.com/room/mondaymonitor)
- **Tema:** investigación de actividad Windows con Wazuh y Sysmon
- **Dificultad:** Medium
- **Estado:** Completada (`100%`), validada en TryHackMe
- **Entorno:** Wazuh Dashboard de la VM Browser-Based de TryHackMe

## Alcance y seguridad

La investigación se hizo sobre los eventos ya recopilados por Wazuh. No se ejecutaron comandos del incidente ni se descargaron o ejecutaron sus muestras. Este documento describe el proceso y omite las respuestas de evaluación, la contraseña observada y la flag.

## Preparación de la búsqueda

1. Iniciar la VM y abrir el Wazuh Dashboard desde el enlace que proporciona TryHackMe.
2. En **Explore → Discover**, seleccionar el patrón `wazuh-alerts-*`.
3. Ajustar el intervalo al 29 de abril de 2024, entre las 12:00 y las 20:00, como indica el escenario.
4. Filtrar por el agente `Windows_SwiftSpend2`. Sin este filtro pueden mezclarse eventos del manager Linux con la telemetría del endpoint.
5. En la tabla, revisar `timestamp`, `agent.name`, `data.win.system.eventID`, `data.win.eventdata.image`, `data.win.eventdata.commandLine`, `data.win.eventdata.parentImage` y `data.win.eventdata.parentCommandLine`. Abrir el evento completo cuando haga falta contexto adicional.

## Reconstrucción de actividad

### Acceso inicial

Revisar eventos Sysmon de creación de procesos (Event ID 1) y localizar la actividad de PowerShell que combina una solicitud web con la escritura de un archivo en el equipo. La línea de comando permite determinar qué documento se descargó y en qué contexto se ejecutó la acción. Correlacionar el proceso con su hora, usuario y proceso padre.

### Persistencia

Buscar la creación de tareas programadas y examinar el argumento `/TN` para obtener el nombre configurado. Revisar `/SC` y `/ST` para identificar la periodicidad y la hora. No deducir el nombre de la tarea a partir del identificador ATT&CK que aparezca en una ruta de registro.

La cadena de creación también almacena un valor codificado en el Registro y lo recupera desde PowerShell. Decodificar el valor como texto sin ejecutarlo permite entender la acción prevista por la tarea y distinguirla de la lógica de persistencia que la lanza.

### Cambios de cuentas y acceso a credenciales

Seguir las creaciones de procesos relacionadas con `net.exe` y revisar los argumentos para saber qué cuenta fue modificada y qué dato se configuró. No copiar credenciales al write-up. Después, examinar las rutas e imágenes de proceso asociadas con el acceso a credenciales; contrastar el nombre del ejecutable con su directorio y descripción.

### Exfiltración

Buscar procesos PowerShell cuya línea de comando invoque una solicitud HTTP saliente y revisar el contenido preparado para el envío. Confirmar la relación con el evento del endpoint y registrar la evidencia necesaria para responder la room. La flag del ejercicio se omite de este documento público.

## Consultas y comandos de referencia

En Discover, agregar filtros de campo: `agent.name` igual a `Windows_SwiftSpend2` y `data.win.system.eventID` igual a `1`. Después acotar por términos presentes en `data.win.eventdata.commandLine` o `data.win.eventdata.parentCommandLine`.

Para validar una cadena Base64 que se haya copiado de los logs, decodificarla localmente como texto y no pasarla a `Invoke-Expression` ni a otro intérprete:

```bash
printf '%s' '<cadena-base64>' | base64 --decode
```

## Lecciones

- El proceso padre y la línea de comando completa aportan más contexto que el nombre del ejecutable por sí solo.
- Una tarea programada puede combinar persistencia con contenido guardado en el Registro y decodificado al ejecutarse.
- Los filtros de fecha y de agente evitan mezclar eventos de distintos hosts y periodos.
- Los datos de contraseñas y exfiltración deben tratarse como evidencia sensible aunque aparezcan en un laboratorio.

## Resultado

TryHackMe aceptó las siete respuestas y confirmó la finalización de **Monday Monitor**, con **210 puntos** y el badge **Manic Monday**. El análisis quedó limitado a los registros visibles en Wazuh; no se ejecutó el comportamiento registrado.
