# Entwicklernotizen

Diese Datei ist für Entwickler gedacht. Sie listet nur Werkzeuge und Techniken auf, die in den vorhandenen Dateien wirklich benutzt wurden. Werkzeuge, die nur geprüft oder für später vorgemerkt wurden, stehen weiter unten in einer eigenen Liste und sind nicht Teil des Spiels.

Stand ist die Version 2 in `docs/index.html`. Die Version 1 liegt in `docs/version-1-block.html`.

## Was das Spiel im Browser benutzt

| Werkzeug | Wofür | Wo es eingesetzt wird |
|---|---|---|
| HTML, CSS und JavaScript ohne Framework | Die ganze Oberfläche und die ganze Spiellogik | Eine HTML Datei pro Fassung. Es gibt keine Installation und keinen Build Schritt. |
| three.js r128 | Die 3D Szene mit WebGL, Geometrie, Materialien, Licht und Schatten | Version 1 lädt three.js aus dem Netz. Version 2 enthält three.js in der Datei selbst. Der GLTFLoader für r128 ist ebenfalls eingebettet. |
| GLB Modell `player-sedan.glb` | Dein Auto | Ein CC0 Modell mit Diffuse, ORM und Normal Textur in einer Datei. Es liegt in `docs/models/`. Wenn es nicht lädt, bleibt das Auto aus dem Code sichtbar. |
| Canvas 2D und CanvasTexture | Texturen und die kleine Karte | Asphalt, Gehweg, Hauswände, Gras, Markisen, Fleisch am Spieß und die Schilder werden im Code erzeugt. Die Karte oben links wird in jedem Bild neu gemalt. |
| Web Audio API | Alle Töne im Spiel | Engine, Sirene, Hupe, Telefonklingeln und die Musiknoten werden als Schwingungen erzeugt. Es gibt keine Sounddateien. |
| Google Fonts mit Bungee und Rubik | Die Schrift auf dem Startbildschirm und in der Anzeige | Ein Link im Kopf der Datei. Ohne Internet benutzt der Browser eine Ersatzschrift. |
| Tastatur, Maus und Touch im Browser | Die Steuerung | Pfeiltasten und WASD zum Fahren, Space zum Bremsen, E zum Reden und Einsteigen, L für Licht, V für Kamera, R für Auto auf Straße, P für Pause, H für Hupe, M für Ton sowie Knöpfe auf einem Handy. |
| GitHub Pages über den Ordner docs | Das Veröffentlichen des Showcase Projekts | Die Dateien werden als normale Webseiten ausgeliefert. |

### three.js im Detail

Version 1 nutzt einfarbige Materialien und Würfel. Version 2 nutzt zusätzlich `MeshStandardMaterial` mit Werten für Rauheit und Metall. Damit wirken Autolack, Glas, Chrom und Felgen weniger wie Plastik.

Der Renderer in Version 2 nutzt eine Ausgabe in sRGB, die Tonmapperung ACES und weiche Schatten. Die Sonne folgt dem Spieler. Ihre Schattenkarte ist auf den Bereich um den Spieler begrenzt, damit die Schatten in der Nähe scharf bleiben und die Karte klein bleibt.

Beim Start erzeugt der PMREMGenerator eine Umgebung für Spiegelungen. Die kleine Umgebungsszene hat eine Kugel mit einem Canvas Farbverlauf in den Himmelfarben, einen Boden, ein helles Panel als Sonne und einen hellen Block. Lack, Glas und Chrom zeigen diese Umgebung. Der Himmels Shader aus dem Spiel wird für die Umgebung nicht direkt benutzt. Ein ShaderMaterial ohne Encoding Bausteine erzeugt in r128 beim Rendern in die PMREM Umgebung eine schwarze Umgebung. Deshalb nutzt die Umgebung eine Canvas Textur mit MeshBasicMaterial.

