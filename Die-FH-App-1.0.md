Die FH Burgenland App 1.0 wurde vom MIMK Jahrgang 2015 im Rahmen der LV Entwicklungsredaktion konzeptioniert und programmiert. Die webbasierte App befindet sich derzeit in der Alpha Testphase und ist alleine für Smartphones mit Android Betriebssystem zugänglich. Bisher ist die App als Testversion im Google Play Store verfügbar. Interessierte können die Applikation herunterladen und testen.

Als Service für Studierende und Lehrende der FH Burgenland beinhaltet die FH Burgenland App 1.0 diverse Features, die die Kommunikation und Orientierung an der FH erleichtern sollen. Im folgenden wird das Konzept der App 1.0 detailliert dargelegt. Dieses dient als Basis für die Weiterentwicklung der App im Rahmen der LV Entwicklungsredaktion im Studienjahr 2017/18. 

### Idee und Ziel
Die FH Burgenland steht für Innovation. Das spiegelt sich in den Studiengängen wieder und soll ebenfalls für die Infrastruktur in der und rund um die FH gelten. Die FH Burgenland App 1.0 wurde mit dem Ziel entwickelt, die Kommunikation an den beiden Standorten Eisenstadt und Pinkafeld zu verbessern. Die FH bietet zahlreiche berufsbegleitende Studiengänge an, was zur Folge hat, dass sich sowohl Studierende als auch Lehrende in unregelmäßigen Abständen und oft nur für ein bis zwei Tage am Stück in den FH Gebäuden aufhalten. Eine Orientierung ist durch diese Gegebenheiten nicht immer einfach. 

Die FH Burgenland App 1.0 soll ein zentrales Tool für Studierende und Lehrende sein. Sie soll erste Anlaufstelle für Orientierung in und um die FH sein, aber auch zusätzliche Services für die Organisation des Studienalltags bieten und wichtige Informationen aus den beiden etablierten Tools CIS und Moodle an einer Stelle zusammenfassen. 

### Das Konzept
Das ursprüngliche Konzept der App 1.0 lässt sich in drei zentrale Punkte zusammenfassen: (1) Indoornavigation, (2) Mitfahrbörse und Online-Buchungssystem sowie (3) Integration von CIS und Moodle. Zusätzlich wurden noch einige kleinere Services ins Auge gefasst, die das FH Leben für Studierende und Lehrende erleichtern sollen. 

## 2.2.1 Indoornavigation
Das Herzstück der FH Burgenland App 1.0 stellt die Indoornavigation dar. In die Umsetzung der Navigation wurde bisher die meiste Entwicklungszeit investiert. Mittels Klick auf den gewünschten Raum im Auswahlmenü oder direkter Eingabe der Raumnummer im Suchfeld, wechselt die Ansicht in den Kartenmodus. Der User wird nun durch die Gänge der FH zum gewünschten Ort gelotst. Der Startpunkt ist dabei immer der Haupteingang. Ein Wechsel in den nächsten Stock erfolgt derzeit über den barrierefreien Modus - der User wird aufgefordert den Lift ins nächste Stockwerk zu nehmen. Mittels Klick geht die Navigation dann im entsprechenden Stockwerk weiter. Bisher ist die Indoornavigation nur für den Standort Eisenstadt verfügbar. 

## 2.2.2 Mitfahrbörse und Online Buchungssystem
Eine weitere Herausforderung für Studierende und Lehrende ist die Anreise zur FH und die Übernachtung in Eisenstadt bzw. Pinkafeld. Das MIMK 2015 App-Team hat daher eine Mitfahrbörse für die einfachere Organisation der Anreise und ein Online Buchungssystem für die Abwicklung der Zimmerreservierung angedacht. Die Mitfahrbörse soll außerdem die Parkplatzsituation an den Wochenenden am Standort Eisenstadt verbessern und das Verkehrsaufkommen verringern. 

