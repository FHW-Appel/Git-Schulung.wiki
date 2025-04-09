[Vorheriges Kapitel: Ein Repository erstellen](./Ein-Repository-erstellen)

[Wiki Home](./Home)

Eines der wesentlichen Funktionen eines Versionsverwaltungssystems ist die Fähigkeit nachzuvollziehen wer wann welche Änderung vorgenommen hat. Damit dies möglich ist, ist es erforderlich, dass Git diese Daten zur Verfügung gestellt werden. Hierzu sind zwei Angaben nötig.
1. Der Name des Nutzers
2. Die Mailadresse des Nutzers

Natürlich kann für den Namen ein Nickname angegeben werden. Es sollten aber sichergestellt werden, dass alle Kolleginnen und Kollegen mit denen zusammengearbeitet wird wissen wer hinter dem Nickname steht.

Die eigentliche Identifikation der Personen erfolgt über die eingetragene Mailadresse. Soll später noch über GitHub mit anderen Kolleginnen und Kollegen zusammen gearbeitet werden, dann sollte immer die selbe Mailadresse eingetragen werden, die auch bei GitHub verwendet wird. 

> [!TIP]
> In einigen Unternehmen, Organisatoren oder Hochschulen liegt eine Organisationsweite Lizenz für GitHub vor. Mit dieser können weiter Funktionalitäten von GitHub genutzt werden, die nicht in der freien Lizenz enthalten sind. Daher kann es nützlich sein, sich bei GitHub mit der 
Firmenmailadresse anzumelden. Daher sollte sinniger Weise schon das lokale Repository mit der Firmenmailadresse konfiguriert werden.

Für Git Bash und die jeweiligen GUIs die mit Git interagieren, wird im Folgenden die Forgehensweise beschrieben, mit der Git konfiguriert werden kann:
- [Git GUI](#git-gui)
- [Git Bash](#git-bash)
- [TortoiseGit](#tortoisegit)



# Git GUI
Über die Git GUI lässt sich die Konfiguration einfach einstellen. Hierzu einen Rechtsklick in eim Repository über das im Kontextmenü _Open Git GUI here_ tätigen: 

![Open Git GUI here](./images/RepositoryErstellen/GitGUI.png)

Anschließend über den Registerreiter _Edit_ die _Options..._ auswählen:

![Options](./images/GitKonfigurieren/Options.png)

Hier kann in der oberen Zeile der Nutzername als auch die Mailadresse eingestellt werden. 

![Options2](./images/GitKonfigurieren/Options2.png)

Diese Einstellung kann individuell für ein einzelnes Repository eingestellt werden, als auch Global für alle Repositories definiert werden.

# Git Bash
Mit dem Befehl `git config --global user.name "Max Mustermann"` wird der Name gesetzt:
```bash 
$ git config --global user.name "Max Mustermann"
```
Mit  `git config --global user.name` kann überprüft werden, welcher Name aktuell eingetragen ist:
```bash 
$ git config --global user.name

Max Mustermann
```

Mit dem Befehl `git config --global user.email "mustermann@musterfirma.de"` wird der die Mailadresse gesetzt:
```bash 
$ git config --global user.email "mustermann@musterfirma.de"
```
Mit  `git config --global user.email` kann überprüft werden, welche Mailadresse aktuell eingetragen ist:
```bash 
$ git config --global user.email

mustermann@musterfirma.de
```

Mit den Zusatz `--global` wird der Name und die Mailadresse global für alle Repositories gesetzt die der Nutzer des Rechners zukünftig anlegt. Möchte man für ein bestimmtes Repository einen anderen Name und Mailadresse eintragen, dann kann dies statt mit dem Zusatz  `--global` mit dem Zusatz `--local` erreicht werden.

# TortoiseGit
Es ist auch möglich, die Konfigurationseinstellungen von Git über TortoiseGit zu bearbeiten. Dieser Weg wird hier jedoch nicht beschrieben, da über TortoiseGit keine Vereinfachung der Eingabe vorliegt.

[Nächstes Kapitel: commit - Änderungen ins Repository aufnehmen](./commit-Aenderungen-ins-Repository-aufnehmen)

[Wiki Home](./Home)

![QR-Code](images/QR/Git-Konfiguration.png)