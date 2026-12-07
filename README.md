# Proyecto UT3 (para hacer en casa y entregar en GitHub)

**Ciclo:** C.F.G.S. D.A.W. | **Módulo:** Programación 1º A  
**Evaluación:** 1ª - UT3 | **Curso:** 2023-2024  

---

## Objetivos

Saber:
* definir y utilizar constantes y atributos (variables de instancia) dentro de una clase
* definir constructores
* definir y utilizar parámetros en los constructores y métodos
* definir métodos accesores y mutadores
* usar las sentencias de asignación y escritura
* construir una sentencia if
* construir una sentencia switch
* expresar el algoritmo correspondiente a un método

## Antes de empezar

* Este ejercicio es para realizar de forma individual en casa.
* El proyecto de partida está en https://github.com/aetxabao/CartasCoches
* Deberás hacer un fork a tu cuenta y clonarlo en tu PC como se explicó en clase
* Haz commits periódicamente y push con la frecuencia que consideres
* Recuerda hacer push del último commit a GitHub antes del fin de la fecha de entrega
* La fecha tope de entrega es el Domingo 15 de Octubre hasta las 23,30h.
* Se anulará automáticamente la corrección del ejercicio y se evaluará con un 0 si se detecta que ha sido copiado o dejado copiar a algún compañero/a
* El profesorado podrá convocar al alumno/a para defender oralmente el proyecto

## Especificaciones

En este proyecto vamos a modelar distintas clases para poder jugar a un juego de cartas de coches con unas reglas de juego ajustadas para trabajar los objetivos de este proyecto. El juego se debe desarrollar entre cuatro jugadores a los cuales se les repartirá cuatro cartas de coches a cada uno que apilarán y no podrán ver inicialmente. El primer jugador verá su primera carta y dependiendo de las características que aparezcan decidirá en cuál quiere competir contra el resto. Cada carta tiene un modelo de coche y unas características: motor, potencia, velocidad y consumo. Menos en consumo un valor más alto es mejor. Una vez el jugador ha decidido la característica con la que competir se mostrarán las primeras cartas de todos los jugadores y se indicará quién ha ganado. En caso de empate todos los ganadores empatados se consideran ganadores. A continuación todos los jugadores van a competir con su segunda carta, el segundo jugador puede ver su carta y puede elegir la característica en la que quiere competir. Nuevamente se muestran todas las cartas y quiénes han ganado. Se simula nuevamente que cada jugador saca una carta de su montón que no muestra. El tercer jugador visualiza su carta y elige la característica con la que competir tras la cual se muestran los ganadores. Y finalmente, sería la situación en la que a cada jugador sólo le queda una carta. El cuarto jugador ve su carta, valora las características y elige con la que quiere competir y se muestra el resultado con los ganadores de la última jugada. Finalmente se imprimen las estadísticas indicando cuántas veces ha ganado cada jugador.

A continuación se muestra una simulación de la ejecución del programa. Hay que considerar que el programa se ejecuta en un terminal que están observando los cuatro jugadores y que en cada turno tiene que responder el jugador correspondiente tras visualizar su carta para indicar en qué característica quiere competir. Se muestra la carta del jugador que elige la característica con la que quiere competir y luego las cuatro cartas asociadas al primer, segundo, tercer y cuarto jugador junto con el nombre de los ganadores.

