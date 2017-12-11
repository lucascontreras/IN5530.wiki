> El código explicado en esta sección se encuentra en [Wordcloud sin highlight](https://github.com/lucascontreras/IN5530/blob/master/wordcloud%20sin%20highlight.html), [Wordcloud con highlight](https://github.com/lucascontreras/IN5530/blob/master/wordcloud%20con%20highlight.html)

# Creación de una nube de palabras con d3

Para crear una nube en d3, se necesita usar un layout, [Wordcloud sin highlight](https://github.com/lucascontreras/IN5530/blob/master/wordcloud%20sin%20highlight.html)

Se asigna una escala para el tamaño de las letras, en vez de utilizar números de forma aislada. En este caso se utiliza una escala linear.

```js 
wordScale=d3.scaleLinear().domain([0,100]).range([0,100]);
```

Primero se define el elemento d3.layout.cloud(), asignándole dimensiones ([600, 600])
```js
d3.layout.cloud().size([600, 600])

```

Se asigna la data al layout de la nube,usando .words()
```js
.words(data)
```
Se rotan las palabras en 85°
```js
.rotate(function(d) { return d.text.length > 5 ? 0 : 85; })
```
Se asigna el tamaño de cada palabra, usando nuestra escala
```js
.fontSize(function(d) { return wordScale(d.frequency); }) 
```
Cuando se termina de inicializar el layout de la nube, se activa "end" asociado a la función draw
```js
.on("end", draw)
```
Quedando el bloque completo de la siguiente forma:
```js
d3.layout.cloud().size([600, 600])
        .words(data)//Asigna la data al layout de la nube,usando .words()
	.rotate(function(d) { return d.text.length > 5 ? 0 : 85; })
	.fontSize(function(d) { return wordScale(d.frequency); }) 
	.on("end", draw)
	.start();
```
Con esto, se asigna draw() to "end", con lo cual el conjunto de datos ya procesados, se convierte en la variable de la función draw, definida a continuación.

````js
function draw(words) {
````
Seleccionamos el svg de la nube y agregamos un g
````js
var wordG = d3.select("#cloud").append("g")
````

Dentro de esta nueva variable wordG, se llama la nube, y se traslada el grupo en su conjunto, en este caso, 300 en el eje x y 300 en el eje y.

````js
var wordG = d3.select("#cloud").append("g")
	.attr("id", "wordCloudG")
	.attr("transform","translate(300,300)");
````

Para agregar cada palabra a la nube:
```js
wordG.selectAll("text")
        .data(words).enter()
	.append("text")
	.style("font-size", function(d) {
              return d.size + "px";})

	.style("opacity", .75)
                                                                    
	.attr("text-anchor", "middle")
	.attr("transform", function(d) {
             return "translate(" + [d.x, d.y] + ")rotate(" + d.rotate + ")";
			})
	.text(function(d) { return d.text; });
```
Las funciones rotate y translate, vienen especificadas dentro del código de la nube. Todo el código hasta ahora, crea un elemento SVG, rotado y posicionado de acuerdo al código, generando la siguiente visualización:

![Visuaiazión de la nube de palabras sin highlight](https://github.com/lucascontreras/IN5530/blob/master/wordcloud%20sin%20highlight.jpg)


## Word cloud layout with key word highlighting
Código disponible en [Wordcloud con highlight](https://github.com/lucascontreras/IN5530/blob/master/wordcloud%20con%20highlight.html)

Primero,se define el conjunto de palabras relevantes que se quieren resaltar.
````js
var keywords = ["layout", "zoom", "circle", "style", "append", "attr"]
````
Para visualizar dos colores de palabras, se anexa el bloque de código escrito a continuación,en wordG.selectAll("text")
````js
.style("fill", function(d) {
      console.log(keywords.indexOf(d.text));
      return (keywords.indexOf(d.text) > -1 ? "red" : "black"); 
	})   
````
Si la palabra aparece en la lista de palabras,será roja, sino, será negra.

![Nube de palabras con highlight](https://github.com/lucascontreras/IN5530/blob/master/wordcloud%20con%20highlight.jpg)
