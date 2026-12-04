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

Cada captura está en la carpeta `APE4_capturas_desde_cero/`. Haz clic en el nombre para abrirla.

| N.º | Captura | Qué muestra |
|---|---|---|
| 01 | [01_estado_inicial_topologia.png](APE4_capturas_desde_cero/01_estado_inicial_topologia.png) | Topología al inicio de la práctica, antes de configurar. |
| 02 | [02_R_A_sin_configurar_show_ip_int_brief.png](APE4_capturas_desde_cero/02_R_A_sin_configurar_show_ip_int_brief.png) | R_A sin configurar: `show ip interface brief` con interfaces sin dirección y apagadas. |
| 03 | [03_PC0_IP_Configuration.png](APE4_capturas_desde_cero/03_PC0_IP_Configuration.png) | Configuración IPv4 de PC0 (192.168.10.10, gateway 192.168.10.1). |
| 04 | [04_PC4_IP_Configuration.png](APE4_capturas_desde_cero/04_PC4_IP_Configuration.png) | Configuración IPv4 de PC4 (192.168.10.12, gateway 192.168.10.1). |
| 05 | [05_PC1_IP_Configuration.png](APE4_capturas_desde_cero/05_PC1_IP_Configuration.png) | Configuración IPv4 de PC1 (192.168.20.10, gateway 192.168.20.1). |
| 06 | [06_PC6_IP_Configuration.png](APE4_capturas_desde_cero/06_PC6_IP_Configuration.png) | Configuración IPv4 de PC6 (192.168.20.12, gateway 192.168.20.1). |
| 07 | [07_PC2_IP_Configuration.png](APE4_capturas_desde_cero/07_PC2_IP_Configuration.png) | Configuración IPv4 de PC2 (192.168.30.10, gateway 192.168.30.1). |
| 08 | [08_PC5_IP_Configuration.png](APE4_capturas_desde_cero/08_PC5_IP_Configuration.png) | Configuración IPv4 de PC5 (192.168.30.12, gateway 192.168.30.1). |
| 09 | [09_PC3_IP_Configuration.png](APE4_capturas_desde_cero/09_PC3_IP_Configuration.png) | Configuración IPv4 de PC3 (192.168.40.10, gateway 192.168.40.1). |
| 10 | [10_R_A_config_interfaces.png](APE4_capturas_desde_cero/10_R_A_config_interfaces.png) | R_A: dirección IP y `no shutdown` en Fa0/0, Fa0/1, Se0/0/0 y Se0/1/0. |
| 11 | [11_R_B_config_interfaces.png](APE4_capturas_desde_cero/11_R_B_config_interfaces.png) | R_B: dirección IP y `no shutdown` en Se0/0/0 y Se0/0/1. |
| 12 | [12_R_C_config_interfaces.png](APE4_capturas_desde_cero/12_R_C_config_interfaces.png) | R_C: dirección IP y `no shutdown` en Fa0/0, Fa0/1, Se0/0/1 y Se0/1/0. |
| 13 | [13_R_A_show_ip_int_brief_up.png](APE4_capturas_desde_cero/13_R_A_show_ip_int_brief_up.png) | R_A: `show ip interface brief` con todas las interfaces up/up. |
| 14 | [14_R_B_show_ip_int_brief_up.png](APE4_capturas_desde_cero/14_R_B_show_ip_int_brief_up.png) | R_B: `show ip interface brief` con sus seriales up/up. |
| 15 | [15_R_C_show_ip_int_brief_up.png](APE4_capturas_desde_cero/15_R_C_show_ip_int_brief_up.png) | R_C: `show ip interface brief` con todas las interfaces up/up. |
| 16 | [16_ping_local_PC0_a_PC4.png](APE4_capturas_desde_cero/16_ping_local_PC0_a_PC4.png) | Prueba local: ping de PC0 a PC4 dentro de la misma LAN. |
| 17 | [17_ping_local_PC3_a_gateway.png](APE4_capturas_desde_cero/17_ping_local_PC3_a_gateway.png) | Prueba local: ping de PC3 a su gateway 192.168.40.1. |
| 18 | [18_R_A_ping_vecinos_seriales.png](APE4_capturas_desde_cero/18_R_A_ping_vecinos_seriales.png) | Prueba local: ping de R_A a R_B y R_C por los enlaces seriales. |
| 19 | [19_R_A_show_ip_route_ANTES_de_RIP.png](APE4_capturas_desde_cero/19_R_A_show_ip_route_ANTES_de_RIP.png) | Antes de RIP v2: `show ip route` de R_A solo con rutas C y L. |
| 20 | [20_ping_PC0_a_PC3_FALLA_sin_RIP.png](APE4_capturas_desde_cero/20_ping_PC0_a_PC3_FALLA_sin_RIP.png) | Antes de RIP v2: ping de PC0 a PC3 falla con *Destination host unreachable*. |
| 21 | [21_R_A_router_rip_v2.png](APE4_capturas_desde_cero/21_R_A_router_rip_v2.png) | Configuración de RIP v2 en R_A (cuatro `network`, `no auto-summary`, `write memory`). |
| 22 | [22_R_B_router_rip_v2.png](APE4_capturas_desde_cero/22_R_B_router_rip_v2.png) | Configuración de RIP v2 en R_B (dos `network`). |
| 23 | [23_R_C_router_rip_v2.png](APE4_capturas_desde_cero/23_R_C_router_rip_v2.png) | Configuración de RIP v2 en R_C (cuatro `network`). |
| 24 | [24_R_A_show_ip_route_con_RIP.png](APE4_capturas_desde_cero/24_R_A_show_ip_route_con_RIP.png) | Después de RIP v2: `show ip route` de R_A con rutas R [120/1]. |
| 25 | [25_R_B_show_ip_route_con_RIP.png](APE4_capturas_desde_cero/25_R_B_show_ip_route_con_RIP.png) | Después de RIP v2: `show ip route` de R_B, todas las LAN como rutas R. |
| 26 | [26_R_C_show_ip_route_con_RIP.png](APE4_capturas_desde_cero/26_R_C_show_ip_route_con_RIP.png) | Después de RIP v2: `show ip route` de R_C con rutas R [120/1]. |
| 27 | [27_ping_PC0_a_PC3_EXITO.png](APE4_capturas_desde_cero/27_ping_PC0_a_PC3_EXITO.png) | Ping de PC0 a PC3 exitoso (4 de 4) después de RIP v2. |
| 28 | [28_ping_PC3_a_PC6_primer_intento_ARP.png](APE4_capturas_desde_cero/28_ping_PC3_a_PC6_primer_intento_ARP.png) | Primer ping de PC3 a PC6: se pierde un paquete mientras se resuelve ARP. |
| 29 | [29_ping_PC3_a_PC6_segundo_intento.png](APE4_capturas_desde_cero/29_ping_PC3_a_PC6_segundo_intento.png) | Segundo ping de PC3 a PC6: 4 de 4. |
| 30 | [30_ping_PC1_a_interfaz_R_C.png](APE4_capturas_desde_cero/30_ping_PC1_a_interfaz_R_C.png) | Ping de PC1 a la interfaz remota 192.168.40.1 de R_C. |
| 31 | [31_R_B_ping_LANs.png](APE4_capturas_desde_cero/31_R_B_ping_LANs.png) | Ping de R_B a interfaces LAN de R_A y R_C (no conectadas directamente). |
| 32 | [32_tracert_PC0_a_PC3.png](APE4_capturas_desde_cero/32_tracert_PC0_a_PC3.png) | `tracert` de PC0 a PC3: 192.168.10.1 → 192.168.70.30 → 192.168.40.10. |
| 33 | [33_arp_a_PC0.png](APE4_capturas_desde_cero/33_arp_a_PC0.png) | `arp -a` en PC0: solo su gateway y PC4. |
| 34 | [34_R_A_show_arp.png](APE4_capturas_desde_cero/34_R_A_show_arp.png) | `show arp` en R_A con los hosts de sus dos LAN. |
| 35 | [35_R_C_show_arp.png](APE4_capturas_desde_cero/35_R_C_show_arp.png) | `show arp` en R_C con los hosts de sus dos LAN. |
| 36 | [36_R_B_show_arp_vacio_seriales.png](APE4_capturas_desde_cero/36_R_B_show_arp_vacio_seriales.png) | `show arp` en R_B vacío: solo tiene enlaces seriales (HDLC). |
| 37 | [37_lista_PDU_Add_Simple_PDU.png](APE4_capturas_desde_cero/37_lista_PDU_Add_Simple_PDU.png) | Pruebas con Add Simple PDU en modo Realtime, todas *Successful*. |
| 38 | [38_topologia_final.png](APE4_capturas_desde_cero/38_topologia_final.png) | Topología final configurada, con los enlaces activos. |
| 39 | [39_Switch2_tabla_MAC_ANTES_vacia.png](APE4_capturas_desde_cero/39_Switch2_tabla_MAC_ANTES_vacia.png) | Switch2: tabla MAC vacía después de `clear mac address-table dynamic`. |
| 40 | [40_Switch2_tabla_MAC_DESPUES_ping.png](APE4_capturas_desde_cero/40_Switch2_tabla_MAC_DESPUES_ping.png) | Switch2: tabla MAC después del ping de PC0 a PC4 (PC0 en Fa0/1, PC4 en Fa0/2). |
