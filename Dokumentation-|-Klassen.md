
***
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
- `String icon`: Die Icon Ressource ID
### Methoden
- `public Supergroup(String name, String icon)`: Konstruktor für **NICHT VORHANDENE** Supergroup
- `public Supergroup(String name, String id, String icon)`: Konstruktor für **VORHANDENE** Supergroup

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

## `class Settings` ([Issue](https://github.com/atalantus/Wokabel-App/issues/31))
Schnittstelle zu den [SharedPreferences](https://developer.android.com/training/data-storage/shared-preferences).
<br>**Normale Benutzung nur über `WokabelApplication.sharedPreferences`!**
### Attribute
- `SharedPreferences sharedPrefs`: die Instanz der SharedPreferences
- `SharedPreferences.Editor editor`: Der Editor für die SharedPreferences
### Methoden
- `private Settings(Context context)`: Konstruktor für Settings
- `public static Settings getInstance(Context context)`: Gibt eine Instanz von Settings zurück und erzeugt diese, falls noch keine vorhanden ist
- `public void setString(String key, String value)`: setzt ein Key-Value-pair in der lokalen Datenspeicherung. value muss vom Typ String sein.
- `public void setInt(String key, int value)`: setzt ein Key-Value-pair in der lokalen Datenspeicherung. value muss vom Typ int sein.
- `public void setBoolean(String key, boolean value)`: setzt ein Key-Value-pair in der lokalen Datenspeicherung. value muss vom Typ boolean sein.
- `public String getString(String key)`
- `public int getInt(String key)`
- `public boolean getBoolean(String key)`
- `public void clear(String key)`: entfernt die Daten zugehörig zum key aus den SharedPreferences
- `public void clear()`: entfernt sämtliche Daten aus den SharedPreferences

## `class SettingsDefault` ([Issue](https://github.com/atalantus/Wokabel-App/issues/31))
Enthält alle Standardwerte der [`Settings`](https://github.com/atalantus/Wokabel-App/wiki/Dokumentation-%7C-Klassen#class-settings-issue). 

## `class VocabularyTest` ([Issue](https://github.com/atalantus/Wokabel-App/issues/4)) 

Der Abfragealgorithmus:
* Sortiert die Vokabln aus der gewünschten Vocablliste zufällig 
* Kontrolliert Antworten 

### Attribute 
* `Modes mode:` Der aktuelle Modes (zum Beispiel Key-Value) 
* `ArrayList<Vocable> randomsorted:` Zufällig sortierte Liste mit allen abzufragenden Vokabeln (je nach Können mit doppelten Vokabln)
* `Vocable currentVoc`: Aktuell ausgewählte Vocabel 
* `int timecount:` Zeit, die man für die Abfrage hat (Abhängig von Anzahl der Vokabeln und der Difficulty)
* `Difficulty dif:` Schwierigkeit in Zeit (NOTIME, EASY, NORMAL, HARD)

### Methoden 
* `public VocabularyTest(ArrayList<Vocable> input, Modes testMode):` Konstruktur, mit gewünschter Vocabelliste und gewünschten Abfragemodus 
* `public String getQuestion():` gibt neue Frage aus 
* `public String getHelper():` gibt den Helfer (zu der Frage) aus 
* `public String getAnswer():` gibt Antwort als String zurück **kontrolliert sie aber NICHT**
* `public boolean handleAnswer(String answer):` bearbeitet die Antwort (richtig oder falsch) **gibt NICHT die richtige Anwort zurück**