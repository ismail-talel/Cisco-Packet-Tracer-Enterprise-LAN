# Plan d’adressage

Réseau : `192.168.1.0/24` (masque `255.255.255.0`)

| Équipement | Interface | Adresse | Passerelle | Mode |
|---|---|---|---|---|
| Router0 | GigabitEthernet0/0 | 192.168.1.1 | — | Statique |
| Server0 | Carte réseau | 192.168.1.2 | 192.168.1.1 | Statique (DNS 8.8.8.8) |

L’hôte `192.168.1.3` répond au ping.
