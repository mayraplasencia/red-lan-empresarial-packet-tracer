# Red LAN empresarial en Cisco Packet Tracer

Proyecto académico en el que diseñé e implementé, usando Cisco Packet Tracer, la red LAN
para la nueva sede de una empresa de telecomunicaciones (reservo el nombre por
confidencialidad). La empresa abría una oficina nueva en Lima y aún no contaba con una red,
así que el reto fue levantar desde cero una infraestructura ordenada, segura y preparada
para crecer.

## Descripción del proyecto

La red se organizó en ocho áreas: Logística, Recursos Humanos, Innovación y Desarrollo,
Gestión de Calidad, Auditoría Interna, Servidores, Administración e Invitados. Cada área
quedó en su propia VLAN y, para aprovechar bien el direccionamiento, calculé las subredes
con VLSM a partir de la red base 192.168.60.0/24. El diseño sigue una topología jerárquica
en estrella, con un switch núcleo al que se conectan los demás switches y los dispositivos
finales.

![Topología de la red](topologia.png)

## Tecnologías y equipos

- Cisco Packet Tracer
- Configuración por línea de comandos (Cisco IOS)
- Router 1941, switches Catalyst 2960, controlador inalámbrico (WLC) y Access Points

## Lo que implementé

- **Segmentación por VLANs** y **enrutamiento inter-VLAN** con router-on-a-stick
  (encapsulación 802.1Q).
- **DHCP** con pools por área, para que cada equipo reciba su IP automáticamente.
- **Redundancia de capa 2** con STP y EtherChannel (PAgP) entre los switches, de modo que,
  si un enlace falla, la red sigue funcionando.
- **Red Wi-Fi para invitados** gestionada con un WLC y dos Access Points, aislada de la red
  interna.
- **Servidores** de DNS, web (HTTP) y correo.
- **Acceso remoto seguro** por SSH (claves RSA, SSHv2, contraseñas cifradas y banner).

## Seguridad de la red

Para proteger la capa 2 apliqué varias medidas: **Port Security** (limitando las MAC por
puerto y definiendo la acción ante una violación), **BPDU Guard** en los puertos de acceso
para frenar ataques sobre STP, el **DTP deshabilitado** con una **VLAN nativa** distinta de
la VLAN 1 para mitigar el VLAN hopping, y los **puertos sin uso** deshabilitados y asignados
a una VLAN separada.

## Contenido del repositorio

- `README.md` — esta descripción
- `red-lan.pkt` — la simulación completa en Cisco Packet Tracer
- `topologia.png` — el diagrama de la topología

---
Autora: Mayra Plasencia — Bachiller en Ingeniería de Sistemas Computacionales
