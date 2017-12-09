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
````
La data en los archivos es la siguiente, donde source y target son los arcos.
![data1]()
![data2]()

Ahora se procede a crear la red con la función createForceLayout. Sobre información de marker y defs se puede ver en los siguientes links.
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
![data3]()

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
