# Unidad 3 – Configuración y administración de conmutadores <!-- omit from toc -->

**Módulo:** Planificación y Administración de Redes

**RA3:** Administra conmutadores estableciendo opciones de configuración para su integración en la red.

---
## Indice<!-- omit from toc -->
- [1. Segmentación de la red y conmutadores: conceptos y conexión](#1-segmentación-de-la-red-y-conmutadores-conceptos-y-conexión)
  - [1.1 Funcionamiento de un conmutador (switch)](#11-funcionamiento-de-un-conmutador-switch)
  - [1.2 Dominios de colisión y de broadcast](#12-dominios-de-colisión-y-de-broadcast)
  - [1.3 Segmentación de la red y ventajas](#13-segmentación-de-la-red-y-ventajas)
  - [1.4 Segmentación lógica con VLAN](#14-segmentación-lógica-con-vlan)
  - [1.5 Tipos de conmutadores](#15-tipos-de-conmutadores)
  - [1.6 Conexión de conmutadores y estaciones de trabajo](#16-conexión-de-conmutadores-y-estaciones-de-trabajo)
- [2. Indicadores luminosos (LEDs)](#2-indicadores-luminosos-leds)
- [3. Acceso al modo de configuración](#3-acceso-al-modo-de-configuración)
  - [3.1 Métodos de acceso](#31-métodos-de-acceso)
  - [3.2 Modos de la CLI de Cisco IOS](#32-modos-de-la-cli-de-cisco-ios)
  - [3.3 Configuración básica inicial](#33-configuración-básica-inicial)
  - [3.4 Configurar acceso remoto seguro (SSH)](#34-configurar-acceso-remoto-seguro-ssh)
- [4. Archivos de configuración y sistema operativo](#4-archivos-de-configuración-y-sistema-operativo)
  - [4.1 Archivos y memorias](#41-archivos-y-memorias)
  - [4.2 Copias de seguridad y restauración](#42-copias-de-seguridad-y-restauración)
  - [4.3 Actualización del sistema operativo (IOS)](#43-actualización-del-sistema-operativo-ios)
- [5. Tabla de direcciones MAC](#5-tabla-de-direcciones-mac)
  - [5.1 Aprendizaje y reenvío](#51-aprendizaje-y-reenvío)
  - [5.2 Configuración dinámica y estática](#52-configuración-dinámica-y-estática)
  - [5.3 Administración y verificación de la tabla](#53-administración-y-verificación-de-la-tabla)
- [6. Seguridad de puerto (Port Security)](#6-seguridad-de-puerto-port-security)
  - [6.1 Conceptos](#61-conceptos)
  - [6.2 Configuración](#62-configuración)
  - [6.3 Verificación y recuperación de un puerto err-disabled](#63-verificación-y-recuperación-de-un-puerto-err-disabled)
  - [6.4 Buenas prácticas en puertos](#64-buenas-prácticas-en-puertos)
- [7. Seguimiento de incidencias: comandos show y diagnóstico](#7-seguimiento-de-incidencias-comandos-show-y-diagnóstico)
  - [7.1 Comandos de verificación](#71-comandos-de-verificación)
  - [7.2 Errores típicos en interfaces](#72-errores-típicos-en-interfaces)
  - [7.3 Metodología de resolución](#73-metodología-de-resolución)
- [8. Spanning Tree Protocol (STP)](#8-spanning-tree-protocol-stp)
  - [8.1 Problema: bucles en capa 2](#81-problema-bucles-en-capa-2)
  - [8.2 Funcionamiento de STP (802.1D)](#82-funcionamiento-de-stp-8021d)
  - [8.3 Variantes de STP](#83-variantes-de-stp)
  - [8.4 Verificación de STP](#84-verificación-de-stp)
- [9. Selección del puente raíz](#9-selección-del-puente-raíz)
  - [9.1 Bridge ID y proceso de elección](#91-bridge-id-y-proceso-de-elección)
  - [9.2 Modificar la prioridad y el coste](#92-modificar-la-prioridad-y-el-coste)
  - [9.3 Protección: PortFast y BPDU Guard](#93-protección-portfast-y-bpdu-guard)
  - [9.4 Conclusión: cómo interactúan los apartados 8 y 9](#94-conclusión-cómo-interactúan-los-apartados-8-y-9)
- [10. Resumen de comandos](#10-resumen-de-comandos)

---

## 1. Segmentación de la red y conmutadores: conceptos y conexión

*(CE-a: Se han conectado conmutadores entre sí y con las estaciones de trabajo.)*
Actualmente, las empresas dedican gran cantidad de recursos a ofrecer una cierta seguridad en su red corporativa y en su accesibilidad hacia o desde Internet. Pero **Pregunta**¿qué se puede hacer para garantizar la seguridad de los entornos de red? **La respuesta** es la `segmentación de redes`.

`La segmentación de redes` es una técnica de seguridad que divide una red en subredes más pequeñas, lo que permite separar las subredes y otorgar controles y servicios de **seguridad** únicos para cada una de ellas. También se consigue **reducir y optimizar** el tráfico generado en la red, además de permitir **controlar** más eficazmente el flujo de tráfico.
El conjunto de filtros o controles que se aplica a cada segmento de la red se denomina `políticas de segmentación`.

La segmentación de redes se basa en:
1. Dividir la red en segmentos físicos o virtuales.
2. Distribuir los recursos disponibles entre los distintos segmentos.
3. Utilizar para la segmentación dispositivos como switches, puentes o routers.

El proceso de segmentación se realiza utilizando uno de estos dos métodos: la segmentación física y la segmentación lógica.

* **Segmentación física**: requiere aparatos hardware (enrutador, conmutadores, firewalls) para separar una red en secciones discretas. Estos aparatos controlan el tráfico que puede entrar y salir de cada sección mediante políticas de segmentación, que pueden configurarse según criterios específicos (p.ej.: origen del tráfico, destino..). La segmentación física (también llamada segmentación basada en el perímetro) suele ser cara y laboriosa de configurar y mantener. Y funciona bajo el supuesto de que las organizaciones mantengan un perímetro de red físico.
  
* **Segmentación lógica**: con la llegada de la computación en la nube, este perímetro prácticamente ha desaparecido. Los usuarios pueden acceder a los datos y a las aplicaciones a través de Internet, en lugar de las redes internas, o utilizando una infraestructura local se permite conectarse a recursos internos desde dispositivos y software externos.

La segmentación lógica, o **segmentación de red virtual**, utiliza software para dividir una red en secciones más pequeñas. Estos segmentos pueden crearse mediante `subredes`, `redes de área local virtuales` (VLAN) y `esquemas de direccionamiento de red`.

  * `Las subredes` ayudan a dividir una red en segmentos más pequeños, permitiendo así que el tráfico de red recorra una distancia más corta sin pasar por enrutadores innecesarios para llegar a su destino.

  * `Las VLAN` dividen el tráfico de una única red física en dos redes, sin necesidad de disponer de varias conexiones de enrutador o de Internet para dirigir el tráfico de la red a diferentes destinos.

  * `Los esquemas de direccionamiento de red` crean segmentos de red dividiendo los recursos de red entre varias subredes de capa 3.

**Un poco de historia.** Ethernet nació en 1973 en Xerox PARC (Robert Metcalfe) como un **bus de coaxial compartido** (10Base5): todos los equipos formaban un único dominio de colisión y cuantos más equipos, más colisiones. Se estandarizó como **IEEE 802.3** (1983).

![colision](img/colision1.png)

1 dominio de colisión

Unos años después fue sustituido por **10BaseT**, que utilizaba un `concentrador o hub` en lugar del cable troncal.

**Ventajas (hub):** 

1. El hub regenera la señal, útil en caso de interferencias. 
2. Si un cable falla solo desconecta a un solo equipo.

**Inconvenientes (hub):** 

1. Una trama de un equipo puede colisionar con una trama de otro. Ambas se convertirán en ruido que será retransmitido a todos los demás equipos. 
2. Solo un equipo puede enviar una trama cada vez, luego todos comparten el ancho de banda de la red.
3. Si un equipo transmite y no hay colisión la trama llega a todos los equipos, generando tráfico innecesario y reduciendo la seguridad.

![hub](img/Hub.png)

1 dominio de colisión

La topología física será en estrella, pero la topología lógica seguirá siendo en bus, ya que el hub retransmite las tramas por todos sus puertos. Al aumentar el número de equipos las redes Ethernet con hub se congestionaban.

La primera solución fue segmentar con **puentes (bridges)** que filtraban por MAC. **El puente** es un dispositivo de conexión con dos puertos capaz de filtrar tramas (retransmitir o no la trama que llega por un puerto al otro puerto en función de la dirección MAC de destino). Además, antes de retransmitir comprueba si el otro segmento de red está ocupado, en cuyo caso almacena la trama en memoria hasta que esté libre, así reduce las colisiones.

![puente](img/puente.png)

2 dominios de colisión

En 1990, Kalpana lanzó el primer **switch Ethernet** o conmutador comercial: un puente multipuerto con conmutación por hardware, por lo que son muy rápidos. La topología física es en estrella (switch en el centro), pero la topología lógica es punto a punto, es decir, *los switches solo retransmiten la trama por el puerto donde está el destinatario*.
Al igual que los puentes, *aíslan las colisiones*, mantienen el ancho de banda en cada puerto y *no generan tráfico innecesario*, por lo que aumentan el rendimiento de la red.

![switch](img/switch.png)

4 dominios de colisión.
El switch permite dividir la red aislando  dominios de colisión

En 1998 llegó **IEEE 802.1Q (VLAN)**, que permitió segmentar de forma lógica sin cambiar el cableado.

**Actualmente.** La segmentación ya no se limita al perímetro: se aplica **microsegmentación** (políticas por aplicación o por equipo, modelo *Zero Trust*) y VLAN/VXLAN en centros de datos y redes en la nube. Los switches de acceso son *gestionados*, con VLAN por función (usuarios, voz, invitados, servidores, IoT) y velocidades de 1 a 100 Gbps.

```mermaid
timeline
    title Evolución de la conectividad en capa 2
    1973 : Ethernet en bus coaxial (Xerox PARC)
    1983 : IEEE 802.3 - 10Base5/10BaseT con hubs
    1990 : Puentes y primer switch comercial (Kalpana)
    1998 : IEEE 802.1Q - VLAN
    Hoy : Microsegmentación, Zero Trust, switches gestionados 10/25/100G
```

### 1.1 Funcionamiento de un conmutador (switch)

Un **conmutador** es un dispositivo de **capa 2** (enlace de datos, modelo OSI) que reenvía tramas Ethernet en función de la **dirección MAC de destino**. Cada puerto es un **dominio de colisión** independiente (en full‑duplex no hay colisiones), pero todos los puertos pertenecen al mismo **dominio de broadcast** salvo que se segmente con VLAN.

Operaciones básicas:

1. **Aprender:** anota la MAC de origen de cada trama y el puerto por el que entra.
   
2. **Reenviar / filtrar:** si conoce la MAC de destino, envía la trama solo por ese puerto. El reenvio es la principal función del switch. Consiste en reenviar la trama que le llega por el puerto adecuado, usando su tabla MAC. El filtrado es cuando en lugar reenviar la trama decide descartarla. Situaciones en la que un swith realiza un filtrado:

   1. El switch nunca reenvía una trama por el puerto que llegó.
   2. Cuando detecta una trama corrupta por colisión.
   3. Cuando detecta un fallo en la comprobación de errores CRC.
   4. Cuando la dirección MAC o un puerto específico, que afecta al envío de la trama, es bloqueado mediante **seguridad de puerto.**  (en la práctica PR03_2_MAC_DHCPv4)
   
3. **Inundar (flooding):** si la MAC de destino es desconocida, broadcast o multicast, la envía por todos los puertos excepto por el de entrada. Cuando el equipo de destino reciba la trama, devolverá una respuesta, con lo que el switch ya sabe el puerto asociado a la MAC destino, y creará una fila en su tabla MAC. El switch también realiza la inundación si recibe una trama de difusión. En las tramas de difusión (broadcast) la MAC destino tiene valor: 0xFFFFFFFFFFFF.

4. **Evitar bucles con otros switches:** mediante STP. A veces es aconsejable `la conexión entre switches con cierta redundancia`, para evitar que alguno se congestione, o que un fallo de funcionamiento o suministro desconecte una parte de la red. Esta redundancia crea bucles que pueden suponer un problema, ya que las tramas de difusión pueden estar circulando indefinidamente por la red, provocando lo que se llama `tormenta de broadcast`.
Para evitar los bucles algunos switches incorporan el **protocolo STP (Spanning Tree Protocol)**, que elimina los bucles bloqueando determinadas interfaces de los switches que causan los bucles. El funcionamiento del protocolo es automático y transparente a los usuarios. El bloqueo de puertos es dinámico y puede cambiar si se producen variaciones en la red. Esto es posible porque los switches se comunican entre sí mediante tramas especiales.
Un inconveniente de este protocolo es que resulta lento, por lo que han aparecido variantes del mismo como **RSTP (Rapid Spanning Tree Protocol).**

5. **Aprendizaje de direcciones MAC:** el switch dispone de una tabla dinámica en memoria RAM, que asocia cada puerto con la dirección MAC del equipo conectado. En un principio la tabla está vacía. Cuando llega una trama al switch examina la dirección MAC de origen, si la dirección no está en la tabla MAC, este crea una nueva fila con la dirección MAC origen y el puerto por el que llegó la trama.

6. **Actualización de direcciones MAC:** las `entradas dinámicas` de la tabla MAC tienen un tiempo de vida predeterminado. Cuando ese tiempo expira, la entrada desaparece de la tabla. Sin embargo, cada vez que una trama llega al switch a través del mismo puerto, el contador se reinicia evitando que la entrada se borre.
En Packet Tracer el tiempo de vida de cada entrada dinámica es de 5 minutos.
Para evitar que las entradas desaparezcan, el administrador puede incluir `entradas estáticas` en la tabla MAC. Estas entradas no tienen tiempo de vida y permanecen en la tabla MAC mientras no se desconecte el puerto o el switch.

**Métodos de conmutación de tramas (técnicas de reenvío)**

| Método | Qué examina antes de reenviar | Característica |
|---|---|---|
| **Store‑and‑forward** | Trama completa (64‑1518 bytes) y CRC | Descarta tramas erróneas; mayor latencia. Habitual en redes corporativas |
| **Cut‑through** | Solo los 6 primeros bytes (MAC destino) | Mínima latencia; reenvía tramas erróneas. Pequeños grupos de trabajo |
| **Fragment‑free** | Los primeros 64 bytes | Evita propagar fragmentos de colisión |
| **Adaptativo** | Cambia de método según la tasa de errores | Equilibrio automático |


### 1.2 Dominios de colisión y de broadcast

- **Dominio de colisión:** conjunto de equipos cuyas tramas pueden colisionar al compartir el medio (CSMA/CD, half‑duplex).
- **Dominio de broadcast:** conjunto de equipos que reciben una trama de difusión (`FF:FF:FF:FF:FF:FF`) enviada por cualquiera de ellos.

| Dispositivo | Capa | Dominios de colisión | Dominios de broadcast |
|---|---|---|---|
| **Concentrador (hub)** | 1 | 1 para todos los puertos | 1 |
| **Conmutador (switch)** | 2 | **1 por puerto** | 1 (todos los puertos, salvo VLAN) |
| **Router** | 3 | 1 por interfaz | **1 por interfaz** (no reenvía broadcast) |
| **Switch con VLAN** | 2 | 1 por puerto | 1 por VLAN |

```mermaid
graph TD
    R[Router] --- SW1[Switch 1]
    R --- SW2[Switch 2]
    SW1 --- A[PC A]
    SW1 --- B[PC B]
    SW2 --- C[PC C]
    SW2 --- D[PC D]
```

En el esquema: **2 dominios de broadcast** (uno por interfaz del router) y **6 dominios de colisión** (uno por cada enlace punto a punto: 2 enlaces router‑switch y 4 enlaces switch‑PC). Los hubs aumentan la colisión; los switches la eliminan en full‑duplex, pero **no** limitan el broadcast: eso lo hacen los routers y las VLAN.

Consecuencias de un dominio de broadcast grande: más tráfico ARP/DHCP, uso de CPU de los equipos, menor seguridad y mayor impacto de una tormenta de broadcast.

### 1.3 Segmentación de la red y ventajas

**Segmentar** es dividir una red en partes más pequeñas (segmentos) para controlar el tráfico.

Tipos de segmentación:

| Tipo | Medio | Efecto |
|---|---|---|
| **Física** | Sustituir hubs por switches; añadir switches | Reduce dominios de colisión |
| **Lógica en capa 2** | **VLAN** | Divide el dominio de broadcast sin hardware adicional |
| **Lógica en capa 3** | Routers / subredes IP (ver UD2, subnetting) | Divide dominios de broadcast y permite filtrar (ACL) |

**Ventajas:**

- **Rendimiento:** reduce la congestión de la red, se mejora el rendimiento de la red, menos tráfico de difusión y colisiones; ancho de banda dedicado por puerto.
- **Seguridad:** aislamiento entre departamentos (alumnos, profesores, invitados, servidores) y posibilidad de aplicar filtros entre segmentos.
- **Administración:** equipos agrupados por función, no por ubicación física.
- **Fiabilidad:** un fallo o una tormenta de broadcast queda acotado a su segmento.
- **Escalabilidad y coste:** crecimiento ordenado y uso de la misma infraestructura física.
- **Minimiza el impacto de problemas de red:** se pueden determinar las áreas con mayor riesgo para agregar una capa adicional de seguridad y reducir el impacto de las debilidades cibernéticas.
- **Controla el acceso de usuarios:** las credenciales de invitados permiten a los visitantes de la red con permisos especiales acceder solo a segmentos de red autorizados. Esto protegerá los datos y los hará inaccesibles para los externos.

### 1.4 Segmentación lógica con VLAN

Una **VLAN** (IEEE 802.1Q) es un dominio de broadcast lógico dentro de uno o varios switches. Los equipos de distintas VLAN **no se comunican** sin un dispositivo de capa 3 (router o switch L3). Se suele asociar una subred IP a cada VLAN.

- **Puerto de acceso:** pertenece a una sola VLAN; la trama viaja sin etiqueta.
- **Puerto troncal (trunk):** transporta varias VLAN entre switches con etiqueta 802.1Q (4 bytes). Tiene una **VLAN nativa** (sin etiquetar).
- Rangos: VLAN 1 (por defecto, no se puede borrar), 2‑1001 (normal), 1006‑4094 (extendida).

```text
SW1(config)# vlan 10
SW1(config-vlan)# name ALUMNOS
SW1(config-vlan)# vlan 20
SW1(config-vlan)# name PROFESORES
SW1(config-vlan)# exit

SW1(config)# interface range fa0/1 - 10
SW1(config-if-range)# switchport mode access
SW1(config-if-range)# switchport access vlan 10

SW1(config)# interface gi0/1
SW1(config-if)# switchport mode trunk
SW1(config-if)# switchport trunk native vlan 99
SW1(config-if)# switchport trunk allowed vlan 10,20,99
```

Verificación: `show vlan brief`, `show interfaces trunk`, `show interfaces fa0/1 switchport`.

La comunicación entre VLAN requiere enrutamiento: *router‑on‑a‑stick* (subinterfaces con `encapsulation dot1Q <vlan>`) o un switch de capa 3 con interfaces `interface vlan X`.

### 1.5 Tipos de conmutadores

Clasificación por **software**

| Tipo | Descripción |
|---|---|
| **No gestionable** | Sin configuración (plug & play). Uso doméstico. |
| **Gestionable de capa 2 (administrable)** | Con CLI/web/SNMP: VLAN, STP, seguridad, QoS... (p. ej., Cisco IOS). |
| **Multicapa (capa 3)** | Además de conmutar, enrutan entre VLAN (IP) y pueden actuar en capas 4‑7. |

Clasificación por **hardware** :

| Tipo | Descripción |
|---|---|
| **Fijos** | Puertos y funciones fijos, sin posibilidad de ampliación. |
| **Apilables** | Se conectan por un puerto *stack* y funcionan como un único conmutador lógico con **una sola IP** de gestión. |
| **Modulares (chasis)** | Admiten tarjetas/módulos intercambiables; flexibles pero **más caros**. |

> **PoE** (Power over Ethernet, 802.3af/at/bt) no es un tipo de conmutador, sino una **característica** que puede tener cualquiera de ellos: alimenta por el cable de red a teléfonos IP, cámaras y puntos de acceso.

![tiposswitch](img/tswitch.png)

### 1.6 Conexión de conmutadores y estaciones de trabajo

- **Switch ↔ PC / servidor / impresora:** cable de par trenzado **directo** (straight‑through).
- **Switch ↔ switch:** históricamente cable **cruzado**; hoy **Auto‑MDIX** detecta el tipo de cable y permite usar directo o cruzado indistintamente.
- **Enlaces troncales (uplinks):** puertos GigabitEthernet o fibra (SFP) entre conmutadores.
- Limitación de longitud en cobre: **100 m** por segmento.
- Se pueden agregar enlaces con **EtherChannel** (LACP) para sumar ancho de banda y dar redundancia.

```mermaid
graph TD
    SW1[Switch SW1] ---|Gi0/1 - Gi0/1| SW2[Switch SW2]
    SW1 --- PC1[PC1]
    SW1 --- PC2[PC2]
    SW2 --- PC3[PC3]
    SW2 --- SRV[Servidor]
```

**Verificación de la conexión** (consola del switch):

```text
Switch# show interfaces status
Switch# show cdp neighbors
Switch# show ip interface brief
```

`show cdp neighbors` (o `show lldp neighbors`) permite descubrir qué equipo hay al otro lado de cada enlace.

---

## 2. Indicadores luminosos (LEDs)

*(CE-b: Se ha interpretado la información que proporcionan los «leds» del conmutador.)*

**Un poco de historia.** Los primeros equipos de red (hubs y puentes) solo tenían un LED de alimentación y otro de actividad por puerto. Con los switches gestionables, los fabricantes añadieron LEDs de **velocidad, dúplex, PoE** y estado del sistema, para diagnosticar a simple vista sin conectarse.

**Actualmente.** Los LEDs siguen siendo la **primera herramienta de diagnóstico** en el armario de comunicaciones: permiten ver si un enlace está activo (verde fijo), hay tráfico (verde parpadeante), un puerto está bloqueado por STP o deshabilitado (ámbar) y qué puertos alimentan dispositivos PoE (cámaras IP, teléfonos, puntos de acceso).

```mermaid
flowchart LR
    A[Mirar LED del puerto] --> B{¿Apagado?}
    B -- Sí --> C[Revisar cable, extremo remoto y shutdown]
    B -- No --> D{¿Ámbar?}
    D -- Sí --> E[STP bloqueando o port-security/err-disabled]
    D -- No --> F[Verde: enlace OK; parpadeo = tráfico]
```

Los conmutadores Cisco Catalyst tienen LEDs de sistema y un LED por puerto. El botón **MODE** cambia lo que muestran los LEDs de puerto (STAT, DUPLEX, SPEED, PoE).

| LED | Estado | Significado |
|---|---|---|
| **SYST** (sistema) | Apagado | Sin alimentación |
| | Verde | Funcionamiento normal |
| | Ámbar | Recibe alimentación pero no funciona correctamente (fallo) |
| **RPS** | Verde / ámbar / apagado | Fuente de alimentación redundante OK / fallo / no conectada |
| **Puerto (STAT)** | Apagado | Sin enlace (sin cable, extremo apagado) |
| | Verde fijo | Enlace activo |
| | Verde parpadeante | Actividad (tráfico) |
| | Verde/ámbar alterno | Fallo de enlace |
| | **Ámbar fijo** | Puerto bloqueado por **STP** (no reenvía) o shutdown por seguridad. Tras activarse, STP lo mantiene ámbar unos 30 s antes de ponerlo en verde. |
| | Ámbar parpadeante | Puerto bloqueado por STP con actividad (BPDU) |
| **Modo DUPLEX** | Apagado / verde | Half‑duplex / full‑duplex |
| **Modo SPEED** | Apagado / verde parpadeante / verde | 10 Mbps / 100 Mbps / 1000 Mbps |
| **Modo PoE** | Verde / ámbar parpadeante / apagado | Alimentando dispositivo / fallo PoE / sin PoE |

> Los colores exactos dependen del modelo; hay que consultar la guía de hardware del fabricante.

Ejemplo de diagnóstico: puerto en **ámbar fijo** ⇒ comprobar `show spanning-tree` y `show port-security` (puerto *blocking* o *err‑disabled*).

---

## 3. Acceso al modo de configuración

*(CE-c: Se han utilizado distintos métodos para acceder al modo de configuración del conmutador.)*

**Un poco de historia.** Los primeros equipos se configuraban **solo por el puerto de consola** (serie RS‑232) con un terminal. Después apareció la gestión remota por **Telnet** (texto plano, inseguro), la gestión por **SNMP** para monitorizar muchos equipos desde un NMS y las interfaces **web** para equipos sencillos. Los switches *no gestionables* (plug & play) no se configuran.

**Actualmente.** Se desaconseja Telnet y se usa **SSH**, **SNMPv3** (autenticación y cifrado) y HTTPS. La consola (hoy RJ45 o USB) se reserva para la configuración inicial y recuperación. En redes grandes se automatiza con **NETCONF/RESTCONF**, APIs y gestión en la nube (p. ej., Cisco Meraki).

```mermaid
flowchart TD
    PC[Administrador] -->|Cable de consola| C[Puerto consola: configuración inicial]
    PC -->|SSH 22| V[Líneas VTY: acceso remoto seguro]
    PC -->|HTTPS| W[Interfaz web]
    NMS[NMS] -->|SNMP| S[Agente SNMP / MIB]
    C --> SW((Conmutador))
    V --> SW
    W --> SW
    S --> SW
```

### 3.1 Métodos de acceso

| Método | Medio | Características |
|---|---|---|
| **Consola** (out‑of‑band) | Cable de consola (RJ‑45 a USB/DB‑9) + emulador de terminal (PuTTY, Tera Term, minicom) | No necesita red ni IP. Es el único acceso en la primera configuración. Parámetros: **9600 baudios, 8 bits de datos, sin paridad, 1 bit de stop, sin control de flujo**. |
| **Telnet** (in‑band) | Red, TCP/23 | Necesita IP en la VLAN de gestión. **Inseguro** (texto plano). |
| **SSH** (in‑band) | Red, TCP/22 | Cifrado. Método recomendado. |
| **Web (HTTP/HTTPS)** | Navegador | Interfaz gráfica; HTTPS preferible. |
| **SNMP** | Red, UDP/161 | Monitorización/gestión mediante gestor (ver UD2, apartado 8). |
| **Puerto AUX** | Módem | Raro en switches. |

En **Packet Tracer**: usar el cable de consola (azul celeste) desde el PC (puerto RS‑232) al puerto *Console* del switch y abrir **Desktop → Terminal**.

### 3.2 Modos de la CLI de Cisco IOS

| Modo | Prompt | Acceso | Descripción |
|---|---|---|---|
| Usuario | `Switch>` | Por defecto | Comandos limitados de consulta |
| Privilegiado | `Switch#` | `enable` | Todos los `show`, `copy`, `debug`... |
| Configuración global | `Switch(config)#` | `configure terminal` | Configuración del equipo |
| Configuración de interfaz | `Switch(config-if)#` | `interface fa0/1` | Parámetros del puerto |
| Configuración de línea | `Switch(config-line)#` | `line console 0` / `line vty 0 15` | Acceso consola y remoto |

Salir: `exit` (un nivel), `end` o `Ctrl+Z` (a modo privilegiado), `disable` (a modo usuario).

Ayudas de la CLI: `?` (ayuda contextual), **Tab** (autocompletar), abreviaturas (`conf t`), `Ctrl+C`, flechas ↑/↓ (historial), `no` delante de un comando para deshacerlo.

### 3.3 Configuración básica inicial

```text
Switch> enable
Switch# configure terminal
Switch(config)# hostname SW1
SW1(config)# no ip domain-lookup
SW1(config)# banner motd # Acceso solo a personal autorizado #

! Contraseñas
SW1(config)# enable secret Cl4ve_Priv
SW1(config)# service password-encryption
SW1(config)# line console 0
SW1(config-line)# password Cl4ve_Con
SW1(config-line)# login
SW1(config-line)# logging synchronous
SW1(config-line)# exit

! IP de gestión en la VLAN 1 (o VLAN de gestión dedicada)
SW1(config)# interface vlan 1
SW1(config-if)# ip address 192.168.1.2 255.255.255.0
SW1(config-if)# no shutdown
SW1(config-if)# exit
SW1(config)# ip default-gateway 192.168.1.1

! Descripción y velocidad/dúplex de un puerto
SW1(config)# interface fa0/1
SW1(config-if)# description Enlace a PC1
SW1(config-if)# speed auto
SW1(config-if)# duplex auto
SW1(config-if)# end
SW1# copy running-config startup-config
```

> Un switch de capa 2 no necesita IP para conmutar; la IP solo es necesaria para **gestionarlo de forma remota**.

**IP por DHCP** (en lugar de estática):

```text
SW1(config)# interface vlan 1
SW1(config-if)# ip address dhcp
SW1(config-if)# no shutdown
```

**El switch como servidor DHCP:**

```text
SW1(config)# ip dhcp excluded-address 192.168.1.1 192.168.1.10
SW1(config)# ip dhcp pool LAN1
SW1(dhcp-config)# network 192.168.1.0 255.255.255.0
SW1(dhcp-config)# default-router 192.168.1.1
SW1(dhcp-config)# dns-server 8.8.8.8
SW1(dhcp-config)# exit
SW1# show ip dhcp binding
```

`ip dhcp excluded-address` reserva direcciones que no se asignarán por DHCP (router, servidores) y `show ip dhcp binding` muestra las concesiones (IP ↔ MAC).

**Auto‑MDIX:** detecta el tipo de cable y adapta el puerto, por lo que no hace falta cable cruzado. Requiere velocidad y dúplex en automático:

```text
SW1(config-if)# speed auto
SW1(config-if)# duplex auto
SW1(config-if)# mdix auto
SW1(config-if)# no mdix auto     ! desactivarlo
```

### 3.4 Configurar acceso remoto seguro (SSH)

```text
SW1(config)# ip domain-name par.local
SW1(config)# username admin secret Cl4ve_Admin
SW1(config)# crypto key generate rsa modulus 2048
SW1(config)# ip ssh version 2
SW1(config)# line vty 0 15
SW1(config-line)# transport input ssh
SW1(config-line)# login local
SW1(config-line)# exec-timeout 5 0
```

Conexión desde un cliente: `ssh -l admin 192.168.1.2`.

---

## 4. Archivos de configuración y sistema operativo

*(CE-d: Se han identificado los archivos que guardan la configuración del conmutador. CE-g: Se ha actualizado el sistema operativo del conmutador.)*

**Un poco de historia.** Los primeros conmutadores almacenaban su configuración en memoria no volátil y se actualizaban cargando una imagen por consola (XMODEM). Posteriormente se generalizó la copia de archivos por **TFTP** y **FTP** a un servidor, lo que facilitó las copias de seguridad y las actualizaciones.

**Actualmente.** Se mantiene la distinción entre **running‑config** (RAM, se pierde al reiniciar) y **startup‑config** (NVRAM), y el IOS reside en la **flash**. Las copias se hacen con SCP/SFTP o USB y se automatizan con gestores de configuración (Ansible, Cisco DNA Center). Actualizar el IOS corrige vulnerabilidades y añade funciones, por lo que es una tarea periódica de seguridad.

```mermaid
flowchart LR
    F[(Flash: IOS)] -->|arranque| R[RAM: running-config]
    N[(NVRAM: startup-config)] -->|carga| R
    R -->|copy running-config startup-config| N
    N -->|copy ... tftp| T[Servidor TFTP/SCP]
    T -->|copy tftp flash| F
```

### 4.1 Archivos y memorias

| Elemento | Memoria | Contenido | ¿Persistente? |
|---|---|---|---|
| **running-config** | RAM | Configuración activa en ejecución | No (se pierde al reiniciar) |
| **startup-config** | NVRAM | Configuración que se carga al arrancar | Sí |
| **Imagen IOS** (`.bin`) | Flash | Sistema operativo del switch (p. ej. `c2960-lanbasek9-mz.150-2.SE.bin`) | Sí |
| **vlan.dat** | Flash | Base de datos de VLAN | Sí |
| **ROMMON / bootloader** | ROM | Arranque y recuperación | Sí |

Comandos de consulta:

```text
SW1# show running-config
SW1# show startup-config
SW1# show flash:            ! o dir flash:
SW1# show version           ! versión de IOS, uptime, memoria, imagen, registro de configuración
```

### 4.2 Copias de seguridad y restauración

```text
! Guardar la configuración
SW1# copy running-config startup-config

! Copia de seguridad a un servidor TFTP
SW1# copy running-config tftp:
Address or name of remote host []? 192.168.1.10
Destination filename [sw1-confg]? sw1-backup.cfg

! Restaurar desde TFTP
SW1# copy tftp: running-config
SW1# copy tftp: startup-config

! Borrar la configuración (volver a valores de fábrica)
SW1# erase startup-config
SW1# delete flash:vlan.dat
SW1# reload
```

Otros destinos posibles: `flash:`, `usbflash0:`, `ftp:`, `scp:`.

### 4.3 Actualización del sistema operativo (IOS)

Procedimiento:

1. Descargar la imagen desde el sitio del fabricante (requiere cuenta/contrato) y comprobar el **hash MD5/SHA** y la compatibilidad con el hardware y memoria Flash.
2. Realizar **copia de seguridad** de la configuración.
3. Comprobar el espacio libre en Flash: `show flash:`.
4. Copiar la imagen nueva desde un servidor TFTP/FTP/SCP.
5. Indicar la imagen de arranque y reiniciar.
6. Verificar con `show version`.

```text
SW1# show version
SW1# show flash:
SW1# copy tftp: flash:
Address or name of remote host []? 192.168.1.10
Source filename []? c2960-lanbasek9-mz.152-7.E3.bin
Destination filename [c2960-lanbasek9-mz.152-7.E3.bin]?

SW1# verify /md5 flash:c2960-lanbasek9-mz.152-7.E3.bin

SW1# configure terminal
SW1(config)# boot system flash:c2960-lanbasek9-mz.152-7.E3.bin
SW1(config)# end
SW1# copy running-config startup-config
SW1# show boot
SW1# reload
...
SW1# show version
```

En switches con **IOS XE / archivos .bin de instalación** se usa `archive download-sw` o `install add file ... activate commit`. Si la actualización falla, se puede recuperar desde **ROMMON** (`switch:`), arrancando una imagen desde USB/TFTP.

> Se debe disponer de una imagen anterior en Flash para poder volver atrás, y no apagar el equipo durante el proceso.

---

## 5. Tabla de direcciones MAC

*(CE-e: Se ha administrado la tabla de direcciones MAC del conmutador.)*

**Un poco de historia.** Los puentes de los años 80 ya aprendían direcciones MAC en una pequeña tabla por software. El switch trasladó este proceso a **hardware** (ASIC y memoria CAM), logrando reenviar tramas a velocidad de cable. La tabla guarda MAC, VLAN y puerto, y las entradas dinámicas caducan por inactividad (*aging*, 300 s por defecto).

**Actualmente.** Las tablas llegan a decenas de miles de entradas. Esto abre la puerta a ataques de **MAC flooding** (saturar la tabla para que el switch actúe como hub) y **MAC spoofing**, que se mitigan con entradas estáticas, *port security* y 802.1X.

```mermaid
sequenceDiagram
    participant A as PC A (Fa0/1)
    participant S as Switch
    participant B as PC B (Fa0/2)
    A->>S: Trama (origen MAC-A, destino MAC-B)
    Note over S: Aprende MAC-A en Fa0/1. MAC-B desconocida
    S->>B: Inundación por todos los puertos menos Fa0/1
    B->>S: Respuesta (origen MAC-B)
    Note over S: Aprende MAC-B en Fa0/2
    A->>S: Nueva trama a MAC-B
    S->>B: Reenvío selectivo solo por Fa0/2
```

### 5.1 Aprendizaje y reenvío

La tabla MAC (también llamada **CAM table**) asocia cada dirección MAC con un puerto y una VLAN. Las entradas dinámicas se borran tras un tiempo de inactividad (**aging time**, 300 s por defecto).

Tipos de entradas:

- **Dinámicas:** aprendidas automáticamente.
- **Estáticas:** configuradas por el administrador; no caducan.
- **Seguras (port security):** vinculadas a seguridad de puerto.

### 5.2 Configuración dinámica y estática

| | Dinámica | Estática |
|---|---|---|
| Alta | Automática (MAC de origen de las tramas) | Manual: `mac address-table static` |
| Caducidad | Sí (aging time, 300 s) | No (hasta borrarla) |
| Persistencia | Se pierde al reiniciar | Se guarda en la running/startup-config |
| Uso | Funcionamiento normal | Servidores, impresoras, routers; evitar inundación; seguridad |
| Seguridad | Vulnerable a MAC flooding / suplantación | Más control; se complementa con port security (sticky) |

### 5.3 Administración y verificación de la tabla

```text
! Ver la tabla
SW1# show mac address-table
SW1# show mac address-table dynamic
SW1# show mac address-table interface fa0/1
SW1# show mac address-table address 0001.4a2b.3c4d
SW1# show mac address-table count
SW1# show mac address-table aging-time

! Borrar entradas dinámicas
SW1# clear mac address-table dynamic
SW1# clear mac address-table dynamic interface fa0/1
SW1# clear mac address-table dynamic address 0001.4a2b.3c4d

! Añadir una entrada estática
SW1(config)# mac address-table static 0001.4a2b.3c4d vlan 1 interface fa0/1
SW1(config)# mac address-table static 0001.4a2b.3c4d vlan 1 interface fa0/1 auto-learn

! Eliminar una entrada estática
SW1(config)# no mac address-table static 0001.4a2b.3c4d vlan 1 interface fa0/1

! Cambiar el tiempo de envejecimiento
SW1(config)# mac address-table aging-time 600
```

Ejemplo de salida:

```text
          Mac Address Table
-------------------------------------------
Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
   1    0001.4a2b.3c4d    DYNAMIC     Fa0/1
   1    0002.1730.aa01    DYNAMIC     Fa0/2
   1    0090.0c12.34ab    STATIC      Fa0/3
```

**Comprobación práctica:** al ejecutar un `ping` entre dos PC, la tabla se rellena. Tras `clear mac address-table dynamic` aparece vacía y se vuelve a aprender con el siguiente tráfico.

---

## 6. Seguridad de puerto (Port Security)

*(CE-f: Se ha configurado la seguridad del puerto.)*

**Un poco de historia.** En las redes antiguas bastaba con tener acceso físico a una toma de red para conectarse. Al crecer los ataques en capa 2 (MAC flooding, suplantación, conexión de equipos no autorizados), los fabricantes incorporaron **port security**, que limita qué y cuántas MAC pueden usar un puerto.

**Actualmente.** Port security es una medida básica de **hardening** en puertos de acceso, que se complementa con **IEEE 802.1X** (autenticación por usuario/certificado), DHCP Snooping, Dynamic ARP Inspection y el apagado de puertos sin uso.

```mermaid
flowchart TD
    T[Trama entra por el puerto] --> Q{¿MAC permitida y por debajo del máximo?}
    Q -- Sí --> OK[Se reenvía]
    Q -- No --> V{Modo de violación}
    V -- protect --> P[Descarta sin aviso]
    V -- restrict --> R[Descarta y registra]
    V -- shutdown --> X[Puerto err-disabled]
    X -->|shutdown / no shutdown| OK
```

### 6.1 Conceptos

Port Security limita **qué direcciones MAC y cuántas** pueden usar un puerto de acceso, evitando conexiones no autorizadas, ataques de saturación de la tabla MAC (**MAC flooding**) y la suplantación de MAC.

- Solo funciona en puertos **de acceso** o troncales estáticos (no dinámicos: hay que desactivar DTP con `switchport mode access`).
- **Tipos de direcciones seguras:**
  - **Estática:** `switchport port-security mac-address <MAC>`.
  - **Dinámica:** aprendida, se pierde al reiniciar.
  - **Sticky:** aprendida dinámicamente y guardada en la running-config (hay que guardarla en la startup-config).
- **Modos de violación** (cuando se supera el máximo o aparece una MAC no autorizada):

| Modo | Descarta tráfico infractor | Registra (syslog) | Contador de violaciones | Deshabilita el puerto |
|---|---|---|---|---|
| **protect** | Sí | No | No | No |
| **restrict** | Sí | Sí | Sí | No |
| **shutdown** (por defecto) | Sí | Sí | Sí | **Sí** (err‑disabled) |

### 6.2 Configuración

```text
SW1(config)# interface fa0/1
SW1(config-if)# switchport mode access
SW1(config-if)# switchport port-security
SW1(config-if)# switchport port-security maximum 2
SW1(config-if)# switchport port-security mac-address sticky
SW1(config-if)# switchport port-security mac-address 0001.4a2b.3c4d
SW1(config-if)# switchport port-security violation shutdown
SW1(config-if)# switchport port-security aging time 10
SW1(config-if)# switchport port-security aging type inactivity
```

Configuración para un rango de puertos:

```text
SW1(config)# interface range fa0/1 - 24
SW1(config-if-range)# switchport mode access
SW1(config-if-range)# switchport port-security
```

### 6.3 Verificación y recuperación de un puerto err-disabled

```text
SW1# show port-security
SW1# show port-security interface fa0/1
SW1# show port-security address
SW1# show interfaces fa0/1 status
SW1# show running-config interface fa0/1
```

Si se produce una violación en modo *shutdown*, el puerto pasa a **err‑disabled** (LED ámbar). Para recuperarlo:

```text
SW1(config)# interface fa0/1
SW1(config-if)# shutdown
SW1(config-if)# no shutdown
```

(Primero hay que retirar el dispositivo no autorizado.) También se puede configurar la recuperación automática:

```text
SW1(config)# errdisable recovery cause psecure-violation
SW1(config)# errdisable recovery interval 300
```

### 6.4 Buenas prácticas en puertos

- Apagar los puertos no usados: `shutdown`.
- Moverlos a una VLAN sin uso (*blackhole*), distinta de la VLAN 1 y de la nativa.
- `switchport mode access` y `switchport nonegotiate` en puertos de usuario.
- Mantener la gestión en una VLAN dedicada y usar SSH.
- Activar **BPDU Guard** y **PortFast** en puertos de usuario (apartado 9.3).

---

## 7. Seguimiento de incidencias: comandos show y diagnóstico

*(CE-h: Se han utilizado los comandos proporcionados por el sistema operativo del conmutador que permiten hacer el seguimiento de posibles incidencias.)*

**Un poco de historia.** Al principio el diagnóstico consistía en cambiar cables y observar LEDs. La CLI de los conmutadores incorporó los comandos **show**, el registro de eventos (*syslog*) y SNMP, permitiendo saber qué ocurre sin interrumpir el servicio.

**Actualmente.** El seguimiento combina la CLI con **syslog centralizado**, monitorización (SNMP, NetFlow, telemetría en streaming) y herramientas como Zabbix o PRTG. Dos problemas clásicos siguen siendo los fallos de **velocidad/dúplex** y los cables defectuosos; **Auto‑MDIX** evita problemas por usar un cable directo en lugar de cruzado.


```mermaid
flowchart LR
    A[1. Predecir el funcionamiento normal] --> B[2. Aislar el problema]
    B --> C[3. Analizar causas y corregir]
    C --> D[Verificar con show]
    D -->|persiste| B
```

### 7.1 Comandos de verificación

| Objetivo | Comando |
|---|---|
| Estado resumido de interfaces | `show ip interface brief`, `show interfaces status` |
| Detalle de una interfaz (errores, velocidad, dúplex) | `show interfaces fa0/1` |
| Contadores de errores | `show interfaces counters errors` |
| Versión de IOS, hardware, uptime | `show version` |
| Configuración activa | `show running-config` |
| Vecinos | `show cdp neighbors [detail]`, `show lldp neighbors` |
| Tabla MAC | `show mac address-table` |
| VLAN y troncales | `show vlan brief`, `show interfaces trunk` |
| Seguridad de puerto | `show port-security [interface x]` |
| STP | `show spanning-tree [vlan x]` |
| Registro de eventos (log) | `show logging` |
| Puertos err‑disabled | `show interfaces status err-disabled` |
| Entorno (temperatura, ventiladores, fuente) | `show environment` |
| Usuarios conectados | `show users` |
| Sesiones Telnet/SSH abiertas desde el switch | `show sessions` |
| Nivel de privilegio actual | `show privilege` |
| Parámetros de la línea de terminal | `show terminal` |
| Fecha y hora del sistema | `show clock` |
| Pruebas de conectividad | `ping`, `traceroute` |

### 7.2 Errores típicos en interfaces

Estados de `show interfaces`:

| Estado (línea / protocolo) | Causa probable |
|---|---|
| `administratively down / down` | Puerto con `shutdown` |
| `down / down` | Cable desconectado o dañado, extremo apagado |
| `up / down` | Problema de enlace (encapsulación, velocidad o dúplex) |
| `up / up` | Operativo |
| `err-disabled` | Port security, BPDU guard, bucle... |

Contadores importantes:

- **CRC / input errors:** cable defectuoso, interferencias o discrepancia de dúplex.
- **Runts / giants:** tramas demasiado cortas/largas (colisiones, MTU).
- **Collisions / late collisions:** discrepancia de dúplex (half/full) o cable demasiado largo.
- **Output drops:** congestión.

Un **duplex mismatch** (un extremo half y otro full) provoca lentitud y errores. Se soluciona con `duplex auto` / `speed auto` en ambos extremos.

### 7.3 Metodología de resolución

1. **Capa 1:** LEDs, cable, puerto, `show interfaces status`.
2. **Capa 2:** dúplex, VLAN, troncales, STP, tabla MAC, port‑security.
3. **Capa 3:** IP, máscara y puerta de enlace en equipos y en la VLAN de gestión (`ping`).
4. Consultar `show logging` para ver eventos con su gravedad (0‑7) y registro horario.
5. Documentar los cambios y guardar la configuración.

Registro remoto y hora (opcional):

```text
SW1(config)# logging host 192.168.1.10
SW1(config)# service timestamps log datetime msec
SW1(config)# logging buffered 16384
```

---

## 8. Spanning Tree Protocol (STP)

*(CE-i: Se ha verificado el funcionamiento del Spanning Tree Protocol en un conmutador.)*

**Un poco de historia.** STP fue ideado por **Radia Perlman** (DEC, 1985) para evitar bucles en redes con puentes, y se estandarizó como **IEEE 802.1D** (1990). Su convergencia era lenta (30‑50 s), por lo que apareció **RSTP (802.1w, 2001)**, integrado en 802.1D‑2004, y **MSTP (802.1s)**, que agrupa VLAN en instancias. Cisco desarrolló PVST+ y Rapid‑PVST+ (un árbol por VLAN).

**Actualmente.** Se usa **Rapid‑PVST+ o MSTP** en las redes de acceso, junto con PortFast y BPDU Guard. En los centros de datos modernos se evita STP con arquitecturas **leaf‑spine** (L3 + VXLAN) o agregación de enlaces (EtherChannel/MLAG).

```mermaid
timeline
    title Evolución de STP
    1985 : Algoritmo de Radia Perlman (DEC)
    1990 : IEEE 802.1D (STP)
    1998 : PVST+ (Cisco, un árbol por VLAN)
    2001 : IEEE 802.1w (RSTP)
    2002 : IEEE 802.1s (MSTP)
    Hoy : Rapid-PVST+, MSTP y leaf-spine
```
**STP** se ejecuta siempre en un switch gestionable de Cisco, aunque esté solo, pero `solo tiene efecto cuando hay caminos redundantes (bucles)`.

* *Un solo switch:* STP está activo, pero el switch es su propia raíz y no bloquea nada. No hay nada que decidir.
* *Varios switches unidos en cadena o árbol, sin bucles:* STP elige una raíz, pero no bloquea ningún puerto porque no hay enlaces redundantes.
* *Varios switches con enlaces redundantes (anillo, triángulo, doble enlace):* aquí STP bloquea los puertos necesarios para romper el bucle. Es el caso del ejemplo del apartado 9.
  
### 8.1 Problema: bucles en capa 2

La redundancia de enlaces entre switches evita puntos únicos de fallo, pero crea **bucles**. Las tramas Ethernet no tienen TTL, por lo que provocan:

- **Tormentas de broadcast** (broadcast storms) que saturan la red y las CPU.
- **Tramas duplicadas.**
- **Inestabilidad de la tabla MAC** (una misma MAC aprendida alternativamente en distintos puertos).

**STP (IEEE 802.1D)** crea una topología **lógica sin bucles (árbol)** bloqueando los puertos redundantes, y los activa si falla el enlace principal.

### 8.2 Funcionamiento de STP (802.1D)

1. Los switches intercambian **BPDU** (Bridge Protocol Data Unit) cada **2 s** (hello time) a la dirección multicast `01:80:C2:00:00:00`.
2. Se elige un **puente raíz (root bridge)** por VLAN.
3. Cada switch no raíz elige su **puerto raíz (RP)**: el de menor coste hacia el raíz.
4. En cada segmento se elige un **puerto designado (DP)**.
5. El resto de puertos pasan a **bloqueado (alternate)**.

Todos los puertos del puente raíz son designados.

**Costes por velocidad (STP clásico, 802.1D):**

| Velocidad | Coste |
|---|---|
| 10 Mbps | 100 |
| 100 Mbps | 19 |
| 1 Gbps | 4 |
| 10 Gbps | 2 |

**Estados de puerto en 802.1D:**

| Estado | Reenvía tramas | Aprende MAC | Duración |
|---|---|---|---|
| Blocking | No | No | 20 s (max age) |
| Listening | No | No | 15 s (forward delay) |
| Learning | No | Sí | 15 s (forward delay) |
| Forwarding | Sí | Sí | — |
| Disabled | No | No | — |

La convergencia total puede tardar **30–50 s**.

### 8.3 Variantes de STP

| Variante | Estándar | Características |
|---|---|---|
| **STP** | 802.1D | Una sola instancia, convergencia lenta |
| **PVST+** | Cisco | Una instancia por VLAN (**modo por defecto en Catalyst**) |
| **RSTP** | 802.1w | Convergencia rápida (pocos segundos). Estados: discarding, learning, forwarding. |
| **Rapid PVST+** | Cisco | RSTP por VLAN |
| **MSTP** | 802.1s | Agrupa varias VLAN en pocas instancias |

Activar Rapid PVST+:

```text
SW1(config)# spanning-tree mode rapid-pvst
```

STP está activo por defecto en todas las VLAN. Para desactivarlo o reactivarlo en una VLAN (no recomendable salvo pruebas):

```text
SW1(config)# no spanning-tree vlan 1
SW1(config)# spanning-tree vlan 1
```

### 8.4 Verificación de STP

```text
SW1# show spanning-tree
SW1# show spanning-tree vlan 1
SW1# show spanning-tree summary
SW1# show spanning-tree interface fa0/1 detail
SW1# show spanning-tree root
```

Ejemplo de salida (resumida):

```text
VLAN0001
  Spanning tree enabled protocol ieee
  Root ID    Priority    32769
             Address     0001.4a2b.3c4d
             Cost        19
             Port        1(FastEthernet0/1)
  Bridge ID  Priority    32769  (priority 32768 sys-id-ext 1)
             Address     0002.1730.aa01

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------
Fa0/1            Root FWD 19        128.1    P2p
Fa0/2            Altn BLK 19        128.2    P2p
```

Cómo interpretarla:

- **Root ID** = datos del puente raíz. Si coincide con *Bridge ID*, el switch local es el raíz (en la salida aparece *"This bridge is the root"*).
- **Role:** Root, Desg (designado), Altn (alternativo).
- **Sts:** FWD (reenviando) o BLK (bloqueado).

**Prueba de funcionamiento:** desconectar (o hacer `shutdown`) el enlace activo y comprobar con `show spanning-tree` que el puerto bloqueado pasa a *Forwarding*, y que hay conectividad (`ping` continuo) con una breve interrupción.

---

## 9. Selección del puente raíz

*(CE-j: Se han modificado los parámetros que determinan el proceso de selección del puente raíz.)*

**Un poco de historia.** Con la configuración por defecto (prioridad 32768), gana la raíz el switch con **menor MAC**, que suele ser el más antiguo, no necesariamente el mejor situado. Por eso se aprendió a **elegir la raíz manualmente**.

**Actualmente.** Se fija el puente raíz en el switch de **núcleo/distribución** (`root primary`) y un respaldo (`root secondary`), de modo que el tráfico siga el camino más corto y predecible. Se protege la raíz con **Root Guard** y los puertos de acceso con BPDU Guard.

```mermaid
flowchart TD
    A[BPDU: prioridad + MAC] --> B{¿Menor Bridge ID?}
    B -- Sí --> R[Puente raíz]
    B -- No --> C[Puertos raíz: menor coste hacia la raíz]
    C --> D[Puertos designados]
    D --> E[Resto: bloqueados]
```

### 9.1 Bridge ID y proceso de elección

El **Bridge ID (BID)** tiene 8 bytes:

```text
| Prioridad (4 bits) | Extended System ID = nº VLAN (12 bits) | Dirección MAC (48 bits) |
```

- Prioridad por defecto: **32768**. Se modifica en **múltiplos de 4096** (0, 4096, 8192 … 61440).
- BID efectivo = prioridad + nº de VLAN (VLAN 10 → 32768 + 10 = 32778).
- Gana el **BID más bajo**: primero la prioridad; en caso de empate, la **MAC más baja** (suele ser el switch más antiguo, normalmente no deseado).

**Desempate para elegir puertos:** menor coste hasta la raíz → menor BID del switch vecino → menor prioridad de puerto → menor número de puerto.

Por ello conviene **elegir el puente raíz manualmente** (núcleo o distribución, switch potente y central) y un **puente raíz secundario** de respaldo.

### 9.2 Modificar la prioridad y el coste

```text
! Prioridad manual (múltiplo de 4096)
SW1(config)# spanning-tree vlan 1 priority 4096
SW2(config)# spanning-tree vlan 1 priority 8192

! Macros: el switch calcula la prioridad
SW1(config)# spanning-tree vlan 1 root primary      ! prioridad 24576 o inferior a la actual
SW2(config)# spanning-tree vlan 1 root secondary    ! prioridad 28672

! Modificar el coste de un puerto (influye en la elección del puerto raíz)
SW3(config)# interface fa0/2
SW3(config-if)# spanning-tree cost 10

! Modificar la prioridad de puerto (0-240, múltiplos de 16; por defecto 128)
SW3(config-if)# spanning-tree port-priority 64
```

Comprobación:

```text
SW1# show spanning-tree vlan 1
SW1# show spanning-tree root
```

Resultado esperado: *"This bridge is the root"* en SW1 y el cambio de roles de los puertos en el resto.

**Ejemplo**
![stp](IMG/STP.png)

En la figura se ha alcanzo el estado de convergencia.

Con la configuración por defecto (prioridad 32768 en todos), **Switch2** (MAC `0002.4A98.DA4D`) es elegido puente raíz por tener la MAC más baja. Sin embargo, no es el mejor situado: el tráfico recorre caminos más largos. Se desea que la raíz sea **Switch1** (MAC `0007.EC4A.7174`), que está en una posición más central, y para ello se usa `root primary`:

```text
Switch1(config)# spanning-tree vlan 1 root primary
Switch1# show spanning-tree
```

Ocurre que `show spanning-tree` muestra la prioridad como **24577**: en este caso `root primary` ha fijado 24576 (suficiente para ganar a 32768) y se le suma el ID de la VLAN 1 (*system ID extension*). Switch1 pasa a ser la raíz porque 24577 < 32769 (el valor de Switch2 con VLAN 1), y las rutas pasan a ser las más cortas.

> `root primary` **no fija siempre 24576**: el IOS elige 24576 si con ese valor el switch gana la elección; si otro switch ya tiene una prioridad igual o inferior, calcula un valor más bajo que el de la raíz actual (en pasos de 4096). Si se quiere un valor concreto, se usa `spanning-tree vlan 1 priority <valor>`.

### 9.3 Protección: PortFast y BPDU Guard

- **PortFast:** el puerto de acceso pasa directamente a *forwarding* (sin los 30 s de listening/learning). **Solo para puertos con equipos finales.**
- **BPDU Guard:** si un puerto con PortFast recibe una BPDU (alguien conectó un switch), lo deja en **err‑disabled**.
- **Root Guard:** impide que un puerto reciba BPDU superiores y cambie el puente raíz.

```text
SW1(config)# interface range fa0/1 - 24
SW1(config-if-range)# spanning-tree portfast
SW1(config-if-range)# spanning-tree bpduguard enable

! Global para todos los puertos de acceso
SW1(config)# spanning-tree portfast default
SW1(config)# spanning-tree portfast bpduguard default

! En enlaces hacia switches que nunca deben ser raíz
SW1(config-if)# spanning-tree guard root
```

### 9.4 Conclusión: cómo interactúan los apartados 8 y 9

Los apartados 8 y 9 son las dos fases de una misma tarea: **verificar** el árbol que STP construye solo y **modificarlo** cuando no es el que conviene.

```mermaid
flowchart LR
    A[STP automático<br>prioridad 32768 + menor MAC] --> B[show spanning-tree:<br>¿quién es la raíz? ¿qué puertos bloqueados?]
    B --> C{¿Es la raíz y los<br>caminos adecuados?}
    C -- Sí --> D[Dejarlo y documentarlo]
    C -- No --> E[root primary / secondary,<br>priority, cost]
    E --> F[STP recalcula el árbol]
    F --> B
```

1. **STP actúa por sí solo** (apartado 8): elige la raíz, los puertos raíz y designados y bloquea los enlaces redundantes. Con los valores por defecto la raíz la decide la **MAC más baja**, que no tiene por qué ser el mejor switch.
2. **Se comprueba** con `show spanning-tree` (CE‑i): quién es la raíz, qué puertos están bloqueados y si el camino es el esperado.
3. **Se modifica** si hace falta (apartado 9, CE‑j): se fija la raíz en el switch de núcleo/distribución (`root primary`) y un respaldo (`root secondary`), y se ajusta coste o prioridad de puerto si se quiere otro camino.
4. **Se vuelve a verificar**: al cambiar un parámetro STP recalcula el árbol, por lo que hay que comprobar el resultado con los mismos comandos del apartado 8.

**¿Por qué?** Una raíz mal elegida alarga los caminos, concentra el tráfico en enlaces no previstos y, si el switch raíz es un equipo periférico o antiguo, un fallo en él reconfigura toda la red. Elegir la raíz de forma deliberada hace el comportamiento **predecible**, con rutas cortas y una raíz de respaldo. Las protecciones de 9.3 (PortFast, BPDU Guard, Root Guard) evitan que un equipo conectado por error altere el árbol que se ha diseñado.

---

## 10. Resumen de comandos

| Función | Comando |
|---|---|
| Crear VLAN / asignar puerto | `vlan <id>` + `name`; `switchport access vlan <id>` |
| Troncal | `switchport mode trunk`, `switchport trunk allowed vlan` |
| Modo privilegiado / configuración | `enable` / `configure terminal` |
| Nombre y contraseñas | `hostname`, `enable secret`, `line console 0`, `line vty 0 15` |
| IP de gestión | `interface vlan 1` + `ip address` |
| Guardar configuración | `copy running-config startup-config` |
| Copia a TFTP | `copy running-config tftp:` |
| Actualizar IOS | `copy tftp: flash:`, `boot system flash:<imagen>`, `reload` |
| Tabla MAC | `show mac address-table`, `clear mac address-table dynamic` |
| Port security | `switchport port-security [maximum\|mac-address sticky\|violation]` |
| Diagnóstico | `show interfaces`, `show interfaces status`, `show logging`, `show version` |
| STP | `show spanning-tree`, `spanning-tree mode rapid-pvst` |
| Puente raíz | `spanning-tree vlan <id> priority <n>`, `root primary` |
| Protección STP | `spanning-tree portfast`, `spanning-tree bpduguard enable` |

---

