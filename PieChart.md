```js
d3.csv("worddata.csv", function(data) {

	console.log("Data: ");
  	console.log(data);

	dataViz_piechart(data);

});
```
En primer lugar se cargan los datos provenientes del archivo _worddata.csv_
```
text,frequency
layout,63
function,61
data,47
return,36
...
```