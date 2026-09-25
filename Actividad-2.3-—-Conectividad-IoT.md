# Actividad 2.3 — Conectividad IoT


## Índice
- Descripción del diseño
- Proceso de validación en Cisco Packet Tracer
- Retos enfrentados y cómo se resolvieron
- Referencias de apoyo
- Notas sobre el uso de herramientas de IA



## Descripción del diseño

### Contexto y relación con el reto

El Challenge original abordó el monitoreo de disponibilidad y escasez de agua en un único punto crítico de Sabana Centro, usando un solo dispositivo ESP32 con sensores de nivel (HC-SR04), condiciones ambientales (BME280) y luz (LDR), operando en una WLAN local sin conexión a Internet.

Esta actividad extiende ese diseño de un dispositivo aislado a un **sistema distribuido**: una **red inalámbrica de sensores (WSN)** con 3 nodos ESP32 ubicados en distintos puntos críticos de la región:

- Nodo Chía — tanque de almacenamiento de agua potable.
- Nodo Zipaquirá — embalse de captación.
- Nodo Cajicá — punto de distribución/monitoreo intermedio.

Cada nodo conserva los mismos sensores del Challenge (HC-SR04, BME280, LDR), pero ahora publica sus lecturas hacia una plataforma centralizada en la nube, permitiendo comparar el estado del recurso hídrico en toda la región en tiempo casi real.

### Tipo de red

| Tramo | Tipo de red | Justificación |
|---|---|---|
| Nodo ESP32 → Gateway | WLAN (WiFi) | Cobertura suficiente porque nodo y gateway están en el mismo municipio; el ESP32 ya trae WiFi integrado; ya validado en el Challenge |
| Gateway → Plataforma en la nube | Internet (MQTT sobre TCP/IP) | Se requiere alcance global para centralizar datos de los 3 puntos de monitoreo |

**Por qué no se usó LPWAN (LoRa/NB-IoT):** los nodos están dentro de cobertura WiFi razonable, el volumen de datos es bajo, y el alcance de largo rango que ofrece LPWAN no se justifica frente a la complejidad y el costo adicional que introduciría.

### Ecosistema completo

1. **Dispositivos** — nodos ESP32 (MCU-PT) con sensores de nivel, temperatura, humedad y luz.
2. **Gateway** — router WiFi (WRT300N) que recibe las señales de los nodos y los conecta a la red interna.
3. **Plataforma IoT** — servidor en la nube que centraliza los datos.
4. **Conectividad a Internet** — enlace entre gateway y plataforma vía MQTT.
5. **Usuario final** — dashboard accedido vía HTTP.

**<img width="1517" height="691" alt="image" src="https://github.com/user-attachments/assets/a842b1c3-f395-4b06-9002-41020b662007" />**

### Protocolo MQTT

Arquitectura pub/sub definida:

- **Publicadores:** cada nodo ESP32 publica sus lecturas.
- **Broker:** recibe y redistribuye los mensajes (servicio IoT integrado en Packet Tracer para la simulación).
- **Suscriptores:** la plataforma IoT en la nube y el dashboard.

Tópicos definidos:

```
sabana-centro/chia/nivel
sabana-centro/chia/temperatura
sabana-centro/chia/humedad
sabana-centro/chia/luz
sabana-centro/chia/alerta

sabana-centro/zipaquira/nivel
sabana-centro/zipaquira/temperatura
sabana-centro/zipaquira/humedad
sabana-centro/zipaquira/luz
sabana-centro/zipaquira/alerta

sabana-centro/cajica/nivel
sabana-centro/cajica/temperatura
sabana-centro/cajica/humedad
sabana-centro/cajica/luz
sabana-centro/cajica/alerta
```

### Diagrama del ecosistema

**[IMAGEN: diagrama del ecosistema IoT — los 5 bloques (Dispositivos, Gateway, Internet/Broker MQTT, Plataforma IoT, Usuario final) con las etiquetas WiFi, Internet/MQTT y HTTP en cada enlace]**

```mermaid
graph LR
    subgraph Dispositivos
        esp1["Nodo ESP32<br>Chía"]
        esp2["Nodo ESP32<br>Zipaquirá"]
        esp3["Nodo ESP32<br>Cajicá"]
    end

    gateway["Gateway<br>Raspberry Pi /<br>Router"]

    subgraph Internet
        broker["Broker MQTT"]
    end

    platform["Plataforma IoT<br>Servidor en la<br>nube"]
    user["Usuario final<br>Dashboard HTTP"]

    esp1 -- "WiFi" --> gateway
    esp2 -- "WiFi" --> gateway
    esp3 -- "WiFi" --> gateway
    gateway -- "Internet/MQTT" --> broker
    broker --> platform
    platform -- "HTTP" --> user

```

