# Fundamentos de Redes — Laboratorios 11 al 15

**Área:** Redes informáticas y fundamentos de ciberseguridad  
**Entorno:** Kali Linux en VirtualBox sobre macOS  
**Nivel:** Principiante  
**Modalidad:** Laboratorios prácticos educativos

## Objetivo general

Comprender los principios básicos de comunicación en redes informáticas mediante la identificación de interfaces, direcciones IP, rutas, subredes, direcciones MAC y servicios de resolución y configuración de red.

Los laboratorios se realizaron en un entorno virtual propio, utilizando herramientas de consulta y diagnóstico de Linux.

---

## Laboratorio 11 — Interfaces y direcciones IP

### Objetivo

Identificar las interfaces de red de Kali Linux, consultar sus rutas y comprobar la comunicación interna del sistema.

### Comandos utilizados

```bash
ip -br addr
ip route
ping -c 4 127.0.0.1
```

### Resultados observados

Interfaces identificadas:

- `lo`: interfaz de loopback, con IPv4 `127.0.0.1/8`.
- `eth0`: interfaz virtual activa, con IPv4 `10.0.2.15/24`.
- También se observaron direcciones IPv6.

Ruta predeterminada:

```text
default via 10.0.2.2 dev eth0 proto dhcp src 10.0.2.15 metric 100
```

Prueba de loopback:

- Paquetes enviados: 4.
- Paquetes recibidos: 4.
- Pérdida de paquetes: 0 %.
- Latencia promedio: 0.042 ms.

### Aprendizaje

Una dirección IP identifica una interfaz dentro de una red IP y permite dirigir tráfico hacia ella.

Comprendí que Kali Linux y macOS pueden tener direcciones de red diferentes porque VirtualBox proporciona interfaces virtuales a la máquina invitada.

---

## Laboratorio 12 — Direcciones públicas, privadas y conectividad

### Objetivo

Comprobar la conectividad hacia el gateway virtual, una dirección IP pública y un nombre de dominio.

### Comandos utilizados

```bash
ping -c 4 10.0.2.2
ping -c 4 8.8.8.8
ping -c 4 google.com
```

### Resultados observados

| Destino | Paquetes recibidos | Pérdida | Latencia promedio |
|---|---:|---:|---:|
| 10.0.2.2 | 4/4 | 0 % | 0.450 ms |
| 8.8.8.8 | 4/4 | 0 % | 12.114 ms |
| google.com | 4/4 | 0 % | 7.656 ms |

Durante la prueba, `google.com` resolvió a la dirección IPv4 `142.251.132.174`.

### Aprendizaje

La dirección `10.0.2.15` pertenece al espacio privado `10.0.0.0/8`.

Aprendí que `ping` permite comprobar si un destino responde a solicitudes ICMP y medir el tiempo de ida y vuelta.

Una respuesta exitosa no demuestra que todos los servicios del destino funcionen ni que el servidor sea seguro. Asimismo, la ausencia de respuesta ICMP no demuestra necesariamente que el destino esté apagado.

---

## Laboratorio 13 — Subredes y enrutamiento

### Objetivo

Interpretar el prefijo IPv4 y comprender las diferencias entre alcanzar un destino dentro de la subred y otro fuera de ella.

### Comandos utilizados

```bash
ip -4 addr show eth0
ip -4 route
ip route get 10.0.2.2
ip route get 8.8.8.8
```

### Resultados observados

La interfaz `eth0` presentó:

```text
inet 10.0.2.15/24 brd 10.0.2.255 scope global dynamic noprefixroute eth0
```

Consulta hacia el gateway:

```text
10.0.2.2 dev eth0 src 10.0.2.15 uid 1000
```

Consulta hacia una IP pública:

```text
8.8.8.8 via 10.0.2.2 dev eth0 src 10.0.2.15 uid 1000
```

### Datos de la subred

| Elemento | Valor |
|---|---|
| Dirección de red | 10.0.2.0 |
| Prefijo | /24 |
| Máscara | 255.255.255.0 |
| Primer host utilizable convencional | 10.0.2.1 |
| Último host utilizable convencional | 10.0.2.254 |
| Broadcast IPv4 | 10.0.2.255 |
| Gateway configurado | 10.0.2.2 |
| Dirección de Kali | 10.0.2.15 |

### Aprendizaje

En una subred IPv4 `/24`, los primeros 24 bits corresponden al identificador de red y quedan 8 bits para las direcciones dentro de ella.

Aprendí a diferenciar una ruta directamente conectada de una ruta que utiliza un gateway, identificado mediante la palabra `via`.

También corregí una confusión inicial: la dirección del gateway no marca el comienzo de la subred.

---

## Laboratorio 14 — Router, switch, gateway y direcciones MAC

### Objetivo

Identificar la dirección MAC de una interfaz y explorar la tabla de vecinos y las decisiones de enrutamiento.

### Comandos utilizados

