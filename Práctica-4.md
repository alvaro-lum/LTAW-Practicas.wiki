# Práctica 4
![](https://github.com/alvaro-lum/LTAW-Practicas/blob/main/P4/wiki/Portada.png)  
![](https://github.com/alvaro-lum/LTAW-Practicas/blob/main/P4/wiki/chat.PNG)  
![](https://github.com/alvaro-lum/LTAW-Practicas/blob/main/P4/wiki/web_externa.PNG)  
# Índice.
* [Introducción.](https://github.com/alvaro-lum/LTAW-Practicas/wiki/Pr%C3%A1ctica-4#introducci%C3%B3n)
* [Manual de usuario.](https://github.com/alvaro-lum/LTAW-Practicas/wiki/Pr%C3%A1ctica-4#manual-de-usuario)
* [Características.](https://github.com/alvaro-lum/LTAW-Practicas/wiki/Pr%C3%A1ctica-4#caracter%C3%ADsticas)
* [Mejoras.](https://github.com/alvaro-lum/LTAW-Practicas/wiki/Pr%C3%A1ctica-4#mejoras)
* [Documentación técnica.](https://github.com/alvaro-lum/LTAW-Practicas/wiki/Pr%C3%A1ctica-4#documentaci%C3%B3n-t%C3%A9cnica)
* [Autor.](https://github.com/alvaro-lum/LTAW-Practicas/wiki/Pr%C3%A1ctica-4#autor) 
* [Licencia.](https://github.com/alvaro-lum/LTAW-Practicas/wiki/Pr%C3%A1ctica-4#licencia)

## Introducción.  
Para practicar con Electron vamos a convertir el servidor de chat de la práctica 3 en una aplicación nativa. El objetivo será que personas sin muchos conocimientos puedan descargarse esta app para sus plataformas, ejecutarla y ya tendrán el chat disponible para conectarse desde los dispositivos de su red privada: móviles, portátiles, tablets... y chatear entre ellos en su casa

El servidor tiene una interfaz gráfica donde nos muestra información: los últimos mensajes que se han enviado, el número de usuarios conectados, etc...  
### Especificaciones  
Convertir el servidor de Chat de la práctica 3 en una aplición Electron nativa. Debe tener una interfaz gráfica que muestre la siguiente información:

* Versión de node
* Versión de Electron
* Versión de Chrome
* URL a la que se deben conectar los clientes para chatear
* Mostrar los mensajes que llegan al servidor, del resto de usuarios
* Botón de pruebas para enviar un mensaje a todos los clientes conectados
La URL a la que se conectan los clientes deberá obtener la dirección IP de la máquina en la que se está ejecutando (no valdría dejar la url "cableada" en una cadena)

En la versión básica de la aplicación no hace falta que esté empaquetada. Basta con que arranque al ejecutar _npm start_  
### Mejoras:  
Puedes incluir las mejoras que consideres (¡Imaginación al poder!). No olvides indicarlas en la documentación. Algunas propuestas de mejoras:

* Empaquetado de la app, para el sistema operativo que uses
* Mostrar la URL de conexión mediante un código QR en la interfaz gráfica. De esta manera la gente lo puede abrir fácilmente desde sus móviles sin escribir nada
* Mostrar más información del sistema: arquitectura, máquina, directorios...  

## Manual de usuario.  
1.  Primero instala node en tu ordenador.  
2.  Descarga la carpeta 4 del repositorio. Asegurate de tener guardado el archivo _**package.json**_ y aplica las siguientes dependencias:
* `npm i ip`

* `npm i colors`

* `npm i express`

* `npm i electron`

* `npm i socket.io ` 

3.  Abre el terminal y escribe ``npm start``.  
4.  Por ultimo, puedes acceder como cliente a la aplicación introduciendo en cualquier navegador moderno (Chrome,Firefox,etc...) la URL: http://localhost:9090/  

## Características.  

La aplicación constituye una extensión del servidor de la P3, en la que se incorpora una interfaz de usuario destinada a optimizar su gestión. En tal sentido, la aplicación integra todas las funcionalidades previamente disponibles en la P3 en su modalidad de cliente. En cuanto a las innovaciones introducidas en el servidor, estas se detallan a continuación:  
* La aplicación exhibe información pertinente a su desarrollo, presentando datos relativos a las versiones correspondientes a Node.js, Chrome (dado que Electron utiliza Chromium como su sustrato), Electron y la propia aplicación en sí misma.  

Foto:  
![](https://github.com/alvaro-lum/LTAW-Practicas/blob/main/P4/wiki/versiones.PNG)  

* También cuenta con una sección que muestra los usuarios conectados.  
* Finalmente, muestra un panel principal que simula el chat del front. En él se recibiran todos los mensajes que lleguen al chat general (los privados entre usuarios no por cuestiones de privacidad).  

Una foto que muestra todo esto es la general:  
![](https://github.com/alvaro-lum/LTAW-Practicas/blob/main/P4/wiki/web_externa.PNG)  


Esta reconfiguración del sistema de chat presenta la capacidad de transmitir dos categorías de mensajes al canal general de comunicación. Al activar la función asociada al botón "test", se desencadena el envío del mensaje "Este es un mensaje de prueba" al chat. En contraposición, al accionar el otro botón designado, se efectúa la transmisión del contenido redactado en la barra de entrada al canal de comunicación.  
![](https://github.com/alvaro-lum/LTAW-Practicas/blob/main/P4/wiki/m_prueba.PNG)

## Mejoras.  
En cuanto a las mejoras y como se puede observar en la imagen general hemos añadido el QR que te lleva al chat en el móvil.  

## Documentación técnica.  

La carpeta _"Public"_ constituye una réplica exacta de la carpeta homónima ubicada en la P3, albergando los archivos pertinentes al front-end. Para un análisis más detallado, se sugiere consultar la documentación disponible en la wiki de la P3.

El archivo _"main.js"_ contiene el código correspondiente al proceso principal del servidor, representando una ampliación del archivo _"server.js"_ presente en la P3. Esta extensión de código se justifica por la inclusión de instrucciones que facilitan la comunicación con el proceso de renderizado.

En cuanto a la carpeta "GUI", alberga todo el código asociado al proceso de renderización. En su estructura se incluye un archivo denominado "render.html", que detalla la configuración completa de la interfaz gráfica, así como un archivo "render.css" que define los estilos aplicados. Además, se encuentran dos archivos JavaScript (_"render"_ y _"render UI"_) encargados de administrar la lógica de funcionamiento (una explicación adicional se proporcionará más adelante). Además, se presentan tres imágenes:

1. _"QR.png"_: Este archivo actúa como marcador de posición para un código QR que se espera sea sustituido por el QR correcto al iniciar la aplicación.
2. _"loading.png"_: Se trata de una imagen de carga que normalmente no debería ser visible. Está posicionada en el lugar predeterminado del código QR y, en caso de que la carga del programa sea lenta debido a un retraso en el cálculo del QR, se mostrará para indicar al usuario que debe esperar. Este mecanismo de seguridad está asociado a un evento específico.  

### _main.js_  

La interacción entre el proceso principal (main) y el proceso de renderizado se efectúa siguiendo un paradigma similar al sistema de eventos empleado en los sockets. Este enfoque puede resultar tanto familiar para algunos, como potencialmente confuso para otros. El grueso del código adicional asociado a Electron se encuentra mayormente concentrado al final del archivo, con algunas excepciones puntuales.  

Asimismo, el código de la P3 (delimitado entre los comentarios "GUI" y "SERVER DEFAULT CONFIGURATION") ha sido objeto de modificaciones menores con el propósito de introducir dos categorías de eventos dirigidos al proceso servidor, lo que facilita la actualización correspondiente de la información pertinente.

* "genChat": Este evento está diseñado para actualizar la visualización en la aplicación de todos los mensajes recién llegados al chat general. Su función principal consiste en transmitir el mensaje del proceso principal al proceso de renderizado.

* "userCon": Este evento, como se mencionó previamente, se encarga de mantener actualizada la lista de usuarios conectados y desconectados.

* "QR": Este evento desencadena el envío de una señal de confirmación ("flag OK") una vez se completa la generación del código QR, lo que resulta en la sustitución de la imagen de carga por el QR definitivo.  

### _render.js_ y _render_ui.js_:  

Estos dos archivos .js desempeñan funciones primordiales en la gestión de la interfaz de usuario (proceso de renderizado). Mientras "renderer.js" se centra en el código relacionado con los puntos de escucha de eventos de Electron, "renderer_UI.js" administra las acciones vinculadas al manejo de entradas de usuario y la emisión de eventos al proceso principal. ¿Por qué se ha optado por separar el código en dos archivos? La razón subyace en un error poco común pero específico de Electron que afecta la manipulación del contenido HTML desde JavaScript durante el proceso de carga. En situaciones de carga prolongada, Electron podría omitir ciertos procesos en segundo plano del código (como los oyentes de eventos). En este contexto, los eventos "onclick" podrían ser completamente pasados por alto, y sus referencias tendrían que ser actualizadas mediante eventos generados por el proceso principal, lo que podría generar saturación. Aunque la solución adecuada a este problema implicaba reducir la manipulación del HTML a través de referencias a los elementos en lugar de realizar un reemplazo directo (como inicialmente se abordó de forma abrupta), también se observó que la separación del código en archivos distintos, basada en la naturaleza de las funciones invocadas en ellos, proporcionaba una solución menos elegante pero efectiva. Finalmente, se optó por combinar ambas prácticas como una medida adicional de seguridad. Sin embargo, la integración del contenido en un solo archivo debería funcionar igualmente de manera óptima si se requiere.
## Autor.  
* [Álvaro Lumbreras Romero.](https://github.com/alvaro-lum)  

![](https://github.com/alvaro-lum/LTAW-Practicas/blob/main/P4/wiki/logos-urjc.png)
## Licencia.  
![](https://github.com/alvaro-lum/LTAW-Practicas/blob/main/P4/wiki/license.png)
