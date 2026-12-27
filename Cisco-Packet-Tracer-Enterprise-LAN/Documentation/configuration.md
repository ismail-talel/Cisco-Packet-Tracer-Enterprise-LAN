# Configuration

## Routeur : interface LAN
```
enable
configure terminal
interface gigabitEthernet 0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
```

## Routeur : DHCP
Pool `ENTREPRISE`, plage `192.168.1.1 - 192.168.1.254`, une adresse exclue.

Vérification : `show ip dhcp pool`

## Server0
- IP `192.168.1.2/24`, passerelle `192.168.1.1`, DNS `8.8.8.8`
- Services HTTP et HTTPS activés

![Adresse IP du serveur](../Screenshots/server-ip.png)

## Captures complémentaires
- [Configuration du routeur](../Screenshots/router-configuration.png)
- [Ping du serveur vers le routeur](../Screenshots/ping-router.png)
