# Changelog

## Version 1.2.4 Build 8 (2026-12-13)

**Geändert:**

- Die Kachel folgt dem Design-Leitfaden von WwxTileVisu (nur das Erscheinungsbild, Bedienung und Inhalte bleiben gleich):
  - Statusfarben zeigen den Zustand: Reinigung grün, Pause gelb, Fehler rot, Ruhe bzw. Station neutral (bisher Reinigung in
    der Akzentfarbe und Station grün). Verschleißteile im Normalbereich grün, das Lade-Symbol grün.
  - Kennzahlen und Abschnitte mit Beschriftung oben in kleinen Großbuchstaben, Wert darunter.
  - Knöpfe 30 px hoch mit 16-px-Symbolen; reine Aktionen neutral, auch ihre Symbole. Chips und Raumknöpfe 22 px hoch mit
    Radius 6 px; nicht gewählt in getönter Akzentfarbe statt grau. Programme sind Aktionen und daher neutral.
  - Keine Schatten mehr, Größen in px, Text auf der Akzentfarbe nach `--on-accent-color` der Visualisierung.
- Ein unveränderter Zustand wird nicht erneut an die Visualisierung gesendet.

## Version 1.2.3 Build 7 (2026-12-06)

**Geändert:**

- Beim Erneuern der Sitzung (vorbeugend nach 2 Stunden 50 Minuten oder wenn die Cloud nicht mehr antwortet) schließt und öffnet
  die Roborock Cloud ihren Client Socket jetzt selbst. Die Warnung *Fehler beim Lesen: End of file* entfällt dabei, und die
  Cloud ist nach wenigen Sekunden statt nach etwa einer Minute wieder verbunden. Ein deaktivierter Client Socket bleibt
  deaktiviert. Diese Ausnahme von den Store-Richtlinien ist mit Symcon abgestimmt. Ein MQTT-DISCONNECT wird dabei nicht mehr
  gesendet, weil die Trennung durch den Server sonst dem Schließen zuvorkommen und doch die Warnung auslösen kann.
- Antwortet der Server nicht mehr auf Pings, wird ebenfalls sofort neu verbunden.
- Nach einem Modul-Update startet die Roborock Cloud mit einer neuen Verbindung. Bisher meldete sich die neue Instanz auf der
  noch offenen Verbindung erneut an, der Server trennte daraufhin, und der Client Socket schrieb die Warnung *End of file*.

## Version 1.2.2 Build 6 (2026-12-02)

**Behoben:**

- Die Karte aktualisierte sich während einer Reinigung nicht mehr, wenn die Cloud-Verbindung zwar bestand (Pings wurden
  beantwortet), aber keine Nachrichten mehr zustellte. Seit Version 1.2.2 wartet kein Thread mehr auf die Karte, dadurch wurde
  der Ausfall nicht erkannt: Es wurde weder neu abonniert noch die Sitzung erneuert, und die Cloud-Verbindung zeigte weiter
  *Verbunden*. Jetzt zählt jede Anfrage, nach der 10 Sekunden lang keine Nachricht ankommt, als ausbleibende Antwort
  (erneut abonnieren, nach drei Fällen neue Sitzung).
- Eine vom Server abgelehnte Anmeldung an die Themen (SUBACK) wird erkannt und nach einer Minute wiederholt.
- Die Cloud stand oft stundenlang auf *Antwortet nicht* (z. B. 274 und 517 Minuten). Der Roborock-Server stellt genau
  3 Stunden nach dem Verbindungsaufbau keine Nachrichten mehr zu, neu Abonnieren hilft dann nicht. Weil die Cloud im
  Ruhezustand selten gefragt wurde, kamen die drei Timeouts für einen Neuaufbau erst nach Stunden zusammen.
- Die Variable *Cloud-Verbindung* blieb nach einer Trennung durch die Gegenstelle bis zum nächsten Befehl auf *Verbunden*.

**Geändert:**

