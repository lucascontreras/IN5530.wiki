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
Ordena el resultado en orden ascendente (descendente) según la columna c1.
```sql
SELECT c1, c2 FROM t
ORDER BY c1 ASC [DESC];
```
## Realizar consultas sobre dos o más tablas
### Join
Utilizado para combinar filas de dos o más tablas,según una columna en común.

#### Tipos de Join

![](https://www.w3schools.com/sql/img_leftjoin.gif)
![](https://www.w3schools.com/sql/img_rightjoin.gif)
![](https://www.w3schools.com/sql/img_fulljoin.gif)

### Sintaxis del Inner Join
![Distintos tipos de Join](https://www.w3schools.com/sql/img_innerjoin.gif)
```sql

SELECT nombre_columna
FROM tabla1
INNER JOIN tabla2 ON tabla1.nombre_columna = tabla2.nombre_columna;

```
Devuelve los elementos de la columna column_name, provenientes de la intersección de table1 con table2. Según la columna en común 'column_name'.

## Count, average, sum
La función COUNT(), devuelve los registres que cumplen el criterio especificado en la query.
```sql
SELECT COUNT(nombre_columna)
FROM tabla1
WHERE condición;
```
La función AVG() devuelve el valor promedio para los elementos de una columna.
```sql
SELECT AVG(nombre_columna)
FROM tabla1
WHERE condición;
```
La función SUM() devuelve la suma sobre los elementos de una columna.
```sql
SELECT SUM(nombre_columna)
FROM tabla1
WHERE condición;
```
Referencias : [SQL tutorial, W3Schools.com](https://www.w3schools.com/sql/)