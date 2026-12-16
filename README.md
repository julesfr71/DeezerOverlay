# 🎵 Deezer Lyrics Overlay

Un overlay léger, toujours au premier plan, qui affiche les **paroles synchronisées** du morceau Deezer en cours, avec la barre de progression, la pochette et les commandes de lecture.

**Aucun compte développeur, aucune clé, aucune connexion à votre compte Deezer.** L'overlay lit ce que l'application Deezer transmet à Windows (le même lecteur multimédia que les touches média du clavier).

> Pour **Windows**, avec l'**application Deezer de bureau**.

---

## ✨ Fonctionnalités

- **Paroles synchronisées** via [LRCLIB](https://lrclib.net) (gratuit, sans clé), en mode compact (ligne en cours + suivante) ou étendu (3 ou 5 lignes) avec défilement fluide
- **Barre de progression cliquable**
- **Pochette** en option, et **couleur d'accent** qui s'adapte à la pochette
- **Boutons** : thème, précédent / pause-lecture / suivant, réglages
- **Slider de volume** vertical, qui règle le volume de Deezer dans le mélangeur Windows
- **4 thèmes** : sombre, clair, néon, verre dépoli
- **Réactivité au son** (optionnelle) : spectre audio et pulsation de la bordure
- **Icône dans la zone de notification**
- **Mode verrouillé (clic traversant)** : la souris passe à travers l'overlay, sauf sur les boutons, le volume et la barre
- Position et réglages mémorisés, disparition automatique quand rien ne joue
- Lancement automatique avec Windows (optionnel)

---

## 🚀 Installation

1. Va dans l'onglet **[Releases](../../releases)** de ce dépôt.
2. Télécharge **`DeezerLyricsOverlay.exe`**.
3. Lance-le, puis ouvre l'**application Deezer de bureau**.

> **Windows SmartScreen / antivirus** : l'exécutable n'est pas signé numériquement, Windows peut donc afficher « Windows a protégé votre PC ». Si tu as bien téléchargé le fichier depuis ce dépôt, clique sur **Informations complémentaires** puis **Exécuter quand même**.

### Prérequis

- Windows 10 ou 11
- L'application **Deezer de bureau**. Le lecteur web dans un navigateur n'est **pas** détecté.

---

## 🎛️ Contrôles

| Action | Effet |
|---|---|
| Pastille ◐ | Changer de thème |
| Boutons ⏮ ⏯ ⏭ | Précédent, pause / lecture, suivant |
| Barre de progression | Clic ou glisser : avancer / reculer (voir ci-dessous) |
| Slider vertical | Volume de Deezer (clic, glisser ou molette dessus) |
| Icône à droite | Panneau de réglages |
| Clic gauche + glisser (ailleurs) | Déplacer la fenêtre |
| Molette (ailleurs) | Transparence |
| Clic droit | Menu de l'overlay |
| Icône de notification | Clic gauche : afficher / masquer. Clic droit : menu |
| `Échap` | Quitter |

### Mode verrouillé

Pour déverrouiller : **clic droit sur l'icône de notification**, puis décocher *Verrouiller (clics traversants)*.

---

## ⏱️ Si Deezer ne transmet pas la position

Dans ce cas, l'overlay utilise un chronomètre interne :

- Lance l'overlay **avant** le morceau, sinon les paroles seront décalées.
- Un clic sur la barre de progression **recale les paroles** sans déplacer la musique.

---

## 💎 Compte gratuit

Les règles de Deezer s'appliquent. Si un saut de morceau est ignoré, les boutons ⏮ ⏭ peuvent être grisés pendant 1 minute. Le volume agit sur le mélangeur Windows, pas sur le curseur interne de Deezer.

---

## 💾 Données et vie privée

- Réglages : `%APPDATA%\DeezerLyricsOverlay\settings.json`
- Journal : `%APPDATA%\DeezerLyricsOverlay\overlay.log`
- Requêtes réseau :
  - **LRCLIB** : artiste, titre, album et durée du morceau, pour chercher les paroles
  - **API publique de Deezer** : artiste et titre, uniquement si Deezer ne transmet pas la position
- La réactivité au son analyse la sortie audio du PC en mémoire, sans rien enregistrer.

---

## ❓ Dépannage

- **« Rien en cours de lecture » alors que Deezer joue** : vérifie que c'est bien l'application de bureau, puis regarde `overlay.log`.
- **Le volume ne bouge pas** : lance un morceau pour que Deezer apparaisse dans le mélangeur Windows.
- **Pas d'icône de notification** : regarde sous la flèche `^` à côté du volume.
- **Paroles introuvables ou décalées** : tous les morceaux n'ont pas de paroles synchronisées sur LRCLIB. Ajuste le *décalage des paroles* dans les réglages.

---

## 📄 Licence

Gratuit pour un usage personnel et non commercial. Voir [LICENSE.txt](LICENSE.txt).

## 🙏 Crédits

Paroles : [LRCLIB](https://lrclib.net). Fait par **JulesFR**.

> Ce projet n'est ni affilié ni approuvé par Deezer.
