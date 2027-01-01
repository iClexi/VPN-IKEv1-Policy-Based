<p align="right"><a href="README.md">English</a></p>

<h1 align="center">VPN IPsec de sitio a sitio basada en políticas con IKEv1</h1>

[Video](https://youtu.be/XTnlDhsIsxg) · [Informe técnico (PDF)](docs/Documentacion%20Tecnica%20Profesional.pdf) · [Configuraciones](scripts/)

> Las capturas corresponden a la prueba original. En esta edición se han ocultado los datos de identificación. Los archivos de configuración contienen marcadores en los campos privados. Úsalos como referencia.

En GNS3, R1 y R2 usan la ACL `110` para seleccionar los paquetes entre `192.168.45.0/24` y `192.168.84.0/24`. El mapa criptográfico de cada interfaz WAN aplica IPsec a esos paquetes. El ISP transporta el tráfico entre los dos extremos.

## Índice

1. [Descripción general](#descripción-general)
2. [Objetivo del laboratorio](#objetivo-del-laboratorio)
3. [Topología de GNS3](#topología-de-gns3)
4. [Estructura del repositorio](#estructura-del-repositorio)
5. [Conceptos utilizados](#conceptos-utilizados)
6. [Direccionamiento IP](#direccionamiento-ip)
7. [VLANs utilizadas](#vlans-utilizadas)
8. [Parámetros de la VPN](#parámetros-de-la-vpn)
9. [Configuración](#configuración)
10. [Explicación de los scripts](#explicación-de-los-scripts)
11. [Funcionamiento técnico](#funcionamiento-técnico)
12. [Pruebas de funcionamiento](#pruebas-de-funcionamiento)
13. [Comandos de verificación](#comandos-de-verificación)
14. [Resultado esperado](#resultado-esperado)
15. [Resultado](#resultado)

## Descripción general

Este repositorio contiene los scripts, evidencias, documentación y video demostrativo de una **VPN IPSec IKEv1 Site-to-Site basada en políticas**.

El objetivo principal es permitir que dos redes LAN diferentes puedan comunicarse de forma segura por medio de IPSec. En este caso, la LAN A se encuentra detrás de R1 y la LAN B se encuentra detrás de R2.

```text
LAN A: 192.168.45.0/24
LAN B: 192.168.84.0/24
```

## Objetivo del laboratorio

El objetivo de este laboratorio es configurar y demostrar el funcionamiento de una VPN IPSec IKEv1 Site-to-Site basada en políticas.

- Una topología con dos routers peers.
- Un router ISP como red intermedia.
- Una LAN en cada extremo.
- Configuración IPSec con IKEv1.
- ACL de tráfico interesante.
- Crypto map aplicado en la interfaz WAN.
- Pruebas de conectividad entre PC-A y PC-B.
- Verificación de IKEv1 e IPSec mediante comandos show.

## Topología de GNS3

```text
PC-A --- SW1 --- R1 --- ISP --- R2 --- SW2 --- PC-B
```

![Topología general](images/01_Topologia_GNS3.png)

Sigue los dos segmentos de acceso de abajo hacia arriba. SW1 y SW2 conectan cada PC con su puerta de enlace. Al comparar la ACL `110` con el mapa, busca las subredes de las LAN en la ACL y la WAN del router opuesto en `set peer`.

## Estructura del repositorio

| Carpeta | Contenido de la práctica |
| --- | --- |
| [`scripts/`](scripts/) | Archivos de los dos extremos, las LAN y el ISP. La selección del tráfico se configura en R1 y R2. |
| [`images/`](images/) | Topología y evidencias de la práctica. La guía enlaza 28 imágenes junto a los pasos que ilustran. |
| `docs/` | Informe técnico enlazado en la cabecera y traducción de la licencia. |

### Archivos por equipo

- **ISP** · [`ISP.cfg`](scripts/ISP.cfg)
- **PC-A** · [`PC-A.cfg`](scripts/PC-A.cfg)
- **PC-B** · [`PC-B.cfg`](scripts/PC-B.cfg)
- **R1** · [`R1-IKEv1-Policy-Based.cfg`](scripts/R1-IKEv1-Policy-Based.cfg)
- **R2** · [`R2-IKEv1-Policy-Based.cfg`](scripts/R2-IKEv1-Policy-Based.cfg)
- **SW1** · [`SW1.cfg`](scripts/SW1.cfg)
- **SW2** · [`SW2.cfg`](scripts/SW2.cfg)

## Conceptos utilizados

### VPN

Una red privada virtual (VPN) permite comunicar sedes a través de una red intermedia. En este laboratorio, los dos routers se encargan de proteger el tráfico que cruza el ISP.

### VPN Site-to-Site

Aquí la VPN de sitio a sitio enlaza dos redes completas.

- La LAN A detrás de R1.
- La LAN B detrás de R2.

Esto simula el caso de dos sucursales que necesitan comunicarse de forma segura.

### IPSec

R1 y R2 son los extremos de IPsec. Los equipos finales envían sus paquetes a la puerta de enlace de su propia LAN.

IPSec permite:

- Cifrado del tráfico.
- Verificación de integridad.
- Autenticación de los peers.
- Protección de la comunicación entre redes.

### IKEv1

IKEv1 negocia los parámetros de seguridad entre los dos routers antes de que IPsec proteja los paquetes de las LAN.

En este laboratorio, R1 y R2 negocian:

- Cifrado AES 256.
- Hash SHA.
- Autenticación por clave precompartida.
- Grupo Diffie-Hellman 14.
- Tiempo de vida de la negociación.

En las capturas de `show crypto isakmp sa`, las columnas `state` y `status` resumen el estado de la asociación IKEv1. El tráfico de usuario se comprueba por separado.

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

La pertenencia a la VLAN se comprueba en el switch de cada sede. El ISP conecta las WAN de los routers.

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

Los bloques y las capturas del editor muestran la configuración prevista. Las salidas de consola de las pruebas permiten comprobar qué quedó activo. `<LAB_KEY>` sustituye la clave en los ejemplos. Mantén los valores reales fuera de las capturas y de los registros que compartas.

### Configuración básica de R1 y R2

El archivo de R1 usa el nombre que aparece en su consola. Ambos archivos de configuración incluyen `no ip domain-lookup`.

```cisco
hostname R1-IKEV1-POLICY
no ip domain-lookup
```

El comando `hostname` identifica el equipo dentro del laboratorio.
`no ip domain-lookup` desactiva las consultas DNS automáticas. En la captura de error de R2 todavía aparecen intentos de resolución. El archivo de configuración y esa captura reflejan momentos distintos del trabajo.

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

Las rutas predeterminadas dirigen el tráfico de cada WAN al ISP. En la salida hacia el otro extremo, el mapa selecciona los paquetes de las LAN que coinciden con la ACL.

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

El bloque de la política `10` usa AES-256, SHA, autenticación con clave compartida, grupo `14` y una duración de `86400` segundos. Compara estos valores en ambos archivos. La figura muestra la plantilla, no el estado de una negociación.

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

La sección `interface GigabitEthernet0/0` vincula el mapa a la WAN. Para verificar la asociación, compara el nombre del mapa y de la interfaz en la salida de `show crypto ipsec sa`.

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

Este recorrido describe el diseño para una sesión iniciada por PC-A. Las capturas posteriores permiten contrastar la selección, el procesamiento IPsec y la entrega.

1. PC-A intenta comunicarse con PC-B.
2. El tráfico llega a R1.
3. R1 revisa si el tráfico coincide con la ACL 110.
4. Como el tráfico va desde la LAN A hacia la LAN B, coincide con la política.
5. Si faltan asociaciones de seguridad, R1 inicia la negociación IKEv1 con R2.
6. Los routers usan las asociaciones negociadas para proteger el tráfico seleccionado.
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

En R1, `Gi0/0` muestra `20.25.8.46` y `Gi0/1` muestra `192.168.45.1`. Las dos filas indican `up/up`. Las máscaras figuran en la configuración.

### Interfaces de R2

![R2 show ip interface brief](images/03_R2_show_ip_interface_brief.png)

En R2, la WAN `20.25.8.50` y la puerta de enlace de PC-B `192.168.84.1` figuran como `up/up`. Usa la primera para cotejar el par de R1.

### Interfaces del ISP

![ISP show ip interface brief](images/04_ISP_show_ip_interface_brief.png)

El ISP muestra `20.25.8.45` y `20.25.8.49` en `up/up`. Son los siguientes saltos configurados en R1 y R2. Esta salida solo muestra el estado local de las interfaces.

### VLAN en SW2

![SW2 show vlan brief](images/05_SW2_show_vlan_brief.png)

En SW2, `LAN_B` aparece activa en la VLAN `20` con `Gi0/0` y `Gi0/1`. Son los puertos de R2 y PC-B.

### VLAN en SW1

![SW1 show vlan brief](images/06_SW1_show_vlan_brief.png)

En SW1, `Gi0/0` y `Gi0/1` pertenecen a `LAN_A`, VLAN `10`. Si un equipo no llega a su puerta de enlace, comprueba primero la pertenencia de ambos puertos a la misma VLAN local.

### Configuración crypto en R1

![R1 running config crypto](images/r1-crypto-policy.png)

En la salida de R1, `MAP-IKEV1` relaciona `set peer 20.25.8.50`, `TS-IKEV1` y `match address 110`. La clave aparece sustituida por `<LAB_KEY>`.

### Configuración crypto en R2

![R2 running config crypto](images/r2-crypto-policy.png)

R2 mantiene el conjunto de transformaciones y el número de ACL, pero apunta a `20.25.8.46`. La salida filtrada muestra el mapa. La consulta IPsec permite comprobar su interfaz.

### Estado IKEv1 en R1

![R1 show crypto isakmp sa](images/09_R1_show_crypto_isakmp_sa.png)

En la fila IPv4 de R1 se leen `QM_IDLE` en `state` y `ACTIVE` en `status` para las dos WAN.

### Estado IKEv1 en R2

![R2 show crypto isakmp sa](images/10_R2_show_crypto_isakmp_sa.png)

R2 muestra la misma pareja de direcciones y `QM_IDLE` / `ACTIVE`. Para comprobar que pasó tráfico de las LAN, contrasta los selectores y contadores IPsec que siguen.

#### Corregir una entrada desconocida en R2

IOS trata de resolver `enm` y luego `ACTIVE` como nombres de equipo. Usa `en` para entrar al modo privilegiado. En `show crypto isakmp sa`, `ACTIVE` es el estado de la conexión y `QM_IDLE` es el estado de IKE.

![Corregir una entrada desconocida en R2](images/steps/recover-from-an-unrecognized-input-on-r2.png)

### IPSec en R1

![R1 show crypto ipsec sa](images/11_R1_show_crypto_ipsec_sa.png)

En `GigabitEthernet0/0`, `local ident` corresponde a LAN A y `remote ident` a LAN B. R1 registra `7` paquetes en cada contador de encapsulación, cifrado, desencapsulación y descifrado. Los errores de envío y recepción están a cero.

### IPSec en R2

![R2 show crypto ipsec sa](images/12_R2_show_crypto_ipsec_sa.png)

R2 invierte las dos redes y registra `7` en los mismos cuatro contadores. En estas dos capturas, el SPI de salida de cada router coincide con el SPI de entrada del otro. Así se puede emparejar cada sentido sin sumar las cifras de ambos equipos.

#### Comparar los contadores de ambos sentidos

Otra consulta en R2 muestra `23` encapsulaciones y `23` desencapsulaciones para las mismas redes. El SPI de salida cambia respecto de la vista anterior. Las lecturas no permiten calcular un incremento de la misma asociación.

![Comparar los contadores de ambos sentidos](images/steps/compare-packet-counters-in-both-directions.png)

#### Distinguir el error de consola del estado del túnel

La `A` escrita en el indicador de R2 provoca `Bad IP address or host name`. IOS vuelve al indicador. Los contadores de la figura anterior pertenecen a la consulta IPsec.

![Distinguir el error de consola del estado del túnel](images/steps/separate-a-prompt-error-from-the-tunnel-state.png)

Las figuras 14 y 15 del informe original vuelven a mostrar `QM_IDLE` en R1 y R2. Son dos lecturas adicionales de IKE y no aportan un nuevo recuento de paquetes IPsec.

### ACL en R2

![R2 show access lists](images/15_R2_show_access_lists.png)

La ACL `110` de R2 selecciona LAN B hacia LAN A y marca `7 matches`. Una coincidencia acredita selección de tráfico. Para comprobar el cifrado hay que consultar los contadores IPsec.

### ACL en R1

![R1 show access lists](images/16_R1_show_access_lists.png)

En R1, `permit ip` invierte el orden de las redes y selecciona LAN A hacia LAN B.

La primera captura de R1 registra `9 matches`. Compara la misma entrada en la consulta siguiente.

#### Consultar las coincidencias de la ACL en R1

`show access-lists` muestra `27 matches` en la ACL `110`. Esta lectura y los contadores IPsec de R2 proceden de consultas distintas. Las coincidencias no equivalen al número de respuestas de un ping.

![Consultar las coincidencias de la ACL en R1](images/steps/check-selector-hits-on-r1.png)

### Ping desde PC-A hacia PC-B

![Ping PC-A a PC-B](images/17_PCA_ping_PCB.png)

En esta serie, PC-A recibe las cinco respuestas de PC-B con `ttl=62`, incluida `icmp_seq=1`, que había agotado el tiempo de espera en la [primera prueba](#leer-el-primer-ping-antes-de-repetirlo).

### Ping desde PC-B hacia PC-A

![Ping PC-B a PC-A](images/18_PCB_ping_PCA.png)

PC-B inicia su propia prueba hacia PC-A. Las secuencias 1 a 5 reciben respuesta con `ttl=62`. Esta captura acredita que el otro equipo también pudo iniciar la comunicación.

## Comandos de verificación

Estas consultas sirven de referencia para repetir la revisión. Las capturas documentan las salidas disponibles. Antes de compartir una configuración, oculta las claves.

En routers:

```cisco
show clock
show ip interface brief
show running-config | section crypto
show crypto isakmp sa
show crypto ipsec sa
show access-lists
```

En PC-A usa el destino de LAN B. En PC-B usa el de LAN A.

```bash
show ip
ping 192.168.84.10
ping 192.168.45.10
```

## Resultado esperado

Para comprobar la negociación IKEv1, consulta el estado de la asociación.

```cisco
show crypto isakmp sa
```

```text
QM_IDLE ACTIVE
```

Con tráfico entre las LAN, comprueba también los contadores de la asociación IPsec.

```cisco
show crypto ipsec sa
```

```text
#pkts encaps
#pkts encrypt
#pkts decaps
#pkts decrypt
```

Compara los contadores antes y después de la misma prueba en ambos extremos. Cuando PC-A envía una solicitud y PC-B responde, deben verse paquetes cifrados y descifrados para ese par.

## Resultado

R1 y R2 llegaron a `QM_IDLE` con estado `ACTIVE`. Ambos extremos contabilizaron paquetes cifrados y descifrados. PC-A y PC-B respondieron en los dos sentidos.

### Si IKE está activo y el ping falla

1. Compara la [ACL de R1](#acl-en-r1) con la de R2 antes y después de una prueba entre las dos LAN. Si no aparecen nuevas coincidencias en el origen, revisa la subred de origen y la asociación de `MAP-IKEV1` con la WAN.
2. Si la ACL registra tráfico, compara el incremento de `#pkts encaps` en el [emisor](#ipsec-en-r1) con el de `#pkts decaps` en el [receptor](#ipsec-en-r2) para la misma asociación y el mismo intervalo. Invierte los papeles para el retorno.
3. Si el receptor desencapsula sin que vuelva una respuesta, comprueba su VLAN de acceso y la puerta de enlace del destino.

---

iClexi · [Licencia MIT](docs/LICENSE.es.md)
