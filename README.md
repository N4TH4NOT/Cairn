# Cairn

Un serveur DNS pour la maison, sur un Raspberry Pi sous Alpine Linux. Son nom vient des
cairns, ces tas de pierres qui indiquent le chemin.

## Installer

Il faut un Raspberry Pi 64 bits relié à la box par un câble, une carte SD de 4 Go ou plus, et un
ordinateur sous Linux avec une clé SSH (`ssh-keygen` pour en créer une).

1. Télécharger l'image « Raspberry Pi » d'[Alpine Linux](https://alpinelinux.org/downloads/),
   version 3.25 ou plus récente, fichier `aarch64.img.gz`. L'écrire sur la carte, par
   exemple avec Raspberry Pi Imager.
2. Rebrancher la carte, puis lancer `./install /media/$USER/PIBOOT`, avec le dossier où elle
   est montée. Deux questions sont posées : l'adresse de la box et celle à donner au DNS.
3. Mettre la carte dans le Pi et le brancher. Il termine seul en quelques minutes.
4. Dans les réglages DHCP de la box, indiquer l'adresse du DNS comme seul serveur DNS.

Les fichiers installés sont dans `root/`, chacun à son emplacement sur le Pi.

## Système de base

- Accès : `ssh root@ADRESSE`, par clé uniquement. Le mot de passe root, vide au départ, ne
  sert qu'avec un écran et un clavier ; `passwd` permet d'en choisir un.
- Alpine tourne entièrement en mémoire. **Une modification n'est gardée qu'après
  `lbu commit`**, qui enregistre `/etc` et les chemins de
  [`lbu.list`](root/etc/apk/protected_paths.d/lbu.list) sur la carte.
- L'adresse du Pi et celle de la box sont dans `/etc/network/interfaces`.

## DNS

Unbound interroge lui-même les serveurs racine d'Internet, sans résolveur tiers.

| Fichier de `/etc/unbound` | Rôle |
|---|---|
| `homelab.conf` | noms du réseau local, en `.home.arpa` |
| `custom.conf` | domaines à bloquer ou à autoriser soi-même |
| `access.conf` | réseaux servis ; un VPN ou un préfixe IPv6 s'ajoutent ici |
| `unbound.conf.d/mydns.conf` | cache et sécurité |

Pour appliquer un changement sans coupure, puis le garder :

    unbound-checkconf && unbound-control fast_reload && lbu commit

`lbu commit` refuse une configuration que le DNS ne saurait pas relire. Le service
s'appelle `mydns` et redémarre tout seul s'il s'arrête.

Ce DNS n'est pas fait pour être ouvert à tout Internet. Hors de chez soi, passer par un VPN.

## Blocage des domaines malveillants

Environ 270 000 domaines, tirés des *Threat Intelligence Feeds* de
[HaGeZi](https://github.com/hagezi/dns-blocklists). Les publicités ne sont pas visées.
`update-threats` met la liste à jour chaque jour, la contrôle et la charge sans coupure ;
une copie sur la carte sert au démarrage. Un domaine bloqué à tort s'autorise dans
`custom.conf`.

## DNS chiffré

DNS sur TLS, port 853, pour les mêmes réseaux. Android l'utilise tout seul avec « DNS
privé : Automatique ». Le certificat, auto-signé, est créé à l'installation.

## Démarrage rapide

Après une coupure de courant, le DNS répond en une vingtaine de secondes : `early-link`
active la prise réseau avant tout le reste, et Unbound se charge pendant qu'elle négocie.
`time-sync` prend l'heure de la box, ou à défaut sur Internet, car DNSSEC en a besoin.