- Die Sitzung wird nach 2 Stunden 50 Minuten vorbeugend erneuert (MQTT-DISCONNECT, danach verbindet der Client Socket neu).
  Das kostet etwa alle 3 Stunden eine Minute Cloud-Verbindung und eine Warnung *End of file* des Client Socket, statt die
  Zustellung stundenlang zu verlieren.
- Bei einer Störung wird die Sitzung spätestens 2 Minuten nach der ersten ausbleibenden Antwort erneuert; bis dahin prüft eine
  Statusabfrage alle 30 Sekunden, ob wieder Nachrichten ankommen.
- Kam 10 Minuten lang keine Nachricht, prüft eine Statusabfrage die Zustellung.
- Solange die Cloud nicht antwortet, wartet eine Cloud-Anfrage nur 2 statt 10 Sekunden.
- Die Cloud-Instanz meldet Änderungen der Cloud-Verbindung sofort an die Saugroboter.

## Version 1.2.2 Build 5 (2026-11-28)

**Behoben:**

- Ein einzelner ausbleibender Kartenabruf setzte die ganze Cloud-Sitzung zurück. Danach war die Cloud etwa eine Minute
  getrennt, und der Client Socket schrieb jedes Mal eine Warnung ins Log.
- Der Kartenabruf belegte bis zu 20 Sekunden einen PHP-Thread (Update dauerte entsprechend lange).

**Geändert:**

- Karten werden nur noch angefordert. Die Cloud-Instanz schickt die Karte an den Saugroboter, sobald sie eintrifft; kein Thread
  wartet mehr darauf. Ausbleibende Karten haben keinen Einfluss mehr auf die Cloud-Verbindung.
- Antwortet die Cloud nicht, werden die Themen zuerst erneut abonniert. Erst nach drei ausbleibenden Antworten in Folge wird die
  Sitzung neu aufgebaut (höchstens alle 5 Minuten).
- Die Themen werden zusätzlich alle 30 Minuten vorbeugend neu abonniert, ohne die Verbindung zu trennen.
- `RRV_UpdateMap` fordert die Karte an und kehrt sofort zurück.

## Version 1.2.1 (2026-11-18)

**Geändert:**

- Die Bibliothek heißt jetzt *Roborock* statt *SymRoborock* (Name in Module Control und im Module Store). Bibliotheks-ID,
  Module, Präfixe und bestehende Instanzen bleiben unverändert, es ist nichts anzupassen.

## Version 1.2 (2026-11-16)

### Kachel für die Kachel-Visualisierung

Der Roborock Saugroboter liefert jetzt eine eigene HTML-Kachel (HTML-SDK, `GetVisualizationTile`), im Design an die
Symcon-Kachelvisualisierung angelehnt. Änderungen werden per `UpdateVisualizationValue` live an offene Visualisierungen
geschickt, die Karte nur, wenn sie sich geändert hat.

**Neu:**

- **Kleine Kachel:** Status mit aktuellem Raum, Akku, gereinigte Fläche, Knöpfe Start/Pause, Station und Stopp. Wenn Platz ist,
  Filter und Sensoren in %.
- **Mittlere Kachel:** zusätzlich Dauer, Finden, Staubbehälter leeren und Mopp waschen (an der Station), Reinigungsprogramme als
  Knöpfe, alle Verschleißteile sowie der Status der Cloud- und der lokalen Verbindung.
- **Große Kachel:** zusätzlich die Karte. Jeder Raum hat in der Karte einen Knopf zum Aus- und Abwählen, darunter
  *n Räume reinigen* und *Auswahl aufheben*. Dazu Reinigungsmodus und Kartenwechsel (Etagen). Breite Kacheln zeigen die Karte
  links, hohe Kacheln oben.
