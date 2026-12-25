---
title: Lean 4, l'editor e l'infoview
source: content/F4-formal-mathematics/01-lean-and-the-editor/index.md
source_hash: "285dc3b6"
translator: agent
reviewed_by: ""
---

In F1 hai scritto brevi dimostrazioni in Lean, la maggior parte in una pagina web. Questo libro richiede di più: dimostrazioni di cento righe, file che si importano a vicenda e una libreria di un quarto di milione di teoremi. Per quel lavoro ti serve Lean sul tuo computer, un editor che gli parli e la capacità di leggere ciò che Lean ti risponde. La @fig:ide-opening mostra il luogo dove avviene tutto questo libro: la sorgente di una dimostrazione a sinistra e, a destra, lo stato della dimostrazione al cursore.

::: figure fig:ide-opening {fig=f4-ide-opening width=1.0}
L'editor e l'infoview. Il pannello sinistro contiene un file Lean con una dimostrazione che la somma di due numeri pari è pari. Il cursore è in fondo alla riga 7. Il pannello destro, l'infoview, mostra che cosa resta da dimostrare in quel punto: le variabili, le due ipotesi e la meta dopo il tornello, il simbolo `⊢`.
:::

Questo capitolo riguarda gli strumenti, non matematica nuova. Installa Lean 4 e Mathlib e apre un primo file. Poi legge l'infoview riga per riga e legge i quattro messaggi di errore che incontrerai più spesso. Infine crea un progetto tuo e mostra dove guardare quando sei bloccato. Le dimostrazioni del capitolo sono facili di proposito, così puoi dedicare tutta l'attenzione a ciò che gli strumenti mostrano.

Leggi il capitolo con Lean aperto accanto. Scrivi ogni listato, spostaci dentro il cursore e confronta l'infoview con il testo. Ogni listato del libro è stato verificato su una versione fissa di Lean e Mathlib. La @sec:ide-project indica quale versione, e perché la versione conta.

## Obiettivi

Dopo questo capitolo sai:

- Dire che cos'è un assistente di dimostrazione e che cosa fanno Lean, Lake, elan e Mathlib;
- Installare Lean 4 e Mathlib e aprire un file in VS Code o nell'editor web;
- Scrivere un file Lean con `import`, `#check`, `#eval`, `#print`, `example`, `theorem`, commenti e docstring, e scrivere i suoi simboli con abbreviazioni;
- Leggere un obiettivo nell'infoview: le variabili, le ipotesi, il tornello e la meta, prima e dopo ogni tattica;
- Leggere un errore di tipo non corrispondente, un identificatore sconosciuto, una tattica fallita e un obiettivo non risolto, e correggerli;
- Usare `sorry` per lasciare una parte di una dimostrazione a un momento successivo, e trovare ogni `sorry` con `#print axioms`;
- Creare un progetto Lake che dipende da una versione fissa di Mathlib;
- Trovare un lemma nella documentazione, leggerne la sorgente e fare una domanda con un esempio minimo funzionante.

## Prerequisiti

Ti serve F1, Capitolo 12, e soprattutto la @sec:paper-to-lean: le tattiche `intro`, `exact`, `rw`, `rcases`, `use`, `constructor` e `ring`, e il significato di una [[tactic|tattica]] (la @def:tactic). Gli esempi usano numeri pari, somme e induzione da F1, Capitoli 3 e 7. Questo capitolo non usa A1.

Ti serve un computer su cui puoi installare programmi, e circa 7 GB di spazio su disco libero per Mathlib. Se non puoi installare programmi, l'editor web della @sec:ide-install esegue tutti i listati di questo capitolo tranne quelli della @sec:ide-project.
