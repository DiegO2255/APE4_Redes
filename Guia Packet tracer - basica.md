# Guía básica de configuración en Packet Tracer  
## Switches, routers, Telnet, seguridad básica y RIP v2

## 1. Propósito de la práctica

Esta guía está pensada para estudiantes que nunca han trabajado con Packet Tracer.  

La práctica incluye:

- configuración básica de switches y routers;
- direccionamiento IPv4;
- acceso remoto mediante Telnet;
- seguridad básica de consola, privilegios y puertos;
- enrutamiento dinámico con RIP v2;
- verificación de conectividad y diagnóstico inicial.

> **Nota didáctica:** Telnet se usa aquí por simplicidad pedagógica. En redes reales no se recomienda porque transmite credenciales y comandos sin cifrado. En entornos reales se debe preferir SSH.

---

## 2. Topología base de ejemplo (Extender para la topologia de la APE)

```text
PC1 --- SW1 --- R1 --- R2 --- SW2 --- PC2
```

La topología representa dos redes LAN conectadas mediante dos routers.

- **SW1** conecta la LAN izquierda.
- **SW2** conecta la LAN derecha.
- **R1** conecta la LAN izquierda con el enlace entre routers.
- **R2** conecta la LAN derecha con el enlace entre routers.
- **RIP v2** permite que los routers aprendan rutas automáticamente.

---

## 3. Direccionamiento sugerido de ejemplo

| Dispositivo | Interfaz | Dirección IP | Máscara | Descripción |
|---|---:|---:|---:|---|
| PC1 | NIC | 192.168.10.10 | 255.255.255.0 | Host de la LAN izquierda |
| SW1 | VLAN 1 | 192.168.10.2 | 255.255.255.0 | Administración del switch |
| R1 | G0/0 | 192.168.10.1 | 255.255.255.0 | Gateway LAN izquierda |
| R1 | G0/1 | 10.0.0.1 | 255.255.255.252 | Enlace hacia R2 |
| R2 | G0/0 | 10.0.0.2 | 255.255.255.252 | Enlace hacia R1 |
| R2 | G0/1 | 192.168.20.1 | 255.255.255.0 | Gateway LAN derecha |
| SW2 | VLAN 1 | 192.168.20.2 | 255.255.255.0 | Administración del switch |
| PC2 | NIC | 192.168.20.10 | 255.255.255.0 | Host de la LAN derecha |

---

## 4. Configuración IP de las PCs

### PC1

```text
IP Address:      192.168.10.10
Subnet Mask:     255.255.255.0
Default Gateway: 192.168.10.1
```

### PC2

```text
IP Address:      192.168.20.10
Subnet Mask:     255.255.255.0
Default Gateway: 192.168.20.1
```

La puerta de enlace predeterminada debe ser la dirección IP del router dentro de la misma red local.

---

## 5. Comandos comunes para routers y switches

Estos comandos se pueden aplicar en routers y switches Cisco.

```bash
enable
configure terminal
hostname NOMBRE_DEL_EQUIPO
enable secret <la clave a ser usada>
service password-encryption
banner motd #ACCESO SOLO PARA PERSONAL AUTORIZADO#
```

### Explicación breve

| Comando | Función |
|---|---|
| `enable` | Entra al modo privilegiado. |
| `configure terminal` | Entra al modo de configuración global. |
| `hostname` | Cambia el nombre del dispositivo. |
| `enable secret` | Protege el acceso al modo privilegiado. |
| `service password-encryption` | Cifra de forma básica las contraseñas visibles. |
| `banner motd` | Muestra un mensaje al ingresar al equipo. |

---

## 6. Usuario local básico

Aunque Telnet no cifra la comunicación, se puede usar autenticación local.

```bash
username <nombre_de_usuario> privilege 15 secret <contraseña>
```

Este usuario será usado para el acceso remoto por Telnet.

---

## 7. Seguridad básica de consola

```bash
line console 0
password <contraseña>
login
logging synchronous
exec-timeout 5 0
exit
```

