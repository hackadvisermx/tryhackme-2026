# Boogeyman 2

- **Room:** [Boogeyman 2](https://tryhackme.com/room/boogeyman2)
- **Tema:** phishing dirigido, análisis estático de macros y forense de memoria
- **Dificultad:** Medium
- **Estado:** Completada (`100%`), validada en TryHackMe
- **Puntuación:** 450 puntos
- **Entorno:** VM Browser-Based Ubuntu y Volatility 3

## Alcance y seguridad

La evidencia incluye un correo con un documento de Word adjunto y una imagen de memoria de Windows de aproximadamente 1 GB. Se inspeccionó la macro como texto; no se habilitaron macros ni se ejecutaron los archivos recuperados. El documento y la imagen de memoria se mantuvieron fuera del repositorio. Se omiten respuestas, credenciales, hashes, rutas e indicadores específicos del reto.

## Flujo de análisis

1. **Inventariar los artefactos.** Listar `~/Desktop/Artefacts` y confirmar los nombres exactos antes de analizar. El correo contiene el documento adjunto codificado; extraerlo como dato permite calcular su hash sin abrirlo en Word.
2. **Leer el correo.** Inspeccionar los encabezados `From`, `To` y `Subject`, además del nombre del adjunto. Si se usa Python, el módulo `email` permite parsear el mensaje y decodificar las partes MIME sin renderizar ni ejecutar contenido activo.
3. **Analizar el documento de forma estática.** Calcular el MD5 y ejecutar `olevba --reveal` sobre el `.doc`. La macro de apertura descarga contenido mediante `Microsoft.XMLHTTP`, lo escribe con `ADODB.Stream` en una ruta del sistema y lo inicia con Windows Script Host. El archivo remoto lleva una extensión que no coincide con el uso que le da la macro.
4. **Reconstruir el árbol de procesos.** Usar `windows.pstree.PsTree` o `windows.pslist.PsList` sobre el volcado para seguir Word, `wscript.exe` y el proceso secundario. Revisar PID y PPID como una relación temporal, no como evidencia aislada.
5. **Buscar actividad de red y archivos.** `windows.netscan.NetScan` ayuda a asociar conexiones con un proceso. `windows.filescan.FileScan` busca objetos de archivo en memoria; `strings` puede servir como triage para encontrar rutas, URLs y comandos de persistencia, pero sus coincidencias se deben validar con el contexto.
6. **Contrastar la persistencia.** Buscar referencias a `schtasks` y PowerShell en las cadenas recuperadas. La tarea programada inicia un comando ofuscado que lee datos del registro y los decodifica antes de ejecutarlos.
7. **Validar en TryHackMe.** Enviar los hallazgos a las preguntas y confirmar su aceptación. Las quince respuestas quedaron aceptadas y la sala mostró la pantalla de finalización.

## Comandos de referencia

Ejecutar dentro de la VM autorizada, usando la ruta real de la evidencia:

```bash
cd ~/Desktop/Artefacts
ls -lah
file <documento-adjunto>
md5sum <documento-adjunto>
olevba --reveal <documento-adjunto>

vol -f <volcado-de-memoria> windows.pstree.PsTree
vol -f <volcado-de-memoria> windows.pslist.PsList
vol -f <volcado-de-memoria> windows.netscan.NetScan
vol -f <volcado-de-memoria> windows.filescan.FileScan
strings -a <volcado-de-memoria> | grep -Ei 'https?://|schtasks|\.doc|\.exe'
```

Los comandos de Volatility pueden tardar varios minutos con imágenes grandes. Limitar la salida con filtros después de guardar el resultado completo facilita la revisión sin perder contexto.

## Lecciones

- Un documento `.doc` puede contener macros; la inspección con `olevba` revela el flujo sin activar el contenido.
- Una extensión de imagen no garantiza que el contenido descargado sea una imagen ni que se vaya a abrir como tal.
- Correlacionar el árbol de procesos con conexiones y objetos de archivo permite atribuir acciones al proceso que las generó.
- La búsqueda de cadenas en memoria es útil para orientar el análisis, pero los resultados se deben corroborar con plugins que entiendan la estructura del sistema.

## Resultado

TryHackMe confirmó **Boogeyman 2** completada al `100%`, con **450 puntos**. La VM se terminó al cerrar el análisis. El repositorio no contiene el correo, el documento, la memoria, credenciales ni respuestas.

## Referencia consultada

- [Boogeyman 2: Macros and Memory Dumps](https://blog.janalhorn.de/tryhackme-boogeyman-2-walkthrough-macros-and-memory-dumps/) — contraste de la estructura del artefacto y el flujo de análisis de memoria.
