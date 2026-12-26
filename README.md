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

Les fichiers installés sont dans `root/`, chacun à son emplacement sur le Pi.

## Système de base

- Accès : `ssh root@ADRESSE`, par clé uniquement. Le mot de passe root, vide au départ, ne
  sert qu'avec un écran et un clavier ; `passwd` permet d'en choisir un.
- Alpine tourne entièrement en mémoire. **Une modification n'est gardée qu'après
  `lbu commit`**, qui enregistre `/etc` et les chemins de
  [`lbu.list`](root/etc/apk/protected_paths.d/lbu.list) sur la carte.
- L'adresse du Pi et celle de la box sont dans `/etc/network/interfaces`.
