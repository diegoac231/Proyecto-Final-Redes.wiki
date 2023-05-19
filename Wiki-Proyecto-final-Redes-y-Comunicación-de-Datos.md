#### Autores:
* Felipe Alejandro Mendoza N.
* Diego Avila C.
* Valentina Rodriguez

## Introducción
En esta Wiki se describira y explicara la configuración y simulación del proyecto final propuesto.

## Configuración
Se configuró una red Campus en donde su dirección IP es: 128.14.0.0/16 en donde se crearon 5 VLANs:

![image](https://github.com/diegoac231/Proyecto-Final-Redes/assets/125577841/3382d190-f4dd-432e-a928-f43f29e6f030)

VLAN 99: Nativa=====Configurada para los puertos: Fa0/2-0/6, Gig0/1-2
VLAN 35: Biblioteca=====Configurada para los puertos: Fa0/7-0/10
VLAN 20: Estudiantes=====Configurada para los puertos: Fa0/11-0/15; Wireless NI
VLAN 40: Profesores=====Configurada para los puertos: Fa0/16-0/20; Wireless NIC
VLAN 55: Servicio técnico=====Configurada para los puertos: Fa0/21-0/24; Wireless NIC
Tomando esto en cuenta, se realizaron las siguientes conexiones: 

![image](https://github.com/diegoac231/Proyecto-Final-Redes/assets/125577841/698a0782-2c10-494c-9e8e-7351a7d99b78)
![image](https://github.com/diegoac231/Proyecto-Final-Redes/assets/125577841/f8e236f4-c5b3-47d1-b710-882f12249bb7)

Se realizó la configuración básica del switch, y a continuación configuramos cada VLAN con el siguiente proceso:
Switch(config)# vlan (numero de la VLAN)
Switch(config-vlan)#exit
Switch(config)# interface range fastEthernet 0/(rango de los puertos)
Switch(config-if-range)#switchport mode access
Switch(config-if-range)#switchport access vlan (numero de la VLAN que coresponda al rango de puertos asignados)
Switch(config-if-range)#exit
Switch(config)# interface gigabitEthernet 0/1 (este es el puerto en el cual esta conetctado el router1 campus al SW3)
Switch(config-if)# switchport mode trunk
Y para guardar todo esto se utilizó el comando copy running-config startup-config
Ya con esto configurado, proseguimos a la configuración del router, en un principio se realizaron las configuraciones básicas, y después realizamos la siguiente configuración: 
Router(config)# interface gigabitEthernet 0/1
Router(config-if)# no shutdown
Router(config-if)# ip address 128.14.0.1 255.255.255.0
Router(config-if)# exit
Router(config-)# interface gigabitEthernet 0/1.(numero de VLAN)
Router(config-subif)# encapsulation dot1Q (numero VLAN)
Router(config-subif)# ip address (colocacmos la respective direccion ip que corresponda con el numero de VLAN junto a su respectiva mascara de subred como se ve en la tabla naranja)
(aun no usamos el comando exit)
Después de esto, le asignamos una dirección IP, una mascara de subred y un Default Gateway a nuestro servidor 

![image](https://github.com/diegoac231/Proyecto-Final-Redes/assets/125577841/9c28bd63-ca90-44c1-bc98-9278d7360271)

Ya con esto listo, nos fuimos a la pestaña de Services, seleccionamos la opción DHCP y realizamos la siguiente configuración de un pool para todas las VLANs

![image](https://github.com/diegoac231/Proyecto-Final-Redes/assets/125577841/f42920b8-ae6f-497a-b39a-9fe704309f50)

![image](https://github.com/diegoac231/Proyecto-Final-Redes/assets/125577841/2c7d42a9-3835-4f03-ae6e-c8cd544e8ea0)

Y después de esto volvemos a la configuración del router en donde la habíamos dejado y hacemos lo siguiente:
Router(config-subif)# ip helper-address 128.14.12.254 (la direccion IP de nuestro servidor DHCP)
Router(config-subif)# exit
Router(config)#
(ya despues de esto hacemos el mismo proceso del router y del servidor para todas las VLANs)

Gracias a esto, no va a ser necesario asignarle una dirección ip manualmente a cada PC, sino que este se le asignará automáticamente dependiendo del puerto en el que este conectado,

El router en nuestra red de Campus nos va a ayudar a que exista comunicación entre usuarios que se encuentran en diferentes VLANS, ya que sin este, solo se podrían comunicar los usuarios que se encuentran dentro de la misma VLAN. 
Ahora para los dispositivos están conectados de manera Wireless tenemos que hacer lo siguiente:
Abrimos nuestro Wireless LAN controller

![image](https://github.com/diegoac231/Proyecto-Final-Redes/assets/125577841/ab53fb42-eb13-4a63-8979-4c0e1ae13349)

Acá vamos a poder administrar y controlar las redes inalámbricas. Aquí vamos a hacer la asignación de VLAN a SSID. Esta nos permite configurar diferentes VLAN para diferentes SSID, lo cual permite separar el tráfico de diferentes redes o segmentos en la red inalámbrica. Adicionalmente, se realiza la configuración de etiquetado VLAN, lo cual permite configurar el etiquetado VLAN 802.1Q en los paquetes inalámbricos.

![image](https://github.com/diegoac231/Proyecto-Final-Redes/assets/125577841/9d58a55d-ae2b-4366-87a6-48f32405579e)

Y para conectar las laptops a las redes inalambricas, tenemos que entrar a la pestaña de desktop, elergir PC wireless y en esa ventana nos va a permitir conectarnos a la red inalambrica deseada.

![image](https://github.com/diegoac231/Proyecto-Final-Redes/assets/125577841/fd8e86f7-e13a-4035-8acb-afafdcedfb9b)

Y para conectar las tablets y/0 smartphones tenemos que conectarnos de una manera diferente: primero nos metemos a config y elegimos la opción de Wireless, en esta ventana vamos a elegir la SSID de VLAN a la cual nos queremos conectar. En authentication elegimos la opción WPA2-PSK, e introducimos la contraseña que le hemos asignado a la VLAN que deseamos. 

![image](https://github.com/diegoac231/Proyecto-Final-Redes/assets/125577841/f03f785e-5488-4539-b5df-857f38c7158f)


Ahora para conectar tanto nuestros de la red Campus como a los usuarios de Mi casa inteligente, tenemos que conectar nuestro router Campus a nuestro router ISP mediante un cable serial DCP. Para lograr esto tuvimos que colocar el modulo WIC-1T en ambos routers.

![image](https://github.com/diegoac231/Proyecto-Final-Redes/assets/125577841/e720e6e4-f825-4022-842b-91373e6381be)

Para la configuración y construcción de la casa inteligente. Se realizo la topología solicitada. 
Se hicieron las respectivas conexiones, incluyendo la conexión manuel inalambrica que se tenía que realizar en el caso del smartphone y la laptop.
Esta se realizo manuealmente por medio del aparta wireless en el cual se registraba en el ssid la red que en nuestra caso era HomeGateway para conectar.

![image](https://github.com/diegoac231/Proyecto-Final-Redes/assets/125577841/f61375e8-1c6d-4b9a-8fc2-83c64bb55717)

Se procedio con la configuración de los dispositivos Iot. Para poder ser controlados desde cualquier otro dispositivo, era necesario cambiar la configuración de server de estos a HomeGateway. La cual era la que habilitaba a todos los dispositivos que estuvieran en la red la capacidad de detectar y controlar este tipo de dispositivos.

![image](https://github.com/diegoac231/Proyecto-Final-Redes/assets/125577841/f2f441a7-ac39-4a5f-87fd-5ad7c074a8df)

Con esto realizado, para finalizar unicamente era necesario entrar en cualquier dispositivo. Ingresar al desktop y seleccionar la opcion de IoT Monitor. Donde se mostraba una pagina en la cual de manera predeterminada te direccionaba y te permitia el acceso con un usuario y contraseñas de igual forma predeterminadas. Para terminar con el acceso a todos los dispositivos IoT.

![image](https://github.com/diegoac231/Proyecto-Final-Redes/assets/125577841/6d29d3f2-0d28-4679-9ab9-00d1099a6679)

