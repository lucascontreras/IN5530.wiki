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

Para realizar los ejes de un Histograma, primero de deben configurar dichos ejes.
```js
// ------------------------ EJE Y ----------------------------------------
// Escala eje Y
var yScale = d3.scaleLinear()
        .domain([0,440]) // La escala del eje será de 0 a 440
        .range([450,0]); // Para transformar un punto de la data en coordenada de un pixel

// Configuración eje Y 
var yAxis  = d3.axisLeft() //Ubicación del eje será a la izquierda
                           // Puede ser Left, Right, Bottom o Top
        .scale(yScale)     // Se define la escala que se configuró antes
	.ticks(5)          // Cantidad de marcas que aparecerán en el eje
	.tickSize(600);    // Largo de las líneas para formar una gravilla 

// ----------------  EJE X ------------------------------------------------
// Primero queremos guardar en un array las categoría que queremos que aparezcan en el eje X

var nombres=[]; // Arreglo vació para guardar los nombres

data.forEach(function(element) { // Recorremos data por elemento para obtener los nombres
nombres.push(element.name); // Va agregando al array nombres según el atributo "name" del elemento
});

// Escala Eje X
var xScale = d3.scaleBand()
       .domain(nombres)
       .range([0,600]);

// Configuración Eje X
var xAxis = d3.axisBottom()
       .scale(xScale);
```
Luego de configurarlos, recién se dibujan

```js
// Dibujar eje Y 
d3.select("svg") // Se selecciona svg en el que se dibujará
	.append("g")
	.attr("id", "yAxisG") // Se define id
	.attr("transform", "translate(650,150)") //Para trasladar el dibujo del eje
	.call(yAxis); // Llama a la variable yAxis creada antes para que se ejecute

//Dibujar eje X
d3.select("svg")
	.append("g")
	.attr("id", "xAxisG")
	.attr("transform", "translate(35,600)")
        .call(xAxis);
```

### Histograma
Finalmente, ya incorporados todos los elementos anteriores se pueden dibujar las barras con la figura "rect" que es un rectángulo. Para dibujarlas se debe definir su ancho y alto para cada categoría que considera el eje X.

```js
svg = d3.select("svg") // Seleccionamos svg en el que se dibujará
	.selectAll("rect")
	.data(data)
	.enter().append("rect")
		.attr("width",50)
		.attr("height", function(d) { return d.cantidad/2; })
		.style("fill", "blue") // color del relleno
		.style("stroke", "red") // color de la línea 
		.style("stroke-width", "1px") //tamaño de la línea de los rectángulos
		.style("opacity", .25)
		.attr("x", function(d,i) {return i * 60})
		.attr("y", function(d) {return 600 - d.cantidad/2;})
```
> Líneas de códigos después de ```append("rect")``` definen la altura de las barras, y la estética del gráfico. La variable d.cantidad es el atributo cantidad de la data entregada. 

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