Welcome to the WBA2SS17MhedhbiKuerkcueHanasoglu wiki!

# Exposé # 

**Informationsszenario:**
 Can studiert Medieninformatik im höheren Semester. Im laufe der Zeit ist ihm aufgefallen wieviel Geld er bislang für Lehrbücher ausgegeben hat, welche ihm zwar beim lernen sehr geholfen haben, er sie jedoch nach Beenden der jeweiligen Modules nicht mehr benötigt hat. Sie stehen nun ungenutzt in seinem Regal. Darüber hinaus möchte er sie gerne loswerden um sich etwas nebenbei verdienen zu können.

Ali beginnt inzwischen mit seinem Studium und merkt ebenfalls nach kurzer Zeit, dass wegen der benötigten Bücher, hohe Kosten auf ihn zukommen werden. Aufgrund seiner finanziellen Lage, ist es ihm zurzeit nicht möglich, alle Bücher neu kaufen zu können und sucht daher nach einer Möglichkeit sie kostengünstig zu erwerben. Darüber hinaus möchte er, vor einem Kauf, einen kurzen Einblick in die Bücher ermöglicht haben.  
 
**Lösung:**
Die Applikation stellt ihnen nun die Möglichkeit zur Verfügung, gebrauchte Bücher zu kaufen und verkaufen. Dem Käufer wird dabei die Möglichkeit geboten, durch bestimmte Kategorien auszuwählen und sich einen Überblick zum Inhalt des Buches (z.B. Prozentualer Anteil von Aufgabensätzen etc.) verschaffen zu können.


## **SRP- Analyse**
 ### Dienstgeber/Dienstanbieter
* erstellt Userkonten
* erstellt Produkten
* aktualisiert Userkonten und Produkten
* löscht Userkonten und Produkten
* stellt Listen zur Verfügung

### Dienstnutzer:

* Online stellen der Produkte
* Produkte in Listen einfügen
* Produkte bearbeiten


## **Analyse für Twitter- API (externer Dienstgeber)**

**Ziel**: Produkte durch verlinken mit anderen teilen. Verwendung hochgeladener Bilder.

**Breitstellung folgender Daten**: Userdaten, Bilder.

**Funktionen**: Alben erstellen, Bilder bewerten, Links teilen, Status posten und anderen Usern folgen.

**Zugrundeliegendes Datenmodell**: Datenformat JSON

**Sonstige Anmerkungen**: Keine

## Proof of Concept

Da Twitter für jeden User einen Link zur Verfügung stellt, ist es daher möglich, diese mit unserer Applikation verknüpfen zu können. Somit können die User z.B. ihre hochgeladenen Produkte auf ihre Twitterprofile posten und sie so mit der Community teilen um zeitgleich auch mehr Interessenten für ihr Produkt zu gewinnen.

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