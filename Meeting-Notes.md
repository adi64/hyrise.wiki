# 2018-01-17



* **Architektur-Bild** vorstellen, validieren, entscheiden
  * --> Gute Sache

* **Query Cache**
  * Was ist der Status in der SQLPipeline (Lawrence)?
    * --> Ist in Arbeit, nicht unser Problem, sollte in ca. einer Woche funktionieren
  * Sollen wir die SQLPipeline oder den SQLOperator nutzen?
    * --> SQLPipeline
  * Falls SQLPipeline: Wie implementieren wir das (alles cachen / nur einen Zustand rausgeben)?
    * --> Wsl. bekommen wir LQP (und PQP)
  * **Jan** zum Caching: wir werden zunächst, wie besprochen, LQP und PQP cachen. 

* **IndexScan**
  * Was ist da der Status, wer ist dafür verantwortlich?
    * --> Ist in Arbeit (Max Jendruk)
  * Einbau sollte nicht im Optimizer passieren (weil Code ist implementierungs-unabhängig)
    * --> aber Translator sollte solche Entscheidungen nicht fällen -> Regel im Optimizer: Wenn ein Index da ist, nutzen wir den IndexScan
  * Einbau evtl. im LQP-nach-PQP-Translator (wie in unserem Prototypen)
    * --> s.o.
  * Wie behandeln wir nicht-DictionaryColumns? Chunk-Liste jeweils an IndexScan und TableScan geben, Ergebnisse zusammenführen?
    * --> oui, sollte aber wie gesagt nicht unser Problem sein
  * Die ValidatorNode sollte höher im Operatorbaum platziert werden, da der IndexScan mit ReferenceColumns nichts anfangen kann. Wer macht das?
    * --> Könnten wir evtl. auch machen als PR in die Hyrise
    * --> Sollte so behandelt werden wie Predicates. Ist idR nicht sehr selektiv, sollte also eigentlich ans obere Ende -> OptimizerRule
    * **Jan** zu den Validate-Knoten: wir können davon ausgehen, dass diese uns nicht in die Quere kommen. Um dies erst einmal zu “simulieren”, können wir dafür sorgen, dass gar keine Validate-Knoten erstellt werden. Dies geschieht, wenn wir den zweiten Parameter (`use_mvcc`) im Konstruktor der `SQLPipeline` auf `false` setzen.
  * Der IndexScan kann nicht auf ReferenceColumns arbeiten
    * --> IndexScan erweitern, dass er bei ReferenceColumns die darunterliegende Tabelle nutzen kann und dann ein AND mit der ReferenceColumn. Ist aber tendenziell auch nicht unsere Aufgabe.
    * **Jan** zum Index-Scan: der kann mit ReferenceColumns weiterhin nicht umgehen. Die aktuell angestrebte Lösung würde so aussehen, dass alle Index-Scans auf der eigentlichen Tabelle scannen und das Ergebnis dann mit dem vorherigen Zwischenergebnis geschnitten/vereinigt wird. Die Umsetzung ist aber nicht geplant bisher und muss uns auch nicht weiter beschäftigen

* **TableStatistics** -> Moritz
  * ColumnStatistics werden nur generiert bei Aufrufen an estimate...() mit Query - warum kann ich die nicht auch so generieren?
    * --> Das passt für unseren Use-Case eigentlich ganz gut, da wir ja immer ein predicate haben, für das wir die selectivity wissen wollen.
  * Generierung von ColumnStatistics ist ziemlich krass langsam bei hochdistinkten Werten, kann hier gesampled werden oder so?
    * --> Ist okay, muss halt irgendwann (nachts?) generiert werden und dann sind sie ja da
  * **Jan** zu den Statistiken: Moritz weiß Bescheid, dass ihr ihn kontaktieren werdet

* **Desirability**-Metrik
  * Vorschlag: [-1,1]
    * --> Verschiedene Implementierungen, je nach Algorithmus? Ein Intervall für alle ist vielleicht nicht so super
  * Nicht immer normalisiert, sondern "absolut" betrachtet auf alle Queries im Cache?
    * --> Implementierungsabhängig, nicht vorher schon einschränken
  * Für laufende Kosten brauchen wir eine Änderungsrate
    * --> Im Chunk gibt es approximate invalid value count, aber keine wirklich Änderungs*rate* Aber: erstmal ignorieren

* **Time / Memory budget**
  * Wollen wir absolute Werte (Bytes / Sekunden)?
    * --> absolut ist sinnvoll
  * Soll das nur vorhergesagt werden oder auch in Aktion gemessen werden (und abgebrochen wenn überm Zeitbudget)?
  * Abschätzung der Kosten eines Index - macht das der Index als statische Methode?
    * --> klingt gut
    * --> AbstractIndexInterface mal anschauen
    * --> Erstmal nur GroupKey betrachten

* **Globale Index-Registry**
  * Oder immer Table -> Chunk -> Column fragen?
    * --> noch offen, evtl. weak_ptr im storage manager
  * **Jan** zum globalen Index-Register: so etwas wird es in absehbarer Zeit nicht geben. Dafür werden wir aber aller Wahrscheinlichkeit nach das Interface der Table so ergänzen, dass die Table ihre Indizes kennt. Ich beeile mich mit der Umsetzung dessen. Wir können für das Seminar also erstmal annehmen, dass, wenn die Tabelle einen Index auf Spalte X hat, alle Chunks einer Tabelle auf Spalte X diesen Index besitzen

* **Löschen** von fremd erzeugten Indizes?
  * --> Eigentlich schon, wir wissen es ja besser™
