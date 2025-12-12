Agrupa las acciones acometidas a cada fila en base al atributo seleccionado

```Sql
SELECT s.firstName, s.surname, AVG(g.value) /*Los valores que tendrá cada fila */
	FROM Students s
	JOIN Grades g ON (s.studentId = g.studentId)
	GROUP BY s.studentId
;

```
Junta las tablas **Students** y **Grades** por el Id, luego agrupa todos los valores de **Value** de un mismo **studentId** en una única fila junto con sus correspondientes **firstName** y el **surname** 
