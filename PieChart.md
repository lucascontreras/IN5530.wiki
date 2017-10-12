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

```js
	//escala con colores
	//https://github.com/d3/d3-scale/blob/master/README.md#schemeCategory10
	console.log("Colores");
	var colorScale = d3.scaleOrdinal(d3.schemeCategory20c);
	console.log(d3.schemeCategory20c);
	      
	//piechart
	console.log("PieChart");
	pieChart = d3.pie()(frecuencias);
	console.log(pieChart);
```