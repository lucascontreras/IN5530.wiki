# Resaltar una región del SVG
```js
function highlightRegion(d,i) {
d3.select(this)
	.select("rect") // Para un gráfico que se está trabajando con rectángulos, cambia el rectángulo
	.transition()
 	.duration(500)
	.style("fill", "#9400D3"); // Color para resaltar la región

d3.select(this)
	.select("text") // Para cambiar texto de esa región
	.transition()
        .duration(500)
	.style("fill", "black"); // Color para resaltar el texto 
}

> Después de definir la función, se llama junto con la acción que queremos que actúe. En este caso al pasar el mouse encima, se ejecuta la función de resaltar la región.

reviewG.on("mouseover", highlightRegion); //Donde reviewG es cada grupo de la data

```

```js
function unHighlight() {
		 		d3.selectAll("g.reviewG")
		 			.select("rect")
		 			.transition()
 					.duration(500)
		 			.style("fill", "#2DCCDA");

		 		d3.selectAll("g.reviewG")
		 			.select("text")
		 			.transition()
 					.duration(500)
		 			.style("fill", "black");
					
				d3.select("#modal")
		 			.style("visibility","hidden")
		 	}
```