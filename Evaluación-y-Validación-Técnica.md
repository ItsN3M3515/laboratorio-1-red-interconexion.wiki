# 🔎 Evaluación y Validación Técnica

En esta sección se presentan las pruebas realizadas para validar que la comunicación entre la red doméstica y el servidor remoto funciona correctamente.

---

## 🧪 Pruebas con Ping

Se realizaron pruebas de conectividad utilizando el comando:
ping 139.104.96.1

Las pruebas fueron ejecutadas desde las laptops conectadas a la red inalámbrica.

Resultados observados:

- Respuesta exitosa desde el servidor.
- No se presentaron pérdidas de paquetes.
- El tiempo de respuesta (RTT) fue estable.
- Se confirmó conectividad entre la red LAN y la red remota.

Esta prueba permitió verificar que el enrutamiento y la comunicación a nivel de red (Capa 3) estaban funcionando correctamente.

---

## 🌐 Acceso vía Web Browser

Desde una de las laptops se accedió al navegador web integrado en Packet Tracer.

Se ingresó la dirección: http://disneyplus.com/


El servidor respondió correctamente mostrando la página configurada en el servicio HTTP.

Esto confirmó que:

- El servidor HTTP estaba activo.
- El tráfico TCP fue establecido correctamente.
- La comunicación a nivel de aplicación fue exitosa.

---

## 🔁 Análisis en Modo Simulación

Se utilizó el modo **Simulation** de Cisco Packet Tracer para observar el recorrido de los paquetes.

Durante la simulación se verificó:

1. Proceso ARP dentro de la red local.
2. Encapsulamiento del paquete IP.
3. Enrutamiento a través del HomeRouter.
4. Tránsito por el Cloud-PT.
5. Recepción en el RouterISP.
6. Entrega final al servidor.

Se pudo observar el intercambio de mensajes:

- ARP Request / ARP Reply
- ICMP Echo Request / Echo Reply (en prueba de ping)
- TCP Handshake (SYN, SYN-ACK, ACK)
- Solicitud HTTP y respuesta del servidor

---

## 📚 Explicación del Flujo Bajo el Modelo OSI

El flujo de datos se puede explicar utilizando el modelo OSI:

### Capa 7 – Aplicación
El usuario ingresa la dirección en el navegador web.

### Capa 4 – Transporte
Se establece una conexión TCP con el servidor mediante el proceso de handshake.

### Capa 3 – Red
Se encapsula el paquete con dirección IP de origen (dispositivo local) y destino (servidor).

### Capa 2 – Enlace de Datos
Se resuelve la dirección MAC mediante ARP dentro de la LAN.

### Capa 1 – Física
Los bits son transmitidos a través del medio físico (conexión inalámbrica y enlaces cableados).

En el dispositivo receptor, el proceso ocurre en orden inverso hasta llegar nuevamente a la capa de aplicación, donde el servidor responde con el contenido web solicitado.

---

## ✅ Resultado de la Validación

Las pruebas realizadas demuestran que:

- Existe conectividad entre la red doméstica y el servidor remoto.
- El enrutamiento funciona correctamente.
- El servicio HTTP está activo.
- El flujo de datos cumple con el modelo OSI y TCP/IP.

Se confirma técnicamente que la solución implementada permite la navegación desde la red local hacia el servicio en la nube.