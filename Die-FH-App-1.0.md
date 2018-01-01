Die FH Burgenland App 1.0 wurde vom MIMK Jahrgang 2015 im Rahmen der LV Entwicklungsredaktion konzeptioniert und programmiert. Die webbasierte App befand sich zum Zeitpunkt der Übergabe in der Alpha Testphase und war nur für Smartphones mit Android Betriebssystem zugänglich. Die App war als Testversion im Google Play Store verfügbar. Interessierte konnten die Applikation herunterladen und testen.

Als Service für Studierende und Lehrende der FH Burgenland beinhaltete die FH Burgenland App 1.0 diverse Features, die die Kommunikation und Orientierung an der FH erleichtern sollen. Im folgenden wird das Konzept der App 1.0 detailliert dargelegt. Dieses diente als Basis für die Weiterentwicklung der App im Rahmen der LV Entwicklungsredaktion im Studienjahr 2017/18. 

### 1. Idee und Ziel

Die FH Burgenland App 1.0 sollte ein zentrales Tool für Studierende und Lehrende sein. Sie sollte erste Anlaufstelle für Orientierung in und um die FH sein, aber auch zusätzliche Services für die Organisation des Studienalltags bieten und wichtige Informationen aus den beiden etablierten Tools CIS und Moodle an einer Stelle zusammenfassen. 

### 2. Das Konzept
Das ursprüngliche Konzept der App 1.0 lässt sich in drei zentrale Punkte zusammenfassen: (1) Indoornavigation, (2) Mitfahrbörse und Online-Buchungssystem sowie (3) Integration von CIS und Moodle. Zusätzlich wurden noch einige kleinere Services ins Auge gefasst, die das FH Leben für Studierende und Lehrende erleichtern sollen. 

**2.1 Indoornavigation**<br>
Das Herzstück der FH Burgenland App 1.0 stellte die Indoornavigation dar. Sie stand nur für den Standort Eisenstadt zur Verfügung.<br>
Mittels Klick auf den gewünschten Raum im Auswahlmenü oder direkter Eingabe der Raumnummer im Suchfeld wechselte die Ansicht in den Kartenmodus. Der/die UserIn wurde immer vom Ausgangspunkt Haupteingang zum entsprechenden Raum gelotst. Ein Wechsel in den nächsten Stock erfolgte über den barrierefreien Modus - der/die UserIn wurde aufgefordert, den Lift ins nächste Stockwerk zu nehmen.

**2.2 Mitfahrbörse und Online Buchungssystem - nicht umgesetzt**<br>
Das MIMK 2015 App-Team hat eine Mitfahrbörse für die einfachere Organisation der Anreise und ein Online-Buchungssystem für die Abwicklung der Zimmerreservierung angedacht. Die Mitfahrbörse sollte außerdem die Parkplatzsituation an den Wochenenden am Standort Eisenstadt verbessern und das Verkehrsaufkommen verringern.

Eine Mitfahrbörse zu erstellen war zu aufwendig. Daher hat sich das MIMK 2015 App-Team für die Einbindung der API des Dienstes flinc.org entschieden.<br>
Flinc.org ist eine Anwendung, die das Organisieren von Mitfahrgelegenheiten erleichtern soll. Es wurde eine FH Burgenland Gruppe angelegt.

**2.3 Integration von CIS und Moodle - nicht umgesetzt**<br>
Ein dritter großer Punkt im Konzept der FH Burgenland App 1.0 war die Zusammenfassung von wichtigen Informationen zum Studium und Daten der Studierenden an einem zentralen Ort. Hier standen vor allem die Integration des Stundenplans aus dem CIS und das Abrufen von Informationen zu Noten und Lehrveranstaltungen aus Moodle im Vordergrund.

Für die Integration diese Informationen wurde eine Schnittstelle zum CIS benötigt, die allerdings von Seiten der IT der FH Burgenland nicht bereitgestellt werden konnte. Mittels Anmeldung via Personenkennzahl (PKZ) und Passwort sollte jede/r UserIn ein eigenes Profil erhalten, wo seine/ihre personalisierten Informationen abrufbar sind. Beim Aufrufen sollte dann die Anmeldeoption erscheinen. Studieninteressierte oder sonstige BesucherInnen hätten die App auch ohne Login nutzen können.

**2.4 Weitere Services - teilweise umgesetzt**<br>
Dadurch, dass viele Studierende berufsbegleitend studieren und nur in einem Abstand von zwei Wochen physisch an der FH anwesend sind, wissen viele kaum Bescheid über die Infrastruktur rund um die Standorte der FH. Mit einer interaktiven Karte, wo diese Informationen für Studierende und Lehrende aufbereitet sind, sollte das Leben um die FH angenehmer und unkomplizierter gestaltet werden. Aussagekräftige Icons sollen wichtige Punkte in der Umgebung markieren. Beim Klick auf einen Punkt sollen dann weitere Informationen, wie Öffnungszeiten oder ein Links zum Routenplaner angezeigt werden. 

