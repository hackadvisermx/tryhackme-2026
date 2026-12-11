# Reutilización del contenedor de laboratorio

Se reutiliza el contenedor existente `thm-vpn` creado para Advent of Cyber 2026.

## Estado verificado

- Imagen: `thm-vpn-tools:latest`
- OpenVPN activo en `tun0`
- Ruta de TryHackMe: `10.64.0.0/12 via 192.168.128.1`
- IP VPN del contenedor: `192.168.129.167`
- La IP temporal de esta room responde dentro del contenedor en TCP/22 y TCP/80.

## Uso

```bash
docker exec -it thm-vpn bash
ip addr show tun0
ip route
```

El PCAP de la room permanece en la VM Browser-Based de TryHackMe. No se copia al host ni al repositorio. El análisis se ejecuta desde la terminal visible de la VM; el contenedor se reserva para conectividad VPN y herramientas auxiliares.

No se reinició ni se recreó el contenedor, y su perfil OpenVPN continúa montado en solo lectura.

