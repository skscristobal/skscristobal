# Red Andina · Redes de Computadores II (UV, 2026)

Proyecto semestral de **Redes de Computadores II** (Escuela de Ingeniería Informática, Universidad de Valparaíso, 2.º semestre 2026).
Durante todo el semestre trabajamos sobre una misma red corporativa, **"Red Andina"** (Casa Matriz, Centro de Datos y tres sedes), y la fuimos ampliando tarea a tarea:

```
Tarea 1 · Internetworking        Tarea 2 · Inalámbrica              Tarea 3 · IoT / WSN
6 routers + OSPF + servicios  →  3 radioenlaces a sitios remotos  →  60 sensores LoRaWAN de
                                                                     alerta de incendios + ACL
```

**Equipo:** Cristóbal Soto, Alonso Venegas y Pablo Medina.

**Herramientas:** Cisco Packet Tracer 9.0.1 (routers 2911, switches 2960, servidores DNS/Web/FTP) · Cisco IOS CLI · Google Earth Pro (perfiles de elevación) · Excel con fórmulas visibles · datasheets Ubiquiti y TP-Link · especificaciones LoRaWAN 1.0.3 y RP002-1.0.3 · SUBTEL Res. Exenta N° 1985/2017 · IEEE 802.11ac.

| Tarea | Tema | Resultado destacado |
|---|---|---|
| 1 | Red corporativa con OSPF y diagnóstico de fallas | Caminos de OSPF verificados con `tracert` contra los calculados a mano |
| 2 | Tres radioenlaces punto a punto de 5 GHz | **Nota 100/100** |
| 3 | Red de sensores LoRaWAN para alerta temprana de incendios | Latencia de alarma ≈ 2,7 s en el peor nodo (requisito < 30 s) |

---

## Tarea 1 · Internetworking: red corporativa con OSPF

- **Topología redundante** de seis routers Cisco 2911: núcleo en triángulo Gigabit (R1–R2–R6), enlaces seriales a las sedes y al menos dos caminos independientes hacia el Centro de Datos y hacia cada sede.
- **Direccionamiento jerárquico** sobre 10.0.0.0/8: un /16 por sede (10.X.0.0/16) para poder crecer y resumir rutas, y enlaces de tránsito /30 desde 10.255.0.0/16.
- **Servicios en el Centro de Datos:** DNS con registros para `www`, `ftp` y `dns.redandina.cl`, servidor Web y servidor FTP, accesibles desde todas las sedes.
- **Predicción manual de caminos** con el costo OSPF antes de activarlo, y explicación del forwarding salto a salto (Longest Prefix Match, TTL, ARP, reencapsulación).
- **Transporte:** análisis del three-way handshake de TCP y de DNS sobre UDP en modo simulación. Se observó la pérdida real de un datagrama DNS durante la resolución ARP, recuperada por el reintento de la aplicación y no por UDP.
- **OSPF** (proceso 1, área 0, LAN pasivas): lectura de la LSDB, cálculo SPF desde R1 e identificación de rutas ECMP.

**Diagnóstico de fallas** (método predecir → ejecutar → observar → explicar):

| Escenario | Qué pasó |
|---|---|
| Caída del enlace R1–R2 | OSPF reconverge y el Centro de Datos se alcanza por R1–R6–R2 (costo 3) |
| Caída completa de R6 | La sede Sur pasa a R1–R2–R4–R5 (costo 130). R6 resultó ser un punto único de falla de los caminos alternativos |
| Anuncio OSPF mal escrito en R4 | La LAN Centro queda inalcanzable aunque todas las interfaces están up/up. Se diagnosticó en la LSA de router de R4 |

**Caminos elegidos por OSPF:**

