Die Sektion "Infos & News" dient als Sammlung relevanter Informationen rund um Studium und Lehre an der FH Burgenland. Zu finden sind alle relevanten Code Elemente für diesen Teil im Ordner fh-app/www/news.
Die Seite verfügt über eine horizontale Navigation, die in der Datei news.html zu finden ist. Die Navigation besteht aus 4 Teilen, die die jeweiligen Unterseiten markieren:
* News
* Öffnungszeiten
* Leitfäden
* ÖH

## News
Der ursprüngliche Plan war, auf dieser Seite verschiedene Facebook Seiten, die im Zusammenhang mit der FH Burgenland stehen, zu integrieren. Auch der monatliche Newsletter der FH Burgenland sollte hier einen Platz finden.
Die Umsetzung dieser Vorhaben hat sich schlussendlich als komplizierter als vorerst angenommen gestaltet. Im Moment ist lediglich die Facebook Seite der FH Burgenland mittels iframe eingebunden. Alle aktuellen Postings werden so automatisch in der App angezeigt.
In weiterer Folge sollte hier ein Weg gefunden werden, wie mehrere Nachrichten-Quellen rund um die FH einzubinden. 

## Öffnungszeiten
Die Seite Öffnungszeiten dient der Übersicht über aktuelle Öffnungszeiten an den Studienzentren Eisenstadt und Pinkafeld. Damit der Code dieser Seite übersichtlich bleibt, wurde er mittels JavaScript dynamisch gestaltet. In der Datei oeffnungszeiten.csv sind die aktuellen Öffnungszeiten hinterlegt. 

In news.html ist ersichtlich, dass die Öffnungszeiten in einer Tabelle dargestellt werden. Das zugehörige JS file (opentime.js) bereitet die Daten aus der oeffnungszeiten.csv Datei entsprechend auf.

Sollten sich die Öffnungszeiten in Zukunft ändern, muss dies in der Datei oeffnungszeiten.csv vermerkt werden. Die Änderungen werden automatisch übernommen und dargestellt.  

## Leitfäden
Die Idee der Integration der Leitfäden ist in Zusammenarbeit mit dem Masterstudiengang BPM entstanden. Im Rahmen einer Lehrveranstaltung wurden dort wichtige Prozesse der FH Burgenland grafisch aufbereitet. So sollen sich neue Studierende schnell zurechtfinden und über Abläufe an der FH informieren können. Die Dateien wurden uns von Silke Palkovits-Rauter, Studiengangsleiterin des Masterstudiums Business Process Engineering & Management (BPM) zur Verfügung gestellt. 

Insgesamt gibt es sechs einzelne Leitfäden, die auf dieser Unterseite dargestellt werden.
* Der 1. Tag an der FH
* Ablauf einer Lehrveranstaltung
* Benotung
* Anrechnung von Lehrveranstaltungen
* Studienabschluss
* Alumni Botschafter
Mit einem Klick auf den jeweiligen Butten wird das dazugehörige Bild aufgerufen. Das macht die `function changeImage` möglich, die jedem `<button>` als onclick Element zugewiesen wurde. In news.js ist definiert, wie die `function changeImage` aufgebaut ist. 

Unterhalb der sechs Buttons werden die jeweiligen Bilder angezeigt. Mit jedem Button ist ein anderes Bild verknüpf, das durch den Klick aufgerufen wird. So ist die Navigation für den User so einfach wie möglich gestaltet und er muss nicht zwischen verschiedenen Seiten hin und her springen. Für den User ändert sich nur der Bildteil - die Navigation (Buttons und horizontales Menü) bleibt bestehen. 

## ÖH
Informationen rund um die ÖH der FH Burgenland waren bereits Teil der [[FH App 1.0|Die FH App 1.0]]. Da die ÖH als Vertretung aller Studierenden einen relevanten Teil des Studiums an der FH Burgenland darstellt, hat sich das MIMK-2016-Team dazu entschieden auch in der neuen Version der FH App diese Infos unterzubringen. 

Die Informationen zu den gewählten Hochschul-, Studien- und Jahrgangsvertretern wurden der Website der ÖH FH Burgenland entnommen und mit Stand Januar 2018 in die aktuelle FH App eingebunden. Die Seite funktioniert genau so, wie das oben bereits bei den Öffnungszeiten geschildert wurde. In der Datei oeh.csv sind die aktuellen Daten hinterlegt, die über openOEH.js in news.html eingespielt werden. 
