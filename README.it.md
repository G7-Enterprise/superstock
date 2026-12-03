# SuperStock — Beta pubblica

> ⚠️ **QUESTA È UNA VERSIONE DI PROVA (BETA)**
> SuperStock è in fase beta. Può contenere errori. **Se trovi un malfunzionamento, segnalalo** — la tua segnalazione ci aiuta a correggerlo prima del lancio commerciale.

[![License: Proprietario](https://img.shields.io/badge/Licencia-Propietario-red)](LICENSE)

---


<p align="center">
<img src="assets/portada-windows.png" alt="SuperStock — Punto de venta e inventario para Windows" width="720">
</p>

▶️ **[Guarda il video di presentazione](https://g7-enterprise.github.io/superstock/assets/video-superstock.mp4)** — SuperStock in azione

## 🌐 Lingue

- [English](README.en.md) · [Français](README.fr.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Español](README.md) · **Italiano** — questo file

L'**installatore** include inoltre **português (Brasil)** — 7 lingue in totale.

---

## Che cos'è SuperStock?

SuperStock è un sistema di punto vendita e inventario per Windows con:

- 💰 **Cassa e vendite** — scontrini, pagamenti misti, credito, resi, chiusure di turno
- 📦 **Inventario per lotti** — entrate, uscite, stock minimo, scarti, articoli messi da parte con anticipo
- 👥 **Clienti e credito** — portafoglio, agenda, cronologia degli acquisti
- 📱 **App mobile Android** — catalogo, ordini dal telefono, coda degli incassi sul Master
- 🌐 **Rete Master/Slave** — un negozio centrale e più casse autonome che si sincronizzano
- 🧾 **Catalogo web HTML/PDF** — per pubblicare il tuo negozio online
- 🧑‍💼 **Risorse umane** — dipendenti, timbrature, orari, ferie, valutazioni, busta paga
- 🌍 **Interfaccia in 6 lingue** + **manuale interattivo** con voce in 6 lingue
- 🔒 **Licenze per dispositivo** con prova gratuita di 30 giorni

---

## 📥 Requisiti

| Componente | Requisito |
|---|---|
| Sistema | Windows 10/11 (64 bit) |
| Base di dati | [XAMPP](https://www.apachefriends.org/) con **MySQL** (porta 3306) — [download ufficiale](https://www.apachefriends.org/download.html) |
| Rete (opzionale) | Per la modalità Master/Slave: rete locale tra i dispositivi |
| Mobile (opzionale) | Android 8+ per l'app SuperStock Mobile |

> **Non includere XAMPP nella prova se hai già MySQL/MariaDB** — ti serve solo il servizio attivo sulla porta 3306.


📖 **[Manuale interattivo online](https://g7-enterprise.github.io/superstock/manual/)** — disponibile in 6 lingue con lettura vocale.

⬇️ **[Scarica XAMPP](https://www.apachefriends.org/download.html)** — scegli il programma di installazione per Windows.

---

## 🚀 Installazione (riassunto)

1. Installa **XAMPP** e avvia **MySQL** dal pannello di controllo.
2. Esegui `SuperStock_Network_Setup_vX.X.X.exe` → scegli la lingua → **Master** (negozio unico) o **Slave** (cassa autonoma che si collega a un Master).
3. Al primo avvio, la procedura guidata ti chiederà i **dati dell'azienda** (il `tenant_id` viene generato automaticamente), il **RUC** e l'**utente amministratore**.
4. Il programma crea automaticamente il database.

> Il **tenant_id** identifica la tua azienda nel cloud. Non condividerlo né modificarlo manualmente.

📖 **Manuale completo**: si installa insieme al programma (`MANUAL_SUPERSTOCK_INTERACTIVO_*.html`) ed è disponibile anche nel menu di aiuto, con selettore di lingua e lettura vocale.

---

## 📱 App mobile

<p align="center">
<img src="assets/portada-android.png" alt="SuperStock Mobile para Android" width="360">
</p>


`SuperStock_Mobile.apk` — catalogo, ordini e incassi da Android. Richiede il collegamento con il Master (QR da **Collega dispositivo Android** in Impostazioni).

---

## 🐛 Come segnalare gli errori (importante!)

Apri un **Issue** in questo repository con:

- [ ] **Versione** del programma (appare nel titolo della finestra / `version.json`)
- [ ] **Cosa stavi facendo** (es: "annullare vendita", "cambiare lingua in tedesco")
- [ ] **Cosa è successo** (testo esatto dell'errore o comportamento anomalo)
- [ ] **Screenshot** se applicabile
- [ ] **Log**: cercali nella cartella di installazione (`logs/` o accanto all'exe) e allega il più recente

Modello rapido:

```
Versione: 4.6.xxx
Passaggi: 1) ... 2) ...
Risultato atteso: ...
Risultato effettivo: ...
```

---

## ⚖️ Avviso legale — BETA

- Questa è una **versione di prova** senza garanzia. Usa **dati di prova**, non dati reali dei clienti.
- Il programma è protetto da licenza: ogni PC si identifica tramite hardware e ha **30 giorni di prova**.
- Non ridistribuire l'installatore come tuo né rimuovere gli avvisi di licenza.
- Gli errori riscontrati durante la beta saranno corretti prima del lancio commerciale.

© 2026 G7 Enterprise — Tutti i diritti riservati.
