Una de las cosas más comunes es que los niños pasen por la casa encendiendo luces... Pero no las apagan. Un escenario perfecto para nuestro sistema domótico.

## Qué vamos a hacer

Automatizar las luces de forma que se enciendan cuando alguien pasa por un pasillo y apagarlas cuando no hay nadie

## Qué necesitamos

- Poder controlar las luces del pasillo en cuestión, por ejemplo, con un [Shelly](Shelly) o bien con un interruptor inteligente
- Poder controlar cuando alguien pasa por el pasillo, por ejemplo, con un [Sensor de Presencia de Aqara](Sensor-de-Presencia-de-Aqara)

## Instalación

- Instalamos el Shelly -o el interruptor- para poder controlar las luces de la estancia en cuestión. 
- Colocamos el sensor en un punto estratégico para que detecte esa estancia. Hay que ir con cuidado porque son bastante sensibles y pueden detectar casi todo lo que tengan a la vista.

## Automatización

Con la App que queramos automatizar generamos unas reglas simples:

- Cuando se detecta movimiento, encender la luz.
- Cuando se deja de detectar, apagarla.