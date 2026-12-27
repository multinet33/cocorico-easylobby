<p align="center"><img src="coco.png" width="160" alt="Coco"></p>

# Cocorico EasyLobby

**Tu vas fragguer dans Call of ? Coco va te faciliter la vie.** 🐓
*Gonna frag in Call of Duty? Coco makes your life easier.* — [English below](#english)

Appli Windows pour jouer à Call of Duty sur des serveurs proches de chez toi : Geofence (filtre des
datacenters hors de ta zone), VPN de lobby intégré, escouade entre amis (la CocoSquad), Coco HUD, analyse de tes parties.
Interface en français ou en anglais.

## Télécharger

👉 **[Dernière version : CocoricoGeofence.exe](https://github.com/multinet33/cocorico-easylobby/releases/latest)**

## Installer

1. Télécharge `CocoricoGeofence.exe` (rien d'autre à installer).
2. Clic droit → **Exécuter en tant qu'administrateur** (le filtre passe par le pare-feu Windows).
3. Windows peut afficher « Windows a protégé votre ordinateur » : l'appli n'est pas signée.
   Clique sur **Informations complémentaires** → **Exécuter quand même**.
4. Lance l'appli **avant** Call of Duty.

**Mises à jour** : à partir de la 2.1, l'appli te propose toute seule les nouvelles versions au démarrage (nouveautés
affichées, installation jeu fermé) ; à partir de la 2.1.3, elle est imposée au 3e lancement sans l'installer. Depuis une version plus ancienne : quitte l'appli, remplace le `.exe`, relance-le.
Tes réglages, ton historique et tes trophées sont gardés.

## Xbox ou PlayStation sans PC : la CocoBox

Un petit boîtier à monter avec un Raspberry Pi 4 ou 5 : [le guide pas à pas](docs/COCOBOX.md) ([English](docs/COCOBOX.md#build-your-cocobox)).

## Activation

L'appli fonctionne **7 jours en essai**. Pour continuer, envoie à l'auteur ta **clé machine** (Guide → 🔑 Activation,
format `CCEL-XXXX-XXXX-XXXX-XXXX`) : il te renvoie un **code d'activation** qui ne marche que sur ton PC.
Sans code, rien n'est effacé : historique, réglages et trophées reviennent dès l'activation.

## Ce qu'il y a dedans

- 🎯 **Smart Geofence** : zone par ping, carte des pings, Smart Expand si la recherche traîne
- 🧠 **Lobby Intelligence & Insights** : meilleur créneau, meilleure région, ping limite, pour toi
- 👥 **CocoSquad** : Squad Sync, Squad Lead (mode Groupe), Squad Recap, trophées
- 🔒 **VPN Lobby** intégré (seul le matchmaking passe par le VPN)
- 🖥️ **Coco HUD** par-dessus le jeu, statut Discord, lecture de l'écran de fin
- 🔔 **Coco Alerts** sur ton téléphone, 🧪 **Coco Lab**, **Magic NAT** (expérimental)

Le détail de chaque version est dans les [notes de version](https://github.com/multinet33/cocorico-easylobby/releases).

## Vie privée

L'appli envoie des statistiques d'usage **anonymes** à l'auteur, chiffrées pour lui seul : version, fonctions utilisées,
pays et région de l'IP publique, santé de l'appli, résumé de tes parties, type de connexion… Jamais de pseudo, d'adresse
IP, de ville, de zone, de clé machine ni de code d'escouade. Le détail exact est visible dans le Guide, et l'envoi se
désactive d'un clic.

## ⚠️ Avertissement

Cocorico EasyLobby est un outil indépendant et gratuit, fourni « tel quel », **sans aucune garantie**. Il n'est ni
affilié à, ni approuvé, ni soutenu par Activision, Microsoft / Xbox, Sony / PlayStation, Battle.net, Steam
ou Discord ; Call of Duty et les autres marques citées appartiennent à leurs propriétaires. L'appli ne modifie pas le
jeu, n'injecte rien dans son processus et ne lit pas sa mémoire : elle agit uniquement sur ton réseau (pare-feu,
routage, VPN). **Tu l'utilises à tes propres risques**, y compris d'éventuelles sanctions sur ton compte. Dans toute
la mesure permise par la loi, l'auteur ne peut être tenu responsable d'aucun dommage, direct ou indirect, lié à son
utilisation.

---

<a id="english"></a>
## English

Windows app to play Call of Duty on servers close to you: Geofence (blocks datacenters outside your zone), built-in
lobby VPN, friends' squad (the CocoSquad), Coco HUD overlay, match analysis. Interface in English or French.

**Download**: [latest CocoricoGeofence.exe](https://github.com/multinet33/cocorico-easylobby/releases/latest) ·
**Install**: right-click → *Run as administrator*; if Windows shows “Windows protected your PC” (the app is not
signed): *More info* → *Run anyway*. Start the app **before** Call of Duty. From 2.1 on, new versions are offered at
start (changelog shown, installed with the game closed).

**Activation**: **7-day trial**. Then send the author your **machine key** (Guide → 🔑 Activation,
`CCEL-XXXX-XXXX-XXXX-XXXX`) to receive an **activation code** that only works on your PC. Nothing is erased meanwhile.

**Privacy**: anonymous usage statistics, encrypted for the author only (version, features used, country and region of
the public IP, app health, match summary, connection type…): never a nickname, IP address, city, zone, machine key or
squad code. The exact content is shown in the Guide; can be turned off in one click.

**Disclaimer**: independent, free tool provided “as is”, **without any warranty**. Not affiliated with, endorsed or
sponsored by Activision, Microsoft / Xbox, Sony / PlayStation, Battle.net, Steam or Discord. The app does
not modify the game, inject anything or read its memory: it only acts on your network. **You use it at your own
risk**, including possible account sanctions. To the fullest extent permitted by law, the author shall not be liable
for any damage arising from its use.

---
Par / by **multinet33** · MERCI COCO 🐓