---

## Proceso de validación en Cisco Packet Tracer

### Topología implementada

**<img width="1036" height="517" alt="image" src="https://github.com/user-attachments/assets/f69498f7-c016-4043-8670-248c562da059" />**

Dispositivos usados:

| Dispositivo en Packet Tracer | Nombre asignado | Rol |
|---|---|---|
| MCU-PT (x3) | `Nodo_Chia`, `Nodo_Zipaquira`, `Nodo_Cajica` | Nodos / publicadores MQTT |
| WRT300N (Home Gateway) | `Gateway_Sabana` | Gateway WiFi |
| Switch-PT | `SwitchSabana` | Interconexión de red cableada |
| Server-PT | `Plataforma_IoT` | Plataforma IoT / broker MQTT |
| PC-PT | `Dashboard_Usuario` | Usuario final |
| SBC-PT | `MQTT_Broker` | Broker |
| CLOUD-PT | `Internet` | Conexion a internet |
| DSLMODEM_PT | `CONEXIONEXITOSA` | PERMTIR CLOUD |

**Nota de diseño importante:** inicialmente se conectó el Gateway directo al Servidor y el PC directo al Servidor, pero un Server-PT no reenvía tráfico entre sus propios puertos (no actúa como switch/router). Fue necesario **agregar un Switch-PT** entre los tres (Gateway, Servidor, PC) para que pudieran comunicarse entre sí igualmente fue parecido el sistema utilizado para el MQTT.

La topología necesitaba representar que la Plataforma_IoT vive "en la nube" (fuera de la red local de los nodos), así que se agregó un Cloud-PT (Internet) entre el SwitchSabana y el Server-PT para simular ese salto hacia una red externa.

Sin embargo, el Cloud-PT de Packet Tracer no funciona como un switch simple: sus puertos "flexibles" (Ethernet, Coaxial, los puertos Modem) están diseñados para emular tecnologías reales de acceso a internet — DSL, cable módem, etc. — y no aceptan un cable de red común conectado directo a los puertos tipo Modem (esos puertos esperan literalmente una línea telefónica, igual que un módem DSL real). Al intentar conectar el SwitchSabana directo a esos puertos, el tráfico se perdía porque la nube no tenía forma de "traducir" una señal Ethernet plana en algo que sus tablas internas de enrutamiento (Cable/DSL) pudieran reenviar hacia el puerto FastEthernet conectado al servidor.

La solución fue agregar un DSL-Modem-PT entre el SwitchSabana y el Cloud0, replicando cómo funciona una conexión a internet residencial real: el switch se conecta al módem por un cable de red normal, y el módem se conecta a la nube por una línea (representando el enlace del proveedor de internet). Con este dispositivo en medio, el Cloud0 pudo aplicar correctamente su mapeo interno (Modem4 ↔ FastEthernet9) y entregar el tráfico hasta el Server-PT.

En otras palabras: el Switch-PT resolvió el problema de que el Server-PT no reenvía tráfico entre sus propios puertos (capa de red local), y el DSL-Modem-PT resolvió el problema equivalente pero para el salto hacia "internet": el Cloud-PT no bridgea tráfico Ethernet plano por sí solo, necesita un dispositivo de acceso real (módem) en el extremo que se conecta.

Direccionamiento IP usado (subred `192.168.1.0/24`, máscara `255.255.255.0` en todos):

| Dispositivo | IP |
|---|---|
| `Nodo_Chia` | `192.168.1.10` |
| `Nodo_Zipaquira` | `192.168.1.11` |
| `Nodo_Cajica` | `192.168.1.12` |
| `Gateway_Sabana` | `192.168.1.1` |
| `Plataforma_IoT` | `192.168.1.100` |
| `Dashboard_Usuario` | `192.168.1.101` |

### Validación de conectividad de red

**<img width="482" height="187" alt="image" src="https://github.com/user-attachments/assets/bb9a2553-37fb-4c7c-b7f7-b0ec72f9c71b" />]**

Se verificó mediante **ping** desde `Dashboard_Usuario` hacia `Plataforma_IoT` (`192.168.1.100`), confirmando 4/4 paquetes recibidos sin pérdida — validando que el tramo PC → Switch → Servidor funciona correctamente.

**<img width="487" height="635" alt="image" src="https://github.com/user-attachments/assets/f6ec3cff-082b-4360-9279-6c79f705be0e" />**
**<img width="492" height="216" alt="image" src="https://github.com/user-attachments/assets/49aa6503-0b03-4e93-a06c-23853d301ae6" />**


