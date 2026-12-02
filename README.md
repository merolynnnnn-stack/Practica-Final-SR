
# Laboratorio M3: GRE sobre IPsec con enrutamiento dinámico

## Video demostrativo

**Enlace del video:** Pendiente de publicación.

---

## Datos del estudiante

| Información | Detalle |
|---|---|
| Institución | Instituto Tecnológico de las Américas (ITLA) |
| Estudiante | Merolyn Mejía Abreu |
| Matrícula | 2025-0827 |
| Carrera | Seguridad Informática |
| Actividad | Práctica Final |
| Entorno de simulación | GNS3 |

---

## Índice

1. [Introducción](#1-introducción)
2. [Objetivos](#2-objetivos)
3. [Herramientas utilizadas](#3-herramientas-utilizadas)
4. [Topología de red](#4-topología-de-red)
5. [Tabla de direccionamiento IP](#5-tabla-de-direccionamiento-ip)
6. [Configuración básica y conectividad](#6-configuración-básica-y-conectividad)
7. [Configuración de VLAN y Router-on-a-stick](#7-configuración-de-vlan-y-router-on-a-stick)
8. [Configuración del servicio DHCP](#8-configuración-del-servicio-dhcp)
9. [Conectividad pública NAT y rutas por defecto](#9-conectividad-pública-nat-y-rutas-por-defecto)
10. [Implementación del túnel GRE](#10-implementación-del-túnel-gre)
11. [Protección del túnel mediante IPsec](#11-protección-del-túnel-mediante-ipsec)
12. [Enrutamiento dinámico OSPF autenticado](#12-enrutamiento-dinámico-ospf-autenticado)
13. [Pruebas de caída y recuperación](#13-pruebas-de-caída-y-recuperación)
14. [Archivos de configuración](#14-archivos-de-configuración)
15. [Resultados obtenidos](#15-resultados-obtenidos)
16. [Conclusión](#16-conclusión)

---

## 1. Introducción

La comunicación segura entre diferentes sedes constituye una necesidad importante para las organizaciones que requieren intercambiar información a través de redes externas.

En este laboratorio se implementó una infraestructura de red compuesta por dos sedes interconectadas mediante un proveedor de servicios de Internet simulado. 
Para establecer la comunicación entre las redes privadas se utilizó un túnel GRE protegido mediante IPsec, acompañado del protocolo de enrutamiento dinámico OSPF con autenticación.

GRE permite transportar diferentes tipos de tráfico a través de un túnel lógico, mientras que IPsec proporciona mecanismos de cifrado, autenticación e integridad. Por su parte, 
OSPF permite intercambiar información de enrutamiento y actualizar las rutas automáticamente ante cambios en la disponibilidad del túnel.

La infraestructura fue desarrollada en GNS3, utilizando un esquema de direccionamiento basado en la matrícula 2025-0827.

---

## 2. Objetivos

### Objetivo general

Implementar una comunicación segura entre dos sedes mediante un túnel GRE protegido con IPsec y enrutamiento dinámico OSPF autenticado.

### Objetivos específicos

- Diseñar una topología de red utilizando direccionamiento basado en la matrícula del estudiante.
- Implementar VLAN y Router-on-a-stick para segmentar la red de la sede A.
- Configurar DHCP para la asignación automática de direcciones IP.
- Implementar NAT y rutas por defecto en ambas sedes.
- Establecer un túnel GRE entre los routers de las sedes.
- Ajustar los valores de MTU y MSS para reducir problemas de fragmentación.
- Proteger el tráfico GRE mediante un perfil IPsec.
- Verificar el cifrado del tráfico utilizando Wireshark.
- Implementar OSPF con autenticación sobre el túnel.
- Comprobar la desaparición y recuperación automática de las rutas dinámicas ante una interrupción.

---

## 3. Herramientas utilizadas

| Herramienta | Función |
|---|---|
| GNS3 | Diseño y simulación de la infraestructura de red. |
| GNS3 VM | Ejecución de los dispositivos virtualizados. |
| VMware Workstation | Virtualización de GNS3 VM. |
| Cisco 7200 | Configuración de enrutamiento, GRE, IPsec, NAT y OSPF. |
| Cisco IOSvL2 | Configuración de VLAN y enlaces troncales. |
| VPCS | Simulación de las computadoras finales. |
| PuTTY | Acceso a las consolas de los dispositivos. |
| Wireshark | Captura y análisis del tráfico de red. |
| GitHub | Almacenamiento de configuraciones, evidencias y documentación. |

---

## 4. Topología de red

La infraestructura está compuesta por dos sedes empresariales conectadas mediante un router que representa un proveedor de servicios de Internet.

### Dispositivos utilizados

| Dispositivo | Función |
|---|---|
| R1-ISP-0827 | Proveedor de servicios de Internet simulado. |
| R2-SEDE-A-0827 | Router principal de la sede A. |
| R3-SEDE-B-0827 | Router principal de la sede B. |
| SW1-0827 | Switch de acceso de la sede A. |
| PC1-VLAN10 | Computadora perteneciente a la VLAN 10. |
| PC2-VLAN20 | Computadora perteneciente a la VLAN 20. |
| PC3-SEDE-B | Computadora de la sede B. |

### Diagrama de la infraestructura

![Topología de red](Imagenes/image1.png)

La sede A cuenta con dos redes segmentadas mediante VLAN, mientras que la sede B dispone de una red LAN independiente.

Ambas sedes utilizan un túnel GRE protegido mediante IPsec para intercambiar tráfico privado a través del ISP simulado.

El ISP no participa en el protocolo OSPF ni posee rutas hacia las redes privadas de las sedes.

---

## 5. Tabla de direccionamiento IP

El direccionamiento privado fue diseñado utilizando los números correspondientes a la matrícula 2025-0827, obteniendo como red base 10.8.27.0/24.

### Redes utilizadas

| Segmento | Dirección de red | Máscara |
|---|---|---|
| VLAN 10 | 10.8.27.0/26 | 255.255.255.192 |
| VLAN 20 | 10.8.27.64/26 | 255.255.255.192 |
| LAN sede B | 10.8.27.128/26 | 255.255.255.192 |
| Túnel GRE | 10.8.27.192/30 | 255.255.255.252 |
| WAN sede A | 203.0.113.8/30 | 255.255.255.252 |
| WAN sede B | 198.51.100.24/30 | 255.255.255.252 |

Las direcciones WAN pertenecen a rangos reservados para documentación y fueron utilizadas para representar direcciones públicas dentro del entorno simulado.

### Direccionamiento de dispositivos

| Dispositivo | Interfaz | Dirección IP | Máscara | Gateway |
|---|---|---|---|---|
| R1-ISP | Fa0/0 | 203.0.113.9 | /30 | N/A |
| R1-ISP | Fa1/0 | 198.51.100.25 | /30 | N/A |
| R2-SEDE-A | Fa0/0 | 203.0.113.10 | /30 | 203.0.113.9 |
| R2-SEDE-A | Fa1/0.10 | 10.8.27.1 | /26 | N/A |
| R2-SEDE-A | Fa1/0.20 | 10.8.27.65 | /26 | N/A |
| R2-SEDE-A | Tunnel0 | 10.8.27.193 | /30 | N/A |
| R3-SEDE-B | Fa0/0 | 198.51.100.26 | /30 | 198.51.100.25 |
| R3-SEDE-B | Fa1/0 | 10.8.27.129 | /26 | N/A |
| R3-SEDE-B | Tunnel0 | 10.8.27.194 | /30 | N/A |
| PC1-VLAN10 | Ethernet0 | 10.8.27.11 | /26 | 10.8.27.1 |
| PC2-VLAN20 | Ethernet0 | 10.8.27.75 | /26 | 10.8.27.65 |
| PC3-SEDE-B | Ethernet0 | 10.8.27.130 | /26 | 10.8.27.129 |

Las direcciones de PC1 y PC2 corresponden a las asignaciones obtenidas mediante DHCP durante las pruebas. PC3 utiliza direccionamiento estático.

---

## 6. Configuración básica y conectividad

Inicialmente se configuraron los nombres de los dispositivos, las direcciones IP de las interfaces y la activación de los enlaces físicos.

Los nombres de los dispositivos de red incorporan los últimos cuatro dígitos de la matrícula para identificar la infraestructura.

### 6.1. Direccionamiento del router ISP

Se configuraron las interfaces FastEthernet0/0 y FastEthernet1/0 para establecer la comunicación con las dos sedes.

Comando de verificación:

```cisco
show ip interface brief
```

![Direccionamiento del router ISP](Imagenes/image2.png)

Las interfaces se encuentran en estado up/up.

### 6.2. Direccionamiento del router de la sede A

Se configuró la interfaz WAN, las subinterfaces correspondientes a las VLAN 10 y 20 y la interfaz lógica Tunnel0.

```cisco
show ip interface brief
```

![Direccionamiento del router R2](Imagenes/image3.png)

La interfaz física FastEthernet1/0 no posee una dirección IP propia, debido a que se utiliza para transportar las VLAN mediante subinterfaces.

### 6.3. Direccionamiento del router de la sede B

Se configuraron las interfaces WAN, LAN y Tunnel0.

```cisco
show ip interface brief
```

![Direccionamiento del router R3](Imagenes/image4.png)

Todas las interfaces necesarias se encuentran operativas.

### 6.4. Direccionamiento de PC1

La computadora PC1 obtuvo automáticamente su dirección IP mediante DHCP.

```bash
show ip
```

![Direccionamiento PC1](Imagenes/image5.png)

### 6.5. Direccionamiento de PC2

La computadora PC2 recibió una dirección perteneciente a la red de la VLAN 20.

```bash
show ip
```

![Direccionamiento PC2](Imagenes/image6.png)

### 6.6. Direccionamiento de PC3

La computadora de la sede B fue configurada con direccionamiento estático.

```bash
show ip
```

![Direccionamiento PC3](Imagenes/image7.png)

### 6.7. Pruebas de conectividad básica

Se realizaron pruebas ICMP desde cada computadora hacia su puerta de enlace predeterminada.

**PC1:**

```bash
ping 10.8.27.1
```

**PC2:**

```bash
ping 10.8.27.65
```

**PC3:**

```bash
ping 10.8.27.129
```

![Conectividad básica](Imagenes/image8.png)

Las tres computadoras obtuvieron respuestas satisfactorias, confirmando el funcionamiento de sus respectivas redes locales.

---

## 7. Configuración de VLAN y Router-on-a-stick

Para segmentar la red de la sede A se implementaron dos VLAN independientes.

### 7.1. Configuración de VLAN

| VLAN | Nombre | Puerto | Red |
|---|---|---|---|
| 10 | VLAN10 | Gi0/1 | 10.8.27.0/26 |
| 20 | VLAN20 | Gi0/2 | 10.8.27.64/26 |

Comando de verificación:

```cisco
show vlan brief
```

![Configuración de VLAN](Imagenes/image9.png)

Se comprobó que ambas VLAN se encuentran activas y que cada puerto de acceso pertenece a la VLAN correspondiente.

### 7.2. Configuración del enlace troncal

El puerto GigabitEthernet0/0 del switch fue configurado como enlace troncal utilizando encapsulación IEEE 802.1Q.

El enlace permite transportar el tráfico de las VLAN 10 y 20 hacia el router R2.

```cisco
show interfaces trunk
```

![Configuración del enlace troncal](Imagenes/image10.png)

La evidencia confirma que el puerto se encuentra en estado trunking y que ambas VLAN están permitidas y en estado de reenvío.

### 7.3. Router-on-a-stick

En R2 se configuraron dos subinterfaces sobre FastEthernet1/0, permitiendo realizar el enrutamiento entre las VLAN.

| Subinterfaz | Encapsulación | Dirección IP |
|---|---|---|
| Fa1/0.10 | dot1Q 10 | 10.8.27.1/26 |
| Fa1/0.20 | dot1Q 20 | 10.8.27.65/26 |

Comandos de verificación:

```cisco
show running-config interface FastEthernet1/0.10
show running-config interface FastEthernet1/0.20
```

![Configuración Router-on-a-stick](Imagenes/image11.png)

Cada subinterfaz funciona como puerta de enlace de su respectiva VLAN.

---

## 8. Configuración del servicio DHCP

El router R2 fue configurado como servidor DHCP para proporcionar automáticamente los parámetros de red a las computadoras de la sede A.

### Parámetros de los pools DHCP

| Parámetro | VLAN 10 | VLAN 20 |
|---|---|---|
| Nombre del pool | VLAN10 | VLAN20 |
| Red | 10.8.27.0/26 | 10.8.27.64/26 |
| Gateway | 10.8.27.1 | 10.8.27.65 |
| DNS configurado | 8.8.8.8 | 8.8.8.8 |
| Primera IP disponible | 10.8.27.11 | 10.8.27.75 |

Se excluyeron las primeras diez direcciones utilizables de cada segmento para reservarlas para dispositivos de infraestructura.

Comandos de verificación:

```cisco
show ip dhcp binding
show ip dhcp pool
```

![Asignaciones DHCP](Imagenes/image12.png)

Se verificó que ambas computadoras recibieron correctamente sus direcciones IP y que las asignaciones se encuentran activas.

---

## 9. Conectividad pública NAT y rutas por defecto

### 9.1. Conectividad entre direcciones públicas

Antes de establecer la comunicación privada mediante GRE, se verificó la conectividad entre las interfaces WAN de los routers de ambas sedes.

Desde R2:

```cisco
ping 198.51.100.26
```

Desde R3:

```cisco
ping 203.0.113.10
```

![Conectividad entre direcciones públicas](Imagenes/image13.png)

Las pruebas confirmaron la comunicación entre los extremos del túnel a través del ISP simulado.

### 9.2. NAT en la sede A

Se implementó NAT con sobrecarga, también conocido como PAT, para permitir que los dispositivos de las VLAN utilicen la dirección WAN del router al comunicarse con la red externa.

Se configuraron listas de control de acceso para excluir de NAT el tráfico destinado a las redes privadas de la sede remota.

Desde PC1 y PC2:

```bash
ping 203.0.113.9
```

En R2:

```cisco
show ip nat translations
show ip nat statistics
```

![NAT sede A](Imagenes/image14.png)

Se comprobó que las direcciones privadas 10.8.27.11 y 10.8.27.75 se traducen utilizando la dirección 203.0.113.10.

### 9.3. NAT en la sede B

En R3 se implementó NAT con sobrecarga para la red LAN de la sede B.

Desde PC3:

```bash
ping 198.51.100.25
```

En R3:

```cisco
show ip nat translations
show ip nat statistics
```

![NAT sede B](Imagenes/image15.png)

Se verificó la traducción de la dirección privada 10.8.27.130 mediante la dirección WAN 198.51.100.26.

### 9.4. Rutas por defecto

Se configuró una ruta por defecto en cada router de sede para enviar el tráfico destinado a redes desconocidas hacia el ISP.

**R2:**

```cisco
ip route 0.0.0.0 0.0.0.0 203.0.113.9
```

**R3:**

```cisco
ip route 0.0.0.0 0.0.0.0 198.51.100.25
```

Comando de verificación:

```cisco
show ip route
```

![Rutas por defecto](Imagenes/image16.png)

### 9.5. Tabla de enrutamiento del ISP

El router ISP solamente conoce las redes WAN directamente conectadas.

```cisco
show ip route
```

![Tabla de enrutamiento del ISP](Imagenes/image17.png)

Se confirmó que el ISP no posee rutas hacia las redes privadas 10.8.27.0/24 ni participa en el intercambio de rutas OSPF.

Esto permite mantener el direccionamiento interno separado de la infraestructura externa.

---

## 10. Implementación del túnel GRE

GRE, o Generic Routing Encapsulation, permite encapsular paquetes y transportarlos mediante un túnel lógico entre dos dispositivos.

Se implementó un túnel punto a punto entre R2 y R3 utilizando sus respectivas direcciones WAN como extremos.

### 10.1. Parámetros del túnel

| Parámetro | R2 | R3 |
|---|---|---|
| Interfaz | Tunnel0 | Tunnel0 |
| Dirección IP | 10.8.27.193/30 | 10.8.27.194/30 |
| Origen | 203.0.113.10 | 198.51.100.26 |
| Destino | 198.51.100.26 | 203.0.113.10 |
| Modo | GRE/IP | GRE/IP |
| MTU IP | 1400 bytes | 1400 bytes |
| TCP MSS | 1360 bytes | 1360 bytes |

Comando de verificación:

```cisco
show interfaces Tunnel0
```

![Estado del túnel GRE](Imagenes/image18.png)

Se comprobó que las interfaces Tunnel0 se encuentran en estado up/up y utilizan encapsulación GRE/IP.

### 10.2. Ajuste de MTU y MSS

Debido a que GRE e IPsec agregan encabezados adicionales a los paquetes, se ajustaron los valores de MTU y MSS para reducir el riesgo de fragmentación.

```cisco
interface Tunnel0
 ip mtu 1400
 ip tcp adjust-mss 1360
```

Comandos de verificación:

```cisco
show running-config interface Tunnel0
show ip interface Tunnel0
```

![Configuración MTU y MSS](Imagenes/image19.png)

La configuración permite utilizar una MTU IP de 1400 bytes y ajustar el tamaño máximo de segmento TCP a 1360 bytes.

### 10.3. Conectividad y traceroute entre sedes

Se realizaron pruebas ICMP y traceroute para verificar el funcionamiento del túnel.

Desde PC1:

```bash
ping 10.8.27.130
trace 10.8.27.130
```

Desde PC2:

```bash
ping 10.8.27.130
```

Desde PC3:

```bash
ping 10.8.27.11
ping 10.8.27.75
trace 10.8.27.11
```

![Conectividad y traceroute GRE](Imagenes/image20.png)

Las pruebas fueron satisfactorias y permitieron comprobar que el tráfico entre las redes privadas utiliza el túnel GRE.

El traceroute desde PC1 hacia PC3 presentó el siguiente recorrido:

| Salto | Dirección IP | Dispositivo |
|---|---|---|
| 1 | 10.8.27.1 | Gateway de VLAN 10 |
| 2 | 10.8.27.194 | Extremo GRE de R3 |
| 3 | 10.8.27.130 | PC3 |

El router ISP no aparece como salto del recorrido interno debido a la encapsulación del tráfico mediante GRE.

---

## 11. Protección del túnel mediante IPsec

GRE por sí solo no proporciona cifrado. Por esta razón, se implementó IPsec para proteger la confidencialidad e integridad del tráfico intercambiado entre las sedes.

### 11.1. Parámetros de seguridad

| Parámetro | Configuración |
|---|---|
| Protocolo de negociación | IKEv1 |
| Política ISAKMP | 10 |
| Cifrado IKE | AES-256 |
| Hash IKE | SHA-256 |
| Autenticación | Clave precompartida |
| Grupo Diffie-Hellman | 14 |
| Tiempo de vida IKE | 86400 segundos |
| Transform-set | GRE-TRANSFORM |
| Cifrado ESP | AES-256 |
| Integridad ESP | HMAC-SHA-1 |
| Modo IPsec | Transporte |
| Perfil IPsec | GRE-IPSEC-0827 |

### 11.2. Aplicación del perfil IPsec

Se creó un perfil IPsec y se aplicó directamente a la interfaz Tunnel0 de ambos routers.

```cisco
crypto ipsec transform-set GRE-TRANSFORM esp-aes 256 esp-sha-hmac
 mode transport

crypto ipsec profile GRE-IPSEC-0827
 set transform-set GRE-TRANSFORM

interface Tunnel0
 tunnel protection ipsec profile GRE-IPSEC-0827
```

Comandos de verificación:

```cisco
show crypto ipsec profile
show crypto ipsec transform-set
show running-config interface Tunnel0
```

![Configuración del perfil IPsec](Imagenes/image21.png)

La evidencia confirma que el perfil IPsec se encuentra aplicado al túnel GRE, utilizando cifrado AES de 256 bits en modo transporte.

### 11.3. Verificación de asociaciones de seguridad

Se verificó el establecimiento de las asociaciones de seguridad entre ambos routers.

```cisco
show crypto isakmp sa
show crypto session
```

![Estado de ISAKMP e IPsec](Imagenes/image22.png)

El estado QM_IDLE confirma el establecimiento de la asociación IKEv1.

Asimismo, el estado UP-ACTIVE y la existencia de dos asociaciones IPsec activas confirman que el túnel dispone de una sesión de seguridad operativa.

### 11.4. Captura de tráfico cifrado en Wireshark

Se inició una captura sobre el enlace entre R1-ISP y R2-SEDE-A.

Posteriormente, se generó tráfico desde PC1 hacia PC3:

```bash
ping 10.8.27.130 -c 20
```

En Wireshark se utilizó el siguiente filtro:

```text
esp
```

![Captura de tráfico ESP y prueba ICMP](Imagenes/image23.png)

Se obtuvieron veinte respuestas ICMP exitosas mientras Wireshark mostraba paquetes ESP entre las direcciones WAN de ambas sedes.

### 11.5. Verificación del tráfico cifrado

Para comprobar que el tráfico GRE e ICMP no se encontraba expuesto directamente sobre el enlace externo, se utilizó el siguiente filtro:

```text
esp || gre || icmp || isakmp
```

![Verificación del tráfico cifrado](Imagenes/image24.png)

Durante el intercambio de datos entre las sedes se observaron paquetes ESP, sin visualizar los paquetes GRE e ICMP internos en texto claro en la evidencia presentada.

El protocolo ESP protege el contenido encapsulado, mientras que las direcciones WAN permanecen visibles para permitir el transporte de los paquetes.

### 11.6. Contadores de paquetes cifrados y descifrados

Se generó tráfico adicional entre las sedes y se consultaron los contadores de IPsec.

```cisco
show crypto ipsec sa | include encaps|encrypt|digest|decaps|decrypt|verify|errors
```

![Contadores de paquetes cifrados y descifrados](Imagenes/image31.png)

Los resultados obtenidos fueron los siguientes:

| Parámetro | R2 | R3 |
|---|---|---|
| Paquetes encapsulados | 75 | 603 |
| Paquetes cifrados | 75 | 603 |
| Paquetes descapsulados | 75 | 614 |
| Paquetes descifrados | 75 | 614 |
| Errores de envío | 0 | 0 |
| Errores de recepción | 0 | 0 |

Los contadores son acumulativos y pueden variar según el momento de consulta y las asociaciones de seguridad establecidas.

Estos resultados confirman el procesamiento satisfactorio del tráfico protegido mediante IPsec.

---

## 12. Enrutamiento dinámico OSPF autenticado

Se implementó OSPF para intercambiar automáticamente las rutas de las redes privadas de ambas sedes.

La comunicación OSPF entre los routers se realiza exclusivamente mediante la interfaz Tunnel0, protegida por IPsec.

### 12.1. Parámetros OSPF

| Parámetro | R2 | R3 |
|---|---|---|
| Process ID | 1 | 1 |
| Router ID | 2.2.2.2 | 3.3.3.3 |
| Área | 0 | 0 |
| Interfaz de vecindad | Tunnel0 | Tunnel0 |
| Tipo de red | Point-to-point | Point-to-point |
| Autenticación | Message Digest MD5 | Message Digest MD5 |
| Identificador de clave | 1 | 1 |
| Hello Interval | 10 segundos | 10 segundos |
| Dead Interval | 40 segundos | 40 segundos |

### 12.2. Redes anunciadas

**R2-SEDE-A:**

- 10.8.27.0/26
- 10.8.27.64/26
- 10.8.27.192/30

**R3-SEDE-B:**

- 10.8.27.128/26
- 10.8.27.192/30

Las redes LAN fueron incorporadas al proceso OSPF mediante la configuración directa de sus interfaces en el área 0.

### 12.3. Vecindad y autenticación OSPF

Se configuró autenticación Message Digest en la interfaz Tunnel0 de ambos routers.

Comandos de verificación:

```cisco
show ip ospf neighbor
show ip ospf interface Tunnel0
```

![Vecindad y autenticación OSPF](Imagenes/image25.png)

Se comprobó que ambos routers establecieron una vecindad en estado FULL.

La línea Message digest authentication enabled confirma que la autenticación se encuentra habilitada en el túnel.

### 12.4. Interfaces pasivas

Para evitar el establecimiento de vecindades OSPF fuera del túnel, se configuraron las interfaces como pasivas por defecto, exceptuando Tunnel0.

```cisco
router ospf 1
 passive-interface default
 no passive-interface Tunnel0
```

Comando de verificación:

```cisco
show ip protocols
```

![Verificación de interfaces pasivas OSPF](Imagenes/image32.png)

Las interfaces LAN permanecen anunciadas dentro del proceso OSPF, pero no generan mensajes Hello hacia los dispositivos finales.

Las interfaces WAN no participan en el intercambio de rutas OSPF.

### 12.5. Rutas aprendidas dinámicamente

Después de establecer la vecindad OSPF, se eliminaron las rutas estáticas temporales utilizadas durante las pruebas iniciales del túnel.

De esta manera, la comunicación entre las redes privadas depende del enrutamiento dinámico.

```cisco
show ip route ospf
```

![Rutas aprendidas dinámicamente](Imagenes/image26.png)

### Rutas obtenidas

| Router | Red aprendida | Siguiente salto | Interfaz |
|---|---|---|---|
| R2 | 10.8.27.128/26 | 10.8.27.194 | Tunnel0 |
| R3 | 10.8.27.0/26 | 10.8.27.193 | Tunnel0 |
| R3 | 10.8.27.64/26 | 10.8.27.193 | Tunnel0 |

La letra O identifica las rutas aprendidas mediante OSPF.

Se mantuvieron las rutas por defecto hacia el ISP para garantizar la conectividad entre los extremos WAN del túnel.

---

## 13. Pruebas de caída y recuperación

Con el objetivo de comprobar el comportamiento del enrutamiento dinámico ante una interrupción, se simuló la caída del túnel GRE y posteriormente su recuperación.

### 13.1. Caída del túnel y desaparición de rutas

En R2 se desactivó administrativamente la interfaz Tunnel0.

```cisco
configure terminal
interface Tunnel0
 shutdown
end
```

Después de esperar el tiempo necesario para la expiración del temporizador OSPF, se ejecutaron los siguientes comandos en ambos routers:

```cisco
show ip interface brief
show ip ospf neighbor
show ip route ospf
```

![Caída del túnel y desaparición de rutas](Imagenes/image27.png)

Se comprobó que R2 perdió inmediatamente su interfaz lógica y que ambos routers eliminaron la vecindad y las rutas aprendidas mediante OSPF.

Las interfaces físicas permanecieron activas.

### 13.2. Pérdida de conectividad

Desde PC1 se realizó una prueba hacia la computadora de la sede B.

```bash
ping 10.8.27.130
```

![Pérdida de conectividad entre sedes](Imagenes/image28.png)

La prueba presentó cinco mensajes timeout, confirmando la interrupción de la comunicación entre las redes privadas.

### 13.3. Recuperación del túnel

Se activó nuevamente la interfaz Tunnel0 en R2.

```cisco
configure terminal
interface Tunnel0
 no shutdown
end
write memory
```

Posteriormente, se verificó el estado del túnel, la vecindad OSPF, las rutas dinámicas y las asociaciones IPsec.

```cisco
show ip interface brief
show ip ospf neighbor
show ip route ospf
show crypto session
```

![Recuperación del túnel](Imagenes/image29.png)

Los routers restablecieron automáticamente la vecindad OSPF y recuperaron las rutas hacia las redes privadas.

### 13.4. Verificación de conectividad después de la recuperación

Desde PC1 se ejecutó nuevamente:

```bash
ping 10.8.27.130
```

![Recuperación de conectividad](Imagenes/image30.png)

Se obtuvieron cinco respuestas exitosas, confirmando la recuperación de la comunicación entre ambas sedes.

### Comparación de resultados

| Parámetro | Antes de la caída | Durante la caída | Después de la recuperación |
|---|---|---|---|
| Tunnel0 en R2 | Up/up | Administratively down | Up/up |
| Vecindad OSPF | FULL | Sin vecinos | FULL |
| Rutas OSPF | Presentes | Ausentes | Recuperadas |
| Conectividad entre sedes | Exitosa | Fallida | Exitosa |
| Interfaces físicas | Activas | Activas | Activas |

La prueba demuestra que OSPF responde automáticamente a los cambios de disponibilidad del túnel, sin necesidad de volver a configurar manualmente las rutas.

---

## 14. Archivos de configuración

Las configuraciones finales de los dispositivos de red se encuentran almacenadas en archivos independientes dentro de la carpeta configuraciones del repositorio.

| Dispositivo | Archivo de configuración |
|---|---|
| R1-ISP-0827 | [Ver configuración de R1](configuraciones/R1-ISP-0827.txt) |
| R2-SEDE-A-0827 | [Ver configuración de R2](configuraciones/R2-SEDE-A-0827.txt) |
| R3-SEDE-B-0827 | [Ver configuración de R3](configuraciones/R3-SEDE-B-0827.txt) |
| SW1-0827 | [Ver configuración de SW1](configuraciones/SW1-0827.txt) |

Las configuraciones fueron obtenidas mediante el siguiente comando:

```cisco
show running-config
```

### Estructura del repositorio

```text
Practica-Final-SR/
│
├── README.md
│
├── Imagenes/
│   ├── image1.png
│   ├── image2.png
│   ├── ...
│   └── image32.png
│
└── configuraciones/
    ├── R1-ISP-0827.txt
    ├── R2-SEDE-A-0827.txt
    ├── R3-SEDE-B-0827.txt
    └── SW1-0827.txt
```

Las imágenes corresponden a las evidencias obtenidas durante la implementación y verificación del laboratorio.

No fue necesario desarrollar scripts de automatización, debido a que la configuración se realizó directamente mediante las consolas de los dispositivos.

---

## 15. Resultados obtenidos

Durante el desarrollo del laboratorio se realizaron diferentes pruebas para comprobar el funcionamiento de cada componente de la infraestructura.

| Requisito | Resultado |
|---|---|
| Direccionamiento basado en la matrícula | Satisfactorio |
| Configuración de nombres de dispositivos | Satisfactorio |
| Conectividad básica | Satisfactorio |
| VLAN 10 y VLAN 20 | Satisfactorio |
| Enlace troncal 802.1Q | Satisfactorio |
| Router-on-a-stick | Satisfactorio |
| Asignación automática mediante DHCP | Satisfactorio |
| NAT en ambas sedes | Satisfactorio |
| Rutas por defecto | Satisfactorio |
| Conectividad entre direcciones WAN | Satisfactorio |
| ISP sin rutas privadas | Satisfactorio |
| Túnel GRE | Satisfactorio |
| Ajuste de MTU y MSS | Satisfactorio |
| Protección GRE mediante perfil IPsec | Satisfactorio |
| Asociaciones de seguridad IPsec | Satisfactorio |
| Captura de tráfico ESP | Satisfactorio |
| Autenticación OSPF | Satisfactorio |
| Aprendizaje dinámico de rutas | Satisfactorio |
| Desaparición de rutas ante la caída | Satisfactorio |
| Recuperación automática de rutas | Satisfactorio |
| Restablecimiento de la conectividad | Satisfactorio |

Los resultados obtenidos permiten comprobar que la infraestructura cumple con los objetivos técnicos establecidos para el laboratorio.

---

## 16. Conclusión

Mediante el desarrollo de esta práctica se logró implementar una infraestructura de comunicación segura entre dos sedes, utilizando un túnel GRE protegido mediante IPsec y enrutamiento dinámico OSPF autenticado.

La configuración de VLAN, Router-on-a-stick, DHCP y NAT permitió organizar las redes locales y proporcionar conectividad a los dispositivos finales. Asimismo, la implementación del túnel GRE permitió transportar el tráfico privado a través del ISP simulado, sin necesidad de que este conociera las redes internas.

La protección mediante IPsec fue comprobada utilizando las asociaciones de seguridad, los contadores de paquetes cifrados y las capturas de tráfico ESP en Wireshark.

Por otra parte, las pruebas de caída y recuperación demostraron la capacidad de OSPF para eliminar y recuperar automáticamente las rutas ante cambios en la disponibilidad del túnel.

Esta práctica permitió fortalecer los conocimientos relacionados con la segmentación de redes, el enrutamiento dinámico, las comunicaciones cifradas y la verificación de mecanismos de seguridad en infraestructuras de red.

---

**Merolyn Mejía Abreu — 2025-0827**

**Seguridad Informática | ITLA**
