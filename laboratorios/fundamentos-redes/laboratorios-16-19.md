# Fundamentos de Redes — Laboratorios 16 al 19

**Portafolio de Ciberseguridad | Formación práctica con Kali Linux**

**Entorno:** Kali Linux en VirtualBox sobre macOS  
**Área:** Redes y fundamentos de ciberseguridad  
**Nivel:** Inicial  
**Estado:** Laboratorios 16–19 completados

---

## Objetivo

Comprender el funcionamiento de los modelos de red, los protocolos TCP y UDP, los puertos de comunicación y las herramientas utilizadas para observar conexiones y analizar paquetes.

Las prácticas fueron realizadas en una máquina virtual Kali Linux, utilizando comandos de diagnóstico, un servidor HTTP local y Wireshark.

## Laboratorio 16 — Modelos OSI y TCP/IP

### Objetivo

Relacionar los protocolos y herramientas de Linux con las distintas capas de comunicación de red.

### Herramientas y comandos

```bash
getent ahostsv4 example.com
ss -tn
ip route get 1.1.1.1
ip link show eth0
```

### Resultados obtenidos

**Resolución DNS**

El dominio `example.com` devolvió dos direcciones IPv4:

```text
104.20.23.154
172.66.147.243
```

Cada dirección apareció asociada a entradas `STREAM`, `DGRAM` y `RAW`. Estas entradas corresponden a distintos tipos de socket y no representan conexiones activas.

**Consulta de sockets TCP**

```bash
ss -tn
```

El comando mostró únicamente los encabezados, sin sockets TCP que coincidieran con la consulta en ese momento.

**Consulta de enrutamiento**

```text
1.1.1.1 via 10.0.2.2 dev eth0 src 10.0.2.15 uid 1000
    cache
```

La consulta permitió identificar que Kali utilizaría la puerta de enlace `10.0.2.2` y la interfaz `eth0` para enviar tráfico hacia esa dirección.

**Dirección MAC**

```text
link/ether 08:00:27:c3:fb:76
```

### Relación con el modelo OSI

| Elemento | Capa OSI |
|---|---|
| DNS | 7 — Aplicación |
| TCP y UDP | 4 — Transporte |
| IP y enrutamiento | 3 — Red |
| Ethernet y MAC | 2 — Enlace de datos |

### Aprendizaje

Comprendí que la capa de red se ocupa del direccionamiento y enrutamiento IP, mientras que la capa de transporte permite la comunicación entre procesos mediante protocolos como TCP y UDP.

---

## Laboratorio 17 — TCP, UDP y puertos

### Objetivo

Comprender cómo funciona una comunicación cliente-servidor y cómo identificar servicios TCP en escucha.

### Creación de un servidor HTTP local

En la primera terminal se ejecutó:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Este comando inició un servidor HTTP local de Python, escuchando en el puerto TCP `8000`.

### Identificación del servicio

Desde una segunda terminal:

```bash
ss -ltn
```

Resultado observado:

```text
State   Recv-Q   Send-Q   Local Address:Port   Peer Address:Port
LISTEN  0        5        127.0.0.1:8000        0.0.0.0:*
```

El estado `LISTEN` confirmó que un proceso esperaba conexiones TCP en el puerto 8000.

### Solicitud HTTP

```bash
curl -I http://127.0.0.1:8000
```

Respuesta obtenida:

```text
HTTP/1.0 200 OK
Server: SimpleHTTP/0.6 Python/3.14.7
Content-type: text/html; charset=utf-8
Content-Length: 2614
```

El estado HTTP `200 OK` confirmó que el servidor procesó correctamente la solicitud.

### Consulta de UDP

```bash
ss -lun
```

La consulta mostró únicamente los encabezados y ningún socket UDP en escucha visible.

### Finalización del servicio

El servidor se detuvo mediante `Ctrl+C`.

Posteriormente, se ejecutó:

```bash
ss -ltn | grep ':8000'
```

