## `class Vocable` ([Issue](https://github.com/atalantus/Wokabel-App/issues/7))
Eine Vokabel.
### Attribute
- `String key`: Der Abfrage-Wert (z.B. `walk`)
- `ArrayList<String> / String values`: Die verschiedenen Antwort-Werte (z.B. `gehen, laufen, spazierengehen`)
- `String helper`: Die Eselsbrücke
- `int level`: Das Level der Vokabel (Je besser der User die Vokabel kann, desto höher ist das Level)
- `String id`: Die ID der Vokabel. Beginnend mit `V[UUID]`.
- `String subgroupid` : Die ID der jeweiligen subgroup
### Methoden
- `public Vocable(String key, ArrayList<String> values, String helper, String subgroupid)`: Konstruktor für **NICHT VORHANDENE** Vokabel
- `public Vocable(String key, ArrayList<String> values, String helper, String id, int level, String subgroupid)`: Konstruktor für **VORHANDENE** Vokabel
- `public Vocable(String key, String values, String helper, String id, int level, String subgroupid)`: Konstruktor mit String als *Values*

## `class Supergroup` ([Issue](https://github.com/atalantus/Wokabel-App/issues/10))
Organisiert mehrere [Subgroup](#subgroup)s.
<br>z.B. Eine `Supergroup` wäre zum Beispiel "Englisch". Diese `Supergroup` enthält dann die verschiedenen Units als [Subgroup](#subgroup)s.
### Attribute
- `String name`: Der Name/Identifier
- `String id`: Die ID der Supergroup. Beginnend mit `P[UUID]`
### Methoden
- `public Supergroup(String name)`: Konstruktor für **NICHT VORHANDENE** Supergroup
- `public Supergroup(String name, String id)`: Konstruktor für **VORHANDENE** Supergroup

## `class Subgroup` ([Issue](https://github.com/atalantus/Wokabel-App/issues/8))
Eine Gruppe für bestimmte Vokabeln.
<br>z.B. Eine bestimmte Englisch Unit.
### Attribute
- `String name`: Der Name/Identifier
- `String supergroupid`: ID der entsprechenden Supergoup
- `String id`: Die ID der Subgroup. Begginend mit `B[UUID]`
### Methoden
- `public Subgroup(String name, String subgroupid)`: Konstruktor für **NICHT VORHANDENE** Subgroup
- `public Subgroup(String name, String id, String supergroupid)`: Konstruktor für **VORHANDENE** Subgroup