# GTA(li): GT for ALI
> learning game technics

**Bruder, mach klar**

![GTA 6 ALI](gtaali.jpeg)

[Deutsch](#deutsch) | [English](README.en.md) | [Türkçe](README.tr.md)

> Boss Mehmet: „Du schuldest mir Geld, lan!“ Blauer 5er im Anflug.

Start: `docs/index.html` im Browser öffnen (Version 2). Die Blockfassung liegt in `docs/version-1-block.html`. Version 2 braucht für three.js kein Internet, weil three.js in der Datei steckt. Version 1 lädt three.js aus dem Netz.

| Taste / Key / Tuş | Aktion / Action / İşlem |
|---|---|
| ↑ ↓ ← → / WASD | Fahren / Drive / Sür |
| E | Aussteigen, einsteigen, klauen / Get out, get in, steal / İn, bin, çal |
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
- Am Rand der Stadt endet die Straße am Wald. Dahinter geht es nicht weiter.
- Die Absperrung der Polizei bleibt jetzt länger stehen. Die Polizei fährt darum herum statt hindurch.

Spielsprache: Deutsch-Türkçe oder English-Türkçe.

### Versionen

Die erste Fassung habe ich komplett mit Claude AI geschrieben. Man sieht das an der Grafik. Die Stadt besteht aus Würfeln und die Menschen aus Kisten. Die Regeln waren schon fertig.

Die zweite Fassung habe ich danach mit einer KI in Arena optimieren lassen. Die Regeln aus Version 1 bleiben gleich. Geändert wurden Texturen, Schatten, Licht und Formen. Alle Autos werden jetzt aus einer Funktion gebaut. Um die Stadt steht ein Wald aus Tannen und runden Bäumen mit einer Hecke davor. Die Grenze der Stadt ist dadurch sichtbar.

### Wie das Spiel aufgebaut ist

Das ganze Spiel steht in einer HTML Datei. Es gibt keine Installation und keinen Build Schritt. Die Stadt ist ein Raster aus vier mal vier Vierteln. Eine Liste mit den Häusern wird für die Kollision benutzt. Eine zentrale Funktion bewegt das Auto und die Figur und prüft die Lieferung, die Polizei, die Brüder von Mehmet und den Anruf von Mama. Der Ton wird im Code erzeugt. Es gibt keine Sounddateien.

## Lizenz

Der Code steht unter der MIT Lizenz. Der vollständige Text steht in der Datei LICENSE.

Version 1 habe ich mit Claude AI geschrieben. Version 2 habe ich mit einer KI in Arena optimieren lassen.


- openworld added
