
* AppStore Kosten: $ 99 jährlich  
* App-Test mit TestFlight (Beta-Testing) 
Invite users to test your iOS apps before you release them on the App Store. With TestFlight Beta Testing, you can share your beta builds with up to 10,000 external testers using just their email address. 

### Für die Veröffentlichung von Apps im App Store sind folgende Schritte notwendig:
* Provisioning Profile für Distribution erstellen 
* Einrichten der App in iTunes Connect 
* App für Release bauen und Binaries zu iTunes Connect hochladen 
* App Review 

Quelle: https://www.ralfebert.de/ios/app-store-distribution/ 

### Die App ist einmalig in iTunes Connect einzurichten. Dabei sind folgende Angaben zu machen: 
* Name der App 
* Eindeutige Bezeichnung SKU Number 
* Bundle-ID: App-ID bzw. Bundle identifier laut Info.plist 
* Veröffentlichungsdatum 
* Preis gem. Tier-Preiskategorien 
* Länder, in denen die App veröffentlicht werden soll 

### Für jede Version der App sind folgende Eigenschaften anzugeben:  
* Versionsnummer 
* Copyright-Angabe 
* Primär- und Sekundärkategorie (Book, Business, Catalogs, Education, Entertainment, Finance, Food & Drink, Games, Health & Fitness, Lifestyle, Magazines & Newspapers, Medical, Music, Navigation, News, Photo & Video, Productivity, Reference, Social Networking, Sports, Travel, Utilities, Weather) 
* Altersfreigabe (Violence, Sexual Content, Profanity, Alcohol, Tobacco, Drugs, Gambling) 
* Icon 1024x1024px 
* Max. 4000 Zeichen Beschreibung 
* Max. 100 Zeichen Schlüsselworte für die Suche im App Store 
* Support URL: „Eine URL mit Support-Informationen zu Ihrer App. Diese URL wird im App Store eingeblendet.“ 
* 30s Videovorschau und bis zu 5 Screenshots für alle Bildschirmauflösungen 
* Zudem müssen für den Reviewer Kontaktinformationen, Hinweise und ggf. Zugangsdaten für einen Demo-Account hinterlegt werden. 

 

### Häufiger auftretende Gründe für eine Zurückweisung sind: 
* App stürzt ab oder zeigt ein fehlerhaftes Verhalten. Die App muss sich gemäß der App-Store-Beschreibung verhalten. 
* Eine App muss immer voll funktionstüchtig sein, nicht erlaubt sind Betas, Demos oder Testversionen, erlaubt sind Lite/Pro-Versionen. 
* Probleme mit der Lokalisierung der App (Zeitzonen, Spracheinstellungen, Formatierungsregeln) 
* Es ist auf das Verhalten der App in allen Situationen zu achten (zum Beispiel keine Internet-Verbindung verfügbar, langsame Internet-Verbindung, offline, Flugmodus, Berechtigung für Location-Services abgelehnt). 
* Nur tatsächliche Anwendungsdaten dürfen im Ordner Documents gespeichert werden, für alles andere gibt es den Caches-Ordner, da der Documents-Ordner vom iCloud-Backup gesichert wird. 
* Die Human Interface Guidelines sind einzuhalten. 
* Verwendung von Markenzeichen (Guidelines for Using Apple Trademarks and Copyrights, „Apps or metadata that mentions the name of any other mobile platform will be rejected“) 

### Erstmalig eine App in den Appstore hochladen:  
* https://support.staffbase.com/hc/de/articles/115003482052-Erstmalig-eine-App-im-Apple-App-Store-einreichen 
* https://appstoreconnect.apple.com/login 

 