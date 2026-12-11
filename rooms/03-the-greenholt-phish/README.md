# The Greenholt Phish

- **Room:** [The Greenholt Phish](https://tryhackme.com/room/phishingemails5fgjlzxc)
- **Tema:** análisis de encabezados de correo, autenticación de dominio y triage de adjuntos
- **Dificultad:** Easy
- **Estado:** Completada (`100%`), validada en TryHackMe
- **Entorno:** VM Browser-Based de TryHackMe

## Alcance y seguridad

El laboratorio proporciona un mensaje `.eml` con un adjunto sospechoso. El análisis se limitó a los encabezados y a metadatos del archivo dentro de la VM autorizada. El adjunto no se ejecutó y ni el mensaje ni el archivo se guardaron en este repositorio.

Este write-up registra el método y los hallazgos de aprendizaje; omite las respuestas de evaluación y los indicadores completos.

## Flujo de análisis

1. Abrir el mensaje como texto y revisar `Subject`, `From`, `Reply-To` y `Return-Path`.
2. Leer la cadena `Received` desde el salto más antiguo hacia el más reciente. El primer servidor que recibió el mensaje aporta la IP de origen que debe investigarse; no confundirla con las IP de relays posteriores ni con nombres insertados por el emisor.
3. Consultar WHOIS/RDAP para asociar la IP con el titular de la red. El dato de registro puede diferir del nombre comercial que aparece en el hostname o de respuestas de guías antiguas; registrar la fuente y validar la respuesta esperada por la plataforma.
4. Consultar los registros TXT SPF y DMARC del dominio de `Return-Path`. Comparar la política publicada con el servidor de origen y con los resultados de autenticación incluidos en el mensaje.
5. Extraer del correo el adjunto, sin abrirlo, y registrar nombre, tamaño, hash SHA-256 y tipo real.
6. Buscar el hash existente en VirusTotal para consultar tamaño y clasificación de formato. No volver a subir una muestra ya identificada ni ejecutarla.
7. Enviar las respuestas en TryHackMe y comprobar el mensaje de finalización.

## Comandos de referencia

Ejecutar dentro del entorno autorizado y ajustar el nombre del archivo:

```bash
# Revisar los encabezados relevantes
grep -iE '^(subject|from|reply-to|return-path|received):' challenge.eml

# Consultas DNS de autenticación
dig TXT <dominio> +short
dig TXT _dmarc.<dominio> +short

# Sobre una copia del adjunto dentro de la VM
sha256sum '<adjunto>'
file '<adjunto>'
stat -c '%s bytes' '<adjunto>'
```

## Indicadores de phishing observados

- El mensaje presentaba una discrepancia entre el remitente visible y la dirección de respuesta.
- La cadena `Received` vinculaba el origen con infraestructura de alojamiento, no con el proveedor esperado por el dominio.
- La extensión declarada del adjunto no coincidía con su formato real. El hash permitió consultar los metadatos en VirusTotal sin ejecutar el archivo.
- La presencia de SPF y DMARC publicados no demuestra por sí sola que un mensaje concreto haya pasado esas comprobaciones: hay que leer los resultados de autenticación y evaluar la ruta de entrega.

## Resultado

TryHackMe aceptó las doce respuestas y confirmó la finalización de **The Greenholt Phish**, con **360 puntos** y el badge **Phish Hunter**. Para el campo de organización WHOIS, la respuesta aceptada por TryHackMe fue **HostPapa**. Algunas guías antiguas identifican al proveedor como Hostwinds basándose en el hostname; conviene distinguir el nombre de infraestructura del titular de red que muestra el registro actual.

La muestra y el adjunto permanecieron en la VM del laboratorio. No se incluyeron respuestas, hashes ni artefactos descargados en el repositorio.
