## Einleitung
Die Indoor Navigation bildet das Herzstück der FH App. Bereits in der ersten Version der App war eine Indoor Navigation vorhanden. Ziel des MIMK-2016-Teams war es, die vorhandene Navigation auszubauen und zusätzliche Features einzubauen. In der ursprünglichen Version war die Indoor Navigation nur für den Standort Eisenstadt verfügbar. Außerdem gab es nur die Möglichkeit die Raumsuche vom Haupteingang aus zu beginnen.

Auf Basis der [[Umfrage|Umfrage und Fokusgruppe]], die im Frühjahr 2017 unter den FH Studierenden durchgeführt wurde, haben wir uns dazu entschieden die Navigation auch auf den Standort Pinkafeld auszuweiten. Weiters haben wir durch die Umfrage den Bedarf nach erweiterten Navigationsmöglichkeiten im Rahmen der Indoor Navigation erkannt.  Nicht nur vom Haupteingang aus, auch von anderen Räumen soll das Navigieren möglich sein.

Konkret ergaben sich daraus folgende Arbeitspakete, deren Umsetzung im Rahmen des Projekts 2017/18 durchgeführt wurden:
* Erstellung der Raumpläne für Pinkafeld 
* Erweiterung der Indoor Navigation auf Standort Pinkafeld (Programmierung)
* Erweiterung von Start- und Endpunkt (Programmierung)

Die Planung und Umsetzung der Indoor Navigation hat einen großen Teil der Projektzeit in Anspruch genommen. Für jede Erweiterung der vorhandenen Features sollte ausreichend Zeit eingeplant werden.

## Raumpläne
Die vorhandenen Raumpläne für den Standort Eisenstadt wurden vom MIMK-2015-Team übernommen. Auf Basis dessen wurden die neuen Raumpläne für Pinkafeld erstellt. 

Über DI (FH) Martin Mühl, Leitung Infrastrukturmanagement, Beschaffung und Sicherheit, wurden uns die aktuellen Raumpläne für Pinkafeld zur Verfügung gestellt. Da es sich hierbei um Baupläne handelte, die aus Design-Gründen so nicht einfach übernommen werden konnten, wurden die Pläne für die einzelnen Stockwerke händisch in Adobe Illustrator nachgebaut.

### Das Grid

![Raumplan Pinkafeld Grid](https://github.com/fh-app/fh-app/blob/master/wiki-images/Grid.JPG)

Die Grundlage für eine funktionierende Indoor Navigation bildet das sogenannte Grid. Dabei handelt es sich um ein 30x24 großes Raster, das über jeden einzelnen Raumplan gelegt wurde. Das Grid dient dazu, festzulegen, welche Teile des Plans begehbar sind und welche nicht. 

**Wichtig:** Die Raumpläne müssen links und rechts exakt am Rand (also am Ende der äußersten Räume) abgeschnitten und gespeichert werden. 
**Auch wichtig:** Türen sollen so eingezeichnet werden, dass sie möglichst in der Mitte eines Kästchens im Grid sind. 

Im nächsten Schritt wird ein Excel File erstellt, das aufzeigt, welche Teile begehbar sind (1) und welche nicht (0). Das ist wichtig für die spätere Anwendung des A* Algorithmus. Die folgende Abbildung zeigt, wie das im Fall des Erdgeschoßes im Hauptgebäude in Pinkafeld aussieht. 
**Wichtig:** Das Grid muss in Excel horizontal und vertikal jeweils bei 0 beginnen, wobei immer zuerst die Zeile, dann die Spalte berücksichtigt wird. 

![Grid Excel](https://github.com/fh-app/fh-app/blob/master/wiki-images/grid-excel.JPG)

### Die Raumliste
Auf Basis des erstellten Grids werden die Koordinaten für die einzelnen Räume festgelegt. Jeder Raum muss einzigartige Koordinaten erhalten, um eine korrekte Navigation zu ermöglichen. Die fertige Raumliste muss als CSV Datei abgespeichert werden. Wichtig ist, die Reihenfolge der Spalten einzuhalten: Raum ID, Stockwerk, Zeile, Spalte, Bezeichnung. 

![Raumliste Beispiel](https://github.com/fh-app/fh-app/blob/master/wiki-images/raumliste-beispiel.JPG)

## Programmierung (A* Algorithmus)

## Nutzung
Die Indoor Navigation ist nun sowohl für den Standort Eisenstadt als auch für Pinkafeld verfügbar. User haben die Möglichkeit zwischen den Standorten zu switchen und jeweils einen individuellen Start- und Endraum festzulegen. Außerdem können User auswählen, ob eine Animation der Navigation erfolgen oder ob der Pfad als Ganzes eingeblendet werden soll.

## Fazit und Ausblick
