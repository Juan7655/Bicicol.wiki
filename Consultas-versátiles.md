#Queries útiles
Propongo este espacio para colocar queries que resultan útiles para la organización de datos, es decir esas queriés sencillas que a veces se olvidan sus sintáxis, a mi me pasa seguido.
- Organizar Ascendente
    `ORDER BY nombrecolumna ASC;`
- Organizar Descendente
    `ORDER BY nombrecolumna DESC;`
- Actualizar Un registro
    `UPDATE tabla
SET campo1=nuevodato1, campo2=nuevodato1, campo3=nuevodato1, ...
WHERE condición;`
- Modificar una tabla o alguna de sus columnas 
´ALTER TABLE tabla
ADD [COLUMN] col_name column_definition
MODIFY [COLUMN] col_name column_definition
DROP [COLUMN] col_name;´

