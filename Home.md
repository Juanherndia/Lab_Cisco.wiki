# Subneteo, Configuración y simulación de LAN

## Tabla de Contenidos
- 1. Introducción
     - Roles
     - Enfoque
     - Objetivos
     - Comparacion
- 2. Herramientas 
- 3. Metodología
     - a. Selección de Topologías
     - b. Conexión de Dispositivos
     - c. Configuración y verificación del funcionamiento de la topología 
- 4. Resultado y Analisis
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

## Comparacion

* Los diseños de coneccion LAN

Cabe aclaraar que ambos diseños de conección LAN presentan características y consideraciones únicas que se evaluan en función de los requisitos específicos y las limitaciones del entorno que se trabaje o maneje. El diseño de conexión LAN tradicional, como se observa en el primer caso, utiliza un enfoque de red plana donde todos los dispositivos están conectados a través de un solo dominio de difusión. Este diseño es relativamente simple de implementar y administrar, pero puede resultar en congestión de la red y una seguridad reducida debido a la falta de segmentación. Por otro lado, el diseño de conexión LAN jerárquica, representado en el segundo caso, emplea una estructura en capas con switches de acceso, distribución y núcleo. Este enfoque segmenta la red en dominios de difusión más pequeños, lo que mejora el rendimiento, la escalabilidad y la seguridad al limitar el alcance de las transmisiones de difusión y proporcionar puntos de control de acceso más granulares. Sin embargo, este diseño puede ser más complejo de configurar y mantener, y puede requerir una inversión inicial más alta en hardware. En última instancia, la elección entre estos diseños dependerá de factores como el tamaño y la complejidad de la red, los requisitos de rendimiento y seguridad, así como los recursos disponibles para la implementación y gestión.

## Herramientas:
Se utilizó el software Cisco Packet Tracer para diseñar y simular conexiones alámbricas e inalámbricas.


## Metodología

