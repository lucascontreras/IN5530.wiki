> [Wiki](Home) ▸ **PieChart**

>El código explicado en esta sección se encuentra en [piechart.html](https://github.com/lucascontreras/IN5530/blob/master/piechart.html)

En primer lugar, se cargan los datos provenientes del archivo [worddata.csv](https://github.com/lucascontreras/IN5530/blob/master/worddata.csv):
```
text,frequency
layout,63
function,61
data,47
return,36
...
```
```js
d3.csv("worddata.csv", function(data) {
```

D3 asigna los nombres de los atributos a los que se encuentran en la primera fila del archivo CSV (_text_ y _frequency_). Se imprime en la consola cómo quedan guardados estos datos:
```js
console.log("Data: ");
console.log(data);
```

Por último, se llama a la función que dibujará el PieChart usando los datos del archivo CSV:
```js
dataViz_piechart(data);
```

La función se detalla a continuación, comenzando por crear un arreglo en que, haciendo uso del método _push_, cada elemento será la frecuencia de la palabra correspondiente.
```js
function dataViz_piechart(data) {
	var frecuencias=[];
	data.forEach(function(element) {
		frecuencias.push(element.frequency);
	});
```
Se guarda un [esquema de colores](https://github.com/d3/d3-scale/blob/master/README.md#category-scales) como una [escala ordinal](https://github.com/d3/d3-scale/blob/master/README.md#ordinal-scales) en la variable _colorScale_. Los _log_ en la consola ayudan a entender mejor esta definición:
```js
console.log("Colores");
var colorScale = d3.scaleOrdinal(d3.schemeCategory20c);
console.log(d3.schemeCategory20c);
```
De forma análoga, se guarda el PieChart con los datos de frecuencias para luego dibujarlo. D3 realiza la transformación correspondiente, asignando los ángulos para dibujar cada una de las partes del gráfico:
```js
console.log("PieChart");
pieChart = d3.pie()(frecuencias);
console.log(pieChart);
```
Los _log_ en la consola ayudan a entender mejor esta transformación. Se ejemplifica con el primer elemento del arreglo:
```js
data:"63"
endAngle:0.7184041276811505
index:0
padAngle:0
startAngle:0
value:63
```
El siguiente código se encarga de dibujar lo anteriormente definido dentro del SVG:
```js
d3.select("#piechart")
    .append("g")
```
```js
     	.attr("transform","translate(300,300)")
    	.selectAll("path")
     	.data(pieChart).enter()
    		.append("path")
	    		.attr("d", d3.arc()
				.outerRadius(function(d, i) {
					return 200;
				})
		    		.innerRadius(10)
		    	)
		    	.style("fill", function(d, i) {return colorScale(i)})
		    	.style("opacity", .5)
		    	.style("stroke", "black")
		    	.style("stroke-width", "2px");
```
![piechart](https://github.com/lucascontreras/IN5530/blob/master/piechart.png)

Para ir cambiando el radio interno se realiza de la siguiente forma:
````js
.innerRadius(function(d, i) { 
	return (i+30);})
````
Quedando como se muestra en la siguiente figura, donde también se cambio el color.
![radiomin](https://github.com/lucascontreras/IN5530/blob/master/radiomod.png)
			    		
