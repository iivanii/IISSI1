SELECT columnas
FROM NombreTabla
\[WHERE condición];

```Sql
-- Todas las columnas, todas las filas
SELECT * 
FROM Departamentos;

-- Algunas columnas, con filtro
SELECT nombreDep, localidad
FROM Departamentos
WHERE localidad = 'Sevilla';
```

