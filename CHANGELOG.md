# Changelog

Une section par version, la plus récente en haut. Le texte d'une section
devient tel quel la description de la release GitHub correspondante
(`.github/workflows/release.yml`) — l'écrire **avant** de pousser le tag.

One section per version, newest first. A section's text becomes the
matching GitHub release description as is — write it **before** pushing
the tag.

## v3.23.0

**Nouveautés**

- **Onglet Flash refait, en partant du device** : on choisit la carte (le
  device connecté, ou **Chercher les cartes** : ports USB et cartes
  nRF52 en attente en Bluetooth), puis le fichier, puis un récapitulatif
  (méthode, durée estimée, ce qui est conservé) et **Mettre à jour**. Le
  programme envoie lui-même `start ota` (par USB ou relayé en LoRa), attend
  la carte, reconnecte, puis vérifie la version et l'identité.
- **Flash nRF52 par Bluetooth** (T114, RAK4631, XIAO… avec le bootloader
  OTAFIX) : sans bouton pour un companion, le bootloader est retrouvé par
  son adresse. En ligne de commande : `dfu-scan`, `start-ota`, et
  `--ble <nom ou adresse> flash <paquet.zip>`. Validé sur un Heltec T114
  (companion Bluetooth et route LoRa).
- **ACL** : **Choisir un contact…** (contacts du companion et répertoire
  Privé) à côté de la clé publique, au lieu de la coller (64 caractères).
