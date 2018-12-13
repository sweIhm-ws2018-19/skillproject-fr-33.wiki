![Fluss-Diagramm](FlussdiagrammSprint2.png)

Alexa soll folgende Sprachausgaben machen (und damit auf welche Eingaben reagieren):

## Willkommen (Start des Skills)

> Hallo zum Reisequiz 0.1.0! Schön, dass du da bist! Wieviele Spieler sollen mitspielen?

-> leitet gleich in die Erstellung einer Runde ein statt zu fragen ob es los gehen soll

## (Gar nichts verstanden)

> Tut mir leid, das weiss ich nicht. Sage einfach Hilfe.

## Hilfe 

> In diesem Quiz werden dir Fragen zu bestimmten Regionen und Städten gestellt. Du kannst deine Route berechnen lassen oder eine bestimmte Region wählen. Jede Quizrunde werden dir 2 Fragen gestellt. Für jede korrekte Antwort erhältst du Punkte. Wähle die Anzahl der Spieler wenn du das Quiz startest. Du kannst alleine oder in einer Gruppe von bis zu fünf Spielern spielen.

## Runde erstellen

(wenn eine Spielerzahl eingegeben wurde)

> * Wir spielen mit 1 Spielern.
> * Wir spielen mit 2 Spielern.
> * Wir spielen mit ... Spielern.
> * Das ist leider keine gültige Spielerzahl.

-> TODO: Spielernamen

(wenn noch keine Spielerzahl festgelegt wurde)

> Mit wie vielen Spielern möchtest du spielen?

(wenn eine Region eingegeben wurde)

> * In ... kenne ich mich leider nicht aus.
> * ???

(wenn noch keine Region festgelegt wurde)

> Über welche Region möchtest du spielen?

(zu Beginn der Runde)

> * Los gehts!
> * ???

## Frage stellen

(wenn es keine noch nicht gestellten Fragen mehr gibt)

> Tut mir leid, ich habe keine neuen Fragen mehr. 

## Antwort akzeptieren

(wenn ...)

> Ich habe noch gar nichts gefragt.

(wenn richtig)

> * Super!
> * Wahnsinn!
> * Spitze!
> * Toll!

(wenn falsch)

> * Falsch!
> * ???
-> TODO: richtige Antwort [#29](/sweIhm-ws2018-19/skillproject-fr-33/issues/29)

(danach)

> Übrigens, {Info}.

-> TODO: [#35](/sweIhm-ws2018-19/skillproject-fr-33/issues/35)

## Ende

(Ende der Runde)

> Die Runde ist zu Ende.

-> Punktestände werden ausgegeben.
-> TODO: "soll es weitergehen?" [#38](/sweIhm-ws2018-19/skillproject-fr-33/issues/38)

(Ende des Spiels)

> ???

-> TODO: Level werden ausgegeben [#34](/sweIhm-ws2018-19/skillproject-fr-33/issues/34)

(wenn man "stop" sagt oder nach dem Ende des Spiels und der Ausgabe der Level)

> Auf Wiedersehen, bis zum nächsten mal.

## Wiederholen

Nochmal, wer ist dran, welche Antworten gibt es?

(wenn der Befehl "wiederhole" gegeben wird ohne bereits gestellte Frage)
> Ich habe nichts das ich im Moment wiederholen kann."

-> die Frage mitsamt aller Antworten wird erneut ausgegeben.
-> zusätzlichen Äußerungen?