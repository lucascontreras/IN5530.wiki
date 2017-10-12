En primer lugar, se importan los datos a usar:
```js
d3.csv("worddata.csv", function(data) {

	console.log("Data: ");
  	console.log(data);

	dataViz_piechart(data);

});
```
En primer lugar se cargan los datos provenientes del archivo _worddata.csv_:
```
text,frequency
layout,63
function,61
data,47
return,36
...
```
D3 asigna los nombres de los atributos a los que se encuentran en la primera fila del archivo CSV (_text_ y _frequency_). Se imprime en la consola cómo quedan guardados estos datos.

Por último, se llama a la función que dibujará el PieChart usando los datos del archivo CSV.