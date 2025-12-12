## 1FN
A los atributos de cada tupla se le asigna un sólo valor

![[Pasted image 20251211183652.png|500x400]]
Aquí se le están asignando varios números de teléfono a un cliente, esta no es la manera correcta de hacerlo

![[Pasted image 20251211183755.png|500x300]]


## 2FN

Solo puede fallar en el caso de que la clave primaria sea compuesta (por dos o más atributos)

Se cumple1FN y todos los atributos _no primos_ son completamente dependientes de las claves candidatas de la relación.

>**Atributo no primo**
>	Es aquel que no forma parte de ninguna [[Clave candidata]]

Si en la relación existe un atributo que no depende de la [[Clave primaria|clave primaria]], entonces la 2FN falla

		   Tabla Grados

| id_curso    | id_alumno   | tipo_curso | nota |
| ----------- | ----------- | ---------- | ---- |
| 1           | 1           | intensivo  | 6    |
| 1           | 2           | normal     | 4    |
| 1           | 3           | normal     | 7    |
| ·<br>·<br>· | ·<br>·<br>· |            |      |
| 2           | 1           | normal     | 1    |
| 2           | 3           | intensivo  | 3    |
| 2           | 7           | intensivo  | 2    |
| 2           | 8           | normal     | 6    |
>En este caso, la clave primaria es (id_curso, id_alumno), porque un alumno puede estar en varios cursos a la vez
  Si únicamente se cogiera la PK(id_curso) podría haber dos filas indistinguibles. La clave (id_curso, id_alumno) nunca se puede repetir


En esta relación se puede observar que **nota** depende de la clave primaria **(id_curso, id_alumno)**, pero **tipo_curso** únicamente depende de **id_curso**, así que falla la 2FN

Se arregla separando en dos la tabla


| id_curso | id_alumno | nota |
| -------- | --------- | ---- |
|          |           |      |

| id_curso | tipo_curso |
| -------- | ---------- |
|          |            |


## 3FN

Si está en 2FN y ningún atributo no primo depende transistivamente de ninguna clave candidata

Básicamente se da cuando un atributo no primario determina el valor de otro no primario

					Tabla EMPELADO

| id_empleado | id_departamento | nombre_departamento | salario |
| ----------- | --------------- | ------------------- | ------- |
| 1           | 4               | dep1                | 300     |
| 2           | 8               | dep8                | 300     |
| 3           | 8               | dep1                | 400     |
| 4           | 4               | dep3                | 300     |

La clave primaria es **id_empleado**. 

**id_empleado** determina el valor de **id_departamento**, pero **id_departamento** determina el valor de **nombre_departamento**, por lo tanto no se cumple la 3FN


Se corrige separando en tablas

		Tabla EMPLEADO

| id_empleado | id_departamento | salario |
| ----------- | --------------- | ------- |
|             |                 |         |


		Tabla DEPARTAMENTO

| id_departamento | nombre_departamento |
| --------------- | ------------------- |
|                 |                     |

>La clave primaria debe determinar todos los atributos de su relación, si no lo hace, no se cumple la 3FN












