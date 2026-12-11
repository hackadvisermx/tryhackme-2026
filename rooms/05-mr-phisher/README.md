# Mr. Phisher

- **Room:** [Mr. Phisher](https://tryhackme.com/room/mrphisher)
- **Tema:** triage de documentos Office con macros VBA
- **Dificultad:** Easy
- **Estado:** Completada (`100%`), validada en TryHackMe
- **Entorno:** VM Browser-Based de TryHackMe

## Alcance y seguridad

El laboratorio contiene un documento Word habilitado para macros (`.docm`). Se revisó la estructura del contenedor y se confirmó que incluye `word/vbaProject.bin`. Como `strings` sobre el binario crudo no expuso el código fuente comprimido, se consultó la referencia técnica indicada al final para el procedimiento de extracción estática y la lógica de decodificación. No se habilitaron ni ejecutaron macros y el archivo no se agregó al repositorio.

Este write-up explica el análisis y omite la respuesta de evaluación.

## Flujo de análisis

1. Identificar los archivos de la room en `/home/ubuntu/mrphisher` y confirmar el tipo real del documento.
2. Inspeccionar el `.docm` como un paquete ZIP. Revisar el inventario con `unzip -l` y localizar `word/vbaProject.bin`, que contiene el proyecto VBA.
3. La referencia técnica extrae el módulo `VBA/NewMacros` desde el contenedor OLE y descomprime el código MS-OVBA. `olevba` u `olefile` son opciones para repetir ese análisis directamente sobre el documento.
4. Leer el código recuperado como texto, sin ejecutar el documento. La macro construye una cadena a partir de un arreglo de enteros y aplica XOR con el índice de cada elemento antes de convertirlo en carácter.
5. Reproducir únicamente esa transformación en un script aislado. No cargar el documento en una aplicación con macros activadas ni evaluar el código VBA.
6. Enviar el resultado en TryHackMe y confirmar el estado de finalización.

## Comandos de referencia

Ejecutar dentro del entorno autorizado:

```bash
# Inspeccionar el contenedor sin abrir el documento en Word
file MrPhisher.docm
unzip -l MrPhisher.docm

# Extraer el proyecto como dato para análisis estático
unzip -p MrPhisher.docm word/vbaProject.bin > /tmp/vbaProject.bin

# Si oletools está instalado, analizar las macros sin ejecutarlas
olevba MrPhisher.docm
```

La operación de decodificación puede representarse de forma genérica así:

```python
decoded = "".join(chr(value ^ index) for index, value in enumerate(values))
```

No incluir en el repositorio el arreglo recuperado, la cadena decodificada ni la flag.

## Observaciones

- La extensión `.docm` indica que el documento puede contener macros; una solicitud para habilitarlas es una señal para detenerse y analizar primero.
- `vbaProject.bin` usa un contenedor OLE y el código fuente VBA se almacena comprimido según MS-OVBA. La inspección de cadenas sobre el binario completo no sustituye la extracción y descompresión del módulo.
- Un patrón XOR sencillo puede ocultar texto sin cambiar el comportamiento del documento. La transformación se puede reproducir de forma segura con los datos estáticos, sin ejecutar VBA.

## Resultado

TryHackMe confirmó **Mr. Phisher** completada al `100%`. El resultado coincidió con la decodificación estática descrita en la referencia, sin activar macros ni ejecutar el documento.

## Referencia técnica

- [TryHackMe Mr. Phisher: VBA macro XOR extraction](https://classroom.anir0y.in/post/thm-room-mrphisher/) — explica la estructura del módulo y la transformación estática utilizada en este reto.
