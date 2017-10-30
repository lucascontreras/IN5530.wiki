> El código explicado en esta sección se encuentra en ...
# Creación de una nube de palabras con d3

Para crear una nube en d3,se necesita usar un layout que no está disponible en la librería d3 de Jason Davies

Se asigna una escala para las fuentes,en vez de asignar números de forma aislada.En este caso se utiliza una escala linear,que para todo elemento del dominio (valores entre 0 y 100) ,devuelve un elemento en el rango (valor entre cero y 100).El dominio si o si,debe estar compuesto por números,a diferencia del rango. //entonces esta línea sería lo mismo que escribir wordScale=d3.scaleLinear()??

```js
wordScale=d3.scaleLinear().domain([0,100]).range([0,100]);
```

Primero se define el elemento d3.layout.cloud(),asignándole dimensiones ([600, 600])
```js
d3.layout.cloud().size([600, 600])

```
Se modifica este elemento a través de,las siguientes funciones? :

Asigna la data al layout de la nube,usando .words()
```js
.words(data)
```
Se rotan las palabras en 85°
```js
.rotate(function(d) { return d.text.length > 5 ? 0 : 85; })
```
Se asigna el tamaño de cada palabra,usando nuestra escala
```js
.fontSize(function(d) { return wordScale(d.frequency); }) 
```

Cuando se termina de inicializar el layout de la nube,se activa "end" asociado a la función draw
```js
.on("end", draw)
```

```js
d3.layout.cloud().size([600, 600])
        .words(data)//Asigna la data al layout de la nube,usando .words()
	.rotate(function(d) { return d.text.length > 5 ? 0 : 85; })
	.fontSize(function(d) { return wordScale(d.frequency); }) //Asigna el tamaño de cada palabra,usando nuestra escala
	.on("end", draw)//Cuando se termina de inicializar el layout de la nube,se activa "end" asociado a la función draw
	.start();
```

Quedando el bloque completo de la siguiente forma:
```js
d3.layout.cloud().size([600, 600])
        .words(data)//Asigna la data al layout de la nube,usando .words()
	.rotate(function(d) { return d.text.length > 5 ? 0 : 85; })
	.fontSize(function(d) { return wordScale(d.frequency); }) //Asigna el tamaño de cada palabra,usando nuestra escala
	.on("end", draw)//Cuando se termina de inicializar el layout de la nube,se activa "end" asociado a la función draw
	.start();
```
Con esto, se asignó draw() to "end",con lo cual el conjunto de datos ya procesados,se convierte el la variable words

````js
function draw(words) {
````
Seleccionamos el svg de la nube y agregamos un g
````js
var wordG = d3.select("#cloud").append("g")
````

Dentro de esta nueva variable wordG,se llama al índice que tenga la nube,y se traslada el grupo,en este caso,300 en el eje x y 300 en el eje y.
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
Las funciones rotate y translate,vienen especificadas dentro del código de la nube (especificar nombre archivo).Todo el código hasta ahora,crea un elemento SVG,rotado y posicionado de acuerdo al código.

---foto---
## Word cloud layout with key word highlighting

Primero,se define el conjunto de palabras relevantes
````js
var keywords = ["layout", "zoom", "circle", "style", "append", "attr"]
````
Para visualizar dos colores de palabras,dada la condición de pertenencia a la variable keywords,se anexa el bloque de código escrito a continuación,en wordG.selectAll("text")
````js
.style("fill", function(d) {
      console.log(keywords.indexOf(d.text));
      return (keywords.indexOf(d.text) > -1 ? "red" : "black"); //si la palabra aparece en la lista de palabras,será roja,sino,será negra
	})   
````

## Rotar palabras
