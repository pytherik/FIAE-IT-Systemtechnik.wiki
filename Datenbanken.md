# Datenbanken

## [Datenbanksystem](https://github.com/pytherik/FIAE-IT-Systemtechnik/wiki/Datenbanken#datenbanksystem-1)
## [Datenbankmanagementsystem](https://github.com/pytherik/FIAE-IT-Systemtechnik/wiki/Datenbanken#datenbankmanagementsystem-1)
## [Client-Server-Architektur](https://github.com/pytherik/FIAE-IT-Systemtechnik/wiki/Datenbanken#client-server-architektur-1)
## [3-Schichten-Architektur](https://github.com/pytherik/FIAE-IT-Systemtechnik/wiki/Datenbanken#3-schichten-architektur-1)
## [Normalisierung](https://github.com/pytherik/FIAE-IT-Systemtechnik/wiki/Datenbanken#normalisierung-1)
# Datenbanksystem

![datenbanksystem](https://user-images.githubusercontent.com/62411607/227759113-1e000810-cfd5-42ed-9762-20006c51e668.jpeg)


# Komponenten 

### Hauptkomponenten
- Datenspeicher (die Datenbank)
- Schnittstelle, Datenbankmanagementsystem 

## Datenbank 

- Sammlung von logisch zusammengehörenden Daten.  
- nicht direkt sichtbar für Anwendungssysteme und Benutzer
- oft in einer effizienten Speicherhierarchie (mit Zwischenspeicher) abgelegt
- Zugriff über Datenbankmanagementsystem
- direkter Zugriff nur zu administrativen Tätigkeiten, z.B. Backup erstellen


[Datenbank Definition](https://bbqberlin.sharepoint.com/sites/B-WI138-U-FI_220801/_layouts/15/Doc.aspx?sourcedoc={4ea69f1f-b104-4732-9f68-6690fdf15ef2}&action=view&wd=target%28_Inhaltsbibliothek%2FGrundlagen%20Datenbanken%2FTagesinhalte.one%7C85776586-2b9c-47f6-af05-f33b98c3bd27%2FDatenbank%20Definition%7C221bddfd-eae7-4b28-9af1-6bf9bd76cbb6%2F%29&wdorigin=NavigationUrl) 

## Datenbankmanagementsystem 

> Software, die den Datenbestand verwaltet und Zugriff auf ihn gewährt. 

## Aufgaben des Datenbankmanagementsystems 

- DBMS-abhängig 
- erfüllt viele zentrale Aufgaben 



## Datensicherheit 

- Daten verteilt abspeichern oder kopieren
- regelmäßige Backups erstellen
- regelt durch Vergabe von Rechten welcher Benutzer was mit welchen Daten machen darf
  - nur lesen
  - lesen und schreiben usw. 


## Mehrbenutzerbetrieb durch Transaktionen 
> Sorgt für sequenziellen Ablauf von Datenmanipulationen.  
> Es werden niemals zwei Datenmanipulationen gleichzeitig ausgeführt!

### Transaktion
- Folge von Datenmanipulationsanweisungen (INSERT, UPDATE, DELETE vgl. [DML](https://github.com/pytherik/FIAE-IT-Systemtechnik/wiki/SQL#data-manipulation-language-dml))
  - werden als atomare Einheit ausgeführt
- eine Transaktion überführt einen konsistenten DB-Zustand in einen wiederum konsistenten DB-Zustand
- hat die [ACID-Eigenschaften](https://github.com/pytherik/FIAE-IT-Systemtechnik/wiki/Datensicherheit-und-Datenschutz#das-acid-prinzip)

## Sicherstellen der Datenintegrität 

### Festlegung von Regeln
- wie dürfen Daten verändert werden
- was sind zulässige Werte
  - bei Geldüberweisungen ein Oberlimit
  - wichtige Daten dürfen nicht fehlen  

## Anfrageoptimierung

> Teilweise sehr komplexe Mechanismen sorgen für eine möglichst schnelle Reaktionszeit. 

## Anwendungsunterstützung 

- Trigger 
  - löst eine Aktion in der Datenbank aus, wenn ein bestimmtes Ereignis eingetreten ist
  - häufig bei Einfüge- oder Änderungsoperationen
- Stored Procedures 
  - Ausführen von Skripten in der Datenbank
  - automatische Backups nach vorgegebener Zeit u.a. 

## Sprachen 

## Datensprachen als Schnittstelle 

- Datenabfrage und -manipulation ([DML](https://github.com/pytherik/FIAE-IT-Systemtechnik/wiki/SQL#data-manipulation-language-dml))
- Verwaltung der Datenbank
- Definition der Datenstrukturen ([DDL](https://github.com/pytherik/FIAE-IT-Systemtechnik/wiki/SQL#data-definition-language-ddl))
- Berechtigungssteuerung ([DCL](https://github.com/pytherik/FIAE-IT-Systemtechnik/wiki/SQL#data-control-language-dcl))

## Client-Server-Architektur

## 3-Schichten-Architektur
(3-Schichten Modell)
[Link OneNote](https://bbqberlin.sharepoint.com/sites/B-WI138-U-FI_220801/_layouts/15/Doc.aspx?sourcedoc={4ea69f1f-b104-4732-9f68-6690fdf15ef2}&action=view&wd=target%28_Inhaltsbibliothek%2FGrundlagen%20Datenbanken%2FTagesinhalte.one%7C85776586-2b9c-47f6-af05-f33b98c3bd27%2F3-Schichten%20Modell%7C4e954d1e-5299-4ece-bdfb-f50391a21d58%2F%29&wdorigin=NavigationUrl)
### Modell der 3-Schichten-Architektur (ANSI/SPARC Komitee)
> wichtig zur Einhaltung der Anforderungen eines Datenbanksystems
[Quelle](https://www.datenbanken-verstehen.de/datenbankdesign/drei-schichten-architektur/)
- Grundlage moderner Datenbanken.  
- Aufteilung in Schichten zu bestimmten Zwecken
  - intern-physische Schicht - Entgegennahme
  - konzeptionell-logische Schicht - strukturierte Ablage
  - externe Schicht - Verfügbarmachung
- Definition von Transformationsregeln für den Informationsaustausch


Auf diesem Modell baut nachfolgend das Datenbankdesign auf in dem sich die Architekturschichten widerspiegeln.  
Das Datenbankdesign wird für die konkrete Implementierung von Datenbanken benötigt.

## Interne Schicht

- beschreibt die physischen Speicherstrukturen und Zugriffsmechanismen einer Datenbank.
- implementiert ein Schema zur Speicherung und Verwaltung von Daten
  - Datenaufbau
  - Speicherung von Daten
  - Zugriffsverfahren, Abrufen der gespeicherten Daten
- beschreibt die Art und Weise wie Daten gespeichert werden
- das [physische Datenbankdesign](https://www.datenbanken-verstehen.de/datenbankdesign/datenbank-design/physisches-datenbankdesign/) trifft Festlegungen bei der Realisierung eines Datenbankmodells

Um die Daten für höhere Ebenen verfügbar zu machen, gibt es Transformationsregeln zwischen den Schichten. Dabei gibt es aber nur eine Verbindung zwischen zwei direkt übereinanderliegenden Ebenen.

### Transformationsprozess der konzeptionellen-internen Ebene
- Regeln für den Datenaustausch zwischen internem und konzeptionellem Schema
- wie ist auf die Daten aus dem internen Schema zuzugreifen
- Änderungen im internen Schema haben keine Auswirkungen auf die konzeptionelle Ebene
  - nur die Transformationsregeln müssen angepasst werden,  
    um den Zugriff auf physisch gespeicherte Daten weiterhin zu ermöglichen (Anpassung der Zugriffspfade)

## Konzeptionelle Schicht
- logische Struktur der Realwelt-Zusammenhänge
  - für Anwender relevanten Daten
- Verwendung des [relationalen Datenbankmodells](https://www.datenbanken-verstehen.de/datenbank-grundlagen/datenbankmodell/relationales-datenbankmodell/)
- im Vorfeld durch ein ER-Diagramm entworfenes Schema  
  während der Erstellung des logischen Datenbankdesigns
- umfassende Beschreibung aller physisch zu persistierender Daten  
  und deren Beziehungen untereinander

Auf Basis dieses Modells werden den externen Schemata bzw. Anwendersichten Übersichten und Datenausschnitte zur Verfügung gestellt.

### Transformationsprozess der konzeptionellen Ebene
- Zwischenschicht der 3-Schichten-Architektur
- verbindet das externe Schema mit der internen-physischen Schicht
- zwei Transformationsprozesse
  - zur externen Schicht
  - zur internen Schicht.

### zur externen Schicht
- Informationen über Objekte in der logischen Ebene
- welche Daten repräsentieren sie auf der physischen Ebene
- interne Schicht verknüpft die Zugriffspfade mit den Objekten

### logische Ausschnitte aus dem Modell werden in Form von Sichten bereitgestellt
- Ausschnitt aus den Daten nach Aufgabenzweck 
- Themen- und Benutzer-spezifisch 
  - Zugriffsschutz, 
  - Datenschutz,
  - Zugriffsberechtigungen verwalten
- Änderungen wirken sich nicht auf die externe Sicht aus
- bei Änderung im logischen Modell gibt sind  
  lediglich Anpassungen in den Transformationsregeln notwendig  
    - garantiert Datenunabhängigkeit, die ein modernes Datenbanksystem gewährleisten sollte

## externe Schicht
- mehrere Sichten für Benutzer
  - beschreiben die Eigenschaften einer Gruppe von Anwendern
  - sehen nur einen Teil der hinterlegten Daten
- Datenmodell und übrige Daten der logischen Ebene bleiben in der Regel verborgen
  - Benutzer bekommen nur die Informationen bzw. Daten zu sehen, die sie sehen dürfen
  - Zugriff auf [konzeptionelle Schicht](https://www.datenbanken-verstehen.de/datenbankdesign/drei-schichten-architektur/konzeptionelle-schicht/) nicht möglich
- Anpassungen und Verwaltung durch Datenbankentwickler
- Unabhängigkeit der Schichten durch Trennung der externen Sicht von der konzeptionellen Ebene
- Sichten werden Anwendungen zur Verfügung gestellt oder in diese integriert

### Transformationsprozess der externen-konzeptionellen Ebene
- Transformationsprozess wie zwischen der konzeptionellen und internen Sicht
- beinhaltet Regeln der Datenbereitstellung und Zugriffe und führt diese durch. 

In der Transformation wird hinterlegt in welchem Zusammenhang externe und konzeptionelle Sicht stehen,  
also welche Daten bereitgestellt werden sollen.

## Normalisierung
[Link OneNote](https://bbqberlin.sharepoint.com/sites/B-WI138-U-FI_220801/_layouts/15/Doc.aspx?sourcedoc={4ea69f1f-b104-4732-9f68-6690fdf15ef2}&action=view&wd=target%28_Inhaltsbibliothek%2FGrundlagen%20Datenbanken%2FTagesinhalte.one%7C85776586-2b9c-47f6-af05-f33b98c3bd27%2FNormalisierung%7Ce6ca6715-61ab-4176-9114-29c0fe6eb074%2F%29&wdorigin=NavigationUrl)

### Normalisierung eines relationalen Datenbankmodells
[Quelle Datenbanken verstehen](https://www.datenbanken-verstehen.de/datenmodellierung/normalisierung/)

- Normalisierungsregeln und deren Normalformen
  - Aufteilung von Attributen in mehrere Relationen (Tabellen) 
- keine vermeidbaren Redundanzen mehr enthalten
- Anomalien entfernen
- es gibt 5 Normalformen
  - 5. Normalform meist im wissenschaftlichen Bereich verwendet
- Dritte Normalform oft ausreichend
  - Redundanz, Performance und Flexibilität

Redundanzfrei bedeutet, dass Daten entfernt werden können, ohne dass es zu Informationsverlusten kommt.

### Ziele der Datenbank-Normalisierung
- Beseitigung von Redundanzen
- Vermeidung von Anomalien 
  - funktionelle und transitive Abhängigkeiten
- klar strukturiertes Datenbankmodell

## Redundanzen in Datenbanken

- Zeichen für schlechtes Datenbankdesign
- doppelte Informationen in einer Datenbank bzw. Datenbank-Tabelle

> Man spricht von einer redundanzfreien Datenbank, wenn alle doppelten  
> Informationen entfernt werden können, ohne dass ein Informationsverlust stattfindet.

### Denormalisierung von Datenbanken

Wenn es um die Performance in einer Datenbank geht lässt man in besonderen Fällen  
und Bereichen Redundanzen zu 
- Kontrollierte Redundanz
  - Data Warehouse  
  - Business-Intelligence Bereich  

## Anomalien

> Treten bei einer nicht existierenden oder fehlerhaften Normalisierung auf.

### Drei Arten von Datenbank-Anomalien
- Einfüge(Insert)-Anomalie
- Änderungs(Update)-Anomalie
- Lösch(Delete)-Anomalie

Die Dritte Normalform eliminiert auch die meisten Anomalien in einer Datenbank, aber nicht alle.

### Einfüge(Insert)-Anomalien
- fehlerhaftes (inkorrektes) Datenbankdesign
- Daten werden nicht in die Datenbank übernommen
  - Primärschlüssel ohne Wert
  - unvollständigen Eingabe von Daten 
- dies führt zu Inkonsistenzen

### Änderungs(Update)-Anomalie

> Gleiche Attribute eines Datensatzes in einer Transaktion werden nicht automatisch geändert.  
> So entsteht eine Inkonsistenz der Daten.

### Lösch(Delete)-Anomalie

> Indirektes, paralleles mitlöschen zusammenhängender Informationen 
> aufgrund fehlerhaften Datenbankdesigns.

## Normalisierung und Abhängigkeiten

- funktionale Abhängigkeit
- voll funktionale Abhängigkeit
- transitive Abhängigkeit 

### Funktionale Abhängigkeit

> Eine Funktionale Abhängigkeit zwischen Attribut Y und Attribut X liegt dann vor, wenn es zu jedem X genau ein Y gibt.

### Voll funktionale Abhängigkeit

> Eine vollständig funktionale Abhängigkeit liegt dann vor, wenn dass Nicht-Schlüsselattribut  
> nicht nur von einem Teil der Attribute eines zusammengesetzten Schlüsselkandidaten funktional abhängig ist,  
> sondern von allen Teilen eines Relationstyps. Die vollständig funktionale Abhängigkeit  
> wird mit der 2. Normalform (2NF) erreicht.

### Transitive Abhängigkeit

> Eine transitive Abhängigkeit liegt dann vor, wenn Y von X funktional abhängig und Z von Y,  
> so ist Z von X funktional abhängig. Diese Abhängigkeit ist transitiv. Die transitive Abhängigkeit  
> wird mit der 3. Normalform (3NF) erreicht.

## Nullte Normalform

- alle Informationen einer Tabelle vorhanden sind unnormalisiert
- liegt in vielen Fällen während der Anforderungsanalyse einer Datenbank vor
  - beginnt mit dem Sammeln von unstrukturierten und unsortierten Informationen

### Nullte Normalform Definition
```
Eine Relationstyp (Tabelle) befindet sich in der nullten Normalform, wenn alle Datenelemente  
der realen Welt in einer Tabelle zusammengefasst und aufgelistet sind. Die Tabelle ist  
in der Nullten Normalform, das heisst unnormalisiert.
```
### Beispiel unnormalisierte Rechnungsinformation

![nullte_normalform_beispiel](https://user-images.githubusercontent.com/62411607/229300178-8a2ab87e-dc89-41d6-a198-7d83ad447731.jpg)  
viele Informationen liegen eindeutig unnormalisiert vor.

## Erste Normalform (1NF)

> Die Erste Normalform (1NF) ist dann gegeben, wenn alle Informationen in einer Tabelle atomar vorliegen.

- jede Information innerhalb einer Tabelle hat eine eigene Tabellenspalte
- zusammenhängende Informationen, dürfen nicht in einer Tabellenspalte vorliegen
- Informationen sind nun einheitlich und klar strukturiert

### Erste Normalform Definition
```
Ein Relationstyp (Tabelle) befindet sich in der ersten Normalform (1NF), wenn die Wertebereiche  
der Attribute des Relationstypen atomar sind.
```
Erste Normalform Beispiel
Während der Anforderungsanalyse in der Datenbankentwicklung ist folgende Rechnungsinformation aufgenommen worden:
Nach der Anwendung der Ersten Normalform (1NF) sieht das Ergebnis folgendermaßen aus:

![erste_normalform_beispiel](https://user-images.githubusercontent.com/62411607/229301919-f04fe735-dfa4-461c-ab2a-3adb7ec9ccca.jpg)  
Die erste Normalform (1NF) ist dann erfüllt, wenn die Wertebereiche der Attribute des Relationstypen atomar vorliegen.

## Zweite Normalform (2NF)
- prüft auf voll funktionale oder nur funktionale Abhängigkeit von Werten zu einer Teilmenge
- wird meist schon indirekt bei der Erstellung eines ER-Diagramms erreicht 
  - logische Aufspaltung komplexer Sachverhalte aus Geschäftsprozessen in Relationen (Tabellen)

> Gute Datenbankentwickler brauchen für die Zweite Normalform kein Modell auf dem Papier,  
> sondern können Geschäftsprozesse direkt mit dem Kunden besprechen und zeitnah in einer  
> Datenbankapplikation implementieren.

### Zweite Normalform Definition
```
Ein Relationstyp (Tabelle) befindet sich genau dann in der zweiten Normalform (2NF),  
wenn er sich in der ersten Normalform (1NF) befindet und jedes Nichtschlüsselattribut  
von jedem Schlüsselkandidaten voll funktional abhängig ist.
```
### Zweite Normalform Beispiel

Nach der Anwendung der Zweiten Normalform (2NF) sieht das Ergebnis folgendermaßen aus:
![zweite_normalform_beispiel](https://user-images.githubusercontent.com/62411607/229302484-2a1f937c-65f3-424a-a91f-dde26e446432.jpg)

- Zuordnung Knr. -> Kunde als Primärschlüssel der neuen Tabelle Kunde  
- Art.-Nr -> Artikel (Primärschlüssel Artikel) 
- Tabelle Rechnung wird angelegt  
  - kann viele Rechnungspositionen mit verschiedenen Artikeln beinhalten

Die Spalten, die von einem Schlüsselkandidaten nicht vollständig funktional abhängig sind,  
werden in einer Untertabelle ausgelagert. Der Teil des Schlüsselkandidaten, von dem eine  
ausgelagerten Spalte funktional abhängig ist, wird Primärschlüssel der neuen Tabelle.  
**In der zweiten Normalform werden auch die ersten Beziehungen in Datenbanken festgelegt.**

## Dritte Normalform (3NF)
- Ziel einer erfolgreichen Normalisierung in einem relationalen Datenbankmodell.
- verhindert Anomalien und Redundanzen Datensätzen 
- bietet genügend Performance für SQL-Abfragen
- gewährleistet oft perfekte Balance aus Redundanz, Performance und Flexibilität

Sehr gute Datenbankentwickler können mit der Dritten Normalform die perfekte  
Balance in ihrem Datenmodell herstellen, um neue Probleme aus der realen Welt in ein  
relationales Datenbankmodell einzupflegen.

### Dritte Normalform Definition
```
Ein Relationstyp befindet sich genau dann in der dritten Normalform (3NF),  
wenn er sich in der zweiten Normalform (2NF) befindet und kein Nichtschlüsselattribut  
transitiv von einem Kandidatenschlüssel abhängt.
```
### Dritte Normalform Beispiel

Nach der Anwendung der Dritten Normalform (3NF) sieht das Ergebnis folgendermaßen aus:
![dritte_normalform_beispiel](https://user-images.githubusercontent.com/62411607/229303669-88ae7f63-7436-46bd-8929-c81827b853b1.jpg)

In der Tabelle "Kunde" sind die Attribute "Vorname", "Straße" und "PLZ" abhängig vom Attribut "Name",  
nicht vom Primärschlüssel "Knr". Außerdem ist das Attribut "Ort" abhängig vom Attribut "PLZ".

Die transitiv abhängigen Spalten werden in eine weitere Untertabelle ausgelagert, da sie nicht direkt  
vom Schlüsselkandidaten abhängen, sondern nur indirekt.

## Boyce Codd Normalform (BCNF)

- Weiterentwicklung der Dritten Normalform (3NF). 
- funktionale Abhängigkeit eines Teils eines Schlüsselkandidaten  
  von einem Teil eines anderen Schlüsselkandidaten
- Attribut(-kombination) welche(s) einen Datensatz eindeutig identifiziert
  - bildet den Primärschlüssel 
- mehrere Schlüsselkandidaten sind vorhanden und überlappen sich teilweise 
- automatisch in der BCNF wenn:
  - nur ein Kandidatenschlüssel vorhanden ist
  - es liegt keine Überlappung bei mehreren Kandidatenschlüsseln vor

### Boyce Codd Normalform Definition
```
Ein Relationstyp ist genau dann in Boyce-Codd Normalform (BCNF), wenn jede Determinante  
vom Relationstyp ein Kandidatenschlüssel ist. Die Boyce-Codd Normalform ist die höchste 
Normalform auf der Basis funktioneller Abhängigkeiten. Eine Relation (Tabelle), die sich 
Boyce-Codd Normalform (BCNF) befindet ist auch gleichzeitig in der dritten Normalform (3NF).
``` 
### Boyce-Codd-Normalform (BCNF) Beispiel
- Rechnungsbeispiel wird um die Spalte LagerOrt erweitert
- LagerOrt gibt an wo der Artikel im Lager abgelegt wurde


|ReNr   | ArtNr | LagerOrt | Anzahl|
|-------|-------|----------|-------|
|100100 | 1010  | 22       | 1     |
|100100 | 1020  | 15       | 2     | 
|100100 | 1030  | 9        | 5     |
|100103 | 1040  | 13       | 10    |
|100104 | 1040  | 13       | 6     |

Die zusammengesetzten Schlüsselkandidaten sind ReNr-ArtNr und ReNr-LagerOrt.

Zwischen *ArtNr* und *LagerOrt* besteht eine funktionale Abhängigkeit, die nichts  
mit der Rechnungsnummer zu tun hat, daher ist die Relation zwar in der 3. NF,  
aber nicht in der Boyce-Codd-Normalform.  
  
Das Attribut *ArtNr* ist hier die Determinante für den Lagerort, aber das Attribut *LagerOrt*  
ist nur ein Teil eines Schlüsselkandidaten und somit funktional abhängig zum Attribut *ArtNr*.  
Das gleiche gilt für die umgekehrte Richtung, da auch über den Lagerort die Artikelnummer  
bestimmt werden kann.  

Die Abhängigkeit wird durch eine Aufteilung der Daten in zwei Tabellen gelöst.  
Aus der Ausgangstabelle entstehen so zwei neue Tabellen, die über einen Primärschlüssel verbunden sind.  

### Neue Tabelle: "Rechnung-Artikel"
|ReNr   | ArtNr| Anzahl |
|-------|------|--------|
|100100 | 1010 | 1      |
|100100 | 1020 | 2      |
|100100 | 1030 | 5      |
|100103 | 1040 | 10     |
|100104 | 1040 | 6      |

### Neue Tabelle: "Artikel-Lagerort"
|ArtNr | LagerOrt |
|------|----------|
|1010  | 22       |
|1020  | 15       |
|1030  | 9        |
|1040  | 13       |
|1050  | 5        |

# Schulnotizen

## Boyce-Codd erstellen Vorgehensweise

> Voraussetzung: Daten liegen in Tabellenform vor

1. in 1. Normalform überführen
2. potentielle Redundanzen finden
3. suche Spalten die zu "redundanter Spalte gehören
4. daraus (2+3 erstelle ich neue Tabelle mit PK
5. Verhältnis der beiden Tabellen: 1 : n oder m : n
  - Foreign Key Spalte
  - Zuordnungstabelle erstellen

## Speicherverbrauch
> in db intern

- VARCHAR (1024)
  - a) Info: Länge
  - b) Eintrag selbst
- CHAR (1024) 
  - b) Eintrag selbst, kürzere Einträge werden mit Nullen aufgefüllt

## Index
- wird nur auf Spalten erstellt , wo er auch sicher benötigt wird
- beschleunigt Suchen
- eingaben werden langsamer

```
id  name index auf name idx        Suche nach Anton
1   Zoran               1    8
2   Beate               2    2
3   Karl                3    4
4   Elke                4    5
5   Franka              5    6
6   Paula               6    3
7   Mark                7   10
8   Anton               8    7
9   Fritz               9    6
10  Klaudi              10   1

## Reihenfolge bei SQL Abfragen

SELECT          Sehr
FROM            feiner
WHERE           Whisky
GROUP BY        geh
HAVING          hol!
ORDER BY        Oder
LIMIT           lass...
