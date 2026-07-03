# VPN Site-to-Site IKEv1 basado en politicas

## Descripción

Este laboratorio implementa una **VPN Site-to-Site basada en enrutamiento (Route-Based VPN)** utilizando **IKEv1**, **IPsec** y **Virtual Tunnel Interfaces (VTI)** entre dos routers Cisco a través de una red ISP simulada.

A diferencia de una VPN basada en políticas (Policy-Based), en este laboratorio el tráfico se enruta mediante una **interfaz Tunnel**, lo que simplifica la configuración y permite utilizar protocolos de enrutamiento dinámico o rutas estáticas sobre el túnel.

---

# Objetivos

- Configurar una VPN Site-to-Site utilizando IKEv1.
- Implementar IPsec mediante Virtual Tunnel Interfaces (VTI).
- Configurar una VPN basada en enrutamiento (Route-Based).
- Proteger el tráfico entre dos redes LAN remotas.
- Verificar el funcionamiento del túnel IPsec.

---

# Topología

```
                   Red Pública (ISP)

          192.168.12.0/24       192.168.23.0/24

        +------------------------------+
        |          Router ISP          |
        +------------------------------+
           |                      |
     192.168.12.2          192.168.23.2
           |                      |
           |                      |
     192.168.12.1          192.168.23.1
      +------------+      +------------+
      |            |======|            |
      |  Peer 1    |Tunnel|   Peer 2   |
      |            |======|            |
      +------------+      +------------+
      LAN                    LAN
   23.6.1.0/24           23.6.2.0/24
       |                     |
     VPC 1                 VPC 2

          Tunnel0
      10.0.0.1/30 <-------> 10.0.0.2/30
```

---

# Direccionamiento IP

| Dispositivo | Interfaz | Dirección IP |
|-------------|-----------|--------------|
| Router ISP | Ethernet0/0 | 192.168.12.2/24 |
| Router ISP | Ethernet0/1 | 192.168.23.2/24 |
| Router Peer 1 | Ethernet0/0 | 23.6.1.1/24 |
| Router Peer 1 | Ethernet0/1 | 192.168.12.1/24 |
| Router Peer 2 | Ethernet0/0 | 192.168.23.1/24 |
| Router Peer 2 | Ethernet0/1 | 23.6.2.1/24 |
| Tunnel Peer 1 | Tunnel0 | 10.0.0.1/30 |
| Tunnel Peer 2 | Tunnel0 | 10.0.0.2/30 |
| VPC 1 | NIC | 23.6.1.10/24 |
| VPC 2 | NIC | 23.6.2.10/24 |

---

# Equipos utilizados

- 1 Router ISP
- 2 Routers Cisco IOS
- 2 VPCS
- GNS3 o PNETLab
- Cisco IOS con soporte para IPsec

---

# Tecnologías utilizadas

- Cisco IOS
- IKEv1
- IPsec
- Virtual Tunnel Interface (VTI)
- Route-Based VPN
- AES-256
- SHA-256
- Diffie-Hellman Grupo 14
- Rutas estáticas

---

# Configuración realizada

## Router ISP

El Router ISP únicamente proporciona conectividad entre ambos peers.

Interfaces configuradas:

- Ethernet0/0 → 192.168.12.2/24
- Ethernet0/1 → 192.168.23.2/24

No participa en el establecimiento de la VPN.

---

## Router Peer 1

Se configuró:

- Red LAN local.
- Enlace WAN hacia el ISP.
- Ruta por defecto.
- Política ISAKMP (Fase 1).
- Clave precompartida.
- Transform Set IPsec.
- Perfil IPsec.
- Interfaz Tunnel (VTI).
- Ruta estática hacia la red remota utilizando Tunnel0.

### Red LAN

```
23.6.1.0/24
```

### Dirección del túnel

```
10.0.0.1/30
```

---

## Router Peer 2

Se configuró:

- Red LAN local.
- Enlace WAN hacia el ISP.
- Ruta por defecto.
- Política ISAKMP.
- Clave precompartida.
- Transform Set IPsec.
- Perfil IPsec.
- Interfaz Tunnel (VTI).
- Ruta estática hacia la red remota utilizando Tunnel0.

### Red LAN

```
23.6.2.0/24
```

### Dirección del túnel

```
10.0.0.2/30
```

---

