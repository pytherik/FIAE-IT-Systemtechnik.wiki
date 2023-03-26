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

### Transaktion
- Folge von Datenmanipulationsanweisungen (INSERT, UPDATE, DELETE vgl. [DML](https://github.com/pytherik/FIAE-IT-Systemtechnik/wiki/SQL#data-manipulation-language-dml))
  - werden als atomare Einheit ausgeführt
- eine Transaktion überführt einen konsistenten DB-Zustand in einen wiederum konsistenten DB-Zustand
- hat die [ACID-Eigenschaften]()

 

Sicherstellen der Datenintegrität 

Mit Hilfe von Regeln im DBMS kann festgelegt werden wie die Daten verändert werden dürfen, respektive was zulässige Werte sind. Z.B. könnte bei Geldüberweisungen eine Oberlimit festgelegt werden, oder man legt z.B. fest, dass wichtige Daten nicht fehlen dürfen. 

 

Anfrageoptimierung 

Damit Anfragen an die Datenbank so schnell wie möglich beantwortet werden können, stellt das DBMS verschiedene, teilweise sehr komplexe Mechanismen zur Verfügung, die für eine möglichst schnelle Reaktionszeit sorgen. 

 

Anwendungsunterstützung 

Gewisse DBMS bieten zur Unterstützung von Datenbankapplikationen Trigger und Stored Procedures an. Ein Trigger löst eine Aktion in der Datenbank aus, wenn ein bestimmtes Ereignis eingetreten ist, häufig bei Einfüge- oder Änderungsoperationen. Stored Procedures dienen dem Ausführen von Skripten in der Datenbank, z.B. automatische Backups jeden Abend. 

 

Sprachen 

Als Schnittstelle stellt das DMBS Datensprachen für die folgenden Zwecke zur Verfügung 

Datenabfrage und -manipulation (DML – Data Manipulation Language) 

Verwaltung der Datenbank und Definition der Datenstrukturen (DDL – Data Definition Language) 

Berechtigungssteuerung (DCL – Data Control Language)