| Comunicación | Camino | Costo | Alternativo |
|---|---|---|---|
| PC Casa Matriz → Servidor Web | R1 → R2 | 2 | R1–R6–R2 (3) |
| PC Casa Matriz → PC Sur | R1 → R6 → R5 | 66 | R1–R2–R4–R5 (130) |
| R1 → LAN Centro | R1 → R2 → R4 | 66 | R1–R6–R2–R4 (67) |

**Mejoras propuestas:** OSPF multiárea con resumen por sede, enlace R3–R2 para eliminar el punto único de falla, ajuste de `auto-cost reference-bandwidth` y segunda salida a Internet.

<details>
<summary>Extracto de configuración de R1</summary>

```
hostname R1
interface g0/0
 description LAN Casa Matriz
 ip address 10.1.10.1 255.255.255.0
 no shutdown
interface g0/1
 description a R2
 ip address 10.255.0.1 255.255.255.252
 no shutdown
interface s0/3/0
 description a R3
 ip address 10.255.0.13 255.255.255.252
 clock rate 2000000
 no shutdown
!
router ospf 1
 router-id 1.1.1.1
 passive-interface g0/0
 network 10.1.10.0 0.0.0.255 area 0
 network 10.255.0.0 0.0.0.3 area 0
 network 10.255.0.4 0.0.0.3 area 0
 network 10.255.0.12 0.0.0.3 area 0
```
</details>

---

## Tarea 2 · Tres radioenlaces punto a punto de 5 GHz (100/100)

Se conectaron las sedes Norte, Centro y Sur con instalaciones remotas en la Región de Valparaíso (caso académico):

| Enlace | Comuna | Distancia | Demanda | Uso |
|---|---|---|---|---|
| 1 | San Felipe (urbano) | 1,65 km | 12 Mb/s | Cámaras y alarmas |
| 2 | Quilpué (mixto) | 2,63 km | 7 Mb/s | Monitoreo, cámara IP y telemetría |
| 3 | Casablanca (periférico) | 4,28 km | 3 Mb/s | Telemetría y seguridad |

- **Caracterización del terreno:** perfiles de elevación en Google Earth Pro y modelo de obstáculos.
- **Equipo:** Ubiquiti NanoBeam 5AC Gen2 (antena de 19 dBi, Gigabit), justificado frente al TP-Link CPE510.
- **Norma SUBTEL (Res. Exenta 1985/2017):** banda 5725–5850 MHz, EIRP de 30 dBm (límite de 1 W) y canales de 20 MHz no solapados (149, 157 y 161).
- **Cálculo completo** de cada enlace: pérdida en espacio libre, potencia recibida, margen, primera zona de Fresnel con abultamiento terrestre (k = 4/3), ruido térmico, SNR, límite de Shannon y modulación más alta con ≥ 12 dB de margen.
- **Integración en Packet Tracer** con OSPF y simulación de la caída de un enlace. En un puente de radio real la interfaz del router no se cae cuando falla el aire, así que se necesita monitoreo (SNMP o ping).

| Enlace | Canal | Modulación | Margen | Despeje Fresnel mín. | Capacidad útil |
|---|---|---|---|---|---|
| 1 – San Felipe | 157 (5785 MHz) | 64QAM 3/4 | 13,95 dB | 1,15 F1 | 58,5 Mb/s |
| 2 – Quilpué | 161 (5805 MHz) | 64QAM 2/3 | 15,87 dB | 1,01 F1 | 52,0 Mb/s |
| 3 – Casablanca | 149 (5745 MHz) | 16QAM 3/4 | 14,74 dB | 0,97 F1 | 39,0 Mb/s |

Ejemplo de cálculo (enlace 3):
```
FSPL = 32,45 + 20·log10(4,28) + 20·log10(5745) = 120,26 dB
Pr   = 11 + 19 − 120,26 + 19 = −71,26 dBm
M    = −71,26 − (−86) = 14,74 dB  (≥ 12 dB)
N    = −174 + 10·log10(20·10^6) + 7 = −93,99 dBm
SNR  = 22,73 dB  →  C_Shannon = 151,1 Mb/s ; C_útil = 0,5·78 = 39,0 Mb/s
```

