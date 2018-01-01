# Google Play Store

Damit die App im Google Play Store verfügbar ist, muss sie den Richtlinien für Android-Inhalte entsprechen<br>
Siehe dazu: https://play.google.com/intl/de/about/developer-content-policy/.<br>
Die FH Burgenland App ist kostenlos im Google Play Store verfügbar und befindet sich derzeit in der Alpha Testphase. Die Applikation könnte jederzeit auch aus der Alpha Testphase heraus veröffentlicht werden. Die ERED-Gruppe 2017/18 hat sich in Absprache mit Auftraggeber und Coach gegen eine Veröffentlichung entschieden, da zum Zeitpunkt der Abgabe nicht alle relevanten Features fertiggestellt waren.

## Mobile Application Testing

Vor der finalen Veröffentlichung sollte die Applikation einem NutzerInnentest unterzogen werden. Dieser ist innerhalb eines geschlossenen Nutzerkreises beliebig lange durchführbar. Ziel ist, dass NutzerInnen noch während der finalen Entwicklungsphase Feedback geben können. Jeder Tester und jede Testerin kann per E-Mail Feedback geben und zu jedem beliebigen Zeitpunkt wieder aus dem Testprogramm aussteigen.<br>
Unter folgendem Link können TesterInnen eingeladen werden: https://play.google.com/apps/testing/com.fhapp.setup

Bevor die Testphase beginnt müssen die Entwicklung der App und Festlegung des finalen Designs abgeschlossen sein. Anschließend folgen die Anmeldung im Google Play Store bzw. im Apples App Store.<br>
Siehe dazu: https://support.google.com/googleplay/android-developer/answer/3131213?hl=de

Test, die durchgeführt werden sollten:

### Functional Testing/Funktionstest
<p>App-Inhalte werden auf korrekte Arbeitsweise geprüft
<ul>
<li>Lässt sich die App problemlos installieren und wieder deinstallieren?</li>
<li>Funktionieren alle App-Inhalte wie vorgesehen?</li>
<li>Kann die App störungsfrei fortgesetzt werden, wenn man sie minimiert hat?</li>
<li>Kommt es zu Abstürzen der App?</li>
<li>Erhält der User eine angemessene Fehlermeldung, wenn es zu Fehlern kommt?</li>
<li>Können weitere Anwendungen und Funktionen des Geräts problemlos ausgeführt werden, wenn die App minimiert wurde?</li>
<li>Minimiert sich die App automatisch, wenn ein Anruf eingeht?</li>
<li>Werden SMS und andere Benachrichtigungen während der App-Nutzung angenommen und gespeichert?</li></ul></p>
Siehe dazu: https://hosting.1und1.de/digitalguide/websites/web-entwicklung/modultests-in-der-software-entwicklung/

### Usability-Test
<p>Wie benutzerfreundlich ist die App? (Anmerkung: das muss tatsächlich auf den eigenen Geräten getestet werden bzw. sollten auch andere darum gebeten werden, die App zu testen und uns Feedback zu geben)
<ul>
<li>Ist die Bedienung der App größtenteils selbsterklärend? Werden bei komplizierteren Funktionen Erklärungen angeboten?</li>
<li>Sind die App-Inhalte so platziert, dass die Nutzer unkompliziert auf die wichtigsten Funktionen zugreifen können?</li>
<li>Folgen die Platzierung der App-Inhalte und das Layout der Benutzeroberfläche einem roten Faden, der sich durch die gesamte App zieht und intuitiv verständlich ist?</li>
<li>Sind die Buttons optimal positioniert und groß genug? Denken Sie daran, dass es auch Nutzer mit breiteren Fingern gibt.</li>
<li>Sind Textpassagen prägnant geschrieben und ist deren Formatierung gut leserlich und weder zu groß noch zu klein?</li></ul></p>

### Compatibility-Test
App auf verschiedenen Geräten mit unterschiedlichen Bildschirmgrößen und -auflösungen testen<br>
App auf verschiedenen Betriebssystemversionen testen (bis zu Version 7 zurück)

### Performance Test
Wieviele Systemressourcen verbraucht die App bei intensiver Nutzung?<br>
Verbraucht sie viel Akku?<br>
Wie performt die App, wenn wenig Speicherplatz oder Akku vorhanden ist? --> Lasttest bzw. Stresstest

### Mobile-App Testing-Tools

Mit Appium lassen sich Native-, Hybrid- und Web-Apps testen. Es handelt sich um ein plattformübergreifendes Open-Source-Programm zur Testautomation

Calabash ist ebenfalls gratis, allerdings ist der Funktionsumfang geringer.

Bei TestFairy wird die App hochgeladen und andere können sie sich herunterladen und testen – man bekommt also einen Crowdtest. Die App verfügt über eine Fehler-Reporting-Funktion und kann Videoaufnahmen der App-Testnutzung erstellen. Ist kostenlos.

Ubertesters hilft beim Beta-Testing. Man kann im Team zusammenarbeiten und ebenfalls Crowdtests durchführen. Die Variante mit den wenigsten Features ist kostenlos.
