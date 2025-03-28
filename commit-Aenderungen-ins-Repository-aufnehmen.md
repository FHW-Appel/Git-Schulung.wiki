Wie kann mit dem erstellten Repository gearbeitet werden?

Zu aller erst bleibt das Repository ein gewöhnlicher Ordner in der Daten wie Dokumente und Programme abgelegt werden können. Es können Unterordner erstellt werden und mit den Daten kann ganz gewöhnlich interagiert werden: Öffnen, ausführen, ändern, speicher. 

Alle Änderungen, die im Ordner durchgeführt werden, bewirken am Repository erst einmal nichts. Um eine Änderung ins Repository zu übernehmen muss diese Änderung mit einen `commit` aufgenommen werden.

Damit eine Änderung in das Repository übernommen werden kann wird eine neue Datei in den Ordner des Repository angelegt:
- 📃main.py

Es ist unerheblich, welche Datei in den Ordner abgelegt wird. Hier wird im folgenden an Beispielen mit Python Programmen gearbeitet.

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

# TortoiseGit

# VS-Code