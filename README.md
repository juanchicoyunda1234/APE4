# APE4: Construcción y verificación de una red sencilla con IPv4, tablas MAC, ARP y RIP v2

**Universidad Técnica de Ambato** · Facultad de Ingeniería en Sistemas, Electrónica e Industrial · Carrera de Software
**Asignatura:** Introducción a Redes · **Docente:** Ing. Daniel Maldonado-Ruiz, Ph.D.
**Nivel y paralelo:** 3B · **Ciclo académico:** Agosto - Diciembre 2026

## Integrantes

- Altamirano Segovia Jullisa Brigitte
- Chico Yunda Juan Carlos
- Ramírez Tigse Ruth Betzabeth
- Tuza Quinatoa Edith Noemi

## Contenido del repositorio

| Archivo o carpeta | Descripción |
|---|---|
| `APE4_configurada.pkt` | Topología configurada en Cisco Packet Tracer 9.0.1 (direccionamiento IPv4 y RIP v2) |
| `APE4_capturas_desde_cero/` | 40 capturas numeradas de cada etapa de la práctica |
| `README.md` | Este archivo |

## Cómo abrir la práctica

1. Abrir `APE4_configurada.pkt` con **Cisco Packet Tracer 9.0.1** o una versión posterior.
2. **Contraseñas:** los cuatro switches piden la contraseña **12345** en la consola y al ejecutar `enable`. Los routers no tienen contraseña.
3. La configuración de los routers está guardada en la NVRAM (`write memory`), así que se conserva al abrir el archivo.

## Cómo se hizo

El archivo inicial, con la topología entregada por el docente, lo aportó una compañera del grupo. Sobre ese archivo se borró toda la configuración de routers y PCs y la práctica se rehízo **desde cero**, sin modificar dispositivos ni cables, en este orden:

1. Análisis de la topología.
2. Direccionamiento IPv4 en PCs e interfaces de routers (`no shutdown`).
3. Verificación de la conectividad local antes de RIP.
4. Configuración de RIP v2 en los tres routers.
5. Verificación de las tablas de enrutamiento con `show ip route`.
6. Pruebas de conectividad entre redes con `ping`, `tracert` y Add Simple PDU.
7. Observación de la tabla MAC (`show mac address-table`) y de las tablas ARP (`arp -a`, `show arp`).
8. Recorrido de un paquete en modo Simulation.

## Topología

Tres routers Cisco 2811 unidos en triángulo por enlaces seriales, cuatro switches Cisco 2960-24TT y siete PCs. La topología no incluye servidores; en las pruebas que piden un servidor remoto se usó PC3 (192.168.40.10).

| Red | Tipo | Router (interfaz) | Equipos |
|---|---|---|---|
| 192.168.10.0/24 | LAN | R_A Fa0/0 | PC0, PC4 (Switch2) |
| 192.168.20.0/24 | LAN | R_A Fa0/1 | PC1, PC6 (Switch0) |
| 192.168.30.0/24 | LAN | R_C Fa0/0 | PC2, PC5 (Switch1) |
| 192.168.40.0/24 | LAN | R_C Fa0/1 | PC3 (Switch3) |
| 192.168.50.0/24 | Serial | R_A Se0/0/0 y R_B Se0/0/0 | Enlace A-B |
| 192.168.60.0/24 | Serial | R_B Se0/0/1 y R_C Se0/0/1 | Enlace B-C |
| 192.168.70.0/24 | Serial | R_A Se0/1/0 y R_C Se0/1/0 | Enlace A-C |

## Direccionamiento IPv4

Máscara uniforme 255.255.255.0 (/24), sin VLSM. La puerta de enlace de cada LAN es la dirección .1. En los enlaces seriales R_A usa .10, R_B .20 y R_C .30.

| Dispositivo | Interfaz | Dirección IP | Gateway |
|---|---|---|---|
| R_A | Fa0/0 / Fa0/1 | 192.168.10.1 / 192.168.20.1 | No aplica |
| R_A | Se0/0/0 / Se0/1/0 | 192.168.50.10 / 192.168.70.10 | No aplica |
| R_B | Se0/0/0 / Se0/0/1 | 192.168.50.20 / 192.168.60.20 | No aplica |
| R_C | Fa0/0 / Fa0/1 | 192.168.30.1 / 192.168.40.1 | No aplica |
| R_C | Se0/0/1 / Se0/1/0 | 192.168.60.30 / 192.168.70.30 | No aplica |
| PC0 / PC4 | Fa0 | 192.168.10.10 / 192.168.10.12 | 192.168.10.1 |
| PC1 / PC6 | Fa0 | 192.168.20.10 / 192.168.20.12 | 192.168.20.1 |
| PC2 / PC5 | Fa0 | 192.168.30.10 / 192.168.30.12 | 192.168.30.1 |
| PC3 | Fa0 | 192.168.40.10 | 192.168.40.1 |

## Configuración de RIP v2

```
R_A(config)#router rip
R_A(config-router)#version 2
R_A(config-router)#no auto-summary
R_A(config-router)#network 192.168.10.0
R_A(config-router)#network 192.168.20.0
R_A(config-router)#network 192.168.50.0
R_A(config-router)#network 192.168.70.0
R_A(config-router)#end
R_A#write memory
```

- **R_B:** `network 192.168.50.0` y `network 192.168.60.0`
- **R_C:** `network 192.168.30.0`, `192.168.40.0`, `192.168.60.0` y `192.168.70.0`

## Resultados principales

- Antes de RIP v2, `ping` de PC0 a PC3 falla con *Destination host unreachable*. Después de RIP v2 responde 4 de 4.
- Cada router aprende las redes remotas como rutas **R [120/1]**: en el triángulo toda red remota está a un salto.
- `tracert` de PC0 a PC3: 192.168.10.1 → 192.168.70.30 → 192.168.40.10.
- La tabla MAC de Switch2 está vacía tras `clear mac address-table dynamic` y se llena con las MAC de PC0 (Fa0/1) y PC4 (Fa0/2) después del ping.
- La tabla ARP de PC0 solo contiene su gateway y PC4: para llegar a otra red el host usa la MAC de su puerta de enlace.
- La tabla ARP de R_B está vacía porque solo tiene enlaces seriales (HDLC), que no usan direcciones MAC.

## Capturas

Las capturas de `APE4_capturas_desde_cero/` siguen el orden de la práctica:

| Capturas | Etapa |
|---|---|
| 01 a 02 | Estado inicial sin configuración |
| 03 a 09 | Configuración IPv4 de las PCs |
| 10 a 15 | Configuración de interfaces de los routers y `show ip interface brief` |
| 16 a 18 | Pruebas de conectividad local |
| 19 a 20 | Tabla de rutas y ping antes de RIP v2 |
| 21 a 23 | Configuración de RIP v2 |
| 24 a 26 | `show ip route` con rutas RIP |
| 27 a 32 | Pings entre redes y `tracert` |
| 33 a 36 | Tablas ARP de PC0, R_A, R_C y R_B |
| 37 | Pruebas con Add Simple PDU |
| 38 | Topología final |
| 39 a 40 | Tabla MAC de Switch2 antes y después del ping |
