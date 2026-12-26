# Manhunt

Fangspiel mit GPS für Freunde: Manhunt und Eisfangen. Läuft im Browser und lässt sich installieren.

## So spielt ihr
1. Einer tippt auf **Spiel hosten**, dreht die Spielzeit an der Eieruhr, legt das Spielfeld fest, stellt die Regeln ein und öffnet die Lobby.
2. Die anderen scannen den QR-Code mit der Handykamera oder geben den 6-stelligen Code ein.
3. Der Host startet. Mindestens 2 Personen (mit Schiri 3).

## Rollen, Kisten, Power-ups
- **Rolle:** Der Host wählt in den Einstellungen Zufall, Jäger, Läufer oder Schiri. In der Lobby wählt jeder selbst (der Host kann für alle umschalten). Gewünschte Rollen gelten, mindestens ein Jäger und ein Läufer bleiben.
- **Münzkisten:** Näher als etwa 8 m herangehen, dann öffnet sich die Truhe. Nach 30 s erscheint woanders eine neue.
- **Power-ups für Läufer:** Tarnkappe (60 s nicht zu orten), Radar (20 s alle Jäger sehen), beim Eisfangen Frostschutz.
- **Power-ups für Jäger:** Drohne (60 s Kreis live), Fangnetz (30 s doppelter Fang-Radius).
- Alles lässt sich unter **Extras** ein- und ausschalten, Preise inklusive.
- **QR scannen** öffnet die Live-Kamera. Beim ersten Mal den Zugriff erlauben.

## Standort und Vibration
- Die App fragt beim Start nach dem Standort. Android: „Beim Besuch der Website zulassen“ wählen. iPhone: „Erlauben“, dauerhaft unter Einstellungen → Apps → Safari → Standort.
- Du bist auf jeder Karte der blaue Punkt, der Kreis darum zeigt die Ungenauigkeit. „Aktualisieren“ misst neu.
- Eine Web-App bekommt den Standort nicht im Hintergrund. Bildschirm anlassen (die App hält ihn im Spiel wach).
- Vibration gibt es nur auf Android. iPhones unterstützen sie im Browser nicht.

**Wichtig**
- Das Handy des Hosts ist der Server. Es bleibt an und die App offen. Lädt der Host neu oder schließt die App, ist die Runde weg.
- Alle brauchen Internet und Standort. GPS läuft nur bei eingeschaltetem Bildschirm, die App hält ihn wach.
- Die Verbindung läuft über kostenlose öffentliche Vermittler (broker.emqx.io, ersatzweise test.mosquitto.org). Sie sind zum Testen gedacht und geben keine Garantie. Alle Nachrichten sind Ende-zu-Ende verschlüsselt; der Vermittler sieht nur unlesbare Daten und eure IP-Adressen.
- Alle Handys brauchen dieselbe Version (steht unten auf dem Startbildschirm).
- Positionen gehen an das Host-Handy. Jeder bekommt nur, was er im Spiel sehen darf. Name und Foto sehen die Mitspieler.

## Testmodus (allein mit Bots)
Startbildschirm → Zahnrad oben rechts → **Testmodus**.

## Auf GitHub Pages stellen
1. Repository anlegen. Mit GitHub Free muss es **öffentlich** sein. Jeder mit dem Link kann die Seite öffnen.
2. Diese 6 Dateien in die oberste Ebene hochladen (vorhandene überschreiben): `index.html`, `config.js`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`. Der Rest ist Quellcode.
3. Settings → Pages → „Deploy from a branch“ → `main`, `/ (root)` → Save.
4. Den Link in Chrome öffnen, Menü ⋮ → „App installieren“ bzw. „Zum Startbildschirm hinzufügen“.

War die alte Version schon installiert: App vom Startbildschirm entfernen und neu installieren, damit Name und Icon stimmen.

## Google Maps
Der Schlüssel steht in `config.js` und ist damit öffentlich. Andere können ihn kopieren. Ein „Maps Demo Key“ erlaubt 100 Aufrufe pro Tag und ist nur zum Testen gedacht. Hängt ein Rechnungskonto am Schlüssel, beschränke ihn in der Google-Konsole auf deine `github.io`-Adresse. Ohne gültigen Schlüssel erscheint eine Platzhalter-Karte.

## Entwickeln (am Computer)
    npm install
    npm test          # Regeln, Lasttest mit 100 Bots
    npm run check     # Typprüfung
    npm run build     # baut index.html neu
    npm i -D playwright && npx playwright install chromium && npm run e2e

`src/` Spielregeln, `web/` Oberfläche und Verbindung, `test/` Tests.

Enthält jsQR (Apache-2.0) und qrcode-generator (MIT).