Viele gleiche Teile werden mit `InstancedMesh` gezeichnet. Das gilt für Fenster, Bäume, Laternen, Büsche und den Wald. Dadurch bleiben es wenige Zeichenaufrufe, obwohl hunderte Teile in der Stadt stehen.

Polizei und der blaue 5er entstehen aus einer gezeichneten Seitenfläche, die zu einem Körper extrudiert wird. Die Kanten sind abgerundet. Die Räder bestehen aus einem Ring als Reifen, einer Nabe und Speichen. Dieselbe Funktion baut auch das Fallback Auto für den Spieler. Mit der Option Pimp bekommen Autos zusätzlich BMW Nieren aus Ringen, helle Ringe um die Scheinwerfer, eine Frontlippe, einen kleinen Heckspoiler, seitliche Schweller, einen goldenen Streifen, Auspuffrohre auf beiden Seiten und eine dunklere Verglasung. Die Räder sind dann breiter und tiefer und haben Felgen mit vielen Speichen und einer goldenen Kappe. Der Aufbau wird nur leicht abgesenkt. Die Fallback Autos nutzen dieselbe niedrige Limousinenform mit kleineren Rädern. Länge und Breite bleiben je nach Fahrzeug leicht verschieden, die Höhe ist aber gleich aufgebaut. Der blaue 5er der Brüder nutzt den Pimp Stil ohne eigenes Nummernschild.

Dein Auto lädt zusätzlich das Modell `docs/models/player-sedan.glb`. Das Modell wird auf 1,92 Breite, 1,42 Höhe und 4,5 Länge skaliert, auf den Boden gesetzt und dunkel eingefärbt. Die Rauheit wird auf 0,34 gesetzt und die Umgebungsstärke auf 1,15. Das Nummernschild 34 ALI 034 wird als eigene Fläche hinten an das Modell gesetzt. Eine Flagge gibt es nicht mehr. Die Räder gehören zu der einen Mesh Fläche des Modells und drehen sich nicht einzeln. Wenn das Modell nicht lädt, zum Beispiel aus einer lokalen Datei ohne Server, bleibt das Fallback Auto aus dem Code sichtbar. Beim Klauen wird das sichtbare Auto physisch getauscht: Die Gruppe des geklauten Autos wird zum Spielerwagen und die bisherige Gruppe wird am alten Platz geparkt. Das eigene Auto ist dabei ein eigenes Ride Objekt. So fährt man genau das Auto, das vorher geparkt war. Die Lackfunktion färbt nur die als Autolack markierten Flächen des gerade aktiven Autos. Nach dem Laden bekommen auch die parkenden Autos und die Autos im Gegenverkehr denselben GLB Korpus in ihrer eigenen Farbe. Sie bekommen keine Tuningteile. Nur der blaue 5er der Brüder bleibt ausgenommen.

Die Figuren sind primitive Körper mit Drehpunkten. Die Hüften und Schultern sind Gruppen. Beim Laufen werden ihre Winkel verändert. Der Himmel ist eine Kugel mit einem eigenen kleinen Shader für den Farbverlauf.

### Eigene Spiellogik statt Physik Engine

Es wird keine Physik Engine benutzt. Die Kollision ist einfach gehalten und auf das Spiel abgestimmt.

Die Häuser stehen in einer Liste. Für die Bewegung wird geprüft, ob die neue Position in der Nähe eines Hauses liegt. Die Stadt hat außerdem eine feste Grenze. Die Fahrzeuge fahren mit Tempo und Winkel. Es gibt keine Reifenphysik und keine Verformung nach einem Aufprall.

Die Polizei und die Brüder von Mehmet fahren über ein Raster aus Kreuzungen. Jedes Viertel ist 36 Einheiten breit. Ist der Weg zum Spieler frei, fahren sie direkt. Sonst wählen sie die nächste Kreuzung in Richtung des Spielers. Aktive Absperrungen werden umfahren.

