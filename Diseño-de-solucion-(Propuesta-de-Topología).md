# 🏗️ Diseño de la Solución (Propuesta de Topología)

En esta sección se describe la topología seleccionada para resolver el problema planteado en el laboratorio, así como la justificación técnica basada en el diseño implementado en Cisco Packet Tracer.

---

## 📌 Tipo de Topología Seleccionada

Para la red doméstica de la familia Pérez se implementó una **topología en estrella**, en la cual todos los dispositivos finales se conectan a un dispositivo central: el **HomeRouter-PT-AC (Wireless Router)**.
<img width="1415" height="595" alt="image" src="https://github.com/user-attachments/assets/9f6ed313-104f-4344-9180-9ba546940839" />

Los siguientes dispositivos se conectan inalámbricamente al router doméstico:

- Laptop1
- Laptop2
- Smartphone2
- Smartphone3

Todos los dispositivos dependen del router como punto central de comunicación, lo que caracteriza la estructura en estrella dentro de la red LAN/WLAN.

Para la conexión hacia Internet y el servidor remoto, la topología se extiende de forma jerárquica mediante:

Wireless Router → Cable Modem → Cloud-PT (Internet) → Router ISP → Servidor disneyplus.com

Debido a esta combinación de estrella en la LAN y una estructura jerárquica hacia la WAN, la topología general puede considerarse una **topología híbrida**.

---

## 🧠 Justificación Técnica

La topología en estrella fue seleccionada porque:

- Permite centralizar la administración de la red.
- Facilita la conexión inalámbrica de múltiples dispositivos.
- Permite aislar fallas (si un dispositivo falla, los demás continúan funcionando).
- Es la topología más común en redes domésticas reales.

El uso del **Cable Modem** simula la conexión del hogar hacia el proveedor de servicios de Internet (ISP).

El objeto **Cloud-PT** representa la infraestructura de Internet, permitiendo simular el tránsito de datos entre redes diferentes.

El **Router 2911 (RouterISP)** representa el proveedor de servicios que enruta el tráfico hacia el servidor remoto.

Finalmente, el **Server-PT (disneyplus.com)** representa el centro de datos que ofrece el servicio web solicitado por los usuarios.

Este diseño permite demostrar claramente el flujo de datos desde una red local hacia un servicio en la nube, cumpliendo con la pregunta orientadora del laboratorio.

---

## 🖼️ Diagrama de Red

### 🔹 Topología Lógica

La topología lógica muestra cómo se conectan los dispositivos a nivel de comunicación:

Dispositivos inalámbricos  
        ↓  
Wireless Router  
        ↓  
Cable Modem  
        ↓  
Cloud-PT (Internet)  
        ↓  
Router ISP  
        ↓  
Servidor disneyplus.com  

En esta vista se representa el flujo de datos entre el hogar y el servidor remoto.

---

### 🔹 Topología Física
<img width="503" height="821" alt="image" src="https://github.com/user-attachments/assets/6cca4b3f-13c5-46dd-855e-5c53cb24b1a9" />


La topología física muestra la disposición real de los equipos dentro del rack del proveedor de servicios:

- Router ISP montado en rack.
- Servidor disneyplus.com conectado físicamente al Router ISP.
- Infraestructura de red organizada en gabinete.
- Enlaces físicos representados mediante cableado estructurado.

Esta vista permite observar cómo se interconectan físicamente los dispositivos en el entorno simulado.

---

## 🧩 Elementos Utilizados

Para la implementación del diseño se utilizaron los siguientes dispositivos en Cisco Packet Tracer:

- 1 HomeRouter-PT-AC (Wireless Router)
- 1 Cable-Modem-PT
- 1 Cloud-PT (Simulación de Internet)
- 1 Router 2911 (RouterISP)
- 1 Server-PT (disneyplus.com)
- 2 Laptop-PT
- 2 Smartphone-PT

Cada uno cumple una función específica dentro del proceso de comunicación, permitiendo integrar la red doméstica con un servicio remoto en la nube.