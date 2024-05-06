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
Se llevó a cabo un proceso estructurado que comenzó con la instalación del cableado, asegurando la conectividad entre los patch panels mediante punchdowns. Luego, se estableció la conexión del Switch 1 al patch panel A para habilitar la red de los equipos de la sala. Posteriormente, se asignaron direcciones IPv4 estáticas a cada computadora para garantizar la comunicación dentro de la red. En paralelo, se configuraron las VLAN nativas en los tres switches, y en el Switch 1 se implementaron las VLAN 30, 15 y 10. Seguidamente, se configuró el Router 1 para crear subredes específicas, empleando el protocolo de trunking para asociarlas con las VLAN nativas de los switches. Se completó el proceso con la configuración inicial de los switches y el router, que incluyó la asignación de nombres, contraseñas de acceso, mensajes de inicio y la especificación del número de usuarios permitidos en la red.

El acceso a la configuración de los dispositivos se facilitó mediante un cable de consola conectado a una de las computadoras. Esta metodología permitió una gestión centralizada y eficiente de la red, garantizando que todos los dispositivos estuvieran correctamente configurados y operativos. En el switch, se habilitaron y asignaron puertos exclusivamente para cada VLAN, asegurando así un entorno de red ordenado y seguro.  Individualmente, para el switch se habilitaron y dividieron unicamente los puertos que se usaron para cada VLAN. Posteriormente se crearon las siguientes VLAN en cada uno de los switches;
1. VLAN 99: Enlaces troncales, Nativa y los puertos Fa0/1-5.
2. VLAN 30: Tecnología, PC 1-4, Id: 172.19.30.0 y los puertos Fa0/6-9.
3. VLAN 15: Marketing, PC 2-5, Id: 172.19.15.0 y los puertos Fa0/10-12.
4. VLAN 10: Tesorería, PC 3-6, Id: 172.19.10.0 y los puertos Fa0/13-24.

Para verificar que las VLANS hayan sido creadas correctamente, se utiliza el comando "show vlan brief" en el CLI del switch, el cual despliega la información acerca de las VLANS.
En segundo lugar, para el router se configuro su default gateway. [2]
Con esto se resuelve la pregunta de:  ¿Los PCs tienen conectividad con su puerta de enlace?, ya que segun lo evidenciado si, es el router, ya  que están conectados al switch, por ende tienen puertos fastethernet para conectarse a otros dispositivos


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

