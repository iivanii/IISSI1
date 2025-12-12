Junta dos tablas con una criterio de asignación por filas

```Sql
SELECT  Videogames.name, Platforms.name
FROM Videogames JOIN Platforms ON Videogames.idPlatform = Platforms.idPlatform;
```

Selecciona una columna de cada Tabla de una nueva tabla creada mediante JOIN entre Videogames y Platforms, el ON instrucciona como unir las filas

**JOIN = unir tablas**  
**ON = decir cómo se unen**

```Sql
CREATE TABLE Pets (
	petId INT(11) NOT NULL AUTO_INCREMENT,
	name VARCHAR(64) NOT NULL,
	type VARCHAR(20) NOT NULL,
	ownerId INT NOT NULL,
	PRIMARY KEY (petId),
	FOREIGN KEY (ownerId) REFERENCES users(userId),
	CHECK (type IN ('dog', 'cat', 'bird')),
	UNIQUE (name, ownerId)
)
```


## **Natural JOIN**

Si se quiere unir tablas que comparten el nombre de una columna en común, entonces se puede aplicar un **Natural JOIN**, sin especificar la columna deseada en cada tabla ya que se selecciona automáticamente la del nombre en común en cada tabla

```Sql
SELECT *
	FROM Groups
	NATURAL JOIN GroupsStudents 
	NATURAL JOIN Students
;

```

Devuelve una tabla con el **NATURAL JOIN** entre **GROUPS** y el **NAUTAL JOIN** entre **GroupsStudents** y **Students** 

El **NATURAL JOIN** devuelve una tabla con todas las columnas de la primera tabla y solamente las columnas de la segunda tabla que no coinciden en nombre con ninguna columna de la primera tabla

