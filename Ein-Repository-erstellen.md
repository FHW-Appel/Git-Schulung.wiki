Genug dem langen vorgeplänkel es geht los. Beziehungsweise zuerst entledigen wir uns der lästigen Umschreibung _versionsverwalteter Ordner_, was in der Informatik als Repository bezeichnet wird. Wir beginnen mit der Git GUI und zeigen anschließend, wie ein Repository aus der Git Kommandozeile erstellt werden kann und was da genau im Hintergrund passiert.

# Repository mit Git GUI erstellen
Der erste Schritt ist die Erstellung eines gewöhnlichen Ordners. Es spielt keine Rolle, wo sich der Ordner befindet, da jedes Verzeichnis in ein Repository umgewandelt werden kann. Alle Unterordner sind dann Teil dieses Repositories.

Als nächstes wird der Ordner geöffnet und mit einem Rechtsklick öffnet sich das Kontextmenü. In diesem _Open Git GUI here_ auswählen:

![Open Git GUI here](./images/RepositoryErstellen/GitGUI.png)

Es erscheint das folgende Fenster:

![Git GUI](./images/RepositoryErstellen/gitGUI2.png)

Dort auf _Create New Repository_ klicken. Es öffnet sich ein Fenster in dem der Pfad zum Ordner angegeben werden soll. Den Ordner auswählen und anschließend mit _Create_ bestätigen.

Das wars, das Repository ist erstellt. Es öffnet sich ein Fenster mit dem sich das Repository steuern lässt. 

Betrachtet man jetzt den ursprünglichen Ordner, dann hat sich auf den ersten Blick nichts geändert. Git erzeugt im Repository Ordner ein verstecktes Unterverzeichnis mit dem folgenden Namen: 

📁.git 

Damit der Ordner sichtbar wird, muss unter Windows eingestellt werden, dass versteckte Ordner angezeigt werden sollen. Dies kann unter _Anzeigen_ -> _Einblenden_ -> _Ausgeblendete Elemente_ aktiviert werden.

Es hat seinen Grund, weshalb dieser Ordner ausgeblendet ist. **Es ist sehr wichtig, dass in diesem Ordner nichts geändert wird, da dies das Repository beschädigen kann.** In diesem Ordner werden alle Änderungen, die im Repository geschehen, nachvollzogen.

Es ist nicht nötig, irgendetwas in diesem Ordner nachzuschauen. Dafür stehen uns die entsprechenden Tools zur Verfügung.

# Repository mit Git Bash erstellen