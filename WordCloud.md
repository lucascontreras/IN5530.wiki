> El código explicado en esta sección se encuentra en ...

Para crear una nube en d3,se necesita usar un layout que no está disponible en la librería d3 de Jason Davies

Se asigna una escala para las fuentes,en vez de asignar números de forma aislada

```
wordScale=d3.scaleLinear().domain([0,100]).range([0,100]);
```

Primero se define el elemento d3.layout.cloud(),asignándole dimensiones ([600, 600])
```
d3.layout.cloud().size([600, 600])
        .words(data)//Asigna la data al layout de la nube,usando .words()
	.rotate(function(d) { return d.text.length > 5 ? 0 : 85; })
	.fontSize(function(d) { return wordScale(d.frequency); }) //Asigna el tamaño de cada palabra,usando nuestra escala
	.on("end", draw)//Cuando se termina de inicializar el layout de la nube,se activa "end" asociado a la función draw
	.start();
```

Con esto, se asignó draw() to "end",con lo cual el conjunto de datos ya procesados,se convierte el la variable words

````
function draw(words) {
````
