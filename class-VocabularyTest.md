### `class VocabularyTest` ([Issue](https://github.com/atalantus/Wokabel-App/issues/4)) 

Der Abfragealgorithmus:
* Sortiert die Vokabln aus der gewünschten Vocablliste zufällig 
* Kontrolliert Antworten 

## Attribute 
* `Modes mode:` Der aktuelle Modes (zum Beispiel Key-Value) 
* `ArrayList<Vocable> randomsorted:` Zufällig sortierte Liste mit allen abzufragenden Vokabeln (je nach Können mit doppelten Vokabln)
* `Vocable currentVoc`: Aktuell ausgewählte Vocabel 

## Methoden 
* `public VocabularyTest(ArrayList<Vocable> input, Modes testMode):` Konstruktur, mit gewünschter Vocabelliste und gewünschten Abfragemodus 
* `public String getQuestion():` gibt neue Frage aus 
* `public String getHelper():` gibt den Helfer (zu der Frage) aus 
* `public String getAnswer():` gibt Antwort als String zurück **kontrolliert sie aber NICHT**
* `public boolean handleAnswer(String answer):` bearbeitet die Antwort (richtig oder falsch) **gibt NICHT die richtige Anwort zurück**