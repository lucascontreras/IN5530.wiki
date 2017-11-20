# SQL:
Siglas para: Structured Query Language , es un lenguaje para realizar consultas sobre bases de datos

## Join
Utilizado para combinar filas de dos o más tablas,según una columna en común

### Tipos de Join

![](https://www.w3schools.com/sql/img_leftjoin.gif)
![](https://www.w3schools.com/sql/img_rightjoin.gif)
![](https://www.w3schools.com/sql/img_fulljoin.gif)

## Sintaxis del Inner Join
![Distintos tipos de Join](https://www.w3schools.com/sql/img_innerjoin.gif)
```sql

SELECT column_name(s)
FROM table1
INNER JOIN table2 ON table1.column_name = table2.column_name;

```
Devuelve los elementos de la columna column_name,provenientes de la intersección de table1 con table2.Según la columna en común 'column_name'
## Consideraciones generales

Evaluar las consultas SQL puede ser costoso en términos de tiempo:



Referencias : [SQL tutorial, W3Schools.com](https://www.w3schools.com/sql/)