#### Autores:
* Felipe Alejandro Mendoza N.
* Diego Avila C.
* Valentina Rodriguez

## Introducción
En esta Wiki se describira y explicara la configuración y simulación del proyecto final propuesto.

## Configuración
Se configuró una red Campus en donde su dirección IP es: 128.14.0.0/16 en donde se crearon 5 VLANs:

![image](https://github.com/diegoac231/Proyecto-Final-Redes/assets/125577841/3382d190-f4dd-432e-a928-f43f29e6f030)

Realizamos las subredes con mascara de subred variable organizando las redes de mayor número de clientes requeridos a menos y para cada red se encontró el numero al que se eleva el 2 para que el resultado sea el número mayor más cercano a el de número de clientes requeridos. Luego con ese número que obtuvimos, nos dice el número de ceros que tiene la máscara de subred. Al pasar la máscara de subred, el ultimo número (que lo llamaremos x) se le realiza la siguiente ecuación 256 – x y el resultado es el numero que se le aumentará al ip id y ese será el siguiente ip id de la siguiente red.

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

Conexión WEB


## Verificaciones del funcionamiento

![image](https://github.com/diegoac231/Proyecto-Final-Redes/assets/125577841/89098363-1d25-45dd-a2e8-5f0fb350c4d6)

![image](https://github.com/diegoac231/Proyecto-Final-Redes/assets/125577841/ab194498-6b0a-49ed-b804-e5359760dbf1)

![image](https://github.com/diegoac231/Proyecto-Final-Redes/assets/125577841/de18bef7-86ba-4ab8-b5d3-abf64ab699b6)


![image](https://github.com/diegoac231/Proyecto-Final-Redes/assets/125577841/78416fd8-2bbd-4e47-8e90-f99c8fe6810c)

![image](https://github.com/diegoac231/Proyecto-Final-Redes/assets/125577841/55590d3d-2914-462f-af43-f63b0130b05e)

El paquete pasa desde la PC2 a el Patch Panel-B

![image](https://github.com/diegoac231/Proyecto-Final-Redes/assets/125577841/9ee88901-04d1-4cd6-a8af-7e82bc7830e5)

Del patch panel-B pasa al SW1

![image](https://github.com/diegoac231/Proyecto-Final-Redes/assets/125577841/75196edf-ae03-497b-9468-d89c30aff955)

Del SW1 pasa al SW3

![image](https://github.com/diegoac231/Proyecto-Final-Redes/assets/125577841/9a8877f8-7846-4827-a091-c9893c59359f)

Del SW3 pasa al router R1_Campus

![image](https://github.com/diegoac231/Proyecto-Final-Redes/assets/125577841/becd5049-aacc-48b1-8941-7ffd9df4f79c)

Del router R1_Campus pasa al patch panel de interconexiones para pasar al SW3

![image](https://github.com/diegoac231/Proyecto-Final-Redes/assets/125577841/7bfe966d-4b92-4a1c-bdef-9cb644ea26f7)

Despues vuelve a pasar al patch panel de interconexiones y va hacia  el SW4, SW1 y el SW2

![image](https://github.com/diegoac231/Proyecto-Final-Redes/assets/125577841/7443f60d-cd57-436d-8d85-8559631a773d)

![image](https://github.com/diegoac231/Proyecto-Final-Redes/assets/125577841/d35d0e88-96df-46e4-bc35-a2dcd49a60e5)

![image](https://github.com/diegoac231/Proyecto-Final-Redes/assets/125577841/becd7962-c348-474f-bf3c-e011096c48bf)

Ya haciendo esto, el paquete llega al PC11

![image](https://github.com/diegoac231/Proyecto-Final-Redes/assets/125577841/ca363720-b8a6-40fe-b993-28bd73cc6729)

![image](https://github.com/diegoac231/Proyecto-Final-Redes/assets/125577841/66f048b8-d0ab-4f89-9a16-30fb11a77c7a)

![image](https://github.com/diegoac231/Proyecto-Final-Redes/assets/125577841/947f1af2-5d07-4977-a512-8d4a2e51b657)

Ahora el paquete vuelve al patch panel B

![image](https://github.com/diegoac231/Proyecto-Final-Redes/assets/125577841/d1e6d561-03f2-4681-8c70-2bb780731fc1)

Y de ahí vuelve a pasar por el patch panel de interconexiones

![image](https://github.com/diegoac231/Proyecto-Final-Redes/assets/125577841/e12097bf-84f9-41d5-9ce0-52e80bb1094f)

![image](https://github.com/diegoac231/Proyecto-Final-Redes/assets/125577841/bc55ee92-35b3-45da-9f8b-076dc711d924)

Despues de eso, el paquete pasa por el SW4

![image](https://github.com/diegoac231/Proyecto-Final-Redes/assets/125577841/88a83bc4-00d6-4697-a273-f1df1d681336)

Vuelve a pasar por el Patch panel B

![image](https://github.com/diegoac231/Proyecto-Final-Redes/assets/125577841/5d136ad1-b7c9-4f8b-99af-66f185290ed9)

Y listo, tenemos conexión entre la pc2 y la pc11


Conexión WEB

![image](https://github.com/diegoac231/Proyecto-Final-Redes/assets/125577841/dc6a8410-7f89-4eb3-86a4-77026ce863e4)

Primero, en el PC se llama a la página que queremos acceder.

![image](https://github.com/diegoac231/Proyecto-Final-Redes/assets/125577841/54870360-1718-4dcb-b6b0-5f6a5678407b)

Este envía el paquete hasta su switch más cercano

![image](https://github.com/diegoac231/Proyecto-Final-Redes/assets/125577841/6880fdca-a90f-49ed-a4d0-cfacd905ba8f)

El switch se lo envía a los switches conectados a él para que el que tiene la conexión con el router se lo envié, como se ve en la siguiente foto

![image](https://github.com/diegoac231/Proyecto-Final-Redes/assets/125577841/9eec125f-0bcb-44c0-b35b-9490c78b68e9)

Este router a través del RIP versión dos, le envía el paquete a el router ISP porque este ya sabe que tiene la red que estamos buscando y enviando

![image](https://github.com/diegoac231/Proyecto-Final-Redes/assets/125577841/469b3079-6b34-443a-817f-a295048cdd8d)

El ISP envía el mensaje al switch de la red para que este se la pase a el servidor DNS

![image](https://github.com/diegoac231/Proyecto-Final-Redes/assets/125577841/5b585c1a-a1ba-4a7d-a4ad-e13418a18116)

![image](https://github.com/diegoac231/Proyecto-Final-Redes/assets/125577841/eaa1d84f-d4d1-4d20-b405-3b04f41633a3)

En el servidor DNS devuelve el paquete al pc para decirle que ip pertenece a la pagina que esta buscando, este paquete se devuelve por la misma ruta hasta llegar al pc como se ve en la figura siguiente.

![image](https://github.com/diegoac231/Proyecto-Final-Redes/assets/125577841/2aac54b6-413c-4636-a5ef-4b03148ded1e)

![image](https://github.com/diegoac231/Proyecto-Final-Redes/assets/125577841/2bac287e-cad2-4cd4-bd36-656822163021)

Aquí se crea el otro paquete (Verde) para ya conectarse al servidor web y tener conectividad, este paquete vuelve al servidor por la misma ruta mostrada para el paquete marron.

![image](https://github.com/diegoac231/Proyecto-Final-Redes/assets/125577841/29a3e964-5406-4008-84c6-43d26aaf73e2)

El paquete llega al servidor y vuelve por el mismo camino dándole conexión al PC y de esta forma se logró la conectividad 

## Conclusiones
Concluyendo el proyecto con exito. Se puede concluir que los conceptos del curso fueron reforzados y practicados existosamente. Se logro la obtención de la habilidad de la creación de diferentes tipos de redes segun sean las necesidades(LAN y/o WAN). Y la manipulación de estas por medio de los conocimientos de los distintos dispositvos, intermediarios, terminales y demas junto con sus respectivas configuraciones. Sin dejar de lado la mencion del conocimientos de los distintos protocolos y lineamientos existentes. Finalmente la practica nos permitio visualizar lo que puede ser un acercamiento a lo que podría una situación en la vida real de nosotros como Ingenierios Informaticos.

## Acta de Reunión
Acta de reunión de proyecto final
Mayo 06 de 2023 

Asistentes

Felipe Mendoza, Valentina Rodriguez y Diego Avila.

Orden del día 

Distribución de roles y tareas.

Desarrollo

Se realizó una reunión remota mediante la plataforma de Microsoft Teams con los tres integrantes del grupo de trabajo. La reunión inició leyendo las indicaciones y la rubrica del proyecto(Word y Excel) para que así cada integrante tuviera una idea de las diferentes tareas que se necesitaban realizar. Ya teniendo esto claro, y tomando en cuenta la habilidades de cada integrante, procedimos con la división de roles, adicionalmente, llegamos al acuerdo de comunicarnos mediante un grupo de chat de la aplicación whatsapp por si cualquier integrante del grupo presentaba alguna dificultad o duda. Por último, fijamos volver a reunirnos por Teams el 17 de mayo de 2023.

## Actas de Reunión 
### Acta #1
Acta de reunión de proyecto final
Mayo 06 de 2023 

Asistentes

Felipe Mendoza, Valentina Rodriguez y Diego Avila.

Orden del día 

Distribución de roles y tareas.

Desarrollo

Se realizó una reunión remota mediante la plataforma de Microsoft Teams con los tres integrantes del grupo de trabajo. La reunión inició leyendo las indicaciones y la rubrica del proyecto(Word y Excel) para que así cada integrante tuviera una idea de las diferentes tareas que se necesitaban realizar. Ya teniendo esto claro, y tomando en cuenta la habilidades de cada integrante, procedimos con la división de roles, adicionalmente, llegamos al acuerdo de comunicarnos mediante un grupo de chat de la aplicación whatsapp por si cualquier integrante del grupo presentaba alguna dificultad o duda. Por último, fijamos volver a reunirnos por Teams el 17 de mayo de 2023.

### Acta 2
Acta de reunión de proyecto final
Mayo 10 de 2023 

Asistentes

Felipe Mendoza, Valentina Rodriguez y Diego Avila.

Orden del día 

Verificación y socialización de avances. "Dudas y/o problemas(?)"

Desarrollo

Se realizó una reunión presencial en la Universidad. Con respecto a la reunión anterior, se socializo los primeros avances que habia realizado cada uno. Ya sea del montaje de la topología como investigación y estudio para realización de los multiples elementos solicitados. Se reasignaron los roles por dominio de los temas segun lo estudiado de cada uno. Y se establecio una tercera reunión para el siguiente fin de semana(13 o 14 de mayo).

### Acta 3
Acta de reunión de proyecto final
Mayo 14 de 2023 

Asistentes

Felipe Mendoza, Valentina Rodriguez y Diego Avila.

Orden del día 

Verificación de avances, configuración campus y servidores.

Desarrollo

Se realizó una reunión remota mediante la plataforma de Microsoft Teams con los tres integrantes del grupo de trabajo. La reunión consisitio en la verificación en los avances realizados en el apartado del campus. Configuración de switches, vlans, routers y servidores. Y observar posibles errores que  estuvieran presentes. Para posteriormente en la ultima reunión, terminar con el setup de la casa inteligente y el access point.

### Acta 4
Acta de reunión de proyecto final
Mayo 17 de 2023 

Asistentes

Felipe Mendoza, Valentina Rodriguez y Diego Avila.

Orden del día 

Verificación de avances, casa inteligente, access point, video y wiki

Desarrollo

Se realizó una reunión remota mediante la plataforma de Microsoft Teams con los tres integrantes del grupo de trabajo. La reunión fue realizada con el fin de verificar los elementos que quedaban restantes a realizar. Como lo eran el setup de la casa inteligente y el AC inalambrico. Con la verificación de que todo funcionaba, se procedio a dialogar lo que debia ir en la wiki y finalizar con la realización del video. Con esta reunión lo ideal era haber terminado el proyecto, sin embargo posteriormente pudieron haber algunos cambios ligeros que serían dialogados por el grupo de WhatsApp.



## Comandos adicionales utilizados

cisco


vlan 35
name vlan35
exit
vlan 20
name vlan20
exit
vlan 40
name vlan40
exit
vlan 55
name vlan55
exit


vlan 99
name vlan99
exit
interface range fa0/2-6
switchport mode trunk
switchport access vlan 99
exit


interface range fa0/7-10
switchport mode access
switchport access vlan 35
exit

interface range fa0/11-15
switchport mode access
switchport access vlan 20
exit

interface range fa0/16-20
switchport mode access
switchport access vlan 40
exit

interface range fa0/21-24
switchport mode access
switchport access vlan 55
exit


interface range fa0/2-6
switchport mode trunk
exit


do show vlan

spanning-tree mode rapid-pvst


hostname SW1
enable secret cisco123
line console 0
password cisco123
exit
line vty 0 4
password cisco123
login
exit
banner motd #SOLO ADMIN#




Router

interface fa0/1.20
encapsulation dot1q 20
ip ad 128.14.0.1 255.255.252.0
no shutdown
exit

interface fa0/1.35
encapsulation dot1q 35
ip ad 128.14.4.1 255.255.252.0
no shutdown
exit

interface fa0/1.40
encapsulation dot1q 40
ip ad 128.14.8.1 255.255.252.0
no shutdown
exit

interface fa0/1.55
encapsulation dot1q 55
ip ad 128.14.12.1 255.255.255.0
no shutdown
exit

interface fa0/1
no shutdown


interface fa0/1.99
encapsulation dot1q 99
ip ad 128.14.13.1 255.255.255.0
ip helper-address 128.14.12.254
no shutdown
exit




interface fa0/1.20
ip helper-address 128.14.12.254
exit
interface fa0/1.35
ip helper-address 128.14.12.254
exit
interface fa0/1.40
ip helper-address 128.14.12.254
exit
interface fa0/1.55
ip helper-address 128.14.12.254
exit




Router serial campus

interface serial 0/2/0
ip address 11.130.6.1 255.255.255.0
no shutdown

router rip
version2
(Las redes que conoce)
network 11.130.6.0
network 128.14.0.0
network 128.14.4.0
network 128.14.8.0
network 128.14.12.0

hostname R1
enable secret cisco123
line console 0
password cisco123
exit
line vty 0 4
password cisco123
login
exit
banner motd #SOLO ADMIN#







Router serial ISP

interface serial 0/2/0
ip address 11.130.6.2 255.255.255.0
no shutdown

interface fastEthernet 0/0
ip address 209.175.54.1 255.255.255.224
no shutdown

router rip
version2
(Las redes que conoce)
network 11.130.6.0
network 209.175.54.0

hostname ISP
enable secret cisco123
line console 0
password cisco123
exit
line vty 0 4
password cisco123
login
exit
banner motd #SOLO ADMIN#


servidores 209.175.54.0/24


Socket servidor

from tcp import *
from time import *

port = 1234
server = TCPServer()

def onTCPNewClient(client):
	def onTCPConnectionChange(type):
		print("connection to " + client.remoteIP() + " changed to state " + str(type))
		
	def onTCPReceive(data):
		print("received from " + client.remoteIP() + " with data: " + data)
		x = int(data)%2
		if x == 0:
			client.send("Hola")
		else:
			client.send("Adios")
		# send back same data
		client.send(data)

	client.onConnectionChange(onTCPConnectionChange)
	client.onReceive(onTCPReceive)

def main():
	server.onNewClient(onTCPNewClient)
	print(server.listen(port))
	
	# don't let it finish
	while True:
		sleep(3600)

if __name__ == "__main__":
	main()



socket cliente


from tcp import *
from time import *

serverIP = "10.0.0.3"
serverPort = 1234

client = TCPClient()

def onTCPConnectionChange(type):
	print("connection to " + client.remoteIP() + " changed to state " + str(type))

def onTCPReceive(data):
	print("received from " + client.remoteIP() + " with data: " + data)

def main():
	client.onConnectionChange(onTCPConnectionChange)
	client.onReceive(onTCPReceive)

	print(client.connect(serverIP, serverPort))

	count = 0
	while True:
		count += 1
		data = count
		client.send(data)

		sleep(5)

if __name__ == "__main__":
	main()

## Bibliografia

* Skills for all - Networking Essentials
* https://www.youtube.com/watch?v=5oONb9RKvCM
* https://www.youtube.com/watch?v=Ekr0vXDnlrM
* https://www.youtube.com/watch?v=Q4MmHTT7lPA
* https://www.youtube.com/watch?v=s_ZjESoBfDg
* https://www.youtube.com/watch?v=JTAvQQ5PPmk
* https://www.youtube.com/watch?v=Uh2DcZjrFuM
* https://www.youtube.com/watch?v=IMwxIyqpbMU
* https://www.youtube.com/watch?v=40A-Ya9sDJo
* https://www.youtube.com/watch?v=qRKTaR3jiGg
