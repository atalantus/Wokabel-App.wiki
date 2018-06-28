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

## `class Supergroup`
Organisiert mehrere [Subgroup](#subgroup)s.
<br>z.B. Eine `Supergroup` wäre zum Beispiel "Englisch". Diese `Supergroup` enthält dann die verschiedenen Units als [Subgroup](#subgroup)s.
### Attribute
- `String name`: Der Name/Identifier
- `Hashtable<String, Subgroup> supgroups`: Die [Subgroup](#subgroup)s
- `String id`: Die ID der Supergroup. Beginnend mit `P[UUID]`
### Methoden
- `public Supergroup(String name)`: Konstruktor für **NICHT VORHANDENE** Supergroup
- `public Supergroup(String name, String id, Hashtable<String, Subgroup> subgroups)`: Konstruktor für **VORHANDENE** Supergroup

## `class Subgroup`
Eine Gruppe für bestimmte Vokabeln.
<br>z.B. Eine bestimmte Englisch Unit.
### Attribute
- `String name`: Der Name/Identifier
- `Hashtable<String, Vocable> vocables`: Die Vokabeln
- `String id`: Die ID der Subgroup. Begginend mit `B[UUID]`
### Methoden
- `public Subgroup(String name)`: Konstruktor für **NICHT VORHANDENE** Subgroup
- `public Subgroup(String name, String id, Hashtable<String, Vocable> vocables)`: Konstruktor für **VORHANDENE** Subgroup

## `class SaveLoadPreferences`
Klasse um Dateien lokal zu speichern und abzufragen. Daten bestehen dabei immer aus einem Key(String) und den entsprechenden Daten(int)
### Attribute
- `SharedPreferences Pref`: Der Pfad zu einem File bzw. zu einem Standardfile
- `SharedPreferences.Editor editor`: der Editor für das Schreiben
- `User user`: Objekt der Klasse User, mit dem interagiert werden soll
### Methoden
- `public SaveLoadPreferences(User user)`: Konstruktor, der eine Referenz auf ein Objekt der Klasse User benötigt, um in dieses Objekt die gelesenen Daten zu schreiben bzw. aus diesem die Daten abzuspeichern
- `public void Save()`: liest Name und XP des User-Objekts aus und speichert diese ab
- `public void Load()`: schreibt den gespeicherten Wert an XP in das User-Objekt. Sollte der Name des User-Objekts keinen gespeicherten Wert haben, werden die XP automatisch auf 100 gesetzt.