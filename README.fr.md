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
| `custom.conf` | domaines à bloquer ou à autoriser soi-même |
| `access.conf` | réseaux servis ; un VPN ou un préfixe IPv6 s'ajoutent ici |
| `unbound.conf.d/mydns.conf` | cache, vitesse et sécurité |

Les noms de `homelab.conf` passent avant ceux d'Internet. Le domaine choisi peut donc aussi
exister sur Internet : ses autres noms y restent cherchés.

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
