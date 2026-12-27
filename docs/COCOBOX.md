# Monter sa CocoBox 📦

*[English below](#build-your-cocobox)*

La CocoBox est un petit boîtier qui filtre les serveurs pour ta **Xbox ou ta PlayStation**, sans PC allumé.
Sur PC, tu n'en as pas besoin : l'appli Windows fait le même travail.

## Ce qu'il te faut

- un **Raspberry Pi 4 ou 5** (2 Go suffisent) avec son alimentation officielle ;
- une carte **microSD de 16 Go ou plus** (32 Go conseillés) ;
- un **câble réseau** vers ta box internet, conseillé : le Wi-Fi marche, mais le ping est moins stable.

## Avec l'image prête à graver

1. Télécharge `cocobox-pi.img.xz` dans les [versions](https://github.com/multinet33/cocorico-easylobby/releases) (fichier de la version « CocoBox »). Ne le décompresse pas.
2. Ouvre [Raspberry Pi Imager](https://www.raspberrypi.com/software/) : choisis ton modèle, puis **Utiliser une image personnalisée**, ton fichier et ta carte. Réponds **Non** aux réglages personnalisés.
3. Mets la carte dans le Raspberry, branche le câble réseau, puis l'alimentation.
4. Attends 10 à 15 minutes : la CocoBox télécharge et s'installe toute seule.
5. Cherche son nom dans la liste des appareils de ta box internet : `cocobox-` suivi de 4 caractères, par exemple `cocobox-ab12`.
6. Sur un appareil du même réseau, ouvre ce nom suivi de `.local` (**http://cocobox-ab12.local** dans cet exemple) et suis l'assistant.

**Sans câble réseau :** au bout de quelques minutes, un Wi-Fi « CocoBox-XXXX » apparaît. Connecte ton téléphone dessus : une page te demande ton Wi-Fi, puis te donne l'adresse à ouvrir.

## Sur un Linux déjà installé

Raspberry Pi OS 64 bits, Debian ou Ubuntu (ARM ou PC), en une commande :

```bash
curl -fsSL https://raw.githubusercontent.com/multinet33/cocorico-easylobby/main/box/install.sh | sudo bash
```

## Relier la console

L'assistant te donne les valeurs exactes. En résumé, dans les réglages réseau **manuels** de la console :
la **passerelle** est l'adresse de la CocoBox, et le **DNS** celle de ta box internet.

⚠️ Si la CocoBox s'éteint, la console n'a plus internet. Pour revenir à la normale, remets la console en **automatique**.

## Ensuite

- **Sur ton téléphone :** Réglages › Appli téléphone, puis scanne le QR code.
- **Mises à jour :** toutes seules la nuit, jamais pendant une partie.
- **Licence :** 7 jours d'essai, puis un code d'activation (Guide › Activation), comme sur PC.

## Si ça ne marche pas

| Problème | À essayer |
|---|---|
| L'adresse en `.local` ne s'ouvre pas | Attends 15 minutes. Sinon, ouvre `http://` suivi de l'adresse IP de la CocoBox, visible dans la liste des appareils de ta box internet. |
| Le Wi-Fi « CocoBox-XXXX » n'apparaît pas | Branche un câble réseau : il n'est créé que sans réseau. |
| La console n'a plus internet | Vérifie la passerelle, ou remets la console en automatique. |
| Rien ne s'affiche en partie | La console ne passe pas par la CocoBox : refais l'étape « Vérification » de l'assistant. |

---

# Build your CocoBox

The CocoBox is a small device that filters servers for your **Xbox or PlayStation**, with no PC running. On a PC you
don't need it: the Windows app does the same job.

**You need** a Raspberry Pi 4 or 5 (2 GB is enough) with its official power supply, a 16 GB or larger microSD card, and
ideally a network cable to your router.

1. Download `cocobox-pi.img.xz` from the [releases](https://github.com/multinet33/cocorico-easylobby/releases) (the “CocoBox” release). Don't unpack it.
2. In [Raspberry Pi Imager](https://www.raspberrypi.com/software/), pick your model, **Use custom**, the file and your card. Answer **No** to custom settings.
3. Put the card in the Pi, plug in the network cable, then the power.
4. Wait 10 to 15 minutes: it downloads and installs itself.
5. Find its name in your router's device list: `cocobox-` and 4 characters, for example `cocobox-ab12`.
6. On the same network, open that name followed by `.local` (**http://cocobox-ab12.local** in this example) and follow the assistant.

**No cable?** After a few minutes a “CocoBox-XXXX” Wi-Fi appears: join it with your phone and enter your own Wi-Fi; the page then gives you the address to open.

**Already running 64-bit Linux?** `curl -fsSL https://raw.githubusercontent.com/multinet33/cocorico-easylobby/main/box/install.sh | sudo bash`

⚠️ If the CocoBox is off, the console has no internet. Set the console back to **automatic** to undo everything.
