# PHP (Hypertext Preprocessor)

- ## [Variablen](https://github.com/pytherik/FIAE-IT-Systemtechnik/wiki/PHP-(Hypertext-Preprocessor)#variablen)
- ## [Arrays](https://github.com/pytherik/FIAE-IT-Systemtechnik/wiki/PHP-(Hypertext-Preprocessor)#arrays)
- ## [Funktionen](https://github.com/pytherik/FIAE-IT-Systemtechnik/wiki/PHP-(Hypertext-Preprocessor)#funktionen-1)
- ## [OOP](https://github.com/pytherik/FIAE-IT-Systemtechnik/wiki/OOP)
- ## [phpstorm](https://github.com/pytherik/FIAE-IT-Systemtechnik/wiki/PHP-(Hypertext-Preprocessor)#phpstorm)
  - [Shortcuts](https://github.com/pytherik/FIAE-IT-Systemtechnik/wiki/PHP-(Hypertext-Preprocessor)#keyboard-shortcuts)


## Variablen

|Zeichen   |Funktion                 |
|----------|-------------------------|
|$a        |Dollarzeichen f. Variable|
|=         |Zuweisung                |
|==        |Vergleichsoperator       |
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
$a = $b;   // $a bekommt den Wert von $b an neuem Speicherplatz
           // das heißt: ändert sich $a, dann bleibt $b wie sie ist
```
- Variablen mit nur einem Wert sind 'Primitive Variablen (primitives)'  
  - ein Datentyp, der im Kontext automatisch gecastet werden kann
- Arrays und Objekte haben meist mehrere Werte, die verschidenene Datentypen  
  haben können
- das Zuweisen von Speicherplatz heisst Allokation (allocation)
## Arrays
### Erstellen eines numerischen Arrays
> Numerische Arrays sind indiziert, das heißt auf die in ihnen gespeicherten Werte  
> kann über einen numerischen Index zugegriffen werden, während die Werte  
> assoziativer Arrays über deren Schlüsselwörter (keys) ausgelesen werden.   

```php
$arr1 = array();  // veraltete Methode
$arr2 = [];       // beide Arrays sind leer

$arr3 = ['eins', 2, 'drei']; 
echo $arr3[0];    // Ausgabe: eins
echo $arr3[1];    // Ausgabe: 2
echo $arr3[2];    // Ausgabe: drei
```
- Indizes sind fortlaufende Integer
- bei Löschungen entstehen Lücken in der Numerierung
- manuelle indizierung ist frei wählbar
  - $arr4[2] = 'hallo'; // $arr4[0] und $arr4[1] haben keine Werte

### Hinzufügen neuer Werte
fügt einen neuen Wert mit Index = lastIndex + 1 hinzu:
```php
$arr3[] = 4;             // $arr3[3] hat nun den Wert 4

echo "<pre>";
print_r($test);
echo "</pre>";   
//* Ausgabe Array
            (
                 [0] => eins
                 [1] => 2
                 [2] => drei
                 [3] => 4
            ) *//
```
mehrere Werte hinzufügen und löschen eines Wertes:
```php
array_push($arr3, 'fünf', 6);
unset($arr3[4]);

echo "<pre>";
print_r($arr3);
echo "</pre>";Array
// Index [3] ist nicht mehr vorhanden!
//* Ausgabe (
                [0] => eins
                [1] => 2
                [2] => drei
                [4] => fünf
                [5] => 6
            ) *//
```
## Array Verschachtelung
> Mehrdimensionale Arrays  
```php
$arr1 = [1, 2];
$arr2 = [3, 4];
$arr3 = [5, 6];
$arr4 = [7, 8];

print_r($arr1);
Array
(
    [0] => 1
    [1] => 2
)

$arr2D_one = [$arr1, $arr2];
$arr2D_two = [$arr3, $arr4];

print_r($arr2D_one);
Array
(
    [0] => Array
        (
            [0] => 1
            [1] => 2
        )

    [1] => Array
        (
            [0] => 3
            [1] => 4
        )
)

$arr3D = [$arr2D_one, $arr2D_two];

print_r($arr3D);
Array
(
    [0] => Array
        (
            [0] => Array
                (
                    [0] => 1
                    [1] => 2
                )
            [1] => Array
                (
                    [0] => 3
                    [1] => 4
                )
        )

    [1] => Array
        (
            [0] => Array
                (
                    [0] => 5
                    [1] => 6
                )
            [1] => Array
                (
                    [0] => 7
                    [1] => 8
                )
        )
)
```
## Arrays erstellen und Zugriff auf Werte
### Beispielcode
- [Arrays füllen und lesen](https://github.com/pytherik/FIAE-IT-Systemtechnik/blob/main/bbq-arbeit/array_loop/Zahlenreihen_forI_array.php)
## Array functions
### array_sum
[PHP Manual: array functions](https://www.php.net/manual/en/ref.array.php)
```php
echo array_sum([1,2.3,'hallo',6]); // Strigs haben den Wert 0
9.3                                
echo array_sum(['eins', 'plus', 'eins']);
0
echo array_sum([0x10, 0x30]);      // funktioniert mit Hexadezimalzahlen
64                                 
echo array_sum([0b1111, 0b0101]);  // und auch binär!
20                                 
```
### array_merge
```php
$arr1 = [1, 'zwei', 3.4];
$arr2 = [0x64, 0b11001000, 300];

