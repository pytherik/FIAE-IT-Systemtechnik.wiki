# Datenbanken

## [Datenbanksystem]()
## [Datenbankmanagementsystem]()
## [Client-Server-Architektur]()
## [3-Schichten-Architektur]()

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

- Datenabfrage und -manipulation ([DML](https://github.com/pytherik/FIAE-IT-Systemtechnik/wiki/SQL#data-manipulation-language-dml))) 
- Verwaltung der Datenbank
- Definition der Datenstrukturen ([DDL](https://github.com/pytherik/FIAE-IT-Systemtechnik/wiki/SQL#data-definition-language-ddl))) 
- Berechtigungssteuerung ([DCL](https://github.com/pytherik/FIAE-IT-Systemtechnik/wiki/SQL#data-control-language-dcl)))

## Client-Server-Architektur

## 3-Schichten-Architektur
(3-Schichten Modell)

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
- im Vorfeld durch ein ER-Diagramm entworfenes Schema während der Erstellung des logischen Datenbankdesigns

Bei der konzeptionellen Schicht handelt es sich um die umfassende Beschreibung aller physisch zu persistierender Daten und deren Beziehungen untereinander.

Auf Basis dieses Modells werden den externen Schemata bzw. Anwendersichten Übersichten und Datenausschnitte zur Verfügung gestellt.

Transformationsprozess der konzeptionellen Ebene
Das konzeptionell-logische Modell ist die Zwischenschicht der 3-Schichten-Architektur und verbindet das externe Schema mit der internen-physischen Schicht. Demzufolge gibt es zwei Transformationsprozesse, das zur externen Schicht und das zur internen Schicht.

Konzeptionelle Schicht in der 3-Schichten-Architektur | Drei-Schichten-Architektur

Zur externen Schicht werden Informationen übermittelt, welche Objekte in der logischen Ebene enthalten sind und welche Daten sie auf der physischen Ebene repräsentieren. Die interne Schicht wiederum kennt die Zugriffspfade und verknüpft diese mit den Objekten.

Zur externen Schicht bzw. Anwendersicht werden logische Ausschnitte aus dem Modell in Form von Sichten bereitgestellt. Jede Anwendung oder externe Sicht enthält nach Aufgabenzweck einen Ausschnitt aus den Daten. Die Sichten werden Themen- und Benutzer-spezifisch zur Verfügung gestellt, um einen Zugriffsschutz sowie Datenschutz und Zugriffsberechtigungen zu verwalten.

Externe Sicht auf die Datenbank

Auch hier wirken sich Änderungen nicht auf die externe Sicht aus. Es werden nur Anpassungen in den Transformationsregeln notwendig, falls es eine Änderung im logischen Modell gibt. Dies garantiert eine Datenunabhängigkeit, die ein modernes Datenbanksystem gewährleisten sollte.