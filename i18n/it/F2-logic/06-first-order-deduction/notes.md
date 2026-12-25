---
title: Note
source: content/F2-logic/06-first-order-deduction/notes.md
source_hash: "942ceb32"
translator: agent
reviewed_by: ""
---

## Storia

L'articolo di G. Gentzen del 1935 dà le regole della deduzione naturale per i quantificatori insieme alle regole per i connettivi del Capitolo 3 [@gentzen1935]. La parola *Eigenvariable* è sua: indica la variabile libera di un passo di ${\forall}\mathrm{I}$ o ${\exists}\mathrm{E}$, la variabile che appartiene a quel passo. Nel suo calcolo le variabili libere e quelle legate sono scritte con lettere diverse, e l'@exr:fnd-gentzen confronta ciò con le regole di questo capitolo.

## Dove porta questo capitolo

Il Capitolo 7 dimostra il viceversa del @thm:fnd-soundness: ogni conseguenza $\Gamma \models \varphi$ ha una derivazione. La dimostrazione costruisce una struttura a partire dai termini chiusi di una teoria coerente. Usa le regole per l'uguaglianza della @sec:fnd-equality per rendere ben definito il quoziente dei termini rispetto alle equazioni dimostrabili, e le regole per $\exists$ per aggiungere testimoni. Il Capitolo 8 trae le conseguenze sulle dimensioni dei modelli, e il Capitolo 9 usa teorie e relativi modelli per studiare gli insiemi definibili. I Capitoli 10 e 11 lavorano in un'unica teoria, l'aritmetica di Peano, dove le derivazioni diventano numeri di cui la teoria può parlare. F13, *Teoria della dimostrazione*, studia la forma delle derivazioni, come la proprietà delle sottoformule dell'@exr:fnd-gentzen.

## Altri libri

D. van Dalen, *Logic and Structure* [@vandalen2013], dà la deduzione naturale per la logica del primo ordine nella forma ad albero di questo capitolo, e tratta la logica intuizionistica e i suoi modelli di Kripke, che usa l'@exr:fnd-drinker-intuitionistic. H. Enderton, *A Mathematical Introduction to Logic* [@enderton2001], e H.-D. Ebbinghaus, J. Flum e W. Thomas, *Mathematical Logic* [@ebbinghaus2021], usano altri calcoli: un sistema di Hilbert nel primo, come nell'@exr:fnd-hilbert, e un calcolo dei sequenti nel secondo. I loro teoremi di correttezza e completezza sono gli stessi di questo volume, quindi ciascuno di questi calcoli deriva le stesse conseguenze.
