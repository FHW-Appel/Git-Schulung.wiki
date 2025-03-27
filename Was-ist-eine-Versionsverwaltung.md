[Wiki Home](./Home)



Wer kennt das nicht. Man arbeitet an einem Dokument und irgendwann kommt der Zeitpunkt zu dem das Dokument per Mail an einen Kollegen versendet wird und Kommentare angefordert werden. Man möchte nicht tatenlos Kaffee trinken, während man auf die Rückmeldung eines Kollegen wartet, sondern schon einmal weiter an dem Dokument arbeiten. Nach einer Weile treffen die Kommentare des Kollegen ein. Kleine Änderungen wurden bereits von ihm eingearbeitet. Doch was nun? Plötzlich existieren drei Versionen desselben Dokuments: Eine Version, die dem Kollegen geschickt wurde, eine Version, die man vom Kollegen zurückerhalten hat, und eine Version, an der man selbst aktuell arbeitet. Jetzt kommt der Moment, in dem man beginnt, den Dokumenten Versionsnummern zu vergeben:

- 📃Bericht_v1.doc
- 📃Bericht_v2.doc
- 📃Bericht_v3.doc

Andere versehen die Dokumente mit einem Datum:

- 📃Bericht_2025_03_20.doc
- 📃Bericht_2025_03_21.doc
- 📃Bericht_2025_03_22.doc

Ähnlich läuft es häufig in Entwicklungsprojekten ab, beispielsweise bei der Softwareentwicklung. Das gesamte Projekt befindet sich in einem Dateiordner, und irgendwann wird der gesamte Ordner kopiert und mit einem Datum oder einer Versionsnummer versehen. Das könnte dann in etwa so aussehen:

- 📂Softwareprojekte
  - 📁TolleApp
  - 📂Archiv
    - 📁TolleApp_2025_03_21
    - 📁TolleApp_2025_03_22

Jeder, der schon einmal unterschiedliche Versionen von Dokumenten zusammenführen musste, verbindet diese Erfahrung mit wenig positiven Gefühlen. Der Ärger, der beim Zusammenfügen unterschiedlicher Dokumentversionen entsteht, ist bei Entwicklungsprojekten noch um ein Vielfaches größer.

Da stellt sich die Frage, ob es nicht eine Möglichkeit gibt, die Versionsverwaltung von Dokumenten bzw. Entwicklungsprojekten zu vereinfachen. Glücklicherweise existieren schon seit vielen Jahrzehnten verschiedene Programme, die einem die Arbeit der Versionsverwaltung abnehmen und bei der Zusammenführung unterschiedlicher Versionen unterstützen. Diese Programme nennt man Versionsverwaltungssysteme.

# Wie funktioniert ein Versionsverwaltungssystem

Zuerst stellt sich die Frage, was ein Versionsverwaltungssystem leisten sollte. Beginnen wir damit, die Erwartungen an ein solches System zusammenzufassen:

1. Verschiedene Versionen einer Datei bzw. eines Verzeichnisses eindeutig unterscheiden können.
2. Genaue Zeitpunkte von Änderungen festhalten.
3. Aufzeichnen, wer welche Änderungen vorgenommen hat.
4. Jede Version aufrufen und wiederherstellen können.
5. Versionen einer Datei bzw. eines Verzeichnisses vergleichen können.
6. Arbeiten mit unterschiedlichen Versionssträngen:
   - Unterschiedliche Versionsstränge zeitgleich betreiben bzw. die Möglichkeit schaffen, dass mehrere Personen gleichzeitig an einer Datei bzw. einem Verzeichnis arbeiten.
   - Von einer bestimmten Version einen neuen Strang ableiten.
   - Zwei Versionsstränge miteinander verbinden.

Man könnte meinen, dass dies eine recht anspruchsvolle Anforderungsliste ist und man mit einem Teil dieser Anforderungen schon zufrieden wäre. Tatsächlich ist es jedoch so, dass aktuelle Versionsverwaltungssysteme all diese Anforderungen erfüllen und darüber hinaus noch viele weitere praktische Funktionalitäten bereitstellen.

Die ersten Versionsverwaltungssysteme konnten lediglich auf einer geraden Zeitachse verschiedene Verzeichniszustände abbilden:

```mermaid
gitGraph
   commit id: "Initiale Version"
   commit id: "Fehler behoben"
   commit id: "Finale Version"
```
Später kam die Möglichkeit hinzu, verschiedene Versionsstränge parallel zu bearbeiten:

```mermaid
gitGraph
  commit id: "Initiale Version"
  commit id: "Kollegin gegeben"
  branch Kollegin
  commit id: "Korrektur Stil"
  commit id: "Wesentliche Änderung"
  checkout main
  commit id: "Strukturänderung"
```
Ein wesentlicher Bestandteil eines Versionsverwaltungssystems ist die Möglichkeit, verschiedene Zustände zu vergleichen und miteinander in Einklang zu bringen:

```mermaid
gitGraph
  commit id: "Initiale Version"
  commit id: "Kollegin gegeben"
  branch Kollegin
  commit id: "Korrektur Stil"
  commit id: "Wesentliche Änderung"
  checkout main
  commit id: "Strukturänderung"
  merge Kollegin id: "Zusammenfügen"
  checkout main
  commit id: "Finalisierung"
```

[Nächstes Kapitel: Welche Software wird benötigt?](./Welche-Software-wird-benoetigt)

[Wiki Home](./Home)

![QR-Code](images/QR/Was-ist-eine-Versionsverwaltung.png)