Una de las cosas más comunes es que los niños pasen por la casa encendiendo luces... Pero no las apagan. Un escenario perfecto para nuestro sistema domótico.

## Qué vamos a hacer

Automatizar las luces de forma que se enciendan cuando alguien pasa por un pasillo y apagarlas cuando no hay nadie

## Qué necesitamos

- Poder controlar las luces del pasillo en cuestión, por ejemplo, con un [Shelly](Shelly) o bien con un interruptor inteligente
![Shelly 1](https://github.com/Domotica-Compatible/WIKI-DOMOTICA/blob/main/fotos/shelly1.png?raw=true)
- Poder controlar cuando alguien pasa por el pasillo, por ejemplo, con un [Sensor de Movimiento de Aqara](Sensor-de-Movimiento-de-Aqara)
![Sensor](https://github.com/Domotica-Compatible/WIKI-DOMOTICA/blob/main/fotos/sensor_presencia_aqara.jpg?raw=true)
## Instalación

- Instalamos el Shelly -o el interruptor- para poder controlar las luces de la estancia en cuestión. 
- Colocamos el sensor en un punto estratégico para que detecte esa estancia. Hay que ir con cuidado porque son bastante sensibles y pueden detectar casi todo lo que tengan a la vista.

## Automatización

Con la App que queramos automatizar generamos unas reglas simples:

- Cuando se detecta movimiento, encender la luz.
- Cuando se deja de detectar, apagarla.