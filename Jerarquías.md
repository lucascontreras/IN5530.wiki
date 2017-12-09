Se tiene la data en un el json twets
```js
  d3.json("tweets.json", viz)
````
En donde la información se encuentra como se muestra a continuación
![json](https://github.com/lucascontreras/IN5530/blob/master/json.png)
Todo a continuación se encuentra dentro de la función viz

Se define la escala
````js
var depthScale = d3.scaleOrdinal()
          .range(["#5EAFC6", "#FE9922", "#93c464", "#75739F"]);
````
Se prepara la data para d3.  https://github.com/d3/d3-collection#nests 
````js
        //son arboles, similar a SQL cuando se agrupa
       //agruparemos por usuario
        var nestedTweets = d3.nest() //recorre la data del json
          .key(d => d.user) // .key dice que parametro se va a usar para agrupar
          .entries(data.tweets); // data que se va a usar 
        console.log(nestedTweets);
        
        //creamos un json que tenga todo
        var packableTweets = {id: "All Tweets", values: nestedTweets}; //se genera el alltweet para que haya jerarquia por sobre todos los parametros.
        console.log("Array:");
        console.log(packableTweets);
````
 Necesitamos un root para trabajar con hierarchical 
        https://github.com/d3/d3-hierarchy#hierarchy
````js
        var root = d3.hierarchy(packableTweets, d => d.values); //root tiene todo en jerarquía y como objeto
        console.log("Objeto:");
        console.log(root);
````
Se crea el árbol. https://github.com/d3/d3-hierarchy/blob/master/README.md#tree
````js

        var treeChart = d3.tree();
        //The coordinates x and y represent an arbitrary coordinate system;
        //tamaño desde el centro
        treeChart.size([200,200]); //se hace mas chico el árbol 
        
        //generamos la data necesaria
        var treeData = treeChart(root).descendants(); // invierte la data, esto genera los x e y para cada nodo, coordenadas de los nodos. Root es la raiz
        console.log(treeData);
        console.log(treeData.filter(d => d.parent));
````

Ahora se dibuja, creando grupos dentro de cada nodo
````js

        //creamos grupos, dentro de cada grupo pondremos los elementos
        d3.select("svg")
          .append("g")
            .attr("id", "treeG")
            .attr("transform", "translate(60,20)")
          .selectAll("g")
          .data(treeData).enter()
          .append("g")
            .attr("class", "node")
            .attr("transform", d => {
            	console.log(d.x)
            	console.log(d.y)
              //return 'translate('+d.y+','+d.x+')' //hace que los nodos queden hacia el lado
			  return 'translate('+d.x+','+d.y+')' //nodos hacia abajo
			  //return 'translate ('+project(d.x,d.y)+')'//nodos proyectados
            });
````
Se añaden los círculos y el texto en cada nodo
````js
//circulos de los nodos
        d3.selectAll("g.node")
          .append("circle")
            .attr("r", 10)
            .style("fill", d => depthScale(d.depth))
            .style("stroke", "white")
            .style("stroke-width", "2px");
        
        //texto
        //notar el texto que se muestra
        d3.selectAll("g.node")
          .append("text")
            .style("text-anchor", "middle")
            .style("fill", "#4f442b")
            .text(d => d.data.id || d.data.key || d.data.content); //se agrega txto de d.data.id o d.data.key o d.data.content. Se imprime dependiendo de lo que se tiene en cada nodo
      ````
	    // se hace un x y un y por cada rama del arbol
         d3.select("#treeG").selectAll("line")
          .data(treeData.filter(d => d.parent))
          .enter().insert("line","g")
                .attr("x1", d => d.parent.x)
	.attr("y1", d => d.parent.y)	
            .attr("x2", d => d.x)
           .attr("y2", d => d.y)
            .style("stroke", "black");
      }
````
Se obtiene lo siguiente
![red hacia abajo](https://github.com/lucascontreras/IN5530/blob/master/red%20abajo.png)

Como vemos el árbol no queda muy bien, por lo que se trata de colocar las lineas al lado


Si se quiere colocar los nodos hacia el lado se debe cambiar la linea de translate en donde se dibujan los nodos, por lo siguiente.
````js
return 'translate('+d.y+','+d.x+')'
````
Y también se debe modificar la orientación de las lineas por lo siguiente:
 ````js
.attr("x1", d => d.parent.y)
	.attr("y1", d => d.parent.x)	
            .attr("x2", d => d.y)
           .attr("y2", d => d.x)
````
Con esto se obtiene:
![nodos al lado](https://github.com/lucascontreras/IN5530/blob/master/nodo%20al%20lado.png)

Ahora si se quieren tener los nodos proyectados, se debe crear la siguiente función, la cual cambia el sistema de coordenadas.
````js
		function project(x, y) {
          var angle = x / 90 * Math.PI;
          var radius = y;
          return [radius * Math.cos(angle), radius * Math.sin(angle)];
        }
````
Luego se deben modificar el svg con el tamaño 
````js
.attr("transform", "translate(270,250)")
````
Se cambia el translate 
````js
 return 'translate ('+project(d.x,d.y)+')'
````
Finalmente se cambia la orientación de las lineas 
````js
 
	.attr("x1", d => project(d.parent.x, d.parent.y)[0])
	.attr("y1", d => project(d.parent.x, d.parent.y)[1])
        .attr("x2", d => project(d.x, d.y)[0])
         .attr("y2", d => project(d.x, d.y)[1])
````
De esta forma se tienen las jerarquías proyectadas.
![proyectada](https://github.com/lucascontreras/IN5530/blob/master/clase%20jerarquias.png)