- Auf dem Handy erscheint die Karte auch in schmalen, hohen Kacheln, oben über der Bedienung.
- Passt nicht alles in die Kachel, werden weniger wichtige Teile nacheinander ausgeblendet; Filter und Sensoren bleiben am längsten.
- Fehler des Roboters und der Station werden rot angezeigt.
- Die Raumauswahl der Kachel ist dieselbe wie die der Variablen *… auswählen*.
- Die Karte der Kachel wird ohne aufgemalte Raumnamen gezeichnet; das Medienobjekt *Karte* bleibt unverändert.

### Sicherheit und Robustheit

**Geändert:**

- Verbindungen zur Cloud nur noch per HTTPS und nur zu Servern unter `roborock.com`, auch bei Weiterleitungen. Eine vom Server
  gemeldete Adresse außerhalb davon wird nicht verwendet.
- Lokale Verbindungen nur noch zu privaten IP-Adressen (z. B. 192.168.x.x). Das gilt für die automatisch ermittelte Adresse und
  für die feste IP-Adresse in der Instanz; das Eingabefeld lässt nur private IPv4-Adressen zu.
- Der Kartenparser bricht bei fehlerhaften Blöcken ab statt endlos zu laufen und prüft die Bildgröße gegen die vorhandenen Daten.
  Die Karte wird höchstens auf 8 MB entpackt.
- MQTT-Pakete und der Empfangspuffer sind auf 2 MB begrenzt; unvollständige Pakete werden verworfen.
- Die lokalen Schlüssel der Roboter (`localKey`) werden nicht mehr an den Konfigurator weitergegeben.
- In der Debug-Ausgabe werden IP-Adresse, WLAN-Name (SSID), BSSID und MAC-Adresse unkenntlich gemacht.
- Die Zusammenfassung der Roborock Cloud zeigt die E-Mail-Adresse gekürzt (z. B. `b***@example.com`).

**Neu:**

- Status 202 im Roborock Saugroboter: Die eingetragene IP-Adresse ist keine Adresse des lokalen Netzwerks.
- README: Abschnitt *Datenschutz und Sicherheit*. Er beschreibt, dass die Sitzung im Klartext in der `settings.json` liegt,
  dass das Token bei Roborock auch nach dem Abmelden gültig bleibt (eine Schnittstelle zum Ungültigmachen ist nicht bekannt) und
  dass die MQTT-Verbindung auch bei *Nur lokales Netzwerk* bestehen bleibt.

**Hinweis zum Update:** Steht in einer Saugroboter-Instanz als IP-Adresse ein Hostname oder eine öffentliche Adresse, zeigt die
Instanz nach dem Update den Status 202. Dann die private IP-Adresse eintragen oder das Feld leeren (automatische Ermittlung).

## Version 1.1 (2026-10-25)

**Neu:**

- Lizenz: Die Bibliothek steht unter der Apache License 2.0 (`LICENSE`, `NOTICE`); Hinweise auf die portierten Teile aus
  python-roborock und vacuum-map-parser-roborock in den betroffenen Dateien.
- READMEs für jedes Modul mit Funktionsumfang, Voraussetzungen, Kompatibilität, Konfiguration und PHP-Befehlen.

**Geändert:**

- Store-Richtlinien: Die Roborock Cloud ändert ihren Client Socket nicht mehr selbst. Nach der Anmeldung wird die Schnittstelle
  über *Schnittstelle konfigurieren* geöffnet und dort *Änderungen übernehmen* geklickt (Status 203, solange das fehlt).
  Beim Anlegen sind Port, SSL und Zertifikatsprüfung bereits vorgegeben.

**Behoben:**

- Konfigurator und Saugroboter erschienen in *Instanz hinzufügen* doppelt.

## Version 1.0 (2026-10-13)

Erste Version mit Roborock Cloud (Anmeldung per E-Mail-Code im Assistenten, Cloud-API, MQTT), Roborock Konfigurator und
Roborock Saugroboter (Steuerung, Reinigungsmodus, Raumreinigung, Karte, Routinen, Reinigungsprogramme, lokale Verbindung
mit Cloud als Ersatz).
