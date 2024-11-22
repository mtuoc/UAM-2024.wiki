# Resumen de la sesión

En esta sesión aprenderemos a poner en marcha algunos modelos de traducción automática neuronal libres (OpusMT, NLLB, MTUOC…) y utilizarlos conjuntamente con las herramientas de Okapi (principalmente Tikal) y aplicarlos a proyectos de localización de software. La utilización de estos modelos libres también nos permite ajustarlos mediante el proceso de finetuning y hacer que funcionen mejor para nuestros proyectos.

Aunque la sesión será práctica, mediante demostraciones que realizará el profesor y que los estudiantes podrán, si lo desean, replicar en casa, un specto donde se incidirá será en las ventajas de utilizar modelos de traducción libres y visualizar que hay muchas más opciones de traducción automática más allá de los grandes sistemas comerciales como Google Translate o DeepL.

La sesión está programada para el viernes 22 de noviembre de 2024 entre 15 y 17 horas.

# Presentación

Puedes acceder a la presentación desde los siguientes enlaces: [pdf](https://github.com/mtuoc/UAM-2024/blob/main/UAM-TA-localizacion.pdf), [pptx](https://github.com/mtuoc/UAM-2024/raw/refs/heads/main/UAM-TA-localizacion.pptx)

# Archivos de la sesión

El archivo properties que traduciremos lo puedes descargar de este [enlace](https://github.com/mtuoc/UAM-2024/blob/main/Bundle.properties)

El plugin de MTUOC para OmegaT lo puedes descargar de este [enlace](https://github.com/mtuoc/MTUOC-OmegaT-plugin/releases/download/v0.1.0/MtuocTranslatePlugin-0.1.0.jar)

Puedes acceder a todos los archivos de la sesión (cuidado, es un zip de 5.8 GB) de este [enlace](http://lpg.uoc.edu/UAM-2024/UAM-TA-aoliverg-2024.zip). Si no se inicia la descarga copia la dirección del enlace y engánchala en el navegador. No es obligatorio descargar todos estos archivos. Hazlo únicamente si quieres replicar todas las actividades que se han mostrado en clase.

# Bionota del docente

Antoni Oliver es profesor agregado de los estudios de Artes y Humanidades de la Universitat Oberta de Catalunya (UOC), donde dirige el máster universitario en Traducción y tecnologías. Sus áreas de investigación principales son la traducción automática, las herramientas de traducción y la extracción automática de terminología.

[https://orcid.org/0000-0001-8399-3770](https://orcid.org/0000-0001-8399-3770)

[https://talent.uoc.edu/es/antoni-oliver-gonzalez.html](https://talent.uoc.edu/es/antoni-oliver-gonzalez.html)

Puedes contactar con el docente al correo aoliverg@uoc.edu

# Programas necesarios

Para seguir la parte práctica de la sesión conviene tener instalados en el ordenador los siguientes programas (todos ellos funcionan tanto en Windows como en Linux y Mac)

* OmegaT [https://omegat.org/es/](https://omegat.org/es/)
* Okapi Tools [https://okapiframework.org/](https://okapiframework.org/). Para evitar problemas conviene instalar la última versión estable de [https://okapiframework.org/binaries/main/1.47.0/](https://okapiframework.org/binaries/main/1.47.0/). Para poder ejecutar las herramientas de Okapi es necesario tener instalado Java en el ordenador. Visita [https://www.java.com/en/download/help/download_options.html](https://www.java.com/en/download/help/download_options.html)


# Programas optativos

Los siguientes programas y aplicaciones no serán necesarios para seguir la sesión presencial, pero sí para replicar las actividades posteriormente a la sesión.

## Terminal de Linux

Es interesante disposar de un Terminal de Linux/Unix en tu ordenador. Si trabaja en Linux o bien en MacOS, ya tienes directamente el terminal instalado en tu ordenador. Además de tenerlo instalado, es necesario saber algunas instrucciones básicas de Unix para poder trabajar con el terminal. Tienes a tu disposición el siguiente tutorial (y muchos otros disponibles en Internet):  [Instrucciones básicas de Unix](https://github.com/mtuoc/seminario_online_TAN/wiki/Instrucciones-b%C3%A1sicas-de-Unix).

Si trabajas en Windows 10 o superior puedes instalar el WSL (_Windows Subsystem for Linux_). Encontrarás muchos tutoriales de cómo instalarlo en tu ordenador, por ejemplo, [The Windows Subsystem for Linux in the Microsoft Store is now generally available on Windows 10 and 11](https://devblogs.microsoft.com/commandline/the-windows-subsystem-for-linux-in-the-microsoft-store-is-now-generally-available-on-windows-10-and-11/).

## Intérprete de Python 3

Python es un lenguaje interpretado y para poder ejecutar programas es Pyhton es necesario disponer de un intérprete instalado en tu ordenador. Actualmente la versión que se utiliza más es la versión 3, que no es compatible con la versión 2. Si trabajas en Linux o en Mac seguro que tendrás el intérprete de Python 3 instalado en tu ordenador. En cambio, si trabajas en Windows, no tendrás instalado por defecto el intérprete.

Si trabajas en Windows ves a [https://www.python.org/downloads/](https://www.python.org/downloads/) y descarga la última versión estable disponible. Cuando ejecutes el instalador, fíjate bien en los mensajes que aparecen, y casi ya al final de la instalación aparecerá una pantalla en la que verás un cuadro de selección donde tienes que marcar "Add Python to path" o un mensaje similar. ¡No te olvides de marcar esta opción!




