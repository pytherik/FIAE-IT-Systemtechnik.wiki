- # Datensicherheit
  - ## ACID - Prinzip
  - ## Datensicherungsverfahren
  - ## TOM (Technische und organisatorische Maßnahmen)


## Das ACID Prinzip
[MariaDB ACID](https://mariadb.com/de/resources/blog/acid-compliance-what-it-means-and-why-you-should-care/)  
[One Note Link](https://bbqberlin.sharepoint.com/sites/B-WI138-U-FI_220801/_layouts/15/Doc.aspx?sourcedoc={4ea69f1f-b104-4732-9f68-6690fdf15ef2}&action=view&wd=target%28_Inhaltsbibliothek%2FGrundlagen%20Datenbanken%2FTagesinhalte.one%7C85776586-2b9c-47f6-af05-f33b98c3bd27%2FACID-Prinzip%20f%C3%BCr%20Transaktionen%7Cc89fc85a-b682-40de-8b1e-b157f0d6e62e%2F%29&wdorigin=NavigationUrl)

Das ACID Prinzip beinhaltet grundlegende Regeln zum **effizienten und effektiven** Umgang mit  
**Datenbanktransaktionen** um **Konsistenz und Zuverlässigkeit** zu gewährleisten.

### Atomicy (Atomarität)
Sequenzen von Datei-Operationen werden immer nur vollständig ausgeführt - **ganz oder gar nicht**

### Consistency (Konsistenz)
- Sicherstellen, dass nur **gültige und korrekte** Daten gespeichert werden
- **Constraints** (Einschränkungen) sorgen für die **Einhaltung von Datenbeziehungen**   
  zwischen Tabellen und **verhindern Duplikate**

### Isolation
Sicherstellen der **sequenziellen Ausführung** von Transaktionen, um **gegenseitige Beeinflussungen**  
von parallel laufenden Datei-Operationen zu **verhindern**. Bei vielen gleichzeitigen Transaktions-  
anfragen entsteht eine Warteschlange, die nacheinander abgearbeitet wird.

### Durability (Dauerhaftigkeit)
Sicherstellen, dass die Daten dauerhaft auf geeigneten Datenträgern gespeichert werden.  
Die Daten dürfen nur durch Datenbanktransaktionen verändert werden, **nicht durch äußere Einflüsse**  
wie beispielsweise ein Softwareupdate.



## Datensicherungsverfahren
![Datensicherungsverfahren](https://user-images.githubusercontent.com/62411607/227710920-89b1bb08-47e9-48d8-8fb4-551e2c426f77.png)
## 3-2-1 Backup Regel
- ### 3 Kopien
- ### 2 verschiedene Datenträgertypen
- ### 1 externe Kopie "außer Haus"