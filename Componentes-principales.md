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

## Definir los datos que se utilizarán
** Hablar que se pueden usar json, csv, buscar otros. 

### SVG: Scalable Vector Graphics
Representación de imágenes escalables,sujetas a interacción y animación.Se puede utilizar CSS,para editar las propiedades de un SVG.

Para definirlo, se debe agregar una línea al código HTML dentro de `<body>`. Se puede trabajar con más de un SVG para mostrar diferentes cosas en la misma página y el 'width' y 'height' son editables y estipulan el tamaño del svg. 
```js
<div id="viz">
		<svg width="900" height="900"></svg>
	</div>
```

# Funciones 