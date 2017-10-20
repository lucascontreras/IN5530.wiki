Las imágenes que se cargan preferiblemente deben ser en png.
``` js
d3.select("#svg").selectAll("images")// se llama a la id del svg
                .data(cities).enter() // cities es la variable que tiene la data
                .append("svg:image")
                    .attr("xlink:href","http://pngimg.com/uploads/pokemon/pokemon_PNG154.png") //link de la ubicación de la imagen

                    // En caso de utilizar la imagen en un mapa, se debe añadir la proyección 
                    .attr("x", d => projection[d.x][0]) //coordenada x asociada a la data
                    .attr("y", d => projection[d.y][1]) // coordenada y asociada a la data
                    .attr('width', 100) // ancho de la imagen
                    .attr('height', 100); // alto de la imagen

//En caso de usar la imagen en un mapa que tiene implementado un zoom, se debe agregar al zoom lo siguiente.
d3.selectAll("image")
                    .each(function(d, i) {
                        var projectedPoint = projection([d.x, d.y]); //projection es la proyección en caso de ser un mapa
                        var x = parseInt(d.x);
                        var display = x + currentRotate < 90 && x + currentRotate > -90 || (x + currentRotate < -270 && x + currentRotate > -450) || (x + currentRotate > 270 && x + currentRotate < 450) ? "block" : "none";
                        d3.select(this)
                            .attr("x", projectedPoint[0])//hace referencia al atributo 0 de la variable
                            .attr("y", projectedPoint[1])
                            .style("display", display);
                    });
``` js