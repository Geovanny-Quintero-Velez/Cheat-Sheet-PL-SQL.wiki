# Bloques PL/SQL

Un bloque PL/SQL es una sección de código en un programa PL/SQL que contiene una o más sentencias SQL y / o PL/SQL. Se usa para agrupar un conjunto de instrucciones y ejecutarlas juntas.

El bloque PL/SQL tiene la siguiente estructura básica:

# Estructura básica

```sql
DECLARE
   -- Aquí se definen variables y tipos de datos.
BEGIN
   -- Aquí van las sentencias SQL y/o PL/SQL.
EXCEPTION
   -- Aquí se manejan las excepciones.
END;
```
1. Declaración de variables y tipos: esta sección incluye la definición de variables y tipos que se usarán en el bloque. Puede incluir declaraciones de constantes, variables, tipos de datos personalizados, cursores, etc.

2. Sentencias del bloque: esta sección incluye el código que se ejecutará cuando se invoque el bloque. Puede incluir sentencias de asignación, sentencias de control de flujo, llamadas a funciones y procedimientos, etc.

3. Manejo de errores: esta sección se usa para manejar cualquier excepción que se produzca durante la ejecución del bloque. Se puede definir un manejo de errores específico para cada tipo de excepción, o se puede definir un manejo de errores genérico para cualquier excepción no manejada.

4. Fin del bloque: la última línea del bloque indica el final del bloque.

Un ejemplo de un bloque PL/SQL sería:

 ```sql
DECLARE
   total NUMBER;
BEGIN
   SELECT SUM(salary) INTO total FROM employees WHERE department_id = 20;
   DBMS_OUTPUT.PUT_LINE('Total salary for department 20 is ' || total);
EXCEPTION
   WHEN OTHERS THEN
      DBMS_OUTPUT.PUT_LINE('An error occurred: ' || SQLERRM);
END;
```

Este bloque PL/SQL selecciona la suma de los salarios de todos los empleados en el departamento 20 y muestra el resultado. Si se produce una excepción, el bloque PL/SQL mostrará un mensaje de error en la salida.