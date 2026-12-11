# TShark Challenge II: Directory

- **Room:** [TShark Challenge II: Directory](https://tryhackme.com/room/tsharkchallengestwo)
- **Tema:** análisis de tráfico de red con TShark y VirusTotal
- **Dificultad:** Easy
- **Estado:** Completada (`100%`), validada en TryHackMe
- **Entorno:** VM Browser-Based de TryHackMe; contenedor Docker opcional para VPN y herramientas

## Alcance y seguridad

La room indica que los archivos de ejercicio contienen ejemplos reales. El PCAP y los artefactos deben abrirse y analizarse dentro de la VM proporcionada por TryHackMe. Este write-up no incluye muestras ni credenciales.

## Objetivo

Investigar una alerta asociada a un índice de directorio expuesto, correlacionando consultas DNS, solicitudes HTTP, una primera conexión TCP y un ejecutable descargado.

## Flujo de análisis

1. Confirmar que la máquina de laboratorio está iniciada y abrir `~/Desktop/exercise-files` dentro de la VM.
2. Identificar el archivo `directory-curiosity.pcap` y trabajar sobre una copia dentro del laboratorio.
3. Enumerar consultas DNS y extraer los dominios observados.
4. Correlacionar el dominio sospechoso con las solicitudes HTTP y seguir el primer stream TCP en formato ASCII.
5. Exportar los objetos HTTP desde TShark/Wireshark dentro de la VM.
6. Calcular el SHA-256 del ejecutable exportado y consultar sus metadatos en VirusTotal.
7. Registrar las respuestas de la room solo en TryHackMe y conservar en este repositorio la metodología, no las muestras.

## Comandos de referencia

Ejecutar dentro de la VM o del contenedor autorizado, ajustando la ruta al archivo local:

```bash
tshark -r directory-curiosity.pcap -Y 'dns' \\
  -T fields -e frame.number -e ip.src -e ip.dst -e dns.qry.name

tshark -r directory-curiosity.pcap -Y 'http.request' \\
  -T fields -e frame.number -e ip.src -e http.host -e http.request.uri

tshark -r directory-curiosity.pcap -qz conv,tcp
tshark -r directory-curiosity.pcap -qz follow,tcp,ascii,0

# Exportación de objetos HTTP: realizarla desde la VM para mantener el alcance.
tshark -r directory-curiosity.pcap --export-objects http,./http-objects

sha256sum ./http-objects/<ejecutable>
file ./http-objects/<ejecutable>
```

## Qué observar

- **DNS:** dominios consultados y relación entre cliente y resolvedor.
- **HTTP:** host, URI, número de solicitudes y encabezados del servidor.
- **TCP stream:** respuesta ASCII, índice de directorio y cantidad de archivos listados.
- **Objeto descargado:** nombre, tipo real y hash; no ejecutar la muestra.
- **VirusTotal:** revisar los campos solicitados por la room y documentar solo los valores necesarios.

## Resultado validado

La room fue completada en la cuenta `hackadvisermx`. TryHackMe confirmó las diez respuestas y mostró la pantalla **Room completed**, con 300 puntos y el badge **Packet Master**.

La resolución se hizo respetando el alcance del laboratorio: el PCAP y el ejecutable permanecieron en la VM Browser-Based, y el contenedor Docker se utilizó únicamente para la conectividad VPN y herramientas auxiliares.

