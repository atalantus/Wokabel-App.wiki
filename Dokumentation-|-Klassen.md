## `class Vocable`
Eine Vokabel.
### Attribute
- `String key`: Der Abfrage-Wert (z.B. `walk`)
- `ArrayList<String> values`: Die verschiedenen Antwort-Werte (z.B. `gehen, laufen, spazierengehen`)
- `String helper`: Die Eselsbrücke
- `int level`: Das Level der Vokabel (Je besser der User die Vokabel kann, desto höher ist das Level)
- `String id`: Die ID der Vokabel. Beginnend mit V[VokabelNummer]. (Jede Vokabel hat eine einzigartige ID)

## `class Supergroup`
Organisiert mehrere [Subgroup](#subgroup)s.
<br>z.B. Eine `Supergroup` wäre zum Beispiel "Englisch". Diese `Supergroup` enthält dann die verschiedenen Units als [Subgroup](#subgroup)s.
### Attribute
- `String name`: Der Name/Identifier
- `Hashtable<String, Subgroup> supgroups`: Die [Subgroup](#subgroup)s
- `String id`: Die ID der Supergroup. Beginnend mit P[Nummer]

## `class Subgroup`
Eine Gruppe für bestimmte Vokabeln.
<br>z.B. Eine bestimmte Englisch Unit.
### Attribute
- `String name`: Der Name/Identifier
- `Hashtable<Integer, Vocable> vocables`: Die Vokabeln
- `String id`: Die ID der Subgroup. Begginend mit B[Nummer]