```text
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
~ JUEGO DE CARTAS DE COCHES ~
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Nombre del jugador 1: Aitor
Nombre del jugador 2: Alba
Nombre del jugador 3: Spyros
Nombre del jugador 4: Eduardo
|----------------------|
|Rover Sterling (GB)   |
|----------------------|
|Motor: 2494 cc        |
|Potencia: 167 CV      |
|Velocidad: 211 km/h   |
|Consumo 100km: 9.5 l  |
|----------------------|
Aitor, elige característica
1. Motor 2. Potencia 3. Velocidad 4. Consumo 
Característica [1-4]: 3
|----------------------|----------------------|----------------------|----------------------|
|Rover Sterling        |Emelba Siete          |Fiat Croma 2000 i.e.  |Nissan Sunny          |
|----------------------|----------------------|----------------------|----------------------|
|Motor: 2494 cc        |Motor: 1461 cc        |Motor: 1995 cc        |Motor: 1585 cc        |
|Potencia: 167 CV      |Potencia: 86 CV        |Potencia: 120 CV      |Potencia: 73 CV        |
|Velocidad: 211 km/h   |Velocidad: 160 km/h   |Velocidad: 195 km/h   |Velocidad: 160 km/h   |
|Consumo 100km: 9.5 l  |Consumo 100km: 13.0 l |Consumo 100km: 11.0 l |Consumo 100km: 8.7 l  |
|----------------------|----------------------|----------------------|----------------------|
Ganador(es) de la jugada: Aitor 
|----------------------|
|Peugeot 405 1.9i (FR) |
|----------------------|
|Motor: 1905 cc        |
|Potencia: 130 CV      |
|Velocidad: 200 km/h   |
|Consumo 100km: 9.8 l  |
|----------------------|
Alba, elige característica
1. Motor 2. Potencia 3. Velocidad 4. Consumo 
Característica [1-4]: 3
|----------------------|----------------------|----------------------|----------------------|
|Fiat Tipo 1.6ie       |Peugeot 405 1.9i      |Renault 19 1.8i       |BMW 318i              |
|----------------------|----------------------|----------------------|----------------------|
|Motor: 1581 cc        |Motor: 1905 cc        |Motor: 1764 cc        |Motor: 1796 cc        |
|Potencia: 110 CV      |Potencia: 130 CV      |Potencia: 95 CV        |Potencia: 113 CV      |
|Velocidad: 200 km/h   |Velocidad: 200 km/h   |Velocidad: 200 km/h   |Velocidad: 200 km/h   |
|Consumo 100km: 9.8 l  |Consumo 100km: 9.8 l  |Consumo 100km: 9.8 l  |Consumo 100km: 9.8 l  |
|----------------------|----------------------|----------------------|----------------------|
Ganador(es) de la jugada: Aitor Alba Spyros Eduardo 
|----------------------|
|Citroen ZX 1.9i (FR)  |
|----------------------|
|Motor: 1905 cc        |
|Potencia: 130 CV      |
|Velocidad: 200 km/h   |
|Consumo 100km: 9.8 l  |
|----------------------|
Spyros, elige característica
1. Motor 2. Potencia 3. Velocidad 4. Consumo 
Característica [1-4]: 2
|----------------------|----------------------|----------------------|----------------------|
|Volvo 780             |Opel Omega 2.0i       |Citroen ZX 1.9i       |Ford Sierra 2.0i      |
|----------------------|----------------------|----------------------|----------------------|
|Motor: 2458 cc        |Motor: 1998 cc        |Motor: 1905 cc        |Motor: 1993 cc        |
|Potencia: 165 CV      |Potencia: 122 CV      |Potencia: 130 CV      |Potencia: 120 CV      |
|Velocidad: 200 km/h   |Velocidad: 200 km/h   |Velocidad: 200 km/h   |Velocidad: 200 km/h   |
|Consumo 100km: 14.5 l |Consumo 100km: 10.4 l |Consumo 100km: 9.8 l  |Consumo 100km: 10.5 l |
|----------------------|----------------------|----------------------|----------------------|
Ganador(es) de la jugada: Aitor 
|----------------------|
|Audi 80 Quattro (DE)  |
|----------------------|
|Motor: 1847 cc        |
|Potencia: 113 CV      |
|Velocidad: 193 km/h   |
|Consumo 100km: 11.2 l |
|----------------------|
Eduardo, elige característica
1. Motor 2. Potencia 3. Velocidad 4. Consumo 
Característica [1-4]: 4
|----------------------|----------------------|----------------------|----------------------|
|Jaguar XJ 6 3.6       |Mercury Sable         |Seat Ibiza 1.5 GLX   |Audi 80 Quattro       |
|----------------------|----------------------|----------------------|----------------------|
|Motor: 3590 cc        |Motor: 2513 cc        |Motor: 1461 cc        |Motor: 1847 cc        |
|Potencia: 221 CV      |Potencia: 102 CV      |Potencia: 85 CV        |Potencia: 113 CV      |
|Velocidad: 219 km/h   |Velocidad: 185 km/h   |Velocidad: 168 km/h   |Velocidad: 193 km/h   |
|Consumo 100km: 13.5 l |Consumo 100km: 13.5 l |Consumo 100km: 9.5 l  |Consumo 100km: 11.2 l |
|----------------------|----------------------|----------------------|----------------------|
Ganador(es) de la jugada: Spyros 
Resultados:
--------------------
Aitor ha ganado: 3
Alba ha ganado: 1
Spyros ha ganado: 2
Eduardo ha ganado: 1
--------------------
```

