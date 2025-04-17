[Vorheriges Kapitel: Welche Software wird benötigt?](./Welche-Software-wird-benoetigt)

[Wiki Home](./Home)

Genug dem langen vorgeplänkel, es geht los. Beziehungsweise, zuerst entledigen wir uns der lästigen Umschreibung _versionsverwalteter Ordner_, was in der Informatik als Repository bezeichnet wird. Wir beginnen mit der Git GUI und zeigen dann, wie man ein Repository von der Git Kommandozeile aus erstellt und was dabei genau im Hintergrund passiert.

Für Git Bash und die jeweiligen GUIs, die mit Git interagieren, wird im Folgenden beschrieben, wie ein Git Repository erstellt werden kann:
- [Git GUI](#git-gui)
- [Git Bash](#git-bash)
- [TortoiseGit](#tortoisegit)

# Git GUI
Der erste Schritt ist die Erstellung eines einfachen Ordners. Es spielt keine Rolle, wo sich der Ordner befindet, da jeder Ordner in ein Repository umgewandelt werden kann. Alle Unterordner sind dann Teil des Repositories.

Als nächstes wird der Ordner geöffnet und ein Rechtsklick öffnet das Kontextmenü. In diesem wählen Sie _Open Git GUI here_ (evtl. muss zuerst _Weitere Optionen anzeigen_ angeklickt werden):

![Open Git GUI here](./images/RepositoryErstellen/GitGUI.png)

Es erscheint das folgende Fenster:

![Git GUI](./images/RepositoryErstellen/gitGUI2.png)

Dort auf _Create New Repository_ klicken. Es öffnet sich ein Fenster, in dem der Pfad zum Ordner angegeben werden muss. Ordner auswählen und mit _Create_ bestätigen.

Das war's, das Repository ist erstellt. Es öffnet sich ein Fenster in dem das Repository verwaltet werden kann. 

Betrachtet man nun den ursprünglichen Ordner, so hat sich auf den ersten Blick nichts geändert. Git erstellt im Repository Ordner ein verstecktes Unterverzeichnis mit folgendem Namen:

📁.git 

Damit der Ordner sichtbar wird, muss unter Windows eingestellt sein, dass versteckte Ordner angezeigt werden sollen. Dies kann unter _Anzeigen_ -> _Einblenden_ -> _Ausblenden_ aktiviert werden.

> [!CAUTION]
> Es hat seinen Grund, warum dieser Ordner versteckt ist. **Es ist sehr wichtig, dass in diesem Ordner nichts geändert wird, da dies das Repository beschädigen kann.** 

In diesem Ordner werden alle Änderungen, die im Repository vorgenommen werden, gespeichert. Es ist nicht notwendig, etwas in diesem Ordner zu überprüfen. Dafür haben wir die entsprechenden Werkzeuge.

# Git Bash
Die Arbeit mit einer Konsole ist eine fast religiöse Entscheidung. Für viele ist es der Moment, in dem sie sich weigern, weiter zu arbeiten. Für andere ist es die einzig wahre Art, mit einem Computer zu interagieren. Um uns von solchen religiösen Eiferern unabhängig zu machen, bieten wir diese Interaktion immer neben der Möglichkeit mit der GUI an.

Technisch macht das keinen Unterschied, da alle Programme und auch die Git-eigene GUI im Hintergrund auf die Konsole zurückgreifen. Die GUI visualisiert lediglich die Ergebnisse. Dennoch kann man durch die Bedienung mit der Git Bash einiges über Git lernen und somit ein tieferes Verständnis erlangen. Wer die Bedienung über die Konsole nicht mag, kann diese Teile der Schulung einfach überspringen. Die Verwendung der Konsole ist nicht zwingend erforderlich.

Der erste Schritt ist wieder das Anlegen eines neuen, leeren Ordners. Anschließend wird der Ordner geöffnet und mit einem Rechtsklick das Kontextmenü geöffnet. In diesem wählt man _Open Git Bash here_:

![Open Git Bash here](./images/RepositoryErstellen/GitBash.png)

Um den aktuellen Status des Ordners zu erfahren, geben Sie den Befehl `git status` in die Konsole ein:
```bash
$ git status

fatal: not a git repository (or any of the parent directories): .git
```
Das Dollarzeichen $ vor dem eigentlichen Befehl ist nur eine visuelle Markierung, an der der Befehl eingegeben werden kann. Die Statusabfrage hat ergeben, dass hier kein Repository vorhanden ist.

Ein Repository wird mit dem Befehl `git init` erzeugt:
```bash 
$ git init

Initialized empty Git repository in C:/Users/appel/Desktop/TolleApp/.git/
```
Das Anlegen des Repositories war erfolgreich und auch der versteckte Ordner 📁.git wurde angelegt.

Wenn nun der Status abgefragt wird, wird das Repository erkannt:
```bash 
$ git status

On branch master

No commits yet

nothing to commit (create/copy files and use "git add" to track)
```
# TortoiseGit
Am einfachsten ist die Erstellung mit TortoiseGit. Dazu wird zunächst wieder ein leerer Ordner erstellt und mit einem Rechtsklick das Kontextmenü geöffnet, in dem _Git Create repository here..._ ausgewählt wird:

![Git Create repository here...](./images/RepositoryErstellen/TortoiseGit.png)

Es öffnet sich ein Fenster mit der Frage, ob das Repository als "bare repo" angelegt werden soll. Da kein Bare-Repository angelegt werden soll, wird die Checkbox **nicht** angeklickt und einfach mit _OK_ bestätigt.

Ein weiteres Fenster öffnet sich und bestätigt, dass das Repository erstellt wurde.

[Nächstes Kapitel: Git Konfiguration](./Git-Konfiguration)

[Wiki Home](./Home)

![QR-Code](images/QR/Ein-Repository-erstellen.png)