Auch die Integration des Mensa-Speiseplans soll ein Service darstellen. Zusätzlich sollen die NutzerInnen der App Ansprechpersonen und Informationen rund um die ÖH und die jeweiligen Studierendenvertretungen erhalten. 

### Technisches
Die FH Burgenland App 1.0 wurde mit Hilfe des Tools “PhoneGap” entwickelt. Das Tool ermöglicht das Entwickeln der App mit den gängigen Programmiersprachen HTML, CSS und JavaScript. Im Anschluss wurde sie als hybride Applikation für mobile Betriebssysteme zur Verfügung gestellt. Die PhoneGap Desktop App in Verbindung mit der mobilen PhoneGap Developer App wurde für die Umsetzungsphase und das Debugging verwendet.

Die App 1.0 ist derzeit nur für mobile Geräte mit Android Betriebssystem verfügbar. Im Zuge der Entwicklung wurde ein Google Konto angelegt. Das Hochladen der App und die anschließende Verwaltung des Google Play Store Eintrags erfolgt über die Google Developer Console.

### Endstand
Von den geplanten Features der FH Burgenland App 1.0 wurde in der LV Entwicklungsredaktion 2015/16 schlussendlich nicht alles umgesetzt. Aufgrund von internen Kommunikations-Schwierigkeiten bei der Anbindung der CIS Schnittstelle, konnte eines der Keyfeatures - die Integration von CIS und Moodle - nicht rechtzeitig bis zum Ende der LV im Jänner 2017 umgesetzt werden. 

Auch bei der Umsetzung der Mitfahrbörse sind Schwierigkeiten aufgetreten. Trotz theoretisch technisch unkomplizierter Integration des Services von fling.org mittels API, scheiterte der Zugriff auf die Schnittstelle an der Kommunikation. Es war dem MIMK 2015 App-Team nicht möglich, die zuständigen Verantwortlichen zu erreichen. 

Das Online Buchungssystem für Übernachtungsmöglichkeiten rund um die zwei Standorte der FH Burgenland wurde nicht weiter aufgegriffen. In der Dokumentation der FH Burgenland App 1.0 ist dieses Feature nur in der Situationsanalyse kurz erwähnt und wurde offensichtlich nicht weiter verfolgt. 

Für die Indoornavigation, die am Beginn des Projekts als Keyfeature identifiziert wurde, wurde besonders viel Zeit bei der Umsetzung aufgewendet. Dieser Teil der FH Burgenland App 1.0 ist voll funktionsfähig und wird von den Usern gerne genutzt. 

Der interaktive Umgebungsplan konnte ebenfalls aufgrund von Problemen mit der Programmierumgebung nicht wie geplant umgesetzt werden. Als Reaktion auf die Probleme wurde ein Umgebungsplan in Adobe Photoshop angefertigt und integriert. Es sind die wichtigsten Punkte in der Umgebung mittels Pin gekennzeichnet, die Karte ist aber nicht interaktiv und bietet nur eine rein statische Ansicht der Umgebung. 

Der Mensa-Speiseplan wurde ebenfalls integriert und ist in der App abrufbar. Die letzte Version ist derzeit allerdings vom 4. Februar 2017. Informationen rund um ÖH und Studienvertretung wurden erfolgreich in die App integriert und sind unter dem Menüpunkt “ÖH” ersichtlich. 

### Fazit
Das MIMK 2015 App-Team hat ein Konzept für die Erstellung der FH Burgenland App 1.0 abgeliefert. Das Konzept und die anschließende Programmierung der App stellte einen wichtigen Teil für die zukünftige Orientierung und Kommunikation der Studierenden und Lehrenden der FH Burgenland dar. Obwohl einige geplante Features auf Grund diverser externer und interner Schwierigkeiten nicht umgesetzt werden konnten, bildet die im Moment vorhandene Applikation eine solide Basis für die weitere Entwicklung. 

Von den geplanten Features der App 1.0 wurde die meiste Zeit und Energie in die Programmierung der Indoornavigation gesteckt. Alle weiteren Features wurden bis zur Abgabe nur zum Teil umgesetzt oder existierten erst auf dem Papier. 

Die FH Burgenland App 1.0 war auf den Standort Eisenstadt fokussiert. Um aus der Applikation ein Service für alle Studierenden und Lehrenden der FH Burgenland zu machen, wurden in der App 2.0 die Funktionen der Features auf den Standort Pinkafeld erweitert.
