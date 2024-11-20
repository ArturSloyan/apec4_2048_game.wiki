# Pflichtenheft

## Einleitung

### Team

Team Name: ANH Games
Teamleiter: Nika Zupancic  
Mitglieder: Hilal Karsli, Artur Sloyan

### Kommunikation

Montags wird verbal besprochen, was letzte Woche passiert ist und ein neuer Plan für diese Woche wird erstellt.

### Zeitramen

Start des Projektes: 20. Nov 2024  
End des Projektes: 24. Jan 2025

Presentation: 27. Jan - 7. Feb (nicht sicher wann es stattfindet)

### Projekt

**Projekt Name:** 2048  
**Projekt Repo Name:** apec4_2048_game

#### Beschreibung:

Das Spiel ist ein interaktives Spiel, bei dem es das Ziel ist, durch das Verschieben von Blöcken mit Zahlen die Zahl 2048 zu erreichen. Der Spieler verliert, wenn das Spielfeld vollständig gefüllt ist und der Spieler keine weiteren Züge machen kann. Der Score von dem Spiel wird gespeichert und in eine Rangliste angezeigt.

## Antrag

### Spiel  
Das Spiel 2048 ist ein interaktives Spiel, bei dem es das Ziel ist, durch das Verschieben von Blöcken mit Zahlen die Zahl 2048 zu erreichen. Das Spielfeld besteht aus 16 Blöcken, aufgeteilt in vier Zeilen und vier Spalten.

Zu Beginn des Spiels werden zwei Blöcke mit der Zahl 2 zufällig auf dem Spielfeld platziert. Mit den Pfeiltasten (oben, unten, rechts und links) können die Blöcke in die jeweilige Richtung verschoben werden. Kommt es dabei zu einer Kollision von zwei Blöcken mit derselben Zahl, werden die Zahlen addiert und die beiden Blöcke verschmelzen zu einem neuen Block. Dieser neue Block zeigt dann die Summe der beiden ursprünglichen Zahlen an.
Beispiel: Wenn zwei Blöcke mit der Zahl 2 kollidieren, entsteht ein Block mit der Zahl 4.

Nach jedem Zug wird ein neuer Block mit der Zahl 2 (oder seltener mit der Zahl 4) zufällig auf einer freien Position im Spielfeld platziert. Das Spielfeld wird also im Laufe des Spiels immer voller. Der Spieler muss durch geschicktes Verschieben und Kombinieren der Blöcke Platz schaffen.

Der Spieler verliert, wenn das Spielfeld vollständig gefüllt ist und der Spieler keine weiteren Züge machen kann, bei denen Blöcke kollidieren.

### Score und Rangliste  
Nach jeder kollision wird zu dem jezigen Score die Kollisionnszahl addierd.  
Wenn das Spiel zur Ende kommt, wird der Score sich unter den eingelogten Benutzer speichern.

## Ziel

- die Spiellogik muss funktionieren
- schöne UI
- Login-Funktion
- Rangliste
- das Spiel am Ende auf dem Server hosten

## Systeme

Web
 - [React](https://react.dev/) übernimmt die Kontrolle über statische Elemente und UI-Komponenten wie Startbildschirm, Scoreboards oder Menüs (logic and compnents)
 - [Phaser](https://docs.phaser.io/phaser/getting-started/what-is-phaser) steuert das eigentliche Spiel in einem **Canvas**, das in die React-Komponenten eingebettet wird (game rendering)

Datenbank
 - [PostgreSQL](https://www.postgresql.org/)


## Meilsteine

to be continued
