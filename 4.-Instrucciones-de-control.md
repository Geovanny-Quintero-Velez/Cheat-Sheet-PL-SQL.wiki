# Estructuras principales
En PL/SQL, hay varias instrucciones de control que puedes utilizar para controlar el flujo de ejecución de tu programa. Las instrucciones de control más comunes son:

## IF-THEN-ELSE: 
se utiliza para ejecutar un bloque de código si se cumple una determinada condición, y otro bloque de código si no se cumple. Por ejemplo:
```sql
IF condicion THEN
  -- código si se cumple la condición
ELSE
  -- código si no se cumple la condición
END IF;
```

## CASE:
Se utiliza para ejecutar diferentes bloques de código en función del valor de una expresión. Por ejemplo:
```sql
CASE expresion
  WHEN valor1 THEN
    -- código si la expresión es igual a valor1
  WHEN valor2 THEN
    -- código si la expresión es igual a valor2
  ELSE
    -- código si la expresión no es igual a ninguno de los valores anteriores
END CASE;
```

## LOOP:
Se utiliza para ejecutar un bloque de código repetidamente hasta que se cumple una determinada condición de salida. Por ejemplo:
```sql
LOOP
  -- código a repetir
  EXIT WHEN condicion_de_salida;
END LOOP;
```

## FOR LOOP:
Se utiliza para iterar sobre un conjunto de valores. Por ejemplo:
```sql
FOR i IN 1..10 LOOP
  -- código a repetir para cada valor de i, del 1 al 10
END LOOP;
```

## WHILE:
Se utiliza para ejecutar un bloque de código repetidamente mientras se cumple una determinada condición. Por ejemplo:
```sql
WHILE condicion LOOP
  -- código a repetir mientras se cumple la condición
END LOOP;
```

## GOTO:
Se utiliza para saltar a una etiqueta de destino en cualquier parte del código. Sin embargo, el uso de GOTO se considera una mala práctica de programación y puede hacer que tu código sea difícil de entender y mantener. Es recomendable evitar su uso siempre que sea posible.

## Estructuras complementarias:
Además de las ya mencionadas existen otras instrucciones de control que se usan junto a estás para casos específicos:

### EXIT:
Se utiliza para salir de un bucle (LOOP, WHILE, FOR LOOP, etc.) o de un bloque anidado (BEGIN-END, IF-THEN, etc.). Por ejemplo:
```sql
LOOP
  -- código a repetir
  IF condicion_de_salida THEN
    EXIT; -- salir del bucle
  END IF;
END LOOP;
```

### CONTINUE:
Se utiliza para saltar a la siguiente iteración de un bucle (LOOP, WHILE, FOR LOOP, etc.) sin ejecutar el código restante en esa iteración. Por ejemplo:
```sql
FOR i IN 1..10 LOOP
  IF i = 5 THEN
    CONTINUE; -- saltar a la siguiente iteración sin ejecutar el código restante
  END IF;
  -- código a ejecutar para los valores de i diferentes de 5
END LOOP;
```

### RETURN:
Se utiliza para salir de una función o procedimiento y devolver un valor opcional. Por ejemplo:
```sql
FUNCTION suma(a NUMBER, b NUMBER) RETURN NUMBER IS
  resultado NUMBER;
BEGIN
  resultado := a + b;
  RETURN resultado; -- devolver el valor calculado
END suma;
```

### RAISE:
Se utiliza para lanzar una excepción personalizada en cualquier parte del código. Las excepciones se utilizan para manejar errores y situaciones excepcionales en tu programa. Por ejemplo:
```sql
IF condicion THEN
  RAISE my_exception; -- lanzar una excepción personalizada
END IF;
```

## ASSERT:
Se utiliza para verificar una condición en tiempo de ejecución y lanzar una excepción si la condición es falsa. Las aserciones son útiles para detectar errores de programación y para mejorar la calidad y fiabilidad del código. Por ejemplo:

```sql
ASSERT (condicion, 'La condición no se cumple'); -- verificar la condición y lanzar una excepción si es falsa
```