---
title: Riepilogo
source: content/F4-formal-mathematics/01-lean-and-the-editor/summary.md
source_hash: "0f3461e7"
translator: agent
reviewed_by: ""
---

- Un assistente di dimostrazione controlla ogni passaggio di una dimostrazione scritta in un linguaggio formale, fino agli assiomi, e mostra ciò che resta da dimostrare (la @def:ide-proof-assistant). Lean 4 è un assistente di dimostrazione e un linguaggio di programmazione. elan installa versioni di Lean, la toolchain contiene `lean` e `lake`, e Mathlib è la libreria di matematica.
- Installa VS Code e l'estensione «Lean 4», crea un progetto con `lake new ... math`, esegui `lake exe cache get` e apri la cartella del progetto. L'editor web in `live.lean-lang.org` non richiede installazione.
- Un file Lean viene letto dall'alto in basso. `import` viene prima. `def`, `theorem` ed `example` aggiungono al file; `#check`, `#eval` e `#print` pongono domande. I simboli si scrivono con una barra rovesciata, come `\N` per `ℕ`.
- L'infoview mostra l'obiettivo sotto il cursore: il contesto di variabili e ipotesi, il tornello `⊢` e la meta (la @def:ide-goal). Leggilo dopo ogni riga. Un punto `·` avvia la dimostrazione di uno tra più obiettivi.
- I quattro errori più comuni sono un tipo non corrispondente, un identificatore sconosciuto, una tattica fallita e obiettivi non risolti. Correggi prima il primo errore di un file e leggi l'obiettivo nel messaggio. Una tattica automatica che fallisce non significa che l'enunciato sia falso, né che sia vero.
- `sorry` viene accettato come qualsiasi dimostrazione, con un avviso nella dichiarazione che lo contiene (la @def:ide-sorry). `#print axioms` elenca `sorryAx` per ogni dichiarazione che dipende da un `sorry`, anche senza avviso (la @prop:ide-sorry-warning).
- Un progetto Lake indica le proprie versioni in `lean-toolchain` e `lakefile.toml`, e `lake-manifest.json` registra i commit esatti. `lake build` controlla l'intero progetto. I nomi in Mathlib cambiano tra le versioni, quindi mantieni la versione fissa e aggiornala solo quando lo decidi tu.
- Per aiuto, usa il riquadro del mouse, `#check`, `#help tactic` ed `exact?`, poi la documentazione e il codice sorgente, poi la chat su Zulip con un esempio minimo funzionante.
