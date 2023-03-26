# PHP (Hypertext Preprocessor)

- ## [Variablen]()
- ## [Arrays]()
- ## [phpstorm]()


## Variablen

## Arrays

## phpstorm
> Installation 
Für live server in debian linux :+1: 

```
$ sudo snap install phpstorm --classic
$ sudo apt-install php-cgi
```
### CGI: (Common Gateway Interface) 

- Spezifikations-"Protokoll" 
- Übertragung von Informationen zwischen Webserver und CGI-Programm.
  - ein CGI-Programm ist jedes Programm, das Daten entgegennimmt und zurückgibt,
    die der CGI-Spezifikation entsprechen.
- führt ein serverseitiges Skript (PHP, Perl, Python,...) auf HTTP-Anfrage aus
- sehr langsam im Vergleich zu Fast CGI
    - CGI mit nur wenigen Erweiterungen.
    - nicht mehr verfügbar, zugunsten des PHP-FPM

### PHP-FPM: (FastCGI Process Manager) 
- Läuft als eigenständiger FastCGI-Server.
- PHP-Schnittstelle für Webserver (Apache, Nginx...)
- ermöglicht Webservern, mit PHP zu interagieren.

### PHP-CLI (Command Line Interface)
- ermöglicht Interaktion mit PHP über das Terminal

