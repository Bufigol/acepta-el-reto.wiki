# [¡Hola mundo!](https://www.aceptaelreto.com/problem/statement.php?id=116)
Dicen los viejos que en este país el latín era una asignatura obligatoria por la que todos los estudiantes de bachillerato tenían que pasar.

Dicen los viejos que el primer día de clase de latín cualquiera esperaba que los alumnos salieran sabiendo el "rosa rosae".

Dicen los viejos que esa era la primera declinación.

Quizá, dentro de muchos años, nosotros seamos los viejos que contemos batallitas de cómo se enseñaba informática. Y quizá entonces, digamos que en la primera clase de cualquier curso en el que se explicara un lenguaje de programación, se tenía que salir habiendo escrito "un hola mundo".

Y eso es lo que vamos a hacer. Escribir un programa que escriba tantos "hola mundo" como nos pidan.

## Entrada
La entrada consta de una única línea que contiene un número n, 0 ≤ n ≤ 5, que indica cuántos mensajes hay que emitir.

## Salida
Cada mensaje a escribir aparecerá en una única línea y será la cadena "Hola mundo.".

# [Goteras](https://www.aceptaelreto.com/problem/statement.php?id=216)
Con la llegada de las lluvias, has descubierto una molesta gotera en el salón. Con precisión suiza, las gotas caen una vez por segundo desde el techo hasta un improvisado cubo que te ves obligado a vaciar periódicamente hasta que encuentres una solución.

Convivir con una gotera es complicado porque tienes que sincronizar tu vida alrededor de los vaciados del cubo…

## Entrada
La entrada estará compuesta de un primer número indicando cuántos casos de prueba vendrán a continuación.

Cada caso de prueba será un número mayor que cero con el número de gotas que entran en el cubo.

## Salida
Para cada caso de prueba, el programa escribirá en una línea el tiempo máximo que puedes estar sin cambiar el cubo en el formato HH:MM:SS, donde HH indica el número de horas, MM el número de minutos y SS el número de segundos.

Ningún cubo es tan grande como para poder estar más de un día completo sin cambiarse.

# [Suma de dígitos](https://www.aceptaelreto.com/problem/statement.php?id=140)
Se trata de implementar un programa que sume los dígitos de un número entero no negativo. Por ejemplo, la suma de los dígitos del 3433 es 13.

Para darle un poco más de emoción, el programa no se limitará a escribir el resultado de la suma, sino que también escribirá todos los sumandos utilizados: 3 + 4 + 3 + 3 = 13.

## Entrada
La entrada consta de una serie de casos de prueba terminados con un número negativo. Cada caso de prueba es una simple línea con un número no negativo no mayor que 109 del que habrá que sumar todos sus dígitos.

## Salida

Para cada caso de prueba se mostrará una línea en la que aparecerán cada uno de los dígitos separados por el signo +, tras lo cual aparecerá el símbolo = y la suma de todos los dígitos.

Ten en cuenta que antes y después de cada símbolo (+ y =) hay un espacio.

# [Zapping](https://www.aceptaelreto.com/problem/statement.php?id=166)
Mi tele tiene 99 canales correlativos que van desde el canal número 1 al 99. Hace algún tiempo se me estropeó el mando a distancia, y no me funcionan los números, por lo que no puedo acceder a mi canal favorito con ellos. Al menos, todavía funcionan los botones de pasar al siguiente canal y al anterior. No quiero que también estos botones se me rompan, de modo que siempre intento pulsarlos el menor número de veces.

Sabiendo que al pasar al siguiente canal desde el 99 la tele me salta al 1, y viceversa, ¿cuántas veces tengo que avanzar o retroceder de canal para pasar de un canal A a un canal B de forma óptima?

## Entrada
La entrada consta de una serie de casos de prueba consistentes en dos valores entre 1 y 99, el primero correspondiente al canal en el que me encuentro y el segundo al canal al que quiero llegar. La entrada termina cuando los dos números son 0.

## Salida
Para cada caso de prueba se escribirá una línea en la que aparecerá el número de veces que tengo que saltar de canal para conseguir mi objetivo de forma óptima.

# [Números afortunados](https://www.aceptaelreto.com/problem/statement.php?id=146)
Dado un n ≥ 2, se llaman números afortunados a los que resultan de ejecutar el siguiente proceso: se comienza generando una lista que contiene los números desde 1 hasta N en este orden; se elimina de la lista un número de cada 2 (es decir, los números 1, 3, 5, etc.); de la lista final resultante se elimina un número de cada 3, etc. El proceso termina cuando se va a eliminar un número de cada m y el número de elementos que quedan es menor que m. Los números que queden en la lista en este momento son los afortunados.

## Entrada
La entrada consistirá en distintos casos de prueba, cada uno en una línea. Cada caso de prueba contiene el número con el que se calcularán los números afortunados. Ese número será siempre mayor o igual que 2 y no mayor que 100.000. La entrada terminará con un 0, que marcará el final de la entrada y no generará salida.

## Salida
Para cada caso de prueba se escribirá una línea que contendrá al principio el n de partida, seguido dos puntos, un espacio y todos los números afortunados en orden decreciente.

# [¿Qué lado de la calle?](https://www.aceptaelreto.com/problem/statement.php?id=217)
Cuando necesitamos llegar a una dirección específica, es útil conocer la manera en la que las casas se numeran dentro de una calle para no perder demasiado tiempo buscando. Dependiendo de las reglas urbanísticas de cada lugar, esa numeración seguirá unas reglas u otras. En Japón, por ejemplo, los números se asignan por orden de construcción de los edificios, lo que no es algo particularmente amigable para un despistado turista.

En la mayoría de las ciudades y pueblos de Europa, sin embargo, se utiliza un mecanismo que facilita la búsqueda, aunque dificulta los cambios si se construyen o derrumban edificios. En concreto, se elige uno de los extremos como el inicio de la calle, utilizándose normalmente como criterio aquél que esté más cerca de un punto significativo de la ciudad (el centro urbano, el ayuntamiento, un río, el mar…). Una vez hecho eso, las viviendas que quedan al lado izquierdo (respecto al punto inicial) reciben números impares consecutivos, y las que quedan al lado derecho números pares consecutivos. Dependiendo del tamaño de cada edificio, a menudo ocurre que los números se descompensan y hay portales que tienen enfrente otros con números muy diferentes.

## Entrada
El programa recibirá, por la entrada estándar, un conjunto de casos de prueba, cada uno en una línea. Cada caso de prueba estará compuesto de un número de vivienda. Se garantiza que nunca será mayor que 1.000.

El último caso, que no deberá procesarse, será el número 0.

## Salida
Para cada caso de prueba el programa escribirá "IZQUIERDA" (sin las comillas) si la vivienda está situada a la izquierda de la calle, y "DERECHA" si está a la derecha.