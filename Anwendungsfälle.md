![Diagramm](AnwendungsfalldiagrammProject.png)

| Name | Route festlegen |
| --- | --- |
| Kurzbeschreibung | Nach Start der Skill wird die bevorzugte Spielweise - GPS Ortung oder keine Ortung - gespeichert und die Quizfragen abhängig davon gewählt. |
| Akteure | User |
| Auslöser | User startet den Skill (das Quiz) |
| Vorbedingungen | keine |
| Eingehende Informationen | Spielweise (GPS ja/nein) |
| Ergebnisse | Die Spielweise (Eingabe ja/nein) wird gespeichert. |
| Nachbedingungen | keine |
| Ablauf | <ol><li>Äußerung analysieren<li>Nach bevorzugter Spielweise fragen<li>Spieleinstellung (ja/nein) in Äußerung finden<li>Einstellung speichern |
| Erweiterungen | Route eingeben (?) |
| Alternative | Skill bittet Spieleinstellung zu wiederholen |

| Name | Spieleranzahl ermitteln |
| --- | --- |
| Kurzbeschreibung | Skill fragt User nach Anzahl der Mitspieler. Man kann einen bis fünf Spieler angeben. |
| Akteure | User |
| Auslöser | Spieleinstellung wurde gespeichert |
| Vorbedingungen | Route/Spieleinstellung wählen |
| Eingehende Informationen | Anzahl Spieler |
| Ergebnisse | Anzahl der Spieler wird gespeichert |
| Nachbedingungen | keine |
| Ablauf | <ol><li>Äußerung analysieren<li>Nach Anzahl der Spieler fragen<li>Spieleranzahl (1 bis 5) in Äußerung finden<li>Einstellung speichern |
| Erweiterungen | keine |
| Alternative | Skill bittet Spieleranzahl zu wiederholen |


| Name | Quizrunde spielen |
| --- | --- |
| Kurzbeschreibung | Quizfragen werden fünf mal hintereinander gestellt, mit jeweils drei Antwortmöglichkeiten. Für richtig beantwortete Fragen gibt es Punkte. Danach endet die Runde und die erreichten Punkte werden ausgegeben. |
| Akteure | User (Anzahl Spieler) |
| Auslöser | Spielstart nach Angabe der Spieleranzahl |
| Vorbedingungen | Spieleranzahl und Spieleinstellung (GPS?) |
| Eingehende Informationen | Antwortmöglichkeiten a, b oder c |
| Ergebnisse | Ausgabe der Punkte |
| Nachbedingungen | keine |
| Ablauf | <ol><li>Äußerung analysieren<li>Nach Antwortwahl (a,b,c) in Äußerung suchen<li>Ausgabe ob Frage richtig beantwortet wurde<li>Punktezahl für Frage speichern<li>Nächste Frage stellen(x4)<li>Ausgabe der erreichten Punkte |
| Erweiterungen | keine |
| Alternative | Erneut Antwort anfragen falls diese nicht verstanden/gefunden wurde |


| Name | Hilfe aufrufen |
| --- | --- |
| Kurzbeschreibung | Hilfestellung zur App aufrufen |
| Akteure | User |
| Auslöser | Der Akteur bittet Skill um Hilfe |
| Vorbedingungen | keine |
| Eingehende Informationen | Anfrage des Akteurs |
| Ergebnisse | Hilfestellung zur Skill |
| Nachbedingungen | keine |
| Ablauf | <ol><li>Äußerung analysieren<li>Hilfe bereitstellen |
| Erweiterungen | keine |
| Alternative | keine |