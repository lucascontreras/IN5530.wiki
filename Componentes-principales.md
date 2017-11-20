> [Wiki](Home) ▸ **Componentes principales**
# Estructura inicial del código

## Trabajar con D3 en HTML 
Para incluir la librería D3 a HTML hay dos opciones. Incluir una línea de código con el link al archivo Javascript que llama a la librería D3
```js
<script src="http://d3js.org/d3.v3.min.js">
```
O incluir una línea de código con el archivo d3.v3.min.js que llama a la librería pero que está dentro de la misma carpeta de los otros archivos con los que se está trabajando. 
```js
<script src="d3.v3.min.js">
```

##Incorporar CSS 

Un ejemplo para agregar un estilo CSS a lo que se está programando
```js
<style type="text/css">
	#modal {
	position:fixed;
	left:200px;
	top:250px;
	z-index:1;
	background: white;
	border: 1px black solid;
	box-shadow: 10px 10px 5px #888888;
	width: 500px;
	height: 300px;
	overflow: scroll;
	visibility: hidden;
        font-style: italic;
	}
</style>
```

## Definir los datos que se utilizarán
D3 puede leer diferentes archivos, dentro de ellos está:
* csv `d3.csv("archivo.csv", function)`
* JSON `d2.json(archivo.json, function)`

## SVG: Scalable Vector Graphics
Lienzo en el cual se dibuja.El cero se encuentra en la esquina superior izquierda.Representación de imágenes escalables,sujetas a interacción y animación.Se puede utilizar CSS,para editar las propiedades de un SVG.

Para definirlo, se debe agregar una línea al código HTML dentro de `<body>`. Se puede trabajar con más de un SVG para mostrar diferentes cosas en la misma página y el 'width' y 'height' son editables y estipulan el tamaño del svg. 
```js
<div id="viz">
		<svg width="900" height="900"></svg>
	</div>
```
## <g>
Agrupación de elementos svg,que no tiene representación gráfica.Se utiliza para crear objetos gráficos que incluyan múltiples formas y textos.Por ejemplo:

```js
<g>
<circle r="2"/>
<text>This circle’s Label</text>
</g>
```

## Path

# Funciones 

