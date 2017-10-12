**IN5530 - Taller de Visualización de Datos** es un curso dictado por [Felipe Vildoso](https://www.linkedin.com/in/fvildoso) y [Héctor Álvarez](https://www.linkedin.com/in/hialvarezg/) en la [Facultad de Ciencias Físicas y Matemáticas](http://ingenieria.uchile.cl/) de la [Universidad de Chile](http://www.uchile.cl/).

Esta documentación busca guiar a los estudiantes del curso a lo largo del mismo, enfocándose principalmente en las herramientas de [D3.js](https://d3js.org/) utilizadas.

# Recursos
* [Qué descargar](Qué-descargar)
* [Componentes principales](Componentes-principales)
* [Gráficos simples](Gráficos-simples)

# Instalación

# Código
## Componentes principales
### SVG: Scalable Vector Graphics
Representación de imágenes escalables,sujetas a interacción y animación.Se puede utilizar CSS,para editar las propiedades de un SVG.
**Parece que esta sección no vale la pena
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

