## Clickear elemento
## Mouse sobre elemento
### Tooltip
Primero se define el estilo del tooltip en el head.
``` js
<style>
    .toolTip {
  position: absolute;
  display: none;
  min-width: 80px;
  height: auto;
  background: none repeat scroll 0 0 #ffffff;
  border: 1px solid black;
  padding: 14px;
  text-align: center;
}
</style>

```
Luego en el body se define la variable tooltip la cual agrega una div en el body y le damos como atributo la clase tooltip que la usaremos después, invocando métodos correspondientes. 
``` js 
var tooltip = d3.select("body").append("div").attr("class", "toolTip");
```
Para terminar se agrega el siguiente código al elemento que usa la función d3.on('mousemove) y d3.on('mouseout) que agrega "listeners" que están atentos a cuando pasemos el mouse por encima de nuestro elemento.

``` js
.on("mousemove", function(d,i){
               tooltip
              .style("left", d3.event.pageX - 50 + "px")
              .style("top", d3.event.pageY - 70 + "px")
              .style("display", "inline-block")
              .html(""Valor = "+d.value) // Aquí es donde colocamos el contenido que mostraremos en el tooltip, se escribe en html
              d3.select(this) // aquí se selecciona el elemento
                                           .style("fill", "GreenYellow "); // se selecciona el color al cual se quiere modificar el elemento
        })
    		.on("mouseout", function(d,i){ 
    	       tooltip
		.style("display", "none"); // ocultamos el tooltip cuando sacamos el mouse de encima
                d3.select(this).style('fill',"DeepPink"); // y nuevamente podemos cambiar es estilo del elemento.
    			
    			
    	});
```