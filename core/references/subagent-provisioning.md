# Subagent-Provisioning — Smart-Routing-Ladder (T900948)

Wenn ein dev-flow-Skill Arbeit an einen frischen Subagenten delegiert, wähle
**nicht** pauschal ein Modell — der **Orchestrator routet jede Partial nach
ihrer Komplexitätsklasse** auf die passende Worker-Schiene.

Leitsatz: **Korrektheit vor Kosten.** Im Zweifel eine Stufe höher.

> **Kanonical-Referenz:** Diese Datei besitzt die Worker-Leiter und die
> Routing-Signale. Der Orchestrator-Prompt
> (`.opencode/prompts/orchestrator.md`) und die Plan-Phasen
> (`dev-flow-plan-phases.md`) verweisen hierher und wiederholen die Leiter
> nicht. Plan-Format-Regeln gehören dagegen nach
> [`plan-quality-gates.md`](./plan-quality-gates.md) und stehen hier nicht.

## 1. Worker-Leiter — live (reale Rails)

Das einheitliche Inferenz-Gateway ist der **Devmesh LLM Router auf `:18235`** (`http://127.0.0.1:18235/v1`), der Requests intelligent auf die zuständigen GPU-Backends und VRAM-Slots verteilt.

| Stufe | Worker | Modell / Rail | Kapazität | Wofür |
|---|---|---|---|---|
| Begrenzt | `worker` / `fast` | Qwen3.5-2B-Worker auf `:8099` (via `:18235`, `chat_secondary`) | XS/S-Dispatches | **Kleine begrenzte Partials**: Single-File-Edits, Config, Boilerplate mit exakten Ankern |
| Standard | `local-nvfp4` (`default` / `chat`) | `Qwen4-35B-A3B-NVFP4` auf FreeToken `:1921` (RTX 5070 Ti, DFlash 2, NVFP4 KV, 131072 ctx, `reasoning low`) bzw. `local` (`:1919`, llama.cpp) | 1 Slot (seriell/gequeued) | **Default für Implementierungs-Partials**: klar spezifizierte Multi-File-Änderungen, Testausführung/Reporting, Boilerplate, Doc-Sync |
| Standard (Cloud) | `plan-worker-muse` | Muse Spark 1.3 (`opencode-go/muse-spark-1.3-contributor`) | `--cloud-slots N` (Default 1) | **Überlauf und Rückfall**: Partials, die der Direkt-Worker nicht schafft; läuft über opencode im Go-Abo |
| Schwer | `qwen4-nvfp4` / `local` (`reasoning`) | `Qwen4-35B-A3B-NVFP4` direkt auf FreeToken `:1921` (`reasoning high`/`xhigh`, DFlash 2, 131072 ctx) bzw. `local` (`:1919`) | L-Dispatches bis ~90k | **Review / Oracle / Design + übergroße Arbeit**: Debugging mit Urteil, adversariale Review, Reasoning-lastige Meta-Arbeit |
| Eskalation | `exe-muse` | Muse Spark 1.3 Contributor via OpenCode Go, 1M ctx | Cloud-Rail | Nur per Eskalationskette im Orchestrator-Prompt (lokal 2× gescheitert oder Bedarf über lokalem Fenster) |

Die früheren dedizierten Standalone-Pools `:8123` (vLLM), `:8080` (Windows-4B) und `:18199` (CPU-Pool) sind abgeschaltet. Das Routing läuft konsolidiert über den Devmesh-Router auf `:18235` (live Backend-Mapping SSOT: `~/scripts/devmesh-llm-router.mjs`).

## 2. Geplant — provisorisch, NICHT live

Feintunte **Qwen3.5-Instruct-Worker** (Modellklassen, keine Agent-IDs — der
Orchestrator mappt sie auf reale Agenten, sobald sie live sind):

- **0.8B-Klasse** — nur triviale mechanische Partials (Rename, Lockfile-Bump,
  reine Doc-Syncs ohne Urteilsvermögen).

Bis zur Inbetriebnahme von 0.8B bleibt `worker`/`fast` die Untergrenze für begrenzte Partials und
`default`/`chat` der Standard (Rückfall Cloud: `plan-worker-muse`).

## 3. Routing-Signale — nach Komplexitätsklasse, nie pro Partial annotiert

Der Plan deklariert **keine** Worker-Stufe pro Partial (keine
per-partial Tier-/Kontext-Spalten — entfernt in T900948). Der Orchestrator
klassifiziert jedes Partial zur Dispatch-Zeit anhand dieser Signale:

- **Datei-Menge und -Streuung**: 1 Datei, exakte Anker → leicht; mehrere
  Dateien über Subsystemgrenzen → schwer.
- **S1-Budget-Lage**: Budget ≈ 0 (Split-/Shrink-Pflicht) erhöht die Klasse —
  zeilenneutrales Arbeiten unter Ratchet-Druck braucht Urteil.
