# PHP (Hypertext Preprocessor)

- ## [Variablen](https://github.com/pytherik/FIAE-IT-Systemtechnik/wiki/PHP-(Hypertext-Preprocessor)#variablen)
- ## [Arrays](https://github.com/pytherik/FIAE-IT-Systemtechnik/wiki/PHP-(Hypertext-Preprocessor)#arrays)
- ## [phpstorm](https://github.com/pytherik/FIAE-IT-Systemtechnik/wiki/PHP-(Hypertext-Preprocessor)#phpstorm)
  - [Shortcuts](https://github.com/pytherik/FIAE-IT-Systemtechnik/wiki/PHP-(Hypertext-Preprocessor)#keyboard-shortcuts)


## Variablen

|Zeichen   |Funktion                 |
|----------|-------------------------|
|$a        |Dollarzeichen f. Variable|
|=         |Zuweisung                |
|==        |Vergleich                |
|===       |Vergleich incl. Datentyp |
|$a = &$b  |Referenzzuweisung (1)    |
|$a = $b   |Wertzuweisung     (2)    |

### (1) Call by reference
```php
$a = &$b; // $a referenziert $b, zeigt auf denselben Speicherplatz
          // das heißt: ändert sich $a, dann ändert sich auch $b
```
### (2) Call by value
```php
$a = $b   // $a bekommt den Wert von $b an neuem Speicherplatz
          // das heißt: ändert sich $a, dann bleibt $b wie sie ist
```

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

# Keyboard Shortcuts

### * = custom setting
| Aktion                               | Kurzbefehl                 | Aktion                               | Kurzbefehl                 |
|--------------------------------------|----------------------------|--------------------------------------|----------------------------|
| Open Settings                        | Strg + Alt + S             | Reformat Line                        | Alt + Shift + L            |
| Move Line                            | Alt + Shift + up, down     | Reformat File                        | Strg + Alt + Shift + L     |
| Delete Line                          | Strg + Y                   | Auto Indent                          | Strg + Alt + I             |
| Add Selection for next occurency     | Alt + J                    | Move Caret to matching brace         | Strg + Shift + M           |
| Unselect occurency                   | Alt + Shift + J            | *Show Emojis                         | AltGr + E                  | 
| Increase Fontsize                    | Alt + Shift + . (dot)      | *Hide Project Sidebar                | Alt + 1                    |
| Decrease Fontsize                    | Alt + Shift + , (comma)    |
| Toggle Case                          | Strg + Shift + U           |
| *Indent (unindent) Lines (selection) | Strg + Alt + Shift + 9 (8) | 
| Toggle Zen Mode                      | Strg + Alt + Shift + Z     |
| Toggle Insert/Overwrite Mode         | Einfg                      |
| Open/Close Terminal                  | F12, *Alt T                |
| *Soft Wrap                           | Alt + <                    |
| *Show/Hide Line Numbers              | Alt + Shift + >            |
| *New PHP File                        | AltGr + P                  |
| *New Stylesheet/CSS File             | AltGr + C                  |
| *New javaScript File                 | AltGr + S                  |





