Damit die App im Google Play Store verfügbar ist, muss sie den Richtlinien für Android-Inhalte entsprechen<br>
Siehe dazu: https://play.google.com/intl/de/about/developer-content-policy/.<br>
Die FH Burgenland App ist kostenlos im Google Play Store verfügbar und befindet sich derzeit in der Alpha Testphase. Die Applikation könnte jederzeit auch aus der Alpha Testphase heraus veröffentlicht werden. Die ERED-Gruppe 2017/18 hat sich in Absprache mit Auftraggeber und Coach gegen eine Veröffentlichung entschieden, da zum Zeitpunkt der Abgabe nicht alle relevanten Features fertiggestellt waren.

## Schritt 1: Mobile Application Testing

Vor der finalen Veröffentlichung sollte die Applikation einem NutzerInnentest unterzogen werden. Dieser ist innerhalb eines geschlossenen Nutzerkreises beliebig lange durchführbar. Ziel ist, dass NutzerInnen noch während der finalen Entwicklungsphase Feedback geben können. Jeder Tester und jede Testerin kann per E-Mail Feedback geben und zu jedem beliebigen Zeitpunkt wieder aus dem Testprogramm aussteigen.<br>
Unter folgendem Link können TesterInnen eingeladen werden: https://play.google.com/apps/testing/com.fhapp.setup

Bevor die Testphase beginnt müssen die Entwicklung der App und Festlegung des finalen Designs abgeschlossen sein. Anschließend folgen die Anmeldung im Google Play Store bzw. im Apples App Store.<br>
Siehe dazu: [https://support.google.com/googleplay/android-developer/answer/3131213?hl=de](https://support.google.com/googleplay/android-developer/answer/3131213?hl=de)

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
Mehr dazu <a href="https://hosting.1und1.de/digitalguide/websites/web-entwicklung/modultests-in-der-software-entwicklung">hier</a>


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

## Schritt 2: im Store hochladen

<p>Eine App muss im APK-Format (Android Package) vorliegen, damit sie im Android-Betriebssystem installiert werden kann. Eine APK-Datei enthält, so wie z.B. eine ZIP-Datei, alle Bestandteile einer Anwendung in komprimierter Form.
Diese Datei muss aber auch signiert werden. Diese digitale Signatur dient dem Nachweis der Urheberschaft der App. Gibt es bereits eine Signatur, kann diese gleich für weitere Android-Anwendungen genutzt werden.</p>

<p>App in das APK-Format + Signatur übertragen:<br>
<ul>
<li>Im <a href="https://developer.android.com/studio/index.html">Android Studio</a> das App-Projekt öffnen. Unter dem Reiter „Build“ auf den Menüpunkt „Generate Signed APK“ gehen.</li>
<li>In dem neu geöffneten Fenster den Key Store Path fest (den Speicherort für die App-Signatur bzw. den Key) festlegen. Besteht ein solcher Speicherpfad bereits durch vorherige Android-Anwendungen, kann dieser einfach wiederverwendet werden.<br>Gibt es noch keinen, dann einen neuen Speicherort inkl. Passwort anlegen. Dann unter Alias den Namen des Keys und das Passwort anlegen, dann Gültigkeit der Signatur erstellen (25 Jahre werden empfohlen) und mindestens eine weitere Angabe in dem Zertifikat eingeben (beispielsweise Vor- und Nachnamen oder den Firmennamen).</li>
<li>Next: Zielordner für die signierte APK-Datei eintragen und angeben, ob es sich um eine <strong>Testversion der App („debug“)</strong> oder eine <strong>fertige App („release“)</strong> handelt. Sobald unter „Build Type“ die Release-Version ausgewählt wird, muss im darunterliegenden Feld angegeben, ob es sich um eine kostenlose oder kostenpflichtige Anwendung handelt. Dann alles mit Finish bestätigen. Dann wird die signierte APK-Datei in dem von festgelegten Ordner generiert und kann als App im Play Store veröffentlicht werden.</li></ul></p>

<p>Die App ist dann nicht gleich im Play Store erhältlich, sondern wird noch von Google geprüft.

Der Upload der App erfolgt über die Google Play Developer Console

Wenn man keinen Alpha- oder Beta-Test mehr machen will, weil die App bereits getestet wurde, kann man die „Erste APK-Datei in der Produktionsphase hochladen“ in Form der signierten App hochladen, die zuvor in Android Studio erstellt wurde. </p>

<p><strong>Nächster Schritt: Store-Eintrag</strong></p>

<p>Hier werden alle Informationen angezeigt, die später den Usern gezeigt werden
<ul><li><strong>Produktionsdetails</strong>: Sprache und Titel der App, eine kurze Beschreibung, die die App vorstellt und eine ausführliche Beschreibung der App für die Detailseite im Play Store</li>
<li><strong>Grafikinhalte</strong>: mindestens zwei Screenshots hochladen, um die App im Play Store zu veranschaulichen (mind. 320 px, max. 3840 px, als JPEG- oder 24-Bit-PNG-Datei, Seitenverhältnis nicht größer als 2 : 1)
Außerdem braucht man ein hochauflösendes Symbol (32-Bit-PNG, 512 x 512 px) und eine Vorstellungsgrafik (1024 px breit, 500 px hoch, 24-Bit-PNG)</li>
<li><strong>Kategorisierung</strong>: Im Feld App-Typ festlegen, ob es sich um ein Spiel oder eine andere App handelt, im Feld Kategorie das Themenfeld eingrenzen
Einstufung des Inhalts zeigt, ob es eine Altersbeschränkung geben sollte</li>
<li><strong>Kontaktinformationen</strong>: E-Mail-Adresse unbedingt angeben</li>
<li><strong>Datenschutzerklärung</strong>: vor allem, wenn die App auf vertrauliche Nutzer- bzw. Gerätedaten zugreift. Die Datenschutzerklärung soll auf einer Webseite hinterlegt werden, die URL kann dann ins dafür vorgesehene Feld eingetragen werden (Webseite dafür kann über Google Docs oder Google Sites erstellt werden). Guter Überblick über App-Datenschutzerklärungen gibt es <a href="datenschutzbeauftragter-info.de">hier</a> </li></ul></p>


<p><strong>Wartung der App</strong></p>

Abstürze und ANRs (Application Not Responding)<br>
Neue Version einer veröffentlichen App hochladen (Version benennen!)<br>
App-Store-Optimierung