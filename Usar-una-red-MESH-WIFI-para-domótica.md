Con la cantidad de dispositivos que vamos instalando en casa, es posible que necesitemos una red WIFI más fiable que la que proveen los routers de las empresas de telecomunicaciones. 

# Routers MESH al rescate

Existen en el mercado varias opciones de routers MESH que permiten crear una "malla" de WIFI que extiende y mejora la calidad de nuestra WIFI permitiendo conectar muchos más aparatos a ella. Algunos de los preferidos por la gente del canal de Telegram:

- [Amazon EERO](https://eero.com)
- [TP-Link Deco](https://eero.com)

# Cómo conectarlos

Se trata de anular -o cambiar- la WIFI del router de nuestra operadora para que los dispositivos MESH pasen a controlarla. El esquema sería este:

```

        Fibra                         Cable Ethernet                 WIFI
 ---------------  ROUTER OPERADORA ------------------- Router MESH - - - - - - Dispositivos

```

## Desactivando el router de la operadora y poniendo la red MESH

En el router de la operadora hay que evitar que siga siendo nuestra WIFI. Hay dos formas de hacerlo: quitando la WIFI o cambiándole el nombre (el SSID). 


### Opción 1: Cambiando el nombre a la red WIFI

Por si acaso quieres volverte a conectar, es posible que no quieras desactivar del todo tu red WIFI. Puedes hacerlo de la siguiente forma:

- Apuntarse: Nombre (SSID) de la WIFI y la contraseña.
- Ahora, cambia el nombre de la WIFI. Así podrás volver a conectarte a ella si lo necesitas. Ten presente que cuando hagas esto, te desconectará de todos los dispositivos.

Ahora conecta el Router MESH al router de la operadora mediante cable.

- Configura la WIFI del router MESH para que tenga el mismo Nombre (SSID) y la contraseña que tenía el router de la operadora.

Y ya está! Ya puedes funcionar!

_Es posible que tus dispositivos no funcionen hasta que no desactives/actives la WIFI porque no detectarán el cambio de la red automáticamente. Simplemente apaga y enciende cada dispositivo y debería funcionar_


### Opción 2: Desactivando la red WIFI del router de la operadora

Quitar la WIFI es la forma más limpia de hacerlo. Aquí hay que hacer tres cosas:

- Apuntarse: IP del router (suele ser algo así como 192.168.x.1), Nombre (SSID) de la WIFI y la contraseña.
- Poner en modo "bridge" el router. Es decir, el router sirve Internet, pero no sirve direcciones IP. Hay routers que tienen ese "modo". En otros se puede hacer manualmente desactivando el DHCP, que es el que sirve direcciones IP.
- Desactivar la WIFI. Haz esto lo último, porque te dejará sin Internet. 


_NOTA: Si necesitas conectarte al router por algún motivo, siempre puedes hacerlo con un cable ethernet, y poniendo la dirección IP de tu dispositivo a mano. Algo así como 192.168.x.123 y puerta de enlace (gateway) 192.168.x.1 te permitirá conectarte al router._


Ahora conecta el router MESH al de la operadora y configuralo:

- Como hemos deshabilitado el DHCP, hay que decirle al router MESH cuál es su dirección de Internet. Utiliza la IP que hemos anotado antes. 

```
Por ejemplo, imagina que la ip del router de operadora era 192.168.1.1. Pues puedes ponerle al router MESH:

Dirección IP: 192.168.1.100 
Mascara: 255.255.255.0
Gateway: 192.168.1.1

Los DNS a veces vienen preconfigurados a veces no. Estos que te dejo son de Google. Van bien y son gratis.
DNS primario: 8.8.8.8
DNS secundario: 8.8.4.4
```
- Ahora activa la WIFI, ponle el MISMO nombre que tenía la de tu operador y la misma contraseña.

Y ya está! Deberías tener funcionando tu red MESH


_Es posible que tus dispositivos no funcionen hasta que no desactives/actives la WIFI porque no detectarán el cambio de la red automáticamente. Simplemente apaga y enciende cada dispositivo y debería funcionar._