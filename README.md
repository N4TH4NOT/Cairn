# Cairn

English | [Français](README.fr.md)

A DNS server for the home, on a Raspberry Pi running Alpine Linux. It is named after cairns,
the piles of stones that mark a path.

## Install

You need a 64-bit Raspberry Pi connected to the router with a cable, an SD card of 4 GB or more, and
a Linux computer with an SSH key (`ssh-keygen` creates one).

1. Download the "Raspberry Pi" image of [Alpine Linux](https://alpinelinux.org/downloads/),
   version 3.25 or later, file `aarch64.img.gz`. Write it to the card, with Raspberry Pi Imager
   for example.
2. Plug the card in again, then run `./install /media/$USER/PIBOOT`, with the folder where it is
   mounted, and answer the questions below.
3. Put the card in the Pi and plug it in. It finishes by itself in a few minutes, then sends the
   alert "up and running" through the services you ticked.
4. In the DHCP settings of the router, enter the address of the DNS server as the only DNS
   server.

| Question | Conflict reported |
|---|---|
| language of the alerts and tools | |
| address of the router | |
| fixed address of the DNS server | already used by a machine on the network |
| host name | already used by another machine |
| domain of the local network | already announced by the router, or `.local` |
| machines to name | name given twice, always refused |
| other networks to serve, a VPN for example | public network, always refused |
| hour of the updates | |
| memory of the Pi, then threat lists to tick | list too big, always refused |
| alert services, in a list to tick | test message refused or not received |

The other answers can be kept despite the conflict. A summary lets you correct everything before
the card is written. The installed files are in `root/`, each at its place on the Pi; the words
`@…@` in them are replaced by your answers.

## Base system

- Access: `ssh root@ADDRESS`, with a key only. The root password, empty at first, is only used
  with a screen and a keyboard; `passwd` sets one.
- Alpine runs entirely in memory. **A change is only kept after `lbu commit`**, which saves
  `/etc` and the paths listed in [`lbu.list`](root/etc/apk/protected_paths.d/lbu.list) to the
  card.
- The addresses of the Pi and of the router are in `/etc/network/interfaces`.

## DNS

Unbound looks up every address itself, from the root of the Internet, without any third-party
resolver.

| File in `/etc/unbound` | Role |
|---|---|
| `homelab.conf` | names of the local network, in the chosen domain |
| `threats.list` | threat lists, ticked or not |
| `custom.conf` | domains to block or to allow yourself |
| `access.conf` | networks served; add a VPN or an IPv6 prefix here |
| `unbound.conf.d/mydns.conf` | cache, speed and security |

The names in `homelab.conf` come before those of the Internet. The chosen domain can therefore
also exist on the Internet: its other names are still looked up there.

An Internet name cannot point to a machine at home, because a malicious page could use it to reach
the router or another device. For a site hosted at home, give its local address in `homelab.conf`, or
its domain with `private-domain` in `mydns.conf`.

To apply a change without interruption, then keep it:

    unbound-checkconf && unbound-control fast_reload && lbu commit

`lbu commit` refuses a configuration that the DNS server could not read again. The service is
called `mydns` and restarts by itself if it stops.

An address that is already known is given in less than a millisecond. If it expired less than a
day ago, it is still given, then renewed right away. To find the others faster, Unbound keeps a
verified copy of the root zone and prefers the fastest servers.

This DNS server is not meant to be open to the whole Internet. Away from home, use a VPN.

## Blocking malicious domains

You tick the threat lists during the installation. The one that best suits the memory of the Pi is
highlighted, and those that are too big for it cannot be ticked. Ads are not targeted.

| List | What it blocks | Domains | File | RAM of the Pi | Terms |
|---|---|---|---|---|---|
| [HaGeZi TIF](https://github.com/hagezi/dns-blocklists) | scams, malware, phishing | 868,000 | 15 MB | 2 GB | GPL v3 |
| HaGeZi TIF medium | the same, but lighter | 261,000 | 5 MB | 1 GB | GPL v3 |
| [Phishing Army](https://phishing.army) | phishing | 147,000 | 3 MB | 1 GB | free for individuals, to be checked by companies |
| [CERT Polska](https://cert.pl/en/warning-list/) | phishing, official Polish list | 130,000 | 3 MB | 1 GB | free, even for companies |
| [Romain Marcoux](https://github.com/romainmarcoux/malicious-domains) | phishing, a quarter in .fr | 131,000 | 3 MB | 1 GB | MIT |
| [Phishing Filter](https://gitlab.com/malware-filter/phishing-filter) | phishing, small list | 14,500 | 390 KB | 1 GB | CC BY-SA 4.0 |
| [Red Flag Domains](https://red.flag.domains) | new suspicious French names | 45,000 | 869 KB | 1 GB | CC BY-NC-SA 4.0, no commercial use |
| [URLhaus](https://gitlab.com/malware-filter/urlhaus-filter) | sites that spread malware | 3,000 | 334 KB | 1 GB | CC0 and MIT |
| [Infoblox](https://github.com/infobloxopen/threat-intelligence) | major attack campaigns | 24,000 | 1 MB | 1 GB | CC BY 4.0 |
| [Echap](https://github.com/AssoEchap/stalkerware-indicators) | spyware on phones | 900 | 20 KB | 1 GB | CC BY 4.0 |
| [NoCoin](https://github.com/hoshsadiq/adblock-nocoin-list) | hidden cryptocurrency mining | 300 | 8 KB | 1 GB | MIT |
| [HaGeZi DGA 7 days](https://github.com/hagezi/nrd) | recent names made at random | 616,000 | 15 MB | 2 GB | GPL v3 |
| HaGeZi DGA 30 days | the same, over 30 days | 2,700,000 | 64 MB | 4 GB | GPL v3 |
| HaGeZi NRD 7 days | any name created in the last 7 days | 3,375,000 | 55 MB | 4 GB | GPL v3 |
| HaGeZi NRD 14 days | those created 8 to 14 days ago | 4,093,000 | 66 MB | 8 GB | GPL v3 |

HaGeZi TIF is recommended from 2 GB of RAM, and HaGeZi TIF medium, which it contains, for 1 GB.
Phishing Army contains CERT Polska. The NRD lists block all recent names, which attackers create in
bulk, so new honest sites as well. The DGA lists only keep those that look random, as some malware
does.

For all the lists together, a Pi with 1 GB can block 500,000 domains, and one million more for each
extra GB: 1.5 million with 2 GB, 3.5 million with 4 GB. This is because the old and the new version
are both in memory during an update. Numbers and sizes date from December 2026.

    update-threats            # update the lists now
    update-threats --setup    # choose other lists

`update-threats` runs every day, checks the lists and loads them without interruption. If one of
them is missing or arrives incomplete, its last version stays active. A copy on the card is used at
start-up, which takes about 7 seconds longer per million domains. A domain blocked by mistake can be
allowed in `custom.conf`. The names in `homelab.conf` and the servers of the updates, alerts and
time are never blocked.

To add a list, write one more line in [`threats.list`](root/etc/unbound/threats.list), then tick it
with `update-threats --setup`.

## Encrypted DNS

DNS over TLS, port 853, for the same networks. Android uses it by itself with "Private DNS:
Automatic". The self-signed certificate is created during the installation.

## Fast start-up

After a power cut, the DNS server responds in about twenty seconds: `early-link` enables the
network port before everything else, and Unbound loads while it negotiates. `time-sync` takes the
time from the router, or failing that from the Internet, because DNSSEC needs it.

## Alerts

    ↩️ Cairn: upgrade cancelled
    Version 3.25.2 caused a problem: encrypted DNS is not responding. The previous version is
    running again.

An alert is sent when something goes wrong, through every service you ticked:

| Service | What you need |
|---|---|
| ntfy | the ntfy app, without an account; a personal server works too |
| Email | an account with any provider, and `curl` on the computer for the test |
| Telegram | a bot created with @BotFather |
| Discord | the right to create a webhook in a channel |
| Webhook | a Slack, Mattermost or compatible address |
| Text messages through OVHcloud | an SMS account with credits; works with every operator |
| Text messages through an operator | being a customer of Andrews & Arnold (UK), Free Mobile (France), Orange (Africa and the Middle East) or sipgate (Germany) |

`alert --setup` opens the list again and sends a test. If a service is unreachable, the alert
waits on the card and leaves at most fifteen minutes after the service is back. Without any
service, alerts stay in `/var/log/messages`.

If the network or a program returned an error code, the alert gives it, like `HTTP 404` or
`SERVFAIL`. The full message of the program is in `/var/log/messages`.

To add a service, you need a program in `/usr/local/lib/alert`, modelled on the others, and its
texts in `/etc/messages`.

## Texts and languages

The installation, the alerts, the tools and the log are in English or French, depending on the
language of the system: that of the computer during the installation, then that of the Pi, chosen
in the first question and stored in `/etc/locale.conf`.

Each language has its file in [`/etc/messages`](root/etc/messages), for example
[`en.conf`](root/etc/messages/en.conf). It also holds the layout of the alerts, the code name and
the emojis. A word in braces is replaced, either by a value like `{error}`, `{code}` or
`{version}`, or by another entry of the file. `message` shows all the alerts without sending
anything, and `lbu commit` keeps the changes.

To add a language, copy `en.conf` under its code, `de.conf` for example, and translate it. It is
then offered during the installation. Whatever is not translated stays in English.

The comments in the scripts and settings are in French.

## Security updates

`update-system` runs every other day, at the chosen hour, which can be changed in
`/etc/crontabs/root`. The Pi uses the time zone of the computer that installed it. The packages
are installed and tried in memory, then written to the card if `check-system` finds no problem.
Otherwise, the Pi restarts on the previous version.

`check-system` checks the DNS server, the blocking, the Internet access, the encrypted DNS, SSH
and the clock, and explains the first problem found.

## Alpine upgrades

`upgrade-system` follows `update-system` and installs new versions of Alpine, kernel included.
The card holds two complete systems, used in turn. The new version, whose signature is checked,
is written to the free partition, then started only once, on trial. It is adopted if
`check-system` finds no problem. If it fails or does not start, the Pi returns to the previous one
by itself.

    upgrade-system           # look for a new version and install it now
    upgrade-system --back    # return to the previous version, with its settings of that time
    upgrade-system --force   # try again a version that failed

The boot firmware of the Pi must date from December 2022 or later. Raspberry Pi Imager can update
it.

## Back up and restore

To copy all the settings to your computer:

    (umask 077; ssh root@ADDRESS lbu package - > ~/mydns-backup.tgz)

This archive also contains the keys and passwords: keep it in a safe place, never in this
repository.

If the card fails, write the Alpine image to another one, then run
`./install /media/$USER/PIBOOT ~/mydns-backup.tgz`. The DNS server comes back exactly as it was,
alerts and keys included.

## License

© 2026 N4TH4NOT, under the [GPL v3 license](LICENSE). Anyone may use, modify and share this project.
Whoever shares a version of it, modified or not, must supply its source code under the same
license. It comes without any warranty.