### Explicación breve

| Comando | Función |
|---|---|
| `line console 0` | Entra a la línea de consola física. |
| `password` | Define contraseña de consola. |
| `login` | Exige autenticación al entrar por consola. |
| `logging synchronous` | Evita que mensajes del sistema interrumpan la escritura. |
| `exec-timeout 5 0` | Cierra la sesión después de 5 minutos de inactividad. |

---

## 8. Configuración de Telnet

```bash
line vty 0 15
password <contraseña>
login local
transport input telnet
exec-timeout 5 0
exit
```

### Explicación breve

| Comando | Función |
|---|---|
| `line vty 0 15` | Entra a las líneas virtuales de acceso remoto. |
| `password` | Define contraseña de consola. |
| `login local` | Usa la base local de usuarios para autenticar. |
| `transport input telnet` | Permite acceso remoto únicamente por Telnet. |
| `exec-timeout 5 0` | Cierra la sesión remota por inactividad. |

---

## 9. Configuración completa de SW1 (plantilla ejemplo)

```bash
enable
configure terminal
hostname SW1

enable secret 12345
service password-encryption
banner motd #ACCESO SOLO PARA PERSONAL AUTORIZADO#

username admin privilege 15 secret Admin12345

interface vlan 1
description ADMINISTRACION_DEL_SWITCH
ip address 192.168.10.2 255.255.255.0
no shutdown
exit

ip default-gateway 192.168.10.1

line console 0
password 12345
login
logging synchronous
exec-timeout 5 0
exit

line vty 0 15
password 12345
login local
transport input telnet
exec-timeout 5 0
exit

end
write memory
```

---

## 10. Configuración completa de SW2

```bash
enable
configure terminal
hostname SW2

enable secret 12345
service password-encryption
banner motd #ACCESO SOLO PARA PERSONAL AUTORIZADO#

username admin privilege 15 secret 12345

interface vlan 1
description ADMINISTRACION_DEL_SWITCH
ip address 192.168.20.2 255.255.255.0
no shutdown
exit

ip default-gateway 192.168.20.1

line console 0
password 12345
login
logging synchronous
exec-timeout 5 0
exit

line vty 0 15
password 12345
login local
transport input telnet
exec-timeout 5 0
exit

end
write memory
```

---

## 11. Configuración completa de R1 con RIP v2

```bash
enable
configure terminal
hostname R1

enable secret 12345
service password-encryption
banner motd #ACCESO SOLO PARA PERSONAL AUTORIZADO#

username admin privilege 15 secret 12345

interface gigabitEthernet 0/0
description LAN_IZQUIERDA
ip address 192.168.10.1 255.255.255.0
no shutdown
exit

interface gigabitEthernet 0/1
description ENLACE_A_R2
ip address 10.0.0.1 255.255.255.252
no shutdown
exit

router rip
version 2
no auto-summary
network 192.168.10.0
network 10.0.0.0
exit

line console 0

login
logging synchronous
exec-timeout 5 0
exit

line vty 0 15
password 12345
login local
transport input telnet
exec-timeout 5 0
exit

end
write memory
```

---

## 12. Configuración completa de R2 con RIP v2

```bash
enable
configure terminal
hostname R2
no ip domain-lookup

enable secret 12345
service password-encryption
banner motd #ACCESO SOLO PARA PERSONAL AUTORIZADO#

username admin privilege 15 secret Admin12345

interface gigabitEthernet 0/0
description ENLACE_A_R1
ip address 10.0.0.2 255.255.255.252
no shutdown
exit

interface gigabitEthernet 0/1
description LAN_DERECHA
ip address 192.168.20.1 255.255.255.0
no shutdown
exit

router rip
version 2
no auto-summary
network 10.0.0.0
network 192.168.20.0
exit

line console 0
password 12345
login
logging synchronous
exec-timeout 5 0
exit

line vty 0 15
password 12345
login local
transport input telnet
exec-timeout 5 0
exit

end
write memory
```

---

## 13. Comandos clave de RIP v2