## Planificación

Se han identificado seis clases para que este juego funcione. La clase `Main` será el ejecutable principal que utilizará una instancia de la clase `Juego` que tendrá los métodos que desarrollan la lógica del juego a nivel superior. La clase `Juego` tendrá como atributos referencias a objetos de las clases `Jugador` y `Baraja`. Así mismo, la clase `Juego` hace uso de la clase `Jugada` que junto con las clases `Jugador` y `Baraja` utilizan la clase `Carta`.

Para probar estas clases se han facilitado clases con los mismos nombres y el prefijo `Test` para irse dando cuenta de la importancia del desarrollo de pruebas y las ventajas que nos aportarán las pruebas unitarias.

Las dependencias entre las clases principales, así como los atributos y los métodos que tienen se pueden observar en el siguiente diagrama de clases UML. (Puede ser que algún nombre cambie ligeramente.)

### Estructura de Clases (Diagrama UML)

* **Main**
  * `+ void main(String[])`
  * *Dependencia:* utiliza `Juego`
* **Juego**
  * `- Jugador jugador1`
  * `- Jugador jugador2`
  * `- Jugador jugador3`
  * `- Jugador jugador4`
  * `- Baraja baraja`
  * `- int turno`
  * `- int contador1`
  * `- int contador2`
  * `- int contador3`
  * `- int contador4`
  * `+ void presentacion()`
  * `+ void crearJugadores()`
  * `+ Jugador getJugador(int)`
  * `+ void setJugador(Jugador, int)`
  * `+ int getTurno()`
  * `+ void setTurno(int)`
  * `+ void repartirCartas()`
  * `+ void jugar()`
  * `+ void jugarJugada()`
  * `+ int pedirCaracteristica()`
  * `+ void actualizarContadores(int)`
  * `+ void mostrarGanadores(int)`
  * `+ void mostrarResultados()`
  * *Asociaciones/Dependencias:* `Jugador`, `Baraja`, `Jugada`
* **Jugador**
  * `- String nombre`
  * `- Carta carta1`
  * `- Carta carta2`
  * `- Carta carta3`
  * `- Carta carta4`
  * `- int numeroCartas`
  * `+ <<Create>> Jugador(String)`
  * `+ String getNombre()`
  * `+ int getNumeroCartas()`
  * `+ void meterCarta(Carta)`
  * `+ Carta sacarCarta()`
  * *Asociaciones:* `Carta`
* **Baraja**
  * `- int NUM_CARTAS`
  * `- int pos`
  * `+ <<Create>> Baraja()`
  * `+ Carta sacarCarta()`
  * `+ int getNumeroCartasPendientes()`
  * `+ int getNumeroCartasSacadas()`
  * `+ int getNumeroCartasTotales()`
  * *Dependencia:* `Carta`
* **Jugada**
  * `+ int MOTOR`
  * `+ int POTENCIA`
  * `+ int VELOCIDAD`
  * `+ int CONSUMO`
  * `- Carta carta1`
  * `- Carta carta2`
  * `- Carta carta3`
  * `- Carta carta4`
  * `+ <<Create>> Jugada(Carta, Carta, Carta, Carta)`
  * `+ int ganadores(int)`
  * `+ void pintaCartas()`
  * `+ void pintarCarta(int)`
  * `+ void pintaGanadoresCaracteristicas()`
  * `+ void pintaGanadores()`
  * *Asociaciones:* `Carta`
