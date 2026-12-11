# Mayhem

- **Room:** [Mayhem](https://tryhackme.com/room/mayhemroom)
- **Tema:** análisis forense de tráfico y protocolo Havoc C2
- **Dificultad:** Medium
- **Estado:** Completada (`100%`), validada en TryHackMe
- **Puntuación:** 180 puntos
- **Entorno:** análisis aislado del PCAP con TShark en el contenedor de laboratorio

## Alcance

La evidencia consiste en un ZIP que contiene `traffic.pcapng`. Se verificó el MD5 indicado por TryHackMe antes de extraerlo. El PCAP y los binarios recuperados se mantuvieron fuera del repositorio; no se ejecutó el ejecutable transferido en la captura. Este write-up describe cómo reconstruir los hallazgos y omite flags, credenciales y respuestas exactas.

## Flujo de análisis

1. **Validar y extraer la evidencia.** Confirmar el hash del ZIP, listar su contenido y extraer la captura en el entorno aislado. El archivo contiene una sola captura de red.
2. **Perfilar los protocolos.** Usar estadísticas de TShark para encontrar la comunicación HTTP entre el host comprometido y el servidor. La captura incluye solicitudes de descarga a un servidor en el puerto `1337` y muchas solicitudes `POST` al canal C2 en el puerto `80`.
3. **Revisar los objetos HTTP.** Exportar `install.ps1` y los ejecutables transferidos. El script de PowerShell descarga un archivo disfrazado con el nombre de una aplicación legítima y lo inicia. La estructura de registro y los mensajes C2 identifican el protocolo del agente Demon de Havoc; el archivo no se ejecutó.
4. **Encontrar el registro del agente.** En el primer `POST` del agente, identificar el marcador de protocolo `0xdeadbeef` y el comando de registro. En ese paquete el encabezado ocupa 20 bytes; los 32 bytes siguientes contienen la clave AES y los 16 bytes posteriores contienen el IV. Estos valores se extraen de la evidencia local y no se publican aquí.
5. **Descifrar el canal C2.** Los datos del agente usan AES-256-CTR. Para cada mensaje se reinicia el contador con el IV de registro. En las solicitudes del agente, descartar primero el encabezado de 20 bytes; en las respuestas del servidor, separar el encabezado de 12 bytes antes del texto cifrado. Correlacionar cada respuesta del servidor con la siguiente salida del agente.
6. **Reconstruir las acciones.** Decodificar como UTF-8 la salida de comandos de Windows y buscar los resultados de enumeración de identidad, configuración de red, comandos impresos, creación de cuenta y lectura de archivos. Contrastar la ruta descubierta con el contenido exfiltrado de ese archivo.
7. **Validar en la room.** Enviar cada hallazgo a su pregunta correspondiente y esperar la confirmación antes de continuar. TryHackMe aceptó las seis respuestas y mostró la pantalla de finalización.

## Comandos de triage

```bash
md5sum evidence.zip
unzip -l evidence.zip
unzip evidence.zip -d evidence

tshark -r evidence/traffic.pcapng -q -z io,phs
tshark -r evidence/traffic.pcapng -q -z conv,tcp
tshark -r evidence/traffic.pcapng -Y http.request \
  -T fields -e frame.number -e ip.src -e ip.dst \
  -e http.request.method -e http.host -e http.request.uri
tshark -r evidence/traffic.pcapng --export-objects http,/tmp/mayhem-http
```

Para automatizar AES-CTR, usar una biblioteca criptográfica mantenida y pasarle únicamente los bytes cifrados, la clave y el IV obtenidos del paquete de registro. No reutilizar la clave de esta captura fuera de este análisis. Algunos campos del protocolo son binarios; eliminar el encabezado no basta para que toda la salida sea texto, así que también hay que interpretar la estructura interna y correlacionar los IDs de comando.

## Hallazgos y lecciones

- El volumen de solicitudes `POST` por sí solo no revela las acciones: el contenido C2 está cifrado y el paquete de registro aporta el material necesario para descifrarlo.
- El nombre del ejecutable transferido no es evidencia de que sea legítimo. La cadena de descarga, la inspección estática y el comportamiento C2 aportan contexto adicional.
- La salida recuperada permite correlacionar identidad, configuración IPv6, comandos del operador, persistencia local y acceso a un archivo con información sensible.
- Las direcciones de red, identificadores, credenciales y flags pertenecen a la evidencia simulada del reto; se excluyen del repositorio.

## Resultado

TryHackMe confirmó **Mayhem** completada al `100%`, con **180 puntos**. Las seis respuestas fueron aceptadas. El PCAP, el malware extraído, las flags y las credenciales no se incluyeron en Git.

## Referencia consultada

- [TryHackMe Mayhem: Havoc C2 PCAP forensics with AES-256-CTR decryption](https://classroom.anir0y.in/post/thm-room-mayhemroom/) — referencia pública consultada para contrastar la estructura del registro Havoc y los encabezados del canal cifrado.
