# SQL:
Siglas para Structured Query Language , es un lenguaje para realizar consultas sobre bases de datos

## Realizar consultas sobre una tabla.

Devuelve las columnas1 y columna2 de la tabla1.
```sql
SELECT columna1, columna2 FROM tabla1;
```
Devuelve todos los registros de la tabla.
```sql
SELECT * FROM tabla1;
```
Realiza un filtro sobre las columnas solicitadas, dada una restricción.

```sql
SELECT columna1, columna2 FROM tabla1
WHERE condición;
```



## Join
Utilizado para combinar filas de dos o más tablas,según una columna en común

### Tipos de Join

![](https://www.w3schools.com/sql/img_leftjoin.gif)
![](https://www.w3schools.com/sql/img_rightjoin.gif)
![](https://www.w3schools.com/sql/img_fulljoin.gif)

## Sintaxis del Inner Join
![Distintos tipos de Join](https://www.w3schools.com/sql/img_innerjoin.gif)
```sql

SELECT nombre_columna
FROM tabla1
INNER JOIN tabla2 ON tabla1.nombre_columna = tabla2.nombre_columna;

```
Devuelve los elementos de la columna column_name, provenientes de la intersección de table1 con table2. Según la columna en común 'column_name'



Referencias : [SQL tutorial, W3Schools.com](https://www.w3schools.com/sql/)