---
title: Come è costruito, collegato e verificato math3-lean
source: content/F4-formal-mathematics/11-math3-lean/index.md
source_hash: "0a062d9a"
translator: agent
reviewed_by: ""
---

I volumi di questa serie enunciano definizioni e teoremi in Markdown, e un progetto Lean separato li dimostra. Quel progetto è math3-lean. Il Capitolo 10 ha esaminato grandi progetti dall'esterno. Questo capitolo ne esamina uno dall'interno. Mostra la struttura dei file, il legame di ogni dichiarazione Lean con un'etichetta del libro, i programmi che verificano i legami e il pin a una versione di Lean e di Mathlib. La @fig:m3l-opening mostra l'idea.

::: figure fig:m3l-opening {fig=f4-m3l-opening width=1.0}
Tre legami tra il manuale e math3-lean. A sinistra, le etichette di A1 Algebra lineare così come compaiono nel Markdown. A destra, le dichiarazioni Lean che portano le stesse etichette. Il programma `bookexport` raccoglie i legami in `book.json`, e il file `EDITION` del manuale fissa il commit di math3-lean che il libro utilizza. Tutti i nomi provengono da quel commit.
:::

## Obiettivi

Dopo questo capitolo sai:

- trovare la dichiarazione Lean di un enunciato del libro, con il file, le righe e lo stato;
- leggere `lakefile.toml`, `volumes.json` e una voce di `book.json`;
- legare una dichiarazione a un'etichetta, e dire che cosa rifiutano `checkaxioms` e `checkimports`;
- spiegare un pin della toolchain, e correggere un file dopo che Mathlib rinomina un lemma;
- scrivere uno scheletro di esercizio e la sua soluzione nel formato di math3-lean.

## Prerequisiti

Ti servono i Capitoli da 1 a 5 di questo libro: `sorry` e `#print axioms` (la @def:ide-sorry), gli assiomi standard (la @def:tac-standard-axioms), i namespace e il grafo degli import di Mathlib (la @def:mlib-import-graph). Il Capitolo 10 aiuta, ma il capitolo non lo utilizza. Per eseguire gli esercizi in Lean, ti serve un checkout di math3-lean e circa 5 GB di disco per la cache di Mathlib.
