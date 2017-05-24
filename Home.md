Welcome to the WBA2SS17MhedhbiKuerkcueHanasoglu wiki!

# Exposé # 

**Informationsszenario:**
 Can studiert Medieninformatik an der TH Köln und besucht dieses Semester das Modul WBA2 für welches er sich zuvor das passende Lehrbuch gekauft hat. Nach erfolgreichem Abschließen des Moduls benötigt er es nicht mehr, findet es aber zu schade es wegzuschmeißen oder es im Regal stehen zu lassen.

Währenddessen nimmt sich Ali vor im nächsten Jahr ebenfalls an WBA2 teilzunehmen, möchte sich jedoch jetzt schon dafür vorbereiten. Da er von seinen Kommilitonen mehrfach Empfehlungen zum passenden Lehrbuch erhalten hat, beschließt er sich dieses ebenfalls anzuschaffen, hat jedoch nicht die Möglichkeit viel Geld dafür auszugeben.  

**Lösung:**
 Die Applikation stellt Can und vielen weiteren Studenten eine Plattform zur Verfügung, um ihre alten Lehrbücher und Unterlagen über das Portal zu vermitteln. Andererseits bietet sie den Usern die Möglichkeit, benötigte Materialien Preisgünstig zu erwerben.

**Ziel:** Zwischen großer Lehrbuchsammlung das passende finden und Preisgünstig erschwingen.

## **SRP- Analyse**
 ### Dienstgeber/Dienstanbieter
* Erstellen von Userkonten
* Erstellen von Produkten
* Aktualisierung von Userkonten und Produkten
* Löschung von Userkonten und Produkten
* Stellt Listen zur Verfügung

### Dienstnutzer:
* Erstellen des Kontos
* Online stellen der Produkte
* Anlegen und bearbeiten der Produktlisten
* Löschung eigener Listen


## **REST API-Analyse**

**Ziel**: Kaufangebote durch individuelle Auswahlkriterien für Produkte finden.

**Breitstellung folgender Daten**: Userdaten und Produktdaten. Ebenso Bereitstellung von Such-/ Favoriten- und Angebotslisten.

**Funktionen**: User anlegen, Produkt anlegen, Listen anlegen. User können durch eigene Auswahlkriterien (wie z.B. Prozentualer Aufgabenanteil oder Kundenrezensionen), bezogen auf das Buch, ihr gewünschtes Produkt finden und sich einen kurzen Überblick zu diesem verschaffen um letztendlich die Entscheidung zum Kauf treffen zu können.

**Zugrundeliegendes Datenmodell**: Datenformat JSON

**Sonstige Anmerkungen**: Keine

Dienstgeber REST- Spezifikation

|Ressource|HTTP-Verbindung|Semantik|Request-Type|Response-Type|
|--------|-------|------|--------|---------|
|/userkonten|GET|Liefert Informationen über ein bestimmtes Userkonto|applicaton/json|application/json|
|/userkonten/|POST|Legt ein neues Userkonto an|application/json|application/json|
|/userkonten/{id}|PUT|Aktualisiert ein bestimmtes Userkonto|application/json|application/json|
|/userkonten/{id}|DELETE|Löscht ein bestimmtes Userkonto|application/json|application/json|
|/produkte/|GET|Liefert Informationen über alle Produkte|application/json|application/json|
|/produkte/|POST|Legt neue Produkte an|application/json|application/json|
|/produkte/{id}|PUT|Aktualisiert ein bestimmtes Produkt|application/json|application/json|
|/produkte/{id}|DELETE|Löscht ein bestimmtes Produkt|application/json|application/json|