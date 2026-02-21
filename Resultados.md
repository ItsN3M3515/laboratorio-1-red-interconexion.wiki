Resultados
1. Verificación de Conectividad de Red

Tras la implementación de la topología propuesta en Cisco Packet Tracer, se realizaron pruebas técnicas para validar la comunicación entre la red doméstica y el servidor remoto que simula el servicio disneyplus.com.

Las pruebas realizadas incluyeron:

Verificación de asignación IP mediante DHCP

Pruebas de conectividad con ICMP (Ping)

Acceso al servicio web por dirección IP

Acceso al servicio web mediante resolución de nombre (DNS)

Análisis del tráfico en modo Simulation

2. Resultados de Conectividad (ICMP)

Desde los dispositivos cliente se obtuvieron los siguientes resultados:

Ping al gateway local (192.168.1.1):
Respuesta exitosa sin pérdida de paquetes.

Ping al Router ISP (200.0.0.1):
Comunicación establecida con respuesta satisfactoria.

Ping al servidor remoto (139.104.96.2):
Comunicación exitosa con 0% de pérdida de paquetes.

Estos resultados confirman:

Correcta asignación de direcciones IP.

Funcionamiento adecuado del enrutamiento entre redes.

Correcta configuración de gateways.

Traducción de direcciones (NAT) operativa.

Conectividad extremo a extremo entre LAN y centro de datos.

3. Resultados de Resolución DNS

Se configuró el servidor para proporcionar el servicio DNS con el registro:

disneyplus.com → 139.104.96.2

Al acceder desde el navegador mediante el nombre de dominio:

http://disneyplus.com/

El sistema resolvió correctamente la dirección IP y estableció comunicación con el servidor.

Esto valida:

Funcionamiento del servicio DNS.

Correcta entrega de servidor DNS mediante DHCP.

Integración correcta entre aplicación y capa de red.

4. Resultados de Servicio Web (HTTP)

El servicio HTTP del servidor fue activado correctamente y respondió a las solicitudes provenientes de los clientes.

El navegador web mostró la página alojada en el servidor remoto, lo cual confirma:

Establecimiento correcto del protocolo TCP (three-way handshake).

Transmisión de datos mediante HTTP.

Flujo completo de datos desde la red privada hasta el servidor en la red simulada de Internet.

5. Validación mediante Modo Simulación

En el modo Simulation de Cisco Packet Tracer se observaron los siguientes procesos:

Intercambio ARP para resolución de direcciones físicas.

Solicitudes y respuestas DNS.

Establecimiento de sesión TCP (SYN, SYN-ACK, ACK).

Solicitud HTTP (GET) y respuesta del servidor.

Respuestas ICMP exitosas.

El análisis confirma que el flujo de datos cumple con el modelo OSI y TCP/IP, evidenciando funcionamiento correcto desde la capa física hasta la capa de aplicación.

6. Conclusión de Resultados

La topología implementada permitió establecer comunicación exitosa entre dispositivos domésticos y el servidor remoto que simula un servicio en la nube.

Se comprobó que:

La arquitectura de red es funcional.

El direccionamiento IP es coherente.

El enrutamiento entre redes opera correctamente.

Los servicios DNS y HTTP funcionan adecuadamente.

El acceso por nombre de dominio y por dirección IP es exitoso.

Por lo tanto, la solución propuesta cumple con los objetivos planteados y demuestra técnicamente que la comunicación de datos es exitosa dentro del entorno simulado.
<img width="1477" height="1211" alt="Captura de pantalla 2026-02-20 172837" src="https://github.com/user-attachments/assets/13f11cb9-6d01-4e08-9abd-62ca3ab5060d" />
<img width="1258" height="191" alt="Captura de pantalla 2026-02-20 172117" src="https://github.com/user-attachments/assets/7bf46739-3df6-43ac-bb00-757bccc3c6ad" />