El comando no mostró coincidencias, lo que fue coherente con el cierre del servidor.

### Aprendizaje

- Una dirección IP identifica una interfaz de red.
- Un puerto TCP o UDP identifica un punto de comunicación utilizado por procesos o servicios.
- `127.0.0.1` representa la interfaz de loopback del propio equipo.
- El servidor Python y el cliente `curl` eran procesos diferentes ejecutándose dentro de la misma máquina virtual.
- TCP proporciona comunicación fiable y ordenada mediante mecanismos de confirmación y retransmisión.
- UDP no ofrece esas garantías por sí mismo.

---

## Laboratorio 18 — Identificación de puertos y servicios

### Objetivo

Consultar los sockets TCP en escucha y aplicar filtros de texto para identificar puertos específicos.

### Comandos utilizados

```bash
ss -ltn

ss -ltn | grep -E ':(22|80|443|8000)[[:space:]]'

ss -ltnp

ss -ltn | grep ':8000'
```

### Resultados obtenidos

**Consulta general**

```bash
ss -ltn
```

Mostró únicamente los encabezados, sin sockets TCP en escucha.

**Filtrado de puertos**

```bash
ss -ltn | grep -E ':(22|80|443|8000)[[:space:]]'
```

No se encontraron coincidencias.

**Consulta de procesos asociados**

```bash
ss -ltnp
```

No se encontraron sockets en escucha ni procesos asociados en la salida.

**Verificación del puerto 8000**

```bash
ss -ltn | grep ':8000'
```

No aparecieron resultados.

### Aprendizaje sobre tuberías

El símbolo `|` permite enviar la salida estándar de un comando a la entrada estándar de otro.

Ejemplo:

```bash
ss -ltn | grep ':8000'
```

En este caso, `ss -ltn` genera información sobre sockets TCP en escucha y `grep` filtra las líneas que contienen `:8000`.

Cuando no existen coincidencias, `grep` normalmente no imprime ninguna línea.

### Aplicación en ciberseguridad

Consultar servicios en escucha puede ayudar a identificar servicios innecesarios y revisar la superficie de ataque de un sistema.

Sin embargo, un puerto abierto no representa automáticamente una vulnerabilidad. Es necesario evaluar el servicio, su configuración, su exposición y las medidas de seguridad existentes.

---

## Laboratorio 19 — Primera captura con Wireshark

### Objetivo

Observar una comunicación TCP/HTTP local y diferenciar el análisis de paquetes de la consulta de sockets del sistema operativo.

### Comprobación de herramientas

```bash
command -v wireshark
command -v dumpcap
ip -br addr
```

Resultados:

```text
/usr/bin/wireshark
/usr/bin/dumpcap
```

Interfaces identificadas:

```text
lo     UNKNOWN  127.0.0.1/8 ::1/128
eth0   UP       10.0.2.15/24
```

La interfaz `eth0` también tenía direcciones IPv6 configuradas.

### Preparación de la captura

Se seleccionó la interfaz `lo` para observar la comunicación dentro de la propia máquina virtual.

El tráfico de prueba se generó mediante un servidor HTTP local:

```bash
cd /tmp
python3 -m http.server 8000 --bind 127.0.0.1
```

Desde otra terminal se ejecutó:

```bash
curl -I http://127.0.0.1:8000/
```

### Filtro de visualización

```text
tcp.port == 8000
```

Este filtro permite mostrar los paquetes capturados cuyos puertos TCP de origen o destino coincidan con `8000`.

### Resultados observados

En Wireshark se identificaron paquetes de los protocolos:

- TCP.
- HTTP.

Las direcciones IP de origen y destino fueron:

```text
127.0.0.1
```

Esto ocurrió porque cliente y servidor se encontraban en el mismo Kali Linux y la comunicación utilizó la interfaz de loopback.

### Identificación de los extremos

En la conexión analizada se observaron los siguientes valores:

| Elemento | Dirección IP | Puerto TCP |
|---|---|---|
| Cliente `curl` | 127.0.0.1 | 47026 |
| Servidor Python | 127.0.0.1 | 8000 |

