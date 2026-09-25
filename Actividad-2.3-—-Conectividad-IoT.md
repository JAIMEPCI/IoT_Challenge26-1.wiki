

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

![Diagrama](<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1910 460" font-family="Segoe UI, Helvetica, Arial, sans-serif" xmlns:c2pa="http://c2pa.org/manifest"><metadata><c2pa:manifest>AAAWgmp1bWIAAAAeanVtZGMycGEAEQAQgAAAqgA4m3EDYzJwYQAAABZcanVtYgAAAEdqdW1kYzJtYQARABCAAACqADibcQN1cm46YzJwYTo1ZTE5YmRkNi0zZDJhLTQzZDYtOTNhMi1kYzRiYzBiYjY1NTYAAAADl2p1bWIAAAApanVtZGMyYXMAEQAQgAAAqgA4m3EDYzJwYS5hc3NlcnRpb25zAAAAALxqdW1iAAAARGp1bWRjYm9yABEAEIAAAKoAOJtxE2MycGEuaW5ncmVkaWVudC52MwAAAAAYYzJzaKnxlx1JAyjy7cPzvZVeQCEAAABwY2JvcqNpZGM6Zm9ybWF0bWltYWdlL3N2Zyt4bWxqaW5zdGFuY2VJRHgseG1wOmlpZDowMGE0NjA2Ni1jMWU3LTRiNTQtYTFhNC1hZWJjZmU5ZWM0NmFscmVsYXRpb25zaGlwaHBhcmVudE9mAAAB4mp1bWIAAABBanVtZGNib3IAEQAQgAAAqgA4m3ETYzJwYS5hY3Rpb25zLnYyAAAAABhjMnNo2w3zxBSRyRZt7yMY9F/h8wAAAZljYm9yomdhY3Rpb25zgqJmYWN0aW9ua2MycGEub3BlbmVkanBhcmFtZXRlcnOha2luZ3JlZGllbnRzgaJjdXJseC1zZWxmI2p1bWJmPWMycGEuYXNzZXJ0aW9ucy9jMnBhLmluZ3JlZGllbnQudjNkaGFzaFggrqgseEGTLAR59br4TVc2VF55mwD4H0cSj6cWpCNDCvukZmFjdGlvbngdY29tLmFudGhyb3BpYy5jbGF1ZGUucHJvdmlkZWRqcGFyYW1ldGVyc6F4H2NvbS5hbnRocm9waWMub3JpZ2luLWNvbmZpZGVuY2VndW5rbm93bmtkZXNjcmlwdGlvbnhmQ2xhdWRlIHByb3ZpZGVkIHRoaXMgZmlsZSBhdCB0aGUgcmVxdWVzdCBvZiBhIHVzZXIgYW5kIG1heSBoYXZlIGNyZWF0ZWQgb3IgbW9kaWZpZWQgdGhlIGZpbGUgY29udGVudHMubXNvZnR3YXJlQWdlbnShZG5hbWVmQ2xhdWRlcmFsbEFjdGlvbnNJbmNsdWRlZPUAAADIanVtYgAAAEBqdW1kY2JvcgARABCAAACqADibcRNjMnBhLmhhc2guZGF0YQAAAAAYYzJzaLVnFvFi04e0YQxVgr1lRWoAAACAY2JvcqVjYWxnZnNoYTI1NmNwYWRNAAAAAAAAAAAAAAAAAGRoYXNoWCCtDQ9GU8nz1yq5FYghPHmBA/2tSPkDI9gdn2yVIx5dwWRuYW1lbmp1bWJmIG1hbmlmZXN0amV4Y2x1c2lvbnOBomVzdGFydBizZmxlbmd0aBkeBAAAAj5qdW1iAAAAJ2p1bWRjMmNsABEAEIAAAKoAOJtxA2MycGEuY2xhaW0udjIAAAACD2Nib3KlY2FsZ2ZzaGEyNTZpc2lnbmF0dXJleE1zZWxmI2p1bWJmPS9jMnBhL3VybjpjMnBhOjVlMTliZGQ2LTNkMmEtNDNkNi05M2EyLWRjNGJjMGJiNjU1Ni9jMnBhLnNpZ25hdHVyZWppbnN0YW5jZUlEeCx4bXA6aWlkOjYzYzQ5MmJiLWQ2YjctNDhmOS04NTA2LTMzZDcwMDJmMTBkZHJjcmVhdGVkX2Fzc2VydGlvbnODomN1cmx4LXNlbGYjanVtYmY9YzJwYS5hc3NlcnRpb25zL2MycGEuaW5ncmVkaWVudC52M2RoYXNoWCCuqCx4QZMsBHn1uvhNVzZUXnmbAPgfRxKPpxakI0MK+6JjdXJseCpzZWxmI2p1bWJmPWMycGEuYXNzZXJ0aW9ucy9jMnBhLmFjdGlvbnMudjJkaGFzaFggY0r3606p2c+jX/jnDcw51gd+FllTpMT8yeawUfskL0uiY3VybHgpc2VsZiNqdW1iZj1jMnBhLmFzc2VydGlvbnMvYzJwYS5oYXNoLmRhdGFkaGFzaFggGuRkMLHlXQCFnFbErFfyj4Na3Nhkvdc79PMYV5kihAJ0Y2xhaW1fZ2VuZXJhdG9yX2luZm+jZG5hbWVvQW50aHJvcGljIEZpbGVzZ3ZlcnNpb25lMS4wLjBrc3BlY1ZlcnNpb25lMi40LjAAABA4anVtYgAAAChqdW1kYzJjcwARABCAAACqADibcQNjMnBhLnNpZ25hdHVyZQAAABAIY2JvctKEWQISogEmGCFZAgowggIGMIIBjaADAgECAhRA5aAK7sI50L64g/oGQgU9Z1UTADAKBggqhkjOPQQDAzBJMRcwFQYDVQQKEw5BbnRocm9waWMsIFBCQzEuMCwGA1UEAxMlQW50aHJvcGljIENvbnRlbnQgQ3JlZGVudGlhbHMgUm9vdCBDQTAeFw0yNjA4MDcxODQzNTZaFw0yODA4MDYxOTQzNTZaMEQxFzAVBgNVBAoTDkFudGhyb3BpYywgUEJDMSkwJwYDVQQDEyBBbnRocm9waWMgQ2xhdWRlIENvbnRlbnQgU2lnbmluZzBZMBMGByqGSM49AgEGCCqGSM49AwEHA0IABJh6CmvLUBgFFNU0vUKlOVtE6djd17L5SuwX0LemFisBM3dkd/3cyjxFA3Qo5S46fX0/ihY0VZ7mfb9KF703t5OjWDBWMA4GA1UdDwEB/wQEAwIHgDAVBgNVHSUEDjAMBgorBgEEAYPoXgIBMAwGA1UdEwEB/wQCMAAwHwYDVR0jBBgwFoAUzlHiBIFOZFsj+OPEz5o+nMHXXMIwCgYIKoZIzj0EAwMDZwAwZAIwMXMdFJ4BetLLVY7ORuE9noqbbAZOZn/aArXyTwFAZfKrPzxF2vPoJNf1+UCdg1XGAjBwX1zd9WGqYkqmL5SFqw1QySjr1zJfpJM9+1rdDwSPLMOPOjKuiXjoU/pUUeG9RwmhY3BhZFkNngAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAPZYQCoiL1EmXQZ/5/RpKPWK9SBpvtXnT44SCwgsCXv/N60mBqf1SWXsikCZFu4FCKOzTKHV7IbgiXjkYRfdwDSj3Xo=</c2pa:manifest></metadata>
  <defs>
    <marker id="arrow-teal" markerWidth="10" markerHeight="10" refX="8" refY="5" orient="auto">
      <path d="M0,0 L10,5 L0,10 Z" fill="#2E86AB"/>
    </marker>
    <marker id="arrow-blue" markerWidth="10" markerHeight="10" refX="8" refY="5" orient="auto">
      <path d="M0,0 L10,5 L0,10 Z" fill="#2547A0"/>
    </marker>
    <marker id="arrow-indigo" markerWidth="10" markerHeight="10" refX="8" refY="5" orient="auto">
      <path d="M0,0 L10,5 L0,10 Z" fill="#4B3F72"/>
    </marker>
    <marker id="arrow-amber" markerWidth="10" markerHeight="10" refX="8" refY="5" orient="auto">
      <path d="M0,0 L10,5 L0,10 Z" fill="#C9702E"/>
    </marker>
  </defs>

  <rect x="0" y="0" width="1910" height="460" fill="#FFFFFF"/>

  <!-- Title -->
  <text x="955" y="42" text-anchor="middle" font-size="26" font-weight="600" fill="#17303B">Ecosistema IoT — Monitoreo hídrico Sabana Centro</text>
  <text x="955" y="66" text-anchor="middle" font-size="14" fill="#5A6B73">De cada punto de monitoreo hasta el usuario final, pasando por el gateway, el broker MQTT y la plataforma en la nube</text>

  <!-- ===================== ARROWS (drawn first, under boxes) ===================== -->
  <!-- Edge 1: Dispositivos -> Gateway (WiFi) -->
  <line x1="290" y1="265" x2="420" y2="265" stroke="#2E86AB" stroke-width="3" marker-end="url(#arrow-teal)"/>
  <text x="355" y="248" text-anchor="middle" font-size="14" font-weight="600" fill="#2E86AB">WiFi</text>

  <!-- Edge 2: Gateway -> Internet/Broker MQTT (Internet / MQTT) -->
  <line x1="680" y1="265" x2="810" y2="265" stroke="#2547A0" stroke-width="3" marker-end="url(#arrow-blue)"/>
  <text x="745" y="248" text-anchor="middle" font-size="14" font-weight="600" fill="#2547A0">Internet / MQTT</text>

  <!-- Edge 3: Internet/Broker MQTT -> Plataforma IoT (MQTT) -->
  <line x1="1070" y1="265" x2="1200" y2="265" stroke="#4B3F72" stroke-width="3" marker-end="url(#arrow-indigo)"/>
  <text x="1135" y="248" text-anchor="middle" font-size="14" font-weight="600" fill="#4B3F72">MQTT</text>

  <!-- Edge 4: Plataforma IoT -> Usuario final (HTTP) -->
  <line x1="1460" y1="265" x2="1590" y2="265" stroke="#C9702E" stroke-width="3" marker-end="url(#arrow-amber)"/>
  <text x="1525" y="248" text-anchor="middle" font-size="14" font-weight="600" fill="#C9702E">HTTP</text>

  <!-- ===================== BLOCK 1: Dispositivos ===================== -->
  <g>
    <rect x="30" y="150" width="260" height="230" rx="14" fill="#E4F2EF" stroke="#1F6F78" stroke-width="2"/>
    <!-- icon: water drop -->
    <path d="M160,182 C172,200 182,214 182,226 a22,22 0 1,1 -44,0 c0,-12 10,-26 22,-44 Z" fill="none" stroke="#1F6F78" stroke-width="3"/>
    <text x="160" y="270" text-anchor="middle" font-size="19" font-weight="700" fill="#17303B">Dispositivos</text>
    <text x="160" y="300" text-anchor="middle" font-size="12.5" fill="#3B4A50">Nodo_Chia · Nodo_Zipaquira</text>
    <text x="160" y="318" text-anchor="middle" font-size="12.5" fill="#3B4A50">Nodo_Cajica</text>
    <text x="160" y="344" text-anchor="middle" font-size="12" fill="#5A6B73">ESP32 + sensores de nivel,</text>
    <text x="160" y="360" text-anchor="middle" font-size="12" fill="#5A6B73">temperatura, humedad y luz</text>
  </g>
  <!-- BLOCK1_END -->

  <!-- ===================== BLOCK 2: Gateway ===================== -->
  <g>
    <rect x="420" y="150" width="260" height="230" rx="14" fill="#E8F1FA" stroke="#2E86AB" stroke-width="2"/>
    <!-- icon: wifi arcs -->
    <circle cx="550" cy="228" r="4" fill="#2E86AB"/>
    <path d="M534,214 a22,22 0 0 1 32,0" fill="none" stroke="#2E86AB" stroke-width="3"/>
    <path d="M522,202 a40,40 0 0 1 56,0" fill="none" stroke="#2E86AB" stroke-width="3"/>
    <text x="550" y="270" text-anchor="middle" font-size="19" font-weight="700" fill="#17303B">Gateway</text>
    <text x="550" y="300" text-anchor="middle" font-size="12.5" fill="#3B4A50">Gateway_Sabana</text>
    <text x="550" y="326" text-anchor="middle" font-size="12" fill="#5A6B73">Router WiFi (Home Gateway)</text>
    <text x="550" y="344" text-anchor="middle" font-size="12" fill="#5A6B73">agrupa los 3 nodos locales</text>
  </g>

  <!-- ===================== BLOCK 3: Internet / Broker MQTT ===================== -->
  <g>
    <rect x="810" y="150" width="260" height="230" rx="14" fill="#E6ECFA" stroke="#2547A0" stroke-width="2"/>
    <!-- icon: cloud -->
    <path d="M910,232 a16,16 0 0 1 0,-32 a20,20 0 0 1 38,-8 a18,18 0 0 1 4,36 Z" fill="none" stroke="#2547A0" stroke-width="3"/>
    <circle cx="920" cy="226" r="2.5" fill="#2547A0"/>
    <circle cx="935" cy="226" r="2.5" fill="#2547A0"/>
    <circle cx="928" cy="234" r="2.5" fill="#2547A0"/>
    <text x="940" y="270" text-anchor="middle" font-size="18" font-weight="700" fill="#17303B">Internet / Broker MQTT</text>
    <text x="940" y="300" text-anchor="middle" font-size="12.5" fill="#3B4A50">Broker MQTT en la nube</text>
    <text x="940" y="326" text-anchor="middle" font-size="12" fill="#5A6B73">Recibe y redistribuye los</text>
    <text x="940" y="344" text-anchor="middle" font-size="12" fill="#5A6B73">mensajes (modelo pub/sub)</text>
  </g>

  <!-- ===================== BLOCK 4: Plataforma IoT ===================== -->
  <g>
    <rect x="1200" y="150" width="260" height="230" rx="14" fill="#ECE9F7" stroke="#4B3F72" stroke-width="2"/>
    <!-- icon: server rack -->
    <rect x="1312" y="196" width="36" height="14" rx="3" fill="none" stroke="#4B3F72" stroke-width="2.5"/>
    <rect x="1312" y="214" width="36" height="14" rx="3" fill="none" stroke="#4B3F72" stroke-width="2.5"/>
    <rect x="1312" y="232" width="36" height="14" rx="3" fill="none" stroke="#4B3F72" stroke-width="2.5"/>
    <circle cx="1319" cy="203" r="1.8" fill="#4B3F72"/>
    <circle cx="1319" cy="221" r="1.8" fill="#4B3F72"/>
    <circle cx="1319" cy="239" r="1.8" fill="#4B3F72"/>
    <text x="1330" y="270" text-anchor="middle" font-size="19" font-weight="700" fill="#17303B">Plataforma IoT</text>
    <text x="1330" y="300" text-anchor="middle" font-size="12.5" fill="#3B4A50">Plataforma_IoT</text>
    <text x="1330" y="326" text-anchor="middle" font-size="12" fill="#5A6B73">Centraliza, procesa y</text>
    <text x="1330" y="344" text-anchor="middle" font-size="12" fill="#5A6B73">almacena las lecturas</text>
  </g>

  <!-- ===================== BLOCK 5: Usuario final ===================== -->
  <g>
    <rect x="1590" y="150" width="260" height="230" rx="14" fill="#FCEEE3" stroke="#C9702E" stroke-width="2"/>
    <!-- icon: dashboard screen -->
    <rect x="1702" y="198" width="36" height="26" rx="3" fill="none" stroke="#C9702E" stroke-width="2.5"/>
    <line x1="1710" y1="206" x2="1710" y2="218" stroke="#C9702E" stroke-width="2.5"/>
    <line x1="1718" y1="210" x2="1718" y2="218" stroke="#C9702E" stroke-width="2.5"/>
    <line x1="1726" y1="203" x2="1726" y2="218" stroke="#C9702E" stroke-width="2.5"/>
    <line x1="1720" y1="230" x2="1720" y2="236" stroke="#C9702E" stroke-width="2.5"/>
    <text x="1720" y="270" text-anchor="middle" font-size="19" font-weight="700" fill="#17303B">Usuario final</text>
    <text x="1720" y="300" text-anchor="middle" font-size="12.5" fill="#3B4A50">Dashboard_Usuario</text>
    <text x="1720" y="326" text-anchor="middle" font-size="12" fill="#5A6B73">Visualiza el estado del</text>
    <text x="1720" y="344" text-anchor="middle" font-size="12" fill="#5A6B73">recurso hídrico en la región</text>
  </g>

  <text x="955" y="430" text-anchor="middle" font-size="12" fill="#8A9AA1">Actividad 2.3 — Conectividad IoT · Reto de monitoreo hídrico Sabana Centro</text>
</svg>)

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