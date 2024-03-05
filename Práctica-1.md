# Práctica 1

![](https://github.com/alvaro-lum/LTAW-Practicas/blob/main/P1/wiki/Portada.png)

(imagen de la web)

# Índice.
* [introducción](https://github.com/alvaro-lum/LTAW-Practicas/wiki/Pr%C3%A1ctica-1#introducci%C3%B3n)
* [Manual de usuario](https://github.com/alvaro-lum/LTAW-Practicas/wiki/Pr%C3%A1ctica-1#manual-para-el-usuario)
   * [Código e inicio](https://github.com/alvaro-lum/LTAW-Practicas/wiki/Pr%C3%A1ctica-1#c%C3%B3digo-e-inicio)
* [Características de la web](https://github.com/alvaro-lum/LTAW-Practicas/wiki/Pr%C3%A1ctica-1/_edit#caracter%C3%ADsticas-de-la-web)
* [Documentación de la web](https://github.com/alvaro-lum/LTAW-Practicas/wiki/Pr%C3%A1ctica-1/_edit#caracter%C3%ADsticas-de-la-web)
   * [Fron-end](https://github.com/alvaro-lum/LTAW-Practicas/wiki/Pr%C3%A1ctica-1/_edit#front-end)
   * [Back-end](https://github.com/alvaro-lum/LTAW-Practicas/wiki/Pr%C3%A1ctica-1/_edit#back-end)
* [Autor](https://github.com/alvaro-lum/LTAW-Practicas/wiki/Pr%C3%A1ctica-1/_edit#autor)
* [Licencia](https://github.com/alvaro-lum/LTAW-Practicas/wiki/Pr%C3%A1ctica-1/_edit#licencia)
# Introducción
En esta práctica vamos a hacer una aplicación web estática que simula una tienda en la que venderemos 4 productos, en mi caso se trantan de Gafas de VR o realidad aumentada. El front-end, que es lo que ve el usuario, esta compuesto de HTML, CS y sus respectivos JavaScripts. El servidor esta basado en node.js. Esta práctica la continuare en la [Practica 2](https://github.com/alvaro-lum/LTAW-Practicas/wiki/Pr%C3%A1ctica-2).

### Especificaciones:
### Servidor web  
El servidor web se debe implementar utilizando nodejs. Se deben utilizar explícitamente los módulos http y fs, además de todos aquellos que te resulten de interés (pero ninguno de alto nivel como Express). El servidor debe estar en la carpeta P1 con el nombre tienda.js. Las imágenes, css, javascript y resto de ficheros se pueden organizar como se quieran (Tú decides en qué carpetas deben estar). El servidor debe escuchar en el puerto 9090. El servidor debe ser capaz de servir correctamente archivos html, css, javascript e imágenes. En caso de solicitarse algún recurso no disponible, debe generar una página html de error
### Front-end  
La tienda estará hecha con páginas estáticas, en HTML y css (y javascript como mejora). Deberá haber al menos una página principal donde se muestren al menos 3 productos diferentes, cada uno con su imagen y un enlace a una página propia. Desde la página de cada artículo se debe poder volver a la principal.
### Mejoras  
Puedes incluir las mejoras que quieras, tanto a nivel de front-end como de back-end. Deberás indicar explícitamente en la documentación exactamente qué mejoras has hecho.

# Manual para el usuario.
## Código e inicio.
1. Instala Node.js en tu Sistema Operativo, usa este enlace --> [Node.js](https://nodejs.org/en)
2. Descárgate la carpeta P1, donde se encuentra esta practica, o clona el repositorio, abre el terminal y donde tengas la carpeta pon lo siguiente:
```
node tienda.js
```
3. Ahora vete a tu navegador y en la barra de URL escribe: https://localhost:9090/
# Características de la web.  
De antemano, pido perdón por tener el **Activar windows.** :(  
* Aquí podemos ver una captura de la pagina principal:  
![](https://github.com/alvaro-lum/LTAW-Practicas/blob/main/P1/wiki/Captura.PNG)  
* Una captura de una de las páginas secundarias:  
![](https://github.com/alvaro-lum/LTAW-Practicas/blob/main/P1/wiki/Captura_2.PNG)  
* Una captura de la página de error:  
![](https://github.com/alvaro-lum/LTAW-Practicas/blob/main/P1/wiki/Captura_3.PNG)
# Documentación sobre la web.
## Front-end.
### Principal:
1. Como nos comentan las especificaciones podemos observar que si clicamos en las diferentes opciones que nos llevan a las páginas secundarias, nos vamos a otro documento perteneciente a cada producto mostrado en la web.
2. Si clicamos en **Otros** o en **PSVR** nos lleva a una página de error. Al igual que si clicamos en **Añadir al carrito**.
3. Tenemos tres productos con sus respectivas fotos, uno extra para poder probar lo de error.
4. Desde cada página de cada producto podemos volver además a la página principal.
### Mejoras:
* En la página principal:
  * He creado un header y un footer para que parezca más profesional.
  * En el footer se ha colocado un botón que al presionarlo te lleva arriba de la página.
  * Las letras del eslogan tienen un color cambiante.
  * Las selecciones se expanden al pasar el ratón por encima. 
  * Se ha añadido un icono de web.
* En las páginas secundarias:
  * Al igual que en la principal, se ha añadido un icono.
  * Se ha implementado un css igual a la principal para mantener la estética.
  * Sección de datos de cada producto.
  * Un botón de añadir al carrito que te lleva de momento a error.
## Back-end.
### Principal:
Este servidor está realizado con _**Node.js**_ y escucha en el puerto 9090. El código creado está disponible en el archivo con nombre _**tienda.js**_.  
* Codigo para **Ok**: Devuelve el archivo solicitado.  
```
function OK(res,data){
    res.statusCode = 200;
    res.statusMessage = "OK";
    res.setHeader('Content-Type', 'text/html');
    res.write(data);
    res.end()
    console.log("   200 OK")
}
```
* Codigo para **Not_Ok**: Devuelve una página de error creada por mi.  
```
function NOT_OK(res){
  //-- Generar respuesta
  //-- Código: Error. No encontrado
  res.statusCode = 404;
  res.statusMessage = "Not Found";
  res.setHeader('Content-Type', 'text/html');
  fs.readFile('error.html', (err,data) => { if(!err){   //Con este codigo cargamos el fichero html de error creado.
    res.write(data);
    res.end()
    console.log("  ERROR 404 NOT FOUND...")
  }});
}
```
### Mejoras:
* Mejora Back
  * Se ha añadido el recurso /ls . Al solicitarse ,se generará una página html al vuelo (dinámica) con un listado de todos los ficheros que están en la 
    misma carpeta que nuestra página principal.
![](https://github.com/alvaro-lum/LTAW-Practicas/blob/main/P1/wiki/Captura_4.PNG)
  * También se ha creado un javascript para la página inicial _**index.html**_ donde se scrollea al inicio de la web clicando un botón.
  * Se ha añadido un código Javascript para las páginas secundarias que pasa las imágenes simulando una web real.
# Autor
[Alvaro Lumbreras Romero](https://github.com/alvaro-lum)  

![](https://github.com/alvaro-lum/LTAW-Practicas/blob/main/P1/wiki/urjc_logo.png)
# Licencia
![](https://github.com/alvaro-lum/LTAW-Practicas/blob/main/P1/wiki/licencia.png)

# Enlaces
wikipedia --> [Lenguaje de marcado](https://es.wikipedia.org/wiki/Lenguaje_de_marcado)  
[Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
