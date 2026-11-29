# Giiget's? Player

Ein privater, schlanker Podcast Player für die SRF 3 Sendung «Giiget's?» als Progressive Web App (PWA). Die App läuft im Browser und lässt sich auf dem iPhone über Safari auf dem Home Bildschirm installieren.

**Adresse:** https://skruff80.github.io/giigets/

## ⚠️ Rechtlicher Hinweis

**Ich besitze keinerlei Rechte an «Giiget's?» oder an den Inhalten der Sendung.**

* Sämtliche Rechte an den Audiodateien, Titeln, Beschreibungen, Bildern, Logos und am Namen «Giiget's?» liegen bei Schweizer Radio und Fernsehen (SRF) beziehungsweise der SRG SSR und den jeweiligen Urhebern.
* Dieses Projekt dient **ausschliesslich dem privaten Eigengebrauch**. Es ist nicht kommerziell und wird nicht öffentlich beworben.
* Dieses Repository enthält **keine Audiodateien und keine Inhalte von SRF**. Die App ruft die öffentlich zugänglichen Episoden beim Abspielen direkt von den Servern von SRF ab, genau so wie die Webseite srf.ch.
* Dieses Projekt steht in keiner Verbindung zu SRF oder zur SRG SSR und wird von diesen weder unterstützt noch geprüft.
* Sollten Rechteinhaber Einwände haben, wird das Projekt auf Anfrage umgehend angepasst oder entfernt.

## Funktionen

* Episodenliste von «Giiget's?», neueste zuerst, mit Titel, Datum, Dauer und Beschreibung
* Ältere Folgen nachladen und in den geladenen Folgen suchen
* Player mit Play/Pause, 15 Sekunden zurück, 30 Sekunden vor und Geschwindigkeit von 0,8× bis 2×
* Wiedergabeposition pro Episode merken und weiterhören
* Gehörte Episoden markieren, Filter «Ungehört»
* Miniplayer und Vollbild Player, Steuerung auf dem Sperrbildschirm
* Schlaftimer: Stopp nach 15, 30, 45 oder 60 Minuten oder am Ende der Folge
* Weiterspielen: Nach einer Folge startet automatisch die nächste ungehörte
* Offline speichern: Safari lädt die Folge herunter, die App ordnet die Datei automatisch der richtigen Episode zu
* Folge teilen: Link, der genau diese Episode in der App öffnet
* Eigene, heruntergeladene Audiodateien hinzufügen. Dateien von SRF werden automatisch der passenden Folge zugeordnet
* Startet dank Service Worker auch ohne Netz (Abspielen von SRF braucht Internet)

## Installation auf dem iPhone

1. Die Adresse oben in **Safari** öffnen.
2. Auf **Teilen** und dann auf **«Zum Home Bildschirm»** tippen.
3. Die App über das neue Symbol starten.

Positionen, gehörte Folgen und eigene Dateien werden nur lokal im Browser des jeweiligen Geräts gespeichert. Jede Person hat also ihre eigene Bibliothek.

## Technik

| Datei | Zweck |
|---|---|
| `index.html` | Die ganze App: Oberfläche, Player und Logik |
| `manifest.webmanifest` | Name, Symbol und Darstellung als App |
| `sw.js` | Service Worker, hält die App offline verfügbar |
| `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` | Eigene App Symbole |

* Reines HTML, CSS und JavaScript, ohne Build Schritt und ohne Abhängigkeiten
* Gehostet mit GitHub Pages direkt aus dem Branch `main`
* Datenquelle: die öffentliche Schnittstelle, die auch die SRF Webseite nutzt (`il.srgssr.ch`). Sie ist nicht offiziell für Drittanwendungen dokumentiert und kann sich jederzeit ändern.

### Updates

Änderungen im Branch `main` sind nach ein bis zwei Minuten online. Bei einer Änderung am Service Worker die Versionsnummer `CACHE` in `sw.js` erhöhen.

## Lizenz

Der eigene Programmcode ist ein privates Hobbyprojekt. Die Inhalte von SRF unterliegen ausdrücklich **nicht** einer Lizenz dieses Repositorys, siehe rechtlicher Hinweis oben.
