# Declaración de variables y constantes
En PL/SQL, puedes declarar variables y constantes usando la cláusula DECLARE. Aquí hay un ejemplo de cómo declarar una variable y una constante:
```sql
DECLARE
  mi_variable VARCHAR2(20) := 'Hola, mundo!';
  mi_constante CONSTANT NUMBER := 123;
BEGIN
  -- Tu código aquí
END;
```
Como se puede observar, la variable se declara especificando primero el nombre, seguido por el tipo de dato y finalmente el valor que contiene. La declaración de la constante es muy similar lo único nuevo a tener en cuenta es que se especifica que es constante escribiendo la etiqueta CONSTANT después del nombre de la constante.

*Detalle importante:* Es importante tener en cuenta que las variables y constantes declaradas en la cláusula DECLARE sólo están disponibles dentro del bloque PL/SQL donde se declaran. Si necesitas utilizar una variable o constante en otro bloque, deberás declararla nuevamente en ese bloque o pasarla como un parámetro.

## Valor nulo:
En PL/SQL se les puede no asignar ningún valor inicial a las variables, esto se hace especificando el valor como NULL o por otro lado no escribiendo que valor contiene la variable. He aquí un ejemplo:

```sql
DECLARE
  mi_variable VARCHAR2(20) := NULL;
  mi_variable2 VARCHAR2(20);
BEGIN

END;
```

# Tipos de variable:
Hay múltiples tipos de datos para declarar las variables. Los tipos de datos más comunes son:
* VARCHAR2: cadena de caracteres de longitud variable.
* NUMBER: número de punto flotante o entero.
* DATE: fecha y hora.
* BOOLEAN: valor booleano, que puede ser TRUE o FALSE.
* PL/SQL RECORD: estructura que contiene varios campos de diferentes tipos de datos.
* PL/SQL TABLE: tabla indexada de elementos del mismo tipo de datos.
* CURSOR: objeto que te permite iterar sobre un conjunto de registros devueltos por una consulta.

Además de los tipos de datos mencionados anteriormente, también hay otros tipos de datos más especializados en PL/SQL, como:

* BLOB y CLOB: tipos de datos que almacenan datos binarios y de caracteres grandes, respectivamente.
* TIMESTAMP y INTERVAL: tipos de datos que representan una marca de tiempo y un intervalo de tiempo, respectivamente.
* OBJECT: tipo de datos que define una estructura de objeto personalizada.

También puedes crear tus propios tipos de datos personalizados utilizando el comando CREATE TYPE. Esto te permite definir estructuras de datos complejas y reutilizables que pueden ser utilizadas en todo tu código PL/SQL.

Es importante tener en cuenta que los tipos de datos disponibles pueden variar dependiendo de la versión y configuración de tu sistema de base de datos Oracle. Por lo tanto, es recomendable consultar la documentación de Oracle para obtener una lista completa y actualizada de los tipos de datos disponibles en tu versión de Oracle.