Vierzehn Autos fahren als Gegenverkehr auf einem eigenen Straßennetz. Das Netz hat Knoten im Abstand von 36 Einheiten von minus 72 bis 72 und zusätzliche Außenknoten an den Waldstraßen. Die Autos fahren mit einem Seitenversatz von 2,3 Einheiten auf der rechten Seite, wählen an Kreuzungen zufällig ein Ziel ohne sofort zurückzufahren und bremsen vor dem Spieler, vor der Figur, vor parkenden Autos, vor Polizei und vor dem blauen 5er. Sie bauen ihre Geschwindigkeit weich auf und bremsen weich ab. Kommen sich zwei Verkehrsautos trotzdem zu nahe, schiebt eine letzte Trennung sie wieder auseinander. Der Spieler stößt an Verkehrsautos und an parkenden Autos an. Sie suchen sich kein bestimmtes Ziel und fahren nicht durch eine eigene Wegfindung.

Zu Fuß gibt es Gespräche mit anderen Figuren. Fußgänger haben eine Gesprächsart und eine Abklingzeit. Die Taste E löst je nach Art einen Spruch, einen Warnhinweis oder drei Respektpunkte aus. Am Dönerladen steht eine Figur vom Döner Mann und ein Kunde davor. Ein Gespräch gibt dort fünf Sekunden Turbo und hat dreißig Sekunden Abklingzeit. An der Bäckerei steht eine Figur vom Bäcker mit einem Brot. Ein Gespräch gibt zwei Respektpunkte und fünf Sekunden mehr Zeit, ebenfalls mit Abklingzeit. Wer zu Fuß unterwegs ist, schiebt die Fußgänger nicht mehr zur Seite. Sie werden nur vom Auto zur Seite gedrängt.

Die Welt endet nicht mehr am Stadtrand. Straßen führen in alle vier Richtungen durch Lücken im Wald. Nach Norden, Osten und Westen wurde derselbe Straßenbau geklont. Diese Straßen führen ins zweite Dorfmodul. Das Ost Dorf steht weiter draußen. Sein Ursprung liegt bei 160 statt bei 128 und seine Waldstraße ist länger. Der östlichste Lieferpunkt liegt bei X 182. Nach Süden führt die Straße gerade durch das erste Dorf. Die runde weiße Platte in der Straße wurde entfernt. Es gibt keinen Kreisverkehr. Am Ende liegt ein rechteckiger Platz und der Brunnen steht seitlich auf diesem Platz. Das Dorf hat acht Häuser mit Giebeldächern, eigene Bäume und eine eigene Waldkante mit Hecke. Die Fahrgrenzen liegen bei 205 in alle Richtungen. Die Kamera wird bis 208 begrenzt. Die Knoten für die Verfolger lassen bis 205 zu, damit Polizei und Brüder den Spieler auch dort verfolgen können. Die kleine Karte nutzt für beide Achsen denselben Maßstab von 0,48 und zeichnet die Straßen als Kreuz und alle Dörfer als Blöcke ein. Polizei und der blaue 5er werden auf der kleinen Karte nicht mehr als Punkte gezeigt. Das zweite Dorf ist ein Modul. Es wird einmal gebaut und dann nach Norden, Osten und Westen geklont und gedreht. Zum Modul gehören Einfahrt, eine flache 90 Grad Kurve als Ringstück, eine Dorfstraße, sechs Häuser, ein Platz mit Brunnen, Bäume und Lampen. Die Hauswände, die Brunnenkollision und die Lieferpunkte werden mit der Drehung berechnet und in die globalen Listen eingetragen. Die Baumwände an den Waldstraßen stehen jetzt bei 202. Außerhalb der Stadt werden Grasflächen zwischen den Straßen und Dörfern zusätzlich mit Bäumen und Büschen gestreut. Straßen, das Süddorf und die drei geklonten Dörfer bleiben als Freiflächen frei. Die gestreuten Bäume bekommen eine kleine Kollision am Stamm. Der Brunnen hat eine runde Kollision statt einer quadratischen Mauer. Die Bewegung wird nach Achsen getrennt geprüft, damit Fahrzeuge an Mauern entlang gleiten können und an Ecken nicht hängen bleiben. Wer schon in einer Kollision steckt, kann wieder herausfahren. Die Dorfhäuser stehen auf einem Fundament aus Beton und sind fest mit dem Boden verbunden.

