Primero se crean dos csv en style que serán usados mas tarde.
````js
<style>
      .link {
        stroke: #93C464;
      }

      marker {
        fill: #93C464;
      }
    </style>
````
Se crea el svg donde serán colocados todos los objetos
````js
    <div id="viz">
      <svg style="width:600px;height:600px;" ></svg>
    </div>
```
Se crea una escala ordinal que se guarda en variable rolescale
````js
      var roleScale = d3.scaleOrdinal()
        .domain(["contractor", "employee", "manager"])
        .range(["#75739F", "#41A368", "#FE9922"]);//colores
````
Se usa promise para cargar los dos csv con la data 
     ````js
      var PromiseWrapper = d => new Promise(resolve => d3.csv(d, p => resolve(p)));
      
      Promise
        .all([
          PromiseWrapper("nodelist.csv"),
          PromiseWrapper("edgelist.csv")
        ])
        .then(resolve => {
          //luego de cargar, usamos la funcion createForceLayout que se crea después 
          createForceLayout(resolve[0], resolve[1]);
        });
```
La data en los archivos es la siguiente, donde source y target son los arcos.
![data1](https://github.com/lucascontreras/IN5530/blob/master/data1.png)
![data2](https://github.com/lucascontreras/IN5530/blob/master/data%202.png)

Ahora se procede a crear la red con la función createForceLayout. 
En la red las flechas se crean con triángulos. Sobre información de marker y defs se puede ver en los siguientes links.
https://developer.mozilla.org/es/docs/Web/SVG/Element/defs
https://developer.mozilla.org/es/docs/Web/SVG/Element/marker
````js
 function createForceLayout(nodes,edges) {
        //podemos hacer un elemento svg y reusarlo mas adelante
        var marker = d3.select("svg").append('defs') //flechas de las lineas
          .append('marker')
            .attr("id", "Triangle")
            .attr("refX", 12)
            .attr("refY", 6)
            .attr("markerUnits", 'userSpaceOnUse')
            .attr("markerWidth", 12)
            .attr("markerHeight", 18)
            .attr("orient", 'auto')
          .append('path')
            .attr("d", 'M 0 0 12 6 0 12 3 6');

        d3.select("svg").append('path')
            .attr("d", 'M 0 0 12 6 0 12 3 6');
        
        console.log("Nodes: ");
        console.log(nodes);
````
Se prepara la data, en donde queda en un json con el nombre de usuario y su respectivo objeto
````js
        var nodeHash = {};
        nodes.forEach(node => {
          nodeHash[node.id] = node; //se recorren los nodos en los empleados. se usa como indice del nodehash como la id
        });
        console.log("nodeHash: ");
        console.log(nodeHash);
````
![data3](https://github.com/lucascontreras/IN5530/blob/master/data3.png)

````js
 //se reescribe los arcos (edge)
        edges.forEach(edge => { //edges son los arcos
          edge.weight = parseInt(edge.weight); //parsea el objeto y se le da el peso como entero. parsear es cambiar el tipo de dato, pasa de string a numero
          edge.source = nodeHash[edge.source];
          edge.target = nodeHash[edge.target];
        });
        console.log("Edges: ");
        console.log(edges);
        ````
Se calcula el grado de centralidad
````js
nodes.forEach(d => {
          d.degreeCentrality = edges
            .filter(p => p.source === d || p.target === d)
            .length;
        });
````
Fuerza de atracción entre nodos
````js
  var linkForce = d3.forceLink();
        //var linkForce = d3.forceLink().strength(d => d.weight * .1);
````
Se crean la simulación, en donde x e y fijan la fuerza central, charge la carga de los nodos. https://github.com/d3/d3-force#api-reference
````js

        var simulation = d3.forceSimulation()
          .force("charge", d3.forceManyBody().strength(-200)) //fuerza que tendra cada nodo, separacion entre nodos
          .force("x", d3.forceX(250).strength(0.15))//fuerza central
          .force("y", d3.forceY(250))
          .force("link", linkForce) //fuerza entre nodos
          .nodes(nodes)
          //en cada iteracion
          .on("tick", forceTick); //tick es cada vez que d3 hace iteración sobre toda la simulación, cada momento que se itera se hace un tick, esta función se define después 
     
        simulation.force("link").links(edges);
        ````
Ahora se procede a dibujar las líneas
````js
        d3.select("svg").selectAll("line.link")
          .data(edges).enter()
          .append("line")
            .attr("class", "link")
            .style("opacity", .5)
            .style("stroke-width", d => d.weight);
        
 ````
Se generan los nodos como grupos
```js
        var nodeEnter = d3.select("svg").selectAll("g.node")
          .data(nodes)
          .enter()
          .append("g")
            .attr("class", "node");

        //radio y color
        //role y degreecentrality
        nodeEnter.append("circle")
            .attr("r", d => d.degreeCentrality * 2)
            .style("fill", d => roleScale(d.role));
        
        //label
        nodeEnter.append("text")
            .style("text-anchor", "middle")
            .attr("y", 15)
            .text(d => d.id);
````
Se usa los triángulos para generar las flechas
````js
 d3.selectAll("line").attr("marker-end", "url(#Triangle)");
````
Función ForceTrick, que actualiza lineas y nodos
````js
  function forceTick() {
          //actualizamos las line
          d3.selectAll("line.link")
              .attr("x1", d => d.source.x)
              .attr("x2", d => d.target.x)
              .attr("y1", d => d.source.y)
              .attr("y2", d => d.target.y);

          //actualizamos los nodos
          d3.selectAll("g.node")
          	  .attr("transform", d => `translate(${d.x},${d.y})`);
        }
      }
````
El resultado es el siguiente:
![red](https://github.com/lucascontreras/IN5530/blob/master/redes%20clase.png)


