# Simulación red LAN

## Tabla de Contenidos
- 1. Introducción
     - Enfoque
     - Objetivos
- 2. Herramientas 
- 3. Metodología
     - a. Selección de Topologías
     - b. Conexión de Dispositivos
     - c. Protocolo STP 
- 4. Retos
- 5. Referencias de apoyo

## Introducción
Se plantea abordar la configuración de una topología de red empresarial utilizando el software de simulación Cisco Packet Tracer. El objetivo principal es recrear y configurar una red lógica basada en la topología física que se proporciono, para ello se se recrea y configura una red empresarial en Cisco Packet Tracer, siguiendo pasos específicos. Se monta la topología lógica con switches y routers de Cisco, se asignan direcciones IP a interfaces, se verifican las asignaciones en los equipos cliente y se crean/configuran VLANs.

### Objetivos:
* Recordar los conceptos relacionados con redes de área local (LAN).
* Construir una LAN en la sala de redes emulado en CISCO Packet Tracer.
* Realizar tareas de configuración básica de dispositivos de red switch LAN y router CISCO.
* Configurar VLAN y el protocolo Spanning Tree (STP, 802.1D) en switches CISCO.
* Simular y analizar el tráfico generado dentro de la LAN al diagnosticar la conectividad entre PCs y estos con su puerta de enlace (gateway).

## Herramientas:
Se utilizó el software Cisco Packet Tracer para diseñar y simular conexiones alámbricas e inalámbricas.


## Metodología

a.
### Topología
![image](https://github.com/Juanherndia/Lab_Cisco/assets/140460669/cfe27b4f-e9d9-480b-90ab-4f9ad71dbe7c)

b.
Se llevó a cabo un proceso estructurado que comenzó con la instalación del cableado, asegurando la conectividad entre los patch panels mediante punchdowns. Luego, se estableció la conexión del Switch 1 al patch panel A para habilitar la red de los equipos de la sala. Posteriormente, se asignaron direcciones IPv4 estáticas a cada computadora para garantizar la comunicación dentro de la red. En paralelo, se configuraron las VLAN nativas en los tres switches, y en el Switch 1 se implementaron las VLAN 30, 15 y 10. Seguidamente, se configuró el Router 1 para crear subredes específicas, empleando el protocolo de trunking para asociarlas con las VLAN nativas de los switches. Se completó el proceso con la configuración inicial de los switches y el router, que incluyó la asignación de nombres, contraseñas de acceso, mensajes de inicio y la especificación del número de usuarios permitidos en la red.

El acceso a la configuración de los dispositivos se facilitó mediante un cable de consola conectado a una de las computadoras. Esta metodología permitió una gestión centralizada y eficiente de la red, garantizando que todos los dispositivos estuvieran correctamente configurados y operativos. En el switch, se habilitaron y asignaron puertos exclusivamente para cada VLAN, asegurando así un entorno de red ordenado y seguro.  Individualmente, para el switch se habilitaron y dividieron unicamente los puertos que se usaron para cada VLAN. Posteriormente se crearon las siguientes VLAN en cada uno de los switches;
1. VLAN 99: Enlaces troncales, Nativa y los puertos Fa0/1-5.
2. VLAN 30: Tecnología, PC 1-4, Id: 172.19.30.0 y los puertos Fa0/6-9.
3. VLAN 15: Marketing, PC 2-5, Id: 172.19.15.0 y los puertos Fa0/10-12.
4. VLAN 10: Tesorería, PC 3-6, Id: 172.19.10.0 y los puertos Fa0/13-24.

Para verificar que las VLANS hayan sido creadas correctamente, se utiliza el comando "show vlan brief" en el CLI del switch, el cual despliega la información acerca de las VLANS.
En segundo lugar, para el router se configuro su default gateway.
Con esto se resuelve la pregunta de ¿Los PCs tienen conectividad con su puerta de enlace?, ya que segun lo evidenciado si, es el router, ya  que están conectados al switch, por ende tienen puertos fastethernet para conectarse a otros dispositivos


c.

Para verificar que el protocolo STP estuviese configurado se suele usar el comando " show spanning-tree", mas sin embargo para este caso no se utilizo el comando "show spanning-tree", aunque configuré el protocolo en el router. No fue necesario para esta situación específica, dado que los switches ya lo tienen implementado. En cambio, nos centramos en configurar el trunking. Esta decisión se debe a que el diseño de la red no presenta bucles, y además, no hay interconexión directa de computadoras entre sí.








## Retos

Nos enfrentamos a dificultades debido a que estábamos tratando las VLANs como si fueran normales, lo que provocó que el protocolo trunking del router no funcionara correctamente.
Lo solucionamos configurando correctamente las VLANs en los switches y el router, utilizando el protocolo adecuado de trunking, como IEEE 802.1Q. Esto implica configurar los puertos en los switches que conectan con el router como puertos de trunking, asegurándonos de que el router esté configurado para admitir y etiquetar correctamente el tráfico VLAN. Una vez realizada esta configuración, el protocolo trunking permitirá que el tráfico de VLAN fluya correctamente entre los switches y el router, asegurando una comunicación eficiente entre las diferentes VLANs de la red.

## Referencias de apoyo


Metodología
(1) Síntesis de la metodología seguida para el montaje, configuración y verificación del funcionamiento de la topología en Cisco Packet Tracer
(2) Resultados de configuración y verificación de funcionamiento de la topología; 
(3) Respuestas a las preguntas formuladas en la sección de procedimiento; 
(4) Retos presentados durante el desarrollo de la práctica; 
(5) Conclusiones, recomendaciones y referencias. 
