> [Wiki](Home) ▸ **Gráficos simples**

Luego de añadir al inicio el código en HTML para definir la estructura y estilo de los `<div>` con los que se trabajará, se comienza con el código en javascript para utilizar la librería D3. Para esto, se introduce la siguiente línea de código dentro del `<body>` del HTML. 
```js
<script type="text/javascript">
```


### Título del gráfico
```js
d3.select("svg") //Selecciona el svg en que se quiere trabajar
  .append("text") //Para indicar que se agregará un texto
  .attr("x", 350)  // Ubicación del texto en el eje x       
  .attr("y", 100)  // Ubicación del texto en el eje y 
  .attr("text-anchor", "middle")  // atributo para alinear texto en base a (x,y).
                                  // Puede ser start, middle o end
  .style("font-size", "25px") // Tamaño del texto
  .style("font-style", "italic") // Fuente del texto
  .style("font-color", "#30CEDD") // Color del texto
  .style("text-decoration", "underline") // Puede ser underline, overline, line-through o blink
  .text("Escribir aquí el título"); 
```

### Ejes
Se pueden realizar diferentes tipos de ejes: 
* .scaleLinear: Crea escala lineal, es decir, con una escala basada en número según el dominio que se le de.
* .scaleOrdinal: Crea escala ordinal, es decir, con una escala basada en nombres. 

Para configurar los ejes de un Histograma 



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

### Leyenda
Para las leyendas se debe añadir la librería correspondiente en el código inicial de HTML.
``` js
<script src="https://cdnjs.cloudflare.com/ajax/libs/d3-legend/2.24.0/d3-legend.js"></script>
```
Luego se puede agregar el código para incorporar la leyenda al SVG correspondiente.
``` js 
var fillScale = d3.scaleOrdinal() // Se crea variable LegendScale que capture la escala con la que se trabajará
                                    // Se utiliza .scaleOrdinal para clases ordinales
     .domain(["Nombre"]) // Nombre de la Leyenda
     .range(["#2E9AFE"]) // Color asignado a la leyenda

var legend1 = d3.legendColor()
     .scale(fillScale) 

d3.select("svg")
     .append("g")
     .attr("transform", "translate(50, 30)") // se traslada la leyenda donde se necesite
     .style("font-size", "30px") //tamaño de la letra de la leyenda
     .call(legend1) // llama a la variable creada con el color y escala de leyenda