En un [[SELECT|SELECT]], ordena los valores de una tabla en función a la columna seleccionada mediante el comando ORDER BY

```Sql
SELECT * 
   FROM Grades g
   ORDER BY g.value
;

```
Aquí se muestra la tabla **Grades** ordenada de menor a mayor en función de la columna **Value**

```Sql
SELECT * 
   FROM Grades g
   WHERE g.value >= 5
	ORDER BY (SELECT s.surname
	         FROM Students s
	         WHERE s.studentId = g.studentId) 
	DESC
;
```

Y aquí se muestran todas las filas en las que **_Value_** $>=5$, ordenadas por **Surname** de cada **Student** en la tabla **Students** 

**DESC** se usa para invertir el orden predeterminado de **ORDER BY**, por defecto es **ASC** (aunque no hace falta especificarlo)

Si se quiere limitar el número de filas que se seleccionan, se usa **LIMIT**

```Sql
SELECT * 
	FROM Grades g
	ORDER BY g.value DESC
	LIMIT 5
;

```


También se puede indicar desde que posición se quiere partir

```Sql
SELECT * 
	FROM Grades g
	ORDER BY g.value DESC
	LIMIT 5 OFFSET 5
;

```

