Modelo de ejemplo:

Empleados(empleadoId, departamentoId, jefeId,nombre, salario, fechaInicio, fechaFin, comisión)
- PK(empleadoId)
- FK(departamentoId) / Departamentos

--------------------------------------------------------------------------
- **Operador de selección**

	$\Huge\sigma$
	Selecciona las tuplas de una relación que satisfacen una función


	>Para seleccionar a los empleados con sueldo inferior a 2000 :
	>${\Huge \underset{salario<2000}{\sigma}} (Empleados)$
		

--------------------------------------------------------------------------

- **Operador de proyección**

	$\Huge \prod$
	Crea una relación nueva que contiene las columnas seleccionadas de la relación a la que se le aplica
	También elimina los duplicados, si el atributo o conjunto de atributos se repite, no habrá ninguna fila con esos valores

	>Para crear una relación con los atributos de fechaInicio y fechaFin de cada empleado
>	${\Huge \underset{fechaInicio, fechaFin}{\prod}}(Empleados)$

> 	Departamentos con Empleados
> 	${\Huge \underset{departamentoId}{\prod}} (Empleados)$
> 	Se recogen las filas de todos los departamentos asignados a los empleados, ya que departamentoId no puede ser null al ser una clave primaria, por ello un empleado siempre va a tener un departamento

- **Operador de combinación natural**
	$\Huge\bowtie$
	Combina dos relaciones uniendo las filas que tienen atributos comunes
	A las filas de la primera relación se les extiende los valores de los atributos de las filas de la segunda relación tomando de referencia el o los atributos que tienen en común, de esta manera se ordenan correctamente


| empleadoId | departamentoId | nombre | salario |
| ---------- | -------------- | ------ | ------- |
| e1         | d1             | pedro  | 2300    |
| e2         | d1             | jose   | 2500    |
| e3         | d2             | lola   | 2300    |


| departamentoId | nombreDep   | ciudad  |
| -------------- | ----------- | ------- |
| d1             | arte        | cadiz   |
| d2             | historia    | null    |
| d3             | informatica | sevilla |

>	$Empleados \; {\Huge \bowtie} \; Departamentos$
>	Como comparten un atributo en común (**departamentoId**), entonces se juntan en función a este. 
>	A las filas que les corresponde cada departamento, se les suman los atributos de **nombreDep** y **ciudad** correspondientes a ese **departamentoId**

Resultado:

| empleadoId | departamentoId | nombre | salario |     | nombreDep | ciudad |
| ---------- | -------------- | ------ | ------- | --- | --------- | ------ |
| e1         | d1             | pedro  | 2300    |     | arte      | cadiz  |
| e2         | d1             | jose   | 2500    |     | arte      | cadiz  |
| e3         | d2             | lola   | 2300    |     | historia  | null   |

- Operador de división
	$\Huge\subset$
	Devuelve los valores de la primera relación que forma tuplas en su propia relación con todos los valores de la segunda
	Es el valor que 'ha hecho de todo'
		     R                                S
	![[Pasted image 20251212012027.png]]
	Aquí, **a** es el único valor que, en su relación, se ha combinado con todos los valores que propone la segunda relación
	**a** ha hecho todo lo que dice la segunda relación


- Operación inversa a la división

	Para obtener el opuesto a la division hay que hacer varias maniobras:
	1.- todasPosibilidades $\Huge\leftarrow$$\Huge\prod_{r}(R) \times S$  Así obtenemos todas las posibilidades reales sin duplicados:



| a   | x   |
| --- | --- |
| a   | y   |
| a   | z   |
| b   | x   |
| b   | y   |
| c   | x   |
| c   | y   |
- 
	2.-imposibilidades $\Huge\leftarrow$ todasPosibilidades $-R$  para obtener los atributos que no 'hacen todo lo que S pide'

| b   | y   |
| --- | --- |
| c   | x   |
- 
	3.- soloR $\Huge\leftarrow$$\Huge\prod_{r}(imposibilidades)$ para obtener solo los atributos que están en R

| b   |
| --- |
| c   |



- **Operador de agregación**



