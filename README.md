# GTA(li): GT for ALI

Bruder, mach klar ist ein kleines 3D Spiel für den Browser. Der Spieler startet mit 38,21 Euro und einem alten 3er und liefert Döner aus. Mehmet wartet auf sein Geld. Mama ruft an und braucht Brot. Dazwischen stehen Oma und Opa am Fenster und passen auf.

Dieses Repository ist ein Showcase Projekt. Es ist kein kommerzielles Spiel und kein Produkt aus einem großen Studio. Ich habe es gebaut, um eine Spielidee in Code umzusetzen und zu zeigen, wie ein kleines Spiel in wenigen Dateien entstehen kann. Der Code ist offen und kann gelesen, kopiert und geändert werden.

## Die zwei Fassungen

### Version 1: die Blockfassung

Die erste Fassung habe ich komplett mit Claude AI geschrieben. Sie liegt im Ordner docs und heißt `version-1-block.html`. Alles steckt in einer einzigen HTML Datei. three.js wird dabei aus dem Netz geladen.

In dieser Fassung besteht die Stadt aus Würfeln und Quadern. Die Häuser sind einfache Körper mit Fenstern als kleine Platten. Die Bäume sind Würfel. Die Menschen bestehen aus Kisten. Die parkenden Autos sind zwei Kisten übereinander. Das Auto des Spielers war schon als geformte Karosserie gebaut.

Die Optik war mir am Anfang nicht wichtig. Die Regeln sollten zuerst funktionieren: fahren, anhalten, liefern, aussteigen, Autos klauen, vor der Polizei fliehen und Respekt sammeln. Alle diese Regeln stehen schon in der ersten Fassung. Die Blockfassung war fertig geschrieben und spielbar, bevor die zweite Fassung entstand.

### Version 2: die optimierte Fassung

Danach habe ich die erste Fassung einer künstlichen Intelligenz in Arena gegeben. Die Aufgabe war einfach: Die Spiellogik bleibt gleich und nur die Darstellung wird verbessert.

Die Regeln wurden nicht geändert. Die Missionen, die Texte, die Preise, die Strafen und die Steuerung kommen aus der ersten Fassung. Geändert wurden nur Texturen, Licht, Schatten und Formen.

Die Straßen haben jetzt eine Asphalttextur mit kleinen Rissen und Punkten. Die Gehwege haben Platten mit Fugen. Die Hauswände haben eine ruhige Oberfläche mit leichten Flecken und einer dunkleren Zone am Boden. Diese Bilder werden beim Start im Code auf eine Zeichenfläche gemalt. Das Spiel braucht dafür keine Bilddateien.

Die Sonne wirft jetzt Schatten auf Straßen und Höfe. Sie folgt dem Spieler, damit die Schatten in der Nähe scharf bleiben. Der Himmel hat einen Farbverlauf vom warmen Horizont zum Blau oben. Wolken stehen über der Stadt und ziehen langsam weiter.

Alle Autos werden jetzt von einer gemeinsamen Funktion gebaut. Die Karosserie entsteht aus einer gezeichneten Seitenfläche. Die Kanten sind abgerundet. Dazu kommen Scheiben, Stoßstangen, Scheinwerfer, Rücklichter, Spiegel, Auspuff und ein Nummernschild. Die Räder bestehen aus einem Ring als Reifen, einer glänzenden Nabe und Speichen. Dein Auto, die parkenden Autos, die Polizei und der blaue 5er nutzen dieselbe Funktion mit anderen Farben und anderen Größen.

Die Bäume sind jetzt Kugeln auf Stämmen. Aus der Nähe sehen sie aus wie runde Kronen. Die Menschen bestehen aus einem Zylinder als Körper, einer Kugel als Kopf und Armen und Beinen an Drehpunkten. Beim Laufen schwingen die Arme und Beine. Oma und Opa stehen als kleine Figuren in ihren Fenstern.

Die Fenster haben jetzt Rahmen und Glas. Manche Fenster leuchten warm. Einige Häuser haben Markisen und kleine Läden im Erdgeschoss. Der Dönerladen hat eine Theke, eine helle Rückwand und einen Spieß, der sich dreht.

Die zweite Fassung ist immer noch ein kleines Spiel mit einfachen Formen. Es gibt keine echten Fotomodelle und keine heruntergeladenen Texturen. Der Unterschied zur ersten Fassung ist vor allem die Mischung aus Texturen, Schatten und runden Formen.

## Wie der Code aufgebaut ist

Das Spiel steht in einer HTML Datei pro Fassung. Es gibt keinen Build Schritt und keine Installation. Der Browser öffnet die Datei und führt den Code aus.

