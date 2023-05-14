# Diagramme

- ## [UML Unified Modeling Language](https://github.com/pytherik/FIAE-IT-Systemtechnik/wiki/Diagramme#unified-modeling-language-uml)
  - ### [Use-Case-Diagramm](https://github.com/pytherik/FIAE-IT-Systemtechnik/wiki/Diagramme#use-case-diagramm-anwendungsfall-diagramm)
  - ### [Sequenzdiagramm](https://mi-learning.mi.hs-offenburg.de/SWE/UML/sequenzDiagramm/fakten/index.html)
  - ### [Klassendiagramm]
- ## [EPK Ereignisgesteuerte Prozesskette](https://github.com/pytherik/FIAE-IT-Systemtechnik/wiki/Diagramme#epk-ereignisgesteuerte-prozesskette-1)
- ## [PAP Programmablaufplan](https://github.com/pytherik/FIAE-IT-Systemtechnik/wiki/Diagramme#pap-programmablaufplan-1)
- ## [ER Entity Relations Model](https://github.com/pytherik/FIAE-IT-Systemtechnik/wiki/Diagramme#er-diagramm-entity-relations)

# Unified Modeling Language (UML)

## UML Diagramm-Hierarchie

![UML-Diagrammhierarchie](https://user-images.githubusercontent.com/62411607/227722947-b2daf164-307d-44b8-a585-fe5d55954750.png)

- ### Klassendiagramm
  - das zentrale Modell spezifiziert den strukturellen Aufbau eines Systems.  
    Es enthält alle relevanten Strukturzusammenhänge und Datentypen.
- ### Objektdiagramm
  - zeigt die Objekte und ihre Attributbelegungen zu einem bestimmten Zeitpunkt.  
    Dabei können Mengenverhältnisse sehr gut dargestellt werden
- ### Komponentendiagramm
  - zur Darstellung der Systemstruktur in Komponenten zur Laufzeit.  
    Es handelt sich um eine ausführungsorientierte Sichtweise.
- ### Verteilungsdiagramm
  - zeigt die Zuordnung von Software-Komponenten auf Hardware-Knoten.
- ### Kompositions-Strukturdiagramm
  - beschreibt die interne Struktur einer Klasse oder Komponente genauer   
    und die Interaktionsbeziehungen zu anderen Systembestandteilen.
- ### Paketdiagramm
  - gliedert große UML-Modelle in Pakete. Damit wird eine Strukturierung des Systems erreicht.
- ### Profildiagramm
  - Anpassung des UML-Metamodells an unterschiedliche Plattformen.
- ### [Use-Case-Diagramm](https://mi-learning.mi.hs-offenburg.de/SWE/UML/useCase/fakten/index.html)
  - repräsentiert die Benutzersicht auf das System. Dabei beschreiben Anwendungsfälle (Use Cases)  
    das Zusammenwirken von Aktoren (Menschen, andere Systeme) mit dem System.
- ### Zustandsautomat
  - ist eine Sicht auf das Verhalten. Modelliert wird welche Zustände ein Objekt,  
    Interface, etc. bei welchen Ereignissen annehmen kann?
- ### Aktivitätsdiagramm
  - detaillierte Darstellung von Abläufen im System inklusive Nebenläufigkeiten  
    oder alternativen Entscheidungswegen.
- ### [Sequenzdiagramm](https://mi-learning.mi.hs-offenburg.de/SWE/UML/sequenzDiagramm/fakten/index.html)
  - stellt den zeitlichen Ablauf des Informationsaustausches zwischen beliebigen  
    Kommunikationspartnern eines Systems dar.
- ### Interaktionsübersichtsdiagramm
  - verbindet die Interaktionsdiagramme auf einer Top-Level-Ebene und dient dabei  
    der Strukturierung von Interaktionsdiagrammen.
- ### Timing-Diagramm
  - visualisiert das exakte zeitliche Verhalten und die zeitliche  
    Synchronisation von Klassen, Schnittstellen, etc.  
    Dieses Diagramm ist für zeitkritische Systeme wichtig.
- ### Kommunikationsdiagramm
  - stellt den Informationsaustausch auf mittlerem Abstraktionsniveau dar.  
    Dabei steht der Überblick im Vordergrund.

## Use-Case Diagramm (Anwendungsfall-Diagramm)
> Zeigt das externe Verhalten eines Systems aus Sicht des Nutzers  
> Die Use-Case-Analyse ist ein wichtiger Teil der Anforderungsanalyse mit dem Ziel  
> eine Beschreibung des gewünschten Systemverhaltens zu erhalten.  
> Dabei erfolgt die Einigung mit dem Auftraggeber auf einen präzisen Leistungsumfang.

[Quelle HS Offenburg](https://mi-learning.mi.hs-offenburg.de/SWE/UML/useCase/fakten/index.html)

## Klassendiagramm
[Link zum Wikipedia Artikel](https://de.wikipedia.org/wiki/Klassendiagramm)
![Screenshot_20230514_100831](https://github.com/pytherik/FIAE-IT-Systemtechnik/assets/62411607/f76bea32-38e7-4832-ba31-0bf8263cf1a7)

# EPK (Ereignisgesteuerte Prozesskette)
Event Driven Process Chain   
> Das Modell wurde 1992 von einer Arbeitsgruppe der Universität des Saarlandes rund um August-Wilhelm Scheer entwickelt.

- Darstellungsweise zur Modellierung von Prozessen einer Organisation
- grafisch Darstellung zur systematischen Erfassung und Optimierung betrieblicher Vorgänge
  - Syntaxregeln
  - auf Logik basierendes Konzept
- eindeutige Beschreibung laufender Prozesse
- wesentliches Element der Architektur integrierter Informationssysteme (ARIS).
- vielschichtiges, übersichtliches Gesamtkonstrukt
- Prozesse lassen sich einzeln nachverfolgen
- zeitlich logischer Ablauf gut nachvollziehbar
- Teilbereiche leichter zu analysieren

### Grundelemente

- **Ereignisse** 
  - Eintreten eines betriebswirtschaftlichen Zustandes, der eine Aktivität auslöst.
- **Funktionen** 
  - Aktivität, auf ein Ereignis folgt eine Funktion
- **Konnektoren** 
  - Verknüpfung durch 3 logische Operatoren (UND, ODER, exklusives ODER)

Konnektoren, Ereignisse und Funktionen in verschiedenen Reihenfolgen hintereinander angeordnet  
ergeben eine Prozesskette. 

### Zusätzliche Elemente eEPK (erweiterte ereignisgesteuerten Prozesskette) 
- Organisations-
- Daten- 
- Leistungsmodellierung
![EPK_quiz](https://user-images.githubusercontent.com/62411607/227729476-f5d82970-28d6-4289-a7c2-83420c1c94b6.png)

# PAP (Programmablaufplan)
![PAP_Switch](https://user-images.githubusercontent.com/62411607/227731231-18f3d86c-fdee-4cb0-b1ad-54cd414cc06f.png)
an)

# ER Diagramm (Entity Relations)