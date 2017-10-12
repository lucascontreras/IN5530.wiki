```js
d3.csv("worddata.csv", function(data) {

	console.log("Data: ");
  	console.log(data);

	dataViz_piechart(data);

});
```