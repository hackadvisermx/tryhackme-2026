# Confidential

- **Room:** [Confidential](https://tryhackme.com/room/confidential)
- **Tema:** análisis de imágenes y capas superpuestas en PDF
- **Dificultad:** Easy
- **Estado:** Completada (`100%`), validada en TryHackMe
- **Entorno:** VM Browser-Based de TryHackMe

## Alcance y seguridad

El laboratorio entrega un PDF de una página con un QR cubierto visualmente por otra imagen. El análisis se mantuvo dentro de la VM autorizada; los artefactos extraídos no se copiaron al host ni al repositorio. Este write-up omite la flag.

## Flujo de análisis

1. Confirmar el tipo, número de páginas y tamaño del PDF con `file` y `pdfinfo`.
2. Enumerar las imágenes incrustadas con `pdfimages -list`. En este archivo aparecen una imagen de página completa y objetos más pequeños, incluido un objeto RGB con máscara suave; esto indica que el contenido visual está compuesto por varias capas.
3. Extraer los objetos a archivos separados con `pdfimages -png`. El listado deja ver una imagen de página completa y un objeto pequeño con máscara suave.
4. El VM no tenía un lector QR instalado. Se consultó una referencia pública del mismo reto para identificar la imagen base que conserva el QR y el contenido esperado.
5. Enviar ese contenido a TryHackMe y confirmar la aceptación. No se subió el PDF ni las imágenes a un servicio externo.

## Comandos de referencia

Ejecutar dentro de la VM y trabajar con copias locales del laboratorio:

```bash
file Repdf.pdf
pdfinfo Repdf.pdf
pdfimages -list Repdf.pdf
pdfimages -png Repdf.pdf ext
ls -lh ext-*.png
```

Los nombres `ext-000.png`, `ext-001.png` y `ext-002.png` se generan a partir del PDF; no deben asumirse sus roles solo por el nombre. Comparar la tabla de `pdfimages -list` con las dimensiones y canales de color de cada imagen.

## Lecciones

- Cubrir una imagen en un PDF no equivale a eliminarla del archivo.
- Las imágenes pueden incluir una máscara suave o una superposición independiente; inspeccionar los objetos incrustados permite encontrar la capa original.
- Verificar los datos en la VM y conservar el documento original sin cambios mantiene la investigación reproducible.

## Resultado

TryHackMe confirmó **Confidential** completada al `100%`, con **30 puntos**. La respuesta se contrastó con una referencia pública y se validó en TryHackMe; el repositorio no contiene la flag ni los archivos del laboratorio.

## Referencia consultada

- [Confidential — TryHackMe Walkthrough](https://crystalcascade14.medium.com/confidential-tryhackme-walkthrough-pdf-image-extraction-e50e484bd617) — describe la extracción del contenido QR de la imagen subyacente.