* **Carta**
  * `+ int MOTOR`
  * `+ int POTENCIA`
  * `+ int VELOCIDAD`
  * `+ int CONSUMO`
  * `- String nombre`
  * `- String pais`
  * `- int motor`
  * `- int potencia`
  * `- int velocidad`
  * `- double consumo`
  * `+ <<Create>> Carta()`
  * `+ <<Create>> Carta(String, String, int, int, int, double)`
  * `+ String getNombre()`
  * `+ void setNombre(String)`
  * `+ String getPais()`
  * `+ void setPais(String)`
  * `+ int getMotor()`
  * `+ void setMotor(int)`
  * `+ int getPotencia()`
  * `+ void setPotencia(int)`
  * `+ int getVelocidad()`
  * `+ void setVelocidad(int)`
  * `+ double getConsumo()`
  * `+ void setConsumo(double)`
  * `+ boolean gana(Carta, int)`
  * `+ void pintar()`

## Implementación

### Clase Carta

Clase que representa una carta de un juego de cartas de coches.

Completa:
* **constantes** - Constantes que representan un valor numérico entero para las características de los centímetros cúbicos del motor, la potencia en caballos de vapor, la velocidad en kilómetros por hora y el consumo de combustible en litros a los 100 kilómetros.
* **atributos** - Para cada carta de un coche: nombre, país, motor, potencia, velocidad y consumo.
* **constructor1** - Constructor sin parámetros que inicializa los atributos a cadena vacía o 0 si es numérico.
* **constructor2** - Constructor con tantos parámetros como atributos para su inicialización.
* **getters y setters** - De todos los atributos.
* **`public boolean gana(Carta otra, int caracteristica)`** - Compara la carta actual con otra carta en base a la característica a comparar, valores de 1 a 4, que se corresponden con los valores de las constantes. En todas las características menos en consumo se gana si el valor es mayor o igual. Si la carta actual gana o empata a la otra devolverá `true`.
* **`public void pintar()`** - imprime en la salida estandar una representación gráfica con los valores de la carta, por ejemplo:

```text
|----------------------|
|Rover Sterling (GB)   |
|----------------------|
|Motor: 2494 cc        |
|Potencia: 167 CV      |
|Velocidad: 211 km/h   |
|Consumo 100km: 9.5 l  |
|----------------------|
```

### Clase Baraja

Clase que representa un mazo de cartas de coches. Por ahora sólo tiene 16 cartas y cada vez que se ejecuta el método `sacarCarta` devuelve una. Cada partida jugada que instancie `Baraja` sacará las mismas cartas en el mismo orden. De momento no utiliza ni arrays, ni listas, ni otro tipo de estructuras complejas. No se pueden revolver.

Completa:
* **constante** - El número de cartas que tiene la baraja.
* **atributos** - Posición de la carta que se ha sacado.
* **constructor** - Constructor sin parámetros que inicializa la posición a cero.
* **`public Carta sacarCarta()`** - Incrementa la posición y según el valor (entre uno dieciséis) devuelve una instancia de una carta distinta con unos valores inventados pero que serán siempre los mismos.
* **getters** - métodos que devuelven el número de cartas pendientes, el número de cartas sacadas y el número total de cartas del que consta la baraja. Valores derivados de la constante y el atributo.

### Clase Jugada

Clase que representa una jugada del juego de cartas de coches.

Completa:
* **constantes** - Constantes que representan un valor numérico entero para las características de los centímetros cúbicos del motor, la potencia en caballos de vapor, la velocidad en kilómetros por hora y el consumo de combustible en litros a los 100 kilómetros. Deben ser las mismas constantes de la clase `Carta`. Más adelante en el curso veremos como definir las constantes de configuración de un programa.
* **atributos** - La clase consta de cuatro atributos de tipo `Carta`.
* **constructor** - Asigna las cartas pasadas como parámetros a los atributos.
* **`public int ganadores(int caracteristica)`** - Devuelve un valor numérico que representa los jugadores que ganan. Puede ser que ganen varios jugadores cuando empatan, por lo que el valor devuelto es la suma de los valores de los jugadores (1, 2, 4, 8). Cuando gana el primer jugador devuelve 1, cuando gana el segundo devuelve 2, cuando ganan el tercero devuelve 4 y cuando gana el cuarto devuelve 8. Cuando ganan varios jugadores porque empatan devuelve la suma de sus valores. Es decir, si ganan el primero y el segundo devuelve 3, si ganan el primero y el tercero devuelve 5, si ganan el primero y el segundo y el tercero devuelve 7, si ganan el segundo y el cuarto devuelve 10, etc.
* **`public void pintarCarta(int numero)`** - Pinta la carta que se le pasa como parámetro. Utiliza el método `pintar()` de la clase `Carta`.

