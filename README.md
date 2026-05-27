# PP5

## Ziel

In dieser Übung werden Sie:

* Git Wenden **Lokal** auf Ihrem eigenen Computer: Erste Sie Zweige, für Sie Commits durch und für Sie sie wieder zusammen.
* Einrichten und interagieren mit einem **Nackt** Git-Repository auf einem SSH‐Zugänglichen Server (zB **vorlesungsserver**, oder jede Maschine, auf die Sie SSH-Zugriff haben).
* Felsen und ziehen zu/von **GitHub** und sterben **THGA GitLab** Server.
* Üben **Gabelung** Ein verstehenes Repo, Anderungen vorkommen und ein einreichen **Pull-Anfrage** (auf GitHub) Oder **Zusammenfördungsordnung** (auf GitLab).

**Wichtig:** Beginnen Sie eine Stoppuhr, wenn Sie beginnen, und arbeiten Sie unterbieten für **90 Minuten**. Sobald die Zeit auf Grund ist, halten Sie sofort an und dokumentieren Sie genau, wo Sie inhalten mussten.

---

## Workflow

1. **Gabel** Dieses-Repository
2. **Andern und Festschriften** Ihre Lösung
3. **Senden Sie Ihren Link zur Übervorbereitung**

---

## Voraussetzungen

* Hier stehen mehrere Starter-Repos zur Verpackung:
  [https://github.com/orgs/STEMgraph/repositories?q=Git%3A](https://github.com/orgs/STEMgraph/repositories?q=Git%3A)
* Stellen Sie sicher, dass Sie dies getan haben **SSH-Zugriff** zu einem Remote-Server (z. B. “vorlesungsserver”).
* Konsultieren Sie durchgehen die integrierten Manpages von Git (`Git-Hilfe <Befehl>`) für Erlängungen und Optionen.

---

## Aufgaben

### Aufgabe 1: Lokale Git – Bindung und Zusammenarbeit

1. Erste Stellen Sie ein neues Verzeichnis im Ihrem Home-Verzeichnis und initialisieren Sie das ein Repository. 
2. Initialisieren Sie in einem Ihrer historischen Repos einen neuen Zweignamen `Merkmal-1`.
3. Ein `Merkmal-1`, Datei Erstellen `feature.txt` Enthält eine kurze Beschreibung dessen, war Sie tun.
4. Übernehmen Sie Ihre Anderungen und Wahlen Sie dann zurück zu `Meister` (oder `haupt`) und Zusammenführungen `Merkmal-1` in deine `Meister`.
5. Lösen Sie alle Zusammenführungskonzepte (fält sie verlassen) manuell und für Sie dann die Zusammenführung durch. 

**Ihr Befehle und Ausgabe**

```bash
mkdir -p ~/pp5-meinProjekt
cd ~/pp5-meinProjekt
git init
echo "# PP5 MeinProjekt" > README.md
git add README.md
git commit -m "Erster Commit"

Git-Zweigfunktion 1
Git-Switch-Funktion 1
echo "Diese Datei schreibt die Arbeit meine PP5-Feature-Branchs." > feature.txt
Git-Add-Funktion.txt
git commit -m "Funktionsbeschreibung Hinzufügen"

Git Switch Haupt || Git Switch Master
Git-Merge-Funktion 1

Git-Zweig
git log --oneline --graph --all
```

---

### Aufgabe 2: Bare Repository auf einem SSH-Server

1. Erste Sie auf Ihrem SSH-Server (z. B. “vorlesungsserver”) eine **Nackt** Repo unter `~/repos/meinProjekt.git`:

   ```bash
   ssh youruser@vorlesungsserver \
     "mkdir -p ~/repos/myproject.git && cd ~/repos/myproject.git && git init --bare"
   ```
2. Für Sie es auf Ihrem lokalen Computer als Remote-Name hinzu `origin-ssh`:

   ```bash
   git remote add origin-ssh youruser@vorlesungsserver:~/repos/myproject.git
   ```
3. Schieben Sie Ihre `Meister` Zweig nach `origin-ssh`, Klonen Sie es dann zur Übervertretung in einem neuen Verzeichnis.

**Ihr Befehle und Ausgabe**

```bash
ssh anaonymos@192.168.0.224 \
  "mkdir -p ~/repos/myproject.git && cd ~/repos/myproject.git && git init --bare"

git remote add origin-ssh anaonymos@192.168.0.224:~/repos/myproject.git
Git Push Origin-SSH Main
# fällt dein Filialleiter heißt:
# git push origin-ssh master

CD ~
git clone anaonymos@192.168.0.224:~/repos/myproject.git myproject-ssh-test
cd meinProjekt-SSH-Test
ls
git log --onelinen
```

---

### Aufgabe 3: GitHub & THGA GitLab

1. Ein [GitHub](github.com), Erstellen Sie ein neues leeres Repo unter Ihrem Konto mit dem Namen `meinProjekt-gh`.
2. Ein [THGA GitLab](gitlab.thga.de), Erste Stellen Sie ein neues Projekt mit dem Namen `meinProjekt-gl`.
3. Für Sie diese im Ihrem lokalen Repository als Fernbedienungen hinzu:

   ```bash
   git remote add github git@github.com:IHR_BENUTZERNAME/meinProjekt-gh.git
   git remote add gitlab git@gitlab.thga.de:IHR_BENUTZERNAME/meinProjekt-gl.git
   ```
4. Schieben Sie Ihre `Meister` Zweig zu beiden `GitHub` und `Gitlab` Fernbedienungen.

> Hinweis: Sie für Ihrem bereits vorhandenen Repository lediglich zwei weiter Bare-Remotes hinzu!

**Ihr Befehle und Ausgabe**

```bash
cd ~/pp5-meinProjekt

git remote add github git@github.com:anaonymos/myproject-gh.git
git remote gitlab hinzufügen git@gitlab.thga.de:anaonymos/myproject-gl.git

git remote -v

git push github main
git push gitlab main

```

---

### Aufgabe 4: Gabel-, Modifikationen- und Zug-/Merge-Anordnung

1. Auf GitHub, **Gabel** eine der Repos von STEMgraph org.
2. Klonen Sie Ihren Fork Lokal, ehemalige Sie einen Zweig `pp5-Änderungen`, und nehmen Sie eine kleine Anderung vor (z. B. aktuelle Sie die README-Datei).
3. Engagieren und pushen `pp5-Änderungen` Zu **Dein** Gabel, dann mögen Sie eine **Pull-Anfrage** Gegen das eigene Repo.
4. Wiederholen Sie stirbt auf THGA GitLab: Forken Sie ein anderes Studenten-Repository, klonen Sie, verzweigen Sie, Andern Sie, pushen Sie und öffnen Sie ein **Zusammenfördungsordnung**. Wenn Ihr Kolleg eine Zusammenfassungsordnung für Ihr Repository geöffnet haben, überprüfen und für Sie sie zusammen oder lehnen Sie sie ab!

**Ihre PR/MR-Links und Beschreibungen**

* GitHub PR: *URL und eine Zusammenfassung in einem Satz einfach*
* GitLab MR: *URL und eine Zusammenfassung in einem Satz einfach*

---

**Denken Sie an Daran:** Danach nicht mehr arbeiten **90 Minuten** und notieren Sie, wo Sie aufgehört haben!