Eine komplett eigene Mitfahrbörse aufzustellen, würde technisch den Rahmen der Projektarbeit sprengen. Daher hat sich das MIMK 2015 App-Team für die Einbindung der API des Dienstes flinc.org entschieden. Flinc.org ist eine Anwendung, die das Organisieren von Mitfahrgelegenheiten erleichtern soll. Es wurde eine FH Burgenland Gruppe angelegt, wo bereits jetzt von Zeit zu Zeit intere Fahrgemeinschaften gebildet werden. Mit der Integration dieses Services in die FH Burgenland App 1.0, soll die Organisation erleichtert und das Angebot an Mitfahrgelegenheiten erweitert werden.

## 2.2.3 Integration von CIS und Moodle
Ein dritter großer Punkt im Konzept der FH Burgenland App 1.0 ist die Zusammenfassung von wichtigen Informationen zum Studium und Daten der Studierenden an einem zentralen Ort. Hier stehen vor allem die Integration des Stundenplans aus dem CIS und das Abrufen von Informationen zu Noten und Lehrveranstaltungen aus Moodle im Vordergrund. Eine Anlaufstelle für alle diese Informationen zu errichten, würde das Studieren an der FH Burgenland für alle Beteiligten enorm erleichtern. 

Für die Integration diese Informationen wird eine Schnittstelle zum CIS benötigt. Mittels Anmeldung via Personenkennzahl (PKZ) und Passwort soll jeder User dann ein eigenes Profil erhalten, wo seine bzw. ihre personalisierten Informationen abrufbar sind. Beim Aufrufen soll dann die Anmeldeoption erscheinen. Studieninteressierte oder sonstige Besucher können die App auch ohne Login nutzen. Diese Teilung ist insofern wichtig, da die FH Burgenland App ein ganzheitliches Service rund um die Standorte Eisenstadt und Pinkafeld darstellen soll. 

## 2.2.4 Weitere Services
Dadurch, dass viele Studierende berufsbegleitend studieren und nur in einem Abstand von zwei Wochen physisch an der FH anwesend sind, wissen viele kaum Bescheid über die Infrastruktur rund um die Standorte der FH. Mit einer interaktiven Karte, wo diese Informationen für Studierende und Lehrende aufbereitet sind, soll das Leben um die FH angenehmer und unkomplizierter gestaltet werden. Aussagekräftige Icons sollen wichtige Punkte in der Umgebung markieren. Beim Klick auf einen Punkt sollen dann weitere Informationen, wie Öffnungszeiten oder ein Links zum Routenplaner angezeigt werden. 

Auch die Integration des Mensa-Speiseplans soll ein Service darstellen. Zusätzlich sollen die NutzerInnen der App Ansprechpersonen und Informationen rund um die ÖH und die jeweiligen Studierendenvertretungen erhalten. 

### Technisches
Die FH Burgenland App 1.0 wurde mit Hilfe des Tools “PhoneGap” entwickelt. Das Tool ermöglicht das Entwickeln der App mit den gängigen Programmiersprachen HTML, CSS und JavaScript. Im Anschluss wurde sie als hybride Applikation für mobile Betriebssysteme zur Verfügung gestellt. Die PhoneGap Desktop App in Verbindung mit der mobilen PhoneGap Developer App wurde für die Umsetzungsphase und das Debugging verwendet.

Die App 1.0 ist derzeit nur für mobile Geräte mit Android Betriebssystem verfügbar. Im Zuge der Entwicklung wurde ein Google Konto angelegt. Das Hochladen 	der App und die Anschließende Verwaltung des Google Play Store Eintrags erfolgt über die Google Developer Console. Damit die App im Google Play Store verfügbar ist, muss sie den Richtlinien für Android-Inhalte entsprechen. Siehe dafür https://play.google.com/intl/de/about/developer-content-policy/. Die FH Burgenland App 1.0 ist kostenlos im Google Play Store verfügbar und befindet sich derzeit in der Alpha Testphase. Die Applikation kann jederzeit auch aus der Alpha Testphase heraus veröffentlicht werden. Vor der finalen Veröffentlichung sollte die Applikation einem NutzerInnentest unterzogen werden. Dieser ist innerhalb eines geschlossenen Nutzerkreises beliebig lange durchführbar. Ziel ist, dass NutzerInnen noch während der finalen Entwicklungsphase Feedback geben können. Jeder Tester und jede Testerin kann per E-Mail Feedback geben und zu jedem beliebigen Zeitpunkt wieder aus dem Testprogramm aussteigen. Unter folgendem Link können TesterInnen eingeladen werden: https://play.google.com/apps/testing/com.fhapp.setup