### Clase Jugador

Clase que representa a un jugador de un juego de cartas de coches. Tiene un nombre y 4 cartas, junto con un contador de cartas. El jugador puede sacar una carta si tiene cartas y meter una carta si tiene menos de 4 cartas. La lógica de sacar y meter cartas es de tipo LIFO (Last In First Out) o pila.

Completa:
* **atributos** - Para el nombre, las cuatro cartas y el número de cartas.
* **constructor** - Asigna el nombre del jugador al valor pasado como parámetro e inicializa el número de cartas a cero.
* **getters** - Del nombre del jugador y el número de cartas.
* **`public void meterCarta(Carta carta)`** - Según el número de cartas que tenga el jugador asigna a la carta atributo correspondiente (de la 1 a la 4) la carta pasada por parámetro y luego incrementa el contador de cartas.
* **`public Carta sacarCarta()`** - Devuelve la carta que saca el jugador dependiendo de las cartas que tenga. Si tiene N cartas, devuelve la cartaN y la pone a null, siendo N un valor de 1 a 4. Decrementa el número de cartas.

### Clase Juego

Clase que representa un juego de cartas de coches que tiene todos los elementos necesarios para jugar una partida completa según las reglas establecidas.

Completa:
* **atributos** - Para cuatro jugadores, una baraja, y unos valores enteros que representan el turno y los contadores de cada jugador que indican cuántas veces han ganado.
* **`public Jugador getJugador(int numeroJugador)`** - Devuelve el jugador que se pasa como parámetro.
* **`public void setJugador(Jugador jugador, int numeroJugador)`** - Asigna el jugador que se pasa como parámetro al atributo correspondiente en base al número de jugador.
* **getter y setter de turno** - el turno actual es 1 para el jugador 1, 2 para el jugador 2, etc.
* **`public void repartirCartas()`** - Reparte las cartas entre los jugadores. Crea una baraja y va sacando cartas que reparte a los jugadores de uno en uno hasta que todos tienen 4 cartas. Inicializa el turno a 0.
* **`public void jugarJugada()`** - Juega una jugada. Se incrementa el turno para que todos decidan la característica una vez. Se saca una carta de cada jugador y se crea una jugada con ellas. Se pinta la carta del jugador que le toca jugar y se pide la característica con la que quiere competir. A continuación se pintan todas las cartas de la jugada y se obtiene el valor devuelto por el método `ganadores` de la jugada. Con este valor se actualizan los contadores de los jugadores que representan el número de veces que han ganado aun empatando. Finalmente, se muestran los nombres de todos los ganadores de la jugada.
* **`public void actualizarContadores(int ganadores)`** - Actualiza los contadores de los jugadores que han ganado la jugada. Por ejemplo, si `ganadores` vale 6 han ganado los jugadores 2 y 3 (2+4=6) y habría que incrementar sus contadores.
* **`public void mostrarGanadores(int ganadores)`** - Muestra los ganadores de la jugada en una lista de nombres separados por espacio.
* **`public void mostrarResultados()`** - Muestra los resultados de la partida. Muestra el nombre de cada jugador y el número de veces que ha ganado aunque al ganar haya empatado con otro jugador.

## Verificación

En los módulos de Programación y Entornos de Desarrollo aprenderemos cómo realizar pruebas de nuestros programas. Aún y todo, es importante ir haciendo pruebas del código que escribamos para depurarlo cuanto antes. Tomando la idea de pruebas unitarias, que ya se aprenderán, se facilitan cinco clases que empiezan con la palabra `Test`. Si se ejecuta cada una se podrán obtener los siguientes resultados. El código se entrega comentado y puede ser que haya que ajustarlo a la nomenclatura que se dé.

### Clase TestCarta

