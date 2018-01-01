### Nutzung des Wikis in GitHub

<p>Von der Studierendengruppe, die die App 2.0 erstellt haben, wurde entschieden, anstatt eines Projekthandbuchs in Word ein Wiki in GitHub zu erstellen, das von Nachfolgegruppen immer wieder leicht adaptiert werden kann. Hier wurden einige nützliche Tipps zum Umgang mit dem Wiki in GitHub zusammengetragen.<br>
Zunächst: alle html-tags wie < p >, < br >, < ul > etc. können hier verwendet werden, um Formatierungen etc. durchzuführen.</p>

**Links erstellen**<br>
Wird im Markdown Mode gearbeitet, können Links zu den einzelnen Seiten erstellt werden:
* [ [ link text|Wiki Link ] ] (**Achtung**: keine Abstände zwischen den eckigen Klammern. Das wurde hier nur gemacht, damit der Link hier im Beispiel nicht funktioniert)
* **WikiLink** ist der Name der Wiki-Seite
* Beispiel: Auf der Seite Einleitung wird die FH App 1.0 erwähnt, nun soll hier auf die Seite FH App 1.0 verlinkt werden: _Text Text Text [ [ FH App 1.0 | Die FH App 1.0 ] ] Text Text Text_ (**Achtung**: wieder keine Abstände zwischen den eckigen Klammern, wenn der Link aktiviert werden soll!)<br>
fertig sieht das dann so aus: [[FH App 1.0|Die FH App 1.0]]

**Bilder und Grafiken einfügen**<br>
Dazu muss zunächst die Grafik im Repository im Ordner [wiki-images](https://github.com/fh-app/fh-app/tree/master/wiki-images) hochgeladen werden. Dazu in den Ordner gehen, auf Upload Files klicken, File hochladen und Commit changes klicken.<br>
Anschließend auf die hochgeladene Datei klicken und die URL kopieren. Diese kann dann bei Image URL eingefügt werden.
![Insert Image](https://github.com/fh-app/fh-app/blob/master/wiki-images/Insert%20Image%20Screen_Shot.png)
