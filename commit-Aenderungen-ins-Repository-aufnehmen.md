[Vorheriges Kapitel: Git Konfiguration](./Git-Konfiguration)

[Wiki Home](./Home)

Wie kann mit dem erstellten Repository gearbeitet werden?

Zu aller erst bleibt das Repository ein gewöhnlicher Ordner in der Daten wie Dokumente und Programme abgelegt werden können. Es können Unterordner erstellt werden und mit den Daten kann ganz gewöhnlich interagiert werden: Öffnen, ausführen, ändern, speicher. 

Alle Änderungen, die im Ordner durchgeführt werden, bewirken am Repository erst einmal nichts. Um eine Änderung ins Repository zu übernehmen muss diese Änderung mit einen `commit` aufgenommen werden.

Damit eine Änderung in das Repository übernommen werden kann wird eine neue Datei in den Ordner des Repository angelegt:
- 📃main.py

Es ist unerheblich, welche Datei in den Ordner abgelegt wird. Hier wird im folgenden an Beispielen mit Python Programmen gearbeitet.

Für Git Bash und jeweiligen GUIs die mit Git interagieren, wird im Folgenden die Forgehensweise beschrieben, mit der ein Commit erstellt werden kann:
- [Git GUI](#git-gui)
- [Git Bash](#git-bash)
- [TortoiseGit](#tortoisegit)
- [VS-Code](#vs-code)

# Git GUI
Mit einem Rechtsklick im Ordner öffnet sich das Kontextmenü. In Kontextmenü _Open Git GUI here_ auswählen:

![Open Git GUI here](./images/RepositoryErstellen/GitGUI.png)

Es öffnet sich ein neues Fenster und die neue Datei sollte im oberen linken Bereich unter _Unstaged Changes_ aufgeführt sein. Ist die Datei nicht sichtbar, kann mit dem Buttom _Rescan_ das Repository neu durchsucht werden. 

![newfile](./images/commit/newfile.png)

Um eine Änderung zu übernehmen müssen erst die Dateien hinzugefügt werden, die zu einen bestimmten `commit` gehören sollen. Dieser Vorgang wird auch _stagen_ genannt. Die Dateien werden sozusagen auf die Bühne geholt bevor diese _committed_ werden.

Hierzu die Datei 📃main.py anklicken und auf _Stage Changed_ klicken. Anschließend erscheint die Datei im unteren linken Bereich. Die Datei ist auf der Bühne. Es können natürlich mehrere Dateien auf ein mal auf die Bühne gebracht werden. In diesen Beispiel ist nur eine Datei vorhanden.

![staged](./images/commit/staged.png)

Jedem _commit_ muss eine _Commit Message_ hinzugefügt werden. Hierzu ist das untere rechte Fenster. Hier kann ein beliebiger Text eingefügt werden. Der Text sollte die Änderungen, die an den Dateien durchgeführt wurden, beschreiben.

Wird zu einem späteren Zeitpunkt versucht ein alter Dateienzustand wieder herzustellen, dann kann anhand diese _Commit Message_ die History der Datein durchsucht werden. Es ist somit wichtig, dass für die _Commit Message_ ein aussagekräftiger Text gewählt wird. 

Im vorliegenden Fall wurde hier "main.py hinzugefügt" eingetragen. Durch Drücken des _Commit_ Buttoms wird der _commit_ ausgeführt.

![commitMessage](./images/commit/commitMessage.png)

Wird anschließend inhaltlich an der Datei etwas geändert, kann diese Änderung wieder durch einen weiteren _commit_ in das Repository eingebracht werden:

![commit2](./images/commit/commit2.png)

Anhand des rechten oberen Fensters kann die inhaltliche Änderung nachvollzogen werden. Im zweiten _commit_ wurde ein kleines "Hello World" Programm implementiert.

Es wird auch angezeigt, was aus einer Datei gelöscht wurde, wie dies im dritten _commit_ gemacht wurde, dargestellt in der folgenden Abbildung:

![commit3](./images/commit/commit3.png)

Im übrigen wurde im letzten _commit_ die Angabe über den Autor und das Datum der Datei entfernt, da dies, wenn ein Versionsverwaltungssystem verwendet wird, nicht nötig ist. Diese Informationen werden automatisch vom Versionsverwaltungssystem bereitgestellt.

# Git Bash
Mit einem Rechtsklick im Ordner öffnet sich das Kontextmenü. In Kontextmenü _Open Git Bash here_ auswählen:

![Open Git Bash here](./images/RepositoryErstellen/GitBash.png)

Um den aktuellen Status des Ordners zu erfahren wird der Befehl `git status` in die Konsole eingegeben:
```bash
$ git status

On branch master

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        main.py

nothing added to commit but untracked files present (use "git add" to track)
```

Die neue Datei 📃main.py wurde erkannt. Sie ist noch nicht teil des Repositories. Hierzu muss diese mit den `git status` Befehl gestaged werden.
```bash
$ git add main.py
```
Es erfolgt keine Rückmeldung. Mit den `git status` kann überprüft werden, ob die Datei erfolgreich aufgenommen wurde:
```bash
$ git status

On branch master

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   main.py
```
Die Datei wurde erfolgreich auf die Bühne gebracht. Um den _commit_ durchzuführen wird der Befehl `git commit -m "Messagetext"` verwendet.
```bash
$ git commit -m "main.py hinzugefügt"

[master (root-commit) 78eb8b5] main.py hinzugefügt
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 main.py
```
Der _commit_ wurde erfolgreich ausgeführt. Wir jetzt wieder `git status` eingegeben, dann
```bash
$ git status

On branch master
nothing to commit, working tree clean
```
meldet git zurück, dass keine Änderungen vorhanden sind. Es wird der folgende Quellcode in die 📃main.py geschieben:
```python
# Autor: Max Mustermann
# Date: 01.01.1970

print("Hello World!")

```
Wird jetzt wieder der Status mit `git status` abgefragt, dann stellt git fest, dass sich der Inhalt der Datei main.py geändert hat:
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
Es wird der Quellcode ein weiteres mal geändert:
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
Im letzten _commit_ wurde die Angabe über den Autor und das Datum der Datei entfernt, da dies, wenn ein Versionsverwaltungssystem verwendet wird, nicht nötig ist. Diese Informationen werden automatisch vom Versionsverwaltungssystem bereitgestellt.

# TortoiseGit
Mit einem Rechtsklick im Repository öffnet sich das Kontextmenü. In Kontextmenü _TortoiseGit_ anwählen

![open Tortoise Commit Dialog](./images/commit/commitTor0.png)

und anschließend _Commit --> "master"..._ auswählen:

![open Tortoise Commit Dialog](./images/commit/commitTor.png)

Es öffnet sich ein Dialog in dem oben eine Commit Message eingegeben werden kann. 

![Commit in Tortoise](./images/commit/commitTorFenster.png)

Die Angabe von Autor und aktuellem Datum kann optional per Checkbox hinzugefügt werden. Alle Änderungen, die mit diesem Commit eingecheckt werden sollen, müssen per Checkbox aktiviert werden. Im Konkreten Fall ist dies nur die 📃main.py Datei. Mit einem Click auf _Commit_ wird die Änderung übernommen.

Es öffnet sich ein neues Fenster in dem eine Rückmeldung über den Commit ausgegeben wird:

![Replay to Commit on Tortoise](./images/commit/commitTorMessage.png)

Mit einem Click auf die Schaltfläche _Close_ kann dieses Fenster geschlossen werden. 

Werden Inhaltliche Änderungen an einer Datei vorgenommen, dann können im Fenster für den Commit Dialog, 

![Commit in Tortoise](./images/commit/commitTorFenster.png)

mit einem Doppelklick auf die geänderte Datei, die Änderungen an der Datei angezeigt werden. Hierzu öffnet sich ein neues Fenster in dem die Änderungen angezeigt werden:

![Diff of Commit on Tortoise](./images/commit/commitTordiff.png)

# VS-Code
Visual Studio Code starten und über den Reiter _File_ auf die Auswahl _Open Folder..._ klicken. Es öffnet sich ein Dialog in dem ein belieber Ordner ausgewählt werden kann. Zum Ordner, der das Repository beinhaltet navigieren und mit einen Klick auf die Schaltfläche _Ordner Auswählen_ das Repository öffnen.

In VS-Code kann in der oberen linken Ecke durch anklicken des Blattes mit dem Pluszeichen eine neue Datei angelegt werden. In der folgenden Abbildung orange umrandet:

![VS neues File erstellen](./images/commit/VSnewfile.png)

Anschließend erscheint eine umrandene 1 am liken Rand über dem Symbol für die Versionsverwaltung:

![Änderung am Source Control](./images/commit/VSchange.png)

Mit einen Klick auf das Symbol öffnet sich der Dialog für die Versionsverwaltung:

![Dialog Versionsverwaltung](./images/commit/VSreproDialog.png)

Mit einem Klick auf das Pluszeichen neben der neu hinzugefügten Datei wird diese Datei für den Commit gestaged, dass heißt diese Datei und alle Änderungen, die an der Datei vorgenommen werden, werden im folgenden Commit mit übernommen.

Im Message Fenster kann eine Commit-Message eingetragen werden. Der Text der hier eingetragen werden kann, sollte die vorgenommenen Änderung beschreiben.

Mit einen Klick auf _Commit_ wird der Commit durchgeführt und die Änderung wird in das Repository übernommen.

Werden inhaltliche Änderungen vorgenommen, dann können sich diese durch einen Klick auf das gelbliche M angezeigt werden. Es öffnet sich eine Datei in der alle hizugefügten Zeilen grün umrandet sind und mit einen Pluszeichen am Anfang der Zeile gekennzeichnet sind und alle entfernten Zeilen werden rot umrandet und mit einen Minuszeichen gekennzeichnet:

![Änderungen anzeigen](./images/commit/VSchanges.png)

[Nächstes Kapitel: TBD](./Home)

[Wiki Home](./Home)

![QR-Code](images/QR/commit.png)