```text
|----------------------|
|Seat Ibiza (ES)       |
|----------------------|
|Motor: 1600 cc        |
|Potencia: 90 CV       |
|Velocidad: 220 km/h   |
|Consumo 100km: 8.5 l  |
|----------------------|
|----------------------|
|Renault Clio (FR)     |
|----------------------|
|Motor: 1600 cc        |
|Potencia: 110 CV      |
|Velocidad: 180 km/h   |
|Consumo 100km: 5.5 l  |
|----------------------|
Gana Ibiza a Clio en motor: true
Gana Ibiza a Clio en potencia: false
Gana Ibiza a Clio en velocidad: true
Gana Ibiza a Clio en consumo: false
```

### Clase TestBaraja

```text
Número de cartas totales: 16
Número de cartas sacadas: 0
Número de cartas pendientes: 16
Número de cartas totales: 16
Número de cartas sacadas: 4
Número de cartas pendientes: 12
```

### Clase TestJugada

```text
**********************
1, 2, 4, 8
**********************
2, 1, 8, 4
**********************
15, 7, 3, 9
**********************
14, 13, 11, 12
**********************
6, 10, 5, 15
**********************
```

### Clase TestJugador

```text
Nombre del jugador: Jugador 1
Número de cartas: 0
Metiendo carta: Carta 1
Número de cartas: 1
Metiendo carta: Carta 2
Número de cartas: 2
Metiendo carta: Carta 3
Número de cartas: 3
Metiendo carta: Carta 4
Número de cartas: 4
Saca carta 1: Carta 4
Número de cartas: 3
Saca carta 2: Carta 3
Número de cartas: 2
Saca carta 3: Carta 2
Número de cartas: 1
Saca carta 4: Carta 1
Número de cartas: 0
```

### Clase TestJuego

```text
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
~ JUEGO DE CARTAS DE COCHES ~
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Nombre del jugador 1: Aitor
Nombre del jugador 2: Alba
Nombre del jugador 3: Spyros
Nombre del jugador 4: Eduardo
Nombres de los jugadores:
Jugador 1: Aitor
Jugador 2: Alba
Jugador 3: Spyros
Jugador 4: Eduardo
Cartas de los jugadores:
Jugador 1: 4
Jugador 2: 4
Jugador 3: 4
Jugador 4: 4
Cartas de los jugadores:
Rover Sterling
Fiat Tipo 1.6ie
Volvo 780
Jaguar XJ 6 3.6
Emelba Siete
Peugeot 405 1.9i
Opel Omega 2.0i
Mercury Sable
Fiat Croma 2000 i.e.
Renault 19 1.8i
Citroen ZX 1.9i
Seat Ibiza 1.5 GLX
Nissan Sunny
BMW 318i
Ford Sierra 2.0i
Audi 80 Quattro
Turno: 0
Jugador1, elige característica
1. Motor 2. Potencia 3. Velocidad 4. Consumo 
Característica [1-4]: 1
Característica: 1
Ganador(es) de la jugada: Jugador1 
Ganador(es) de la jugada: Jugador1 Jugador3 
Ganador(es) de la jugada: Jugador1 Jugador2 Jugador3 
Ganador(es) de la jugada: Jugador1 Jugador4 
Ganador(es) de la jugada: Jugador3 Jugador4 
Ganador(es) de la jugada: Jugador1 Jugador2 Jugador3 Jugador4 
|----------------------|
|Rover Sterling (GB)   |
|----------------------|
|Motor: 2494 cc        |
|Potencia: 167 CV      |
|Velocidad: 211 km/h   |
|Consumo 100km: 9.5 l  |
|----------------------|
Jugador1, elige característica
1. Motor 2. Potencia 3. Velocidad 4. Consumo 
Característica [1-4]: 2
|----------------------|----------------------|----------------------|----------------------|
|Rover Sterling        |Emelba Siete          |Fiat Croma 2000 i.e.  |Nissan Sunny          |
|----------------------|----------------------|----------------------|----------------------|
|Motor: 2494 cc        |Motor: 1461 cc        |Motor: 1995 cc        |Motor: 1585 cc        |
|Potencia: 167 CV      |Potencia: 86 CV        |Potencia: 120 CV      |Potencia: 73 CV        |
|Velocidad: 211 km/h   |Velocidad: 160 km/h   |Velocidad: 195 km/h   |Velocidad: 160 km/h   |
|Consumo 100km: 9.5 l  |Consumo 100km: 13.0 l |Consumo 100km: 11.0 l |Consumo 100km: 8.7 l  |
|----------------------|----------------------|----------------------|----------------------|
Ganador(es) de la jugada: Jugador1 
Resultados:
--------------------
Jugador1 ha ganado: 0
Jugador2 ha ganado: 0
Jugador3 ha ganado: 0
Jugador4 ha ganado: 0
--------------------
Resultados:
--------------------
Jugador1 ha ganado: 1
Jugador2 ha ganado: 1
Jugador3 ha ganado: 1
Jugador4 ha ganado: 1
--------------------
Resultados:
--------------------
Jugador1 ha ganado: 1
Jugador2 ha ganado: 1
Jugador3 ha ganado: 1
Jugador4 ha ganado: 1
--------------------
Resultados:
--------------------
Jugador1 ha ganado: 4
Jugador2 ha ganado: 3
Jugador3 ha ganado: 2
Jugador4 ha ganado: 2
--------------------
Resultados:
--------------------
Jugador1 ha ganado: 2
Jugador2 ha ganado: 2
Jugador3 ha ganado: 3
Jugador4 ha ganado: 4
--------------------
Resultados:
--------------------
Jugador1 ha ganado: 2
Jugador2 ha ganado: 3
Jugador3 ha ganado: 3
Jugador4 ha ganado: 2
--------------------
```

