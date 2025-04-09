[Vorheriges Kapitel: Welche Software wird benötigt?](./Welche-Software-wird-benoetigt)

[Wiki Home](./Home)

Genug dem langen vorgeplänkel es geht los. Beziehungsweise zuerst entledigen wir uns der lästigen Umschreibung _versionsverwalteter Ordner_, was in der Informatik als Repository bezeichnet wird. Wir beginnen mit der Git GUI und zeigen anschließend, wie ein Repository aus der Git Kommandozeile erstellt werden kann und was da genau im Hintergrund passiert.

Für Git Bash und die jeweiligen GUIs die mit Git interagieren, wird im Folgenden die Forgehensweise beschrieben, mit der ein Git Repository erstellt werden kann:
- [Git GUI](#git-gui)
- [Git Bash](#git-bash)
- [TortoiseGit](#tortoisegit)

# Git GUI
Der erste Schritt ist die Erstellung eines gewöhnlichen Ordners. Es spielt keine Rolle, wo sich der Ordner befindet, da jedes Verzeichnis in ein Repository umgewandelt werden kann. Alle Unterordner sind dann Teil dieses Repositories.

Als nächstes wird der Ordner geöffnet und mit einem Rechtsklick öffnet sich das Kontextmenü. In diesem _Open Git GUI here_ auswählen (Eventuell muss zuerst _Weitere Optionen Anzeigen_ angeklickt werden):

![Open Git GUI here](./images/RepositoryErstellen/GitGUI.png)

Es erscheint das folgende Fenster:

![Git GUI](./images/RepositoryErstellen/gitGUI2.png)

Dort auf _Create New Repository_ klicken. Es öffnet sich ein Fenster in dem der Pfad zum Ordner angegeben werden soll. Den Ordner auswählen und anschließend mit _Create_ bestätigen.

Das wars, das Repository ist erstellt. Es öffnet sich ein Fenster mit dem sich das Repository steuern lässt. 

Betrachtet man jetzt den ursprünglichen Ordner, dann hat sich auf den ersten Blick nichts geändert. Git erzeugt im Repository Ordner ein verstecktes Unterverzeichnis mit dem folgenden Namen: 

📁.git 

Damit der Ordner sichtbar wird, muss unter Windows eingestellt werden, dass versteckte Ordner angezeigt werden sollen. Dies kann unter _Anzeigen_ -> _Einblenden_ -> _Ausgeblendete Elemente_ aktiviert werden.

> [!CAUTION]
> Es hat seinen Grund, weshalb dieser Ordner ausgeblendet ist. **Es ist sehr wichtig, dass in diesem Ordner nichts geändert wird, da dies das Repository beschädigen kann.** 

In diesem Ordner werden alle Änderungen, die im Repository geschehen, nachvollzogen. Es ist nicht nötig, irgendetwas in diesem Ordner nachzuschauen. Dafür stehen uns die entsprechenden Tools zur Verfügung.

# Git Bash
Das Arbeiten mit einer Konsole ist eine beinahe religiöse Entscheidung. Für viele ist es der Moment, an dem die weitere Arbeit verweigert wird. Für andere ist es die einzig wahre Art und Weise, wie man mit einem Rechner interagieren sollte. Um uns von solchen religiösen Eifer unabhängig zu machen, bieten wir diese Interaktion immer neben der Möglichkeit mit der GUI an.

Technisch macht es keinen Unterschied, da alle Programme und auch die Git eigene GUI im Hintergrund auf die Konsole zurückgreift. Die GUI visualisiert die Ergebnisse nur. Dennoch kann bei der Bedienung mit der Git Bash einiges über Git gelernt werden und damit ein tieferes Verständnis erlangt werden. Wer die Bedienung über die Konsole dennoch zuwider ist, der kann diese Teile der Schulung einfach überspringen. Eine Nutzung der Konsole ist nicht zwingend notwendig.

Der erste Schritt ist wieder die Erstellung eines neuen leeren Ordners. Als nächstes wird der Ordner geöffnet und mit einem Rechtsklick öffnet sich das Kontextmenü. In diesem _Open Git Bash here_ auswählen:

![Open Git Bash here](./images/RepositoryErstellen/GitBash.png)

Um den aktuellen Status des Ordners zu erfahren wird der  Befehl `git status` in die Konsole eingegeben:
```bash
$ git status

fatal: not a git repository (or any of the parent directories): .git
```
Das Dollarzeichen $ vor dem eigentlichen Befehl ist nur eine visuelle Markierung an der der Befehl eingegeben werden kann. Die Rückgabe der Statusabfrage hat ergeben, dass hier kein Repository existiert.

Ein Repository wird durch den folgenden Befehl `git init` erzeugt:
```bash 
$ git init

Initialized empty Git repository in C:/Users/appel/Desktop/TolleApp/.git/
```
Das Erzeugen des Repositories war erfolgreich und auch der versteckte Ordner 📁.git wurde erzeugt.

Wird jetzt der Status abgefragt, dann wird das Repository erkannt:
```bash 
$ git status

On branch master

No commits yet

nothing to commit (create/copy files and use "git add" to track)
```
# TortoiseGit
Am einfachsten ist die Erstellung mit TortoiseGit. Hierzu zuerst wieder einen leeren Ordner erstellen und mit einem Rechtsklick das Kontextmenü öffnen.In diesem _Git Create repository here..._ auswählen:

![Git Create repository here...](./images/RepositoryErstellen/TortoiseGit.png)

Es öffnet sich ein Fenster in dem Nachgefragt wird, ob das Repository als "bare repo" angelegt werden soll. Es soll kein bare Repository erstellt werden, daher wird die Checkbox **nicht** angeklickt sondern einfach mit _OK_ bestätigt.

Ein weiteres Fenster öffnet sich, in dem uns bestätigt wird, dass das Repository erstellt wurde.

[Nächstes Kapitel: Git Konfiguration](./Git-Konfiguration)

[Wiki Home](./Home)

![QR-Code](images/QR/Ein-Repository-erstellen.png)
