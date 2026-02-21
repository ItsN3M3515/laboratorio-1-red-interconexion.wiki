🏠🌐 Laboratorio de Redes – Navegación a Disney+
📌 Descripción de la Actividad

En esta actividad de laboratorio, se trabajó en equipo para resolver un desafío relacionado con la navegación en red para Pepito Pérez y su familia.

El objetivo fue aplicar los conocimientos adquiridos en clase sobre redes y comunicación de datos para diseñar e implementar una solución funcional utilizando Cisco Packet Tracer.

La familia Pérez desea navegar por el sitio web disneyplus.com desde su hogar utilizando diferentes dispositivos como:

💻 Computadores personales

📱 Teléfonos celulares

Todo esto a través de una red doméstica conectada a Internet.

🎯 Problema a Resolver

¿Cuál es la topología de red que permita integrar dispositivos con servicios en la nube, y cómo podemos demostrar técnicamente que la comunicación de datos entre ellos es exitosa utilizando Cisco Packet Tracer?

👨‍💻 Rol del Equipo

El equipo asume el rol de consultores en redes y comunicación de datos, encargados de diseñar, implementar y validar una solución que permita la conectividad entre el hogar y un servidor remoto.

🏗️ 1. Propuesta de Topología de Red

Se diseñó una topología desde cero que permite:

Conectar los dispositivos del hogar (LAN/WLAN).

Integrar la red doméstica con Internet.

Simular el acceso a un servidor remoto (Centro de datos de Disney+).

Componentes considerados:

Router doméstico

Switch (si aplica)

Access Point (para red inalámbrica)

Dispositivos finales (PCs y smartphones)

Objeto Cloud-PT para simular Internet

Servidor Web que representa el centro de datos de Disney+

🖥️ 2. Implementación en Cisco Packet Tracer

Se construyó un prototipo funcional que incluye:

🏠 Red LAN/WLAN del Hogar Pérez

Configuración de direcciones IP.

Puerta de enlace predeterminada.

Conectividad cableada e inalámbrica.

☁️ Simulación de Internet

Uso del objeto Cloud-PT.

Configuración de enlaces WAN.

Interconexión entre la red doméstica y el servidor remoto.

🏢 Centro de Datos (Disney+)

Implementación de un servidor Web.

Asignación de dirección IP pública simulada.

Activación del servicio HTTP.

🔎 3. Evaluación de la Comunicación

La validación de la solución se realizó mediante:

🧪 Modo Simulación

Se verificó el flujo de paquetes observando:

Encapsulamiento de datos.

Resolución ARP.

Comunicación IP.

Establecimiento de sesión TCP.

🖧 Comandos de Diagnóstico
✅ Ping

Se utilizó el comando:

ping <direccion_ip_del_servidor>

Para comprobar conectividad de red (ICMP).

🌐 Web Browser

Desde los dispositivos del hogar se accedió a:

http://disneyplus.com

Verificando:

Resolución de nombre (si se configuró DNS).

Establecimiento de conexión TCP.

Carga exitosa del servicio HTTP.

📚 Modelos y Protocolos Aplicados
Modelo OSI

Capa 1: Física

Capa 2: Enlace (Ethernet / WiFi)

Capa 3: Red (IP)

Capa 4: Transporte (TCP)

Capa 7: Aplicación (HTTP)

Modelo TCP/IP

Acceso a Red

Internet

Transporte

Aplicación

Protocolos Utilizados

IP

TCP

HTTP

ICMP

ARP

(DNS si fue configurado)

📊 Resultado

Se logró demostrar técnicamente que:

Existe conectividad entre la red doméstica y el servidor remoto.

Los paquetes siguen correctamente el modelo OSI/TCP-IP.

El acceso al servicio web es exitoso.

La topología propuesta permite integrar dispositivos locales con servicios en la nube.

📌 Nota sobre el Uso de IA

En este repositorio se intentará usar la menor cantidad posible de Inteligencia Artificial.

El uso de la IA será casi exclusivamente para:

Búsqueda de fuentes académicas.

Complementación de referencias bibliográficas.

Apoyo en el formato Markdown de la Wiki.