# Subneteo, Configuración y simulación de LAN

## Tabla de Contenidos
- 1. Introducción
     - Roles
     - Enfoque
     - Objetivos
- 2. Herramientas 
- 3. Metodología
     - a. Selección de Topologías
     - b. Conexión de Dispositivos
     - c. Protocolo STP
- 4. Resolucion a las preguntas
- 5. Retos
- 6. Conclusiones, recomendaciones y referencias

## Roles

1. Rosario: Configuración de VLANs y Subredes
2. Juan Camilo: Desarrollo web y servidores
3. Natalia: Tabla de direccionamiento para la topología

## Introducción
Se plantea profundizar en los conceptos clave relacionados con redes LAN, WLAN, VLAN, IPv4 y Subneteo, así como en la construcción y configuración de redes de área Campus, la interconexión WAN e IPv4 en entornos emulados en Packet Tracer. Se abordará también la configuración de servicios esenciales como DHCP y DNS, junto con el análisis del flujo de datos de diversos servicios a través de la red. Este estudio proporcionará una comprensión detallada y práctica de los fundamentos y operaciones de las redes informáticas, con aplicaciones concretas en la configuración y gestión de infraestructuras de red.

### Objetivos:
* Afianzar los conceptos relacionados con redes LAN, WLAN, VLAN, IPv4 y Subneteo.
* Construir y configurar redesde área Campus, basadas en tecnologías LAN y WLAN, interconexión WAN e IPv4 en la sala de redes emulada en Packet Tracer.
* Configurar el servicio de gestión dinámica de direcciones IP basado en DHCP.
* Configurar el servicio de espacio de nombres de dominio basado en DNS.
* Simular y analizar el flujo de datos de los diferentes servicios a través de la red en Packet Tracer.

## Herramientas:
Se utilizó el software Cisco Packet Tracer para diseñar y simular conexiones alámbricas e inalámbricas.


## Metodología

