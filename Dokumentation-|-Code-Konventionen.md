## Allgemein
1. Das gesamte Program wird **ausschließlich** in **Englisch** geschrieben!

## Klassen & Interfaces
1. Bezeichner in **PascalCase**: `public class EinBeispiel`
<br>**Erster Buchstabe GROSS!**
2. Klassenbeschreibung in **JavaDoc** Kommentar:
```java
/**
 * A vocable
 */
public class Vocable { }
```

## Attribute
1. Bezeichner in **camelCase**: `private int einBeispiel` 
<br>**Erster Buchstabe KLEIN!**
2. Attribute sind grundsätzlich `private`!

## Methoden
1. Bezeichner in **camelCase**: `public void einBeispiel() { }`
<br>**Erster Buchstabe KLEIN!**
2. Methodenbeschreibung in **JavaDoc** Kommentar:
<br>(Ausgeschlossen sind `Getter` und `Setter`)
```java
/**
 * Constructor for initiating a new Vocable
 * @param key The query
 * @param values The different answer possibilities
 * @param helper The tip if the User doesn't know the answer
 */
public Vocable(String key, ArrayList<String> values, String helper) {
    this.key = key;
    this.values = values;
    this.helper = helper;
    level = 0;
}     
```