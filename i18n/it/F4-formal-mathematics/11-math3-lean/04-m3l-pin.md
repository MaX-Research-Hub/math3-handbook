---
title: Il pin
source: content/F4-formal-mathematics/11-math3-lean/04-m3l-pin.md
source_hash: "2d09cc68"
translator: agent
reviewed_by: ""
---

Lean e Mathlib cambiano ogni mese. Una dimostrazione che compila oggi potrebbe non compilare con la versione successiva, e un enunciato stampato su un libro non deve cambiare sotto gli occhi del lettore. Perciò math3-lean, e con esso il libro, fissa le versioni che usa.

## Tre file fissano le versioni

Il file `lean-toolchain` di math3-lean contiene una sola riga, `leanprover/lean4:v4.36.0`. Lo strumento `elan` la legge ed esegue quella versione di Lean nella cartella, e la scarica prima se serve [@elan2026]. Il blocco `[[require]]` di `lakefile.toml` richiede Mathlib al tag `v4.36.0`. Il file `lake-manifest.json`, che Lake scrive, contiene il commit esatto di Mathlib e di ogni pacchetto di cui Mathlib ha bisogno. Queste sono quattro righe della voce di Mathlib:

```text
   "rev": "fc4f59e577feb1a4956671bc04ac18aaaf8cd842",
   "name": "mathlib",
   "manifestFile": "lake-manifest.json",
   "inputRev": "v4.36.0",
```

Il manuale non compila Lean. Il suo file `EDITION` indica un commit di math3-lean con le sue versioni, e la cartella `lean/` del manuale contiene il `book.json` di quel commit.

```yaml
lean_repo: tamnd/math3-lean
lean_commit: 58fce46914a4e237680aecf00e44d60c7614a55e
lean_tag: v0.2.8
mathlib_tag: v4.36.0
lean_toolchain: leanprover/lean4:v4.36.0
```

::: definition def:m3l-toolchain-pin (Pin della toolchain) {lean="none: a set of version numbers in files, not a Lean object"}
Un **pin della toolchain** di un progetto Lean è la scelta di una versione di Lean e di un commit per ciascun pacchetto che il progetto usa, scritta nei file del progetto. Grazie a essa, ogni checkout di un dato commit del progetto compila con le stesse versioni. Il pin di un'edizione di questo libro è il commit di math3-lean indicato in `EDITION`, insieme al pin di math3-lean in quel commit.
:::

Lo strumento `mhb check` del manuale confronta `EDITION` con i campi `commit`, `toolchain` e `mathlib` di `lean/book.json`, e fallisce quando non coincidono.

## L'aggiornamento mensile

Lean ha avuto una versione circa ogni mese: v4.35.0 il 12 ottobre 2026, v4.36.0 il 16 novembre 2026 e v4.37.0 il 14 dicembre 2026 [@leanreleases2026]. Mathlib crea un tag con lo stesso nome per ogni versione. La regola del progetto è che il pin non sia mai più di due versioni in ritardo. Mentre scriviamo, è in ritardo di una versione.

Un aggiornamento è una pull request a sé in math3-lean. Modifica `lean-toolchain` e il tag in `lakefile.toml`, esegue `lake update` per scrivere il nuovo manifest, esegue `lake exe cache get` per scaricare il Mathlib compilato, e poi esegue `scripts/ci.sh`. Quando tutti i controlli sono superati, segue un nuovo tag di math3-lean. Una seconda pull request nel manuale sposta `EDITION`, copia il nuovo `book.json` e supera `mhb check`.

## Che cosa rompe un aggiornamento

La maggior parte delle rotture deriva da lemmi rinominati. Quando Mathlib rinomina un lemma, mantiene per un po' il vecchio nome come alias deprecato, un secondo nome che punta al nuovo e porta la data del cambio [@mathlibstyle2026]. Per esempio, Mathlib ha rinominato `Nat.infinite_setOf_prime` in `Nat.infinite_setOfPred_prime` il 9 luglio 2026:

```text
@[deprecated (since := "2026-07-09")] alias infinite_setOf_prime := infinite_setOfPred_prime
```

Una dimostrazione che usa il vecchio nome compila ancora, con un avviso.

```text
warning: `Nat.infinite_setOf_prime` has been deprecated: Use `Nat.infinite_setOfPred_prime` instead
```

Con `--wfail` l'avviso fa fallire la compilazione, così la deprecazione appare nel primo aggiornamento dopo il cambio di nome. La soluzione è usare il nuovo nome.

```lean
example : {p | Nat.Prime p}.Infinite :=
  Nat.infinite_setOfPred_prime
```

La guida allo stile di Mathlib consente di cancellare l'alias dopo sei mesi. Un progetto che ha ignorato l'avviso si trova allora un errore: il vecchio nome è una costante sconosciuta, e l'errore non indica più il nuovo. La @fig:m3l-pin-bump mostra le tre fasi. Questo è un motivo per la regola delle due versioni.

::: figure fig:m3l-pin-bump {fig=f4-m3l-pin-bump width=1.0}
Un lemma rinominato attraverso le versioni di Mathlib. Prima del cambio di nome, il vecchio nome è il lemma. Dopo, il vecchio nome è un alias deprecato: la dimostrazione compila con un avviso, e `--wfail` blocca la compilazione. Quando l'alias viene cancellato, la dimostrazione fallisce. La soluzione, in verde acqua, funziona in ogni fase dopo il cambio.
:::

Altre rotture sono più rare: una tattica come `simp` usa un insieme di lemmi cambiato, un'istanza si sposta, oppure una dimostrazione diventa più lenta.

::: check chk:m3l-pin
1. Quale file dice a `elan` quale Lean eseguire, e quale file contiene il commit di Mathlib?
2. Una dimostrazione usa un lemma che Mathlib ha deprecato il 1º marzo. Da quale data Mathlib può cancellare il vecchio nome?
3. Perché un progetto compila con `--wfail`, anche se un nome deprecato funziona ancora?
:::