### Validación de MQTT (Broker, Publicador y Suscriptor reales)

**<img width="870" height="880" alt="image" src="https://github.com/user-attachments/assets/18f3a2b2-8fea-4256-ad8f-42340eb42f30" />**
**<img width="867" height="883" alt="image" src="https://github.com/user-attachments/assets/68fc4e3b-dbcb-4681-b95e-38f798b46c9c" />**
**<img width="602" height="227" alt="image" src="https://github.com/user-attachments/assets/eaccc5d4-268d-4c80-a68b-9c36e2e14d52" />**

- Se activó el **broker MQTT** en `Plataforma_IoT` desde Services → IoT.
- Cada nodo se configuró como publicador apuntando a `192.168.1.100`, con su tópico correspondiente (ej. `sabana-centro/chia/nivel`).
- Se verificó el registro exitoso mediante el ícono de check verde bajo cada nodo.

### Simulación funcionando

**[<img width="993" height="477" alt="image" src="https://github.com/user-attachments/assets/4ddb8654-13ca-432a-b703-bb3dd5c4adbd" />]**
**[<img width="692" height="360" alt="image" src="https://github.com/user-attachments/assets/6ffa0d65-6ee6-404a-ab83-fbdca31913f3" />]**
**[<img width="691" height="287" alt="image" src="https://github.com/user-attachments/assets/a707f4c6-b755-421b-80fc-aadc16111e0f" />]**
**[<img width="667" height="216" alt="image" src="https://github.com/user-attachments/assets/8a8253db-bb4a-4940-8ec4-0e97a244ee66" />]**

---

## Retos enfrentados y cómo se resolvieron

**1. MCU-PT no aparecía en la categoría esperada**
Estaba en "Components", no en Routers/End Devices. Se resolvió usando el buscador de dispositivos ("Search for device" → `MCU`).

**2. Los nodos no conectaban al Gateway por cable**
El MCU-PT venía sin el módulo WiFi instalado (solo tenía el adaptador de corriente). Se insertó el módulo **PT-IOT-NM-1W** en el slot "Module" de cada nodo.

**3. El enlace WiFi no se creaba con la herramienta de cable**
En Packet Tracer, los enlaces inalámbricos se forman automáticamente por SSID compartido, no arrastrando un cable. Se configuró el mismo SSID (`Default`) en gateway y nodos, con autenticación deshabilitada.

**4. Error "No available ports" al conectar el PC con el Servidor**
El Server-PT no tenía módulo de red instalado. Se insertó el módulo **PT-HOST-NM-1CFE** en su chasis.

**5. Error al guardar la IP del Gateway ("IP Address is not allowed for use on a port")**
El DHCP Server tenía un rango de la subred vieja, y el Internet Setup seguía en "Static IP" con ceros. Se puso DHCP Server en **Disabled** y el Internet Connection Type en **DHCP**, resolviendo el conflicto.

**6. El PC no alcanzaba al Gateway ni a los nodos (solo al Servidor)**
Gateway y PC estaban conectados cada uno directo al Servidor, que no reenvía tráfico entre sus puertos. Se agregó un **Switch-PT** para interconectar los tres dispositivos correctamente.

**7. El cable del Gateway quedó en el puerto Internet (WAN) en vez de LAN**
Confirmado porque la IP de "Internet" aparecía en `0.0.0.0` en el estatus del router. Se recableó manualmente con Copper Straight-Through, eligiendo explícitamente un puerto LAN (Ethernet1-4).

**8. Link caído entre Gateway y Switch pese a estar en el puerto correcto**
Se descartó problema de negociación forzando Speed/Duplex y con power cycle de ambos equipos. [Completar con la causa final una vez resuelto: puerto alternativo / switch alternativo / lo que finalmente funcionó.]

---

## Referencias de apoyo

- MQTT.org — especificación oficial del protocolo MQTT, arquitectura pub/sub, niveles de QoS.
- Documentación oficial de Cisco Packet Tracer sobre dispositivos IoT, módulos MCU-PT y configuración de broker integrado.

---

## Notas sobre el uso de herramientas de IA

Se usó Claude (Anthropic) como apoyo para estructurar el diseño de la red, generar el diagrama del ecosistema, y guiar paso a paso la configuración y troubleshooting en Cisco Packet Tracer. La configuración real del proyecto en el simulador, la identificación y resolución de cada error encontrado, y las capturas de evidencia fueron realizadas directamente por el equipo.