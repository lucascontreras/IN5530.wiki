## Gráficos simples

### Histograma
** explicar de a menos líneas de código?
Finalmente,al incorporar todos estos elementos,se obtiene el resultado deseado :
```Javascript       	
    	svg = d3.select("svg")
			.selectAll("rect")
			.data(data)
			.enter().append("rect")
				.attr("width",50)
				.attr("height", function(d) { return d.numero/2; })
				.style("fill", "blue")
				.style("stroke", "red")
				.style("stroke-width", "1px")
				.style("opacity", .25)
				.attr("x", function(d,i) {return i * 60})
				.attr("y", function(d) {return 600 - d.numero/2;})
```
> Líneas de códigos después de append("rect") definen la altura de las barras, y la estética del gráfico.