Die Kamera folgt dem Fahrer mit Dämpfung statt starr. Ihr Zielpunkt wird ebenfalls gedämpft bewegt. Bei Tempo öffnet sich das Sichtfeld von 58 bis zu etwa 70. Die Taste V wechselt zwischen normaler Kamera, tiefer Sportkamera und weiter Kamera. Space bremst stark. L schaltet einen Scheinwerfer vor dem Auto ein oder aus. R setzt das Auto auf die nächste Straße aus einer Liste aller Straßenabschnitte. P hält das Spiel an. Die kleinen Knöpfe oben rechts schalten Licht, Kamera und Straßenreset auch auf einem Handy.

Die Werkstatt Murat ist ein Haus mit Garage und Werkstattteil. Sie steht vom Straßenrand zurückgesetzt auf dem Stadtgrundstück bei 54, minus 18. Das Schild steht an der Einfahrt bei 44, minus 24. Die Straße liegt bei X 36. Von dort führt eine helle Einfahrt nach Osten zur offenen Front der Garage bei X 50. Das Auto fährt durch die Öffnung auf den gelb markierten Serviceplatz bei 57, minus 18. Murat steht in der Garage. Die Frontmauern, Seitenwände, Rückwand und die Trennwand zum Hausteil sind eigene rechteckige Hindernisse. Die Öffnung bleibt frei. Das Garagendach wird unsichtbar, sobald das Auto in der Garage steht. So bleibt der Blick auf Auto und Serviceplatz frei. Wer angehalten auf dem Serviceplatz steht, sieht ein Panel. Reparieren kostet 20 und setzt Auto auf 100 Prozent. Motor tunen kostet 60 und erhöht Tuning um 6 bis höchstens 18. Lackieren kostet 15, wählt eine neue Farbe und beendet eine Verfolgung. Kollisionen über Tempo 8 ziehen Schaden ab. Die Höchstgeschwindigkeit ist die Grundgeschwindigkeit plus Tuning, multipliziert mit 0,4 plus Auto Prozent mal 0,006. Unter 40 Prozent steigt Rauch aus der Haube auf. Die Anzeige Auto und Tuning steht oben rechts in der Kopfzeile. Die kleine Karte zeigt die Werkstatt als blauen Punkt. Jedes Auto speichert seinen eigenen Zustand in Prozent. Beim Einsteigen wird der Zustand dieses Autos übernommen und beim Aussteigen bleibt er in diesem Auto gespeichert. Bei 0 Prozent gibt es keinen Antrieb mehr. Das Auto rollt nur noch aus und bleibt stehen. Die Reparatur schreibt den vollen Zustand auch in das aktive Auto.

Geliefert wird in der Stadt, zu weit entfernten Stadtzielen und in das Dorf. Die Bezahlung nutzt einen einfachen Multiplikator: Das Dorf zahlt dreifach. Ein Stadtziel ab 75 Einheiten Entfernung vom Laden zahlt doppelt. Sonst wird einfach gezahlt. Die Zeit wächst mit dem Multiplikator. Gezählt werden die Lieferungen und der verdiente Betrag der Schicht. Die Schicht endet automatisch bei Zeitende, bei null Respekt, beim Fangen und beim Erreichen von 500 Euro. Warten beendet die Schicht nicht mehr von allein.

## Wie die Versionen entstanden sind

### Version 1

Die erste Fassung wurde von Volkan zusammen mit Claude AI komplett in einer HTML Datei geschrieben. Das Aussehen ist bewusst einfach: Würfel für die Stadt, einfarbige Materialien und einfache Figuren. Die Regeln, die Texte und die Steuerung sind in dieser Fassung entstanden.

### Version 2

