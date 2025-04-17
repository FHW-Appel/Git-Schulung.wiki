[Vorheriges Kapitel: Ein Repository erstellen](./Ein-Repository-erstellen)

[Wiki Home](./Home)

Eine der wichtigsten Funktionen eines Versionsverwaltungssystems ist die Möglichkeit nachzuvollziehen, wer wann welche Änderungen vorgenommen hat. Damit dies möglich ist, müssen Git diese Daten zur Verfügung gestellt werden. Dazu werden zwei Informationen benötigt.
1. der Name des Benutzers 
2. die E-Mail-Adresse des Benutzers 

Natürlich kann für den Namen auch ein Nickname angegeben werden. Es sollte aber sichergestellt sein, dass alle Kolleginnen und Kollegen, mit denen zusammengearbeitet wird, wissen, wer sich hinter dem Nickname verbirgt.

Die eigentliche Identifikation der Personen erfolgt über die eingetragene Mailadresse. Wenn später mit anderen Kolleginnen und Kollegen über GitHub zusammengearbeitet werden soll, dann sollte immer die gleiche Mailadresse eingetragen werden, die auch in GitHub verwendet wird.

> [!TIP]
> In einigen Unternehmen, Organisationen oder Universitäten gibt es eine organisationsweite Lizenz für GitHub. Damit können zusätzliche Funktionen von GitHub genutzt werden, die nicht in der freien Lizenz enthalten sind. Daher kann es sinnvoll sein, sich mit der Firmen-E-Mail-Adresse bei GitHub anzumelden. Es ist daher sinnvoll, bereits das lokale Repository mit der Firmenmailadresse einzurichten.

Für Git Bash und die jeweiligen GUIs, die mit Git interagieren, wird im Folgenden beschrieben, wie Git konfiguriert werden kann:
- [Git GUI](#git-gui)
- [Git Bash](#git-bash)
- [TortoiseGit](#tortoisegit)



# Git GUI
Die Konfiguration kann einfach über die Git GUI vorgenommen werden. Dazu klickt man mit der rechten Maustaste in ein Repository und wählt aus dem Kontextmenü den Eintrag _Open Git GUI here_:

![Open Git GUI here](./images/RepositoryErstellen/GitGUI.png)

Anschließend über den Registerreiter _Edit_ die _Options..._ auswählen:

![Options](./images/GitKonfigurieren/Options.png)

Hier kann in der oberen Zeile der Nutzername sowie die Mailadresse eingestellt werden.

![Options2](./images/GitKonfigurieren/Options2.png)

Diese Einstellung kann individuell für ein einzelnes Repository oder global für alle Repositories definiert werden.

# Git Bash
Mit dem Befehl `git config --global user.name "Max Mustermann"` wird der Name gesetzt:
```bash 
$ git config --global user.name "Max Mustermann"
```
Mit `git config --global user.name` kann überprüft werden, welcher Name aktuell eingetragen ist:
```bash 
$ git config --global user.name

Max Mustermann
```

Mit dem Befehl `git config --global user.email "mustermann@musterfirma.de"` wird die E-Mail-Adresse gesetzt:
```bash 
$ git config --global user.email "mustermann@musterfirma.de"
```
Mit `git config --global user.email` kann überprüft werden, welche Mailadresse aktuell eingetragen ist:
```bash 
$ git config --global user.email

mustermann@musterfirma.de
```

Mit dem Zusatz `--global` wird der Name und die Mailadresse global für alle Repositories festgelegt, die der Benutzer des Rechners in Zukunft anlegen wird. Möchte man für ein bestimmtes Repository einen anderen Namen und eine andere Mailadresse eintragen, so kann man dies statt mit dem Zusatz `--global` mit dem Zusatz `--local` erreichen.

# TortoiseGit
Es ist auch möglich, die Konfigurationseinstellungen von Git über TortoiseGit zu ändern. Dieser Weg wird hier jedoch nicht beschrieben, da TortoiseGit keine Eingabevereinfachung bietet.

[Nächstes Kapitel: commit - Änderungen ins Repository aufnehmen](./commit-Aenderungen-ins-Repository-aufnehmen)

[Wiki Home](./Home)

![QR-Code](images/QR/Git-Konfiguration.png)