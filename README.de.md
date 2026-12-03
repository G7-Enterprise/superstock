# SuperStock — Öffentliche Beta

> ⚠️ **DIES IST EINE TESTVERSION (BETA)**
> SuperStock befindet sich in der Beta-Phase. Es kann Fehler enthalten. **Wenn du einen Fehler findest, melde ihn** — dein Bericht hilft uns, ihn vor dem kommerziellen Start zu beheben.

[![License: Proprietary](https://img.shields.io/badge/Lizenz-Proprietär-rot)](LICENSE)

---


<p align="center">
<img src="assets/portada-windows.png" alt="SuperStock — Punto de venta e inventario para Windows" width="720">
</p>

▶️ **[Demo-Video ansehen](https://g7-enterprise.github.io/superstock/assets/video-superstock.mp4)** — SuperStock in Aktion

## 🌐 Sprachen

- [Español](README.md) · [English](README.en.md) · [Italiano](README.it.md) · [Français](README.fr.md) · [Português](README.pt.md)
- **Deutsch** — diese Datei

Der **Installer** enthält außerdem **português (Brasil)** — insgesamt 7 Sprachen.

---

## Was ist SuperStock?

SuperStock ist ein Kassensystem und Inventarsystem für Windows mit:

- 💰 **Kasse und Verkäufe** — Bons, Mischzahlungen, Kredit, Rückgaben, Schichtabschlüsse
- 📦 **Lagerbestand nach Chargen** — Eingänge, Ausgänge, Mindestbestand, Verluste, Reservierungen mit Anzahlung
- 👥 **Kunden und Kredit** — Kontokorrent, Terminplaner, Kaufhistorie
- 📱 **Android-Mobil-App** — Katalog, Bestellungen vom Telefon, Inkasso-Warteschlange auf dem Master
- 🌐 **Master-/Slave-Netzwerk** — ein zentrales Geschäft und mehrere autonome Kassen, die synchronisieren
- 🧾 **Webkatalog HTML/PDF** — um deinen Shop online zu veröffentlichen
- 🧑‍💼 **Personalwesen** — Mitarbeiter, Zeiterfassung, Arbeitszeiten, Urlaub, Bewertungen, Gehaltsabrechnung
- 🌍 **Oberfläche in 6 Sprachen** + **interaktive Anleitung** mit Sprachwiedergabe in 6 Sprachen
- 🔒 **Lizenzen pro Gerät** mit 30-tägiger Gratis-Testphase

---

## 📥 Anforderungen

| Komponente | Anforderung |
|---|---|
| System | Windows 10/11 (64 Bit) |
| Datenbank | [XAMPP](https://www.apachefriends.org/) mit **MySQL** (Port 3306) — [offizieller Download](https://www.apachefriends.org/download.html) |
| Netzwerk (optional) | Für Master/Slave-Modus: lokales Netzwerk zwischen den Geräten |
| Mobil (optional) | Android 8+ für die SuperStock-Mobile-App |

> **Schließe XAMPP nicht aus der Testversion aus, wenn du bereits MySQL/MariaDB hast** — du benötigst nur den Dienst, der auf Port 3306 läuft.


📖 **[Interaktives Handbuch online](https://g7-enterprise.github.io/superstock/manual/)** — verfügbar in 6 Sprachen mit Vorlesefunktion.

⬇️ **[XAMPP herunterladen](https://www.apachefriends.org/download.html)** — wählen Sie das Windows-Installationsprogramm.

---

## 🚀 Installation (Zusammenfassung)

1. Installiere **XAMPP** und starte **MySQL** über das Kontrollzentrum.
2. Führe `SuperStock_Network_Setup_vX.X.X.exe` aus → wähle die Sprache → **Master** (einzelnes Geschäft) oder **Slave** (autonome Kasse, die sich mit einem Master verbindet).
3. Beim ersten Start fragt der Assistent nach den **Firmendaten** (die `tenant_id` wird automatisch erzeugt), der **USt-IdNr./RUC** und dem **Administrator-Benutzer**.
4. Das Programm erstellt die Datenbank automatisch.

> Die **tenant_id** identifiziert dein Unternehmen in der Cloud. Teile sie nicht und ändere sie nicht manuell.

📖 **Vollständige Anleitung**: wird zusammen mit dem Programm installiert (`MANUAL_SUPERSTOCK_INTERACTIVO_*.html`) und ist auch im Hilfemenü verfügbar, mit Sprachauswahl und Vorlesen.

---

## 📱 Mobil-App

<p align="center">
<img src="assets/portada-android.png" alt="SuperStock Mobile para Android" width="360">
</p>


`SuperStock_Mobile.apk` — Katalog, Bestellungen und Zahlungen von Android aus. Erfordert eine Verknüpfung mit dem Master (QR-Code über **Android-Gerät verknüpfen** in den Einstellungen).

---

## 🐛 So meldest du Fehler (wichtig!)

Öffne ein **Issue** in diesem Repository mit:

- [ ] **Version** des Programms (steht im Fenstertitel / `version.json`)
- [ ] **Was du gemacht hast** (z. B. "Verkauf abbrechen", "Sprache auf Deutsch ändern")
- [ ] **Was passiert ist** (exakter Fehlertext oder seltsames Verhalten)
- [ ] **Screenshot**, falls zutreffend
- [ ] **Logs**: Suche sie im Installationsordner (`logs/` oder neben der exe) und hänge den neuesten an

Schnellvorlage:

```
Version: 4.6.xxx
Schritte: 1) ... 2) ...
Erwartetes Ergebnis: ...
Tatsächliches Ergebnis: ...
```

---

## ⚖️ Rechtlicher Hinweis — BETA

- Dies ist eine **Testversion** ohne Garantie. Verwende **Testdaten**, keine echten Kundendaten.
- Das Programm ist lizenzgeschützt: Jedes PC wird über die Hardware identifiziert und hat **30 Tage Testzeit**.
- Verbreite den Installer nicht als eigenen und entferne keine Lizenzhinweise.
- Die während der Beta gefundenen Fehler werden vor dem kommerziellen Start behoben.

© 2026 G7 Enterprise — Alle Rechte vorbehalten.