Oben in der Datei stehen HTML und CSS für den Startbildschirm, die Anzeige oben und die Knöpfe auf dem Handy. Darunter kommt three.js. In der ersten Fassung wird three.js aus dem Netz geladen. In der zweiten Fassung ist three.js in der Datei selbst enthalten. Darunter steht der gesamte Spielcode.

### Die Stadt

Die Stadt ist ein Raster aus vier mal vier Vierteln. Die Straßen laufen zwischen den Vierteln. In jedem Viertel stehen vier Häuser auf einem Gehweg aus Steinplatten.

Die Positionen der Häuser werden in einer Liste gespeichert. Diese Liste wird für die Kollision benutzt. Wenn das Auto oder die Figur gegen ein Haus fährt, stoppt die Bewegung. Weil die Liste getrennt von der Grafik existiert, kann die Darstellung geändert werden, ohne dass sich Straßen oder Fahrwege ändern.

Die Fenster werden gesammelt und erst danach gezeichnet. Dadurch entstehen hunderte Fenster mit wenigen Schritten. Die Straßenlaternen, Bäume, Bordsteine und Markierungen werden ähnlich aufgebaut.

### Autos und Menschen

Die Autos der zweiten Fassung entstehen aus einer Funktion. Die Funktion bekommt eine Farbe, eine Länge und eine Breite. Sie baut die Karosserie, die Scheiben, das Dach, die Räder und die Lichter. Am Ende gibt sie die Teile zurück, die beim Klauen neu eingefärbt werden dürfen.

Die Menschen entstehen aus einer anderen Funktion. Diese Funktion baut einen Körper, einen Kopf, Haare, zwei Arme und zwei Beine. Die Arme und Beine sind Gruppen mit einem Drehpunkt. Im Spielablauf werden ihre Winkel beim Laufen verändert.

Die Fußgänger auf der Straße bewegen sich nur auf einer Linie. Sie drehen sich in ihre Laufrichtung und schwingen mit Armen und Beinen. Die Figur des Spielers nutzt dieselbe Bauweise und bekommt zusätzlich eine Kappe und ein Stück Brot unter dem Arm.

### Der Spielablauf

Eine zentrale Funktion läuft bei jedem Bild. Sie zählt die Zeit herunter. Sie bewegt das Auto oder die Figur. Sie prüft die Wände und die Ränder der Stadt. Sie sammelt Nazar und Çay ein. Sie prüft die Lieferung, den Anruf von Mama, die Polizei und die Brüder von Mehmet.

Die Polizei und die Brüder fahren zu Kreuzungen in der Nähe der Straßen. Von dort wählen sie die nächste Kreuzung in Richtung des Spielers. Sie fahren nicht durch Häuser. Auf freier Strecke abseits der Straßen können sie dir direkt folgen.

Der Ton wird im Code erzeugt. Es gibt keine Sounddateien. Die Engine, die Sirene, die Hupe und die Musik entstehen mit Schwingungen im Web Audio Teil des Browsers.

Die kleine Karte oben links wird auf einer zweidimensionalen Zeichenfläche gemalt. Sie zeigt die Viertel, den Dönerladen, die Bäckerei, die Polizei, den blauen 5er und deine eigene Position.

## So spielst du

Auf dem Startbildschirm wählst du die Sprache. Das Spiel spricht Deutsch mit Türkisch gemischt oder Englisch mit Türkisch gemischt. Diese Mischung ist Teil des Spiels.

1. Fahren und laufen geht mit den Pfeiltasten oder mit W, A, S und D.
2. Die Taste E lässt dich aussteigen und wieder einsteigen.
3. Zu Fuß kannst du mit der Taste E ein parkendes Auto klauen oder in dein eigenes Auto einsteigen.
4. Die Taste H ist die Hupe.
5. Die Taste M schaltet den Ton an und aus.
6. Auf einem Handy benutzt du die Knöpfe unten am Bildschirm.

### Das Ziel

Du hast am Anfang 120 Sekunden und 50 Punkte auf der Respektanzeige. Die Lieferung läuft immer gleich ab.

1. Fahre zum Dönerladen und halte an. Warte, bis die Bestellung fertig ist.
2. Fahre zum gelben Licht und halte dort an.
3. Für eine Lieferung gibt es Geld und zwanzig Sekunden mehr Zeit. Bei hohem Respekt gibt es fünf Euro extra.
4. Die Zeit läuft weiter. Wenn die Zeit zu Ende ist oder die Respektanzeige auf null fällt, ist das Spiel vorbei.

### Die Regeln

Fremde Autos zu klauen kostet Respekt und ruft die Polizei. Den blauen 5er von Mehmet zu klauen kostet 100 Euro. Wenn du vor dem Fenster von Oma oder Opa stehen bleibst, rufen sie die Polizei. Die Polizei nimmt dir beim Fangen 20 Euro ab.

