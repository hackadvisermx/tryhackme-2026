# The Silverline Disclosure

- **Room:** [The Silverline Disclosure](https://tryhackme.com/room/thesilverlinedisclosure)
- **Tema:** análisis forense de Windows e investigación de una posible fuga de datos
- **Dificultad:** Medium
- **Estado:** Completada (`100%`), validada en TryHackMe
- **Entorno:** estación forense Windows de TryHackMe; conexión RDP mediante el contenedor VPN reutilizado

## Alcance

El ejercicio consiste en reconstruir la actividad de un usuario en una estación de trabajo Windows compartida. La investigación utiliza artefactos del sistema de archivos, el registro, accesos recientes, el historial del navegador y la papelera para construir una cronología y comprobar indicios de preparación y transferencia de información.

Este documento describe el método de análisis y no publica respuestas de evaluación, credenciales, datos extraídos ni artefactos del laboratorio.

## Flujo de investigación

1. Iniciar la máquina forense del room y conectarse solo por los medios autorizados de TryHackMe.
2. Extraer el paquete de evidencia a un directorio de trabajo, conservar la imagen original y registrar las rutas relevantes.
3. Construir una línea de tiempo a partir de `$MFT`, el diario USN y accesos directos (`.lnk`). Correlacionar creación, modificación, eliminación y acceso; no asumir que el tiempo de un acceso directo equivale al primer acceso al archivo de destino.
4. Revisar `UsrClass.dat` para ShellBags. Reconstruir la jerarquía de carpetas con `BagMRU` y contrastar sus marcas de tiempo con la línea de tiempo y los accesos directos.
5. Revisar `NTUSER.DAT`, en particular `WordWheelQuery` y su lista MRU, para interpretar las búsquedas del Explorador en el orden correcto.
6. Analizar el historial y las cookies de Chrome para identificar búsquedas y actividad de transferencia. Diferenciar creación, actualización y último acceso de una cookie: son eventos distintos.
7. Examinar la papelera y sus pares `$I`/`$R` para recuperar el nombre y la ruta original de un archivo eliminado, junto con sus metadatos.
8. Recuperar el archivo comprimido y examinar su inventario sin ejecutar documentos. Correlacionar el contenido con el resto de la cronología y registrar únicamente conclusiones necesarias.
9. Validar las respuestas en TryHackMe con pausas razonables entre envíos y comprobar el estado de finalización del room.

## Artefactos y herramientas

| Artefacto | Qué aporta | Precaución |
|---|---|---|
| `$MFT` y USN Journal | Actividad y cambios en archivos | Un registro aislado no demuestra intención ni apertura de contenido |
| Accesos directos `.lnk` y Jump Lists | Destinos usados y contexto de acceso | Correlacionar con otras fuentes y revisar rutas completas |
| `UsrClass.dat` / ShellBags | Carpetas navegadas en Explorer | La última escritura de una clave no siempre es el instante exacto de apertura |
| `NTUSER.DAT` / `WordWheelQuery` | Términos buscados en Explorer | Decodificar `MRUListEx`; no ordenar por nombre de valor |
| Historial y cookies de Chrome | Búsquedas y actividad web | Distinguir `creation_utc`, `last_access_utc` y `last_update_utc` |
| Papelera `$I` / `$R` | Metadatos y contenido recuperable | `$I` conserva información de origen; `$R` contiene el objeto |

Herramientas usadas o equivalentes: Registry Explorer, Timeline Explorer, ChromeHistoryView, ChromeCookiesView, MFTECmd y utilidades nativas de Windows. Para un análisis repetible, documentar las versiones y zonas horarias de las herramientas.

## Buenas prácticas

- Analizar copias y conservar intacta la evidencia original.
- Normalizar todas las marcas de tiempo a UTC antes de compararlas.
- Documentar la fuente exacta de cada hallazgo y contrastar al menos dos artefactos cuando sea posible.
- Tratar un intento de eliminación, una búsqueda o una cookie como indicio; interpretar su significado junto con la cronología completa.
- Mantener las evidencias y los datos de usuario dentro del entorno autorizado. No subir imágenes de disco, perfiles de navegador ni archivos recuperados al repositorio.

## Resultado

TryHackMe confirmó la finalización de **The Silverline Disclosure** con 300 puntos. El room se resolvió usando las fuentes forenses del laboratorio y correlacionando la actividad del usuario entre el registro, el sistema de archivos y el navegador.
