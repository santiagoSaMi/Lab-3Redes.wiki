![](https://github.com/santiagoSaMi/Lab-2Redes/blob/main/images/logo_sabana.png)
## Lab#3 - Subneteo, Configuración y simulación de LAN
### Integrantes:
* Santiago Sabogal Millan (0000288117)
* Nicolas Almonacid Muñoz (0000293190)
* Tomás Londoño Gutierrez (0000291511)

## Índice
1. Introducción
2. Metodología
3. Aspectos teóricos
4. Resultados y análisis
5. Conclusiones
6. Retos y recomendaciones
7. Referencias

## 1. Introducción
En este laboratorio, se abordará el subneteo, configuración y simulación de una red LAN basada en IPv4 utilizando Cisco Packet Tracer. Se realizarán diversas tareas que incluyen la configuración del servicio de gestión dinámica de direcciones IP basado en DHCP, la configuración del servicio de espacio de nombres de dominio basado en DNS y simular y analizar el flujo de datos de los diferentes servicios a través de la red.

## 2. Metodología
Para llevar a cabo este laboratorio, se realizaron los siguientes pasos:
1. Configurar e implementar la topología de red mostrada en la Figura 1 partiendo del cableado estructurado anteriormente trabajado.
2. Configuración básica de switches y router.
3. Asignación de direcciones IP a interfaces de red.
4. Creación y configuración de VLANs.
5. Construir y configurar redes de área Campus, basadas en tecnologías LAN y WLAN, interconexión WAN e IPv4 en la sala de redes emulada en Packet Tracer.
6. Configurar el servicio de gestión dinámica de direcciones IP basado en DHCP.
7. Simular y analizar el flujo de datos de los diferentes servicios a través de la red en Packet Tracer.

## 3. Aspectos teóricos
Los siguientes conceptos son claves para la realización de este laboratorio. Comprender estos conceptos es fundamental para la configuración y el mantenimiento efectivos de redes de área local.

**Internet Protocol (IP):** El protocolo de Internet es una serie de reglas y limitaciones para la comunicación a través de Internet o en una red local. Gracias al protocolo, podemos tener enrutamiento de red interconectado con reenvío de paquetes. Existen distintos protocolos de Internet; no obstante, el más común y popular por el momento es IPv4. [4]

**Internet Protocol version 4 (IPv4):** Es un protocolo de Internet muy popular para la comunicación a través de Internet basado en direcciones. Una dirección IPv4 es una cadena de 32 bits que identifica un dispositivo en una red, siendo formado por 4 octetos en total. El IPv4 identificará la red y el host individual en la red, convirtiéndolo, a diferencia del protocolo TCP, en un protocolo sin conexión. [4]

**Dynamic Host Configuration Protocol (DHCP):** El protocolo de configuración dinámica es un protocolo de administración de red usado en redes TCP/IP. Un servidor designado llamado servidor DHCP asigna de manera automática las direcciones IP y otras configuraciones de red como la máscara de subred, la puerta de enlace predeterminada y servidor DNS a los dispositivos conectados para su correcto funcionamiento. DHCP brinda a los hosts los datos para una configuración TCP/IP adecuada. [3]

**Domain Name System (DNS):** El sistema de nombres de dominio es un sistema jerárquico de dominios/hostnames y direcciones IP. Tiene la función de encontrar la IP de un dominio, el cual consultamos a través de su nombre. En otras palabras, el DNS traduce el nombre de un dominio web a su equivalente en IP. Además, puede ser usado para identificar diferentes dispositivos conectados a una red. [5]

## 4. Resultados y Análisis
A continuación, se presentan los resultados obtenidos y los análisis realizados durante el laboratorio:
![](https://github.com/santiagoSaMi/Lab-3Redes/blob/main/images/topologia-logica.jpeg)

_Figura 1: Parte lógica_

**Desarrollo del Esquema de Direccionamiento IPv4**
El esquema de direccionamiento IPv4 se desarrolló siguiendo las pautas proporcionadas en el enunciado del laboratorio. Se asignaron rangos de direcciones IP para cada VLAN en la red "Campus", así como para los enlaces WAN y la LAN de servidores. La tabla de direccionamiento se completó teniendo en cuenta la estructura especificada, asignando direcciones IP a cada dispositivo de la topología.

La validación de este esquema se llevó a cabo mediante la configuración de las direcciones IP en los dispositivos correspondientes y la verificación de la conectividad entre ellos. Se utilizó la herramienta de ping en Packet Tracer para asegurarse de que los dispositivos pudieran comunicarse correctamente dentro de sus respectivas VLANs y entre VLANs.

![](https://github.com/santiagoSaMi/Lab-3Redes/blob/main/images/dcph.jpeg)

_Figura 2: DHCP_

![](https://github.com/santiagoSaMi/Lab-3Redes/blob/main/images/tabla.png)

_Figura 3: Tabla de la configuración de cada dispositivo dada por DHCP_

**Evaluación del Flujo de Datos**
Se evaluó el flujo bidireccional de datos para acceder a la página web alojada en el servidor Web desde los nodos terminales de las diferentes VLANs. Se verificó la conectividad entre PCs y dispositivos móviles de diferentes VLANs, así como la conectividad de los PCs al Gateway.

Para validar el acceso a la página web personalizada alojada en el servidor Web, se utilizó un navegador web en cada dispositivo final. Se verificó que los dispositivos pudieran acceder a la página utilizando el nombre de dominio gestionado por el servidor DNS, siguiendo el formato especificado en el enunciado del laboratorio.

También se probó la conectividad entre dispositivos de diferentes VLANs y entre PCs y el Gateway utilizando la herramienta de ping en Packet Tracer. Se verificó que los dispositivos pudieran comunicarse entre sí dentro de la misma VLAN y que los PCs pudieran alcanzar el Gateway para acceder a redes externas.

![](https://github.com/santiagoSaMi/Lab-3Redes/blob/main/images/vlans.jpeg)

_Figura 4: VLANs_

![](https://github.com/santiagoSaMi/Lab-3Redes/blob/main/images/wlans.jpeg)

_Figura 5: WLANs para dispositivos inalámbricos_

**Acceso a la Página Web Alojada en el Servidor Web**
Se verificó que todos los dispositivos finales de las diferentes VLANs pudieran acceder correctamente a la página web alojada en el servidor Web. Utilizando un navegador web en cada dispositivo, se introdujo el nombre de dominio en el formato especificado en el enunciado del laboratorio (por ejemplo, jmalk.net). Se observó que todos los dispositivos pudieran cargar la página web sin problemas, lo que indicaba que el servicio DNS estaba funcionando correctamente y que la comunicación entre dispositivos de diferentes VLANs estaba permitida.

**Conectividad entre Dispositivos de Diferentes VLANs**
Se realizaron pruebas de conectividad entre dispositivos de diferentes VLANs para asegurarse de que las políticas de enrutamiento y las configuraciones VLAN estuvieran correctamente implementadas. Se utilizó la herramienta de ping en Packet Tracer para enviar paquetes ICMP entre dispositivos de diferentes VLANs. Se observó que los paquetes pudieran alcanzar su destino sin problemas, lo que indicaba que la comunicación entre VLANs estaba permitida y que los routers estaban correctamente configurados para el enrutamiento entre VLANs.

![](https://github.com/santiagoSaMi/Lab-3Redes/blob/main/images/router.jpeg)

_Figura 6: Encapsulamiento_

**Conectividad de los PCs al Gateway**
Se verificó que los PCs pudieran alcanzar el Gateway para acceder a redes externas, como Internet. Se utilizó la herramienta de ping en Packet Tracer para enviar paquetes ICMP desde los PCs al Gateway. Se observó que los paquetes pudieran llegar al Gateway y que se recibieran respuestas, lo que indicaba que la conexión entre los PCs y el Gateway estaba establecida correctamente y que los routers estaban configurados adecuadamente para permitir el acceso a redes externas.

## 5. Conclusiones
Durante el desarrollo de este laboratorio de subneteo, configuración y simulación de LAN con Cisco Packet Tracer, se han alcanzado varios objetivos clave relacionados con la comprensión y aplicación de conceptos fundamentales, no solo de redes LAN, sino de protocolos DHCP y DNS. En resumen, este laboratorio proporcionó una valiosa experiencia práctica en la configuración y administración de redes de área local incluyendo la configuración de servidores y aplicándolo todo en un contexto laboral con dispositivos Cisco. Se fortalecieron habilidades técnicas, se mejoró la comprensión de conceptos clave y se subrayó la importancia de la documentación precisa y exhaustiva en entornos de red.

## 6. Retos y Recomendaciones
Durante el proceso tuvimos problemas con la implementación de páginas web dentro de la aplicación Cisco Packet Tracer, debido a que, a pesar de que nosotros tenemos todo el conocimiento para la creación de páginas web con HTML, este era un entorno de trabajo completamente distinto. Sin embargo, el programa contaba con páginas web por defecto que usa como ejemplos, por lo que pudimos implementar la nuestra en base a como estaba en el ejemplo.

## 7. Referencias
[1] Cisco Packet Tracer, versión 8.2.1, Cisco Systems, San Jose, CA, 2019.

[2] "Redes y comunicación de datos", class notes for 4635, Departamento de ingeniería, Universidad de la Sabana, 2024.

​​[3]	M. Pramatarov, “What is DHCP? How does the DHCP server work?”, CloudDNS. Consultado: el 2 de mayo de 2024. [En línea]. Disponible en: https://www.cloudns.net/blog/dhcp-server/ 

​[4]	M. Pramatarov, “What is IPv4? Everything you need to know ”, CloudDNS. Consultado: el 2 de mayo de 2024. [En línea]. Disponible en: https://www.cloudns.net/blog/what-is-ipv4-everything-you-need-to-know/#IPv4_meaning 

​[5]	M. Pramatarov, “What is DNS? How does Domain Name System work?”, CloudDNS. Consultado: el 2 de mayo de 2024. [En línea]. Disponible en: https://www.cloudns.net/blog/what-is-dns/