```bash
router rip
version 2
no auto-summary
network 192.168.10.0
network 10.0.0.0
```

### Explicación breve

| Comando | Función |
|---|---|
| `router rip` | Entra al proceso de configuración RIP. |
| `version 2` | Activa RIP versión 2. |
| `no auto-summary` | Evita el resumen automático de redes. |
| `network` | Indica qué redes directamente conectadas participarán en RIP. |

---

## 14. Pruebas de conectividad

### Desde PC1

```bash
ping 192.168.10.1
ping 10.0.0.2
ping 192.168.20.1
ping 192.168.20.10
```

### Desde PC2

```bash
ping 192.168.20.1
ping 10.0.0.1
ping 192.168.10.1
ping 192.168.10.10
```

---

## 15. Pruebas de Telnet

### Desde PC1 hacia SW1

```bash
telnet 192.168.10.2
```

### Desde PC1 hacia R1

```bash
telnet 192.168.10.1
```

### Desde PC2 hacia SW2

```bash
telnet 192.168.20.2
```

### Desde PC2 hacia R2

```bash
telnet 192.168.20.1
```

### Pruebas cruzadas

Desde PC1 hacia R2:

```bash
telnet 192.168.20.1
```

Desde PC2 hacia R1:

```bash
telnet 192.168.10.1
```

Estas pruebas cruzadas solo funcionarán si RIP v2 está propagando correctamente las redes.

---

## 16. Verificación en routers

### Ver interfaces

```bash
show ip interface brief
```

### Ver tabla de rutas

```bash
show ip route
```

En R1 debería aparecer una ruta RIP hacia la red derecha:

```text
R    192.168.20.0/24 [120/1] via 10.0.0.2
```

En R2 debería aparecer una ruta RIP hacia la red izquierda:

```text
R    192.168.10.0/24 [120/1] via 10.0.0.1
```

### Ver protocolos de enrutamiento

```bash
show ip protocols
```

### Ver solo rutas RIP

```bash
show ip route rip
```

---

## 17. Verificación en switches

### Ver IP de administración

```bash
show ip interface brief
```

### Ver tabla MAC

```bash
show mac address-table
```

### Ver seguridad de puertos

```bash
show port-security
show port-security interface fastEthernet 0/1
show port-security address
```

### Ver configuración de líneas VTY

```bash
show running-config | section line vty
```

---

## 18. Comandos mínimos para memorizar

```bash
enable
configure terminal
hostname
enable secret
service password-encryption
username
interface
ip address
no shutdown
ip default-gateway
router rip
version 2
no auto-summary
network
line console 0
line vty 0 15
login
login local
transport input telnet
copy running-config startup-config
show ip interface brief
show ip route
show ip protocols
show ip route rip
show mac address-table
show port-security
ping
telnet
```

---

## 19. Secuencia didáctica recomendada

1. Conectar físicamente la topología.
2. Configurar IPs en PCs.
3. Configurar nombres de routers y switches.
4. Configurar interfaces de routers.
5. Configurar IP administrativa de switches.
6. Probar ping dentro de cada LAN.
7. Activar RIP v2 en los routers.
8. Revisar la tabla de rutas.
9. Probar ping entre PC1 y PC2.
10. Configurar Telnet.
11. Probar acceso remoto.
12. Aplicar seguridad básica de puertos.
13. Guardar configuración.

---

## 20. Cierre conceptual

Esta práctica permite que el estudiante observe cuatro ideas básicas de redes:

1. Un switch permite comunicación dentro de una red local.
2. Un router permite comunicación entre redes diferentes.
3. Telnet permite administración remota, aunque sin cifrado.
4. RIP v2 permite aprender rutas automáticamente entre routers.

La práctica evita temas avanzados como VLANs, STP, trunking, router-on-a-stick, SSH, NAT, ACLs y protocolos de enrutamiento más complejos. Esto permite concentrarse en la relación entre direccionamiento, interfaces, conectividad, administración remota y aprendizaje dinámico de rutas.