a.
### Topología
![Captura de pantalla 2024-05-04 140132](https://github.com/Juanherndia/Lab_Cisco/assets/145281367/2a366623-1370-4154-9b3a-7c0ed8b872e1)

La topología de red incluye varias VLANs con diferentes requisitos de direcciones IP, una WAN utilizando un enlace serial punto a punto y una LAN dedicada para servidores. La red "Campus" utiliza la dirección base 129.11+X.0.0/16. Las VLANs 35, 20 y 50 están diseñadas para admitir hasta 1024 clientes cada una, mientras que las VLANs 99 y 55 pueden soportar hasta 254 clientes cada una. La WAN se establece con un enlace serial punto a punto utilizando la dirección base 11.131.2+X.0/24. Por otro lado, la LAN de servidores se configura con la dirección base 209.174.51+X.0/24, con una capacidad para 30 clientes. La ONE se estructura en torno a tres componentes principales: la red "Campus", la WAN (Wide Area Network) y la LAN de Servidores. 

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


## Resultado y Analisis

Describael  proceso  de  desarrollo  del  esquema  de  direccionamiento  IPv4  propuesto  por  su  equipo  y diligencie la tabla direccionamiento de la topología de red:

El proceso de desarrollo del esquema de direccionamiento IPv4 implicó varios pasos para garantizar una asignación eficiente de direcciones IP en la topología de red. Aquí hay una descripción general de cómo se llevó a cabo:

*Análisis de requisitos:** El equipo comenzó identificando las necesidades de la red, como la cantidad de dispositivos, las diferentes ubicaciones y las posibles expansiones futuras. Esto ayudó a determinar cuántas subredes serían necesarias y cómo se asignarían las direcciones IP.

*Segmentación de la red:** Basándose en los requisitos identificados, se decidió dividir la red en subredes más pequeñas para mejorar la eficiencia y la seguridad. Esto implicó agrupar dispositivos similares en la misma subred, como profesores, estudiantes, servicio técnico, etc.

*Selección de rangos de direcciones IP:** Se seleccionaron rangos de direcciones IP apropiados para cada subred, teniendo en cuenta el tamaño estimado de cada una y los posibles crecimientos futuros. Se aseguró de no superponerse con direcciones IP ya asignadas en otras subredes.

*Asignación de direcciones IP estáticas y dinámicas:** Se decidió qué dispositivos requerirían direcciones IP estáticas y cuáles podrían obtenerlas dinámicamente a través de DHCP. Se reservaron rangos específicos de direcciones IP para servidores y otros dispositivos críticos que necesitaban direcciones estáticas.

*Configuración de las tablas de enrutamiento:** Se configuraron las tablas de enrutamiento en los routers para asegurar que el tráfico se dirigiera correctamente entre las subredes, tanto localmente como hacia y desde la WAN.

*Pruebas y ajustes:** Una vez que se implementó el esquema de direccionamiento, se llevaron a cabo pruebas exhaustivas para garantizar que todas las conexiones fueran exitosas y que no hubiera conflictos de direcciones IP. Se realizaron ajustes según fuera necesario.

La tabla de direccionamiento de la topología de red se completaría con la siguiente información:
-----------------------------------------------------------------------------------------------

| Dispositivo       | Interfaz | Dirección IP    | Máscara de subred | Gateway predeterminada |
|-------------------|----------|-----------------|-------------------|------------------------|
| Router 1          | Gig0/0   | 129.14.0.1      | 255.255.0.0       | -                      |
| Router 1          | Serial0/0| 11.131.5.1      | 255.255.255.252   | -                      |
| PC0               | VLAN 55  | 129.14.55.7     | 255.255.255.0     | 129.14.0.1             |
| PC1               | VLAN 40  | 129.14.40.8     | 255.255.255.0     | 129.14.0.1             |
| PC2               | VLAN 20  | 129.14.20.9     | 255.255.255.0     | 129.14.0.1             |
| PC3               | VLAN 35  | 129.14.35.10    | 255.255.255.0     | 129.14.0.1             |
| PC4               | VLAN 55  | 129.14.55.11    | 255.255.255.0     | 129.14.0.1             |
| PC5               | VLAN 40  | 129.14.40.12    | 255.255.255.0     | 129.14.0.1             |
| PC6               | VLAN 20  | 129.14.20.13    | 255.255.255.0     | 129.14.0.1             |
| PC7               | VLAN 35  | 129.14.35.14    | 255.255.255.0     | 129.14.0.1             |
| PC8               | VLAN 55  | 129.14.55.15    | 255.255.255.0     | 129.14.0.1             |
| PC9               | VLAN 40  | 129.14.40.16    | 255.255.255.0     | 129.14.0.1             |
| PC10              | VLAN 20  | 129.14.20.17    | 255.255.255.0     | 129.14.0.1             |
| PC11              | VLAN 35  | 129.14.35.18    | 255.255.255.0     | 129.14.0.1             |
| Smartphone        | VLAN 20  | 129.14.35.19    | 255.255.255.0     | 129.14.0.1             |
| Tablet Estudiante | VLAN 20  | 129.14.35.20    | 255.255.255.0     | 129.14.0.1             |
| Laptop Profesor   | VLAN 40  | 129.14.35.21    | 255.255.255.0     | 129.14.0.1             |
| Laptop Estudiante | VLAN 20  | 129.14.35.22    | 255.255.255.0     | 129.14.0.1             |
| Laptop Técnico    | VLAN 55  | 129.14.35.23    | 255.255.255.0     | 129.14.0.1             |
| Servidor DHCP     | VLAN 55  | 129.14.35.24    | 255.255.255.0     | 129.14.0.1             |
| SW1               | VLAN 99  | 129.14.99.2     | 255.255.255.0     | 129.14.0.1             |
| SW2               | VLAN 99  | 129.14.99.3     | 255.255.255.0     | 129.14.0.1             |
| SW3               | VLAN 99  | 129.14.99.4     | 255.255.255.0     | 129.14.0.1             |
| SW4               | VLAN 99  | 129.14.99.5     | 255.255.255.0     | 129.14.0.1             |
| Servidor DNS      | LAN      | 209.174.54.5    | 255.255.255.0     | 11.131.5.1             |
-----------------------------------------------------------------------------------------------

Verificacion del funcionamiento y coneccion con el servidor haciendo ping con este: 
![img1](https://github.com/Juanherndia/Lab_Cisco/assets/145281367/af98df48-f483-44b2-92c0-02de825d7ffd)

Verificacion de la coneccion entre un PC de VLAN distintas generando un ping
![WhatsApp Image 2024-05-05 at 10 47 20 PM](https://github.com/Juanherndia/Lab_Cisco/assets/145281367/10da4a1a-7ce8-44ba-9115-8c3d336f8c53)

Verificacion de la coneccion entre un PC de la misma VLAN generando un ping
![WhatsApp Image 2024-05-05 at 10 48 36 PM](https://github.com/Juanherndia/Lab_Cisco/assets/145281367/721776f4-4b3c-4460-9778-69f80a99f81d)

Evidencia de como ingresar al controller y de su realizacion
![WhatsApp Image 2024-05-05 at 10 57 44 PM](https://github.com/Juanherndia/Lab_Cisco/assets/145281367/935f5e08-eed8-4bec-9b23-faecf68e105f)


Evalúe el flujo bidireccional de datos generado al acceder a la página alojada en el servidor Web por los nodos terminales (PCs y dispositivos móviles) de las diferentes VLANsque conforman la topología utilizando el servicio DNS:

El flujo bidireccional de datos generado al acceder a la página alojada en el servidor web por los nodos terminales de las diferentes VLANs implica varios pasos y componentes en la topología de red.

Solicitud de DNS: Cuando un nodo terminal, como una PC o un dispositivo móvil, intenta acceder a la página web alojada en el servidor, primero debe traducir el nombre de dominio de la página en una dirección IP utilizando el servicio DNS. La solicitud de resolución de DNS se envía desde el dispositivo terminal a través de su VLAN correspondiente.

Consulta al servidor DNS: La solicitud de resolución de DNS se envía al servidor DNS, que está ubicado en la VLAN LAN y tiene una dirección IP específica (por ejemplo, 209.174.54.5). Esta consulta es bidireccional, ya que el dispositivo terminal envía la solicitud al servidor DNS, y el servidor DNS responde con la dirección IP asociada al nombre de dominio solicitado.

Respuesta del servidor DNS: El servidor DNS responde a la solicitud de resolución de DNS con la dirección IP del servidor web que aloja la página solicitada. Esta respuesta es bidireccional y se envía desde el servidor DNS de vuelta al nodo terminal que realizó la solicitud.
Acceso a la página web: Una vez que el dispositivo terminal recibe la dirección IP del servidor web, se establece una conexión entre el nodo terminal y el servidor web. Esta conexión es bidireccional, ya que implica el envío de solicitudes desde el dispositivo terminal al servidor web y la recepción de respuestas desde el servidor web de vuelta al dispositivo terminal.

Transferencia de datos: Después de establecer la conexión, se produce la transferencia de datos entre el nodo terminal y el servidor web. Esta transferencia de datos es bidireccional, ya que implica el envío de solicitudes HTTP desde el nodo terminal al servidor web y la entrega de páginas web y otros recursos desde el servidor web de vuelta al nodo terminal.

análisis utilizando capturas con el simulador en el video: https://www.youtube.com/watch?v=sEkdPNdhbxc&t=136s


## Retos

Nos enfrentamos a dificultades debido a que hubo un problema con el Access point y el controlador.
Tuvimos que verificar la conectividad entre el Access Point y el controlador, y nos aseguramos de que estuvieran en la misma VLAN y de que los puertos estuvieran correctamente configurados, despues solo realizaríamos un reinicio de ambos dispositivos para restablecer su funcionamiento.

Adicionalmente tuvimos problemas a la hora de lograr mostrar el http del servidor web ya que el cisco paquet tracer generó conflicto debido al uso de styles dentro del html.
Tuvimos que eliminar los styles y ya pudo funcionar adecuadamente




## Conclusiones, recomendaciones y referencias

En el desarrollo de este laboratorio, pudimos evidenciar como se destaca la importancia de una implementación estructurada, desde la instalación del cableado hasta la configuración detallada de dispositivos de red, para garantizar coherencia y orden. La correcta configuración de VLANs segmenta eficientemente la red, mejorando la seguridad y gestión del tráfico. Asimismo, asignar direcciones IP estáticas a servidores y dispositivos críticos asegura comunicaciones estables

Recomendamos utilizar máscaras de subred adecuadas para minimizar el desperdicio de direcciones IP y garantizar una gestión eficiente del espacio de direcciones. Para solucionar errores, veridicar bien la configuración de las VLANs y direcciones IP para detectar posibles conflictos o desperdicios de direcciones, finalmente evitar usar estilos de css en los servidores ya que puede generar errores