---

## Tarea 3 · Red de sensores LoRaWAN para alerta temprana de incendios

Caso: interfaz urbano–forestal de Casablanca, con 60 nodos de temperatura, humedad y humo.

```
Nodos LoRa clase A → Gateway LoRaWAN → R7 → Radioenlace 3 → R5 → troncal OSPF → R2 → Plataforma IoT (MQTT) → brigada
```

- **Arquitectura extremo a extremo:** LoRa con plan AU915-928 y AES-128, gateway al servidor de red por UDP 1700 y servidor a aplicación por **MQTT sobre TLS**.
- **Comparación tecnológica** LoRaWAN vs malla IEEE 802.15.4 vs NB-IoT.
- **Tráfico:** ≈ 487 b/s promedio y 144 kb/s de pico en el backhaul, menos del 0,4 % del radioenlace. El recurso crítico es la energía del nodo, no la capacidad.
- **Presupuesto de enlace LoRa**, elección del spreading factor mínimo con ≥ 10 dB de margen, análisis de ADR y dwell time de AU915, y cumplimiento SUBTEL.
- **Energía y vida útil** de cada nodo. Para el nodo crítico N3 (SF12, 2,04 años) se propuso montar la radio del gateway en el mástil: pasa a SF11 y a **3,51 años**.
- **Seguridad:** tabla de amenazas, mecanismos de LoRaWAN (OTAA, claves de sesión, MIC) y una **ACL extendida** en R7 verificada con contadores.
- **Continuidad:** análisis de la caída del radioenlace y propuesta de respaldo 4G/LTE con mayor costo OSPF.

| Nodo | Distancia | SF | Margen | Vida útil | Decisión |
|---|---|---|---|---|---|
| N1 | 1,0 km | SF7 | 16,33 dB | 21,08 años* | Cumple |
| N2 | 2,0 km | SF9 | 11,31 dB | 10,83 años* | Cumple |
| N3 | 3,5 km | SF12 | 11,45 dB | 2,04 años | Con SF11: 3,51 años |

\* Valores teóricos: la autodescarga y el envejecimiento de las pilas limitan la vida real.

```
ip access-list extended GW-LORA-SOLO-IOT
 remark Gateway LoRaWAN solo hacia Plataforma IoT
 permit ip 10.5.30.0 0.0.0.15 host 10.2.10.40
 deny   ip 10.5.30.0 0.0.0.15 any
interface GigabitEthernet0/2
 ip access-group GW-LORA-SOLO-IOT in
```

---

## Qué aprendí

- **Internetworking:** TCP y UDP, forwarding con Longest Prefix Match, RIP vs OSPF, ECMP, convergencia y diagnóstico estructurado.
- **Redes inalámbricas:** presupuesto de enlace, zona de Fresnel, ruido, SNR, Shannon, modulación adaptativa y regulación SUBTEL.
- **Redes de sensores:** topologías, consumo y vida útil, protocolos MAC para WSN, RPL, 6LoWPAN, LoRaWAN, CoAP y MQTT.
- **Seguridad física y disponibilidad:** análisis de riesgo (ALE), defensa en profundidad, UPS y redundancia N+1/2N, disponibilidad con MTBF/MTTR y continuidad (RTO/RPO).

## Archivos

Los archivos de Cisco Packet Tracer (`.pkt`), las planillas de cálculo y las capturas de cada tarea se agregarán en esta carpeta. Para abrir los `.pkt` se necesita Cisco Packet Tracer 9.0.1 o superior.

---

*Trabajo académico en equipo de Cristóbal Soto, Alonso Venegas y Pablo Medina. Los sitios y coordenadas son de un caso de estudio del curso, no de instalaciones reales. No se incluye material del profesor (enunciados ni presentaciones).*
