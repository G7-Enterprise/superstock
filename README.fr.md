# SuperStock — Bêta publique

> ⚠️ **CETTE VERSION EST UNE VERSION D'ESSAI (BÊTA)**
> SuperStock est en phase bêta. Il peut contenir des erreurs. **Si vous trouvez un bug, signalez-le** — votre signalement nous aide à le corriger avant le lancement commercial.

[![License: Propriétaire](https://img.shields.io/badge/Licencia-Propietario-red)](LICENSE)

---


<p align="center">
<img src="assets/portada-windows.png" alt="SuperStock — Punto de venta e inventario para Windows" width="720">
</p>

▶️ **[Regarder la vidéo de présentation](https://g7-enterprise.github.io/superstock/assets/video-superstock.mp4)** — SuperStock en action

## 🌐 Langues

- **Français** — ce fichier
- [English](README.en.md) · [Italiano](README.it.md) · [Español](README.md) · [Português](README.pt.md) · [Deutsch](README.de.md)

L'**installateur** inclut en outre le **português (Brasil)** — 7 langues au total.

---

## Qu'est-ce que SuperStock ?

SuperStock est un système de point de vente et de gestion des stocks pour Windows avec :

- 💰 **Caisse et ventes** — tickets, paiements mixtes, crédit, retours, clôtures de caisse
- 📦 **Stock par lots** — entrées, sorties, stock minimum, pertes, réservations avec acompte
- 👥 **Clients et crédit** — portefeuille, agenda, historique d'achats
- 📱 **App mobile Android** — catalogue, commandes depuis le téléphone, file de recouvrements sur la Master
- 🌐 **Réseau Master/Esclave** — un magasin central et plusieurs caisses autonomes qui se synchronisent
- 🧾 **Catalogue web HTML/PDF** — pour publier votre magasin en ligne
- 🧑‍💼 **RH** — employés, pointage, horaires, congés, évaluations, paie
- 🌍 **Interface en 6 langues** + **manuel interactif** avec voix en 6 langues
- 🔒 **Licences par poste** avec essai gratuit de 30 jours

---

## 📥 Prérequis

| Composant | Prérequis |
|---|---|
| Système | Windows 10/11 (64 bits) |
| Base de données | [XAMPP](https://www.apachefriends.org/) avec **MySQL** (port 3306) — [téléchargement officiel](https://www.apachefriends.org/download.html) |
| Réseau (optionnel) | Pour le mode Master/Esclave : réseau local entre les postes |
| Mobile (optionnel) | Android 8+ pour l'app SuperStock Mobile |

> **N'incluez pas XAMPP dans l'essai si vous avez déjà MySQL/MariaDB** — vous avez seulement besoin du service en cours d'exécution sur le port 3306.


📖 **[Manuel interactif en ligne](https://g7-enterprise.github.io/superstock/manual/)** — disponible en 6 langues avec lecture vocale.

⬇️ **[Télécharger XAMPP](https://www.apachefriends.org/download.html)** — choisissez l'installateur Windows.

---

## 🚀 Installation (résumé)

1. Installez **XAMPP** et démarrez **MySQL** depuis le panneau de contrôle.
2. Lancez `SuperStock_Network_Setup_vX.X.X.exe` → choisissez la langue → **Master** (magasin unique) ou **Slave** (caisse autonome qui se connecte à une Master).
3. Au premier démarrage, l'assistant vous demandera les **informations de l'entreprise** (le `tenant_id` se génère automatiquement), le **RUC** et l'**utilisateur administrateur**.
4. Le programme crée la base de données automatiquement.

> Le **tenant_id** identifie votre entreprise dans le cloud. Ne le partagez pas et ne le modifiez pas manuellement.

📖 **Manuel complet** : il s'installe avec le programme (`MANUAL_SUPERSTOCK_INTERACTIVO_*.html`) et est également disponible dans le menu d'aide, avec sélecteur de langue et lecture à voix haute.

---

## 📱 App mobile

<p align="center">
<img src="assets/portada-android.png" alt="SuperStock Mobile para Android" width="360">
</p>


`SuperStock_Mobile.apk` — catalogue, commandes et recouvrements depuis Android. Nécessite une association avec la Master (QR depuis **Vincular dispositivo Android** dans la Configuration).

---

## 🐛 Comment signaler un bug (important !)

Ouvrez un **Issue** dans ce dépôt avec :

- [ ] **Version** du programme (affichée dans le titre de la fenêtre / `version.json`)
- [ ] **Ce que vous faisiez** (ex : « annuler une vente », « changer la langue en allemand »)
- [ ] **Ce qui s'est passé** (texte exact de l'erreur ou comportement étrange)
- [ ] **Capture d'écran** si applicable
- [ ] **Logs** : cherchez-les dans le dossier d'installation (`logs/` ou à côté de l'exe) et joignez le plus récent

Modèle rapide :

```
Version : 4.6.xxx
Étapes : 1) ... 2) ...
Résultat attendu : ...
Résultat obtenu : ...
```

---

## ⚖️ Avertissement légal — BÊTA

- Il s'agit d'une **version d'essai** sans garantie. Utilisez des **données de test**, pas des données réelles de clients.
- Le programme est protégé par licence : chaque PC est identifié par le matériel et dispose de **30 jours d'essai**.
- Ne redistribuez pas l'installateur comme étant le vôtre et ne supprimez pas les mentions de licence.
- Les bugs trouvés pendant la bêta seront corrigés avant le lancement commercial.

© 2026 G7 Enterprise — Tous droits réservés.
