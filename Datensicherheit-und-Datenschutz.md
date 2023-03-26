- # Datensicherheit
  - ## [ACID - Prinzip](https://github.com/pytherik/FIAE-IT-Systemtechnik/wiki/Datensicherheit-und-Datenschutz#das-acid-prinzip)
  - ## [Datensicherungsverfahren](https://github.com/pytherik/FIAE-IT-Systemtechnik/wiki/Datensicherheit-und-Datenschutz#datensicherungsverfahren-1)
  - ## [TOM (Technische und organisatorische Maßnahmen)](https://github.com/pytherik/FIAE-IT-Systemtechnik/wiki/Datensicherheit-und-Datenschutz#tom---technische-und-organisatorische-massnahmen)


## Das ACID Prinzip
- [Link MariaDB ACID](https://mariadb.com/de/resources/blog/acid-compliance-what-it-means-and-why-you-should-care/)  
- [Link OneNote (Micha)](https://bbqberlin.sharepoint.com/sites/B-WI138-U-FI_220801/_layouts/15/Doc.aspx?sourcedoc={4ea69f1f-b104-4732-9f68-6690fdf15ef2}&action=view&wd=target%28_Inhaltsbibliothek%2FGrundlagen%20Datenbanken%2FTagesinhalte.one%7C85776586-2b9c-47f6-af05-f33b98c3bd27%2FACID-Prinzip%20f%C3%BCr%20Transaktionen%7Cc89fc85a-b682-40de-8b1e-b157f0d6e62e%2F%29&wdorigin=NavigationUrl)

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
- [Link Datensicherung OneNote (Georgius)](https://bbqberlin.sharepoint.com/sites/B-WI138-U-FI_220801/_layouts/15/Doc.aspx?sourcedoc={4ea69f1f-b104-4732-9f68-6690fdf15ef2}&action=view&wd=target%28_Inhaltsbibliothek%2FPC-Grundlagen.one%7C7fc1da20-e02d-455a-b21f-1f057481be22%2FDatensicherung%20%28Backup%5C%29%7C53c084f3-93aa-4831-b746-39f5e4adbbff%2F%29&wdorigin=NavigationUrl)
## Mindmap Ergebnis
![DB_Sicherungsverfahren](https://user-images.githubusercontent.com/62411607/227715195-100a497c-d56c-41d7-9899-b7bae7b45fbd.png)

## 3-2-1 Backup Regel
- ### 3 Dreifache Ausführung: Original + zwei Kopien
- ### 2 verschiedene Medientypen z.B. Festplatte + Cloud
- ### 1 externe Kopie "außer Haus"

## Vollständige Datensicherung
> Sichert alle Daten und Objekte. Wird selten angewendet.

### Vorteile 
- Sichert die gesamte Datenbank 
- Einfache Wiederherstellung 

### Nachteile: 
- langsam und zeitaufwändig 
- benötigt viel Speicherplatz 
- häufige Aktualisierung nötig 

## Differenzielle Datensicherung  
> Sicherung nur von den Änderungen seit der letzten vollständigen Datensicherung  

### Vorteile gegenüber vollst. Datensicherung
- schneller
- weniger Speicherplatz nötig 
- einfache Wiederherstellung 
### Nachteile ggü. Inkrementeller Sicherung
- kann bei häufigen Änderungen mehr Speicherplatz benötigen 
- Wiederherstellung ist langsamer 

## Inkrementelle Datensicherung

> Sicherung nur von den Änderungen seit der letzten Datensicherung (vollständig oder differenziell)

### Vorteile
- Schnell und effizient 
- weniger Speicherplatz als vollst. o. diff. Sicherung 
- einfache Wiederherstellung 

### Nachteile
- längere Wiederherstellungszeit als vollst. Sicherung 
- kann bei häufigen Änderungen mehr Speicherplatz benötigen als diff. Sicherung 

## Point-in-Time-Recovery (PITR)
> Stellt eine Datenbank auf einen bestimmten Zeitpunkt in der Vergangenheit wieder her  
> um z.B. eine Beschädigung der Datenbank zu korrigieren. 

### Vorteile
- kann die DB auf einen bestimmten Zeitpunkt in der Vergangenheit wiederherstellen 
- kann bei einem DB-Crash oder -Fehler nützlich sein 

### Nachteile
- den gewünschten Zeitpunkt zu finden kann zeitaufwändig sein
- ggf. zusätzlicher Speicherplatz- und Verarbeitungsressourcen nötig

## Transaktionsprotokollierung
> Zeichnet alle Änderungen an der Datenbank auf. Ermöglicht so eine Wiederherstellung auf einen früheren Zustand. 

### Vorteile
- zeichnet alle Änderungen an der Datenbank auf 
- erleichtert Fehler- und Problemidentifikation  
- nützlich bei DB-Wiederherstellung 

### Nachteile

- Protokolldateien benötigen Speicherplatz
- kann zusätzliche Verarbeitungsressourcen benötigen 

## Cloud-Backup

> Praktische Option, da die Sicherung von überall aus erreichbar ist.  
> Es werden keine zusätzlichen physischen Speichermedien benötigt. 

### Vorteile
- einfacher Zugriff von überall 
- keine physischen Speichermedien 
- Skalierbar und anpassungsfähig 

### Nachteile
- kann teuer sein 
- Abhängigkeit von einer externen Dienstleistung 
- Datenschutz- und Sicherheitsbedenken 

## Festplatten- oder Band-Backup

> Traditionelle Methode.  
> Hier werden Sicherungskopien auf Festplatten oder Bändern erstellt und an einem sicheren Ort aufbewahrt. 

### Vorteile

- Offline-Sicherung 
- kostengünstig 

### Nachteile
- physischer Speicherplatz nötig 
- anfällig für Diebstahl, Beschädigung oder Verlust 
- lange Wiederherstellungszeit, wenn das Backup an einem anderen Standort gelagert wird. 

## Diese Faktoren sind zu beachten
- ### Größe der Datenbank
- ### Verfügbarkeit von Speicherplatz
- ### Wiederherstellungszeit 

# TOM - technische und organisatorische Massnahmen
## 1. Zutrittskontrolle
| Technische Massnahmen                   | Organisatorische Massnahmen                   |
|-----------------------------------------|-----------------------------------------------|
|Alarmanlage                              |Personenkontrolle beim Pförtner / Empfang      |
|Absicherung von Gebäudeschächten         |Protokollierung der Besucher / Besucherbuch    |
|Automatisches Zugangskontrollsystem      |Schlüsselregelung / Schlüsselbuch              |
|Biometrische Zugangssperren              |Sorgfältige Auswahl von Sicherheitspersonal    |
|Chipkarten-/Transponder-Schließsystem    |Tragepflicht von Mitarbeiter- / Gästeausweisen |
|Lichtschranken / Bewegungsmelder         |Videoüberwachung der Zugänge                   |
|Manuelles Schließsystem                  |                                               |
|Schließsystem mit Codesperre             |                                               |
|Sicherheitsschlösser                     |                                               | 

## 2. Zugangskontrolle
| Technische Massnahmen                   | Organisatorische Massnahmen                   |
|-----------------------------------------|-----------------------------------------------|
|Authentifikation mit Benutzer + Passwort |Benutzerberechtigungen verwalten               |
|Authentifikation mit biometrischen Daten |Erstellen von Benutzerprofilen                 | 
|Einsatz von Anti-Viren-Software          |Passwortvergabe / Passwortregeln               |
|Einsatz von Firewalls                    |Personenkontrolle beim Pförtner / Empfang      |
|Einsatz von Mobile Device Management     |Protokollierung der Besucher / Besucherbuch    |
|Einsatz von VPN-Technologie              |Schlüsselregelung / Schlüsselbuch              |
|Gehäuseverriegelungen                    |Sorgfältige Auswahl von Reinigungspersonal     |
|Sperren von externen Schnittstellen (z.B.|Sorgfältige Auswahl von Sicherheitspersonal    |
|USB-Anschlüsse)                          |                                               |
|Verschlüsselung von Datenträgern         |                                               |
|Verschlüsselung von Smartphones          |                                               |

## 3. Zugriffskontrolle
| Technische Massnahmen                   | Organisatorische Massnahmen                   |
|-----------------------------------------|-----------------------------------------------|
|Einsatz von Aktenvernichtern             |Anzahl der Administratoren auf das             |
|                                         |„Notwendigste“ reduzieren                      |
|Ordnungsgemäße Vernichtung von           |Einsatz von Dienstleistern zur Akten- und      |
|Datenträgern (DIN 32757)                 |Datenvernichtung (möglichst mit Zertifikat)    |
|Physische Löschung von Datenträgern vor  |Erstellen eines Berechtigungskonzepts          |
|deren Wiederverwendung                   |                                               |
|Protokollierung der Vernichtung von Daten|Passwortrichtlinie inkl. Länge und Wechsel     |
|Protokollierung von Zugriffen auf        |                                               |
|Anwendungen, insbesondere bei der        |Sichere Aufbewahrung von Datenträgern          |
|Eingabe, Änderung und Löschung von Daten |                                               |
|Verschlüsselung von Datenträgern         |Verwaltung der Benutzerrechte durch            |
|                                         |Systemadministratoren                          |
|Verschlüsselung von Smartphones          |                                               |

## 4. Weitergabekontrolle
| Technische Massnahmen                   | Organisatorische Massnahmen                   |
|-----------------------------------------|-----------------------------------------------|
|                                         |Dokumentation der Empfänger von Daten und      |
|Einrichtungen von VPN-Tunneln            |der Zeitspannen der geplanten Überlassung      |
|                                         |bzw. vereinbarter Löschfristen                 |
|E-Mail-Verschlüsselung                   |Erstellen einer Übersicht von regelmäßigen     |
|                                         |Abruf- und Übermittlungsvorgängen              |
|Sichere Transportbehälter/-verpackungen  |Sorgfältige Auswahl von Transportpersonal      |
|                                         |und –fahrzeugen                                |
|                                         |Weitergabe von Daten in anonymisierter oder    |
|                                         |pseudonymisierter Form                         |

## 5. Eingabekontrolle
## 6. Auftragskontrolle
## 7. Verfügbarkeitskontrolle
## 8. Trennungsgebot
### 5.-8. [Checkliste_Datenschutz audatis](https://www.audatis.de/wp-content/uploads/Checkliste_Datenschutz_TOM_nach_9_BDSG.pdf)
