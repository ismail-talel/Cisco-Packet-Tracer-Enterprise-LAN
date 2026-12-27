# Réseau LAN d’entreprise — Cisco Packet Tracer

Simulation d’un petit réseau local d’entreprise (`192.168.1.0/24`) : routeur Cisco 1941, pool DHCP et serveur web.

## Objectifs
- Configurer l’interface LAN du routeur
- Créer un pool DHCP (`ENTREPRISE`) sur le routeur
- Attribuer une adresse statique au serveur et activer HTTP/HTTPS
- Vérifier la connectivité avec `ping`

## Contenu
| Dossier | Description |
|---|---|
| `Packet-Tracer/` | Fichier de simulation `.pkt` |
| `Documentation/` | Plan d’adressage et configuration |
| `Screenshots/` | Captures de configuration et de tests |

## Utilisation
1. Installer Cisco Packet Tracer.
2. Ouvrir `Packet-Tracer/enterprise-network.pkt`.
3. Depuis un équipement du LAN, lancer `ping 192.168.1.1`.

## Aperçu
### Interfaces du routeur
![Interfaces](Screenshots/router-interfaces.png)
### Pool DHCP
![Pool DHCP](Screenshots/dhcp-pool.png)
### Test de connectivité
![Ping vers 192.168.1.3](Screenshots/ping-test.png)
### Serveur web
![Services HTTP](Screenshots/web-server-config.png)

## Documentation
- [Plan d’adressage](Documentation/ip-addressing.md)
- [Configuration](Documentation/configuration.md)