### Endstand
Von den geplanten Features der FH Burgenland App 1.0 wurde in der LV Entwicklungsredaktion 2015/16 schlussendlich nicht alles umgesetzt. Aufgrund von internen Kommunikations-Schwierigkeiten bei der Anbindung der CIS Schnittstelle, konnte eines der Keyfeatures - die Integration von CIS und Moodle - nicht rechtzeitig bis zum Ende der LV im Jänner 2017 umgesetzt werden. 

Auch bei der Umsetzung der Mitfahrbörse sind Schwierigkeiten aufgetreten. Trotz theoretisch technisch unkomplizierter Integration des Services von fling.org mittels API, scheiterte der Zugriff auf die Schnittstelle an der Kommunikation. Es war dem MIMK 2015 App-Team nicht möglich, die zuständigen Verantwortlichen zu erreichen. 

Das Online Buchungssystem für Übernachtungsmöglichkeiten rund um die zwei Standorte der FH Burgenland wurde nicht weiter aufgegriffen. In der Dokumentation der FH Burgenland App 1.0 ist dieses Feature nur in der Situationsanalyse kurz erwähnt und wurde offensichtlich nicht weiter verfolgt. 

Für die Indoornavigation, die am Beginn des Projekts als Keyfeature identifiziert wurde, wurde besonders viel Zeit bei der Umsetzung aufgewendet. Dieser Teil der FH Burgenland App 1.0 ist voll funktionsfähig und wird von den Usern gerne genutzt. 

Der interaktive Umgebungsplan konnte ebenfalls aufgrund von Problemen mit der Programmierumgebung nicht wie geplant umgesetzt werden. Als Reaktion auf die Probleme wurde ein Umgebungsplan in Adobe Photoshop angefertigt und integriert. Es sind die wichtigsten Punkte in der Umgebung mittels Pin gekennzeichnet, die Karte ist aber nicht interaktiv und bietet nur eine rein statische Ansicht der Umgebung. 

Der Mensa-Speiseplan wurde ebenfalls integriert und ist in der App abrufbar. Die letzte Version ist derzeit allerdings vom 4. Februar 2017. Informationen rund um ÖH und Studienvertretung wurden erfolgreich in die App integriert und sind unter dem Menüpunkt “ÖH” ersichtlich. 

### Fazit
Das MIMK 2015 App-Team hat ein umfangreiches Konzept für die Erstellung der FH Burgenland App 1.0 abgeliefert. Das Konzept und die anschließende Programmierung der App stellt einen wichtigen Teil für die zukünftige Orientierung und Kommunikation der Studierenden und Lehrenden der FH Burgenland dar. Obwohl einige geplante Features auf Grund diverser externer und interner Schwierigkeiten nicht umgesetzt werden konnten, bildet die im Moment vorhandene Applikation eine solide Basis für die weitere Entwicklung. 

Von den geplanten Features wurde die meiste Zeit und Energie in die Programmierung der Indoornavigation gesteckt. Alle weiteren Features wurden bisher nur zum Teil umgesetzt oder existieren im Moment erst auf dem Papier, 

Die FH Burgenland App 1.0 ist derzeit noch sehr auf den Standort Eisenstadt fokussiert, was auch am begrenzten Zeitrahmen des Projektes bisher lag. Um aus der Applikation ein Service für alle Studierenden und Lehrenden der FH Burgenland zu machen, soll der zukünftige Fokus unter anderem auch auf den Standort Pinkafeld gelegt werden. 