El puerto `47026` fue un puerto temporal utilizado por el cliente durante esa conexión.

El puerto `8000` correspondió al servicio HTTP local.

En los paquetes enviados desde el cliente hacia el servidor, los valores de origen y destino fueron:

```text
Origen:  127.0.0.1:47026
Destino: 127.0.0.1:8000
```

En los paquetes de respuesta del servidor, los extremos se invirtieron.

### Diferencia entre ss y Wireshark

**`ss -ltn`** consulta los sockets TCP en estado de escucha que conoce el sistema operativo.

**Wireshark** permite capturar y analizar paquetes de las interfaces seleccionadas, mostrando datos como protocolos, direcciones, puertos e indicadores de control.

La primera herramienta ayuda a responder qué servicios están esperando conexiones. La segunda permite estudiar cómo ocurre la comunicación a nivel de paquetes.

### Aprendizaje

- Identificación de la interfaz de loopback.
- Captura inicial de tráfico TCP y HTTP.
- Diferenciación entre IP y puerto.
- Reconocimiento de puertos temporales utilizados por clientes.
- Uso de filtros de visualización en Wireshark.
- Comprensión de las diferencias entre consulta de sockets y captura de paquetes.

---

## Dificultades encontradas y soluciones

| Dificultad | Aprendizaje obtenido |
|---|---|
| Confusión entre IP y puerto | La IP identifica una interfaz y el puerto identifica un extremo de comunicación |
| Confusión entre puerto físico y lógico | Los puertos TCP/UDP son números lógicos, diferentes de los conectores Ethernet |
| Interpretación de una salida vacía de `ss` | No encontrar sockets TCP en escucha no implica ausencia de conectividad de red |
| Uso inicial de `grep` | Una tubería permite filtrar información producida por otros comandos |
| Diferencia entre `ss` y Wireshark | Uno consulta el estado de sockets; el otro analiza paquetes capturados |

## Aplicaciones de estos conocimientos en un SOC

Los conceptos practicados pueden utilizarse como fundamentos para:

- Interpretar direcciones IP y puertos presentes en registros de seguridad.
- Comprender conexiones entre clientes y servidores.
- Identificar servicios TCP en escucha.
- Analizar capturas de tráfico de red.
- Investigar fallos de conectividad y disponibilidad de servicios.
- Reconocer indicadores que requieran investigaciones adicionales.

La identificación de tráfico inusual no constituye, por sí sola, evidencia de una actividad maliciosa. Es necesario analizar el contexto.

## Conclusión

Los laboratorios 16 al 19 permitieron fortalecer conocimientos sobre los modelos OSI y TCP/IP, protocolos de transporte, servicios de red y análisis inicial de tráfico.

Mediante un servidor HTTP local, herramientas de Linux y Wireshark, fue posible observar una comunicación cliente-servidor e identificar las direcciones IP y los puertos utilizados.

Estas prácticas constituyen una base para continuar con el análisis de conexiones TCP, protocolos de aplicación y seguridad defensiva.

---

**Próxima práctica:** Laboratorio 20 — Análisis del establecimiento de conexiones TCP mediante SYN, SYN-ACK y ACK.

**Nota:** Prácticas realizadas con fines educativos en un entorno virtual controlado. Los resultados corresponden a observaciones de laboratorio y no representan experiencia laboral profesional en un SOC.

### Evidencia visual — Tráfico TCP/HTTP

La captura muestra una comunicación local sobre la interfaz
`lo` (`127.0.0.1`), filtrada mediante `tcp.port == 8000`.

Se identificaron el puerto temporal del cliente `53448`,
el puerto del servidor `8000`, el establecimiento de conexión
TCP mediante SYN, SYN-ACK y ACK, y el intercambio HTTP
HEAD / 200 OK.

![Captura de Wireshark — Laboratorio 19](evidencias/laboratorio-19-wireshark-tcp-http.png)
