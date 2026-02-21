# 📚 Marco Teórico

Para poder solucionar este problema, se deben entender varios conceptos vistos en clase como son los siguientes:

---

## ¿Qué es una red informática?

Según Lenovo [1], una red informática es un sistema de dispositivos conectados que pueden comunicarse entre sí y compartir recursos. Permite que las computadoras colaboren, transfieran datos y accedan a información compartida (como archivos, correos electrónicos e impresoras) de un dispositivo a otro.

Las redes informáticas están formadas por dos o más ordenadores conectados entre sí mediante cables o señales inalámbricas. Estas conexiones permiten la transmisión de datos entre todas las computadoras de la red, lo que posibilita una comunicación eficiente y el intercambio de recursos.

Existen varios tipos de redes informáticas: redes de área local (LAN), que conectan computadoras dentro de un área geográfica pequeña; redes de área amplia (WAN), que conectan computadoras a través de distancias mayores; redes domésticas, que conectan dos o más dispositivos dentro de una misma vivienda; y redes inalámbricas, que utilizan frecuencias de radio en lugar de cables para conectar dispositivos.

La principal diferencia entre redes cableadas e inalámbricas es que las redes cableadas requieren cables físicos como Ethernet, mientras que las inalámbricas no. Además, las conexiones por cable suelen ser más rápidas y confiables, aunque pueden estar limitadas en cobertura debido al cableado.

Entre los protocolos más utilizados en redes se encuentran TCP/IP, IPv4/IPv6, Ethernet, Wi-Fi y HTTP. Cada protocolo cumple una función específica dentro del proceso de comunicación.

Un firewall es un sistema que controla el tráfico de red entrante y saliente, creando una barrera entre redes confiables y no confiables, como Internet y una red local. Su propósito es evitar accesos ilegítimos o maliciosos y limitar posibles daños causados por amenazas externas.

---

## Elementos de una red

Según Cisco [2], los switches, routers y access points inalámbricos son elementos esenciales en una red. A través de ellos, los dispositivos pueden comunicarse entre sí y con otras redes como Internet.

### DHCP

DHCP significa Protocolo de Configuración Dinámica de Host. Permite asignar automáticamente direcciones IP a los dispositivos conectados a una red mediante un servidor que entrega direcciones desde un grupo disponible. Cuando una dirección deja de utilizarse, vuelve al grupo, evitando conflictos.

El proceso de asignación se conoce como DORA: descubrimiento, oferta, solicitud y reconocimiento.

### Switch

Un switch actúa como controlador dentro de una red local. Conecta computadoras, impresoras y servidores, permitiendo la comunicación interna y el uso compartido de recursos.

Dirige los datos únicamente al dispositivo destino, reduciendo la congestión y mejorando la eficiencia. Existen switches administrados, que permiten configuración y monitoreo, y switches administrados en la nube, que simplifican la gestión remota.

### Router

Un router conecta varias redes y permite el acceso a Internet. Analiza los datos, determina la mejor ruta y los envía hacia su destino.

Además de distribuir el tráfico, puede incluir funciones como firewall, red privada virtual (VPN) y priorización de dispositivos.

### Access Point

Un access point permite la conexión inalámbrica a la red. Amplía la cobertura Wi-Fi y facilita la conexión de múltiples dispositivos.

También puede proporcionar información sobre dispositivos conectados y mejorar la seguridad.

---

## Redes inalámbricas

Para implementar una red inalámbrica existen tres tipos principales:

1. Implementación centralizada: utilizada en campus donde los controladores se encuentran en una ubicación central.
2. Implementación convergente: integra conexiones cableadas e inalámbricas en un mismo dispositivo.
3. Implementación basada en la nube: administra dispositivos desde plataformas remotas.

---

## ¿Qué es la topología de red?

Según IBM [3], la topología de red se refiere a la disposición física y lógica de nodos y conexiones en una red de computadoras, determinando cómo fluyen los datos.

La topología influye en el rendimiento, la seguridad y la escalabilidad. Las redes constan de nodos y enlaces interconectados.

### Componentes

**Nodos:** dispositivos que envían, reciben o reenvían datos, como computadoras, routers y switches.

**Enlaces:** medios de transmisión que pueden ser cableados (coaxial, par trenzado, fibra óptica) o inalámbricos.

### Topología física y lógica

La topología física describe cómo están conectados físicamente los dispositivos.

La topología lógica describe cómo circulan los datos, independientemente de la conexión física.

---

## Tipos de topología

**Punto a punto:** conexión directa entre dos dispositivos.

**Bus:** todos los nodos comparten un cable central. Si falla el cable principal, la red deja de funcionar.

**Anillo:** los nodos se conectan en forma circular. En un anillo simple, el fallo de un nodo puede afectar a toda la red. En anillos dobles se mejora la redundancia.

**Estrella:** todos los nodos se conectan a un dispositivo central. Si falla un nodo, los demás continúan funcionando; si falla el centro, la red se detiene.

