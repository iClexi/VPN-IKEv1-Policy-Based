<p align="right"><a href="README.md">English</a></p>

<h1 align="center">IPsec por políticas con IKEv1</h1>

[Video](https://youtu.be/XTnlDhsIsxg) · [Informe técnico (PDF)](docs/Documentacion%20Tecnica%20Profesional.pdf) · [Configuraciones](scripts/)

En GNS3, R1 y R2 usan la ACL `110` para seleccionar los paquetes entre `192.168.45.0/24` y `192.168.84.0/24`. El mapa criptográfico de cada interfaz WAN aplica IPsec a esos paquetes. El ISP transporta el tráfico entre los dos extremos.

## Topología de GNS3

```text
PC-A --- SW1 --- R1 --- ISP --- R2 --- SW2 --- PC-B
```

![Topología general](images/01_Topologia_GNS3.png)

## Conceptos utilizados

### VPN

Una VPN, o red privada virtual, permite crear una comunicación segura sobre una red que no necesariamente es segura, como Internet. Su función principal es proteger el tráfico mediante cifrado, autenticación e integridad.

### VPN Site-to-Site

Una VPN Site-to-Site conecta dos redes completas entre sí. En este laboratorio no se conecta un cliente individual, sino dos LANs completas:

- La LAN A detrás de R1.
- La LAN B detrás de R2.

Esto simula el caso de dos sucursales que necesitan comunicarse de forma segura.

### IPSec

IPSec es el conjunto de protocolos encargado de proteger el tráfico IP. En este laboratorio, IPSec cifra el tráfico que viaja entre PC-A y PC-B.

IPSec permite:

- Cifrado del tráfico.
- Verificación de integridad.
- Autenticación de los peers.
- Protección de la comunicación entre redes.

### IKEv1

IKEv1 es el protocolo encargado de negociar los parámetros de seguridad antes de que IPSec proteja el tráfico real.

En este laboratorio, R1 y R2 negocian:

- Cifrado AES 256.
- Hash SHA.
- Autenticación por clave precompartida.
- Grupo Diffie-Hellman 14.
- Tiempo de vida de la negociación.

Cuando la VPN está correctamente levantada, el estado aparece como:

```text
QM_IDLE ACTIVE
```

### VPN basada en políticas

Esta VPN es basada en políticas porque el tráfico que será cifrado se define mediante una ACL.

En R1, el tráfico interesante es:

```text
192.168.45.0/24 hacia 192.168.84.0/24
```

En R2, el tráfico interesante es:

```text
192.168.84.0/24 hacia 192.168.45.0/24
```

Si el tráfico coincide con esa política, se cifra por IPSec. Si no coincide, no entra al túnel VPN.

## Direccionamiento IP

| Dispositivo | Interfaz | Dirección IP | Función |
|---|---|---|---|
| PC-A | e0 | 192.168.45.10/24 | Host de la LAN A |
| R1 | Gi0/1 | 192.168.45.1/24 | Gateway de la LAN A |
| R1 | Gi0/0 | 20.25.8.46/30 | WAN / Peer VPN |
| ISP | Gi0/0 | 20.25.8.45/30 | Enlace hacia R1 |
| ISP | Gi0/1 | 20.25.8.49/30 | Enlace hacia R2 |
| R2 | Gi0/0 | 20.25.8.50/30 | WAN / Peer VPN |
| R2 | Gi0/1 | 192.168.84.1/24 | Gateway de la LAN B |
| PC-B | e0 | 192.168.84.10/24 | Host de la LAN B |

## VLANs utilizadas

Aunque la VPN se configura en los routers, los switches organizan cada red local mediante VLANs.

| Switch | VLAN | Nombre | Uso |
|---|---:|---|---|
| SW1 | 10 | LAN_A | Segmento de PC-A y R1 |
| SW2 | 20 | LAN_B | Segmento de PC-B y R2 |

La función de estas VLANs es mantener cada LAN organizada en su propio segmento de capa 2.

## Parámetros de la VPN

| Parámetro | Valor |
|---|---|
| Tipo de VPN | IPSec Site-to-Site |
| Versión IKE | IKEv1 |
| Diseño | Policy-Based |
| Autenticación | Pre-Shared Key |
| Clave precompartida | `<LAB_KEY>` |
| Cifrado IKE | AES 256 |
| Hash | SHA |
| Diffie-Hellman | Grupo 14 |
| Lifetime | 86400 segundos |
| Transform Set | TS-IKEV1 |
| Protección IPSec | ESP-AES 256 + ESP-SHA-HMAC |
| Modo IPSec | Tunnel |
| Crypto Map | MAP-IKEV1 |
| ACL de tráfico interesante | 110 |

## Configuración

Esta sección explica cómo se configuró el laboratorio y qué función cumple cada bloque de comandos.

### Configuración básica de R1 y R2

En ambos routers se configuró el nombre del dispositivo y se desactivó la búsqueda DNS automática:

```cisco
hostname R1-IKEv1-Policy-Based
no ip domain-lookup
```

El comando `hostname` identifica el equipo dentro del laboratorio.
El comando `no ip domain-lookup` evita que el router intente resolver como dominio cualquier comando escrito incorrectamente.

### Configuración de interfaces WAN y LAN

En R1 se configuró la interfaz WAN hacia el ISP:

```cisco
interface GigabitEthernet0/0
 description WAN-HACIA-ISP-G0/0
 ip address 20.25.8.46 255.255.255.252
 no shutdown
```

También se configuró la interfaz LAN como gateway de PC-A:

```cisco
interface GigabitEthernet0/1
 description LAN-A-HACIA-SW1-G0/0
 ip address 192.168.45.1 255.255.255.0
 no shutdown
```

En R2 se realizó el mismo proceso, pero con el direccionamiento del lado derecho:

```cisco
interface GigabitEthernet0/0
 description WAN-HACIA-ISP-G0/1
 ip address 20.25.8.50 255.255.255.252
 no shutdown

interface GigabitEthernet0/1
 description LAN-B-HACIA-SW2-G0/0
 ip address 192.168.84.1 255.255.255.0
 no shutdown
```

El comando `no shutdown` activa la interfaz. Sin ese comando, la interfaz puede quedar apagada administrativamente.

### Configuración de rutas por defecto

En R1 se configuró una ruta por defecto hacia el ISP:

```cisco
ip route 0.0.0.0 0.0.0.0 20.25.8.45
```

En R2 se configuró una ruta por defecto hacia el ISP:

```cisco
ip route 0.0.0.0 0.0.0.0 20.25.8.49
```

Estas rutas permiten que R1 y R2 puedan comunicarse a través del router ISP. Sin estas rutas, los peers no podrían llegar a la IP WAN remota.

#### Configurar la WAN, la LAN y la ruta predeterminada de R1

Asigna `20.25.8.46/30` a `GigabitEthernet0/0` y `192.168.45.1/24` a `GigabitEthernet0/1`. Activa ambas interfaces con `no shutdown` y usa `20.25.8.45` como siguiente salto.

![Configurar la WAN, la LAN y la ruta predeterminada de R1](images/steps/set-the-wan-lan-and-default-route-on-r1.png)

### Configuración de IKEv1

En ambos routers se configuró la política IKEv1:

```cisco
crypto isakmp policy 10
 encr aes 256
 hash sha
 authentication pre-share
 group 14
 lifetime 86400
```

Este bloque define los parámetros de negociación inicial de la VPN:

- `encr aes 256`: usa AES de 256 bits para cifrado.
- `hash sha`: usa SHA para integridad.
- `authentication pre-share`: usa clave precompartida.
- `group 14`: usa Diffie-Hellman grupo 14.
- `lifetime 86400`: define el tiempo de vida de la asociación de seguridad.

#### Hacer coincidir la política IKE en ambos routers

La política `10` usa AES-256, SHA, autenticación con clave compartida, grupo `14` y una duración de `86400` segundos. Son los valores del entorno grabado.

![Hacer coincidir la política IKE en ambos routers](images/steps/match-the-ike-policy-on-both-routers.png)

### Configuración de clave precompartida

En R1 se configuró la clave precompartida apuntando a la WAN de R2:

```cisco
crypto isakmp key <LAB_KEY> address 20.25.8.50
```

En R2 se configuró la misma clave apuntando a la WAN de R1:

```cisco
crypto isakmp key <LAB_KEY> address 20.25.8.46
```

Ambos routers deben usar la misma clave para autenticarse correctamente.

### Configuración del transform-set IPSec

En ambos routers se configuró el transform-set:

```cisco
crypto ipsec transform-set TS-IKEV1 esp-aes 256 esp-sha-hmac
 mode tunnel
```

Este bloque define cómo IPSec va a proteger el tráfico real:

- `esp-aes 256`: cifra el tráfico usando AES 256.
- `esp-sha-hmac`: valida la integridad con SHA-HMAC.
- `mode tunnel`: encapsula el paquete IP completo, ideal para VPN Site-to-Site.

### Configuración de ACL de tráfico interesante

En R1 se configuró la ACL 110 para proteger tráfico desde LAN A hacia LAN B:

```cisco
access-list 110 permit ip 192.168.45.0 0.0.0.255 192.168.84.0 0.0.0.255
```

En R2 la ACL se configuró en sentido contrario:

```cisco
access-list 110 permit ip 192.168.84.0 0.0.0.255 192.168.45.0 0.0.0.255
```

Esta ACL es la parte que hace que la VPN sea basada en políticas. El tráfico que coincida con esta regla será cifrado por IPSec.

### Configuración del crypto map

En R1 se configuró el crypto map hacia R2:

```cisco
crypto map MAP-IKEV1 10 ipsec-isakmp
 description VPN-IKEV1-POLICY-HACIA-R2
 set peer 20.25.8.50
 set transform-set TS-IKEV1
 match address 110
```

En R2 se configuró el crypto map hacia R1:

```cisco
crypto map MAP-IKEV1 10 ipsec-isakmp
 description VPN-IKEV1-POLICY-HACIA-R1
 set peer 20.25.8.46
 set transform-set TS-IKEV1
 match address 110
```

El crypto map une tres elementos importantes:

- El peer remoto.
- El transform-set IPSec.
- La ACL de tráfico interesante.

### Aplicación del crypto map en la interfaz WAN

En ambos routers, el crypto map se aplicó en la interfaz WAN:

```cisco
interface GigabitEthernet0/0
 crypto map MAP-IKEV1
```

Esta parte es obligatoria. Si el crypto map no se aplica a la interfaz WAN, la VPN no se activa aunque la configuración crypto exista.

#### Asociar la ACL 110 con MAP-IKEV1

En R1, `match address 110` selecciona el tráfico de la LAN A a la LAN B. El mapa usa `TS-IKEV1` y el par `20.25.8.50`. Aplica `crypto map MAP-IKEV1` a la interfaz WAN.

![Asociar la ACL 110 con MAP-IKEV1](images/steps/bind-acl-110-to-map-ikev1.png)

### Configuración del ISP

El ISP solo tiene direccionamiento en sus interfaces. No tiene configuración de VPN:

```cisco
interface GigabitEthernet0/0
 description HACIA-R1-G0/0
 ip address 20.25.8.45 255.255.255.252
 no shutdown

interface GigabitEthernet0/1
 description HACIA-R2-G0/0
 ip address 20.25.8.49 255.255.255.252
 no shutdown
```

El ISP solamente permite conectividad entre R1 y R2.

#### Conectar los dos segmentos WAN en el ISP

Las interfaces del ISP usan `20.25.8.45` y `20.25.8.49` con máscara `255.255.255.252`. Guarda con `write memory`.

![Conectar los dos segmentos WAN en el ISP](images/steps/connect-both-wan-segments-on-the-isp.png)

### Configuración de switches

En SW1 se configuró la VLAN 10 para la LAN A:

```cisco
vlan 10
 name LAN_A
```

Los puertos hacia R1 y PC-A se pusieron en modo access dentro de la VLAN 10.

En SW2 se configuró la VLAN 20 para la LAN B:

```cisco
vlan 20
 name LAN_B
```

Los puertos hacia R2 y PC-B se pusieron en modo access dentro de la VLAN 20.

#### Asignar los puertos de acceso de SW1 a la VLAN 10

Crea `LAN_A` en SW1. El puerto hacia R1 y el puerto hacia PC-A usan `switchport access vlan 10`. El puerto del equipo también usa PortFast.

![Asignar los puertos de acceso de SW1 a la VLAN 10](images/steps/put-sw1-access-ports-in-vlan-10.png)

#### Asignar los puertos de acceso de SW2 a la VLAN 20

Crea `LAN_B` en SW2 y selecciona la VLAN `20` para las conexiones a R2 y PC-B. Guarda la configuración del switch.

![Asignar los puertos de acceso de SW2 a la VLAN 20](images/steps/put-sw2-access-ports-in-vlan-20.png)

### Configuración de PCs

PC-A se configuró con:

```text
ip 192.168.45.10 255.255.255.0 192.168.45.1
```

PC-B se configuró con:

```text
ip 192.168.84.10 255.255.255.0 192.168.84.1
```

Cada PC usa como gateway la interfaz LAN del router de su lado.

#### Configurar los dos equipos VPCS

PC-A usa `192.168.45.10` con puerta de enlace `192.168.45.1`. PC-B usa `192.168.84.10` con puerta de enlace `192.168.84.1`. Ejecuta `save` en cada equipo.

![Configurar los dos equipos VPCS](images/steps/configure-the-two-vpcs-hosts.png)

## Explicación de los scripts

### R1-IKEv1-Policy-Based.cfg

El script de R1 configura el router del lado izquierdo como peer VPN.

En R1 se configura:

- La interfaz WAN hacia el ISP con la IP `20.25.8.46/30`.
- La interfaz LAN con la IP `192.168.45.1/24`.
- Una ruta por defecto hacia el ISP.
- La política IKEv1.
- La clave precompartida hacia R2.
- El transform-set IPSec.
- La ACL 110 para definir el tráfico interesante.
- El crypto map aplicado en la interfaz WAN.

R1 protege el tráfico desde la LAN A hacia la LAN B.

### R2-IKEv1-Policy-Based.cfg

El script de R2 configura el router del lado derecho como segundo peer VPN.

En R2 se configura:

- La interfaz WAN hacia el ISP con la IP `20.25.8.50/30`.
- La interfaz LAN con la IP `192.168.84.1/24`.
- Una ruta por defecto hacia el ISP.
- La misma política IKEv1 usada por R1.
- La clave precompartida hacia R1.
- El transform-set IPSec.
- La ACL 110 en sentido contrario.
- El crypto map aplicado en la interfaz WAN.

R2 protege el tráfico desde la LAN B hacia la LAN A.

### ISP.cfg

El router ISP solamente conecta a R1 con R2.

El ISP no contiene configuración de VPN, no usa crypto map, no usa ISAKMP y no cifra tráfico. Su función es simular la red intermedia.

### SW1.cfg y SW2.cfg

SW1 contiene la VLAN 10 para la LAN A.
SW2 contiene la VLAN 20 para la LAN B.

Ambos switches trabajan como switches de acceso.

### PC-A.cfg y PC-B.cfg

PC-A se configura con:

```text
IP: 192.168.45.10/24
Gateway: 192.168.45.1
```

PC-B se configura con:

```text
IP: 192.168.84.10/24
Gateway: 192.168.84.1
```

Estas PCs se utilizan para validar la comunicación entre ambas LANs.

## Funcionamiento técnico

El funcionamiento general de la VPN es el siguiente:

1. PC-A intenta comunicarse con PC-B.
2. El tráfico llega a R1.
3. R1 revisa si el tráfico coincide con la ACL 110.
4. Como el tráfico va desde la LAN A hacia la LAN B, coincide con la política.
5. El crypto map activa la negociación IKEv1 con R2.
6. R1 y R2 negocian los parámetros de seguridad.
7. IPSec cifra el tráfico.
8. El tráfico viaja cifrado a través del ISP.
9. R2 recibe el tráfico, lo descifra y lo entrega a PC-B.
10. La respuesta de PC-B vuelve protegida en sentido contrario.

## Pruebas de funcionamiento

### Leer el primer ping antes de repetirlo

Desde PC-A, `ping 192.168.84.10` agota el tiempo de espera en `icmp_seq=1`. Las solicitudes 2 a 5 reciben respuesta con `ttl=62`. La salida por sí sola no permite atribuir la causa del primer fallo.

![Leer el primer ping antes de repetirlo](images/steps/read-the-first-ping-before-retrying.png)

### Interfaces de R1

![R1 show ip interface brief](images/02_R1_show_ip_interface_brief.png)

Se confirma que R1 tiene activas la interfaz WAN `20.25.8.46/30` y la interfaz LAN `192.168.45.1/24`.

### Interfaces de R2

![R2 show ip interface brief](images/03_R2_show_ip_interface_brief.png)

Se confirma que R2 tiene activas la interfaz WAN `20.25.8.50/30` y la interfaz LAN `192.168.84.1/24`.

### Interfaces del ISP

![ISP show ip interface brief](images/04_ISP_show_ip_interface_brief.png)

Se confirma que el ISP tiene conectividad hacia R1 y hacia R2.

### VLAN en SW2

![SW2 show vlan brief](images/05_SW2_show_vlan_brief.png)

Se observa la VLAN 20, utilizada para la LAN B.

### VLAN en SW1

![SW1 show vlan brief](images/06_SW1_show_vlan_brief.png)

Se observa la VLAN 10, utilizada para la LAN A.

### Configuración crypto en R1

![R1 running config crypto](images/r1-crypto-policy.png)

Se observa la política IKEv1, la clave precompartida, el transform-set y el crypto map de R1.

### Configuración crypto en R2

![R2 running config crypto](images/r2-crypto-policy.png)

Se observa la configuración equivalente de R2, apuntando hacia R1 como peer remoto.

### Estado IKEv1 en R1

![R1 show crypto isakmp sa](images/09_R1_show_crypto_isakmp_sa.png)

El estado `QM_IDLE ACTIVE` confirma que la negociación IKEv1 se completó correctamente.

### Estado IKEv1 en R2

![R2 show crypto isakmp sa](images/10_R2_show_crypto_isakmp_sa.png)

R2 también muestra `QM_IDLE ACTIVE`, confirmando que ambos peers tienen la VPN levantada.

#### Corregir una entrada desconocida en R2

IOS trata de resolver `enm` y luego `ACTIVE` como nombres de equipo. Usa `en` para entrar al modo privilegiado. En `show crypto isakmp sa`, `ACTIVE` es el estado de la conexión y `QM_IDLE` es el estado de IKE.

![Corregir una entrada desconocida en R2](images/steps/recover-from-an-unrecognized-input-on-r2.png)

### IPSec en R1

![R1 show crypto ipsec sa](images/11_R1_show_crypto_ipsec_sa.png)

Los contadores de IPSec muestran paquetes encapsulados, cifrados, desencapsulados y descifrados.

### IPSec en R2

![R2 show crypto ipsec sa](images/12_R2_show_crypto_ipsec_sa.png)

R2 también muestra tráfico protegido por IPSec.

#### Comparar los contadores de ambos sentidos

R2 muestra `23` encapsulaciones y `23` desencapsulaciones en `show crypto ipsec sa`. El selector local es `192.168.84.0` y el remoto es `192.168.45.0`.

![Comparar los contadores de ambos sentidos](images/steps/compare-packet-counters-in-both-directions.png)

#### Distinguir el error de consola del estado del túnel

La `A` que se introdujo después de la salida paginada provoca `Bad IP address or host name`. IOS vuelve al indicador de R2. Los contadores anteriores corresponden a la consulta IPsec que sí se completó.

![Distinguir el error de consola del estado del túnel](images/steps/separate-a-prompt-error-from-the-tunnel-state.png)

### ACL en R2

![R2 show access lists](images/15_R2_show_access_lists.png)

La ACL 110 en R2 define el tráfico interesante desde la LAN B hacia la LAN A.

### ACL en R1

![R1 show access lists](images/16_R1_show_access_lists.png)

La ACL 110 en R1 define el tráfico interesante desde la LAN A hacia la LAN B.

La primera captura de R1 registra `9 matches`. La siguiente consulta muestra el mismo selector después de generar más tráfico.

#### Consultar las coincidencias de la ACL en R1

`show access-lists` muestra `27 matches` en la ACL `110` para el tráfico de la LAN A a la LAN B. Esta lectura se tomó después de consultar los contadores IPsec de R2.

![Consultar las coincidencias de la ACL en R1](images/steps/check-selector-hits-on-r1.png)

### Ping desde PC-A hacia PC-B

![Ping PC-A a PC-B](images/17_PCA_ping_PCB.png)

Esta prueba demuestra conectividad desde la LAN A hacia la LAN B.

### Ping desde PC-B hacia PC-A

![Ping PC-B a PC-A](images/18_PCB_ping_PCA.png)

Esta prueba confirma la conectividad en sentido contrario.

## Comandos de verificación

En routers:

```cisco
show clock
show ip interface brief
show running-config | section crypto
show crypto isakmp sa
show crypto ipsec sa
show access-lists
```

En PCs:

```bash
show ip
ping 192.168.84.10
ping 192.168.45.10
```

## Resultado

R1 y R2 llegaron a `QM_IDLE` con estado `ACTIVE`. Ambos extremos contabilizaron paquetes cifrados y descifrados. PC-A y PC-B respondieron en los dos sentidos.

---

Michael Robles · [Licencia MIT](docs/LICENSE.es.md)
