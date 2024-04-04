# Simulación red LAN

## Tabla de Contenidos
- 1. Introducción
     - Enfoque
     - Objetivos
- 2. Herramientas 
- 3. Metodología
     - a. Selección de Topologías
     - b. Conexión de Dispositivos 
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
### Topología
![image](https://github.com/Juanherndia/Lab_Cisco/assets/140460669/cfe27b4f-e9d9-480b-90ab-4f9ad71dbe7c)

## Metodología
Primero se realizó el cableado estructurado, interconectando los patch pannels entre si mediante los punchdowns de cada patch pannel de interconexión. Luego conectamos el Switch 1 al patch Pannel A para realizar la conexión de los computadores de la sala. A continuación continuamos con la configuración de las IP de cada uno de los PC, se le asignó una IPV4 a cada uno de los PC de manera estática. Teniendo esto se configuraron tanto el switch como el router haciendo uso de un cable de consola que se encontraba conectado a uno de los PC. El objetivo principal de la confuguración del start up de cada uno de estos dos dispositivos era colocar un nombre, una contraseña de acceso, un mensaje de inicio y el numero de personas que pueden usar la red. Individualmente, para el switch se habilitaron y dividieron unicamente los puertos que se usaron para cada VLAN. Posteriormente se crearon las siguientes VLAN en cada uno de los switches;
1. VLAN 99: Enlaces troncales, Nativa y los puertos Fa0/1-5.
2. VLAN 30: Tecnología, PC 1-4, Id: 172.19.30.0 y los puertos Fa0/6-9.
3. VLAN 15: Marketing, PC 2-5, Id: 172.19.15.0 y los puertos Fa0/10-12.
4. VLAN 10: Tesorería, PC 3-6, Id: 172.19.10.0 y los puertos Fa0/13-24.

Para verificar que las VLANS hayan sido creadas correctamente, se utiliza el comando "show vlan brief" en el CLI del switch, el cual despliega la información acerca de las VLANS.

En segundo lugar, para el router se configuro su default gateway, 







## Retos



## Referencias de apoyo


Metodología
(1) Síntesis de la metodología seguida para el montaje, configuración y verificación del funcionamiento de la topología en Cisco Packet Tracer
(2) Resultados de configuración y verificación de funcionamiento de la topología; 
(3) Respuestas a las preguntas formuladas en la sección de procedimiento; 
(4) Retos presentados durante el desarrollo de la práctica; 
(5) Conclusiones, recomendaciones y referencias. 