- **Horloge d'un répéteur** : à la connexion (USB direct), le Journal indique
  l'heure du device (`device clock: device 15:27 UTC, ahead of this computer
  by ~2 min (computer 15:29:07 UTC)`), et l'onglet Device l'affiche sous la
  barre d'actions (aussi dans l'infobulle de **Mettre à l'heure**), mise à
  jour après chaque « Mettre à l'heure ». Un refus « l'horloge ne peut pas
  reculer » dit maintenant de combien le device est en avance. (Le firmware
  ne donne l'heure qu'à la minute près pour un répéteur.)
- Onglet Device : bouton **📡 Envoyer un Advert** (entre **Mettre à l'heure** et
  **Redémarrer**) — le répéteur, room-server ou capteur s'annonce sur le
  réseau MeshCore (advert inondé, commande `advert`), en direct ou via LoRa ;
  grisé pour un companion. En ligne de commande : `advert` (et
  `advert --zerohop` pour les voisins directs seulement).
- La **version en cours** s'affiche en bas du menu **⚙ Réglages**.
- **Journal** : la première ligne indique la version du programme et la
  plate-forme (`meshcore-cfg v3.23.0 (linux x86_64, desktop)`), et un bouton
  **Enregistrer sous…** enregistre tout le Journal dans un fichier texte
  (version et heure d'enregistrement en tête), pour analyser un problème ou
  le joindre à un rapport de bug. Chaque ligne est **horodatée en UTC**
  (`HH:MM:SS` à l'écran, date complète dans le fichier), pour recouper avec
  les journaux d'un device ou d'un serveur. Les **traces `--debug`** (CLI et
  case Debug de l'interface) sont horodatées de la même façon, en UTC avec
  les millisecondes (`2026-09-28T07:31:05.123Z …`), et le fichier
  `meshcore-cfg-debug-….log` indique son heure de début.
- **Version web** (https://jmpuch.github.io/meshcore-cfg/) : même
  interface dans le navigateur (Web Serial / Web Bluetooth), avec flash
  nRF52 (USB, Bluetooth) et ESP32 ; installable, mise à jour automatique.
  Elle compte les visites de façon anonyme (pays et page, rien d'autre) ;
  l'application de bureau n'envoie aucune statistique.
- Onglet Template : l'identité s'édite en lignes (libellé | champ), les
  boutons carte sont à côté de la position, **Modèles fournis** est un
  bouton de la barre d'outils.

**Corrections**

- **Charger un fichier de régions seules** (par exemple `regions-example.json`)
  dans l'interface ne donne plus « missing field `vars` » : un fichier a
  besoin d'une section `vars` ou `regions` (le CLI l'acceptait déjà).
- Le mot « Erreur » et le compteur de l'onglet Contacts restaient en
  français dans une interface en anglais.
- Flash Bluetooth d'un companion : la mise à jour est envoyée sur la
  liaison déjà ouverte puis la liaison est coupée explicitement ; un
  companion déjà connu de BlueZ n'est plus pris pour un bootloader.
- **Sous Windows, le flash Bluetooth est désactivé** (le cache Bluetooth
  de Windows fait échouer la mise à jour d'un companion appairé) : le
  programme le dit et propose le câble USB. Il reste disponible sous
  Linux et dans la version web.

**What's new**

- **Flash tab rebuilt, device first**: pick the board (the connected
  device, or **Look for boards**: USB ports and nRF52 boards waiting over
  Bluetooth), then the file, then a summary (method, estimated time, what
  is kept) and **Update**. The program sends `start ota` itself (over USB
  or relayed over LoRa), waits for the board, reconnects, then checks the
  version and identity.
- **nRF52 flashing over Bluetooth** (T114, RAK4631, XIAO… with the OTAFIX
  bootloader): no button needed for a companion, the bootloader is found by
  its address. On the command line: `dfu-scan`, `start-ota`, and
  `--ble <name or address> flash <package.zip>`. Validated on a Heltec
  T114 (Bluetooth companion and LoRa route).
- **ACL**: **Pick a contact…** (companion contacts and the Private
  directory) next to the public key, instead of pasting it (64
  characters).
- **A repeater's clock**: on connection (direct USB), the Log states the
  device's time (`device clock: device 15:27 UTC, ahead of this computer
  by ~2 min (computer 15:29:07 UTC)`), and the Device tab shows it under
  the action bar (also in the **Set clock** tooltip), refreshed after each
  « Set clock ». A « clock cannot go backwards » refusal now says by how
  much the device is ahead. (The firmware only gives a repeater's time to
  the minute.)
- Device tab: **📡 Send an advert** button (between **Set clock** and
  **Restart**) — the repeater, room-server or sensor announces itself on
  the MeshCore network (flooded advert, `advert` command), direct or over
  LoRa; greyed out for a companion. On the command line: `advert` (and
  `advert --zerohop` for direct neighbours only).
- The **running version** is shown at the bottom of the **⚙ Settings**
  menu.
- **Log**: the first line gives the program version and the platform
  (`meshcore-cfg v3.23.0 (linux x86_64, desktop)`), and a **Save as…**
  button writes the whole Log to a text file (version and save time on
  top), to analyse a problem or attach it to a bug report. Every line is
  **timestamped in UTC** (`HH:MM:SS` on screen, full date in the file), to
  match against a device's or a server's logs. The **`--debug` traces**
  (CLI and the interface's Debug box) are timestamped the same way, in UTC
  with milliseconds (`2026-09-28T07:31:05.123Z …`), and the
  `meshcore-cfg-debug-….log` file states its start time.
- **Web version** (https://jmpuch.github.io/meshcore-cfg/): the same
  interface in the browser (Web Serial / Web Bluetooth), with nRF52 (USB,
  Bluetooth) and ESP32 flashing; installable, updates itself. It counts
  visits anonymously (country and page, nothing else); the desktop
  application sends no statistics.
- Template tab: the identity is edited in rows (label | field), the map
  buttons sit next to the position, **Bundled templates** is a toolbar
  button.

**Fixes**

- **Loading a regions-only file** (e.g. `regions-example.json`) in the
  interface no longer gives « missing field `vars` »: a file needs a `vars`
  or a `regions` section (the CLI already accepted it).
- The word « Erreur » and the Contacts tab counter stayed in French in an
  English interface.
- Bluetooth flashing of a companion: the update order is sent on the
  already-open link, which is then closed explicitly; a companion already
  known to BlueZ is no longer mistaken for a bootloader.
- **On Windows, Bluetooth flashing is disabled** (Windows' Bluetooth
  cache makes the update of a paired companion fail): the program says so
  and points to the USB cable. It stays available on Linux and in the web
  version.

## v3.22.0

**Nouveautés**

- **Régions autour du répéteur, sur une carte** (France métropole et DOM,
  Émirats arabes unis) : bouton **🗺 Choisir les régions sur la carte…**
  (section Régions, onglets Template et Device) ou **🗺 Régions…** à côté
  de la Position. Une fenêtre en 3 étapes : **où est le répéteur** (position
  du template ou du device, lien de carte collé, ou clic sur la carte),
  **quelle portée** (curseur, 10 à 100 km, mémorisée), **quelles zones
  relayer** (départements / émirats touchés par le cercle, avec leur
  distance). Une position sur une frontière coche toutes les zones qui s'y
  rejoignent ; les enclaves sont gérées.
- Aperçu de ce qui sera ajouté (`eu › fr › région › département`, ou
  `ae › émirat`), jauge **N / 32 régions** (la limite d'un répéteur), case
  **Définir … comme région home**, puis **Ajouter au template** : jamais
  d'écrasement, les nouvelles lignes sont mises en évidence et l'étape
  suivante est rappelée.
- Si le pack de régions du pays n'est pas actif, la fenêtre le signale et
  propose de l'activer d'un clic.
- Contours : IGN Admin Express COG 2018 / INSEE via france-geojson (Licence
  Ouverte, Etalab) ; Émirats : Natural Earth (domaine public).

**What's new**

- **Regions around the repeater, on a map** (France mainland and overseas
  departments, United Arab Emirates): **🗺 Pick regions on the map…**
  button (Regions section, Template and Device tabs) or **🗺 Regions…** next
  to the Position. A 3-step window: **where is the repeater** (the
  template's or device's position, a pasted map link, or a click on the
  map), **what range** (slider, 10 to 100 km, remembered), **which areas to
  relay** (departments / emirates the circle touches, with their
  distance). A position on a border ticks every area that meets there;
  enclaves are handled.
- Preview of what will be added (`eu › fr › région › department`, or
  `ae › emirate`), an **N / 32 regions** gauge (a repeater's limit), a
  **Set … as the home region** box, then **Add to the template**: nothing
  is ever overwritten, the new rows are highlighted and the next step is
  shown.
- If the country's region pack isn't active, the window says so and
  offers to enable it in one click.
- Outlines: IGN Admin Express COG 2018 / INSEE via france-geojson (Licence
  Ouverte, Etalab); Emirates: Natural Earth (public domain).

## v3.21.1

**Nouveautés**

- Onglet Device : menu **💾 Sauvegarde** — **Sauvegarder le device…** et
  **Restaurer / cloner depuis une sauvegarde…** : la sauvegarde est
  comparée au device connecté, « Écrire les écarts » applique. L'identité
  (clé privée) n'est restaurée que si on coche **« Restaurer aussi
  l'identité »** (décochée par défaut, impossible via LoRa).
- Onglet Template : **📋 Nouveau depuis le device** (l'ancien
  « Device->Template »).
- `path.hash.mode` s'affiche et se choisit en **octets** (1, 2 ou
  3 octets) au lieu de la valeur brute 0/1/2, qui prêtait à confusion.

**Corrections**

- Bandeaux « nouvelle version » et « device non configuré » : boutons
  lisibles (texte blanc sur bouton clair auparavant).

**What's new**

- Device tab: **💾 Backup** menu — **Save the device…** and **Restore /
  clone from a backup…**: the backup is compared with the connected
  device, "Write the diffs" applies. The identity (private key) is only
  restored if **"Also restore the identity"** is ticked (off by default,
  not possible over LoRa).
- Template tab: **📋 New from device** (formerly "Device->Template").
- `path.hash.mode` is shown and picked in **bytes** (1, 2 or 3 bytes)
  instead of the raw 0/1/2 value, which was misleading.

**Fixes**

- "New version" and "device not configured" banners: readable buttons
  (white text on a light button before).

## v3.21.0

**Nouveautés**

- **Thème clair retravaillé** : fonds légèrement bleutés, accent bleu,
  boutons blancs bien détachés, couleurs d'état (vert, orange, rouge) et
  pastilles lisibles sur fond clair. Choix du thème **Auto / Clair /
  Sombre**, mémorisé.
- **⚙ Réglages** : taille de l'interface, langue et thème regroupés dans
  un panneau, à droite de la barre de connexion — la barre tient sur une
  ligne.
- **Statut en pastille colorée** : grise, orange, verte — et orange avec
  le nom de la cible quand une cible LoRa est active.
- Onglet Device : **bandeau d'actions groupé** (lire / écrire / device)
  avec un menu **📤 Exporter** (Dump complet, Device->Template), et un
  écran d'accueil qui rappelle les étapes tant que rien n'est connecté.
- Au premier lancement, la **langue suit celle du système**.

**What's new**

- **Reworked light theme**: slightly blue-tinted backgrounds, blue accent,
  white buttons that stand out, status colors (green, orange, red) and
  pills readable on a light background. **Auto / Light / Dark** theme
  choice, remembered.
- **⚙ Settings**: interface size, language and theme grouped in a panel,
  on the right of the connection bar — the bar fits on one line.
- **Colored status pill**: gray, orange, green — and orange with the
  target's name when a LoRa target is active.
- Device tab: **grouped action bar** (read / write / device) with an
  **📤 Export** menu (Full dump, Device->Template), and a start screen
  recalling the steps while nothing is connected.
- On first launch, the **language follows the system's**.

## v3.20.0

**Nouveautés**

- **Cible LoRa inconnue du companion** : elle est ajoutée automatiquement
  à ses contacts à la connexion — plus besoin que le companion l'ait déjà
  entendue. Le type (répéteur, room server, capteur) se choisit dans la
  ligne Cible, seulement quand la clé est inconnue (`--room`/`--sens` en
  ligne de commande).
- **Connexion rapide** à une cible LoRa et au retour sur le companion
  local : seul le nom est lu, les autres champs affichent « ?? » jusqu'à
  « Lire » ou « Comparer au template ».
- Bouton **« Se déconnecter de la cible »** : on quitte le device distant,
  le companion reste connecté.
- **Infos du device** (onglet Device, et `info` en ligne de commande) :
  firmware, carte, batterie, stockage, uptime, bruit/RSSI/SNR, paquets —
  en direct, via LoRa ou sur un companion.
- **Mettre à l'heure** (bouton, et `sync-time`) : règle l'horloge d'un
  répéteur, room server ou capteur sur celle du PC, en direct comme via
  LoRa.
- **PIN Bluetooth** du companion en champ de template (`ble.pin` : 0 =
  automatique, ou 6 chiffres ; appliqué au redémarrage).
- Nouveaux champs de template répéteur : **`powersaving`**, **`gps`**,
  **`gps.advert`** et les réglages de capteurs **`sensor.<clé>`**.
- Onglet Contacts : bouton **Supprimer** (avec confirmation).
- **Progression visible** dans la barre de connexion : détection du
  device, lecture en cours, contacts « x/total ».
- Liste des cibles triée : contacts privés d'abord, puis ordre
  alphabétique.
- Cellule « Template (voulu) » : une infobulle montre comment la valeur
  est lue (texte, nombre…) et ce qui sera réellement envoyé.

**Corrections**

- Connexion série directe (répéteur, room server, capteur) : une réponse
  arrivée en retard (écriture lente en flash sur nRF52) décalait toutes les
  lectures suivantes d'une commande — les valeurs affichées ne
  correspondaient plus aux champs. Les réponses sont désormais rattachées à
  leur commande.

**What's new**

- **LoRa target unknown to the companion**: it's added to its contacts
  automatically on connect — the companion no longer needs to have heard
  it first. The type (repeater, room server, sensor) is picked in the
  Target row, only when the key is unknown (`--room`/`--sens` on the
  command line).
- **Quick connect** to a LoRa target and when going back to the local
  companion: only the name is read, other fields show "??" until "Read" or
  "Compare against template".
- **"Disconnect from target"** button: leaves the remote device, the
  companion stays connected.
- **Device info** (Device tab, and `info` on the command line): firmware,
  board, battery, storage, uptime, noise/RSSI/SNR, packets — direct, over
  LoRa or on a companion.
- **Set clock** (button, and `sync-time`): sets a repeater, room server or
  sensor clock to the PC's, direct or over LoRa.
- Companion **Bluetooth PIN** as a template field (`ble.pin`: 0 =
  automatic, or 6 digits; applied on restart).
- New repeater template fields: **`powersaving`**, **`gps`**,
  **`gps.advert`** and sensor settings **`sensor.<key>`**.
- Contacts tab: **Remove** button (with confirmation).
- **Visible progress** in the connection bar: device detection, current
  read, contacts "x/total".
- Target list sorted: private contacts first, then alphabetical.
- "Template (desired)" cell: a tooltip shows how the value is read (text,
  number…) and exactly what will be sent.

**Fixes**

- Direct serial connection (repeater, room server, sensor): a late reply
  (slow flash write on nRF52) shifted every following read by one command
  — the displayed values no longer matched their fields. Replies are now
  tied to their command.

## v3.19.0

**Nouveautés**

- **Flash des cartes nRF52** (RAK4631/WisBlock, Heltec T114, …) : l'onglet
  « ESP-Flash » devient **Flash** et accepte aussi le `.zip` DFU que
  MeshCore publie pour ces cartes. La carte passe toute seule en mode
  bootloader et son nouveau port est retrouvé automatiquement ; en cas
  d'échec, la case « Carte déjà en mode bootloader » permet de flasher
  après un double appui sur reset. Même chose en ligne de commande :
  `flash <fichier>.zip` (option `--bootloader`).
- Le paquet est vérifié avant envoi (CRC16 du manifeste).
- **Mise à jour du bootloader OTAFIX** (conseillée par le flasher
  officiel) : le `.zip` SoftDevice + bootloader de ta carte est accepté,
  derrière une confirmation explicite (case dans l'onglet Flash,
  `--update-bootloader` en ligne de commande). Un paquet fait pour une
  carte d'un autre fabricant est refusé avant tout envoi. Le firmware
  MeshCore est effacé : reflashe-le juste après.

**What's new**

- **Flashing nRF52 boards** (RAK4631/WisBlock, Heltec T114, …): the
  "ESP-Flash" tab becomes **Flash** and also takes the DFU `.zip` MeshCore
  publishes for these boards. The board switches to its bootloader on its
  own and its new port is found automatically; if that fails, the "Board
  already in bootloader mode" checkbox lets you flash after pressing reset
  twice. Same on the command line: `flash <file>.zip` (`--bootloader`).
- The package is checked before sending (manifest CRC16).
- **OTAFIX bootloader update** (recommended by the official flasher):
  your board's SoftDevice + bootloader `.zip` is accepted, behind an
  explicit confirmation (checkbox in the Flash tab, `--update-bootloader`
  on the command line). A package made for another vendor's board is
  refused before anything is sent. The MeshCore firmware gets erased:
  flash it again right after.

## v3.18.1

**Nouveautés**

- La mise à jour intégrée récupère aussi les **templates** et les **packs de
  régions** de la release : un fichier que tu n'as pas encore est ajouté, un
  fichier identique est laissé tel quel, et un fichier que tu as déjà dans
  une autre version n'est **jamais écrasé** — la version de la release est
  déposée à côté sous le nom `<fichier>.new`. Le Journal liste ce qui a été
  ajouté.
- Actif pour les mises à jour lancées **depuis** la v3.18.1 : si tu es en
  v3.18.0, cette mise à jour-ci ne remplace encore que l'exécutable.

**What's new**

- The built-in update now also brings the release's **templates** and
  **region packs**: a file you don't have yet is added, an identical one is
  left as is, and a file you already have in another version is **never
  overwritten** — the release's version is saved next to it as
  `<file>.new`. The Log lists what was added.
- Applies to updates started **from** v3.18.1 on: from v3.18.0, this update
  still only replaces the executable.

## v3.18.0

**Nouveautés**

- **Mise à jour intégrée** : quand une nouvelle version est publiée, le
  bandeau bleu propose **Mettre à jour** — téléchargement de l'archive de ta
  plateforme, vérification de son empreinte SHA-256, remplacement de
  l'exécutable, puis **Relancer** redémarre dans la nouvelle version,
  réglages conservés. Rien ne se fait sans ton clic.
- Première version capable de se mettre à jour elle-même : depuis une
  version antérieure, installe celle-ci à la main une dernière fois.

**What's new**

- **Built-in update**: when a new version is published, the blue banner
  offers **Update** — downloads your platform's archive, checks its SHA-256
  digest, replaces the executable, then **Restart** relaunches into the new
  version with your settings kept. Nothing happens without your click.
- First version able to update itself: from an older version, install this
  one by hand one last time.

## v3.17.0

**Nouveautés**

- **Interface bilingue français / anglais** : sélecteur **FR | EN** à côté de
  « Taille de l'interface », changement immédiat, choix mémorisé.
- Nouveau bouton **Device->Template** (onglet Device) : transforme la
  lecture d'un device en template réutilisable — par exemple comme base d'un
  déploiement en lot — **sans** clé privée/publique ni position.

**Corrections**

- Onglet Template : les sections (Régions, ACL, Radio & réseau, Avancé) ne
  se referment plus quand on ajoute ou supprime une entrée.
- Supprimer un champ d'un template ne mélange plus l'ordre des autres
  champs (y compris dans le fichier enregistré).
- Le bouton de retrait (pack de régions, contacts et canaux privés)
  s'affiche enfin (« × » au lieu d'une case vide).
- Textes d'aide mis à jour (boutons renommés depuis la refonte), captures
  d'écran refaites, série anglaise pour le README anglais.

**What's new**

- **Bilingual French / English interface**: **FR | EN** selector next to
  "Interface size", instant switch, choice remembered.
- New **Device->Template** button (Device tab): turns a device read into a
  reusable template — e.g. as the base of a batch deploy — **without** the
  private/public key or the position.

**Fixes**

- Template tab: sections (Regions, ACL, Radio & network, Advanced) no longer
  collapse when adding or removing an entry.
- Deleting a template field no longer shuffles the other fields' order
  (saved file included).
- The remove button (region packs, private contacts and channels) now
  shows ("×" instead of an empty box).
- Help texts updated (buttons renamed since the redesign), screenshots
  retaken, English set for the English README.