Wenn du eine Person anfährst, wird die Stelle für kurze Zeit durch eine Absperrung gesperrt. Das kostet acht Respektpunkte. Beim zweiten Mal jagt dich danach die Polizei.

Wenn dein Geld unter null fällt, kommen die Brüder von Mehmet im blauen 5er. Sie verfolgen dich. Wenn sie dich erwischen, ist das Spiel vorbei.

Mama ruft immer wieder an und braucht Brot von der Bäckerei. Holst du das Brot rechtzeitig, gibt es mehr Respekt und mehr Zeit. Vergisst du es, verlierst du zwanzig Respektpunkte.

Ein Nazar Boncuğu gibt dir fünf Respektpunkte. Ein Çay gibt dir für fünf Sekunden mehr Tempo. Die Polizei verlierst du, wenn du lange genug flüchtest und Abstand bekommst.

## Das Spiel starten

1. Lade das Repository herunter oder öffne die Datei direkt im Repository.
2. Öffne im Browser die Datei `docs/index.html` für die zweite Fassung.
3. Die erste Fassung liegt in `docs/version-1-block.html`.
4. Wähle eine Sprache und drücke auf den Startknopf.

Die zweite Fassung braucht keine Installation. Die Schrift wird aus dem Netz geladen, wenn eine Verbindung besteht. Ohne Verbindung spielt das Spiel trotzdem mit einer Ersatzschrift. Die erste Fassung braucht eine Internetverbindung, weil three.js von außen geladen wird.

Wenn der Ordner docs auf GitHub Pages gestellt wird, startet das Spiel über den Browser wie jede andere Webseite.

## English

Bruder, mach klar is a small 3D game in the browser. You start with 38.21 euros and an old 3 series car. You deliver döner, earn money and try to stay out of trouble.

This is a showcase project. Version 1 was written completely by me together with Claude AI. The city was made from blocks. Version 2 was optimized later with help from an AI in Arena. The rules stayed the same. Only textures, light, shadows and shapes changed.

1. Drive and walk with the arrow keys or with W, A, S and D.
2. Press E to get out, get in and steal a parked car on foot.
3. Press H for the horn. Press M to turn the sound on or off.
4. On a phone use the buttons at the bottom of the screen.

Stop at the döner shop and wait for the order. Then drive to the yellow light and stop there. Stealing cars brings the police. Parking under the window of Oma or Opa brings the police too. If your money falls below zero the brothers of Mehmet come after you in a blue car. If they catch you the game is over.

Mum calls from time to time and wants bread from the bakery. Nazar gives respect. Çay gives turbo for five seconds.

## Türkçe

Bruder, mach klar tarayıcıda çalışan küçük bir üç boyutlu oyundur. Oyuncu 38,21 euro ile başlar ve eski bir 3 serisi ile döner dağıtır.

Bu bir tanıtım projesidir. Birinci sürüm tamamen Claude AI ile birlikte yazıldı. Şehir kutulardan oluşuyordu. İkinci sürüm daha sonra Arena içinde bir yapay zeka yardımı ile iyileştirildi. Kurallar aynı kaldı. Yalnızca dokular, ışık, gölgeler ve şekiller değişti.

1. Sürmek ve yürümek için ok tuşları ya da W, A, S ve D tuşları kullanılır.
2. Arabadan inmek, arabaya binmek ve araba çalmak için E tuşuna basılır.
3. Korna H tuşundadır. Ses M tuşu ile açılır ve kapanır.
4. Telefonda ekranın altındaki düğmeler kullanılır.

Döner dükkanda durulur ve sipariş beklenir. Sonra sarı ışığa gidilir ve orada durulur. Araba çalmak polisi çağırır. Oma'nın ya da Opa'nın penceresinin önünde durmak da polisi çağırır. Para eksiye düşerse Mehmet'in kardeşleri mavi arabayla peşine düşer. Yakalarlarsa oyun biter.

Anne arada sırada arar ve fırından ekmek ister. Nazar saygı verir. Çay beş saniye turbo verir.

## Lizenz und Mitmachen

Der Code steht unter der MIT Lizenz. Jeder darf den Code kopieren, ändern und weitergeben. Der vollständige Text steht in der Datei LICENSE.

Fehler und Ideen können im Repository gemeldet werden. Änderungen am Code sind als Beitrag möglich. Wer Texturen oder Modelle ergänzt, sollte die Quelle und die Lizenz der Dateien in der README oder in einer eigenen Datei festhalten.

Die erste Fassung entstand bei mir mit Claude AI. Die zweite Fassung ist eine Optimierung mit einer künstlichen Intelligenz in Arena. Das Spiel bleibt absichtlich klein.
