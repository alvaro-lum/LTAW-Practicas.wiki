# Práctica 3.
![](https://github.com/alvaro-lum/LTAW-Practicas/blob/main/P3/wiki/Portada.png)  
![](https://github.com/alvaro-lum/LTAW-Practicas/blob/main/P3/wiki/chat.PNG)  

# Índice
* [Introducción.](https://github.com/alvaro-lum/LTAW-Practicas/wiki/Pr%C3%A1ctica-3/_edit#introducci%C3%B3n)
* [Manual de usuario.](https://github.com/alvaro-lum/LTAW-Practicas/wiki/Pr%C3%A1ctica-3/_edit#manual-de-usuario)
* [Características.](https://github.com/alvaro-lum/LTAW-Practicas/wiki/Pr%C3%A1ctica-3/_edit#caracter%C3%ADsticas)
* [Mejoras.](https://github.com/alvaro-lum/LTAW-Practicas/wiki/Pr%C3%A1ctica-3/_edit#mejoras)  
* [Documentación técnica.](https://github.com/alvaro-lum/LTAW-Practicas/wiki/Pr%C3%A1ctica-3/_edit#documentaci%C3%B3n-t%C3%A9cnica)
* [Autor.](https://github.com/alvaro-lum/LTAW-Practicas/wiki/Pr%C3%A1ctica-3/_edit#autor)  
* [Licencia.](https://github.com/alvaro-lum/LTAW-Practicas/wiki/Pr%C3%A1ctica-3/_edit#licencia)  

# Introducción.  
Hacer una aplicación Web de Chat, en el que múltiples usuarios puedan hablar entre sí a través del Navegador. La aplicación consiste en un programa servidor hecho en nodejs, al que se conectan los clientes desde los navegadores. Cada vez que un usuario se conecte al servidor se le enviará un mensaje de bienvenida, que sólo él verá, y aunciará al resto de participantes que se ha conectado alguien nuevo

Para el intercambio de datos entre los clientes y el servidor se utilizará la biblioteca socket.io. Además, la aplicación web se desarrollará utilizando el paquete express de Node

Cada mensaje enviado por uno de los participantes será visible para el resto. El servidor se encargará de esta tarea. Además, el servidor responderá a estos comandos especiales. La respuesta sólo la verá el cliente que haya enviado el comando (El resto NO lo verán)

* /help: Mostrará una lista con todos los comandos soportados
* /list: Devolverá el número de usuarios conectados
* /hello: El servidor nos devolverá el saludo
* /date: Nos devolverá la fecha
Cuando el servidor detecta que llega un mensaje que empieza por el carácter '/', lo interpretará como un comando y lo procesará (pero no lo enviará al resto de usuarios del chat). El resto de mensjaes que no sean comandos sí los re-enviará a los participantes del chat

Debes hacer una documentación técnica y un manual de usuario, ambos en markdown en la wiki de la práctica P3. Si haces mejoras, índicalas explícitamente en la documentación

### **Mejoras**
Puedes incluir las mejoras que consideres (¡Imaginación al poder!). No olvides indicarlas en la documentación. Algunas propuestas de mejoras:

* Incluir sonidos cuando se reciben mensajes
* Permitir que los usuarios tengan nicknames
* Añadir la funcionalidad de "El usuario x está escribiendo..."
* Mostrar los usuarios que están conectados
* Mensajes directos entre usuarios

# Manual de usuario.   
## Código e inicio.
1. Instala Node.js en tu Sistema Operativo, usa este enlace --> [Node.js](https://nodejs.org/en)
2. Descárgate la carpeta P3, donde se encuentra esta practica, o clona el repositorio, abre el terminal y donde tengas la carpeta pon lo siguiente:
```
node server.js
```
3. También puedes descargarte las dependencias(necesarias para usar el chat) con el comando "npm i" y despues usar el comando:  
```
npm server.js
```
4. Ahora vete a tu navegador y en la barra de URL escribe: https://localhost:9090/

# Características.  
En esta parte hablamos de las características que posee la web del chat:  
1. Login:  
Dispone de una cajita en la que puedes ingresar tu nombre de usuario con el que accederás al chat y un botón de inicio que te lleva directamente al chat.  
Cabe destacar que si empleas el nombre **server** o un nombre de usuario que ya esté en uso te saldrá un texto diciéndote que no puedes acceder.  
Foto de ejemplo:  
![](https://github.com/alvaro-lum/LTAW-Practicas/blob/main/P3/wiki/login.PNG)  
2. Chat:  
Aquí viene la parte importante. Primero vemos en la parte de la izquierda todos los usuarios que estén conectados al chat en ese momento, pero la cosa no se queda ahí, sino que puedes seleccionar cada uno de los nombres y actúan como chats individuales con cada usuario.  
Dentro del chat podemos observar además del chat en el que te encuentras en la parte superior, podemos ver que el servidor te da la bienvenida dependiendo del momento del día en el que te encuentras.  
Podemos observar los mensajes a la izquierda, dependiendo del usuario el color cambia. Y en la parte inferior podemos ver la barra de escribir, que a parte de clicar en el botón de enviar, si pulsamos enter se envían los mensajes.  
Foto de muestra:  
![](https://github.com/alvaro-lum/LTAW-Practicas/blob/main/P3/wiki/chat.PNG)

Como curiosidad y como nos dicen las instrucciones, si escribimos cualquiera de esos comandos el servidor nos contestará.  
Aquí un ejemplo con el comando _/help_:  
![](https://github.com/alvaro-lum/LTAW-Practicas/blob/main/P3/wiki/help.PNG)  

# Mejoras.  
Como mejoras se han añadido por ejemplo:  
* Sonido al enviar un mensaje.  
* Una señalización al lado del chat que te dice cuentos mensajes no están leídos y se borra cuando los lees.  
* Te muestra los usuarios que están conectados.  
* Puedes enviar mensaje privados a los usuarios conectados.  
* Dependiendo del momento del, día el servidor te saludará diciéndote: _Buenos días_, _Buenas tardes_ o _Buenas noches_.  
* En el servidor podemos observar que los mensaje salen en colores.  

# Documentación técnica.  
## Log in.  
La página de inicio de sesión se encarga de garantizar que los nuevos usuarios que intenten acceder no elijan un nombre de usuario ya utilizado por otro usuario, ni tampoco ninguna variación de mayúsculas y minúsculas de "servidor", ya que este último es un nombre reservado.  

Si el nombre de usuario no es válido, el servidor responderá con un error. Por otro lado, si es válido, enviará el contenido HTML de la interfaz de chat, el cual fue previamente almacenado en una constante al iniciar la sesión de forma sincrónica. A partir de este punto, la conexión del socket se iniciará automáticamente.

Las comunicaciones entre el cliente y el servidor a través del socket se realizan mediante "eventos". Estos eventos clasifican los mensajes para que puedan ser procesados adecuadamente tanto en el servidor como en el cliente. Por lo general, estas comunicaciones siguen una estructura en la que un evento es emitido desde una de las partes, mientras que la otra parte escucha ese evento (punto de escucha) y genera la respuesta correspondiente.  

Los eventos utilizados en la comunicación son los siguientes:

* _**connect**_: Este evento se utiliza al inicio de la comunicación. Generalmente, su función principal es activar los listeners para el resto de los eventos. Sin embargo, las funciones tradicionalmente asociadas a este evento se han trasladado a "connect_login".
* _**connect_login**_: Este evento reemplaza las funciones del evento "connect". Su existencia se debe a una limitación en el handover de cambio de HTTP a SOCKET, que impide la transmisión de información adicional entre el servidor y el cliente. Esto planteó un problema para gestionar el estado de la sesión del usuario, ya que la información se almacenaba en el cliente desde el inicio de sesión HTTP hasta el chat socket. Dado que el primer evento activado cuando se produce el cambio a socket proviene del servidor y no del cliente, se utilizó este segundo evento. Se activa inmediatamente después de iniciar la conexión (mediante la escucha del evento "connect"), emitiendo el nombre de usuario para establecer correctamente la conexión.  
* _**disconnect**_: Este evento es exclusivamente manejado desde el servidor, ya que el cliente no tiene otra forma de cerrar sesión más que cerrando la página. Por lo tanto, el cliente nunca recibiría ningún tipo de feedback directo. Este evento gestiona la lista de clientes activos a través del evento chatList y notifica a los usuarios personalmente mediante un mensaje en el chat general.
* _**chatList**_: Este evento es emitido exclusivamente desde el lado del servidor y solo es escuchado por el lado del cliente. Se utiliza para transmitir la lista de usuarios conectados cuando se produce alguna actualización. Al activarse este evento en el lado del cliente, se encarga de actualizar la interfaz en tiempo real para que el usuario reciba el feedback de manera inmediata.  
* _**message**_: Este evento es crucial, ya que todas las comunicaciones de mensajes se llevan a cabo a través de él. Debido a esto, se ha requerido desarrollar y gestionar una estructura algo más compleja, estrechamente relacionada con la arquitectura frontal.  

Además, no todos los mensajes son reenviables, ya que el servidor está diseñado para manejar los mensajes que comienzan con "/ " como comandos especiales. Estos comandos están destinados a ser respondidos como mensajes del servidor, visibles únicamente para el usuario que los envió. Por lo tanto, el servidor analiza solo el primer carácter de todos los mensajes que recibe para determinar si debe procesar estas respuestas específicas. Estas son gestionadas desde "specialCommands".  

### Otras funcionalidades son:  
* Los mensajes de hora, ya que el servidor te muestra la hora a la que se envió el mensaje.  
* con el comando _/date_ obtienes la fecha y hora actual.  
* El servidor te dice los mensajes enviados, salvo para las conversaciones privadas que los censura.  

# Autor.  
* [Álvaro Lumbreras Romero.](https://github.com/alvaro-lum)  

![](https://github.com/alvaro-lum/LTAW-Practicas/blob/main/P3/wiki/logo-urjc.png)

# Licencia.  
![](https://github.com/alvaro-lum/LTAW-Practicas/blob/main/P3/wiki/license.png)