# Fase 1 - IKEv1

La negociación inicial utiliza los siguientes parámetros:

| Parámetro | Valor |
|-----------|-------|
| Versión | IKEv1 |
| Cifrado | AES-256 |
| Hash | SHA-256 |
| Autenticación | Pre-Shared Key |
| Grupo DH | 14 |

---

# Fase 2 - IPsec

| Parámetro | Valor |
|-----------|-------|
| ESP Encryption | AES-256 |
| ESP Authentication | SHA-256 HMAC |
| Modo | Tunnel |

---

# Enrutamiento

A diferencia de una VPN basada en políticas, esta implementación utiliza una interfaz de túnel para transportar el tráfico.

Las rutas configuradas son:

## Router Peer 1

```
ip route 23.6.2.0 255.255.255.0 Tunnel0
```

## Router Peer 2

```
ip route 23.6.1.0 255.255.255.0 Tunnel0
```

Todo el tráfico destinado a la red remota es enviado por la interfaz Tunnel0, donde IPsec cifra automáticamente los paquetes.

---

# Configuración de las VPCS

## VPC 1

```
ip 23.6.1.10 255.255.255.0 23.6.1.1
save
```

---

## VPC 2

```
ip 23.6.2.10 255.255.255.0 23.6.2.1
save
```

---

# Funcionamiento

1. La VPC genera tráfico hacia la red remota.
2. El router consulta su tabla de enrutamiento.
3. La ruta indica que el destino debe enviarse por Tunnel0.
4. El túnel VTI encapsula el tráfico.
5. IPsec cifra los paquetes.
6. Los paquetes atraviesan la red pública.
7. El router remoto descifra el tráfico.
8. Finalmente los paquetes llegan a la LAN remota.

---

# Comandos de verificación

## Verificar interfaces

```
show ip interface brief
```

---

## Verificar Tunnel0

```
show interface tunnel0
```

Debe mostrarse:

```
Tunnel0 is up
Line protocol is up
```

---

## Verificar la Fase 1

```
show crypto isakmp sa
```

Estado esperado:

```
QM_IDLE
```

---

## Verificar IPsec

```
show crypto ipsec sa
```

Verificar que aumenten los contadores de:

- encaps
- decaps
- encrypt
- decrypt

---

## Verificar rutas

```
show ip route
```

Debe existir una ruta hacia la red remota utilizando:

```
Tunnel0
```

---

## Verificar el perfil IPsec

```
show crypto session
```

---

# Pruebas de conectividad

Desde VPC 1:

```
ping 23.6.2.10
```

Desde VPC 2:

```
ping 23.6.1.10
```

Las respuestas deben ser exitosas y los contadores de IPsec deben incrementarse.

---

# Solución de problemas

## El túnel no levanta

Verificar:

- Direcciones IP.
- Clave precompartida.
- Tunnel Source.
- Tunnel Destination.
- Perfil IPsec.
- Transform Set.
- Estado de las interfaces.
- Conectividad entre los peers.

---

## No existe comunicación

Revisar:

```
show crypto isakmp sa
show crypto ipsec sa
show crypto session
show interface tunnel0
show ip route
```

También comprobar que las rutas estáticas apunten correctamente a **Tunnel0**.

---

# Ventajas de una VPN basada en enrutamiento

- Configuración más sencilla.
- No requiere ACL para definir tráfico interesante.
- Permite utilizar protocolos de enrutamiento dinámico (OSPF, EIGRP o BGP).
- Mejor escalabilidad en redes grandes.
- Administración más simple que una VPN basada en políticas.

---

# Seguridad implementada

- Autenticación mediante clave precompartida.
- Cifrado AES-256.
- Integridad mediante SHA-256.
- Intercambio seguro de claves con Diffie-Hellman Grupo 14.
- Protección del tráfico mediante IPsec sobre una Virtual Tunnel Interface (VTI).

---

# Resultado esperado

Al finalizar este laboratorio:

- La VPN Site-to-Site debe establecerse correctamente.
- La interfaz **Tunnel0** debe encontrarse activa.
- La negociación IKEv1 debe mostrar el estado **QM_IDLE**.
- Las redes **23.6.1.0/24** y **23.6.2.0/24** deben comunicarse de forma segura.
- Todo el tráfico entre ambas sedes debe viajar cifrado a través del túnel IPsec.

---

