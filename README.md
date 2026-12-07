<p align="center"><img src="assets/signal-desk-icon.png" width="92" alt="Icono de Signal Desk"></p>

<h1 align="center">Signal Desk</h1>

<p align="center">Estudio independiente de captura, grabación y transmisión para Windows x64.</p>

<p align="center">
  <a href="https://github.com/EAdamesJ/signal-desk/releases/download/tainou-launcher-v0.1.5/TainouLauncher-win-x64.zip"><strong>Descargar Tainou Launcher</strong></a>
  · <a href="https://github.com/EAdamesJ/signal-desk/releases/tag/v0.1.7">Novedades de Signal Desk 0.1.7</a>
  · <a href="https://github.com/EAdamesJ/signal-desk/issues">Reportar un problema</a>
</p>

![Signal Desk 0.1.5 con sus monitores de Edición y Salida](assets/signal-desk-windows.png)

## Qué puedes hacer con Signal Desk

- Capturar una pantalla, una ventana o una cámara y combinar las fuentes con tarjetas de texto.
- Preparar escenas en **Edición** y elegir lo que sale en **Salida** con un corte o un fundido.
- Mezclar micrófono y audio del sistema con medidores, controles de ganancia y silencio por separado.
- Grabar MP4 con vídeo H.264 y audio AAC opcional, o transmitir en directo por RTMP o RTMPS.

El paquete de Signal Desk incluye GStreamer y los complementos necesarios para Windows x64. Puedes usarlo sin instalar GStreamer u OBS por separado. El almacenamiento de la clave de transmisión es opcional. Si lo activas, Windows la protege mediante DPAPI para tu cuenta.

## Instalar y actualizar con Tainou Launcher

<img src="assets/tainou-launcher-icon.png" width="40" alt="Icono de Tainou Launcher">

1. Descarga y extrae **TainouLauncher-win-x64.zip** en una carpeta de tu elección.
2. Abre **TainouLauncher.exe**, busca **Signal Desk** y pulsa **Instalar**.
3. Pulsa **Abrir**. Signal Desk muestra su versión en la cabecera y abre como aplicación gráfica de Windows.
4. Para actualizar, cierra Signal Desk y pulsa **Buscar actualizaciones → Actualizar** en Tainou. Si hay una versión anterior disponible, el menú de Signal Desk permite restaurarla.

![Biblioteca de Tainou Launcher con Signal Desk 0.1.4 instalado](assets/tainou-library.png)

Las aplicaciones nuevas aparecen con **Instalar** cuando Tainou descarga el catálogo firmado. Las aplicaciones instaladas muestran **Actualizar** cuando se publica una versión superior. El propio launcher tiene su entrada de versión y se actualiza por separado.

## Primera grabación

Selecciona una escena y agrega una fuente. Pulsa **Iniciar vista previa** para revisar la imagen y **Transición a salida** para enviarla a la salida. Activa el audio que desees incluir y pulsa **Iniciar grabación**. Cuando termines, pulsa **Detener grabación** y espera a que se guarde el archivo. La carpeta predeterminada es **Vídeos / SignalDesk**.

La guía incluida con Signal Desk explica la configuración de RTMP y RTMPS y cómo recuperarte si se pierde un dispositivo o una conexión.

## Tainou Clips

<img src="assets/tainou-clips.png" width="40" alt="Icono de Tainou Clips">
Tainou Clips sugiere fragmentos de grabaciones en español y exporta los elegidos a MP4. Instálalo desde la biblioteca de Tainou Launcher. Abre el vídeo y pulsa **Generar clips con IA**. Whisper transcribe el audio localmente. Puedes ajustar los cortes, corregir subtítulos y exportar en vertical con seguimiento facial y subtítulos visibles. El SRT se puede guardar o importar de forma opcional. Consulta los requisitos y las limitaciones de la [versión de prueba](https://github.com/EAdamesJ/signal-desk/releases/tag/tainou-clips-v0.3.0).

## Versiones y archivos

| Producto | Versión de prueba | Descarga |
| --- | --- | --- |
| Signal Desk | 0.1.7 | Desde Tainou Launcher |
| Tainou Clips | 0.3.0 | Desde Tainou Launcher |
| Tainou Launcher | 0.1.5 | [ZIP para Windows x64](https://github.com/EAdamesJ/signal-desk/releases/download/tainou-launcher-v0.1.5/TainouLauncher-win-x64.zip) |

Este repositorio aloja los paquetes de [GitHub Releases](https://github.com/EAdamesJ/signal-desk/releases), el catálogo firmado y la clave pública que usa Tainou para verificarlo. Los avisos y las fuentes del runtime están enlazados en la [publicación 0.1.3](https://github.com/EAdamesJ/signal-desk/releases/tag/v0.1.3).

Cada paquete incluye los avisos y las licencias de sus componentes de terceros. La licencia del código propio queda pendiente de elección.

Si algo falla, abre un [issue](https://github.com/EAdamesJ/signal-desk/issues/new) e indica la versión de Windows, la versión de la aplicación, los pasos para reproducirlo y el mensaje de error. Omite las claves de transmisión y las URL privadas.