$arr3 = array_merge($arr1, $arr2);

print_r($arr3);

Array
(
    [0] => 1
    [1] => zwei
    [2] => 3.4
    [3] => 100
    [4] => 200
    [5] => 300
)
```
### explode
```php
$arr = explode(',', "eins, zwei, drei, vier");

print_r($arr);

Array
(
    [0] => eins
    [1] =>  zwei
    [2] =>  drei
    [3] =>  vier
)
```
### implode
```php
$str = implode('-',$arr);

print_r($str);

eins- zwei- drei- vier
```
## Funktionen
### Funktionsaufbau
```php
                Datentypen der Argumente
              ↓¯¯¯¯¯¯¯¯¯¯¯¯↓¯¯¯¯¯¯¯¯¯¯¯¯↓   
Funktionsname ↓   Arg      ↓    Arg     ↓    Arg      Rückgabe Datentyp
          ↓   ↓    ↓       ↓     ↓      ↓     ↓       ↓
function foo(int $var1, string $var2, array $arr1): array   // void für *keinen* Rückgabewert

{                                        
                                         //
  return $array = [$var1, $var2, $arr1]; // Funktionsrumpf
                                         //
}                                        
Funktionsaufruf
↓   Parameter   Parameter
↓   ↓   ↓        ↓  
foo(1, 'zwei', ['drei', 4]);
```
- Funktionsaufruf über Funktionsname
  - Übergabe von Parametern
- Funktion nimmt Parameter als Argumente entgegen
- Code im Funktionsrumpf braucht nicht zwingend Argumente
- Funktionen müssen keinen Rückgabewert haben (void)
- Argumente haben ihren Geltungsbereich nur innerhalb der Funktion
  - es sei denn, sie werden per Referenz übergeben ([Beispiel: dot2Comma3d&reference](https://github.com/pytherik/FIAE-IT-Systemtechnik/blob/main/bbq-arbeit/random/dot2Comma3d%26reference.php))
  - dann ändert sich der Wert der Argumente auch außerhalb der Funktion 
- Anzahl der Argumente kann auch beliebig sein ([Beispiel: func_get_args](https://github.com/pytherik/FIAE-IT-Systemtechnik/blob/main/bbq-arbeit/functions/func_get_args.php))

## phpstorm
> Installation 
Für live server in debian linux 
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
| Aktion                               | Kurzbefehl Linux            | Windows                    |
|--------------------------------------|-----------------------------|----------------------------|
| Open Settings                        | Strg + Alt + S              |                            |
| Move Line                            | Alt + Shift + up, down      |                            |
| Delete Line                          | Strg + Y                    |                            |
| Add Selection for next occurency     | Alt + J                     |                            |
| Unselect occurency                   | Alt + Shift + J             |                            |
| Increase Fontsize                    | Alt + Shift + . (dot)       |                            |
| Decrease Fontsize                    | Alt + Shift + , (comma)     |                            |
| Toggle Case                          | Strg + Shift + U            |                            |
| *Indent (unindent) Lines (selection) | Strg + Alt + Shift + 9 (8)  |                            |
| Toggle Zen Mode                      | Strg + Alt + Shift + Z      |                            |
| Toggle Insert/Overwrite Mode         | Einfg                       |                            |
| Open/Close Terminal                  | F12, *Alt T                 |                            |
| *Soft Wrap                           | Alt + <                     | Strg + Alt + Shift + Minus |
| *Show/Hide Line Numbers              | Alt + Shift + >             |                            |
| *New PHP File                        | AltGr + P                   | Strg + Alt + ß             |
| *New Stylesheet/CSS File             | AltGr + C                   | Strg + Alt + 0             |
| *New javaScript File                 | AltGr + S                   | Strg + Alt + 9             |
| Reformat Line                        | Alt + Shift + L             |                            |
| Reformat File                        | Strg + Alt + Shift + L      |                            |
| Auto Indent                          | Strg + Alt + I              |                            |
| Move Caret to matching brace         | Strg + Shift + M            |                            |
| *Show Emojis                         | AltGr + E                   |                            |
| *Hide Project Sidebar                | Alt + 1                     |                            |
| Rename file                          | Shift + F6                  |                            |
| Comment line                         | Strg + # / Strg + Shift + 7 |                            |
| Comment multiple lines               | Strg + Shift + #            |                            | 
| *Close other tabs                    | Strg + Shift + 2            | Alt + Shift + 2            |
| *Close tabs to the left              | Strg + Shift + 1            | Alt + Shift + 1            |
| *Close tabs to the right             | Strg + Shift + 3            | Alt + Shift + 3            |
| *Reopen closed tab                   | Strg + Shift + Alt + Q      |                            |
| *Close tab                           | Alt + W                     |                            |
| Move function, method, section ...   | Strg + Shift + up/down      |                            |
| *Surround selection with ...         | AltGr + T                   | Strg + Alt + T             |
| Save as live template                | AltGr + Shift + T           | Strg + Alt + Shift + S     |