# GTA(li): GT for ALI
> learning game technics

**Bruder, mach klar**

![GTA 6 ALI](gtaali.jpeg)

[Deutsch](#deutsch) | [English](README.en.md) | [Türkçe](README.tr.md)

> Boss Mehmet: „Du schuldest mir Geld, lan!“ Blauer 5er im Anflug.

Start: `docs/index.html` im Browser öffnen (Version 2). Die Blockfassung liegt in `docs/version-1-block.html`. Version 2 braucht für three.js kein Internet, weil three.js in der Datei steckt. Das Spielerauto lädt das Modell aus `docs/models/player-sedan.glb`. Das Modell lädt über einen Server. Auf GitHub Pages läuft das ohne Zusatz. Lokal kannst du in `docs` einen kleinen Server starten, zum Beispiel mit `python3 -m http.server 8000`, und dann `http://localhost:8000` öffnen. Wenn die Datei fehlt oder nicht geladen werden kann, bleibt das Auto aus dem Code sichtbar. Version 1 lädt three.js aus dem Netz.

| Taste / Key / Tuş | Aktion / Action / İşlem |
|---|---|
| ↑ ↓ ← → / WASD | Fahren / Drive / Sür |
| E | Aussteigen, einsteigen, klauen, reden / Get out, get in, steal, talk / İn, bin, çal, konuş |
| Space | Stark bremsen / Strong brake / Sert fren |
| L | Licht an oder aus / Lights on or off / Farları aç veya kapat |
| V | Kamera wechseln / Change camera / Kamerayı değiştir |
| R | Auto auf nächste Straße / Car to next road / Arabayı en yakın yola koy |
| P | Pause / Pause / Duraklat |
| H | Hupe / Horn / Korna |
| M | Ton / Sound / Ses |
| Touch | Knöpfe / Buttons / Düğmeler |

## Deutsch

Das ist ein Showcase Projekt zum Lernen.

3D-Minispiel im Browser: Mit einem alten 3er Döner ausliefern, mit 38,21 € auf Tasche.

- Zum Holen und Liefern anhalten.
- Aussteigen, zu Fuß rumlaufen, fremde Autos klauen (ruft die Polizei).
- Mehmets blauen 5er klauen kostet 100 €.
- Vor Omas oder Opas Fenster rumstehen ruft die Polizei (20 € Strafe).
- Leute anfahren sperrt die Stelle, beim zweiten Mal wirst du verfolgt.
- Im Minus kommen Mehmets Brüder im blauen 5er. Erwischt = Game Over.
- Ruft Mama an: Brot holen. Sofort.
- Nazar gibt Respekt, Çay gibt Turbo. Respekt 0 = Game Over.
- Von der Stadt führen Straßen nach Norden, Osten, Westen und Süden durch den Wald. Am Ende der Straßen steht wieder Wald.
- Die Absperrung der Polizei bleibt jetzt länger stehen. Die Polizei fährt darum herum statt hindurch.
- Zu Fuß kannst du mit der Taste E mit Fußgängern, dem Döner Mann und dem Fırıncı reden.
- Space bremst stark. L schaltet das Licht um. V wechselt zwischen normaler Kamera, Sportkamera und weiter Kamera. R setzt das Auto auf die nächste Straße. P hält das Spiel an.
- Bei der Werkstatt Murat fährst du über die Einfahrt in die Garage auf den markierten Serviceplatz. Dort öffnet sich ein Panel: Reparieren für 20 €, Motor tunen für 60 €, Lackieren für 15 €. Stärkere Kollisionen schaden dem Auto und senken die Höchstgeschwindigkeit. Tuning erhöht die Höchstgeschwindigkeit. Unter 40 Prozent raucht die Haube. Jedes Auto hat seinen eigenen Zustand. Bei 0 Prozent springt der Motor nicht mehr an.
- Vierzehn Autos fahren als Gegenverkehr durch die Stadt. Sie bremsen hintereinander und vor dir, und du fährst nicht mehr durch sie hindurch. Parkende Autos und Autos im Verkehr sehen aus wie dein Auto, sind aber nicht getuned. Polizei und Mehmets Brüder stehen auf der kleinen Karte nicht mehr als Punkte. So musst du selbst auf die Straße achten.
- Manche Lieferungen gehen ins Dorf im Süden der Stadt. Die Straße dorthin führt durch den Wald. Diese Fahrten zahlen dreifach. Sehr weite Fahrten in der Stadt zahlen doppelt.
- Die Schicht endet nicht mehr nur vom Warten. Sie endet bei Zeitende, bei null Respekt, wenn dich Mehmets Brüder fangen oder wenn du 500 Euro erreicht hast.

Spielsprache: Deutsch-Türkçe oder English-Türkçe.

### Versionen

Die erste Fassung habe ich komplett mit Claude AI geschrieben. Man sieht das an der Grafik. Die Stadt besteht aus Würfeln und die Menschen aus Kisten. Die Regeln waren schon fertig.

Die zweite Fassung habe ich danach mit einer KI in Arena optimieren lassen. Die Regeln aus Version 1 bleiben gleich. Geändert wurden Texturen, Schatten, Licht und Formen. Polizei und blauer 5er werden aus einer Funktion gebaut. Dein Auto lädt ein Modell aus einer GLB Datei. Danach bekommen parkende Autos und Autos im Gegenverkehr dieselbe Karosserie in ihrer eigenen Farbe, aber ohne Tuning. Es wird dunkel eingefärbt und bekommt das türkische Kennzeichen. Wenn das Modell nicht lädt, bleibt das eingebaute Auto mit den tiefen Felgen, der Lippe vorn und dem kleinen Spoiler hinten sichtbar. Die Brüder von Mehmet fahren einen gepimpten blauen 5er. Um die Stadt steht ein Wald aus Tannen und runden Bäumen mit einer Hecke davor. Die Grenze der Stadt ist dadurch sichtbar. Die Straße nach Süden führt gerade durch den Wald in ein kleines Dorf mit acht Häusern. Am Ende liegt ein rechteckiger Platz mit einem Brunnen an der Seite. Nach Norden, Osten und Westen führen Straßen durch den Wald zu einem zweiten Dorfmodul. Das Ost Dorf steht weiter draußen als die anderen. Dieses Modul wurde einmal gebaut und dann gedreht und geklont. Es hat eine Einfahrt, eine 90 Grad Kurve, eine Dorfstraße, Häuser und einen kleinen Platz mit Brunnen. Die Lieferungen laufen dort weiter und zahlen dreifach. So wächst die Stadt zu einer kleinen offenen Welt.

### Screenshots

![Spielerauto mit GLB Modell](screenshots/player-car.png)
![Werkstatt Panel](screenshots/workshop-panel.png)
![Dorf im Süden](screenshots/village.png)
![Waldstraße](screenshots/forest-road.png)
![Waldstraße zum Ost Dorf](screenshots/forest-east.png)
![Gegenverkehr](screenshots/traffic.png)
![Kurve zum Dorf im Osten](screenshots/curve-village.png)

### Wie das Spiel aufgebaut ist

Das ganze Spiel steht in einer HTML Datei. Es gibt keine Installation und keinen Build Schritt. Die Stadt ist ein Raster aus vier mal vier Vierteln. Eine Liste mit den Häusern wird für die Kollision benutzt. Eine zentrale Funktion bewegt das Auto und die Figur und prüft die Lieferung, die Polizei, die Brüder von Mehmet und den Anruf von Mama. Der Ton wird im Code erzeugt. Es gibt keine Sounddateien.

## Lizenz

Der Code steht unter der MIT Lizenz. Der vollständige Text steht in der Datei LICENSE. Das Spielerauto ist ein CC0 Modell von Mint. three.js ist eingebettet und steht unter der MIT Lizenz.

Version 1 habe ich mit Claude AI geschrieben. Version 2 habe ich mit einer KI in Arena optimieren lassen.
