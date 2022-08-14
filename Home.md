# Welcome to the StoreMe wiki!

![Logo](https://github.com/NicoSchirmeier/StoreMe/blob/master/docs/StoreMeLogoFinal.png)

## Übersicht über die Applikation

Die Applikation dient der Planung und Inventur von Haushalten. Verbrauchsgüter und
andere Gegenstände können nach Belieben in Form von Items hinzugefügt und verwaltet
werden. Die Items werden in sogenannten Containern organisiert. Beim Erstellen eines
Items kann ein sogenanntes Item Template erzeugt werden. Dies erleichtert das erneute
Hinzufügen eines bereits existierenden Items und ermöglicht das Erstellen von Rezepten.
Rezepte können eine beliebige Anzahl von Item Templates enthalten. Die Templates in
Rezepten enthalten zusätzlich eine Mengen-Information. Recommended Recipes zeigt alle
kochbaren Rezepte an. Darüber hinaus verfügt die Applikation über ein Tagging System, mit
dem Items in Einkaufslisten und andere beliebige Tags gefiltert werden können.
Items verfügen außerdem über ein Ablauf- und Verbrauchsdatum. Wird dieses überschritten,
werden die entsprechenden Items in der Übersicht angezeigt. Die Elemente (außer der
Templates) können jederzeit aufgerufen und geändert/gelöscht werden. Alle Aktionen
werden bei Bestätigung direkt in den entsprechenden Json-Dateien gespeichert.

## Wie startet man die Applikation?

Die Applikation kann über die jar Releases in GitHub [heruntergeladen](https://github.com/NicoSchirmeier/StoreMe/releases/tag/JarReleases) werden.

Die StoreMe.jar kann über die Konsole ausgeführt werden.
Das Projekt benötigt Java 18 oder neuer.
Für Beispieldaten kann der data Ordner aus der entsprechenden Zip-Datei entpackt werden.
Dieser muss im selben Ordner wie die StroMe.jar Datei liegen.
Alternativ kann das Projekt über die IDE ausgeführt werden. Dazu müssen die vier Jackson
Libraries/Module in den Project Settings hinzugefügt werden. Diese befinden sich im
Projektordner unter plugins. Alles andere wird typischerweise durch IntelliJ automatisch
importiert oder als Import angeboten. Danach sollte die Main Methode ausgeführt werden
können.

## Technischer Überblick

- OpenJDK 18
  1. Dient als Basissprache und eignete sich besonders aufgrund von
     Vorerfahrung im Projektteam.
- Jackson für JSON Handling
  1. Wurde als alternative zu Gson gewählt, da Jackson ein Modul zur (De-)
     Serialisierung der Java Klasse LocalDate beinhaltet (Gson besitzt diese
     funktion nativ nicht). Es wurden keine weiteren Alternativen betrachtet.
- Jupiter für JUnit Testing
  1. Wurde ebenfalls auf Grund von Vorerfahrung eingesetzt. Jupiter besitzt
     außerdem eine native Unterstützung durch IntelliJ.