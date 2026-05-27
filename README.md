# PP5

## Ziel

In dieser Übung werden Sie:

* Git Wenden **Lokal** auf Ihrem eigenen Computer: Erste Sie Zweige, für Sie Commits durch und für Sie sie wieder zusammen.
* Einrichten und interagieren mit einem **Nackt** Git-Repository auf einem SSH‐Zugänglichen Server (zB **vorlesungsserver**, oder jede Maschine, auf die Sie SSH-Zugriff haben).
* Felsen und ziehen zu/von **GitHub** und sterben **THGA GitLab** Server.
* Üben **Gabelung** Ein verstehenes Repo, Anderungen vorkommen und ein einreichen **Pull-Anfrage** (auf GitHub) Oder **Zusammenfördungsordnung** (auf GitLab).

**Wichtig:** Beginnen Sie eine Stoppuhr, wenn Sie beginnen, und arbeiten Sie unterbieten für **90 Minuten**. Sobald die Zeit aufatmen ist, halten Sie sofort an und dokumentieren Sie genau, wo Sie inhalten mussten.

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
# Für Sie hier die Sequenz der von Ihnen ausgeführten Git-Befehle ein
# und die entsprechende Terminalausgabe (z. B. Filialliste, Zusammenführungsnachrichten)
```

---

### Aufgabe 2: Bare Repository auf einem SSH-Server

1. Erste Sie auf Ihrem SSH-Server (z. B. “vorlesungsserver”) eine **Nackt** Repo unter `~/repos/meinProjekt.git`:

   ```bash
   ssh youruser@vorlesungsserver \
     "mkdir -p ~/repos/myproject.git && cd ~/repos/myproject.git && git init --bare"
   ```
2. On your local machine, add it as a remote named `origin-ssh`:

   ```bash
   git remote add origin-ssh youruser@vorlesungsserver:~/repos/myproject.git
   ```
3. Push your `master` branch to `origin-ssh`, then clone it into a fresh directory to verify.

**Your Commands & Output**

```bash
# Paste here the push & clone commands and outputs
```

---

### Task 3: GitHub & THGA GitLab

1. On [GitHub](github.com), create a new empty repo under your account named `myproject-gh`.
2. On [THGA GitLab](gitlab.thga.de), create a new project named `myproject-gl`.
3. In your local repository, add these as remotes:

   ```bash
   git remote add github  git@github.com:YOUR_USERNAME/myproject-gh.git
   git remote add gitlab  git@gitlab.thga.de:YOUR_USERNAME/myproject-gl.git
   ```
4. Push your `master` branch to both `github` and `gitlab` remotes.

> Hint: You are just adding two more bare-remotes to your already existing repository!

**Your Commands & Output**

```bash
# Paste here the remote‐adding & push outputs
```

---

### Task 4: Fork, Modify, and Pull/Merge Request

1. On GitHub, **fork** one of the repos from the STEMgraph org.
2. Clone your fork locally, create a branch `pp5-changes`, and make a small change (e.g., update the README).
3. Commit and push `pp5-changes` to **your** fork, then open a **Pull Request** against the original repo.
4. Repeat on THGA GitLab: fork another students repository, clone, branch, change, push, and open a **Merge Request**. If your peers opened a merge request to your repository, review and merge or decline it!

**Your PR/MR Links & Descriptions**

* GitHub PR: *paste URL and a one-sentence summary*
* GitLab MR: *paste URL and a one-sentence summary*

---

**Remember:** Stop working after **90 minutes** and record where you stopped!
