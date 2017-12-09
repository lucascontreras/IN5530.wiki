En esta sección se trabajará con json world, que contiene los países del mundo, y con el csv cities, con cierta información de algunas ciudades. 

Primero se crea una promesa ara poder usar la información del json y el csv. 
https://developer.mozilla.org/es/docs/Web/JavaScript/Referencia/Objetos_globales/Promise

````js
var PromiseWrapper = (xhr, d) => new Promise(resolve => xhr(d, p => resolve(p)));

        //Nos sirve para poder cargar los archivos y luego ejecutar createMap
        Promise
            .all([
                PromiseWrapper(d3.json, "world.geojson"), // info de los mapas
                PromiseWrapper(d3.csv, "cities.csv")//info de las cuidades
            ])
            .then(resolve => {
                createMap(resolve[0], resolve[1]);
            });
````
Luego se crea el mapa con la proyección geoOrthographic.
![mapa](https://github.com/lucascontreras/IN5530/blob/master/orthographic.png)
Otras proyecciones se pueden ver en el siguiente link. https://github.com/d3/d3-geo/blob/master/README.md#d3-geo
````js
 function createMap(countries, cities) {
        	//como proyectamos lo que vamos a dibujar
            var projection = d3.geoOrthographic()
            	//que tan cercano
                .scale(200)
                //igual que en los casos pasados
                .translate([250, 250])
                //desde el centro, lo podemos mover
                .center([0, 0]);
````
Luego se define el geopath.
````js
            var geoPath = d3.geoPath().projection(projection);

            //features es un array con cada país
            var featureData = countries.features; //los paises

            //geoArea nos da el area dado un GeoJson
            //extent nos devuelve el minimo y maximo valor
            var realFeatureSize = d3.extent(featureData, d => d3.geoArea(d));//se le dan coordenadas georeferencial, es como una function con el return.
            //var realFeatureSize = d3.extent(featureData, function(d){ return d3.geoArea(d)});
            console.log("Mínimo y Máximo: ");
            console.log(realFeatureSize);
````
Es necesario definir los colores que serán guardados en el array, estos son usados en los países.
````js
//hacemos un escala para los colores
            //veamos cual es el rango
            var newFeatureColor = d3.scaleQuantize()
                .domain(realFeatureSize)
                .range(colorbrewer.Reds[7]);
            console.log("Range: ");
            console.log(colorbrewer.Reds[7]);
````
Ahora se procede a dibujar el mapa, las ciudades y la grilla.
````js
  d3.select("#geoOrthographic").selectAll("path")
            	.data(countries.features).enter()
                	.append("path")
                		.attr("d", geoPath)
                		.attr("class", "countries")//se hace  clases para diferenciar las ciudades
                		.style("fill", d => newFeatureColor(d3.geoArea(d)))
                		.style("stroke", d => d3.rgb(newFeatureColor(d3.geoArea(d))).darker());

            //dibujamos las ciudades
            d3.select("#geoOrthographic").selectAll("circle") 
            	.data(cities).enter()
            		.append("circle")
            			.attr("class", "cities")
                		.attr("r", 3)
                		.attr("cx", d => projection([d.x, d.y])[0]) //se lleva coordenadas x e y al estilo del mapa
                		.attr("cy", d => projection([d.x, d.y])[1]);

            //generamos la "grilla"
            var graticule = d3.geoGraticule();

            d3.select("#geoOrthographic").insert("path", "path.countries")
                .datum(graticule)
                .attr("class", "graticule line")
                .attr("d", geoPath);
````
Se incorpora la función zoom, que ayudara a ver de cerca los países. https://github.com/d3/d3-zoom#d3-zoom
````js
 //configuracion del zoom
            var zoomSettings = d3.zoomIdentity
                .translate(0, 0)
                .scale(200);

            //configuracion de la rotacion
            var rotateScale = d3.scaleLinear() //sirve para llevar coordenadas a pixeles y grados
                .domain([-500, 0, 500])
                .range([-180, 0, 180]);

            //notar que se aplicara zoomed, pero no esta creada
            var mapZoom = d3.zoom()
                .on("zoom", zoomed);
````
Se define la función zoomed. https://github.com/d3/d3-zoom#api-reference
````js
   //ahora definimos la funcion
            //ver los eventos
            function zoomed() {
                var e = d3.event;
                console.log(e.transform);

                //usamos rotateScale para llevar los pixeles a grados
                //usamos el resto
                var currentRotate = rotateScale(e.transform.x) % 360;//rota el mapa
                console.log("currentRotate: ");
                console.log(currentRotate);

                var currentRotateY = rotateScale(e.transform.y) % 360;

                //hacemos la rotacion
            	//tambien se hace la escala (zoom)
                projection
                    .rotate([currentRotate,  currentRotateY])
                  
                    .scale(e.transform.k);

                //si no ponemos estos, no se actualiza el resto del geoPath
                d3.selectAll("path.graticule").attr("d", geoPath);
                d3.selectAll("path.countries").attr("d", geoPath);


     //se implementa la logica para hacer que los puntos se mantengan
                d3.selectAll("circle.cities")
                    .each(function(d, i) {
                        var projectedPoint = projection([d.x, d.y]);
                        var x = parseInt(d.x);
                        var display = x + currentRotate < 90 && x + currentRotate > -90 || (x + currentRotate < -270 && x + currentRotate > -450) || (x + currentRotate > 270 && x + currentRotate < 450) ? "block" : "none";
                        d3.select(this)
                            .attr("cx", projectedPoint[0])
                            .attr("cy", projectedPoint[1])
                            .style("display", display);
                    });
            }

````
Con lo anterior resulta.
![mapa2](https://github.com/lucascontreras/IN5530/blob/master/map.png)