**Árbol:** estructura jerárquica que combina características de estrella y bus.

**Malla:** cada nodo se conecta con varios otros nodos. Puede ser completa o parcial. Ofrece alta redundancia y tolerancia a fallos, aunque implica mayor costo y complejidad.

**Híbrida:** combinación de varias topologías según las necesidades.

---

## Características de una arquitectura de red

Según Redes y Telecom [4], la configuración de una red informática requiere componentes como router, conmutador, puntos de acceso inalámbrico, cables de red, firewall, servidores y sistemas de energía.

La arquitectura organiza la infraestructura física y lógica antes de su instalación mediante planos y diagramas que incluyen conexiones físicas, ubicación de dispositivos, direccionamiento IP y procesos de seguridad.

### Modelos de arquitectura

- Topológicos: basados en el área geográfica (LAN, MAN, WAN).
- Basados en flujo de datos: punto a punto o cliente-servidor.
- Funcionales: orientados a seguridad y servicios.
- Combinados: integración de varios modelos.

---

## Servicios básicos de red

Según Mossé Cyber Security Institute, los servicios básicos incluyen ARP, DNS, DHCP, HTTP y FTP.

### ARP

El Protocolo de Resolución de Direcciones (ARP) es un protocolo de capa 2 que asocia direcciones IP con direcciones MAC dentro de una LAN.

Si un host no conoce la dirección MAC correspondiente, envía una solicitud ARP en difusión. El dispositivo correspondiente responde con su dirección MAC. Las direcciones MAC pueden cambiar en cada salto, pero la dirección IP de destino permanece igual.

### DNS

El Sistema de Nombres de Dominio traduce nombres de dominio en direcciones IP. Funciona de forma jerárquica mediante servidores raíz, servidores autoritativos y servidores locales.

Utiliza UDP para consultas rápidas y TCP cuando se requiere mayor confiabilidad, como en transferencias de zona.

### DHCP

DHCP asigna dinámicamente direcciones IP a los dispositivos. Utiliza el proceso DORA y emplea UDP como protocolo de transporte.

Permite arrendamientos temporales de direcciones y reduce conflictos en la red.

### HTTP y HTTPS

HTTP permite la comunicación entre navegadores y servidores web. No está cifrado y puede ser vulnerable.

HTTPS añade cifrado mediante SSL/TLS, proporcionando autenticación y protección de datos.

HTTP utiliza TCP debido a la necesidad de transmisión confiable.

### FTP y FTPS

FTP permite transferir archivos a través de una red utilizando TCP. Utiliza dos canales: uno de comandos y otro de datos.

No es seguro por defecto, ya que transmite credenciales en texto plano. FTPS añade cifrado mediante SSL/TLS.

---

## Protocolos de red

Según GeekforGeeks [5], Internet utiliza múltiples protocolos:

### TCP/IP

Define cómo se transmiten los datos mediante conmutación de paquetes.

- IP identifica dispositivos mediante direcciones únicas.
- TCP divide los datos en segmentos y garantiza entrega confiable.
- Es orientado a conexión.

### SMTP

Protocolo para envío de correos electrónicos.

### PPP

Protocolo de enlace de datos utilizado para conexiones punto a punto.

### SFTP

Protocolo seguro de transferencia de archivos que opera sobre SSH.

### TELNET

Protocolo de acceso remoto sin cifrado, actualmente reemplazado en gran medida por SSH.

### POP3 e IMAP

Protocolos para recepción de correos electrónicos. POP3 descarga mensajes al dispositivo local, mientras IMAP mantiene los mensajes en el servidor y permite acceso desde múltiples dispositivos.

### IPv4

Utiliza direcciones de 32 bits y ha sido la base del direccionamiento tradicional en Internet.

### ICMP

Protocolo de capa de red que envía mensajes de error y permite pruebas de conectividad como ping.

### UDP

Protocolo de transporte sin conexión, más rápido que TCP, pero sin garantía de entrega.

---

## Modelo OSI [6]

El modelo Open Systems Interconnection (OSI) es un modelo conceptual desarrollado por la Organización Internacional para la Estandarización. Permite que distintos sistemas se comuniquen utilizando protocolos estándar.

Divide la comunicación en siete capas:

1. Capa física  
2. Capa de enlace de datos  
3. Capa de red  
4. Capa de transporte  
5. Capa de sesión  
6. Capa de presentación  
7. Capa de aplicación  

Cada capa cumple una función específica y se comunica con las capas adyacentes.

El modelo OSI sigue siendo una herramienta fundamental para comprender y diagnosticar problemas de red, incluso cuando Internet moderno utiliza principalmente el modelo TCP/IP.

### Funcionamiento

Los datos descienden por las siete capas en el dispositivo emisor, agregando información de control en cada nivel.

En el dispositivo receptor, los datos ascienden por las capas en orden inverso hasta llegar a la aplicación, donde el usuario puede visualizar la información.

Este proceso permite la interoperabilidad entre sistemas diferentes bajo estándares comunes.