## Datos

Para que los valores se ajusten a los que aparecen en el enunciado de este trabajo se han utilizado las siguientes instancias de `Carta`:

```java
Carta("Jaguar XJ 6 3.6", "GB", 3590, 221, 219, 13.5);
Carta("Mercury Sable", "EEUU", 2513, 102, 185, 13.5);
Carta("Seat Ibiza 1.5 GLX", "ES", 1461, 85, 168, 9.5);
Carta("Audi 80 Quattro", "DE", 1847, 113, 193, 11.2);
Carta("Volvo 780", "SWE", 2458, 165, 200, 14.5);
Carta("Opel Omega 2.0i", "DE", 1998, 122, 200, 10.4);
Carta("Citroen ZX 1.9i", "FR", 1905, 130, 200, 9.8);
Carta("Ford Sierra 2.0i", "ES", 1993, 120, 200, 10.5);
Carta("Fiat Tipo 1.6ie", "IT", 1581, 110, 200, 9.8);
Carta("Peugeot 405 1.9i", "FR", 1905, 130, 200, 9.8);
Carta("Renault 19 1.8i", "FR", 1764, 95, 200, 9.8);
Carta("BMW 318i", "DE", 1796, 113, 200, 9.8);
Carta("Rover Sterling", "GB", 2494, 167, 211, 9.5);
Carta("Emelba Siete", "ES", 1461, 86, 160, 13);
Carta("Fiat Croma 2000 i.e.", "IT", 1995, 120, 195, 11);
Carta("Nissan Sunny", "JP", 1585, 73, 160, 8.7);
```

*Juego y datos inspirado en las cartas de coches de los años 80.*

## Evaluación

| Clase | Elemento | Calificación | Puntuación |
| :--- | :--- | :---: | :---: |
| **Carta** | constantes | | 2 |
| | atributos | | 3 |
| | constructor1 | | 3 |
| | constructor2 | | 3 |
| | getters y setters | | 3 |
| | gana | | 3 |
| | pintar | | 3 |
| **Baraja** | constante | | 1 |
| | atributos | | 1 |
| | constructor | | 1 |
| | sacarCarta | | 3 |
| | getters | | 3 |
| **Jugada** | constantes | | 2 |
| | atributos | | 2 |
| | constructor | | 2 |
| | ganadores | | 6 |
| | pintarCarta | | 2 |
| **Jugador** | atributos | | 3 |
| | constructor | | 1 |
| | getters | | 1 |
| | meterCarta | | 4 |
| | sacarCarta | | 4 |
| **Juego** | atributos | | 5 |
| | getJugador | | 3 |
| | setJugador | | 3 |
| | getter y setter de turno | | 2 |
| | repartirCartas | | 5 |
| | jugarJugada | | 9 |
| | actualizarContadores | | 7 |
| | mostrarGanadores | | 8 |
| | mostrarResultados | | 2 |
| **TOTAL** | | | **100** |
