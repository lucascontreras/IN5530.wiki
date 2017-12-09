En esta sección se mostrará como cargar una canción, mostrándose la frecuencia de esta en barras.
Si es que se quiere usar alguna combinación de colores de un json, se debe cargar el script siguiente:
```js
    <script src="d3-scale-chromatic.min.js"></script>
```
Luego en el cuerpo del código se agregan los siguientes botones, que nos permitirán subir y bajar el volumen, estos deben añadirse en un div.
```js
<div id="panel">
      <button onclick="document.getElementById('audioElement').volume+=0.1">Increase Volume</button>
      <button onclick="document.getElementById('audioElement').volume-=0.1">Decrease Volume</button>
    </div>
```
Ahora se agrega el audio en el body.
Para mayor información puede visitar los siguientes links. https://www.bignerdranch.com/blog/music-visualization-with-d3-js/ https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API
```js
 <script>
        d3.select("body")
          .insert("audio")
            .attr("id","audioElement")
            .attr("src","Metin 2 Enter The East Theme Song [HD].mp3")//ubicación del audio, si se encuentra en la misma carpeta solo debe ir el nombre.

        //guardamos el elemento donde está el audio
        var audioElement = d3.select("#audioElement").node(); //Es neceario poner el node, porque o si no no se selecciona el elemento. Sin el node entrega un objeto 
		//var audioElement= document.getElementById('audioElement’); //La diferencia de esta linea con la de arriba es que esta no trabaja con d3.
 ```
Se crean los botones de play y pausa, que son función de javascript. Luego se crean estas funciones.
```js
        d3.select("#panel") //cualquier elemento de la id panel
          .append("button") 
            .attr("id","play")
            .text("Play")
            .on("click",play);

        //creamos boton para pausa
        d3.select("#panel")
          .append("button")
            .attr("id","pause")
            .text("Pause")
            .on("click",pause);

        function play(){
          //necesitamos el DOM element, para eso usamos el node.
          d3.select("#audioElement").node().play();
        }

        function pause(){
          //necesitamos el DOM element, para eso usamos el node.
          d3.select("#audioElement").node().pause();
        }
  ```
Se procesa el audio, en donde el analyser permite obtener el tiempo y la frecuencia. Para mas información https://developer.mozilla.org/es/docs/Web/API/AudioContext
```js
        var audioCtx = new (window.AudioContext || window.webkitAudioContext)(); //primero es el estándar, y el segundo es el que existía antes, y esta un poco obsoleto
        
        //indicamos la fuente, tiene que ser un elemento del DOM
        var audioSrc = audioCtx.createMediaElementSource(audioElement);

        var analyser = audioCtx.createAnalyser(); 

        // Vincula nuestro analizador a la fuente.
        audioSrc.connect(analyser);
        audioSrc.connect(audioCtx.destination);
```
Posteriormente  se crea un array, en donde los elementos representaran las columnas. https://developer.mozilla.org/es/docs/Web/JavaScript/Referencia/Objetos_globales/Uint8Array
```js 
        //representan un array de enteros sin signo de 8 bit
        var frequencyData = new Uint8Array(200); //cantidad de columnas. Unit8array crea quary con 200 elementos, tiene puros 0
        //var frequencyData = new Uint8Array(analyser.frequencyBinCount); //muchas barras, máximo de elementos del analyzer 1024

        //creamos el svg
        var svgHeight = '300';// alto
        var svgWidth = '1500'; //ancho
        var svg = d3.select("#panel")
                    .append('svg')
                      .attr('height', svgHeight)
                      .attr('width', svgWidth);

        var barPadding = '0';// sirve para dar espacio entre barras
``` 
Se debe inicializar la data, en donde al comienzo tendrá solo ceros, el cual se va a ir modificando. 
```js    
        svg.selectAll('rect') //se seleccionan los rectángulos, que no existen aun 
           .data(frequencyData)// se le asignan data a rectángulos que aun no se crean
           .enter() //enter crea los elementos
             .append('rect')// se crea el rectángulo por cada trozo de data solo
             .attr('x', function (d, i) {
                return i * (svgWidth / frequencyData.length); //Para que quepa la frecuencia en el largo del svg
             })
             .attr('width', svgWidth / frequencyData.length - barPadding) //ancho, un pixel de separación entre cada rectángulo.

        var color = d3.scaleQuantize()
                      .domain([0, 255])//el dominio ve los colores, el analyzer entrega valores normalizados entre 0 y 255
                      .range(d3.schemePiYG[10]); //tipo de colores
					//.range(d3.schemeSpectral[10]);// otro tipo de color

 ```
En caso de que se quieran añadir colores a mano se debe modificar la siguiente fila
````js
var color = d3.scaleQuantize()
                      .domain([0, 255])
                      .range([ "#7fc97f", "#beaed4", "#fdc086", "#ffff99", "#386cb0", "#f0027f", "#bf5b17", "#666666" ] ); //colores escogidos
````
Se crea la función que va actualizando las barras 
```js
		function renderChart() {

           //obtenemos la frecuencia y se la damos al array
           analyser.getByteFrequencyData(frequencyData); //Se le asigna a frecuency data la frecuencia real de cada segundo

           // Update d3 chart with new data.
           svg.selectAll('rect')
              .data(frequencyData)
                //.transition()
				.attr('y', function(d) {// para barras
                //.attr('y1', function(d) {
                   return svgHeight - d;
                })
				.attr('height', function(d) { //para las barras
                //.attr('y2', function(d) {
                   return d;
                })
                .style('fill', function(d) {
                  return color(d);
                });
        }

        //hacemos que se ejecute está funcion de manera continua
        d3.timer(renderChart) //actualiza constantemente la función

    </script>
```
Lo anterior se ve de la siguiente forma 

![Musica con barras](https://raw.githubusercontent.com/lucascontreras/IN5530/master/Screenshot_1.png)

En caso de querer cambiar las barras por círculos, se debe cambiar rect por circle y también cambiar el alto por el radio como se muestra a continuación:
```js
 svg.selectAll('circle') 
           .data(frequencyData)
           .enter() 
             .append('circle')
            // .attr('x', function (d, i) {
              // return i * (svgWidth / frequencyData.length);
             .attr("transform", function (d,i) {
 			return "translate(" + (i * (svgWidth / frequencyData.length)) + ", 200)"
			 })
             //.attr('r', svgWidth / frequencyData.length - barPadding) 
````
También se debe tener en cuenta modificar la función de renderchart
````js
function renderChart() { 
           analyser.getByteFrequencyData(frequencyData);
          
           svg.selectAll('circle')
              .data(frequencyData)
                //.transition()
				.attr('y', function(d) {
                //.attr('y1', function(d) {
                   return svgHeight - d;
                })
				.attr('r', function(d) { 
                //.attr('y2', function(d) {
                   return d-100;
                })
                .style('fill', function(d) {
                  return color(d);
                });
        }
````
Este resulta lo siguiente
![musica con circulos] (https://raw.githubusercontent.com/lucascontreras/IN5530/master/musica%20circulos.png)