a.
### Topología
![Captura de pantalla 2024-05-04 140132](https://github.com/Juanherndia/Lab_Cisco/assets/145281367/2a366623-1370-4154-9b3a-7c0ed8b872e1)



b.
Se conecto todo utilizando cables de cobre y también teniendo en cuenta las configuraciones  detalladas de las VLAN en los switches. Comenzando con la conexión del Switch 1 al patch panel A, se estableció la base de la red para los equipos de la sala, asegurando la conectividad entre los patch panels mediante punchdowns.

Posteriormente, se asignaron direcciones IPv4 estáticas a cada computadora, garantizando así una comunicación confiable dentro de la red. Al mismo tiempo, se configuraron las VLAN nativas en los tres switches, mientras que en el Switch 1 se implementaron específicamente las VLAN 30, 15 y 10.

El Router 1 fue configurado meticulosamente para crear subredes específicas, utilizando el protocolo de trunking para asociarlas con las VLAN nativas de los switches. Este proceso culminó con la configuración inicial de los switches y el router, lo que incluyó la asignación de nombres, contraseñas de acceso, mensajes de inicio y la especificación del número de usuarios permitidos en la red.

Para facilitar la gestión de los dispositivos, se habilitó el acceso a la configuración mediante un cable de consola conectado a una de las computadoras. Esta metodología permitió una gestión centralizada y eficiente de la red, asegurando que todos los dispositivos estuvieran correctamente configurados y operativos.

En los switches, se habilitaron y asignaron puertos exclusivamente para cada VLAN, garantizando un entorno de red ordenado y seguro. Individualmente, se habilitaron y dividieron únicamente los puertos que se utilizaron para cada VLAN.

Además, se conectaron los dispositivos inalámbricos al Access Point, y el controller se integró a la VLAN 55, destinada al servicio técnico. La WAN se estableció mediante un enlace punto a punto, lo que implicó activar las interfaces seriales y asignar una dirección IP a cada puerto. Se implementó un protocolo RIP para interconectar las redes.

En los servidores, se configuraron las direcciones IP estáticas, permitiendo una interconexión fluida entre ellos. En el contexto de la red campus, se implementó un servidor DHCP que facilita la asignación automática de direcciones IP y DNS en los dispositivos, junto con la configuración de sus respectivas VLAN.

Se crearon las siguientes VLAN en cada uno de los switches:

VLAN 99 (Servidores): Esta VLAN se asignó a los switches SW1, SW2, SW3 y SW4 para la administración y la conectividad con los servidores. Las direcciones IP de gestión para los switches son las siguientes:
- SW1: 129.14.99.2
- SW2: 129.14.99.3
- SW3: 129.14.99.4
- SW4: 129.14.99.5

VLAN 55 (Servicio Técnico): Se asignaron los puertos Fa0/1, Fa0/2, Fa0/6 y Gig0/1 en los switches para conectar dispositivos del servicio técnico. Las direcciones IP asignadas a los dispositivos son las siguientes:
- PC0: 129.14.55.7
- PC4: 129.14.55.11
- PC8: 129.14.55.15

VLAN 40 (Profesores): Los puertos Fa0/16, Fa0/17, Fa0/18 y Gig0/2 de los switches se asignaron a esta VLAN para los profesores. Las direcciones IP de los dispositivos son:
- PC1: 129.14.40.8
- PC5: 129.14.40.12
Laptop Profesor: 129.14.35.21
VLAN 20 (Estudiantes): Se asignaron los puertos Fa0/11, Fa0/12, Fa0/13 y Fa0/14 de los switches a esta VLAN para los estudiantes. Las direcciones IP asignadas son:
PC2: 129.14.20.9
PC6: 129.14.20.13
PC10: 129.14.20.17
Tablet Estudiante: 129.14.35.20
Laptop Estudiante: 129.14.35.22
Smartphone: 129.14.35.19
VLAN 35 (Biblioteca): Esta VLAN se asignó a los puertos Fa0/7, Fa0/8, Fa0/9 y Fa0/10 de los switches para la biblioteca. Las direcciones IP de los dispositivos son:
PC3: 129.14.35.10
PC7: 129.14.35.14
PC11: 129.14.35.18


c.

Para verificar que el protocolo STP estuviese configurado se suele usar el comando " show spanning-tree", mas sin embargo para este caso no se utilizo el comando "show spanning-tree", aunque configuré el protocolo en el router. No fue necesario para esta situación específica, dado que los switches ya lo tienen implementado. En cambio, nos centramos en configurar el trunking. Esta decisión se debe a que el diseño de la red no presenta bucles, y además, no hay interconexión directa de computadoras entre sí. [2]



## Resolucion a las preguntas

 Verifique que haya conectividad entre las PCs pertenecientes a la misma VLAN.
<img width="394" alt="ipconfig vlan" src="https://github.com/Juanherndia/Lab_Cisco/assets/145281367/42144ae7-66c1-4d04-a83b-803f287e3031">

 ¿Qué comandos TCP/IP debe utilizar? 

Se pueden usar: show vlan brief, configure terminal, interface [interface-id | range vlan vlan-range], switchport access vlan [vlan-id | none], show vlan, entre otros con el objetivo de ver la conexión existente de una Vlan con un dispositivo [1]


 ¿Los PCs tienen conectividad con su puerta de enlace? ¿Por qué? 

Si, es el router, ya  que están conectados al switch, por ende tienen puertos fastethernet para conectarse a otros dispositivos

<img width="535" alt="root bridge" src="https://github.com/Juanherndia/Lab_Cisco/assets/145281367/3dfc97ca-2717-438f-bc19-d2fda770824f">

 ¿Existe conectividad entre PCs pertenecientes a VLAN distintas? ¿Por qué? 

En efecto, ya que unos pc están conectados a una Vlan, mientras otros están conectados a otra Vlan, y estos reciben información o interactuar de alguna forma con ellas gracias a la Topografía troncal que se está manejando

 Capture la verificación realizada.
<img width="395" alt="ping otro compu" src="https://github.com/Juanherndia/Lab_Cisco/assets/145281367/16b647c9-e9a0-4889-9485-4081fff4486f">


 Verifique que el protocolo STP esté configurado. ¿Qué comando CISCO debe utilizar? 

Se usa show spanning-tree , no lo usé pero sí configuré el protocolo en el router, para este caso en particular no lo necesitamos ya que los switches ya lo tienen, lo que se configura es el trunking. Esto se debe a que no había bucles en el diseño, no interconectamos computadores directamente

¿Cuál Switch fue asignado como puente raíz? ¿Por qué?
El switch 2 fue asignado como puente raíz ya que este tiene la dirección MAC menor entre todos los otros switches. Esto se puede comprobar usando el comando "show spanning-tree", el cual nos muestra el orden de prioridad de los switches. 
 
Capture la verificación realizada.

<img width="850" alt="ping gateway" src="https://github.com/Juanherndia/Lab_Cisco/assets/145281367/ff067544-4375-4a8b-a7ee-ff3a2770e0d8">



 Verifique que sea posible hacer Telnet desde un PC a los demás switches y al router R1. ¿Qué comando TCP/IP debe utilizar?

Sí se puede desde los dispositivos que hacen parte de la tabla arp del switch, no se necesita comando, solo se muestra el Enable en la casilla de verificación Telnet Service para evidenciar que sí se puede desde los dispositivos en este caso en particular, pero se podría escribir “telnet”, el nombre del equipo remoto o la dirección IP y esperar a que la conexión de Telnet haga ping en el puerto para comprobar si está abierto.

 Capture la verificación realizada.
<img width="935" alt="telnet sw1" src="https://github.com/Juanherndia/Lab_Cisco/assets/145281367/9eeba84a-a7ad-4e96-a582-baad6627798a">



## Retos

Nos enfrentamos a dificultades debido a que estábamos tratando las VLANs como si fueran normales, lo que provocó que el protocolo trunking del router no funcionara correctamente.
Lo solucionamos configurando correctamente las VLANs en los switches y el router, utilizando el protocolo adecuado de trunking, como IEEE 802.1Q. Esto implica configurar los puertos en los switches que conectan con el router como puertos de trunking, asegurándonos de que el router esté configurado para admitir y etiquetar correctamente el tráfico VLAN. Una vez realizada esta configuración, el protocolo trunking permitirá que el tráfico de VLAN fluya correctamente entre los switches y el router, asegurando una comunicación eficiente entre las diferentes VLANs de la red. (2)

## Conclusiones, recomendaciones y referencias
En el desarrollo de este laboratorio, pudimos evidenciar como es el procedimiento para crear una red local junto con redes virtuales con el objetivo de ahorrar dispositivos fisicos en la topología y montaje de la red. Además de esto tuvimos en cuenta el cableado estructurado que proximante nos facilitará la conexión entre diferentes racks. Teniendo en cuenta lo anterior, dentro de la construcción de la red pudimos evidenciar el protocolo spanning-tree, el cuál ya se encuentra configurado por defecto. Finalmente, para para poder verificar el funcionamiento de la red local, utilizamos los comandos mencionados anteriormente.

Recomendamos no cometer los mismos errores que nosotros y aprender de nuestros errores asi como nosotros lo hicimos.

[1] Configuración de los parámetros de interfaz de puerto a VLAN en un switch a través de la CLI. (2024, 1 enero). Cisco. https://www.cisco.com/c/es_mx/support/docs/smb/switches/cisco-small-business-300-series-managed-switches/smb5653-configure-port-to-vlan-interface-settings-on-a-switch-throug.html Lectures. (2024). 

[2] Lecture#4 - Part 1  And Lecture#3-Part-3. https://unisabanaedu.sharepoint.com/sites/Section_37800134574637/_layouts/15/Doc.aspx?sourcedoc={0faf82df-0dbd-4459-a87b-883f81fb9734}&action=view&wd=target%28_Content%20Library%2FUsing%20the%20Content%20Library.one%7C79744ef6-70d6-4810-a9af-2873af1b90f9%2FLecture3-Part-3%7Cc1b0d15d-3207-934c-ad12-78a32fabf640%2F%29

