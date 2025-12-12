DELETE FROM NombreTabla
WHERE condición;

(Sin `WHERE` se borran TODAS las filas de la tabla.

```Sql
DELETE FROM Departamentos
WHERE departamentoId = 1;
```

