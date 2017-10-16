````js
<!DOCTYPE html>
<html>

<head>
    <title>D3.js - Mapas</title>
    <meta charset="utf-8" />
    <script src="d3.v4.min.js"></script>
    <script src="colorbrewer.js"></script>
    <style>
    	svg {
    		border: 1px solid blueviolet; ## color del marco
    	}
        path.countries {
            stroke-width: 1; ## te da el grosor del borde de los países
            stroke: #75739F;
            fill: #5EAFC6;
        }
        circle.cities {
            stroke-width: 1;
            stroke: #4F442B;
            fill: #FCBC34;
        }
        circle.centroid {
            fill: #75739F;
            pointer-events: none;
        }
        rect.bbox {
            fill: none;
            stroke-dasharray: 5 5;
            stroke: #75739F;
            stroke-width: 2;
            pointer-events: none;
        }
        path.graticule {
            fill: none;
            stroke-width: 1;
            stroke: #9A8B7A;
        }
        path.graticule.outline {
            stroke: #9A8B7A;
        }
        path.merged {
            fill: #9A8B7A;
            stroke: #4F442B;
            stroke-width: 2px;
        }
    </style>
</head>

<body>
    <div id="viz">
        <svg id="geoOrthographic" style="width:600px;height:600px;"></svg>
    </div>
    <script>
    	//se crea una promesa
    	//https://developer.mozilla.org/es/docs/Web/JavaScript/Referencia/Objetos_globales/Promise
        var PromiseWrapper = (xhr, d) => new Promise(resolve => xhr(d, p => resolve(p)));

        //Nos sirve para poder cargar los archivos y luego ejecutar createMap
        Promise
            .all([
                PromiseWrapper(d3.json, "world.geojson"),
                PromiseWrapper(d3.csv, "cities.csv")
            ])
            .then(resolve => {
                createMap(resolve[0], resolve[1]);
            });

        //creamos el mapa
        function createMap(countries, cities) {

        	//como proyectamos lo que vamos a dibujar
        	//https://github.com/d3/d3-geo/blob/master/README.md#d3-geo
            //var projection = d3.geoOrthographic()geoTransverseMercator
            var projection = d3.geoOrthographic()
            	//que tan cercano
                .scale(200)
                //igual que en los casos pasados
                .translate([250, 250])
                //desde el centro, lo podemos mover
                .center([0, 0]);

            //definimos nuestro geoPath, lo que queremos dibujar
            var geoPath = d3.geoPath().projection(projection);

            //features es un array con cada pais
            var featureData = countries.features;

            //geoArea nos da el area dado un GeoJson
            //extent nos devuelve el minimo y maximo valor
            var realFeatureSize = d3.extent(featureData, d => d3.geoArea(d));
            //var realFeatureSize = d3.extent(featureData, function(d){ return d3.geoArea(d)});
            console.log("Mínimo y Máximo: ");
            console.log(realFeatureSize);

            //hacemos un escala para los colores
            //veamos cual es el rango
            var newFeatureColor = d3.scaleQuantize()
                .domain(realFeatureSize)
                .range(colorbrewer.Reds[7]);
            console.log("Range: ");
            console.log(colorbrewer.Reds[7]);

            //Nada nuevo, aqui hacemos el dibujo
            d3.select("#geoOrthographic").selectAll("path")
            	.data(countries.features).enter()
                	.append("path")
                		.attr("d", geoPath)
                		.attr("class", "countries")
                		.style("fill", d => newFeatureColor(d3.geoArea(d)))
                		.style("stroke", d => d3.rgb(newFeatureColor(d3.geoArea(d))).darker());

            //dibujamos las ciudades
            d3.select("#geoOrthographic").selectAll("circle")
            	.data(cities).enter()
            		.append("circle")
            			.attr("class", "cities")
                		.attr("r", 3)
                		.attr("cx", d => projection([d.x, d.y])[0])
                		.attr("cy", d => projection([d.x, d.y])[1]);

            //generamos la "grilla"
            var graticule = d3.geoGraticule();

            d3.select("#geoOrthographic").insert("path", "path.countries")
                .datum(graticule)
                .attr("class", "graticule line")
                .attr("d", geoPath);

            //configuracion del zoom
            var zoomSettings = d3.zoomIdentity
                .translate(0, 0)
                .scale(200);

            //configuracion de la rotacion
            var rotateScale = d3.scaleLinear()
                .domain([-500, 0, 500])
                .range([-180, 0, 180]);

            //https://github.com/d3/d3-zoom#d3-zoom
            //notar que se aplicara zoomed, pero no esta creada
            var mapZoom = d3.zoom()
                .on("zoom", zoomed);

            //le hacemos dos call
            //el primero, le da el mapzoom
            //el segundo, llama a transform para usar zoomSettings
            d3.select("#geoOrthographic")
                .call(mapZoom)
                .call(mapZoom.transform, zoomSettings);

            //ahora definimos la funcion
            //ver los eventos
            //https://github.com/d3/d3-zoom#api-reference
            function zoomed() {
                var e = d3.event;
                console.log(e.transform);

                //usamos rotateScale para llevar los pixeles a grados
                //usamos el resto
                var currentRotate = rotateScale(e.transform.x) % 360;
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
        }
    </script>
</body>

</html>
````