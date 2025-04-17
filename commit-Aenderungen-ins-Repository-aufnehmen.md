[Vorheriges Kapitel: Git Konfiguration](./Git-Konfiguration)

[Wiki Home](./Home)

Wie kann mit dem erstellten Repository gearbeitet werden?

Zunächst bleibt das Repository ein ganz normaler Ordner, in dem Daten wie Dokumente und Programme abgelegt werden können. Es können Unterordner angelegt werden und mit den Daten kann ganz normal interagiert werden: Öffnen, Ausführen, Ändern, Speichern. 

Alle Änderungen, die im Ordner vorgenommen werden, wirken sich zunächst nicht auf das Repository aus. Um eine Änderung in das Repository zu übernehmen, muss diese Änderung mit einem `commit` übernommen werden.

Um eine Änderung in das Repository zu übernehmen, wird eine neue Datei im Ordner des Repositories erstellt:
- 📃main.py 

Es spielt keine Rolle welche Datei in dem Ordner abgelegt wird. Im Folgenden wird an Beispielen mit Python Programmen gearbeitet.

Für Git Bash und entsprechende GUIs, die mit Git interagieren, wird im Folgenden die Vorgehensweise beschrieben, mit der ein Commit erzeugt werden kann:
- [Git GUI](#git-gui)
- [Git Bash](#git-bash)
- [TortoiseGit](#tortoisegit)
- [VS-Code](#vs-code)

# Git GUI
Mit einem Rechtsklick im Ordner öffnet sich das Kontextmenü. In Kontextmenü _Open Git GUI here_ auswählen:

![Open Git GUI here](./images/RepositoryErstellen/GitGUI.png)

Ein neues Fenster öffnet sich und die neue Datei sollte oben links unter _Unstaged Changes_ aufgelistet sein. Falls die Datei nicht sichtbar ist, kann das Repository mit der Schaltfläche _Rescan_ erneut durchsucht werden.

![newfile](./images/commit/newfile.png)

Um eine Änderung zu übernehmen, müssen zuerst die Dateien hinzugefügt werden, die zu einem bestimmten Commit gehören sollen. Dieser Vorgang wird auch _stage_ genannt. Die Dateien werden sozusagen auf die Bühne geholt, bevor sie _commited_ werden.

Dazu klickt man auf die Datei 📃main.py und klickt auf _Stage Changed_. Danach erscheint die Datei unten links. Die Datei befindet sich auf der Bühne. Es können natürlich auch mehrere Dateien auf einmal auf die Bühne gebracht werden. In diesem Beispiel gibt es nur eine Datei.

![staged](./images/commit/staged.png)

Zu jedem _commit_ muss eine _Commit Message_ hinzugefügt werden. Dazu dient das untere rechte Fenster. Hier kann ein beliebiger Text eingegeben werden. Der Text sollte beschreiben, welche Änderungen an den Dateien vorgenommen wurden.

Wenn zu einem späteren Zeitpunkt versucht wird, einen alten Dateizustand wiederherzustellen, kann anhand dieser _Commit Message_ die Historie der Dateien durchsucht werden. Daher ist es wichtig, einen aussagekräftigen Text für die _Commit Message_ zu wählen. 

Im vorliegenden Fall wurde hier "main.py hinzugefügt" eingetragen. Durch Drücken des Buttons _Commit_ wird der _Commit_ ausgeführt.

![commitMessage](./images/commit/commitMessage.png)

Wird der Inhalt der Datei nachträglich geändert, so kann diese Änderung durch einen weiteren _commit_ wieder in das Repository eingebracht werden:

![commit2](./images/commit/commit2.png)

Im rechten oberen Fenster kann die inhaltliche Änderung verfolgt werden. Im zweiten _commit_ wurde ein kleines "Hello World" Programm implementiert.

Es kann auch angezeigt werden, wenn etwas aus einer Datei gelöscht wurde, wie dies im folgenden dritten _commit_ gemacht wurde:

![commit3](./images/commit/commit3.png)

Außerdem wurde die Angabe des Autors und des Datums der Datei im letzten _commit_ entfernt, da dies bei Verwendung eines Versionsverwaltungssystems nicht erforderlich ist. Diese Informationen werden automatisch vom Versionsverwaltungssystem zur Verfügung gestellt.

# Git Bash
Ein Rechtsklick auf den Ordner öffnet das Kontextmenü. Im Kontextmenü _Open Git Bash here_ auswählen:

![Open Git Bash here](./images/RepositoryErstellen/GitBash.png)

Um den aktuellen Status des Ordners herauszufinden, tippt man den Befehl `git status` in die Konsole: 
```bash
$ git status

On branch master

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        main.py

nothing added to commit but untracked files present (use "git add" to track)
```

Die neue Datei 📃main.py wurde erkannt. Sie ist noch nicht Teil des Repositories. Dazu muss sie mit dem Befehl `git add` gestaged werden.
```bash
$ git add main.py
```
Es erfolgt keine Rückmeldung. Mit `git status` kann überprüft werden, ob die Datei erfolgreich eingebunden wurde:
```bash
$ git status

On branch master

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   main.py
```
Die Datei wurde erfolgreich auf die Bühne gebracht. Um den _commit_ durchzuführen, wird der Befehl `git commit -m "Messagetext"` verwendet.
```bash
$ git commit -m "main.py hinzugefügt"

[master (root-commit) 78eb8b5] main.py hinzugefügt
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 main.py
```
Der _commit_ wurde erfolgreich durchgeführt. Nun wird erneut `git status` eingegeben und git meldet, dass keine Änderungen vorliegen.
```bash
$ git status

On branch master
nothing to commit, working tree clean
```
Der folgende Quellcode wird in die Datei 📃main.py eingefügt:
```python
# Autor: Max Mustermann
# Date: 01.01.1970

print("Hello World!")

```
Wenn nun der Status erneut mit `git status` abgefragt wird, stellt git fest, dass sich der Inhalt der Datei main.py geändert hat:
```bash
$ git status

On branch master
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   main.py

no changes added to commit (use "git add" and/or "git commit -a")
```
Mit `git status Dateiname.Endung` und einem anschließenden `git commit -m "Messagetext"` kann auch diese Änderung in das Repository übernommen werden:
```bash
$ git add main.py

$ git commit -m "Hello World created"

[master 07bb871] Hello World created
 1 file changed, 4 insertions(+)
```
Es wird der Quellcode erneut geändert:
```python
print("Willkommen, dies ist eine TolleApp!")

exit(0)

```
Mit `git status Dateiname.Endung` und einem anschließenden `git commit -m "Messagetext"` kann auch diese Änderung in das Repository übernommen werden:
```bash
$ git add main.py

$ git commit -m "Autor entfernt und Programmende eingefügt"
[master d0a2892] Autor entfernt und Programmende eingefügt
 1 file changed, 2 insertions(+), 3 deletions(-)
```
Im letzten _commit_ wurde die Angabe des Autors und des Datums der Datei entfernt, da dies bei Verwendung eines Versionsverwaltungssystems nicht notwendig ist. Diese Informationen werden automatisch vom Versionsverwaltungssystem zur Verfügung gestellt.

# TortoiseGit
Durch Ausführung eines Rechtsklicks im Repository wird das Kontextmenü geöffnet. Im Kontextmenü ist die Option "TortoiseGit" auszuwählen

![open Tortoise Commit Dialog](./images/commit/commitTor0.png)

und anschließend _Commit --> "master"..._ auswählen:

![open Tortoise Commit Dialog](./images/commit/commitTor.png)

In dem daraufhin geöffneten Dialog besteht die Möglichkeit, eine Commit-Nachricht im oberen Bereich einzugeben.

![Commit in Tortoise](./images/commit/commitTorFenster.png)

Die Angabe von Autor und aktuellem Datum kann optional per Checkbox hinzugefügt werden. Es ist erforderlich, sämtliche Änderungen, die mittels dieses Commit eingecheckt werden sollen, per Checkbox zu aktivieren. In diesem spezifischen Fall betrifft dies ausschließlich die Datei 📃 main.py. Durch Betätigung der Schaltfläche _Commit_ wird die Änderung übernommen.

In der Folge wird ein neues Fenster geöffnet, in dem eine entsprechende Rückmeldung bezüglich des Commits ausgegeben wird:

![Replay to Commit on Tortoise](./images/commit/commitTorMessage.png)

Durch Betätigung der Schaltfläche mit der Beschriftung _Close_ kann das Fenster geschlossen werden. 

Werden inhaltliche Änderungen an einer Datei vorgenommen, so können diese im Fenster für den Commit-Dialog durch Doppelklicken auf die geänderte Datei angezeigt werden.

![Commit in Tortoise](./images/commit/commitTorFenster.png)

In der Folge wird ein neues Fenster geöffnet, in dem die vorgenommenen Änderungen angezeigt werden:

![Diff of Commit on Tortoise](./images/commit/commitTordiff.png)

# VS-Code
Visual Studio Code starten und auf der Registerkarte _File_ auf die Auswahl _Open Folder..._ klicken. Es öffnet sich ein Dialog, in dem ein beliebiger Ordner ausgewählt werden kann. Zu dem Ordner navigieren, der das Repository enthält und über die Schaltfläche _Ordner auswählen_ das Repository öffnen.

Im VS-Code kann in der linken oberen Ecke durch Anklicken des Blattes mit dem Pluszeichen eine neue Datei angelegt werden. In der folgenden Abbildung orange umrandet:

![VS neues File erstellen](./images/commit/VSnewfile.png)

Anschließend erscheint am linken Rand über dem Symbol für die Versionsverwaltung eine umrandete 1:

![Änderung am Source Control](./images/commit/VSchange.png)

Ein Klick auf das Symbol öffnet den Dialog zur Versionsverwaltung:

![Dialog Versionsverwaltung](./images/commit/VSreproDialog.png)

Mit einem Klick auf das Pluszeichen neben der neu hinzugefügten Datei wird diese Datei für den Commit gestaged, d.h. diese Datei und alle an ihr vorgenommenen Änderungen werden beim nächsten Commit übernommen.

Im Message Fenster kann eine Commit Nachricht eingegeben werden. Der Text, der hier eingegeben werden kann, sollte die vorgenommene Änderung beschreiben.

Mit einem Klick auf _Commit_ wird der Commit durchgeführt und die Änderung in das Repository übernommen.

Wurden inhaltliche Änderungen vorgenommen, so können diese durch einen Klick auf das gelbe M angezeigt werden. Es öffnet sich eine Datei, in der alle hinzugefügten Zeilen grün umrandet und mit einem Pluszeichen am Zeilenanfang gekennzeichnet sind und alle entfernten Zeilen rot umrandet und mit einem Minuszeichen gekennzeichnet sind:

![Änderungen anzeigen](./images/commit/VSchanges.png)

[Nächstes Kapitel: TBD](./Home)

[Wiki Home](./Home)

![QR-Code](images/QR/commit.png)


