Los datos a utilizar van en una matriz, donde las filas son los clusters y en la diagonal se ve lo que queda en el mismo segmento.
````js
   var matrix = [
        [900,  100, 0, 0],
        [ 50, 950, 0, 0],
        [ 0, 0, 1000, 0],
        [ 0,   0,  0, 1000]
      ];
````
Se crean algunas variables
```js
var svg = d3.select("svg"),
          width = +svg.attr("width"), // va sumando string
          height = +svg.attr("height"),
          //obtenemos los radios a partir del tamaño del SVG
          outerRadius = Math.min(width, height) * 0.5 - 40,
          innerRadius = outerRadius - 30;

      //miles y cero cifras decimal
      var formatValue = d3.formatPrefix(",.0", 1e3); //permite transformar de 4000 a 40, el ., dice los decimales
````
Se crea el chord, la dona y los flujos (ribbon). 
https://github.com/d3/d3-chord#d3-chord
````js
      var chord = d3.chord() //genera los grupos
          //angulo de separación
          .padAngle(0.05)// espacio blanco entre grupos
          .sortSubgroups(d3.descending);

      //creamos la dona, como en el piechart
      var arc = d3.arc()
          .innerRadius(innerRadius)
          .outerRadius(outerRadius);

      //ribbon son los flujos de los arcos
      var ribbon = d3.ribbon()
          .radius(innerRadius);
````
Se crea la escala, donde se agrega la cantidad de colores correspondiente a la cantidad de clases.
````js

      var color = d3.scaleOrdinal()
          .domain(d3.range(4))
          .range(["#000000", "#FFDD89", "#957244", "#F26223"]);

      console.log(chord(matrix));
````
Se asigna la data del chord al g. Y se crea un grupo por cada chord.
````js
      var g = svg.append("g")
          .attr("transform", "translate(" + width / 2 + "," + height / 2 + ")")
          .attr("id","chord_matrix")
          .datum(chord(matrix));  // se le asigna todo el elemento
        var group = g.append("g")
          .attr("class", "groups")
          .selectAll("g")
            .data(function(chords,i) { //data ya es parte de g
              return chords.groups; 
            }).enter()
              .append("g")
              .attr("id",function(chords,i) {
                  console.log("Chords "+i+":")
                  console.log(chords); 
                  return "Grupo_"+i; 
              });

````
Se dibuja la dona
````js
      group.append("path")
          .style("fill", function(d,i) {
          	console.log("Dona: "+i);
          	console.log(d);
          	return color(d.index); 
          })
          .style("stroke", function(d) { return d3.rgb(color(d.index)).darker(); })
          .attr("d", arc);
````
Se dibuja los flujos 
````js
      g.append("g")
          .attr("class", "ribbons")
        .selectAll("path")
        .data(function(chords) { return chords; })
        .enter().append("path")
          .attr("d", ribbon)
          .style("fill", function(d,i) { 
          	console.log("Ribbon: "+i);
          	console.log(d.source);
          	console.log(d.target);
          	//return color(d.source.index); 
          	return color(d.target.index); 
          })
          .style("stroke", function(d) { 
          	//return d3.rgb(color(d.source.index)).darker(); 
          	return d3.rgb(color(d.target.index)).darker(); 
          });
````
![sint](https://github.com/lucascontreras/IN5530/blob/master/chordsint.png)

Para agregar los tick se crea la siguiente función.
````js
var groupTick = group.selectAll(".group-tick")
        .data(function(d,i) {
          console.log("Array de Ticks "+i+": ")
          console.log(groupTicks(d, 1e3))
          return groupTicks(d, 1e3); 
        }).enter()
          .append("g")
            .attr("class", "group-tick")
            .attr("transform", function(d) { return "rotate(" + (d.angle * 180 / Math.PI - 90) + ") translate(" + outerRadius + ",0)"; });
````
Se agregan lineas a los grupos y el texto.
````js
      groupTick.append("line")
          .attr("x2", 10);
      groupTick
        .filter(function(d) { return d.value % 5e3 === 0; }) // 3 iguales es mas estricto y el % es el resto
        .append("text")
          .attr("x", 8)
          .attr("dy", ".35em")
          .attr("transform", function(d) { return d.angle > Math.PI ? "rotate(180) translate(-16)" : null; })
          .style("text-anchor", function(d) { return d.angle > Math.PI ? "end" : null; })
          .text(function(d) { return formatValue(d.value); });
````
Ahora se obtiene el angulo y el valor
````js
      // Retorna un array de tick con angulo y valor.
      function groupTicks(d, step) {
        var k = (d.endAngle - d.startAngle) / d.value;
        return d3.range(0, d.value, step).map(function(value) {
          return {value: value, angle: value * k + d.startAngle};
        });
      
````
![cont](https://github.com/lucascontreras/IN5530/blob/master/chort%20clase.png)

Con la siguiente matriz
````js
   var matrix = [
        [11975,  5871, 8916, 2868],
        [ 1951, 10048, 2060, 6171],
        [ 8010, 16145, 8090, 8045],
        [ 1013,   990,  940, 6907]
      ];
````
Se obtiene el siguiente chord.
![chord2](https://github.com/lucascontreras/IN5530/blob/master/propuesto.png)