```bash
ip link show eth0
ip neigh
ip route get 10.0.2.2
ip route get 8.8.8.8
tracepath 8.8.8.8
```

### Resultados observados

La interfaz `eth0` mostró una dirección MAC con prefijo `08:00:27`, característico de adaptadores de VirtualBox.

La tabla de vecinos mostró entradas IPv6:

```text
fd17:625c:f037:2::2 dev eth0 lladdr 52:54:00:12:35:00 router STALE
fe80::2 dev eth0 lladdr 52:54:00:12:35:00 router STALE
```

Estas entradas relacionan direcciones IPv6 con una dirección MAC del vecino.

El estado `STALE` indica que la información del vecino existe, pero su alcanzabilidad no ha sido confirmada recientemente.

### Dificultad encontrada

Al intentar ejecutar `tracepath`, el sistema informó que el comando no estaba instalado.

No se realizó ninguna instalación ni se modificó la configuración del sistema.

### Aprendizaje

- Un switch Ethernet tradicional reenvía tramas dentro de una red de enlace utilizando direcciones MAC.
- Un router reenvía paquetes entre redes IP.
- Una puerta de enlace predeterminada actúa como siguiente salto hacia destinos que no cuentan con una ruta más específica.

Aprendí que la falta de una herramienta instalada no significa necesariamente que exista un fallo de conectividad.

---

## Laboratorio 15 — DNS y DHCP

### Objetivo

Consultar los servidores DNS configurados, resolver un nombre de dominio y reconocer los parámetros de red de Kali Linux.

### Comandos utilizados

```bash
cat /etc/resolv.conf
getent ahostsv4 google.com
nmcli -f GENERAL.DEVICE,IP4.ADDRESS,IP4.GATEWAY,IP4.DNS device show eth0
```

### Resultados observados

El archivo `/etc/resolv.conf` mostró:

```text
# Generated by NetworkManager
search lan
nameserver 8.8.8.8
nameserver 8.8.4.4
nameserver fd17:625c:f037:2::3
```

La consulta del dominio produjo:

```text
142.251.132.174 STREAM google.com
142.251.132.174 DGRAM
142.251.132.174 RAW
```

Las tres entradas corresponden a la misma dirección IPv4 y diferentes tipos de socket; no representan tres direcciones IP distintas.

NetworkManager mostró:

```text
GENERAL.DEVICE:  eth0
IP4.ADDRESS[1]:  10.0.2.15/24
IP4.GATEWAY:     10.0.2.2
IP4.DNS[1]:      8.8.8.8
IP4.DNS[2]:      8.8.4.4
```

### Aprendizaje

**DNS (Domain Name System)** permite resolver nombres de dominio y consultar registros asociados a ellos.

**DHCP (Dynamic Host Configuration Protocol)** permite obtener automáticamente parámetros de configuración de red, como dirección IP, máscara, puerta de enlace y servidores DNS.

El resultado `proto dhcp` observado en la tabla de rutas indica que la ruta fue obtenida mediante DHCP.

No se capturó directamente el intercambio de mensajes DHCP.

### Diagnóstico de seguridad

Se planteó un escenario en el que un usuario podía conectarse mediante una dirección IP, pero no podía resolver un nombre de dominio.

La primera hipótesis de investigación fue un posible problema de resolución DNS.

Este diagnóstico requeriría pruebas adicionales antes de confirmar la causa.

---

## Aplicaciones en ciberseguridad

Estos conocimientos son útiles para:

1. Interpretar direcciones IP presentes en registros de seguridad.
2. Diferenciar redes privadas y destinos públicos.
3. Comprender por dónde circula el tráfico entre redes.
4. Investigar fallos de conectividad y resolución de nombres.
5. Reconocer parámetros de red importantes para proteger servidores y aplicaciones.
6. Preparar el aprendizaje de firewalls, monitoreo de tráfico y redes en plataformas cloud.

## Principales competencias desarrolladas

- Uso de herramientas de diagnóstico de red en Linux.
- Identificación de interfaces IPv4 e IPv6.
- Interpretación básica de subredes.
- Reconocimiento de gateways y tablas de rutas.
- Comprobación de conectividad mediante ICMP.
- Identificación de direcciones MAC y vecinos.
- Consulta de servidores DNS.
- Resolución de nombres de dominio.
- Comprensión introductoria de DHCP.

## Conclusión

Los laboratorios 11 al 15 permitieron establecer una base práctica de redes informáticas.

Las actividades facilitaron la comprensión del direccionamiento, la conectividad, el enrutamiento y los servicios DNS y DHCP en una máquina virtual Kali Linux.

Estos conocimientos serán utilizados en los siguientes módulos de redes, seguridad defensiva y Cloud Security.

**Nota:** todas las actividades se realizaron con fines educativos, en un entorno controlado. Las direcciones corresponden a resultados observados durante los laboratorios y pueden cambiar en futuras sesiones.
