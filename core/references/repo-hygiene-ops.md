# Repo-Hygiene-Mechanik (SSOT)

> Skript-Verweise gelten nur-wenn das Repo sie führt (Bachelorprojekt-Profil); sonst das Repo-Äquivalent aus `repo.yaml` bzw. `AGENTS.md` des Repos. Lifecycle-Mechanik immer über `python3 ~/scripts/agent-workspace.py`.

Die operative Housekeeping-Mechanik von `repo-hygiene`. Änderungen NUR in dieser Datei.
(`ticket-ops` und Ticket-Pfade retiriert 2026-10-14 mit dem Ticketsystem.)

Repo-Variablen aus `repo.yaml`: `MAIN` = `repo.main_branch` (`main` unten = `$MAIN`),
`task`/`bash scripts/` = `repo.task_runner`, `--ticket` nur wenn `repo.tickets` gesetzt
(sonst `--sweep` ohne Ticket), Cron-Pfad = Repo-Root statt festem Home-Pfad.
```bash
MAIN=$(yq '.repo.main_branch' repo.yaml 2>/dev/null || echo main)
```

DB-Zugriff (MCP-first, `psql()`-Fallback): siehe
[`mcp-tool-guide.md`](mcp-tool-guide.md).

## 0. Arbeitsbaum & Stashes

**Vorbedingung in einer isolierten Session: zuerst `ExitWorktree`.** Dieses Skill operiert
per Definition auf dem Hauptcheckout und auf fremden Worktrees; der Isolations-Guard lehnt
diese Pfade sonst ab — auch für reine Statusabfragen.

Vor jeder Worktree- oder Branch-Aufräumaktion den Arbeitsbaum des Hauptcheckouts und die
Stashes ansehen — sie sind die Quelle von Arbeit, die nirgendwo sonst auftaucht.

**Vorcheck — ein Befehl, nicht zwei Prosa-Regeln [T900016].**

```bash
bash scripts/repo-hygiene-precheck.sh          # 0 = frei, 1 = Befund, 2 = nicht prüfbar
# Zusätzlich Timer-Status prüfen (Daily Sweep läuft automatisch um 08:00 via systemd):
systemctl --user is-active repo-hygiene.service 2>/dev/null || true
```

> **Automatisierungsfenster (08:00–08:15 CET):** Um 08:00 startet automatisch `repo-hygiene.timer` (`repo-hygiene-cron.sh standard`). Während dieses Fensters keine manuellen oder ad-hoc Sweeps starten, um Lock-Kollisionen auf `/tmp/repo-hygiene-tick.lock` zu vermeiden.

**`2` heißt „unbekannt", nicht „blockiert" [T900061].** Unter Git Bash auf Windows ist der
Lock-Test nicht durchführbar — `flock` scheitert am fd-Redirect, und `/tmp` zeigt dort nicht
auf die Lock-Datei, die der Tick unter WSL hält. Bis T900061 fiel dieser Fehler in denselben
Zweig wie „Lock gehalten": der Vorcheck meldete auf jedem Windows-Host dauerhaft einen
laufenden Tick und blockierte §1 grundlos. Jetzt sagt er, dass er es nicht weiß. Die
Konsequenz ist dieselbe wie bei einem echten Tick, aber aus dem richtigen Grund: die
`--porcelain`-Prüfung unmittelbar vor jedem Remove wiederholen, statt sich auf den Vorcheck zu
verlassen.

Er prüft beides: den laufenden Hygiene-Tick **und** den `main-checkout`-Claim im gemeinsamen
Lock-Register (`<git-common-dir>/agent-locks/`). Der zweite Teil ist die Lehre aus dem 2026-08-30: der alte Vorcheck
kannte nur den Tick, und eine **interaktive Fremdsession** mutiert ohne `/tmp/repo-hygiene-tick.lock`.
An diesem Tag geschah das zweimal in einem Lauf — einmal ein `git reset` auf `origin/main`,
einmal ein Branch-Wechsel, der einen Commit auf einem fremden Branch landen ließ. Während beider
Vorfälle war `agent-lock.sh list` leer: der Scope, der genau diesen Konflikt verhindert, wurde
nie beansprucht. Wer auf dem Hauptcheckout arbeitet, beansprucht ihn:

```bash
python3 ~/scripts/agent-workspace.py lock claim main-checkout --repo .
# … Sweep …
python3 ~/scripts/agent-workspace.py lock release main-checkout --repo .
```

> **Lifecycle-Befehle laufen über `agent-workspace.py` [Mishap 2026-11-02].** In Agent-Sessions
> blockt der agent-workspace-Guard (PreToolUse-Hook) die rohen Formen `bash scripts/agent-lock.sh`, (verboten, statt dessen `python3 ~/scripts/agent-workspace.py lock <claim|check|release|list|reap> <scope> [<id>]`)
> `git worktree remove/prune`, `git branch -d/-D`, `git push origin :<ref>`, `gh pr create` und (verboten, statt dessen `python3 ~/scripts/agent-workspace.py finish --path <worktree>; python3 ~/scripts/agent-workspace.py pr create`)
> `gh pr merge`. Die Guard-konformen Gegenstücke stehen jeweils im Abschnitt: `lock`, `finish`, (verboten, statt dessen `python3 ~/scripts/agent-workspace.py pr merge --number <n>`)
> `reap`, `create`, `pr create`, Auto-Merge. Shell-Skripte und systemd-Timer außerhalb einer
> Agent-Session betrifft der Guard nicht.

**Der Fingerabdruck schlägt die Aufzählung.** Mutationsquellen aufzuzählen scheitert an der
nächsten, die niemand kannte — beide Vorfälle waren genau das. Deshalb misst der Vorcheck den
Zustand statt des Verursachers: Snapshot vor der Messung, Prüfung vor der Entscheidung.

```bash
fp=$(bash scripts/repo-hygiene-precheck.sh --snapshot)
# … messen (git status, git stash list, git worktree list, Branch-Bestand) …
bash scripts/repo-hygiene-precheck.sh --verify "$fp"   # rc 1 → neu messen
```

Ein Snapshot, unter dem sich das Repo bewegt hat, ist kein Messwert — gleich ob ein Tick, eine
Fremdsession oder etwas Drittes ihn überholt hat. Real beobachtet am 2026-08-22: Worktree- und
Branch-Bestände mutierten während desselben Laufs mehrfach.

1. **Befund im Hauptcheckout.** `git status --porcelain` im Hauptcheckout — nicht leer ist ein
   Befund, kein Rauschen. Pro Änderung entscheiden: gehört sie zu einer laufenden Arbeit
   (→ in dessen Worktree ziehen), oder ist es ein funktionaler Patch ohne Issue
   (→ GitHub-Issue anlegen und Worktree, **nicht** verwerfen)?

2. **Stash-Inventar.** `git stash list` — ohne Datum ist das Alter nicht sichtbar. Die
   Relevanzprüfung aus Falle 2 ist nötig, weil ein Stash nichts über seinen eigenen Zustand
   erzählt.

