# Mysql / MariaDB

## SQL - Structured Query Language
> SQL ist ein Sprachstandard nach ANSI/ISO aus den 80er Jahren, den die  
> meisten Datenbanken verwenden. Es gibt Verschiedene 'Dialekte' von denen keiner  
> voll kompatibel zu SQL ist. Deswegen müssen beim Umzug von Daten in eine  
> Datenbank eines anderen Anbieters Anpassungen in der Syntax erfolgen.
### Dialekte
[weitere Infos zu SQL-Dialekten](https://learnsql.com/blog/what-sql-dialect-to-learn/)
- standard SQL
- PostgreSQL
- Microsoft SQL Server
- Mysql
- Oracle

Die jeweiligen Befehle aller Dialekte können in fünf Kategorien eingeordnet werden:
  - ### [DDL (Data Definition Language)](https://github.com/pytherik/FIAE-IT-Systemtechnik/wiki/Mysql,-MariaDB#data-definition-language-ddl)
  - ### [DQL (Data Query Language)](https://github.com/pytherik/FIAE-IT-Systemtechnik/wiki/Mysql,-MariaDB#data-query-language-dql)
  - ### [DML (Data Manipulation Language)](https://github.com/pytherik/FIAE-IT-Systemtechnik/wiki/Mysql,-MariaDB#data-manipulation-language-dml)
  - ### [DCL (Data Control Language)](https://github.com/pytherik/FIAE-IT-Systemtechnik/wiki/Mysql,-MariaDB#data-control-language-dcl)
  - ### [TCL (Transaction Control Language)](https://github.com/pytherik/FIAE-IT-Systemtechnik/wiki/Mysql,-MariaDB#transaction-control-language-tcl)
  - ### [Kommando-Tabelle](https://github.com/pytherik/FIAE-IT-Systemtechnik/wiki/Mysql,-MariaDB#kommandos-auf-einen-blick)  
[Quelle geeksforgeeks](https://www.geeksforgeeks.org/sql-ddl-dql-dml-dcl-tcl-commands/)  

## Data Definition Language (DDL)

DDL Befehle werden zur Erstellung eines Datenbank-Schemas benötigt. Mit ihnen können 
DBs erstellt, modifiziert und gelöscht werden. Die Anwendung dieser Kommandos obliegt
üblicherweise einem Administrator und nicht einem normalen Benutzer.
### DDL Kommandos
- CREATE
- DROP
- ALTER
- TRUNCATE
- COMMENT
- RENAME/CHANGE

## Data Query Language (DQL)

DQL ist eine Komponente der SQL-Anweisung, die es ermöglicht, Daten aus der Datenbank  
abzurufen und ihnen eine Ordnung zu geben.  
Sie beinhaltet die SELECT-Anweisung. Mit diesem Befehl können Daten aus der Datenbank abgerufen werden,  
um Operationen mit ihnen durchzuführen. Wenn ein SELECT auf eine Tabelle oder mehrere Tabellen  
angewendet wird, wird das Ergebnis in eine weitere temporäre Tabelle kompiliert, die vom Programm,  
d.h. einem Front-End, angezeigt oder empfangen wird. 

### DQL Kommando
- SELECT

## Data Manipulation Language (DML)

Zu ihr gehören die meisten SQL-Anweisungen. Es sind SQL-Befehle, die sich mit der Manipulation von Daten  
in der DB befassen.  Sie ist die Komponente der SQL-Anweisung, die den Zugriff auf Daten und die DB steuert.  
Grundsätzlich sind DCL-Anweisungen mit DML-Anweisungen gruppiert.

### DML Kommandos
- INSERT
- UPDATE
- DELETE
- LOCK

## Data Control Language (DCL)

Enthält Befehle wie GRANT und REVOKE, die sich hauptsächlich mit den Rechten, Berechtigungen  
und anderen Kontrollen des Datenbanksystems befassen.

### DCL Kommandos
- GRANT
- REVOKE

## Transaction Control Language (TCL)

Transaktionen fassen eine Reihe von Aufgaben zu einer einzigen Ausführungseinheit zusammen.  
Jede Transaktion beginnt mit einer bestimmten Aufgabe und endet, wenn alle Aufgaben der Gruppe  
erfolgreich abgeschlossen sind. Wenn eine der Aufgaben fehlschlägt, schlägt die Transaktion fehl.  
Daher hat eine Transaktion nur zwei Ergebnisse: Erfolg oder Misserfolg.  
Um die Ausführung einer Transaktion zu steuern werden folgende Kommandos verwendet:  

### TCL Kommandos
- BEGIN
- COMMIT
- ROLLBACK
- SAVEPOINT
- SET TRANSACTION

## Kommandos auf einen Blick

|DDL            |DQL           |DML           |DCL           |TCL            |
|---------------|--------------|--------------|--------------|---------------|
|CREATE         |SELECT        |INSERT        |GRANT         |BEGIN          |
|DROP           |              |UPDATE        |REVOKE        |COMMIT         |
|ALTER          |              |DELETE        |              |ROLLBACK       |
|TRUNCATE       |              |LOCK          |              |SAVEPOINT      |
|COMMENT        |              |              |              |SET TRANSACTION|
|RENAME/CHANGE  |              |              |              |               |

[mehr zu DDL, DQL, DML usw geeksforgeeks](https://www.geeksforgeeks.org/sql-ddl-dql-dml-dcl-tcl-commands/)