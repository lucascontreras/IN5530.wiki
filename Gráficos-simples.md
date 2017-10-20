> [Wiki](Home) ▸ **Gráficos simples**

Luego de incorporar el código del inicio en HTML para definir la estructura y estilo de los (o el) div con los que se trabajará, se comienza con el código en javascript para utilizar la librería D3. Se comienza utilizando la siguiente línea de código dentro del `<body>` de HTML. 
```js
<script type="text/javascript">
```


### Título del gráfico
```js

```

### Histograma
Finalmente,al incorporar todos estos elementos,se obtiene el resultado deseado :
```js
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
> Líneas de códigos después de ```append("rect")``` definen la altura de las barras, y la estética del gráfico.