Die zweite Fassung wurde danach mit Hilfe einer KI in Arena optimiert. Gearbeitet wurde an der Darstellung. Die Spiellogik, die Missionen, die Preise, die Strafen und die Texte wurden aus Version 1 übernommen.

Für Version 2 wurde die Datei der Version 1 in definierten Blöcken geändert. Ein Python Skript hat die Blöcke ausgetauscht und geprüft, ob jede Stelle genau einmal vorkommt. Das Skript ist ein Werkzeug für die Entstehung der Datei. Es wird für das Spielen nicht gebraucht und ist nicht Teil der ausgelieferten Webseite.

Geändert wurden unter anderem die Texturen, die Schatten, die Autos, die Figuren, der Himmel und die Fenster. Dazu kamen der Wald um die Stadt und die Korrekturen bei den Sammelitems, bei der Dauer der Absperrung und bei der Kamera am Stadtrand. Dazu kommen Gespräche mit Fußgängern und festen Figuren am Laden und an der Bäckerei sowie der Pimp Stil für dein Auto und den blauen 5er, die Werkstatt Murat mit Schaden und Tuning und das geklonte Dorfmodul mit Kurve in Norden, Osten und Westen, der Gegenverkehr mit vierzehn Autos, die dichtere Waldstreuung außerhalb der Stadt, das weiter draußen stehende Ost Dorf und der eigene Prozentzustand pro Auto.

## Werkzeuge für Entwicklung und Tests

Diese Werkzeuge laufen nicht im Spiel. Sie wurden nur beim Bauen und Prüfen benutzt.

1. Python wurde benutzt, um die Version 2 aus der Version 1 zu erzeugen und gezielte Änderungen einzubauen.
2. Node wurde benutzt, um die Syntax des Spielcodes zu prüfen, ohne den Fehlerfall erst im Browser zu suchen.
3. Playwright mit Python und Chromium im Kopfmodus wurde benutzt, um das Spiel automatisch zu öffnen. Getestet wurden der Start, das Fahren, das Aussteigen zu Fuß, die Ausgabe von Fehlern in der Browserkonsole, die Polizei, die Absperrung, die Sammelitems und der Wald am Stadtrand. Dazu kamen das Laden des GLB Modells über einen lokalen Server, die PMREM Spiegelung, die Tasten Space, L, V, R und P, die drei Kameraansichten, die Werkstatt mit Panel, Schaden und Rauch, den physischen Autowechsel beim Klauen und die dreifache Zahlung für Lieferungen in alle neuen Dörfer. Dazu wurden ein Auto bei 0 Prozent, ein geklautes Auto mit eigenem Zustand, die GLB Karosserie bei parkenden Autos und die Bewegung der Autos im Gegenverkehr, der Abstand beim Anhalten hinter einem anderen Auto und hinter dem Spieler, ein Anstoß des Spielers an ein stehendes Verkehrsauto, der Ost Lieferpunkt bei X 182 und die Freiflächen der Waldstreuung geprüft. Bilder aus diesen Tests dienten zur Kontrolle der Grafik.

Die Tests im Kopfmodus laufen mit einer Softwaregrafik. Sie sind deshalb langsamer als ein echtes Gerät mit Grafikkarte. Langsame Bewegung in diesen Tests ist kein Fehler im Spiel.

## Projektstruktur

```text
README.md                  Deutsche Hauptdatei
README.en.md               Englische Fassung
README.tr.md               Türkische Fassung
developer.md               Diese Datei
LICENSE                    MIT Lizenz
gtaali.jpeg                Bild im Repository
docs/
  index.html               Version 2, spielbar
  version-1-block.html     Version 1, Blockfassung
  models/
    player-sedan.glb     Dein Auto, CC0 Modell
screenshots/
  player-car.png           Spielerauto mit GLB Modell
  workshop-panel.png       Panel in der Werkstatt
  village.png              Dorf im Süden
  forest-road.png          Waldstraße
  forest-east.png          Waldstraße zum Ost Dorf
  curve-village.png        Kurve zum Ost Dorf
  traffic.png              Gegenverkehr in der Stadt
```

