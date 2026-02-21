Diseño de la Solución (Propuesta de la Topología)
1. Descripción General de la Arquitectura

Para permitir que los dispositivos del hogar de la familia Pérez accedan al servicio web disneyplus.com, se diseñó una topología de red que simula el funcionamiento real de Internet mediante Cisco Packet Tracer.

La solución propuesta integra tres segmentos principales:

Red doméstica (LAN/WLAN)

Red del proveedor de servicios de Internet (ISP)

Centro de datos remoto (Servidor Disney+)

La arquitectura implementada corresponde a una topología híbrida, compuesta por una topología estrella en la red local y una interconexión WAN hacia la red externa.

2. Segmento 1: Red Doméstica (LAN/WLAN)

La red del hogar utiliza una topología estrella, donde todos los dispositivos finales se conectan a un único punto central:

Wireless Router (HomeRouter-PT-AC)

Dispositivos conectados:

Laptops

Smartphones

Características técnicas:

Red privada: 192.168.1.0/24

Gateway predeterminado: 192.168.1.1

Asignación dinámica de IP mediante DHCP

Traducción de direcciones mediante NAT/PAT

Conectividad inalámbrica para movilidad

El router doméstico cumple funciones críticas:

Punto de acceso Wi-Fi

Servidor DHCP

Gateway de salida a Internet

Dispositivo NAT para traducir direcciones privadas a públicas

Esta configuración replica el comportamiento real de un router residencial.

3. Segmento 2: Red ISP (Simulación de Internet)

Para simular la red pública de Internet se implementaron los siguientes elementos:

Cable Modem

Cloud-PT (simulación de red pública)

Router ISP (Cisco 2911)

Se definió la red pública:

200.0.0.0/24

Configuración relevante:

Router ISP (interfaz hacia el cliente): 200.0.0.1/24

Router doméstico (WAN): 200.0.0.2/24

Gateway del router doméstico: 200.0.0.1

El Router ISP cumple la función de enrutamiento entre:

Red pública simulada

Red del centro de datos remoto

Este diseño permite representar el tránsito de datos a través de múltiples saltos, como ocurre en Internet real.

4. Segmento 3: Centro de Datos (Servidor Disney+)

El servicio remoto fue implementado mediante un servidor con funciones:

Servidor Web (HTTP)

Servidor DNS

Red del centro de datos:

139.104.96.0/24

Configuración:

Router ISP (interfaz hacia servidor): 139.104.96.1/24

Servidor Disney+: 139.104.96.2/24

Gateway del servidor: 139.104.96.1

El servidor DNS incluye un registro tipo A:

disneyplus.com → 139.104.96.2

Este diseño permite la resolución de nombres y el acceso al servicio web desde la red doméstica.

5. Flujo de Comunicación

El flujo de datos sigue el siguiente recorrido:

Dispositivo Cliente
→ Router doméstico (NAT)
→ Cable Modem
→ Cloud (Internet simulado)
→ Router ISP
→ Servidor Disney+

Se emplean los siguientes protocolos:

DHCP (asignación de IP)

ARP (resolución de direcciones MAC)

IP (direccionamiento lógico)

ICMP (pruebas de conectividad)

DNS (resolución de nombres)

TCP (establecimiento de sesión)

HTTP (transferencia de contenido web)

6. Justificación del Diseño

La topología propuesta es adecuada porque:

Replica el modelo real de conexión a servicios en la nube.

Separa claramente red privada, red pública y centro de datos.

Permite aplicar conceptos fundamentales de redes:

Segmentación

Enrutamiento

Traducción de direcciones (NAT)

Resolución de nombres (DNS)

Facilita la validación técnica mediante herramientas de diagnóstico.

El diseño es escalable y modular, permitiendo agregar más clientes o servicios sin modificar la arquitectura base.