3. **Falle 1 — pfadgefilterte Inspektion.** `git stash show -p "stash@{N}" -- <pfad>` scheitert:
   `stash show` nimmt genau eine Revision entgegen, die Pfadangabe wird als zweite gelesen
   („Too many revisions specified"). Brauchbar ist eine Zwei-Revisions-Diff-Form:

   ```bash
   git diff "stash@{N}^" "stash@{N}" -- <pfad>
   ```

   Bei Stashes mit ungetrackten Dateien (`git stash push -u`) zeigt diese Zwei-Revisions-Form
   die Untracked-Teilmenge nicht — ein leerer Diff ist dann kein Relevanzurteil.

4. **Falle 2 — Relevanz entscheiden.** Der Stash-Diff gegen den eigenen Basiscommit sieht
   **immer** ungemergt aus — er beantwortet die Frage „ist der Stash noch relevant?" nicht.
   Maßgeblich sind die konkreten Marker aus dem Stash-Diff, gesucht im heutigen `main`
   (vorher `git fetch origin "$MAIN"`, damit die remote-tracking Ref nicht veraltet ist):

   ```bash
   git grep -F <marker> "origin/$MAIN" -- <pfad>
   # Beispiel ausgerollt (repo.main_branch: main):
   # git grep -F <marker> origin/main -- <pfad>
   ```

   Beleg: die drei Stashes vom 2026-08-08 waren über Commit `0a2493ffd` längst in `main`
   angekommen, ihr eigener Diff zeigte das nicht.

5. **Fail-Closed-Regel.** Lässt sich ein Marker nicht bilden oder die Prüfung nicht abschließen
   (leere Antwort, Fehler): Stash **behalten**. Eine leere Antwort ist kein Urteil — Instanz
   der Grundregel, die §3 einleitend für alle Signale dieses Runbooks festhält.

## 1. Stale Git Worktrees

Pflicht-Vorcheck vor jedem Remove: **Arbeit muss gesichert sein.** Leerer Commit-Bereich allein reicht nicht — ein Worktree kann ungetrackte Änderungen enthalten, die kein `git log` anzeigt.

> **Vorcheck [T003227, erweitert T900016]:** Läuft gerade ein Hygiene-Tick — oder hält eine
> andere Session den `main-checkout`-Claim —, verändern sich Worktrees und Branches unter dem
> Lauf; real beobachtet: 5 von 7 Worktrees mutierten während einer Messung. Maßgeblich ist der
> gemeinsame Vorcheck aus §0 (`bash scripts/repo-hygiene-precheck.sh`); der Lock-Test darunter
> ist dessen Kern und steht hier nur noch zur Erläuterung — er entspricht dem
> `tick_running()`-Muster aus der ehemaligen Factory (T900399: mit dem Factory-Teardown
> entfallen; der `main-checkout`-Lock ist der verbleibende maßgebliche Fall).
> ```bash
> tick_running() {
>   test -f /tmp/repo-hygiene-tick.lock || return 1
>   (flock -n 9 2>/dev/null && return 1 || return 0) 9>/tmp/repo-hygiene-tick.lock
> }
> if tick_running; then
>   echo "Hygiene-Tick läuft — Worktree-Sektion übersprungen oder Messung unmittelbar vor Remove wiederholen"
> fi
> ```
> Bei laufendem Tick die Worktree-Sektion überspringen **oder** die `--porcelain`-Prüfung
> unmittelbar vor dem `git worktree remove` wiederholen — die Remove-Entscheidung darf nie (verboten, statt dessen `python3 ~/scripts/agent-workspace.py finish --path <worktree>`)
> auf einem veralteten Messstand basieren.

```bash
git worktree list

# Erster Vorcheck: unterbrochene git-Operationen. Ein Rebase, der nach der
# Konfliktlösung nicht --continued wurde, hinterlässt nur gestagete Änderungen
# und ist für den allowlist-gefilterten --porcelain-Vorcheck unsichtbar:
# die Konflikte entstehen fast ausschliesslich an Freshness-Generate unter
# components/website/src/data/ und docs/code-quality/ — genau den Pfaden, die die
# Generat-Allowlist entfernt. Der Guard meldet diesen Zustand, repariert aber
# nichts (ein Rebase in einem fremden Worktree fortzusetzen kann einen falschen
# Commit auf einem Branch erzeugen, den der Aufrufer nicht besitzt).
bash scripts/worktree-git-op-guard.sh

# [T015784] --finish raeumt den EINEN Fall ab, in dem dabei kein neuer Inhalt
# entsteht: Rebase, Konflikte alle geloest, keine Kommandos mehr offen, Working
# Tree nach Allowlist sauber. Dort schreibt `rebase --continue` nur fest, was der
# Operator bereits geloest hat. Merges, Cherry-Picks und Rebases mit offenen
# Konflikten bleiben auch mit dem Flag reine Meldung.
#
# Der Abschluss wird am Positiv-Signal belegt, nicht am Exit-Code: das
# Zustandsverzeichnis ist verschwunden UND der Branch-Ref zeigt auf HEAD.
# `git rebase --continue` endete im Fundfall mit rc=0 und schrieb zugleich
# `error: update_ref failed` — dieselbe Signalklasse wie §3 unten. Was nicht
# nachweislich abgeschlossen ist, bleibt Befund (Exit ≠ 0).
bash scripts/worktree-git-op-guard.sh --finish

# Integritäts-Vorcheck des gemeinsamen Objektspeichers (T002994, T002998):
bash scripts/git-worktree-health.sh objects   # 0 intakt, 1 Befund, 2 nicht prüfbar
bash scripts/git-worktree-health.sh orphans   # 0 sauber, 1 Orphan(s), 2 nicht prüfbar

# Für jeden Worktree (außer main, außer aktuell gehaltener):
bash scripts/worktree-clean-check.sh <path>   # 0 sauber, 1 Befund, 2 nicht prüfbar
python3 ~/scripts/agent-workspace.py reap --repo . --dry-run   # REAP/SKIP je Worktree mit Nachweis
git worktree unlock <path> 2>/dev/null || true   # gesperrte Worktrees (T900046) — sonst scheitert das Entfernen (T900340)
python3 ~/scripts/agent-workspace.py finish --repo . --path <path>   # Tag reaped/<branch>, Worktree, Branch, Remote
```

`finish` (und `reap`, das `finish` je Kandidat aufruft) entfernt nur mit Merge-Nachweis und nur
einen Worktree mit leerem `git status --porcelain`:

| Nachweis | Bedeutung |
|----------|-----------|
| `pr:<n>` | gemergter PR, dessen Head exakt der Tip ist |
| `ff:<sha>` | Tip liegt im lokalen Default-Branch |
| `pr:<n>+patch:<k>` | nach dem Head eines gemergten PRs folgen `k` Commits, jeder per `git cherry` patch-identisch im Default-Branch oder leer |
| `patch:<k>` | dasselbe ohne PR, z. B. ein leerer Anchor-Branch |

Kein Nachweis gibt es für Branches, deren Inhalt auf anderem Weg (anders umgesetzt, redigiert,
Sammel-PR) in `main` kam. Das belegt nur der Blob-Vergleich aus §2, und das Entfernen bleibt beim
Menschen (siehe §2 „Guard-Grenze im Auto-Mode").

> **Lokalen Default-Branch zuerst nachziehen.** `ff:` und `patch:` messen gegen den lokalen
> Default-Branch, und `create` spiegelt Skill-Links aus dem Hauptcheckout. Ein Hauptcheckout hinter
> `origin` liefert deshalb zu wenige Nachweise. Am 2026-11-02 lag er 38 Commits zurück.

Die Piping-Form des Vorchecks war trügerisch: `git -C <path> status --porcelain | cut -c4- |
grep -Ev …` verwirft den Exit-Code von `git status`. Fehlt das Worktree-Verzeichnis physisch
(die Registrierung in `.git/worktrees` besteht noch, das Verzeichnis ist weg), schreibt git
`fatal: cannot change to '<path>'` nach stderr und endet mit Exit 128 — die Pipe liefert
trotzdem leere Ausgabe, ununterscheidbar von einem sauberen Worktree, also einer Freigabe zum
Remove. Es gilt dieselbe Grundregel wie in §0 Punkt 5 und §3: eine leere Antwort ist kein Urteil.

> **`git log main..<branch>` taugt hier nicht als Merge-Nachweis.** Dieses Repo mergt via
> squash-and-merge — der Branch-Tip ist danach kein Ancestor von `main`, und die Ausgabe listet
> sämtliche Commits des Branches, auch wenn ihr Inhalt längst in `main` liegt. Real beobachtet an
> `.worktrees/factory-worktree-reaper-T002896`: sieben scheinbar ungemergte Commits, während der
> zugehörige Squash-Commit `e78a30777` bereits in `main` stand. Maßgeblich ist der Blob-Vergleich
> pro Datei aus §2 („Three-dot-Diff-Falle").

### Generat-Abweichungen sind kein Befund

Die frühere Regel „`--porcelain` MUSS leer sein" misst zu grob, um allein zu entscheiden. Jeder
Worktree, in dem ein Plan gestaged oder archiviert wurde, trägt danach ein regeneriertes
`components/website/src/data/test-inventory.json` und ist damit dauerhaft dirty — ohne dass ein Byte eigener
Arbeit darin steht. Wörtlich genommen landet der Aufräumpfad deshalb im Normalfall im
`--force`-Zweig, und ein Schutz, der bei fast jedem legitimen Aufruf übersprungen werden muss,
macht `--force` zum Standardgriff. Danach fällt echte ungesicherte Arbeit im selben Zweig nicht
mehr auf — der Schutz schützt dann nichts mehr.

Es entscheidet also nicht die Leere der Ausgabe, sondern **welche Pfade** abweichen. Folgenlos
sind Plan-Artefakte und Generate, die auf `main` ohnehin fortgeschrieben werden:

Der folgende Block dokumentiert den Filter, den `scripts/worktree-clean-check.sh` anwendet —
er ist Filterbeschreibung, nicht der operative Aufruf.

```bash
# Nicht-allowlistete Abweichungen — nur diese blockieren den Remove.
git -C <path> status --porcelain | cut -c4- \
  | grep -Ev '^(\.agents/plans/|.agents/plans/|docs/code-quality/|components/website/src/data/)' \
  | grep -Ev '^(\.release-please-manifest\.json|components/website/CHANGELOG\.md|components/website/package\.json|docs/spec-atlas\.md)$'
```

Bleibt die Ausgabe leer, ist der Worktree im Sinne dieses Runbooks sauber. `finish` verlangt aber
einen vollständig leeren `--porcelain`: die allowlisteten Generate im Worktree deshalb verwerfen
(`git -C <path> checkout -- <pfade>`, ungetrackte Generate löschen) und dann `finish`. Kommt
etwas zurück, ist das ein echter Befund: **kein Remove**, erst sichern.

> Die Musterliste ist eine Arbeitskopie, keine zweite Quelle: maßgeblich ist `ALLOWLIST=` in
> `scripts/branch-reaper.sh` (im Consumer-Repo), das für Branches dieselbe (verboten, statt dessen `python3 ~/scripts/agent-workspace.py reap`)
> Unterscheidung trifft. Wächst sie dort, gehört der Ausdruck oben nachgezogen.
> In Repos ohne Generat-Allowlist (`repo.generated_artifacts: false`, z. B. `~` dotfiles oder
> `agentic-resources` mit Worktrees unter `~/.worktrees/<repo>/*` via `python3 ~/scripts/agent-workspace.py`)
> gilt direkt `git -C <path> status --porcelain`: jede nicht-leere Ausgabe ist ein echter Befund.

Ein Entfernen gegen nicht-allowlistete Abweichungen ist keine Agent-Entscheidung: `finish` kennt
kein `--force`, und der rohe `git worktree remove --force` ist im Guard gesperrt. (verboten, statt dessen `python3 ~/scripts/agent-workspace.py finish --path <worktree>`)

## 2. Stale Branches

```bash
git fetch --prune                                                  # gone remote-tracking refs
# Lokale Branches OHNE Worktree: create übernimmt den vorhandenen Branch, finish prüft den
# Nachweis (§1-Tabelle) und entfernt Branch, Remote-Branch und Hilfs-Worktree.
p=$(python3 ~/scripts/agent-workspace.py create --repo . <branch>)
python3 ~/scripts/agent-workspace.py finish --repo . --path "$p"
```

Die Branch-Löschungen in den Codeblöcken dieses Abschnitts (`git branch -D`, `git push origin (verboten, statt dessen `python3 ~/scripts/agent-workspace.py finish`)
--delete` bzw. `:<ref>`) beschreiben die Entscheidungslogik. In einer Agent-Session führt sie
`create` + `finish` aus. `finish` löscht den Remote-Branch selbst, nachdem der Archiv-Tag steht.

### Guard-Grenze im Auto-Mode [Mishap 2026-11-02]

Hat ein Branch keinen der Nachweise aus §1 (PR geschlossen und Inhalt anders übernommen, Branch
ohne PR mit eigenständigem Inhalt), bleibt das Entfernen beim Menschen. Den Ausweg des Guards
(`AGENT_WORKSPACE_BYPASS=<grund> <befehl>`) blockt der Auto-Mode-Classifier, auch mit Freigabe
im Chat. Nicht erneut versuchen und keinen Umweg bauen. Stattdessen dem Menschen den Beleg
(Blob-Vergleich, PR-Kommentar) und die fertigen Befehle übergeben, Archiv-Tags zuerst:

```bash
git push origin <sha>:refs/tags/reaped/<branch> :refs/heads/<branch>   # Tag und Remote-Delete in einem Push
git worktree remove <path>                                              # nur bei leerem --porcelain  # verboten (Guard); statt dessen: python3 ~/scripts/agent-workspace.py finish --path <worktree>
git branch -D <branch>  # verboten (Guard); statt dessen: python3 ~/scripts/agent-workspace.py finish
```

> **Reihenfolge: Reaper VOR [gone]-Prune [T003183].** `scripts/branch-reaper.sh` löscht (verboten, statt dessen `python3 ~/scripts/agent-workspace.py reap`)
> Remote-Branches und erzeugt dabei selbst neue `[gone]`-Upstreams (der lokale Branch überlebt
> den Remote-Delete). Läuft der `[gone]`-Prune **vor** dem Reaper, bleiben diese Refs bis zum
> nächsten Lauf liegen. Kanonische Reihenfolge im Sweep:
> 1. `scripts/branch-reaper.sh --sweep` (`--ticket T00XXXX` nur wenn `repo.tickets` gesetzt), dann (verboten, statt dessen `python3 ~/scripts/agent-workspace.py reap`)
> 2. `git fetch --prune` + der `[gone]`-Block unten.
>
> **Archiv-Tag als zweites zulässiges Positiv-Signal [T003183]:** Der Reaper pusht vor jedem
> Delete den Branch-SHA als `refs/tags/reaped/<branch>`. Ein vorhandener Archiv-Tag belegt,
> dass der Branch **sicher** abgeräumt wurde (Inhalt ist unter dem Tag erhalten) — das
> `[gone]`-Delete darf sich dann auf den Tag stützen, ohne den merged-PR-Nachweis zu brauchen:
> ```bash
> git rev-parse --verify refs/tags/reaped/<branch>  # vorhanden → git branch -D belegt sicher (verboten, statt dessen `python3 ~/scripts/agent-workspace.py finish`)
> ```
>
> `--merged` verfehlt squash-gemergte Branches. Dieses Repo mergt via squash-and-merge
> (Dev-Regel 3) — der Branch-Tip ist danach KEIN Ancestor von `main`, `git branch -d` verweigert.
> Erkennung: Upstream ist **[gone]** (seit T004612 vom Reaper bzw. Schritt 7.5 gelöscht — der
> Merge-Flow löscht nicht mehr) + PR nachweislich gemergt → force-delete:
> ```bash
> git for-each-ref --format='%(refname:short) %(upstream:track)' refs/heads \
>   | awk '$2 == "[gone]" {print $1}' \
>   | while read -r b; do
>       # Positiv-Signal 1: der Reaper-Archiv-Tag belegt die sichere Ablage — der
>       # Branch-SHA liegt unter refs/tags/reaped/<b>, ein merged-PR-Nachweis ist dann
>       # entbehrlich [T003183].
>       if git rev-parse --verify --quiet "refs/tags/reaped/$b" >/dev/null 2>&1; then
>         git branch -D "$b"   # safe: Inhalt unter refs/tags/reaped/<b> archiviert (verboten, statt dessen `python3 ~/scripts/agent-workspace.py finish`)
>         continue
>       fi
>       # Positiv-Signal 2: nachweislich gemergter PR. Exit-Code auswerten, NICHT die
>       # leere Ausgabe [T002523-M7]: "gh sagt kein
>       # gemergter PR" und "gh konnte nicht antworten" erzeugen beide eine leere
>       # Ausgabe. Der Fehlerfall saehe sonst aus wie ein gueltiger Messwert. Real
>       # beobachtet: mitten in einer Schleife ueber 13 Branches brach gh mit
>       # "error connecting to api.github.com" ab; der betroffene Branch galt als
>       # "kein PR", obwohl sein PR gemergt war.
>       if ! merged=$(gh pr list --head "$b" --state merged --json number -q '.[0].number' 2>&1); then
>         echo "SKIP $b — gh-Abfrage fehlgeschlagen: $(printf '%s' "$merged" | head -1)"
>         continue
>       fi
>       if [ -n "$merged" ]; then
>         git branch -D "$b"   # safe: PR #$merged merged, remote gone (verboten, statt dessen `python3 ~/scripts/agent-workspace.py finish`)
>       else
>         echo "SKIP $b — upstream gone but no merged PR found; inspect manually"
>       fi
>     done
> ```
> Nur `-D` (force) funktioniert hier — git sieht die Squash-History nicht.
>
> **Remote-Löschungen bündeln [T002523-M8]:** Ab etwa einem Dutzend Branches ist die
> Schleifenform mit je einem `git push origin --delete <branch>` nicht mehr praktikabel —
> jeder Push ist eine eigene Netzrunde und triggert die lokalen pre-push-Hooks (u. a.
> `task quality:check`). Bei 20 Branches lief das real nach 12 Löschungen in ein
> Zwei-Minuten-Limit und hinterließ eine halb erledigte Aufgabe. Erst alle Kandidaten
> **prüfen**, dann in **einem** Aufruf löschen:
> ```bash
> git push origin $(for b in $KANDIDATEN; do echo ":$b"; done)
> ```
> Der Prüfteil bleibt pro Branch, nur der Schreibteil wird gebündelt.
>
> **Zeitzonen-Falle bei Nach-Merge-Commits [T002495-M1]:** `gh pr list --json mergedAt` liefert UTC (`Z`-Suffix), `git log --format='%cI'` lokale Offset-Zeit. Vor dem Vergleichen beide auf UTC normalisieren (`TZ=UTC git log -1 --format='%cd' --date=format-local:'%Y-%m-%dT%H:%M:%SZ'`), sonst meldet der Vergleich falsche Nach-Merge-Commits.
>
> **Three-dot-Diff-Falle (`origin/main...<branch>`) [T002495-M2, T900748]:** Three-dot zeigt den Diff seit dem Abzweigpunkt (`merge-base`), der sich beim Squash-Merge nicht verschiebt. Um echte ungemergte Änderungen zu prüfen, nur eigene Quelldateien gegen `origin/main` vergleichen. Wichtig: `git rev-parse` gibt bei nicht existierenden Pfaden sein Argument auf stdout aus — vor dem Hashvergleich muss die Existenz mit `git cat-file -e` geprüft werden, damit beidseitig gelöschte Dateien nicht fälschlich als abweichend gemeldet werden:
> ```bash
> mb=$(git merge-base "origin/$MAIN" "$b")
> for f in $(git diff --name-only "$mb" "$b"); do
>   git cat-file -e "$b:$f" 2>/dev/null && eb=1 || eb=0
>   git cat-file -e "origin/$MAIN:$f" 2>/dev/null && em=1 || em=0
>   if [ $eb -eq 1 ] && [ $em -eq 1 ]; then
>     [ "$(git rev-parse "$b:$f")" = "$(git rev-parse "origin/$MAIN:$f")" ] || echo "ABWEICHEND: $f"
>   elif [ $eb -eq 1 ]; then
>     echo "ABWEICHEND (nur-branch): $f"
>   elif [ $em -eq 1 ]; then
>     echo "ABWEICHEND (nur-main): $f"
>   fi
> done
> ```

### Verwaiste Remote-Branches (ohne PR) [T002520]

`--merged` und `[gone]` erfassen nur Branches, die selbst gemergt wurden. Plan-Branches laufen aber häufig über einen Sammel-PR nach `main` — auf ihrem eigenen Ref
findet nie ein Merge statt, also bleiben sie liegen (am 2026-08-01: 24 von 26 Remote-Branches
ohne jeden PR). Diese Fälle deckt `scripts/branch-reaper.sh` ab; im Post-Merge-Workflow läuft er (verboten, statt dessen `python3 ~/scripts/agent-workspace.py reap`)
automatisch, manuell zum Nachsehen:

```bash
# Einzel-Lauf (Post-Merge-Pfad; --ticket nur wenn repo.tickets gesetzt)
bash scripts/branch-reaper.sh --ticket T00XXXX --dry-run   # zeigt REAP-/KEEP-Zeilen mit Begründung  # verboten (Guard); statt dessen: python3 ~/scripts/agent-workspace.py reap
bash scripts/branch-reaper.sh --ticket T00XXXX             # löscht, nach Archiv-Tag-Push  # verboten (Guard); statt dessen: python3 ~/scripts/agent-workspace.py reap

# Ticketloser Inspektionsblick über ALLE Remote-Branches
bash scripts/branch-reaper.sh --dry-run                    # Kandidatenliste ohne Ticketzwang  # verboten (Guard); statt dessen: python3 ~/scripts/agent-workspace.py reap

# Lösch-Sweep: alle verwaisten Branches (braucht kein --ticket — die ID wird aus dem
# Branch-Namen extrahiert, das Archiv-Tag dokumentiert den gelöschten Ref)
bash scripts/branch-reaper.sh --sweep --dry-run            # zeigt, was gelöscht würde  # verboten (Guard); statt dessen: python3 ~/scripts/agent-workspace.py reap
bash scripts/branch-reaper.sh --sweep                      # löscht mit Archiv-Tag  # verboten (Guard); statt dessen: python3 ~/scripts/agent-workspace.py reap
```

Gelöscht wird nur, wenn kein offener PR existiert, das Ticket `done`/`archived` ist **und** jede
Blob-Abweichung zu `main` in der Allowlist des Skripts liegt (Plan- und Generat-Pfade). Beide
Signale sind nötig: „Blob-Diff leer" allein hätte 1 von 20 realen Leichen erfasst, „Ticket done"
allein hätte auch die einzige Kopie eines nie gemergten Deliverables gelöscht (T002431).

> **Ein nicht ermittelbarer Ticket-Status ersetzt das erste Signal, hebt es aber nicht auf
> [T012412].** Antwortet `ticket.sh get --id <id>` mit rc=0 und **leerer** stdout, ist das eine
> fehlende Messung — keine Aussage über den Ticket-Zustand. Der Reaper wertet dann die
> Positiv-Signale aus T007032 aus (eigener MERGED-PR mit `headRefOid` == Remote-Tip, oder ein
> MERGED-Nachfolger mit identischen Blobs) und löscht **nur**, wenn eines davon greift; ohne
> Positiv-Signal bleibt es beim KEEP mit „Ticket-Status nicht ermittelbar". Ein **gelesener**,
> nicht-terminaler Status (`in_progress`) bleibt unverändert ein hartes KEEP — er ist eine
> Aussage, kein fehlender Messwert.
>
> Entscheidend ist, was dabei **nicht** passiert: Der unbekannte Status fällt nicht auf den
> Allowlist-Check durch. Täte er das, wäre „Ticket done" als zweites nötiges Signal ausgehebelt
> und der T002431-Fall wieder offen. Anlass war der Ticket-DB-Drop vom 2026-08-18, nach dem
> jede `external_id` unterhalb `T012401` leer beantwortet wird: der Sweep meldete 10 von 15
> Branches als „nicht ermittelbar", 8 davon mit nachweislich gemergtem PR.

### Zentraler Worktree-Hook verhindert Remote-Cleanup [T901525/T901533]

Der zentrale `agent-workspace`-Pre-Push kann einen Push aus dem Hauptcheckout
ablehnen. Beobachtet: Der Reaper meldete trotzdem Exit 0, während der Remote-Ref
noch bestand. Deshalb die tatsächlichen Refs nachprüfen, keinen Hook umgehen und
bei erhaltenem Branch den Cleanup als offen berichten.

Für diesen Ausnahmefall einen eigenen temporären Control-Worktree mit dem
offiziellen `/home/patrick/scripts/agent-workspace.py` anlegen. Dort den exakt passenden
`MERGED`-PR-Head und strukturierten Archiv-Receipt erneut prüfen, denselben Head
unter `reaped/` archivieren und den Remote-Branch mit expliziter erwarteter SHA
als Lease löschen. Archiv-Ref und Löschung positiv verifizieren; erst danach nur
den eigenen sauberen Control-Worktree und dessen Branch entfernen. Fremde Claims
und Änderungen bleiben erhalten. Den Defaultbranch aus GitHub beziehungsweise
`origin/HEAD` bestimmen und frisch fetchen; neue Development-Branches darauf
aufsetzen, statt das möglicherweise veraltete HEAD des Hauptcheckouts zu nehmen.

## 3. PR-Triage → mergen (Ticket-Close entfiel mit dem Retirement 2026-10-14)

### Grundregel: ein leeres Signal ist kein Urteil

Alle Fehldiagnosen, die dieser Abschnitt sammelt, sind Instanzen **einer** Fehlerklasse: ein
Signal meldet Gesundheit, ohne das Attestierte geprüft zu haben. Es entsteht immer gleich —
eine Abfrage liefert nichts zurück, und die auswertende Logik liest „nichts" als „nichts
Schlechtes". Deshalb gilt für jede Prüfung in diesem Abschnitt:

> **Eine leere Antwort muss von einer negativen unterscheidbar sein.** Erst prüfen, dass die
> Messung überhaupt stattgefunden hat (Antwort da? Aufruf erfolgreich?), dann auf das
> **positive** Signal prüfen — nie auf die Abwesenheit des negativen. Lässt sich das erste
> nicht belegen, ist das Ergebnis kein Messwert, sondern ein Fehler.

Belegte Fundstellen, jede mit ihrer Gegenprobe unten im Detail:

| Signal | Trügerisch leer, weil … | Gegenprobe |
|--------|-------------------------|------------|
| `mergedAt` [T002498-M5] | `gh` konnte nicht antworten | Rohantwort auf Nichtleere prüfen, dann Feld |
| `statusCheckRollup` / `gh pr checks` [T002821] | GitHub liefert leeres Rollup trotz existierender Runs | `gh run list --branch <b>` |
| leere Checkliste bei CONFLICTING PR [T002822] | Konflikt unterdrückt CI — Symptom identisch mit „noch nicht gestartet" | `mergeStateStatus` + lokaler Probe-Merge |
| `all(...)`-Prädikat über der Check-Liste [T003109] | `all` über der leeren Menge ist per Definition `true` — die Warteschleife liest „keine Checks mehr pending" | Nichtleere zuerst prüfen (eigenständiger `length == 0`-Schritt), dann das Prädikat — gemeinsame Funktion `ci_checks_verdict` (scripts/lib/ci-checks.sh) |
| Probe-Schleife mit `2>/dev/null` [T002847] | harter Fehler wurde zu stiller Leerzeile | stderr sichtbar lassen, Exit-Code getrennt messen |
| Title-Dedupe-Guard (§4) [T002844] | prüft nur offene Issues, nicht den Mishap-Buffer | `gh issue list` + zweite Quelle |

Unterschied zu T002822: Dort handelt es sich um die MANUELLE Fehllesart einer leeren Checkliste — man sieht die leere Liste wenigstens; hier ist es das AUTOMATISIERTE `all(...)`-Prädikat — man sieht nur `true`. Verwandt, aber nicht deckend. Analog zur Positiv-Anker-Pflicht (CLAUDE.md T002356-M1): Ein Prädikat über einer womöglich leeren Menge braucht eine vorgeschaltete Nichtleere-Prüfung — anderer Gegenstand. Die Logik ist zentral in `ci_checks_verdict` (scripts/lib/ci-checks.sh) implementiert, um vakuose Zustände zu vermeiden.

```bash
gh pr list --state open --json number,title,headRefName,statusCheckRollup,reviewDecision,isDraft,mergeStateStatus
```

Pro PR Titel, Branch und verknüpfte Issues notieren (GitHub-Relation, kein Titel-Parsing —
das Ticketsystem ist retiriert):

```bash
TITLE=$(gh pr view <number> --json title -q '.title')
BRANCH=$(gh pr view <number> --json headRefName -q '.headRefName')
gh pr view <number> --json closingIssuesReferences -q '.closingIssuesReferences[].number'
```

* **Merge (mergeable, CI grün, kein Draft):** Im Bachelorprojekt aktiviert
  `.github/workflows/auto-enable-automerge.yml` Squash-Auto-Merge auf jedem Nicht-Draft-PR;
  GitHub mergt, sobald die Required-Checks grün sind. Ein Draft wird mit `gh pr ready <number>`
  freigegeben, neue PRs entstehen mit `python3 ~/scripts/agent-workspace.py pr create --repo
  <worktree> --title … --body-file … [--ready]`. Rohes `gh pr merge`/`gh pr create` blockt der (verboten, statt dessen `python3 ~/scripts/agent-workspace.py pr create; python3 ~/scripts/agent-workspace.py pr merge --number <n>`)
  Guard. In Repos ohne Auto-Merge-Workflow merget der Mensch oder ein freigegebener Bypass:
  ```bash
  # KEIN --delete-branch (T004612): das plan-Archiv läuft nach dem Merge und braucht
  # den Branch noch; Verwaiste räumen branch-reaper.sh bzw. finish ab.  # verboten (Guard); statt dessen: python3 ~/scripts/agent-workspace.py reap
  gh pr merge <number> --squash   # außerhalb einer Agent-Session  # verboten (Guard); statt dessen: python3 ~/scripts/agent-workspace.py pr merge --number <n>
  ```
  > **Exit 1 nach Squash-Merge ist KEIN Fehler** (`not possible to fast-forward` — der PR ist
  > trotzdem gemergt). **Immer per Timestamp verifizieren, nie per Exit-Code:**
  > ```bash
  > m=$(gh pr view <number> --json mergedAt -q '.mergedAt')  # leer = offen; Timestamp = gemergt
  > [ -n "$m" ] || { echo "FAIL: mergedAt leer (gh API-Ausfall?)"; exit 1; }
  > # Offline-Anker als Alternative — Squash-Commit in origin/main via Branch-Namen:
  > # SQUASH=$(git log "origin/$MAIN" --grep="<BRANCH>" --format='%cI' -1)
  > # [ -n "$SQUASH" ] || { echo "FAIL: kein Squash-Commit gefunden"; exit 1; }
  > ```
  > **Leere Antwort ist KEIN Urteil [T002498-M5]:** Der Timestamp-Verifikation fehlt der
  > Fall „Antwort fehlt ganz". Schlägt der vorangegangene `gh`-Aufruf fehl (z.B.
  > `error connecting to api.github.com`), ist `$m` LEER — und „leer = offen" würde einen
  > Merge-Watch fälschlich als „kein Wissen" statt als Fehler behandeln. Eine Watch-Schleife
  > der Form `grep -q '^merged=nein' || { echo GEMERGT; break; }` wertet dieselbe leere Antwort
  > als Erfolg (beobachtet bei PR #3563: open + DIRTY, gemeldet als gemergt). Gemeinsamer
  > Nenner aller drei Fälle (0 Checks, leeres Log, leere Antwort): **die auswertende Logik muss
  > eine LEERE Antwort von einer NEGATIVEN unterscheiden.** Korrektes Muster — erst die leere
  > Antwort abfangen und explizit NICHT urteilen, dann auf das positive Signal prüfen, nie auf
  > die Abwesenheit des negativen:
  > ```bash
  > raw=$(gh pr view <number> --json mergedAt 2>/dev/null)
  > [ -n "$raw" ] || { echo "API-Fehler — KEIN Urteil, erneut versuchen"; exit 1; }
  > m=$(printf '%s' "$raw" | jq -r '.mergedAt')
  > [ -n "$m" ] && [ "$m" != "null" ] || { echo "FAIL: mergedAt leer"; exit 1; }
  > ```
  Bei noch laufendem CI genügt der gesetzte Auto-Merge — GitHub mergt, sobald die Checks grün
  sind; den Abschluss über `mergedAt` belegen (Warteschleife als Hintergrund-Job, nicht pollen).

* **Verknüpfte Issues kommentieren, sobald `mergedAt` gesetzt ist** (nur wenn Issues
  gefunden; Merge-Keywords schließen sie automatisch, der Kommentar dokumentiert):
  ```bash
  gh issue comment <issue> --body "PR #<number> merged."
  ```
  Keine Issues verknüpft → PR ist unverknüpft: notieren, nichts anfassen.

* **Kein Ticket-Close:** Das Ticketsystem ist retiriert (2026-10-14) — nach gesetztem
  `mergedAt` gibt es nichts mehr zu schließen. Merge im Hygiene-Report notieren.
  (Sicherheitsnetz-Notiz: weder `gh`-Metadaten noch Reports unterscheiden Auto-Merge von
  Hand-Merge — bei Unklarheit manuell gegenprüfen.)
  (Historisch T900103: gemergte PRs wurden gegen offene Tickets abgeglichen —
  gegenstandslos ohne Ticket-Backend.)

* **CI-Failures:** `gh pr checks <number>` diagnostizieren. Rote PRs nie mergen. Bekannter Flake →
  re-run; sonst PR offen lassen.

  > **Rot gemeldet ≠ failure: cancelled/skipped gegenprüfen [T003224].** Ein aggregierter
  > Check (z.B. ein Workflow-Run) meldet `failure`, obwohl alle Jobs success/cancelled sind —
  > etwa wenn ein Lauf nach grünem Durchlauf abgebrochen oder ein Re-Run gestoppt wurde.
  > `cancelled`/`skipped` ist kein Codefehler: ein Re-Run genügt, ein Fix-Subagent ist
  > Fehlalarm. Bei rot gemeldetem Check IMMER auf Job-Ebene gegenprüfen:
  > ```bash
  > # Run-ID des roten Checks holen, dann:
  > gh run view <run> --json jobs -q '.jobs[]|select(.conclusion=="failure")'
  > # keine Treffer → cancelled/skipped, kein Fehler (Re-Run genügt)
  > ```
  > Die Warteschleife (`devflow-ci-watch.sh`) wertet deshalb nur echte
  > `FAILURE`/`TIMED_OUT`-Conclusions am aktuellen PR-HEAD als rot und verifiziert
  > `conclusion=="failure"`-Jobs, bevor sie einen Fehler meldet.

  > **„no checks reported" ist kein CI-Zustand [T002821]:** `gh pr checks <n>` antwortete an
  > PR #3916 mit „no checks reported on the branch", `gh pr view --json statusCheckRollup`
  > lieferte ein **leeres Array** — während `gh run list --branch <b>` fünf abgeschlossene
  > Runs zeigte, darunter einen CI-Run mit `conclusion=failure`. Der PR-HEAD war identisch mit
  > dem Remote-Branch-Tip, es lag also kein nachträglicher Push vor. Die Meldung liest sich als
  > „Workflows noch nicht gestartet" und lenkt auf die Actions-Infrastruktur, obwohl der PR
  > schlicht an zwei BATS-Tests scheiterte. Bei leerem Rollup deshalb **immer** gegenprüfen:
  > ```bash
  > gh run list --branch "$BRANCH" --limit 10 \
  >   --json databaseId,name,headSha,status,conclusion
  > ```
  > und die Runs auf den PR-HEAD (`gh pr view <n> --json headRefOid`) filtern.

  > **Leere Checkliste kann auch Konflikt heißen [T002822]:** An PR #3915 existierten **null**
  > Workflow-Runs, weil der PR mit `main` konfligierte — dass ein CONFLICTING PR die CI
  > unterdrückt, steht in
  > [`dev-flow-gotchas.md`](dev-flow-gotchas.md), sein
  > **Symptom** war bisher nirgends notiert: `gh pr checks` liefert exakt dieselbe Meldung wie
  > bei einem nicht gestarteten Lauf, und `mergeStateStatus` stand auf `UNKNOWN`. Reihenfolge
  > bei leerer Checkliste deshalb: erst `mergeStateStatus` lesen, und bei `UNKNOWN` oder
  > `DIRTY` die Konfliktprobe unten anwenden — das trennt „Konflikt" von „noch nicht
  > gestartet" eindeutig:
  > ```bash
  > gh pr view <n> --json mergeStateStatus -q '.mergeStateStatus'
  > ```
  > `UNKNOWN` bedeutet dabei nur, dass GitHub die Mergebarkeit noch nicht berechnet hat — auch
  > das ist eine fehlende Messung, kein Befund.
  >
  > **Konfliktprobe per `git merge-tree` — der Normalfall [T003181].** Primäre Gegenprobe ist
  > die nicht-invasive Form: sie fasst weder Working Tree noch Index an und funktioniert
  > deshalb auch in einem dirty Worktree (der Normalfall, denn Freshness-Generate machen jeden
  > PR-Worktree dauerhaft dirty):
  > ```bash
  > git fetch origin "$MAIN"
  > out=$(git merge-tree --write-tree --name-only "origin/$MAIN" HEAD)
  > rc=$?
  > if [ "$rc" -eq 0 ]; then
  >   echo "konfliktfrei — Tree-SHA: $out"    # Ausgabe = SHA des Merge-Ergebnisses
  > else
  >   echo "KONFLIKT in: $out"                # Ausgabe = konfligierende Dateiliste
  > fi
  > ```
  > Exit 0 + Tree-SHA ist **konfliktfrei** (auch wenn der Working Tree dirty ist — ein
  > Phantomkonflikt aus `merge=ours`-Generate meldet hier sauber, weil die Generate auf main
  > ohnehin fortgeschrieben werden). Exit ≠ 0 + Dateiliste ist ein **echter** Konflikt.
  > Der invasive Arbeitsbaum-Merge (`git merge origin/main --no-commit --no-ff` + `git diff
  > --name-only --diff-filter=U`) bleibt nur für den Fall, in dem Konfliktmarker im Working
  > Tree sichtbar sein sollen — er ist die Ausnahme, nicht der Primärweg.
  >
  > **Veralteten Arbeitsbaum-Merge ersetzen [T003181]:** Der früher dokumentierte
  > Probe-Merge verändert den Working Tree und muss danach mit `git merge --abort`
  > zurückgerollt werden; in einem dirty Worktree (Normalfall, s. o.) ist er nicht gangbar.

### PR-Branch auf `main` nachziehen

Nötig bei `mergeStateStatus=BEHIND` und bei den Phantom-Konflikten aus `merge=ours`
(generierte Artefakte melden auf GitHub `DIRTY`, obwohl der Merge lokal sauber läuft —
GitHub führt keine Custom-Merge-Driver aus; Details in
[`dev-flow-gotchas.md`](dev-flow-gotchas.md)).

> **Erst den Fall bestimmen — die beiden Fälle haben verschiedene Wege [T002823]:**
> Bei **`BEHIND`** ist `update-branch` (Schritt 1/2) der Weg. Bei einem
> **`merge=ours`-Phantomkonflikt** ist er es **nicht**: er scheitert an genau demselben
> Phantomkonflikt. Real beobachtet an PR #3915: `mergeStateStatus=DIRTY`,
> `gh api --method PUT …/update-branch` antwortete **HTTP 422 „merge conflict between base and
> head"** — während lokal `git merge origin/main` glatt durchlief und
> `git diff --name-only --diff-filter=U` **leer** blieb. Ursache sind die Freshness-Generate
> (`components/website/src/data/test-inventory.json`, `test-inventory.json`), die in `.gitattributes`
> einen Custom-Merge-Driver tragen, den GitHub nicht ausführt.
>
> Unterscheiden mit dem lokalen Probe-Merge aus §3 („Leere Checkliste kann auch Konflikt
> heißen"): bleibt `--diff-filter=U` leer, ist es der Phantomkonflikt. Dann ist der **lokale
> Merge der einzige Weg** — Schritt 1/2 überspringen und direkt so vorgehen:
> ```bash
> git fetch origin "$MAIN" && git merge "origin/$MAIN"    # läuft lokal konfliktfrei durch
> task freshness:regenerate                          # Generate gegen den neuen Stand neu bauen
> git add -- components/website/src/data/test-inventory.json components/website/src/data/test-inventory.json
> git commit --amend --no-edit || git commit -m "chore: regenerate freshness artifacts"
> git push origin HEAD                               # Merge-Commit pushen — danach ist der PR sauber
> ```

1. **Wenn die `gh`-Version es kann** (nur bei `BEHIND`):
   ```bash
   gh pr update-branch <number>
   ```
   > **Nicht jede installierte `gh` kennt das Subkommando** — 2.45.0 (Ubuntu-Paket, Stand
   > 2026-07-27) tut es **nicht** und antwortet stattdessen mit der generischen `gh pr`-Hilfe.
   > Das ist leicht zu übersehen: der Aufruf endet mit Exit 0, ohne irgendetwas zu tun.
   > Prüfen mit `gh pr update-branch --help | head -1` — kommt „Work with GitHub pull
   > requests." statt einer `update-branch`-Beschreibung, ist es nicht vorhanden.

2. **REST-Fallback (funktioniert mit jeder `gh`-Version):**
   ```bash
   OWNER_REPO=$(gh repo view --json nameWithOwner -q '.nameWithOwner')
   HEAD_SHA=$(gh pr view <number> --json headRefOid -q '.headRefOid')
   gh api --method PUT "repos/$OWNER_REPO/pulls/<number>/update-branch" \
     -f expected_head_sha="$HEAD_SHA"
   ```
   `expected_head_sha` ist der Schutz gegen ein Rennen: hat jemand zwischenzeitlich auf den
   Branch gepusht, schlägt der Aufruf mit 422 fehl, statt fremde Arbeit zu überschreiben.
   Den SHA deshalb per `gh pr view` frisch holen und **nicht** aus einem lokalen
   `git rev-parse HEAD` nehmen — lokal kann der Branch veraltet sein.

   > **422 ist nicht immer das Rennen [T002823]:** Lautet der Fehlertext „merge conflict
   > between base and head" (statt eines SHA-Mismatch), ist es der Phantomkonflikt von oben,
   > und ein Retry hilft nie — auf den lokalen Merge wechseln.

3. Danach die generierten Artefakte gegen den neuen Stand neu bauen und committen:
   ```bash
   git fetch origin <branch> && git reset --hard origin/<branch>
   task freshness:regenerate
   ```
   [T002347]

### Probe-Schleifen: stderr nicht unterdrücken [T002847]

Dieselbe Fehlerklasse trifft nicht nur GitHub-Antworten, sondern jede Schleife, die einen
Zustand über mehrere IDs abfragt. Real beobachtet beim Abfragen von acht PR-States:

```bash
# FALSCH — acht leere Zeilen, gelesen als "PRs haben keinen State"
for n in 101 102 …; do
  s=$(gh pr view "$n" --json state -q '.state' 2>/dev/null)
  echo "$n: $s"
done
```

Schlägt ein `gh`-Aufruf fehl (z.B. `error connecting to api.github.com`), ist `$s`
LEER — und die Schleife meldet acht leere Messwerte statt acht Fehler. Der
Fehlerfall ist vom legitimen Leerwert nicht zu unterscheiden.

Auch die naheliegende Gegenprobe misst das Falsche:

```bash
gh pr view "$n" --json state 2>&1 | head -5; echo "exit=$?"   # FALSCH: Exit von head
```

Regeln:

1. In Probe-Schleifen stderr **nicht** unterdrücken.
2. Den Exit-Code **getrennt von der Pipeline** auswerten (Aufruf zuerst in eine Variable oder
   Datei, `$?` direkt danach; alternativ `set -o pipefail` bzw. `${PIPESTATUS[0]}`).
3. Ein leeres Ergebnis ist erst dann ein Messwert, wenn der Aufruf **nachweislich erfolgreich**
   war — sonst gilt die Fail-Closed-Regel aus §0 Punkt 5: kein Urteil.

```bash
for n in 101 102 …; do
  if ! out=$(gh pr view "$n" --json state -q '.state' 2>&1); then
    echo "$n: FEHLER — $(printf '%s' "$out" | head -1)"; continue
  fi
  echo "$n: $out"
done
```

## 4. GitHub-Issue-Intake (selten)

Issues leben auf GitHub — das Ticket-Backend entfiel mit dem Retirement (2026-10-14).
Falls `gh issue list --state open` etwas liefert:

1. **Title-Dedupe-Guard [T001210]:** Vor dem Anlegen nach einem offenen Issue mit gleichem
   (case-insensitivem, whitespace-normalisiertem) Titel suchen. Existiert eines:
   KEIN Duplikat anlegen — Kommentar mit der Re-Trigger-Quelle ans bestehende Issue, dann
   `gh issue close <n> --comment "Duplicate of #<m>."`.

   > **Der Guard braucht eine zweite Quelle: `.mishaps.log` [T002844].** Die Issue-Suche
   > allein meldet „kein Duplikat", ohne alle Orte geprüft zu haben — lokale Einträge
   > tauchen in keiner Issue-Query auf. Vor dem Anlegen deshalb **beide** Quellen prüfen:
   > ```bash
   > gh issue list --state open --search "<stichworte>"   # offene Issues
   > grep -i "<stichworte>" .mishaps.log                 # lokale Befunde (Datei fehlt = leer;
   >                                                     # Lesefehler ist KEIN „leer" — Fail-Closed, §3)
   > ```
2. Neues Issue mit Labeln anlegen (`gh issue create --title … --label … --body …`).
3. Altes Duplikat schließen: `gh issue close <n> --comment "Superseded by #<m>."`
4. Kein Tracking-Umbau: Issues bleiben Issues. Arbeitsauftrag = Branch + Worker-Sandbox
   (`operations-management`), kein Ticket, kein Intake-Transfer.

## 5. (entfallen, T900399)

## 6. Proactive Hygiene Recommendations

Nach jedem Durchlauf der Abschnitte 0–5 wird ein **Recommendation-Report** ausgegeben.
Ziel: nicht nur aufräumen, sondern dem Operator sagen, welche 3 Aktionen den größten
Hygiene-Gewinn bringen — priorisiert nach Impact.

### 6.1 Hygiene-Metriken erheben

```bash
# Stale Worktrees (ohne Hauptcheckout $MAIN, ohne aktuell geclaimte)
git worktree list | grep -v "\\[$MAIN\\]" | wc -l

# Stale Branches (lokal, remote-tracking gone)
git for-each-ref --format='%(refname:short) %(upstream:track)' refs/heads \
  | awk '$2 == "[gone]" {print $1}' | wc -l

# Offene PRs nach Status (Fail-Closed: erst Aufruf prüfen, dann bucketen)
if pr_raw=$(gh pr list --state open --json number,title,statusCheckRollup,isDraft,createdAt 2>&1); then
  printf '%s' "$pr_raw" | jq '
    map(. + {
      bucket: (
        if .isDraft then "draft"
        elif (.statusCheckRollup | length) == 0 then "no-ci"
        elif any(.statusCheckRollup[]; .conclusion == "FAILURE" or .conclusion == "TIMED_OUT" or .state == "FAILURE" or .state == "ERROR") then "ci-failing"
        elif any(.statusCheckRollup[]; .status != "COMPLETED" and .state != "SUCCESS") then "ci-pending"
        else "ci-ok"
        end
      )
    })
    | group_by(.bucket)
    | map({key: .[0].bucket, count: length})
  '
else
  echo "FEHLER bei gh pr list: $(printf '%s' "$pr_raw" | head -1)" >&2
fi
```

### 6.2 Aging-Report

PRs, Worktrees und Branches nach Alter bucketen (Ticket-Spalte entfiel mit dem Retirement):

| Alter | Worktrees | Branches | PRs | Bedeutung |
|-------|-----------|----------|-----|-----------|
| <1d | N | N | N | Aktiv — nicht anfassen |
| 1–7d | N | N | N | Normal — prüfen ob gemergt/abandoned |
| 7–30d | N | N | N | **Aufräumkandidat** — wahrscheinlich vergessen |
| >30d | N | N | N | **Kritisch** — definitiv vergessen, belegt Resourcen |

```bash
# Worktree-Alter ermitteln (via letztem Commit-Datum im Worktree, ohne Hauptcheckout):
repo_top=$(git rev-parse --show-toplevel)
for wt in $(git worktree list --porcelain | awk '/^worktree / {print $2}'); do
  [ "$wt" = "$repo_top" ] && continue
  last_commit=$(git -C "$wt" log -1 --format='%ct' 2>/dev/null || echo 0)
  age_days=$(( ($(date +%s) - last_commit) / 86400 ))
  echo "$wt: ${age_days}d"
done
```

### 6.3 Top-3-Empfehlungen

Aus den Metriken werden die drei wirkungsvollsten Aktionen abgeleitet:

| Rang | Bedingung | Empfehlung |
|------|-----------|------------|
| 1 | `>5 stale Worktrees` ODER `>10 [gone]-Branches` | **Massen-Cleanup**: `repo-hygiene` §1+§2 vollständig ausführen. Vorher `python3 ~/scripts/agent-workspace.py lock reap --repo .`, dann `reap --repo . --dry-run`. Geschätzte Zeit: 2–5 min. |
| 2 | `≥1 PR mit CI=green, kein Draft, reviewDecision=APPROVED` | **PR mergen**: Auto-Merge prüfen (§3); Draft per `gh pr ready <n>` freigeben (kein `--delete-branch` — Archiv läuft nach dem Merge, T004612). |
| 3 | `≥1 Worktree >30d ohne Commit` | **Worktree entsorgen**: `python3 ~/scripts/agent-workspace.py finish --repo . --path <path>` nach Allowlist-Check (§1); ohne Nachweis an den Menschen (§2 „Guard-Grenze im Auto-Mode"). |
| 4 | `≥3 PRs offen vom selben Author` | **PR-Stau**: Author pingen oder PRs bündeln (wenn thematisch verwandt). |
| 5 | `≥5 offene GitHub-Issues ohne Zuordnung` | **Issue-Triage**: via Issue-Kommentar klären oder Worker-Sandbox-Dispatch (`operations-management`). |

Die Top 3 werden am Ende jedes `repo-hygiene`-Laufs ausgegeben:

```
🧹 HYGIENE-EMPFEHLUNGEN (Top 3):
  1. ⚠ 7 stale Worktrees, 12 [gone]-Branches — Massen-Cleanup empfohlen
  2. ✅ PR #3921 (CI grün, approved) — mergebereit seit 2d
  3. 🧹 2 Worktrees >30d ohne Commit — entsorgen (§1)

📊 HYGIENE-METRIKEN:
  Worktrees: 9 total, 2 aktiv (<1d), 7 stale (>7d)
  Branches:  14 [gone], 3 gemergt (per --merged)
  PRs:       4 offen (1 mergeable, 1 draft, 2 CI-failing)
  Issues:    N offen (per `gh issue list`)
```

### 6.4 Aging Alerts (automatische Warnungen)

Diese Warnungen erscheinen im Report, wenn Schwellen überschritten werden:

| Alert | Schwelle | Aktion |
|-------|----------|--------|
| 🕐 **Issue-Aging** | >5 Issues >30d ohne Update | Review-Empfehlung: noch relevant? Sonst schließen. |
| 🧹 **Worktree-Leak** | >3 Worktrees mit letztem Commit >7d | Cleanup §1 |
| 📋 **PR-Stagnation** | PR >5d offen ohne Review | Reviewer pingen oder PR schließen wenn abandoned |

---

## 7. Scheduling & Trigger Guidance

Wann und wie oft sollte `repo-hygiene` ausgeführt werden?

### 7.1 Empfohlene Trigger

| Trigger | Kadenz | Priorität |
|---------|--------|-----------|
| **Post-Execute Lauf** | Nach jedem Worker-Sandbox-Dispatch | hoch — direkte Folge: Worktrees und Branches entstehen |
| **Post-`dev-flow-execute` Abschluss** | Nach jedem Merge | mittel — ein toter Branch/Worktree mehr |
| **Daily Hygiene Sweep** | 1×/Tag (idealerweise morgens) | mittel — verhindert Akkumulation |
| **Pre-Batch-Dispatch** | Vor Dispatch von >3 Sandboxen | hoch — stellt sicher, dass genug saubere Worktree-Slots frei sind |
| **Weekly Deep Clean** | 1×/Woche (z.B. Montag) | niedrig — voller Durchlauf inkl. Aging-Report und verwaiste Remote-Branches |

### 7.2 Ausführungstiefe (Light vs. Full)

Nicht jeder Lauf muss alle 8 Abschnitte abdecken:

| Modus | Abschnitte | Dauer | Wann? |
|-------|-----------|-------|-------|
| **Quick** | §0 (Arbeitsbaum) | <30s | Nach jedem Worker-Dispatch |
| **Standard** | §0–§3 (Arbeitsbaum, Worktrees, Branches, PRs) | 2–5 min | Daily Sweep, Pre-Batch-Dispatch |
| **Full** | §0–§7 (alles + Aging-Report + Empfehlungen) | 5–10 min | Weekly Deep Clean |

### 7.3 Automatisierung (systemd User Timers & Kollisionsschutz)

Der Daily Sweep ist über **systemd user timers** automatisiert (`repo-hygiene.timer` feuert täglich um 08:00 CET).

> ⚠️ **Keine doppelten Crontab-Einträge:** Frühere Setups nutzten `crontab -e`. Alle periodischen Jobs sind auf `systemd --user` migriert. Ein paralleler Eintrag in `crontab -e` um 08:00 führt zu Lock-Konflikten auf `/tmp/repo-hygiene-tick.lock` und Race Conditions mit dem Timer.

Das Skript (`scripts/repo-hygiene-cron.sh`, seit T003486) wird von `repo-hygiene.service` aufgerufen:
1. `git fetch origin "$MAIN" --prune` ausführt
2. `bash scripts/agent-lock.sh reap` (stale Locks) (verboten, statt dessen `python3 ~/scripts/agent-workspace.py lock <claim|check|release|list|reap|mine> <scope> [<id>]`)
3. Die Hygiene-Metriken (Worktree/Branch/PR-Counts) als JSON nach stdout schreibt
4. Oberhalb von `STALE_THRESHOLD` stale Artifacts eine Warnung ausgibt

> **Es kennt zwei Modi — `standard` (default) und `deep`**, nicht die drei Tiefen aus §7.2.
> `deep` ergänzt `branch-reaper.sh --dry-run` und zählt dessen Kandidaten mit. Die Zuordnung (verboten, statt dessen `python3 ~/scripts/agent-workspace.py reap`)
> lautet also: §7.2 *Quick*/*Standard* → `standard`, §7.2 *Full* → `deep`.

#### Reservierte Host-Automatisierungsfenster (Kollisionsmatrix)

Neue Jobs oder Agenten-Sweeps dürfen NIEMALS mit diesen festen Host-Routinen kollidieren:

| Zeitfenster | Timer / Service | Zweck | Gesperrte Aktionen |
|-------------|-----------------|-------|--------------------|
| **`03:00–03:30`** | `nightly-update.timer` | APT dist-upgrade, Tool/CLI/Skill-Updates, devflow-Graph | Keine Paket-/Skill-Installationen, Lock: `/tmp/wsl-nightly-update.lock` |
| **`04:00` (So)** | `system-cache-hygiene.timer` | Journal vacuum, uv/npm cache prune, Worktree-Prune über alle Kern-Repos, stale `/tmp/*.lock` cleanup | Keine Worktree-Operationen während Cache-Prune |
| **`07:00` (Mo)** | `secrets-integrity-check.timer` | Prüfung von git-crypt und Secret-Attributen | Keine gleichzeitige Secret-Rotation |
| **`08:00–08:15`** | `repo-hygiene.timer` | Daily Sweep (`repo-hygiene-cron.sh standard`) | **Gesperrt für manuelle Sweeps** (Lock `/tmp/repo-hygiene-tick.lock`) |
| **`08:15–08:30`** | `repo-hygiene-audit.timer` | Read-only Multi-Repo-, MCP-Config-, DB-Marker- & Serving/GGUF-Audit (`repo-hygiene-audit.py`) | Schreibt `~/.cache/repo-hygiene-audit.json`; keine konkurrierenden Repo-/Model-Scans |
| **`08:30–08:45`** | `multi-repo-morning.timer` | Multi-Repo Health Brief (`morning-health-brief.py`) | Keine Git-Operationen im Haupt-Checkout (schreibt `~/.cache/morning-brief.md`) |
| **Stündlich `:00`** | `cbm-refresh.timer` | K3 codebase-memory Refresh & Embed Sync | Keine Reindexierung zur vollen Stunde (`cbm-single-flight.sh`) |
| **Alle 10 Min (`*:0/10`)** | `mcp-service-watchdog.timer` | MCP-Server & Model-Watchdog | Watchdog überwacht Ports und Prozesse |

**Kollisionsfreie Zeitplanung:**
- Plane eigene Chores oder wiederkehrende Tasks immer auf **Minute :20, :45 oder :15 (außerhalb der 08:00-Stunde)**.
- Niemals zur vollen Stunde (`:00`) oder im Morgenfenster **`08:00–08:45`**.
- Bevorzuge Tageszeiten außerhalb der Nacht- und Morgenfenster (z. B. `09:15` oder `14:00`).

### 7.4 Hygiene-Gesundheitsampel & Health-Goal-Kopplung

Einfache Status-Übersicht für den Operator:

```
🟢 GRÜN  — <3 stale Worktrees, <5 [gone]-Branches, kein PR >3d, G-WT01..06 == 0, G-HYG01..04 == 0
🟡 GELB  — 3–5 stale Worktrees ODER 5–10 [gone]-Branches ODER 1 PR >3d
🔴 ROT   — >5 stale Worktrees ODER >10 [gone]-Branches ODER kritische G-WT*/G-HYG*-Verletzung
```

Die Ampel wird am Anfang jedes Quick-Laufs berechnet und bei GELB/ROT im Report ausgegeben.

**Verbindliche Health-Goal-Integration (Intake & Post-Sweep-Verifikation):**
1. **Vor Beginn (Intake):** Offene Verletzungen der Familien `G-WT01..06` (`wt-hygiene-measure.sh`) und `G-HYG01..04` (`repo-hygiene-audit.json` via `repo_health_collect.py`) abrufen und als konkrete Arbeitsliste für §0–§3 nutzen.
2. **Nach Abschluss (Verifikation & Board-Sync):**
   ```bash
   bash ~/Bachelorprojekt/scripts/health-goals-check.sh --only=G-WT01,G-WT02,G-WT03,G-WT04,G-WT05,G-WT06
   python3 ~/scripts/repo_health_collect.py
   ```
   Beide Läufe ändern keinen Repo-Stand, aktualisieren aber sofort das Board-Artefakt `~/apps/agent-board/public/health.json` (Dotfiles-Root — `repo_health_collect.py` nutzt standardmäßig `--repo-root ~`, unabhängig davon, aus welchem Checkout es gestartet wird; die Datei ist git-ignored Runtime-Output) inkl. Kubernetes-ConfigMap `agent-board-health`, sodass die erledigte Hygiene unmittelbar in `/health` grün sichtbar ist.
