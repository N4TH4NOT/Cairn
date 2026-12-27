# Cairn

[English](README.md) | Français

Un serveur DNS pour la maison, sur un Raspberry Pi sous Alpine Linux. Son nom vient des
cairns, ces tas de pierres qui indiquent le chemin.

## Installer

Il faut un Raspberry Pi 64 bits relié à la box par un câble, une carte SD de 4 Go ou plus, et un
ordinateur sous Linux avec une clé SSH (`ssh-keygen` pour en créer une).

1. Télécharger l'image « Raspberry Pi » d'[Alpine Linux](https://alpinelinux.org/downloads/),
   version 3.25 ou plus récente, fichier `aarch64.img.gz`. L'écrire sur la carte, par
   exemple avec Raspberry Pi Imager.
2. Rebrancher la carte, puis lancer `./install /media/$USER/PIBOOT`, avec le dossier où elle
   est montée, et répondre aux questions ci-dessous.
3. Mettre la carte dans le Pi et le brancher. Il termine seul en quelques minutes, puis envoie
   l'alerte « en service » par les services cochés.
4. Dans les réglages DHCP de la box, indiquer l'adresse du DNS comme seul serveur DNS.

| Question | Conflit signalé |
|---|---|
| langue des alertes et des outils | |
| adresse de la box | |
| adresse fixe du DNS | déjà utilisée par une machine du réseau |
| nom d'hôte | déjà porté par une autre machine |
| domaine du réseau local | déjà annoncé par la box, ou `.local` |
| machines à nommer | nom donné deux fois, toujours refusé |
| autres réseaux à servir, un VPN par exemple | réseau public, toujours refusé |
| heure des mises à jour | |
| mémoire du Pi, puis listes de menaces à cocher | liste trop lourde, toujours refusée |
| services d'alerte, dans une liste à cocher | message d'essai refusé ou pas arrivé |

Les autres réponses peuvent être gardées malgré le conflit. Un récapitulatif permet de tout
corriger avant d'écrire la carte. Les fichiers installés sont dans `root/`, chacun à son
emplacement sur le Pi ; les mots `@…@` y sont remplacés par les réponses.

## Système de base

- Accès : `ssh root@ADRESSE`, par clé uniquement. Le mot de passe root, vide au départ, ne
  sert qu'avec un écran et un clavier ; `passwd` permet d'en choisir un.
- Alpine tourne entièrement en mémoire. **Une modification n'est gardée qu'après
  `lbu commit`**, qui enregistre `/etc` et les chemins de
  [`lbu.list`](root/etc/apk/protected_paths.d/lbu.list) sur la carte.
- L'adresse du Pi et celle de la box sont dans `/etc/network/interfaces`.

## DNS

Unbound cherche lui-même chaque adresse à partir de la racine d'Internet, sans résolveur tiers.

| Fichier de `/etc/unbound` | Rôle |
|---|---|
| `homelab.conf` | noms du réseau local, dans le domaine choisi |
| `threats.list` | listes de menaces, cochées ou non |
| `custom.conf` | domaines à bloquer ou à autoriser soi-même |
| `access.conf` | réseaux servis ; un VPN ou un préfixe IPv6 s'ajoutent ici |
| `unbound.conf.d/mydns.conf` | cache, vitesse et sécurité |

Les noms de `homelab.conf` passent avant ceux d'Internet. Le domaine choisi peut donc aussi
exister sur Internet : ses autres noms y restent cherchés.

Un nom d'Internet ne peut pas désigner une machine de la maison, car une page malveillante s'en
servirait pour atteindre la box ou un autre appareil. Pour un site hébergé chez soi, donner son
adresse locale dans `homelab.conf`, ou son domaine avec `private-domain` dans `mydns.conf`.

Pour appliquer un changement sans coupure, puis le garder :

    unbound-checkconf && unbound-control fast_reload && lbu commit

`lbu commit` refuse une configuration que le DNS ne saurait pas relire. Le service
s'appelle `mydns` et redémarre tout seul s'il s'arrête.

Une adresse déjà connue est donnée en moins d'une milliseconde. Si elle a expiré depuis moins
d'un jour, elle est donnée quand même, puis renouvelée aussitôt. Pour trouver plus vite les
autres, Unbound garde une copie vérifiée de la zone racine et préfère les serveurs les plus
rapides.

Ce DNS n'est pas fait pour être ouvert à tout Internet. Hors de chez soi, passer par un VPN.

## Blocage des domaines malveillants

Les listes de menaces se cochent à l'installation. Celle qui convient le mieux à la mémoire du Pi
est surlignée, et celles qui sont trop lourdes pour lui ne peuvent pas être cochées. Les publicités
ne sont pas visées.

| Liste | Ce qu'elle bloque | Domaines | Fichier | RAM du Pi | Conditions |
|---|---|---|---|---|---|
| [HaGeZi TIF](https://github.com/hagezi/dns-blocklists) | arnaques, virus, hameçonnage | 868 000 | 15 Mo | 2 Go | GPL v3 |
| HaGeZi TIF medium | la même chose, en plus léger | 261 000 | 5 Mo | 1 Go | GPL v3 |
| [Phishing Army](https://phishing.army) | hameçonnage | 147 000 | 3 Mo | 1 Go | gratuite pour les particuliers, à vérifier pour une entreprise |
| [CERT Polska](https://cert.pl/en/warning-list/) | hameçonnage, liste officielle polonaise | 130 000 | 3 Mo | 1 Go | libre, même pour une entreprise |
| [Romain Marcoux](https://github.com/romainmarcoux/malicious-domains) | hameçonnage, un quart en .fr | 131 000 | 3 Mo | 1 Go | MIT |
| [Phishing Filter](https://gitlab.com/malware-filter/phishing-filter) | hameçonnage, petite liste | 14 500 | 390 Ko | 1 Go | CC BY-SA 4.0 |
| [Red Flag Domains](https://red.flag.domains) | nouveaux noms .fr suspects | 45 000 | 869 Ko | 1 Go | CC BY-NC-SA 4.0, sans usage commercial |
| [URLhaus](https://gitlab.com/malware-filter/urlhaus-filter) | sites qui diffusent des virus | 3 000 | 334 Ko | 1 Go | CC0 et MIT |
| [Infoblox](https://github.com/infobloxopen/threat-intelligence) | grandes campagnes d'attaque | 24 000 | 1 Mo | 1 Go | CC BY 4.0 |
| [Echap](https://github.com/AssoEchap/stalkerware-indicators) | logiciels espions sur mobile | 900 | 20 Ko | 1 Go | CC BY 4.0 |
| [NoCoin](https://github.com/hoshsadiq/adblock-nocoin-list) | minage de cryptomonnaie caché | 300 | 8 Ko | 1 Go | MIT |
| [HaGeZi DGA 7 jours](https://github.com/hagezi/nrd) | noms récents tirés au hasard | 616 000 | 15 Mo | 2 Go | GPL v3 |
| HaGeZi DGA 30 jours | la même chose, sur 30 jours | 2 700 000 | 64 Mo | 4 Go | GPL v3 |
| HaGeZi NRD 7 jours | tout nom créé depuis 7 jours | 3 375 000 | 55 Mo | 4 Go | GPL v3 |
| HaGeZi NRD 14 jours | ceux créés il y a 8 à 14 jours | 4 093 000 | 66 Mo | 8 Go | GPL v3 |

HaGeZi TIF est conseillée à partir de 2 Go de RAM, et HaGeZi TIF medium, qui y est contenue, pour
1 Go. Phishing Army contient CERT Polska. Les listes NRD bloquent tous les noms récents, que les
pirates créent en masse, donc aussi les nouveaux sites honnêtes. Les DGA n'en retiennent que ceux
qui semblent tirés au hasard, comme le font certains virus.

Toutes listes réunies, un Pi de 1 Go peut bloquer 500 000 domaines, et un million de plus par Go
supplémentaire : 1,5 million avec 2 Go, 3,5 millions avec 4 Go. Pendant une mise à jour, l'ancienne
et la nouvelle version sont en effet toutes deux en mémoire. Nombres et tailles datent de décembre
2026.

    update-threats            # mettre les listes à jour maintenant
    update-threats --setup    # choisir d'autres listes

`update-threats` passe chaque jour, contrôle les listes et les charge sans coupure. Si l'une
d'elles manque ou arrive incomplète, sa dernière version reste en service. Une copie sur la carte
sert au démarrage, plus long d'environ 7 secondes par million de domaines. Un domaine bloqué à tort
s'autorise dans `custom.conf`. Les noms de `homelab.conf` et les serveurs des mises à jour, des
alertes et de l'heure ne sont jamais bloqués.

Pour ajouter une liste, écrire une ligne de plus dans
[`threats.list`](root/etc/unbound/threats.list), puis la cocher avec `update-threats --setup`.

## DNS chiffré

DNS sur TLS, port 853, pour les mêmes réseaux. Android l'utilise tout seul avec « DNS
privé : Automatique ». Le certificat, auto-signé, est créé à l'installation.

## Démarrage rapide

Après une coupure de courant, le DNS répond en une vingtaine de secondes : `early-link`
active la prise réseau avant tout le reste, et Unbound se charge pendant qu'elle négocie.
`time-sync` prend l'heure de la box, ou à défaut sur Internet, car DNSSEC en a besoin.

## Alertes

    ↩️ Cairn : mise à niveau annulée
    La version 3.25.2 a posé un problème : le DNS chiffré ne répond pas. La version
    précédente est de nouveau en service.

Une alerte part quand quelque chose ne va pas, par tous les services cochés :

| Service | Ce qu'il faut |
|---|---|
| ntfy | l'application ntfy, sans compte ; un serveur personnel convient aussi |
| E-mail | un compte chez n'importe quel fournisseur, et `curl` sur l'ordinateur pour l'essai |
| Telegram | un robot créé avec @BotFather |
| Discord | le droit de créer un webhook dans un salon |
| Webhook | une adresse Slack, Mattermost ou compatible |
| SMS par OVHcloud | un compte SMS avec des crédits ; convient à tous les opérateurs |
| SMS par un opérateur | être client d'Andrews & Arnold (Royaume-Uni), Free Mobile (France), Orange (Afrique et Moyen-Orient) ou sipgate (Allemagne) |

`alert --setup` rouvre la liste à cocher et envoie un essai. Si un service est injoignable,
l'alerte attend sur la carte et repart au plus tard un quart d'heure après son retour. Sans
aucun service, les alertes restent dans `/var/log/messages`.

Si le réseau ou un programme a rendu un code d'erreur, l'alerte le donne, comme `HTTP 404` ou
`SERVFAIL`. Le message complet du programme est dans `/var/log/messages`.

Pour ajouter un service, il faut un programme dans `/usr/local/lib/alert`, sur le modèle des
autres, et ses textes dans `/etc/messages`.

## Textes et langues

L'installation, les alertes, les outils et le journal sont en français ou en anglais, selon la
langue du système : celle de l'ordinateur pendant l'installation, puis celle du Pi, choisie à
la première question et notée dans `/etc/locale.conf`.

Chaque langue a son fichier dans [`/etc/messages`](root/etc/messages), par exemple
[`fr.conf`](root/etc/messages/fr.conf). Il contient aussi la présentation des alertes, le nom
de code et les emojis. Un mot entre accolades y est remplacé, soit par une valeur comme
`{error}`, `{code}` ou `{version}`, soit par une autre entrée du fichier. `message` montre
toutes les alertes sans rien envoyer, et `lbu commit` garde les changements.

Pour ajouter une langue, copier `en.conf` sous son code, `de.conf` par exemple, et le traduire.
Elle est alors proposée à l'installation. Ce qui n'est pas traduit reste en anglais.

## Mises à jour de sécurité

`update-system` passe un jour sur deux, à l'heure choisie, réglable dans
`/etc/crontabs/root`. Le Pi suit le fuseau horaire de l'ordinateur qui l'a installé. Les
paquets sont installés et essayés en mémoire, puis écrits sur la carte si `check-system` ne
trouve aucun problème. Sinon, le Pi redémarre sur la version précédente.

`check-system` contrôle le DNS, le blocage, l'accès à Internet, le DNS chiffré, SSH et
l'heure, et explique le premier problème trouvé.

## Mises à niveau d'Alpine

`upgrade-system` suit `update-system` et installe les nouvelles versions d'Alpine, noyau
compris. La carte porte deux systèmes complets, qui servent à tour de rôle. La nouvelle
version, dont la signature est vérifiée, est écrite sur la partition libre, puis démarrée une
seule fois, à l'essai. Elle est adoptée si `check-system` ne trouve aucun problème. Si elle
échoue ou ne démarre pas, le Pi revient tout seul à la précédente.

    upgrade-system           # chercher et installer une nouvelle version maintenant
    upgrade-system --back    # revenir à la version précédente, avec ses réglages d'alors
    upgrade-system --force   # réessayer une version qui a échoué

Le programme de démarrage du Pi doit dater de décembre 2022 ou plus tard. Raspberry Pi
Imager sait le mettre à jour.

## Sauvegarder et restaurer

Pour copier tous les réglages sur son ordinateur :

    (umask 077; ssh root@ADRESSE lbu package - > ~/mydns-backup.tgz)

Cette archive contient aussi les clés et les mots de passe : elle se garde en lieu sûr,
jamais dans ce dépôt.

Si la carte tombe en panne, écrire l'image d'Alpine sur une autre, puis lancer
`./install /media/$USER/PIBOOT ~/mydns-backup.tgz`. Le DNS revient à l'identique, alertes et
clés comprises.

## Licence

© 2026 N4TH4NOT, sous [licence GPL v3](LICENSE). Chacun peut utiliser, modifier et partager ce
projet. Qui en partage une version, modifiée ou non, doit en fournir le code sous la même licence.
Il est fourni sans aucune garantie.
