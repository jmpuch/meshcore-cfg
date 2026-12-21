# meshcore-cfg

[![Français](https://img.shields.io/badge/langue-Fran%C3%A7ais%20%E2%9C%93-0055A4?style=for-the-badge)](README.md)
[![English](https://img.shields.io/badge/lang-English-CF142B?style=for-the-badge)](README-en.md)

Outil (Rust) pour configurer des devices [MeshCore](https://meshcore.io/) —
répéteur, room-server, sensor **et companion** (série ou Bluetooth) — avec
une interface graphique pour un usage simple, et un CLI complet pour
l'usage avancé/scriptable. Application de templates de configuration
complets, assistant région (44 pays), gestion de l'ACL (droits
admin/guest), configuration d'un companion à distance via un autre
companion sur le mesh LoRa, et flash de firmware en natif (ESP32 et
nRF52, y compris la mise à jour du bootloader OTAFIX).

> **Sources** : pas encore publiées — ce repo distribue uniquement les
> binaires précompilés (voir [Releases](https://github.com/jmpuch/meshcore-cfg/releases)
> pour le détail de chaque version). Si l'outil intéresse plus largement,
> les sources suivront.

## Version web (sans installation)

**<https://jmpuch.github.io/meshcore-cfg/>** — la même application,
directement dans le navigateur : rien à installer, toujours la dernière
version publiée. Même interface et mêmes fonctions que l'application de
bureau (onglets Device, Template, Contacts, Commandes, Flash, Déploiement
en lot, Privé, carte des régions, FR/EN, thèmes).

- **Connexion** : **USB** pour tous les devices (Web Serial) et
  **Bluetooth** pour les companions (Web Bluetooth). Pas de liste de ports
  dans l'application : au clic sur **Connecter**, c'est la fenêtre du
  navigateur qui propose le port ou l'appareil (filtrée sur les
  companions MeshCore en Bluetooth ; l'appairage éventuel passe par la
  fenêtre habituelle du système).
- **Flash** : cartes **nRF52** (`.zip` : RAK4631, Heltec T114, XIAO,
  T1000-E…) par **câble USB ou Bluetooth**, cartes **ESP32** (`.bin`
  fusionné : Heltec V2/V3/V4…) par **câble USB** (via esptool-js
  d'Espressif, livré avec la page). Pour un nRF52 en marche, la carte est
  basculée toute seule en mode mise à jour ; elle réapparaît alors sous
  une autre identité USB (ou comme un nouvel appareil Bluetooth) que le
  navigateur demande de choisir (en USB, **une seule fois** : il s'en
  souvient ensuite).
  Mise à jour du bootloader OTAFIX par câble, avec la même confirmation
  obligatoire que l'application de bureau.
- **Fichiers** : les templates et packs de régions livrés avec
  l'application sont intégrés à la page (**Modèles fournis**,
  **+ Pack fourni**) ; **Charger** ouvre aussi un fichier de ton
  ordinateur ; tout enregistrement (template, sauvegarde du device,
  contacts, série CSV) devient un **téléchargement**.
- **Différences avec l'application de bureau** : pas de flash d'une cible
  distante via LoRa (`start ota` relayé), pas de journal de debug, pas de
  liste des cartes branchées (le navigateur ne peut pas les énumérer). Le
  flash Bluetooth, désactivé dans l'application Windows, est en revanche
  disponible dans la version web (c'est Chrome qui gère le Bluetooth).
- **Navigateurs** : **Chrome, Edge ou Opera** sur ordinateur (Windows,
  macOS, Linux ; sous Linux le Bluetooth web peut demander une option de
  Chrome). Sur **Android**, Chrome donne le Bluetooth mais pas l'USB.
  Firefox et Safari n'ont pas ces API.
- **Installable** comme une application (icône **Installer** dans la barre
  d'adresse) ; fonctionne ensuite aussi hors connexion.
- **Confidentialité** : la page est un simple fichier statique ; tout se
  passe dans ton navigateur, entre lui et le device, et les réglages
  (langue, taille, répertoire privé…) restent dans le navigateur. Seule
  exception : à chaque ouverture, un **compteur de visites anonyme**
  ([GoatCounter](https://www.goatcounter.com/), sans cookie) reçoit
  « la page a été ouverte » (dans un onglet ou comme application
  installée) — jamais aucune donnée des devices, des templates ou des
  contacts. C'est ce qui remplace, pour la version web, les compteurs de
  téléchargement des releases.

La version en cours est affichée en bas du menu **⚙ Réglages** et dans le
titre de l'onglet.

## Installation

Télécharger l'archive correspondant à votre système depuis la page
[Releases](https://github.com/jmpuch/meshcore-cfg/releases) — chacune
contient déjà tout le nécessaire pour démarrer : le binaire, un dossier
[`templates/`](templates/) (voir « Comparer à un template » plus bas) et
un dossier [`region-packs/`](region-packs/) (voir « Packs de régions »
plus bas ; le programme cherche par défaut `region-packs/france.json` à
côté de lui) :

- **Linux** (x86_64) : `meshcore-cfg-linux-x86_64.zip`
- **Windows** (x86_64) : `meshcore-cfg-windows-x86_64.zip` — le binaire à
  l'intérieur est autonome, aucune DLL supplémentaire à installer
- **macOS** (Intel + Apple Silicon, binaire universel) :
  `meshcore-cfg-macos-universal.zip`

Extraire l'archive, puis rendre le binaire exécutable sur Linux/macOS :

```bash
unzip meshcore-cfg-linux-x86_64.zip -d meshcore-cfg   # ou -windows-x86_64 / -macos-universal
chmod +x meshcore-cfg/meshcore-cfg   # Linux/macOS uniquement
```

**Double-cliquer sur le binaire extrait (ou le lancer sans aucun argument)
ouvre l'interface graphique.** C'est le point d'entrée normal pour la
plupart des usages — le CLI (ligne de commande, avec des arguments) reste
disponible en parallèle pour l'usage avancé, voir plus bas. Le binaire
doit rester dans le même dossier que `templates/` et `region-packs/`
extraits à côté de lui pour que ces deux fonctions marchent — la
résolution de chemin accepte aussi bien un fichier à côté du binaire que
dans son sous-dossier, donc si vous déplacez le binaire seul plus tard,
lui recréer un sous-dossier `templates/`/`region-packs/` à côté suffit.

**Gatekeeper (macOS)** : le binaire n'étant pas signé/notarié par un
compte développeur Apple, macOS refuse de le lancer au premier essai
(« ne peut pas être ouvert car il provient d'un développeur non identifié »).
Deux façons de passer outre : **Réglages Système → Confidentialité et
sécurité**, faire défiler jusqu'au message concernant le fichier bloqué et
cliquer *Autoriser quand même* ; ou en ligne de commande, une fois pour
toutes :

```bash
xattr -d com.apple.quarantine ./meshcore-cfg
```

**Antivirus (Windows)** : un exécutable non signé et tout juste publié peut
se faire signaler par certains antivirus — c'est un faux positif habituel
pour ce genre d'outil (rien à voir avec le code), lié à l'absence de
signature et à la nouveauté du fichier plutôt qu'à un comportement
suspect réel. Si ça arrive, ajouter une exception suffit ; le signaler
comme faux positif à l'éditeur de votre antivirus aide à corriger ça pour
tout le monde.

## Premiers pas (interface graphique)

### 1. Brancher le device et choisir le port

Le device se branche en USB (ou, pour un companion, peut aussi se
retrouver en Bluetooth). Lancez `meshcore-cfg` sans argument : l'écran
qui s'ouvre propose un choix **USB**/**Bluetooth**, un sélecteur de port
(ou de nom Bluetooth), et un bouton **Connecter**.

Pas besoin d'indiquer le type de device (répéteur, room-server, sensor ou
companion) — le programme le détecte tout seul à la connexion.

**Trouver son port** si le sélecteur ne le propose pas déjà :

- **Windows** — Gestionnaire de périphériques → « Ports (COM & LPT) » : le
  device apparaît typiquement comme `Silicon Labs CP210x USB to UART Bridge
  (COMx)` (ou `CH340` selon la board). Si rien n'apparaît alors que le
  câble est branché, c'est probablement le driver CP210x à installer
  manuellement (pas toujours présent par défaut sur Windows).
- **Linux/macOS** — le bouton ↻ à côté du sélecteur de port rafraîchit la
  liste ; le device apparaît comme `/dev/ttyUSB0` (Linux) ou
  `/dev/tty.usbmodemXXXX`/`/dev/tty.usbserial-XXXX` (macOS).

### 2. Se connecter

Une fois le port choisi, cliquez **Connecter**. La pastille de statut, à
droite de la barre, passe de gris (*Non connecté*) à orange (*Connexion…*)
puis, une fois le type de device détecté, au **vert** avec son nom et son
type (Sensor, Repeater, RoomServer ou Companion). Quand une cible LoRa est
active, elle devient **orange** et affiche le nom de la cible : on sait
toujours sur quel device on agit. Le détail s'affiche au survol.

![Écran de lancement, avant connexion](docs/screenshots/01-lancement.png)

*(Avant toute connexion, l'onglet Device rappelle les étapes. Si un
template avait été utilisé la dernière fois, il est rechargé tout seul et
son tableau s'affiche à la place — voir l'étape 4.)*

### 3. L'onglet Device se remplit tout seul

Dès la connexion établie, tous les attributs du device sont lus
automatiquement (pas besoin de cliquer sur « 📄 Lire » en premier) —
chaque ligne du tableau apparaît au fur et à mesure de sa lecture,
plutôt que d'attendre la fin de la lecture complète. La barre d'actions
en haut de l'onglet est groupée : **📄 Lire** et **🔄 Comparer au
template** | **⬆ Écrire les écarts** | **🕒 Mettre à l'heure**,
**📡 Envoyer un Advert** (répéteur) et **🔌 Redémarrer**, et à droite un menu **💾 Sauvegarde** (**Sauvegarder
le device…**, **Restaurer / cloner depuis une sauvegarde…**). La progression (détection du device, champ en
cours de lecture, contacts « x/total ») s'affiche dans la barre de
connexion, en haut. Tant que rien n'est connecté, l'onglet affiche une
carte qui rappelle les étapes.

![Onglet Device, avec template chargé](docs/screenshots/02-connecte-companion.png)

*(Capturée sans connexion active — le tableau/ACL/Régions s'affichent
identiquement une fois connecté, avec en plus la colonne « Device (lu) »
remplie.)*

Chaque champ a sa propre ligne : la valeur actuellement lue sur le
device dans la colonne **Device (lu)** (non éditable — c'est une lecture
directe du matériel), et la valeur voulue dans **Template (voulu)**, avec
un bouton **Appliquer** pour l'écrire sur le device. Les champs en orange
sont des champs sensibles ou documentés-mais-désactivés dans le template
chargé (voir plus bas) — ils restent visibles mais ne s'appliquent pas
tant que le `#` n'est pas retiré du fichier.

### 4. Comparer à un template

Un template se charge ou se crée dans l'onglet **Template** (« Nouveau »
ou « Charger un template... », voir plus bas — il n'y a qu'un seul
template actif à la fois, partagé entre les deux onglets). De retour
dans **Device**, le bouton **Comparer au template** affiche, pour chaque
champ, la valeur actuellement lue **et** la valeur voulue par le
template, côte à côte :

- **Vert** : la valeur lue correspond déjà au template — rien à faire.
- **Rouge** : ça diffère — le bouton **Appliquer** de cette ligne écrit
  uniquement ce champ-là.
- **Orange** : champ sensible (clé privée, secret de canal...) ou
  volontairement désactivé dans le template (préfixé `#`) — jamais
  appliqué automatiquement, même par « Écrire les écarts ».

Le bouton **⬆ Écrire les écarts**, en haut, écrit d'un coup tous les
champs qui diffèrent (hors ceux désactivés/sensibles) — son libellé
affiche directement le nombre de changements en attente (« Écrire les
écarts (3) ») et s'allume en bleu dès qu'il y a quelque chose à
écrire. Le dernier template utilisé est mémorisé automatiquement et
rechargé au prochain lancement du programme.

## Réglages : taille, langue, thème

Le bouton **⚙ Réglages**, à droite de la barre de connexion, ouvre un
panneau qui regroupe la taille de l'interface, la langue et le thème. Il
reste ouvert tant qu'on clique dedans, et se ferme d'un clic à côté. La
version du programme en cours est indiquée en bas du panneau.

### Taille de l'interface

Le texte trop petit sur un grand écran (4K, etc.) ? **« Taille de
l'interface »** propose **-**/**+**/**Réinitialiser** pour ajuster la
taille de tout le texte et des contrôles d'un coup — la valeur choisie est
mémorisée d'un lancement à l'autre. Les raccourcis clavier `Ctrl +`/
`Ctrl -`/`Ctrl 0` (`Cmd` sur macOS) font la même chose sans passer par la
souris.

### Langue de l'interface

L'interface existe en **français** et en **anglais** : sélecteur
**FR**/**EN**. Le changement est immédiat, sans redémarrage, et le choix
est mémorisé d'un lancement à l'autre. Au tout premier lancement, la
langue suit celle du système (français pour un système en français,
anglais sinon). Seule l'interface est traduite : les lignes techniques du
Journal (même style que la sortie du CLI), les réponses des devices, les
messages d'erreur bas niveau et les noms des packs de régions restent tels
quels.

### Journal

Le panneau **Journal**, en bas de la fenêtre, garde la trace de ce que fait
le programme. Sa première ligne donne la version et la plate-forme
(`meshcore-cfg v3.23.0 (linux x86_64, desktop)`). Le bouton **Enregistrer
sous…** enregistre tout le Journal dans un fichier texte (version et heure
d'enregistrement en tête) : à joindre à un rapport de problème. Chaque ligne
est horodatée en **UTC** (heure du méridien de Greenwich : 2 h de moins que
l'heure d'été française), pour recouper avec les journaux d'un device ou d'un
serveur.

### Thème

**Auto** (suit le mode clair/sombre du système), **Clair** ou **Sombre** —
mémorisé. Le thème clair a ses propres couleurs (accent bleu, fonds
teintés, couleurs d'état contrastées), pas seulement l'inverse du sombre.

## Mises à jour

**Version web** : rien à faire, la page est toujours la dernière version
publiée (un rechargement suffit après une publication).

**Application de bureau** : au lancement, le programme vérifie sur GitHub si une version plus récente
est publiée. Si c'est le cas, un bandeau bleu le signale en haut de la
fenêtre, avec un bouton **Mettre à jour** : il télécharge l'archive de ta
plateforme, vérifie son empreinte SHA-256 (celle que GitHub calcule pour
chaque fichier publié), puis remplace l'exécutable. Une fois terminé,
**Relancer** redémarre le programme dans sa nouvelle version, réglages
conservés. Les dossiers `templates/` et `region-packs/` de la release sont
fusionnés avec les tiens **sans jamais rien écraser** : un fichier que tu
n'as pas encore est ajouté, un fichier identique est laissé tel quel, et
si ta version diffère de celle de la release (parce que tu l'as modifiée,
ou parce qu'elle a été corrigée), la version de la release est déposée à
côté sous le nom `<fichier>.new` — à toi de comparer et de garder celle
qui te convient. Le Journal liste ce qui a été ajouté ou déposé. Rien ne
se fait sans ton clic ; **Voir la release** et **Ignorer** restent
proposés. Si le programme est installé dans un dossier protégé en
écriture, la mise à jour échoue proprement avec un message : télécharge
alors l'archive à la main.

## Les onglets de l'interface

- **Device** — décrit ci-dessus : tous les attributs, comparaison à un
  template, et (si le device en a) les sections **ACL** et **Régions**
  en dessous du tableau principal. Le template comparé est le même
  objet que celui géré dans l'onglet **Template** (voir plus bas) — pas
  une copie séparée : l'éditer ici ou là revient au même. La colonne
  **Device (lu)** est une lecture directe du matériel, non éditable ;
  **Template (voulu)** est la seule colonne éditable (modification live, y
  compris pour ajouter un champ absent du template) ; chaque champ a
  aussi sa case **Masquer (#)** pour désactiver/réactiver son
  application sans éditer le fichier à la main. Les colonnes du tableau
  se redimensionnent en faisant glisser leur bordure (largeur mémorisée
  d'un lancement à l'autre, comme dans l'onglet Template). La barre
  d'outils regroupe les actions de l'onglet : **📄 Lire**,
  **🔄 Comparer au template**, **⬆ Écrire les écarts**,
  **🕒 Mettre à l'heure** (règle l'horloge du device sur celle du PC, en
  direct comme via LoRa — le firmware ne recule jamais une horloge),
  **📡 Envoyer un Advert** (pour un répéteur, room-server ou capteur : le
  device s'annonce sur le réseau MeshCore, advert inondé comme la commande
  `advert`, en direct comme via LoRa ; grisé pour un companion) et
  **🔌 Redémarrer** (utile après un changement de paramètres radio, qui
  ne sont pris en compte qu'au redémarrage). Le menu **💾 Sauvegarde**
  propose :
  - **Sauvegarder le device…** : enregistre dans un fichier JSON tous les
    attributs lus (après une lecture complète) ;
  - **Restaurer / cloner depuis une sauvegarde…** : charge le fichier, le
    compare aussitôt au device connecté et encadre la restauration —
    **⬆ Écrire les écarts** applique. L'**identité** (clé privée) n'est
    restaurée que si la case **« Restaurer aussi l'identité »** est
    cochée (décochée par défaut, impossible via LoRa) : c'est ce qui
    distingue un simple report de réglages d'un vrai clone, pour
    remplacer un device par un autre. Ne jamais laisser allumés deux
    devices avec la même identité.

  Section repliable **Infos du device** → **Lire les infos** : firmware,
  carte, batterie, stockage, uptime, bruit/RSSI/SNR, paquets reçus/envoyés
  (lecture seule ; via LoRa aussi). Une infobulle sur chaque cellule
  **Template (voulu)** montre comment la valeur est lue (texte, nombre…)
  et ce qui sera réellement envoyé — `12.50` devient le nombre `12.5` :
  des guillemets (`"12.50"`) gardent un texte.

  **Ordre des lignes** : un template chargé s'affiche exactement dans
  l'ordre où ses champs sont écrits dans le fichier JSON — commentaires
  (`#_comment...`) compris, à leur vraie place. Deux boutons **^ / v**
  sur chaque ligne permettent de réordonner directement depuis l'IHM
  (visible aussi dans l'onglet Template, même objet). Sans template
  chargé, l'ordre par défaut reste : identité (nom, coordonnées, mots de
  passe) puis réglages radio/réseau puis le reste.

  **ACL** : même principe que le tableau des champs — rôle lu (**Device
  (lu)**, non éditable) et rôle voulu (**Template (voulu)**, menu
  déroulant guest/read-only/read-write/admin), case **Masquer (#)**,
  bouton **Appliquer** par ligne, plus une ligne **Nouvelle entrée ACL**
  pour ajouter une clé publique pas encore connue. Une entrée ACL non
  désactivée est aussi appliquée par **Écrire les écarts**,
  comme n'importe quel autre champ.

  En mode **Distante (via LoRa)**, la liste complète (clé publique
  intégrale) reste indisponible — le firmware l'exige en connexion série
  directe (`get acl`). Une seconde grille apparaît à la place : la liste
  des clients autorisés récupérée via une requête binaire dédiée (celle
  qu'utilise l'app Android officielle), avec un préfixe de clé (12
  caractères, pas la clé complète) par ligne et un bouton **Révoquer**
  par ligne — suffisant pour retirer une entrée, pas pour en accorder ou
  modifier une (ça exige la clé complète, via **Nouvelle entrée ACL**
  ci-dessus). Le companion connecté lui-même y est repéré et protégé
  (« ⚠ ce companion (local) », bouton désactivé) — le révoquer couperait
  ses propres droits admin sur la cible.

  **Régions** : deux arbres indentés côte à côte, **Device (lu)** et
  **Template (voulu)** — même présentation qu'un `region list` en
  CLI, avec home/default marqués (`^home`/`•default`) et une couleur par
  région (vert = déjà identique, rouge = diffère, orange = désactivée
  dans le template). Un "Supprimer" sur chaque région du template la
  retire **avec tous ses enfants**, et **Vider le template** repart de
  zéro d'un coup — rien de tout ça n'écrit sur le device, c'est
  **Écrire les écarts** qui le fait, en une fois pour tout
  (régions absentes du template toujours supprimées du device, pour que
  celui-ci corresponde exactement au fichier). Un **assistant région**
  repliable propose de chercher une région/un secteur (nom ou code) et
  d'insérer d'un clic toute sa hiérarchie — pratique pour ne jamais fauter
  un code de région à la main. Les données viennent de fichiers JSON
  ("packs de régions") activables/désactivables directement dans l'IHM —
  voir la section dédiée plus bas pour le format et comment ajouter un
  pays.

  Juste en dessous, le bouton **🗺 Choisir les régions sur la carte…**
  (aussi **🗺 Régions…** à côté de la Position du répéteur) ouvre une
  fenêtre dédiée (France métropole et DOM, Émirats arabes unis) : la carte à gauche, trois
  étapes à droite — **1. Où est le répéteur ?** (position du template,
  sinon lue sur le device, lien de carte collé, ou clic sur la carte —
  **Placer** / clic droit), **2. Quelle portée ?** (curseur + 10/20/30/
  50/100 km, mémorisé), **3. Quels départements relayer ?** (cases,
  distances, aperçu `eu › fr › région › département` avec les nouvelles
  régions en vert). Une position sur une frontière coche tous les
  départements qui s'y rejoignent ; les enclaves (Enclave des Papes…)
  sont gérées. Une jauge **N / 32 régions** (la limite du firmware)
  reste visible avec la case **Définir … comme région home** et le
  bouton **Ajouter au template** ; l'ajout referme la fenêtre, met en
  évidence les nouvelles lignes et rappelle l'étape suivante (Device,
  Comparer puis Écrire les écarts). Légende sous la carte ; contours
  IGN Admin Express COG 2018 / INSEE, via france-geojson — Licence
  Ouverte (Etalab) ; Émirats : Natural Earth (domaine public). Si le
  pack de régions du pays n'est pas actif, la fenêtre le signale et
  propose de l'activer d'un clic.

  ![Fenêtre « Régions autour du répéteur »](docs/screenshots/09-carte-regions.png)

  Le champ radio est présenté sur deux lignes liées : **Preset radio**
  (nom d'un préréglage régional officiel — Brazil, EU/UK (Narrow),
  USA/Canada..., 23 au total) juste au-dessus de **Radio** (le détail
  technique fréquence/bande passante/SF/CR). Choisir un preset remplit
  la ligne Radio ; modifier un paramètre radio à la main met à jour le
  preset affiché (nom correspondant, ou « --- » si la combinaison ne
  correspond plus à aucun préréglage connu). La ligne **Radio**
  elle-même n'accepte plus une valeur libre : bande passante, facteur
  d'étalement (SF) et taux de codage (CR) se choisissent dans une liste
  ne proposant que les valeurs réellement supportées par la puce radio,
  et la fréquence reste un champ numérique borné à la plage acceptée par
  le firmware — impossible d'entrer une combinaison incohérente.

  De la même façon, une ligne **Coller position** juste au-dessus de
  `lat` accepte de coller un couple `latitude, longitude` ou un lien
  OpenStreetMap/Google Maps copié depuis un navigateur — l'outil en
  extrait les deux coordonnées sans ambiguïté sur laquelle est laquelle ;
  un bouton **Carte** sur la ligne `lat` ouvre aussi OpenStreetMap dans
  le navigateur par défaut, centré sur les coordonnées actuelles, pour
  repérer visuellement un point avant de copier son lien.

  Le tableau se déplace aussi horizontalement (pas seulement
  verticalement) si la fenêtre est trop étroite pour afficher toutes les
  colonnes.
- **Contacts** — l'annuaire du companion connecté (adverts/DMs qu'il a
  entendus) — utile pour retrouver la clé publique complète d'un device
  distant à piloter via LoRa (voir plus bas). Une barre de filtres
  permet de chercher par **début de nom**, trier par nom (▲/▼), n'afficher
  **que le répertoire privé** ou juste faire remonter les **privés en
  premier** sans masquer le reste. Une case **Privé** par ligne copie ou
  retire le contact du répertoire privé (voir l'onglet **Privé**
  ci-dessous) et reflète son appartenance actuelle.

  ![Onglet Contacts](docs/screenshots/03-contacts.png)

- **Template** — crée ou modifie le template actif **sans être connecté
  à un device** — c'est le même objet que celui comparé/appliqué dans
  l'onglet Device (voir ci-dessus), pas une copie séparée. Une barre
  d'outils à icônes en haut regroupe **➕ Nouveau** (présente d'emblée
  tous les champs connus, désactivés `#` avec une valeur neutre, pour un
  formulaire à remplir plutôt qu'une page blanche où il faudrait deviner
  les noms de champs), **📋 Nouveau depuis le device** (copie la lecture
  du device connecté comme base réutilisable — par ex. pour un
  déploiement en lot — **sans** clé privée/publique ni position ; après
  une lecture complète), **📁 Charger**, **💾 Enregistrer** et
  **Enregistrer sous...**.

  ![Onglet Template](docs/screenshots/05-template.png)

  Les quatre champs édités le plus souvent — **Nom**, **Password
  admin** (masqué), **Contact / owner.info** et **Position** (un seul
  champ `lat, lon`, qui accepte aussi de coller un lien
  OpenStreetMap/Google Maps, plus un bouton **Carte**) — sont toujours
  visibles en haut, sous « Identité du répéteur ». Tout le reste est
  regroupé dans des sections repliables, chacune titrée avec un compte à
  jour : **Radio & réseau** (les champs tunés le plus souvent — preset
  radio, TX, intervalles d'annonce...), **Avancé** (tout le reste,
  commentaires `#_comment*` compris, avec une ligne **Nouveau champ**
  pour ajouter un champ non prévu), **ACL** (rôle par clé publique) et
  **Régions** (arbre parent/enfant, home/default). Chaque champ se
  coche/décoche (`#`), se modifie ou se supprime ligne par ligne ;
  l'ordre suit celui du fichier chargé, réordonnable avec **^ / v**.
  Comme dans l'onglet Device, le champ radio est présenté sur deux
  lignes liées, **Preset radio** (23 préréglages régionaux officiels) et
  **Radio** (détail technique), synchronisées dans les deux sens.

  La section **ACL** a sa propre ligne **Nouvelle entrée ACL**. La
  section **Régions** permet de créer/modifier la hiérarchie (parent,
  flood autorisé, home/default), avec **Supprimer** par ligne et
  **Vider les régions** pour repartir de zéro — « Nouveau » y propose
  d'emblée un exemple EU → Europe → FR, désactivé ; un template qui n'a
  pas encore de section régions propose juste un bouton **+ Ajouter une
  section régions** plutôt que d'en créer une vide silencieusement (une
  section régions vide, une fois appliquée depuis l'onglet Device,
  effacerait **toutes** les régions du device — la distinction "pas de
  section" vs. "section vide" est donc délibérément visible). Le même
  **assistant région** que dans Device (chercher une région, insérer sa
  hiérarchie en un clic) y est aussi disponible — et partage le même
  template : une insertion faite depuis l'un des deux onglets apparaît
  immédiatement dans l'autre.
- **Commandes** — colle un bloc de commandes CLI brutes (une par ligne,
  ex. une recette de configuration meshcore.fr) et les exécute d'un
  coup, dans l'ordre avec **▶ Exécuter**. Les lignes vides et celles
  commençant par `#` sont ignorées. Une ligne qui échoue (ex.
  `reboot`/`clock sync`, qui échouent normalement en connexion directe —
  voir plus haut le bouton dédié **🔌 Redémarrer** de l'onglet Device
  pour un redémarrage rapporté correctement comme réussi) n'interrompt
  pas les suivantes — le résultat de chaque ligne et le résumé final
  s'affichent dans le Journal.

  ![Onglet Commandes](docs/screenshots/06-commandes.png)

  Le bouton **📋 Copier depuis les écarts Device** reprend les champs
  qui diffèrent (calculés dans l'onglet Device via « Comparer au
  template ») et les traduit directement en commandes CLI (`set ...`,
  `setperm ...`, `password ...`) ajoutées au bloc — pratique pour
  obtenir un script rejouable à partir d'une comparaison déjà faite,
  à relire avant d'exécuter. Le même **assistant région** que
  Device/Template y est disponible : chercher une région insère
  directement la séquence `region put`/`allowf`/`save` correspondante
  dans le bloc de commandes. Un **assistant ACL** repliable (clé
  publique + rôle) insère de la même façon une ligne `setperm ...`
  prête à relire — pratique en particulier pour préparer une commande
  à envoyer via un relais LoRa, où la lecture de confirmation (`acl
  list`) n'est jamais possible (voir plus haut).
- **Flash** — met à jour le firmware en trois étapes : ① la carte
  (**le device connecté** par défaut, ou **une autre carte** trouvée par
  **Chercher les cartes** — ports USB et Bluetooth, les cartes nRF52 en
  attente de firmware sont reconnues et signalées), ② le fichier
  (`.zip` DFU publié par MeshCore pour les nRF52 : RAK4631, Heltec T114,
  XIAO, T1000-E… ; `.bin` déjà mergé pour les ESP32 : Heltec V2/V3/V4…),
  ③ un récapitulatif (méthode, durée, ce qui est conservé) puis
  **Mettre à jour**. Le passage en mode mise à jour est fait par le
  programme, jamais par toi : voir « Flash par Bluetooth » plus bas.
  Ensuite, le device est reconnecté et le résultat vérifié (version,
  identité). Un `.zip` de bootloader OTAFIX est aussi accepté, derrière
  une case de confirmation (voir « Mise à jour du bootloader » plus bas).
- **Déploiement en lot** (séparé des autres onglets par une ligne dans
  la barre latérale) — provisionne une série de devices échangés
  physiquement l'un après l'autre sur le même port, chacun recevant le
  template actif (onglet Template) avec juste son nom/sa position
  propres.

  ![Onglet Déploiement en lot](docs/screenshots/07-batch-deploy.png)

  Une file se construit soit en générant une série par motif
  (**Générer la série**, `RPT-{n}` + un nombre), soit en important un
  CSV en un clic (**⬆ Importer CSV**, `nom,lat,lon`, position
  optionnelle) — la dernière action utilisée remplace la file en cours.
  Le collage direct de texte CSV (sans fichier) reste possible, replié
  dans **Coller un CSV**. Une fois la file construite, l'écran se divise
  en deux colonnes : la file à gauche (cliquer sur un nom l'active), le
  site actif à droite dans son propre cadre — **Nom** directement
  éditable, **Coller position** (même mécanisme que Device/Template,
  accepte un couple de coordonnées ou un lien de carte) et le bouton
  **⚡ Provisionner ce répéteur**, qui applique le template avec ce
  nom/cette position, vérifie par une relecture complète du device
  (enregistrée dans `<nom>-dump.json`), puis avance automatiquement au
  site suivant. **💾 Enregistrer la série (CSV)**, sous la file,
  sauvegarde la liste actuelle (noms + positions connues) dans un
  fichier réimportable plus tard — pratique pour réutiliser une série
  générée sans avoir à la régénérer. L'outil ne peut pas vérifier que le
  device réellement branché correspond à la ligne active — c'est un
  geste manuel — mais la ligne "Device détecté" affiche ce que la barre
  de connexion sait déjà, pour repérer une connexion résiduelle avant de
  cliquer.

  La rubrique repliable **Contacts admin** (au-dessus de la file)
  applique automatiquement le rôle admin à une liste de contacts choisis
  sur **chaque** site provisionné, juste après le template — pratique
  pour qu'une flotte entière de répéteurs reconnaisse d'emblée les mêmes
  administrateurs. La liste se gère ici (**Ajouter**/**Retirer**) ou
  directement depuis l'onglet **Privé** (case **Admin (lot)**) — les
  deux vues partagent le même état.

- **Privé** (dernier onglet, séparé des autres par une ligne) — un
  carnet d'adresses personnel (nom + clé publique), entièrement local à
  l'outil : jamais lu depuis ni écrit sur un device, contrairement à
  l'onglet Contacts.

  ![Onglet Privé](docs/screenshots/08-prive.png)

  **📁 Importer**/**💾 Exporter** vers un fichier JSON
  dédié (l'import fusionne, sans jamais dupliquer ni écraser une entrée
  déjà présente). Chaque contact a un sélecteur de rôle et un bouton
  **Appliquer ACL** — écrit directement sur le device connecté, en
  connexion directe comme en relais LoRa, avec le même mécanisme que la
  section ACL de l'onglet Device. La case **Admin (lot)** marque un
  contact pour "Déploiement en lot" (voir ci-dessus) ; ce marquage est
  sauvegardé avec l'export, contrairement au rôle choisi pour
  **Appliquer ACL** qui reste ponctuel.

  Depuis l'onglet **Contacts**, une case à cocher **Privé** par ligne
  copie ou retire l'entrée du répertoire, et reflète l'appartenance
  actuelle. Cet onglet propose aussi un filtre par début de nom, un tri
  ascendant/descendant (les contacts d'un même **type** — répéteur/room-
  server/sensor/chat/... — sont toujours regroupés en plus de ce tri), une
  case **Seulement le répertoire privé** (masque le reste) et une case
  **Privés en premier** (les fait remonter sans rien masquer).

  Le répertoire privé contient aussi une section **Canaux** (nom + secret
  128 bits), avec le même export/import — un seul fichier pour contacts
  *et* canaux, pratique pour transférer une liste de canaux sur un
  companion fraîchement flashé. Un bouton **Appliquer** par canal écrit
  directement sur un emplacement choisi du companion connecté (protocole
  binaire dédié, local uniquement — pas de relais LoRa pour un canal).
  Depuis l'onglet **Device**, un bouton **+ Privé** sur une ligne
  `channel.<idx>` déjà lue copie ce canal dans le répertoire sans
  ressaisie manuelle.

## Packs de régions : ajouter d'autres pays à l'assistant

L'assistant région (Commandes/Template/Device) ne connaît aucun pays
par défaut au niveau du code — il lit un ou plusieurs fichiers JSON
« packs de régions », activables/désactivables dans le panneau lui-même
(case à cocher par fichier, **+ Ajouter un fichier...**, **Recharger**
après une modification manuelle). Quarante-quatre packs sont fournis dans
`region-packs/` :

| Fichier | Contenu |
|---|---|
| `france.json` | 13 régions + 101 départements (actif par défaut) |
| `belgique.json` | 3 régions + 10 provinces |
| `allemagne.json` | 16 Länder |
| `italie.json` | 20 régions |
| `espagne.json` | 17 communautés autonomes + 2 villes autonomes |
| `suisse.json` | 26 cantons |
| `royaume-uni.json` | 4 nations + 217 comtés/autorités unitaires/districts (ISO 3166-2:GB complet) |
| `irlande.json` | 4 provinces + 26 comtés (République d'Irlande) |
| `pays-bas.json` | 12 provinces (hors territoires caribéens) |
| `luxembourg.json` | 12 cantons |
| `portugal.json` | 18 districts + 2 régions autonomes |
| `autriche.json` | 9 Länder |
| `suede.json` | 21 comtés (län) |
| `norvege.json` | 13 comtés (dont Svalbard, Jan Mayen) |
| `danemark.json` | 5 régions |
| `finlande.json` | 19 régions |
| `islande.json` | 8 régions |
| `united-arab-emirates.json` | 7 émirats (libellés en anglais, relus par un résident de Dubaï) — racine `ae` indépendante, pas rattachée à `eu` (hors Europe) |
| `pologne.json` | 16 voïvodies |
| `tchequie.json` | 13 régions + Prague |
| `slovaquie.json` | 8 régions |
| `hongrie.json` | 19 comitats + 23 villes à statut de comitat + Budapest |
| `roumanie.json` | 41 départements + Bucarest |
| `bulgarie.json` | 28 provinces |
| `grece.json` | 13 régions + Mont Athos |
| `croatie.json` | 20 comitats + Zagreb |
| `serbie.json` | 2 provinces autonomes + Belgrade + 29 districts |
| `lituanie.json` | 10 comtés |
| `lettonie.json` | 43 municipalités/villes d'État (seul niveau ISO officiel) |
| `estonie.json` | 15 comtés |
| `monaco.json` | 17 quartiers |
| `andorre.json` | 7 paroisses |
| `liechtenstein.json` | 11 communes |
| `saint-marin.json` | 9 communes (castelli) |
| `malte.json` | 68 localités (seul niveau ISO officiel) |
| `chypre.json` | 6 districts |
| `slovenie.json` | 212 communes (seul niveau ISO officiel) |
| `bosnie-herzegovine.json` | 3 entités + 10 cantons (sous la Fédération uniquement) |
| `montenegro.json` | 25 municipalités |
| `albanie.json` | 12 comtés |
| `moldavie.json` | 37 districts/villes/unités (dont Gagaouzie, Transnistrie) |
| `ukraine.json` | 27 oblasts/villes/Crimée (ISO 3166-2:UA complet) |
| `bielorussie.json` | 6 oblasts + Minsk (ville) |
| `macedoine-du-nord.json` | 80 municipalités (seul niveau ISO officiel) |

Codes et libellés issus des pages [ISO 3166-2](https://en.wikipedia.org/wiki/ISO_3166-2) de Wikipédia
pour chaque pays (vérifiés avant génération, pas retapés de mémoire) — les
libellés autres que le pays lui-même sont en anglais/nom natif plutôt que
traduits en français, pour éviter une erreur de traduction ; libre à vous
de les adapter dans le fichier, aucune recompilation nécessaire.

Format d'un pack :

```json
{
  "display_name": "Belgique",
  "entries": [
    { "code": "eu", "label": "Europe", "parent": null },
    { "code": "be", "label": "Belgique", "parent": "eu" },
    { "code": "be-bru", "label": "Bruxelles-Capitale", "parent": "be" },
    { "code": "be-vlg", "label": "Flandre", "parent": "be" },
    { "code": "be-wal", "label": "Wallonie", "parent": "be" }
  ]
}
```

`parent` référence le `code` d'une autre entrée du même pack (ou `null`
pour une racine) — aucune structure imposée : chaque pays définit sa
propre profondeur (un petit pays peut n'avoir qu'un ou deux niveaux, la
France en a quatre). Un `eu` (Europe) partagé en racine, comme ci-dessus,
n'est qu'une convention — les six packs fournis s'en servent tous, ce qui
permet à leurs régions de cohabiter sous le même nœud "Europe" quand
plusieurs sont actifs en même temps, mais rien ne l'impose. Chaque entrée,
pas seulement les « feuilles », est cherchable et insérable dans
l'assistant. Créer un fichier `.json` sur ce modèle, puis **+ Ajouter un
fichier...** dans n'importe lequel des trois panneaux suffit à l'activer
partout.

## Companion : configurer localement, ou piloter une cible distante via LoRa

Un companion (le device branché en local) peut être configuré
directement — nom, coordonnées, radio, TX power, variables custom — c'est
le mode **Local (ce companion)**, actif par défaut. À chaque connexion
(USB ou Bluetooth), son horloge interne est aussi comparée à celle de
cet ordinateur et remise à l'heure si elle est en retard (jamais en
arrière) — visible dans le Journal (« horloge companion resynchronisée,
était en retard de... ») : une horloge jamais réglée fait sinon échouer
silencieusement toute commande relayée vers une cible (le firmware
rejette un timestamp qui semble « dans le passé » sans répondre du tout).

Si ce companion est physiquement à portée d'un **autre** device MeshCore
sur le mesh LoRa (un répéteur, room-server ou sensor), il peut aussi
servir de relais pour le configurer à distance — mode **Distante (via
LoRa)** :

![Sélecteur de cible, mode Distante déplié](docs/screenshots/04-cible-distante.png)

1. Choisir un contact dans la liste déroulante (déjà connus du companion
   — rafraîchie automatiquement à la connexion, ou via le bouton ↻ ;
   les contacts déjà présents dans le répertoire privé remontent en
   tête de liste), ou taper une clé publique manuellement.
2. Entrer le mot de passe admin du device cible.
3. **Se connecter à la cible** — cette étape est **lente** (un vrai
   aller-retour radio LoRa, potentiellement plusieurs dizaines de
   secondes) : un texte explicite l'indique pendant l'attente plutôt
   qu'un simple spinner silencieux.

Une fois la cible active, les onglets **Device** et **Commandes**
agissent sur elle plutôt que sur le companion local — un bandeau orange
« CIBLE ACTIVE: ... » reste affiché en permanence dans la barre du haut,
quel que soit l'onglet ouvert, pour ne jamais perdre de vue quel device
reçoit réellement les prochaines modifications. **Template** reste
indépendant de la cible (édition de fichier, sans I/O device — voir plus
haut).

**Cible inconnue du companion** : si la clé saisie n'est pas dans ses
contacts, un menu **Ajouter comme : Répéteur / Room server / Capteur**
apparaît et la cible est ajoutée à ses contacts à la connexion (le type
compte : un room server ne se connecte pas comme un répéteur). En ligne
de commande : `--room`/`--sens`, répéteur par défaut.

**Connexion rapide** : une fois la cible active, seul son nom est lu —
les autres lignes affichent « ?? » jusqu'à **📄 Lire** (tout) ou
**🔄 Comparer au template** (ses champs seulement) : pratique pour juste
renommer un répéteur distant. **⛔ Se déconnecter de la cible** revient au
companion local (qui reste connecté), lui aussi en lecture rapide.

L'onglet **Contacts** permet aussi de **Supprimer** un contact du
companion (second clic de confirmation) ; il reste dans le répertoire
privé s'il y était.

## macOS — particularités

- **Gatekeeper** et **`xattr`** : voir la section Installation plus haut.
- **Bluetooth** : la toute première fois qu'un binaire non signé touche
  au Bluetooth sur macOS, le système bloque l'accès (crash immédiat,
  avant même qu'un message d'erreur clair n'ait le temps de s'afficher)
  tant que l'autorisation n'a pas été accordée — **pas au binaire
  lui-même**, mais à l'application qui l'a lancé (Terminal.app, iTerm,
  ou votre gestionnaire de fichiers si vous double-cliquez dessus).
  Si le mode Bluetooth reste inutilisable :
  **Réglages Système → Confidentialité et sécurité → Bluetooth**, et
  autorisez l'application depuis laquelle vous lancez `meshcore-cfg`
  (Terminal, iTerm2, Finder...). Un redémarrage de cette application
  après l'autorisation est parfois nécessaire.
- **Binaire universel** : un seul fichier fonctionne nativement sur Mac
  Intel et Apple Silicon, rien à choisir à l'installation.

## Usage avancé (ligne de commande)

Tout ce que fait l'interface graphique est aussi disponible en CLI, avec
en plus les scénarios scriptables (`region`, `acl`, `neighbors`, `raw`,
et le relais companion-vers-cible en ligne de commande) :

```bash
meshcore-cfg --port /dev/ttyUSB0 --version
```

### Deux familles de devices

- **Répéteur / room-server / sensor** — le CLI texte natif du firmware
  (`get`/`set <var>`), en USB direct ou relayé via un companion sur le
  mesh LoRa pour un device distant injoignable physiquement.
- **Companion** — le device branché en local sur `--port`, configuré
  directement (nom, coordonnées, radio, TX power, variables custom)
  plutôt que seulement utilisé comme relais vers une cible distante.
  Flag `--comp`, protocole binaire différent (jamais de CLI texte),
  toujours local (jamais de `--target`/`--password`).

Vérification optionnelle du type ciblé avant toute commande —
`--rep`/`--room`/`--sens`/`--comp` — utile pour éviter d'appliquer par
erreur un template au mauvais device :

```bash
meshcore-cfg --port /dev/ttyUSB0 --sens get name   # refuse si ce n'est pas un sensor
meshcore-cfg --port /dev/ttyUSB0 --comp dump       # configure le companion lui-même
```

Un fichier de template/dump peut aussi se taguer lui-même
(`"device_type": "sensor"`, ou `"repeater"`/`"room_server"`/`"companion"`)
— `dump` le fait automatiquement. Sans flag explicite, un tag présent
déclenche quand même une vérification live (filet de sécurité) ; avec un
flag, le tag doit correspondre ou l'application est refusée avant tout
envoi.

### Usage rapide

Une fois le port identifié, le premier réflexe utile : vérifier l'état
d'un répéteur par rapport au template fourni, **sans rien modifier** —
`--dry-run` calcule et affiche l'écart mais n'envoie jamais rien au
device :

```bash
meshcore-cfg --port /dev/ttyUSB0 apply-template templates/template-fr.json --dry-run
```

Sortie vide (`0 field(s) changed`) = conforme au template. Toute ligne
`Would change ...` montre exactement ce qui diffère, à valider avant
d'appliquer pour de vrai (même commande, sans `--dry-run`).

Le fichier template est cherché tel quel d'abord, puis avec le préfixe
`templates/` ajouté ou retiré selon le cas — `apply-template
template-fr.json` fonctionne donc que le fichier soit directement à côté
du binaire ou dans un sous-dossier `templates/`, quelle que soit la façon
dont vous avez tapé le chemin.

Chaque `reading <champ>...` affiche la valeur lue juste derrière, sur la
même ligne — pratique pour suivre ce qui se passe en direct, et pour
garder une trace : `2>&1 | Tee-Object -FilePath log.txt -Append` sous
PowerShell (ou `2>&1 | tee -a log.txt` sous Linux/macOS) capture tout ce
qui s'affiche dans un fichier, en accumulant l'historique entre plusieurs
exécutions.

Autres commandes utiles :

```bash
# Lire un champ
meshcore-cfg --port /dev/ttyUSB0 get name

# Écrire un champ
meshcore-cfg --port /dev/ttyUSB0 set tx 20

# Sauvegarder toute la config d'un device (vars + ACL + régions, un seul fichier)
meshcore-cfg --port /dev/ttyUSB0 dump mon-repeteur

# La restaurer (ou la reproduire sur un autre device)
meshcore-cfg --port /dev/ttyUSB0 clone mon-repeteur --dry-run
meshcore-cfg --port /dev/ttyUSB0 clone mon-repeteur

# Gestion des régions (arbre de scoping du flood, pas la fréquence radio)
meshcore-cfg --port /dev/ttyUSB0 region list

# Exécuter un bloc de commandes (ex. une recette meshcore.fr collée dans un fichier)
meshcore-cfg --port /dev/ttyUSB0 batch recette.txt
# ou directement depuis l'entrée standard :
cat recette.txt | meshcore-cfg --port /dev/ttyUSB0 batch

# Gestion de l'ACL (qui peut administrer/lire ce répéteur)
meshcore-cfg --port /dev/ttyUSB0 acl list                                  # lecture : série directe uniquement
meshcore-cfg --port /dev/ttyUSB0 acl set-perm <clé-publique-hex-64> admin  # écriture : fonctionne aussi via relais companion

# Voisins radio directs (ce que le device a réellement entendu en LoRa, pas un carnet de contacts)
meshcore-cfg --port /dev/ttyUSB0 neighbors
# 4C371AF9   39m ago    SNR 12.5 dB

# Annuaire du companion LOCAL — clé publique complète de chaque contact
# (neighbors ne renvoie que 4 octets, insuffisant pour --target)
meshcore-cfg --port /dev/ttyUSB0 --comp contacts
# repeater 4c371af941e6ed679ac35c4adda0540b0c5c0c9e21df50a9cc91d4cec3f0fadd FR48 RPT

# Configurer un device distant via un companion radio sur le mesh LoRa
# (ajouté aux contacts du companion s'il ne le connaît pas encore ;
# --room/--sens pour un room server/capteur)
meshcore-cfg --port /dev/ttyUSB0 --transport companion \
  --target <clé-publique-hex-64-du-device-cible> --password <mot-de-passe> get name

# Infos du device (firmware, carte, batterie, stats) et mise à l'heure
meshcore-cfg --port /dev/ttyUSB0 info
meshcore-cfg --port /dev/ttyUSB0 sync-time

# Annonce du répéteur sur le réseau MeshCore (advert inondé ; --zerohop : voisins directs seulement)
meshcore-cfg --port /dev/ttyUSB0 advert

# Réglages par commande, utilisables comme champs de template
meshcore-cfg --port /dev/ttyUSB0 get powersaving       # aussi : gps, gps.advert, sensor.<clé>
meshcore-cfg --port /dev/ttyUSB0 --comp set ble.pin 123456   # PIN Bluetooth du companion (0 = automatique)
```

`--help` sur n'importe quelle commande (ou sous-commande) donne le détail
complet des options.

**Attention** : un fichier `*-dump.json` contient la **clé privée**
d'identité de votre device (`prv.key`) en clair — à conserver en lieu sûr,
ne jamais la partager ni la publier (dépôt Git, forum, etc.).

#### Référence complète des commandes CLI

| Commande | Portée | Description |
|---|---|---|
| `get <champ>` | tous | Lire une variable |
| `set <champ> <valeur>` | tous | Écrire une variable (JSON si possible, sinon brut) |
| `reboot` | tous | Redémarrer le device (jamais de réponse attendue) |
| `sync-time` | tous | Régler l'horloge du device sur celle de cet ordinateur |
| `advert [--zerohop]` | répéteur/room/capteur | Annonce sur le mesh (`--zerohop` : voisins directs seulement) |
| `start-ota` | répéteur/room/capteur | Passer en mode mise à jour OTA |
| `info` | tous | Infos device : firmware, carte, batterie, stats (lecture seule) |
| `dump [nom]` | tous | Lire toute la config connue (stdout, ou `<nom>-dump.json`) |
| `clone <nom> [--dry-run] [--prune]` | tous | Reproduire un `dump` (`--prune` : régions seulement) |
| `raw <commande>` | répéteur/room/capteur | Envoyer une commande CLI texte brute |
| `batch [fichier]` | répéteur/room/capteur | Exécuter un bloc de commandes brutes, une par ligne (fichier ou stdin) |
| `region list` | répéteur/room/capteur | Afficher l'arbre de régions complet |
| `region get <nom>` | répéteur/room/capteur | Détail d'une région (parent, flood) |
| `region put <nom> [parent]` | répéteur/room/capteur | Créer/déplacer une région |
| `region home` | répéteur/room/capteur | Afficher la région « home » |
| `region set-home <nom>` | répéteur/room/capteur | Définir la région « home » |
| `region default` | répéteur/room/capteur | Afficher la région par défaut |
| `region set-default <nom>` | répéteur/room/capteur | Définir la région par défaut |
| `region allow-flood <nom>` | répéteur/room/capteur | Autoriser le flood sur une région |
| `region deny-flood <nom>` | répéteur/room/capteur | Interdire le flood sur une région |
| `region remove <nom>` | répéteur/room/capteur | Supprimer une région (doit être sans enfants) |
| `region save` | répéteur/room/capteur | Persister l'arbre de régions en flash |
| `region dump` | répéteur/room/capteur | Exporter l'arbre de régions en JSON (template région) |
| `acl list` | répéteur/room/capteur | Lister les entrées ACL (série directe uniquement) |
| `acl set-perm <clé-pub> <rôle>` | répéteur/room/capteur | Accorder/changer/révoquer (`guest`/`read-only`/`read-write`/`admin`) |
| `neighbors` | répéteur/room/capteur | Voisins radio directement entendus en LoRa |
| `contacts [nom]` | companion | Annuaire du companion local (clés publiques complètes) |
| `remote-cli-permission <clé-pub> [--revoke]` | companion | Accorder/révoquer le « Remote CLI » (v1.18.0) à un contact |
| `remote-cli <cible> <commande>` | companion | Exécuter une commande CLI sur un contact companion distant autorisé |
| `dfu-scan` | — | Lister les cartes nRF52 en attente d'une mise à jour Bluetooth DFU |
| `flash <fichier> [--erase] [--bootloader] [--update-bootloader]` | — | Flasher un firmware ESP32 (`.bin`) ou nRF52 (`.zip`) |
| `apply-template <fichier(s)> [--dry-run] [--prune]` | tous | Appliquer un ou plusieurs templates JSON (vars et/ou régions) |

#### En cas de problème (`--debug`)

Le flag `--debug` (utile surtout avec `--transport companion`/`--comp`,
dont le protocole n'a pas d'identifiant de corrélation requête/réponse —
voir `--help`) trace chaque trame envoyée/reçue sur stderr, chaque ligne
horodatée en UTC avec les millisecondes (`2026-09-28T07:31:05.123Z …`).
Combiné à une redirection vers un fichier, ça donne une trace complète et
partageable en cas de souci :

```bash
meshcore-cfg --port /dev/ttyUSB0 --transport companion \
  --target <clé-publique-hex-64-du-device-cible> --password <mot-de-passe> \
  --debug get name > trace.log 2>&1
```

**Attention avant de partager ce fichier** : la trame de login
(`CMD_SEND_LOGIN`) contient votre `--password` en clair dans les octets
bruts — à retirer/masquer avant de publier ou d'envoyer une trace
`--debug` à qui que ce soit.

### Configurer un companion (`--comp`)

```bash
meshcore-cfg --port /dev/ttyUSB0 --comp get name
meshcore-cfg --port /dev/ttyUSB0 --comp set name "MonCompanion"
meshcore-cfg --port /dev/ttyUSB0 --comp set lat 44.85413
meshcore-cfg --port /dev/ttyUSB0 --comp set radio '{"freq":869.618,"bw":125,"sf":8,"cr":5}'
meshcore-cfg --port /dev/ttyUSB0 --comp set tx 20
meshcore-cfg --port /dev/ttyUSB0 --comp dump companion-backup
meshcore-cfg --port /dev/ttyUSB0 --comp clone companion-backup --dry-run
```

Champs connus : `name`, `lat`, `lon`, `radio` ({freq,bw,sf,cr}, mêmes
unités d'affichage que côté répéteur — MHz/kHz), `tx`, `multi.acks`,
`path.hash.mode` (nombre d'octets de hash de chemin par saut = valeur+1,
donc `1` pour 2 octets), `ble.pin` (code d'appairage Bluetooth, `0` =
automatique), `ble.name` (nom affiché en Bluetooth, indépendant du nom
mesh — valeur vide = retour au nom par défaut), `adc.multiplier`
(calibration de la lecture de tension batterie, `0` = valeur par défaut
de la carte, 0 à 10), `buzzer` (activer/désactiver le buzzer du device,
cartes qui en ont un), `tz.offset` (décalage horaire, entier ou
quart-d'heure selon le firmware), `wifi.enabled`/`wifi.ssid`/`wifi.pwd`/
`wifi.status` (réglages WiFi, `wifi.status` en lecture seule),
`custom.<clé>`. Jamais de `--target`/`--password` avec `--comp` (toujours
local, jamais de relais). `region`/`acl`/`neighbors`/`raw` ne
s'appliquent pas à un companion (protocole binaire, pas de CLI texte) —
refusés avec un message explicite.

### Flasher un firmware (ESP32 et nRF52)

```bash
# Nécessite un binaire déjà mergé (bootloader + table de partitions + app),
# le même artefact que PlatformIO produit via :
#   pio run -e <env> -t mergebin   # -> .pio/build/<env>/firmware-merged.bin
meshcore-cfg --port /dev/ttyUSB0 flash firmware-merged.bin

# --erase : efface la puce ENTIÈREMENT avant d'écrire, pas seulement les
# octets couverts par l'image. Un flash normal laisse intact tout ce qui
# est en dehors de bootloader+partitions+app — donc préserve l'identité
# existante du device (clé publique/privée). --erase force le firmware à
# regénérer une nouvelle identité au premier démarrage : pour un device
# vraiment neuf, ou pour faire tourner volontairement une identité —
# jamais en routine sur un device dont l'identité/les réglages comptent.
meshcore-cfg --port /dev/ttyUSB0 flash --erase firmware-merged.bin
```

Fonctionne sur les boards ESP32/ESP32-S3 (Heltec V2/V3/V4 et similaires)
— détection de puce automatique, aucune option à préciser.

**Cartes nRF52** (RAK4631/WisBlock, Heltec T114, etc.) : même commande,
avec le `.zip` DFU que MeshCore publie pour ta carte (page des releases
MeshCore, fichier `<carte>_<rôle>-vX.Y.Z-….zip`) — le programme le
reconnaît à son extension. La carte est basculée toute seule en mode
bootloader (« touch » à 1200 bauds) et son port, qui change souvent à ce
moment-là (nouveau `COMx` sous Windows), est retrouvé automatiquement.
Seule la zone application est réécrite (pas de `--erase` sur nRF52).

```bash
meshcore-cfg --port COM12 flash RAK_4631_repeater-v1.17.1-d929643.zip
# Si la bascule automatique échoue : double appui sur reset, puis le port
# du bootloader et --bootloader
meshcore-cfg --port COM13 flash --bootloader RAK_4631_repeater-v1.17.1-d929643.zip
```

**Mise à jour du bootloader (OTAFIX)** — le flasher officiel
(flasher.meshcore.io) conseille de passer les cartes nRF52 sur les
bootloaders « OTAFIX » : un `.zip` **SoftDevice + bootloader** par
carte (`xiao_nrf52840_ble_bootloader-0.9.2-OTAFIX2.2.zip`,
`wiscore_rak4631_board_bootloader-…`, etc., téléchargeables depuis le
flasher). Même commande, mais **refusée sans `--update-bootloader`** (dans
l'IHM : case « Je confirme la mise à jour du bootloader », décochée par
défaut) :

- prends le fichier fait pour **ta carte exacte** — le programme compare
  l'identité USB du bootloader contenu dans le paquet à celle de la
  carte et refuse un paquet d'un autre fabricant (XIAO ↔ RAK4631 par
  exemple) ; XIAO et XIAO Sense ne diffèrent que par cette identité, les
  deux fichiers conviennent ;
- **ne débranche pas la carte** pendant l'opération ;
- le firmware MeshCore est **effacé** : reflashe-le juste après, carte en
  mode bootloader (`--bootloader`). Si elle ne réapparaît pas sur un
  port (LED rouge qui clignote vite), un **double appui sur reset** la
  fait revenir (clignotement lent = prête).

**SenseCAP T1000-E** : la bascule automatique ne fonctionne pas sur ce
modèle (il redémarre sur son firmware). Entrée manuelle : **garder le
bouton enfoncé** pendant qu'on débranche/rebranche rapidement le câble
deux fois — un nouveau port apparaît (identifiant USB `2886:0057`),
reconnu tout seul dans « Une autre carte » → « Chercher les cartes ».
En companion Bluetooth, le plus simple est de le flasher depuis sa
connexion Bluetooth (voir « Flash par Bluetooth »).

```bash
meshcore-cfg --port COM13 flash --update-bootloader xiao_nrf52840_ble_bootloader-0.9.2-OTAFIX2.2.zip
# puis, carte en bootloader (port éventuellement différent) :
meshcore-cfg --port COM14 flash --bootloader Xiao_nrf52_repeater-v1.17.1-d929643.zip
```

**Flash par Bluetooth (nRF52, bootloader OTAFIX)** — Linux uniquement pour
l'instant : **désactivé sous Windows** (la pile Bluetooth de Windows se
mélange entre le companion appairé et son bootloader) — sous Windows,
flashe par le câble USB. Sans câble, depuis un
ordinateur équipé du Bluetooth, à portée de la carte (une dizaine de
mètres). Dans l'onglet Flash, avec **le device connecté**, le programme
choisit tout seul :
- **cible distante via LoRa** (companion connecté + cible LoRa) : il
  envoie lui-même `start ota` à la cible (connexion admin), récupère son
  adresse Bluetooth et la flashe depuis ce PC ; une carte ESP32 ouvre à
  la place sa page de mise à jour Wi-Fi (point d'accès `MeshCore-OTA`) ;
- **companion nRF52 connecté en Bluetooth** : il bascule directement le
  companion en mode mise à jour sur sa propre liaison (il doit être
  appairé avec le PC, comme pour s'y connecter) — plus de manipulation
  de bouton ni de câble, y compris pour le T1000-E ;
- **répéteur nRF52 branché en USB** : flash par le câble ; l'option
  **Avancé → Passer par Bluetooth** envoie `start ota` par le câble puis
  flashe sans fil.

Une carte déjà en attente (écran « BLE-OTA », par exemple juste après une
mise à jour OTAFIX) apparaît dans **Une autre carte → Chercher les
cartes**. Environ 3 minutes pour 430 Ko. En ligne de commande :

```bash
meshcore-cfg --port COM9 start-ota        # affiche l'adresse Bluetooth
meshcore-cfg dfu-scan                     # liste les cartes prêtes
meshcore-cfg --ble C6:1D:0D:9A:DB:9A flash Heltec_t114_repeater-v1.17.1-d929643.zip
```

`start-ota` marche aussi à distance (`--transport companion --target …
--password …`). `--ble` (avant `flash`) prend un nom ou une adresse ; une
application MeshCore est basculée toute seule dans son bootloader,
retrouvé par son adresse. Paquets d'application uniquement : un
bootloader se met à jour par câble USB. La clé d'identité et les
réglages de la carte sont conservés.

## Template `templates/template-fr.json`

Un exemple de template fourni avec ce repo — les champs de configuration
courants y sont listés, actifs ou documentés-désactivés (préfixe `#`
devant la clé : la valeur reste visible mais n'est pas appliquée).
Correspond champ par champ aux recommandations officielles de la
communauté MeshCore France, y compris `dutycycle` (respect du duty-cycle
LoRa européen) et la hiérarchie de régions `eu → europe → fr` avec
`home`/`default` sur `fr`. Générique à toute la France, pas à une ville en
particulier : `lat`/`lon` sont volontairement `#`-désactivés (valeurs
d'exemple) — à retirer le `#` et remplacer par vos propres coordonnées
avant d'appliquer. Volontairement sans mot de passe admin ni entrée ACL —
voir la section « Format des templates » ci-dessous si vous voulez les
ajouter vous-même.

Dupliquez-le et adaptez les valeurs actives à votre site avant de
l'appliquer (au minimum `lat`/`lon`) — regardez d'abord ce qui changerait
avec `--dry-run` (CLI) ou la comparaison de l'onglet Device (IHM).
Une fois appliqué (si le template touche aux régions), la recommandation
officielle demande aussi de synchroniser l'horloge et de redémarrer —
hors du périmètre de cet outil : `clock sync` ne fonctionne **pas** en
connexion série directe (elle refuse toujours avec `"ERR: clock cannot
go backwards"`, quel que soit l'état de l'horloge). Réglez l'horloge du
device par le mécanisme propre à votre installation (companion/app
MeshCore), puis redémarrez-le manuellement une fois le template appliqué.

Les changements de région ne survivent pas à un redémarrage sans un
`region save` explicite (contrairement aux autres champs, persistés
automatiquement à chaque écriture) — `apply-template`/`clone` (CLI) et le
bouton « Appliquer toutes les régions » (IHM) l'envoient automatiquement
dès qu'un changement de région a réellement été appliqué.

### Template companion `templates/template-companion-fr.json`

Équivalent pour un **companion** (série ou Bluetooth) — mêmes réglages
radio que `template-fr.json`, mais un jeu de champs complètement
différent : un companion n'a ni région, ni ACL, ni la plupart des
réglages `vars` d'un répéteur (opcodes binaires dédiés, pas de CLI-texte).
Champs actifs : `name`, `lat`/`lon`, `radio`, `tx`, `multi.acks` ; les 7
autres réglages companion existants sont listés `#`-désactivés pour
référence. Balise `"device_type": "companion"` en tête — appliquer ce
fichier à un répéteur/room-server/sensor est refusé immédiatement, sans
envoyer la moindre commande.

### Variante `templates/template-fr-idf.json`

Adaptation pour la communauté Île-de-France, d'après
[wiki.mesh-idf.fr](https://wiki.mesh-idf.fr/fr/meshcore/regions_et_canaux)
( !! à vérifier !! — source communautaire, pas la recommandation officielle
meshcore.fr). Hiérarchie de régions différente : `eu` et `fr` tous deux à
la racine (pas de niveau `europe` intermédiaire), avec `fr-idf` comme
enfant de `fr` et `default` sur `fr`. `flood.max.advert`/
`flood.max.unscoped` à `16` au lieu de `8`/`5`. Si vous passez du template
national à celui-ci sur un device déjà configuré, voir `--prune`
ci-dessous pour nettoyer les régions de l'ancien template.

## Format des templates

Un template est un fichier JSON avec, au choix ou en combinaison :

```json
{
  "vars": { "name": "Mon Répéteur", "tx": 20, "...": "..." },
  "acl": { "<clé-publique-hex-64>": "admin" },
  "regions": { "fr": { "parent": "europe", "flood_allowed": true } },
  "home": "fr",
  "default": null,
  "device_type": "repeater"
}
```

- Une clé préfixée par `#` (dans `vars`, `acl` ou `regions`) documente une
  valeur sans l'appliquer — pratique pour garder un template complet en
  référence tout en ne touchant qu'à un sous-ensemble de champs. C'est
  aussi ce préfixe qui colore une ligne en orange dans les onglets
  Device/Template de l'IHM.
- `device_type` (optionnel) déclare le type de device attendu
  (`repeater`/`room_server`/`sensor`/`companion`) — vérifié contre le
  device connecté avant toute application.
- `apply-template` (CLI) accepte plusieurs fichiers d'un coup et détecte
  automatiquement le contenu de chacun — pas besoin de préciser s'il
  s'agit d'un template de variables, de régions, ou des deux.
- **`apply-template`/l'IHM ne sont jamais destructeurs par défaut** : ils
  ne touchent que ce que le fichier mentionne, jamais ce qu'il ne
  mentionne pas. En changeant de template de régions (par exemple en
  passant du template national à une variante régionale avec une
  hiérarchie différente), les régions de l'ancien template qui ne sont
  plus mentionnées restent en place, orphelines. Le flag `--prune` (CLI
  uniquement pour l'instant) supprime ces résidus (et rien d'autre) :

  ```bash
  meshcore-cfg --port /dev/ttyUSB0 apply-template templates/template-fr.json --prune --dry-run
  meshcore-cfg --port /dev/ttyUSB0 apply-template templates/template-fr.json --prune
  ```

  `--prune` reste optionnel (off par défaut, seule opération destructive
  de l'outil sur les répéteurs/room-servers/sensors) — recommandé par
  réflexe à chaque changement de template de régions, sauf si vous savez
  vouloir garder des régions ajoutées manuellement en plus.

## Licence

Usage libre pour l'instant (partage entre amis, pas encore de licence
formelle — viendra avec la publication des sources).