Im Spiel gibt es keine externen Bilder oder Töne. Die Texturen und Töne im Code entstehen selbst. Der Ordner `screenshots` enthält nur Bilder für die Dokumentation. Das Automodell liegt in `docs/models/`. Das Bild `gtaali.jpeg` liegt im Hauptordner des Repository.

## Nur geprüft oder vorgemerkt, aber nicht benutzt

Diese Werkzeuge wurden besprochen und für mögliche spätere Schritte geprüft. Sie stecken nicht in den vorhandenen Dateien.

1. Blender und Blender MCP wurden für ein eigenes Automodell geprüft, aber nicht benutzt. Das Spielerauto ist ein fertiges CC0 Modell aus einer GLB Datei.
2. Poly Haven und ambientCG wurden als Quellen für echte Foto Texturen geprüft. Zur Zeit werden die Texturen im Code erzeugt. Es wurden keine Texturen von dort heruntergeladen.
3. Kenney und Quaternius wurden als Quellen für fertige Low Poly Modelle geprüft. Es wurden keine Modelle von dort eingebaut.
4. Meshy und Tripo wurden als Werkzeuge für Modelle aus Text geprüft. Meshy verlangt im Gratis Plan eine Nennung im Spiel. Tripo ist im Gratis Plan nicht kommerziell. Darum wurden keine Modelle von dort verwendet.
5. Mixamo wurde für mögliche Animationen einer menschlichen Figur geprüft. Verwendet wird zur Zeit der einfache Körper mit Drehpunkten aus dem Code.
6. Eine Physik Engine, ein Bundler und ein Backend wurden nicht benutzt. Das Spiel ist eine statische Datei ohne Konto und ohne Datenbank.

Wenn später ein Modell oder eine Textur von außen dazukommt, sollte die Quelle zusammen mit der Lizenz in dieser Datei ergänzt werden.

## Hinweise für Änderungen

1. In Version 2 steht three.js als langer eingebetteter Block am Anfang der Datei. Dieser Block sollte nicht geändert werden. Der Spielcode steht in der zweiten `<script>` Sektion dahinter.
2. Die Hilfsfunktionen für Materialien, Texturen, Boxen, Zylinder, Kugeln und instanzierte Teile stehen am Anfang des Spielcodes. Die gemeinsamen Funktionen für Autos und Figuren stehen weiter unten.
3. Die Regeln stehen in den Funktionen für den Spielablauf, die Fahrt der Verfolger, die Polizei, die Brüder von Mehmet, das Ein und Aussteigen und die Absperrungen.
4. Nach einer Änderung sollte das Spiel im Browser geöffnet werden. Geprüft werden sollten der Start, das Fahren zu Fuß und im Auto, eine Lieferung, die Polizei und der Stadtrand mit dem Wald.
5. Neue Dateien von außen sollten klein bleiben, damit das Spiel auch auf einem Handy schnell lädt. Texturen sollten für das Web klein gewählt werden.

## Lizenzen der benutzten Teile

Das Projekt steht unter der MIT Lizenz. Der vollständige Text steht in der Datei LICENSE.

three.js steht unter der MIT Lizenz. In Version 2 ist der Lizenzvermerk von three.js im eingebetteten Block enthalten. In Version 1 wird three.js über ein CDN geladen.

Die Schriften Bungee und Rubik werden über Google Fonts geladen. Es liegen keine Schriftdateien im Repository. Ohne Internet greift der Browser auf Ersatzschriften zurück.

Das Spielerauto ist das Modell 1980s Boxy Sedan von Mint. Die Datei `docs/models/player-sedan.glb` steht unter CC0 1.0. Eine Namensnennung ist nicht nötig. Quelle: https://mint.gg/free-3d-models/1980s-boxy-sedan. Texturen und Töne im restlichen Spiel erzeugt der Code selbst.