- **Rolle**: `impl` Standard vs. `tests` (mechanischer, eher leicht) vs.
  Review/Oracle/Design (immer schwer).
- **Abhängigkeitstiefe**: `depends_on`-Ketten und disjunkte Subsysteme mit
  geteiltem Interface-Contract → schwer (Kontext- und Koordinationslast).

Faustregel: mechanisch + voll spezifiziert + ein Subsystem → Standard-Schiene
(`default`/`chat`, Cloud-Überlauf `plan-worker-muse`); Multi-File mit Debugging/Urteil, Review, oder
S1-Budget ≈ 0 → `local`; über lokalem Fenster oder zweimal lokal gescheitert →
`exe-muse`. Im Zweifel **eine Stufe höher**.

## 4. Dispatch-Format (Kompaktheit + Budget-Selbstmeldung)

Der Subagent hat per Konstruktion **keinen** Kontext — gib alles explizit, aber
**verdichtet**:

- **Absoluter Worktree-Pfad:** PFLICHT — beginne JEDEN Subagenten-Prompt mit
  `cd <WORKTREE_PATH>`. Sonst schreibt der Subagent in sein Fallback-CWD
  (oft der Haupt-Checkout statt des Worktrees).
- Branch-Name, Artefakt-Pfade (Spec/Plan; Ticket nur wenn `repo.tickets != none`),
  `budget_tokens` (S ~32k / M ~80k / L ~100k — der Orchestrator sizt jedes Paket selbst).
- Bei mehreren Vorstufen-Ergebnissen: **zusammenfassen, nie Roh-JSON dumpen**.
- **Umgebungs-Grounding:** PFLICHT — jedes Paket beginnt mit einem
  Selbst-Check (`pwd`, Tool-Verfügbarkeit wie `gh auth status`).
  Kann der Worker ein Kommando nicht ausführen, bricht er mit der
  Fehlermeldung ab — Repos, PR-Nummern oder Outputs werden **nie erfunden**
  (Beleg 2026-11-09: fabulierte PRs nach falscher Umgebungsannahme).
  Grenze (Test 2026-11-09): Step-0 wird nicht zuverlässig befolgt,
  Konfabulieren bleibt möglich — **Primary-Verifikation** (jeder Claim
  gegen `gh`/`git` gegengeprüft) bleibt PFLICHT und wird durch nichts ersetzt.
  Tragend sind exakte Kommandos + Roh-Output-Zitate, nicht die Präambel
  (Beleg: 2/2 Pakete mit Zitierpflicht fehlerfrei, Grounding in 0/3 zitiert).
- **Leer-/Brei-Resultat:** Liefert ein Worker Echo, Abbruchfetzen oder gar
  keine Ausführung (Startversagen, keine Disziplinlosigkeit), **einmal**
  identisch neu dispatchen — erst bei Wiederholung eskalieren
  (Beleg 2026-11-09: 1/3 Pakete Startversagen, Rest desselben Formats perfekt).
- **Degradierte Infra:** Misstrauensregel — bei <1 tok/s Engine-Throughput
  (oder sonstiger GPU-Verhungerung) Worker-Output grundsätzlich verwerfen
  oder parken statt stapeln; Qualität bricht unter Starvation weiter ein
  (Beleg 2026-11-09: 0,7 tok/s, 2/3 Items eines Test-Pakets fabuliert).
- **Lösch-Vokabular:** PFLICHT — read-only-Pakete enthalten keine
  Lösch-/Entfernungs-Ansprache (`delete`, `remove`, `-D`, „aufräumen").
  Der Worker liefert nur die Inventur; ausführbare Befehle schreibt der
  Orchestrator primary-seitig (Beleg 2026-11-09: Refusal trotz
  Nur-Sichten-Auftrag, Neufassung ohne Lösch-Vokabular lief).

**Kontext-Budget-Selbstmeldung (PFLICHT-Direktive in jedem Prompt)** [T001571]:
> Überwache dein eigenes Kontext-Budget. Bei Anzeichen von Kontext-Überlauf
> (>100 Tool-Calls, viele große File-Reads/CI-Logs, fehlende frühe Details) —
> NICHT weiterarbeiten, sondern sofort stoppen und als finale Nachricht einen
> strukturierten **Handoff-Report** liefern: (1) erledigte Schritte,
> (2) exakter Git-/Datei-Zustand, (3) offene Schritte in Reihenfolge,
> (4) bekannte Fallen. Ein sauberer Handoff ist Erfolg, kein Versagen.

**Orchestrator-Pflichten beim Ersatz:** alten Agenten stoppen, fachfremde
uncommittete Änderungen verwerfen (`git checkout -- <files>`), frischen Agenten
mit kompaktem Lagebild spawnen statt Volltranskript.
