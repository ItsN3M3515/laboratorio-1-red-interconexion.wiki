# 🖥️ Implementación en Cisco Packet Tracer

En esta sección se describen las configuraciones realizadas en Cisco Packet Tracer para construir la red funcional que permite la navegación desde la red doméstica hacia el servidor remoto.

---

## 🏠 Configuración de la Red LAN

Se utilizó un dispositivo **HomeRouter-PT-AC (Wireless Router)** como equipo principal de la red doméstica.

Se configuró la red inalámbrica estableciendo:

- Nombre de la red (SSID).
- Modo inalámbrico habilitado.
- Seguridad inalámbrica activa.

Los siguientes dispositivos fueron conectados vía Wi-Fi:

- Laptop1  
- Laptop2  
- Smartphone2  
- Smartphone3  

Desde cada dispositivo se seleccionó el SSID configurado en el router y se estableció la conexión inalámbrica correctamente.

---

## 🌐 Configuración de Direccionamiento IP

Se utilizó el **servidor DHCP por defecto del HomeRouter-PT-AC**.

No se configuraron direcciones IP manuales en los dispositivos finales.

Cada dispositivo obtuvo automáticamente:

- Dirección IP.
- Máscara de subred.
- Puerta de enlace predeterminada.
- Servidor DNS.

La puerta de enlace asignada corresponde a la dirección LAN del router doméstico.

El direccionamiento dinámico permitió que todos los dispositivos quedaran dentro de la misma red local sin conflictos de IP.

---

## 🔁 Configuración del Router y Enlace WAN

El HomeRouter-PT-AC fue conectado al **Cable-Modem-PT** mediante su puerto WAN.

El Cable Modem fue conectado al objeto **Cloud-PT**, simulando la conexión hacia Internet.

El dispositivo **Router 2911 (RouterISP)** fue conectado al Cloud-PT para representar la red del proveedor de servicios.

En el RouterISP se configuraron:

- Dirección IP en la interfaz conectada al Cloud.
- Dirección IP en la interfaz conectada al servidor.
- Activación de interfaces mediante el comando: no shutdown


Esto permitió establecer conectividad entre la red doméstica y la red del servidor.

---

## 🖥️ Configuración del Servidor

Se utilizó un dispositivo **Server-PT** para representar el servidor de disneyplus.com.

En el servidor se configuró manualmente:

- Dirección IP estática.
- Máscara de subred.
- Puerta de enlace correspondiente al RouterISP.

Desde la pestaña **Services**, se habilitó el servicio:

- HTTP

El nombre del servidor fue configurado como:

disneyplus.com

---

## ☁️ Simulación de Internet con Cloud-PT

El objeto **Cloud-PT** fue utilizado para simular la infraestructura de Internet.

Se establecieron enlaces entre:

- Cable Modem (lado doméstico).
- RouterISP (lado proveedor).

Esto permitió que el tráfico generado desde la red LAN pudiera atravesar la nube simulada hasta llegar al servidor remoto.

---

## 🔎 Verificación de Configuración

Una vez completadas las configuraciones:

- Los dispositivos recibieron direcciones IP mediante DHCP.
- Se verificó conectividad local dentro de la red LAN.
- Se comprobó la conectividad hacia el servidor remoto.
- Se realizó acceso al servidor utilizando el Web Browser.
