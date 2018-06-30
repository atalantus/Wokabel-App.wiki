## `class Vocable`
Eine Vokabel.
### Attribute
- `String key`: Der Abfrage-Wert (z.B. `walk`)
- `ArrayList<String> values`: Die verschiedenen Antwort-Werte (z.B. `gehen, laufen, spazierengehen`)
- `String helper`: Die Eselsbrücke
- `int level`: Das Level der Vokabel (Je besser der User die Vokabel kann, desto höher ist das Level)
- `String id`: Die ID der Vokabel. Beginnend mit `V[UUID]`.
### Methoden
- `public Vocable(String key, ArrayList<String> values, String helper)`: Konstruktor für **NICHT VORHANDENE** Vokabel
- `public Vocable(String key, ArrayList<String> values, String helper, String id, int level)`: Konstruktor für **VORHANDENE** Vokabel

## `class Language`
Organisiert mehrere [Unit](#unit)s.
<br>z.B. Eine `Language` wäre zum Beispiel "Englisch". Diese `Language` enthält dann die verschiedenen [Unit](#unit)s.
### Attribute
- `String name`: Der Name/Identifier
- `Hashtable<String, Unit> units`: Die [Unit](#unit)s
- `String id`: Die ID der Language. Beginnend mit `L[UUID]`
### Methoden
- `public Language(String name)`: Konstruktor für **NICHT VORHANDENE** Language
- `public Language(String name, String id, Hashtable<String, Unit> units)`: Konstruktor für **VORHANDENE** Language

## `class Unit`
Eine Gruppe für bestimmte Vokabeln.
<br>z.B. Eine bestimmte Englisch Unit.
### Attribute
- `String name`: Der Name/Identifier
- `Hashtable<String, Vocable> vocables`: Die Vokabeln
- `String id`: Die ID der Subgroup. Begginend mit `U[UUID]`
### Methoden
- `public Unit(String name)`: Konstruktor für **NICHT VORHANDENE** Unit
- `public Unit(String name, String id, Hashtable<String, Vocable> vocables)`: Konstruktor für **VORHANDENE** Unit