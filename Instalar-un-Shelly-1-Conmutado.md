Una de las cosas más habituales a la hora de instalar un Shelly 1 es que hay algunos interruptores que son conmutados (hay más de uno para la misma luz) con lo que la instalación no es tan simple.

Si queremos que los interruptores sigan funcionando, habría que:
- Instalar el [Shelly1](Shelly1) tras el último, entre la luz y el interruptor.
- Cambiar el modo del [Shelly1](Shelly1) a "Toggle" para que cambie de encendido/apagado cada vez que se toca el interruptor.

## Qué cables necesitas

- Un cable neutro: suele ser azul.
- Un cable de fase para alimentar la luz y e [Shelly1](Shelly1)
- Identificar el cable que sale del último interruptor hasta la luz que quieres automatizar. 

El esquema con 3 interruptores sería el siguiente:

![Esquema conmutado](https://github.com/Domotica-Compatible/WIKI-DOMOTICA/blob/main/fotos/shelly_conmutado.png?raw=true)

## Cómo se hace

Lo normal es que detrás de los interruptores no tengas neutro, y es posible que poco espacio, así que lo más fácil es instalar el Shelly en una caja de registro o junto a la lámpara. Lo más fácil suele ser la caja, ya que al converger cables es más probable que tengas todo lo que necesitas. 

### Identificar el último interruptor

Los interruptores conmutados tienen 3 cables -menos los que hacen de puente, ahora lo vemos-. Uno de los interruptores tendrá un cable que siempre tiene corriente cuando la lámpara está encendida y no la tiene cuando no. Normalmente además, es de otro color. Ese es el cable de la lámpara que necesitamos.

Hay dos formas:
- La fácil: Usando un tester para medir la electricidad. Así encendiendo y apagando la luz puedes encontrar el cable.
- La difícil: 
 - Si hay 3 o más, abres los interruptores. El primero y el último tienen solo 3 cables. Descarta el resto.
 - Cuando tengas solo dos con 3 cables, haz la prueba de encender y apagar. 

Tienes que encontrar la caja de registro donde pasa el cable de la lámpara, e instalar ahí el [Shelly1](Shelly1).

--- 

Video de cómo hacerlo:

[![VIDEO](http://img.youtube.com/vi/66d6_c1esCE/0.jpg)](https://www.youtube.com/watch?v=66d6_c1esCE "[DOMÓTICA] Instalar Shelly 1 con Interruptores Conmutados")