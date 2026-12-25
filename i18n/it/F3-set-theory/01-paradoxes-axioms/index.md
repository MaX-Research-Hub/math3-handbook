---
title: I paradossi e gli assiomi di ZFC
source: content/F3-set-theory/01-paradoxes-axioms/index.md
source_hash: "b039bbaf"
translator: agent
reviewed_by: ""
---

In F1 hai formato insiemi liberamente. Hai scritto $\{x \in \mathbb{R} : x^2 < 2\}$, hai preso l'insieme delle parti di un insieme e l'insieme di tutte le funzioni da un insieme a un altro, e ciascuno di questi era un insieme. F1 ha anche mostrato, nel @thm:russell, che questa libertà ha un limite: la raccolta di tutti gli insiemi che non sono elementi di sé stessi non può essere un insieme. Quali raccolte, allora, sono insiemi? Questo capitolo risponde con un breve elenco di assiomi, gli assiomi della teoria degli insiemi di Zermelo-Fraenkel con la scelta. Ogni assioma afferma che esiste un insieme di un certo tipo, e ciascuno è sicuro, mentre la regola «ogni proprietà definisce un insieme» non lo è. La @fig:zfc-opening mostra gli assiomi come una cassetta degli attrezzi: dall'insieme vuoto e dall'insieme $\omega$ dei numeri naturali, ogni strumento crea nuovi insiemi a partire da quelli esistenti.

::: figure fig:zfc-opening {fig=f3-zfc-opening width=0.95}
Gli assiomi di ZFC come cassetta degli attrezzi. Ogni casella è un assioma, e la freccia sotto mostra che cosa crea a partire dagli insiemi che gli si danno. La separazione ritaglia una parte di un insieme; la coppia e l'unione mettono insieme degli insiemi; l'insieme delle parti raccoglie i sottoinsiemi; il rimpiazzamento prende l'immagine di un insieme; l'infinito dà il primo insieme infinito $\omega$. Estensionalità, fondazione e scelta non creano nuovi insiemi a partire da quelli esistenti, ma fissano le proprietà che gli insiemi hanno.
:::

Gli assiomi sono le regole per tutti i capitoli successivi. Ogni insieme in questo libro, dai numeri naturali del Capitolo 2 agli ordinali e ai cardinali dei Capitoli 3-8, è costruito con questi strumenti, e ogni dimostrazione usa solo questi e la logica. Il capitolo espone gli assiomi uno alla volta, con gli insiemi che ciascuno crea e i fatti che ne derivano. Si conclude con un piccolo mondo di insiemi, gli insiemi ereditariamente finiti, in cui ogni assioma tranne l'infinito vale, e in cui un computer può lavorare con gli insiemi come con i numeri naturali.

## Obiettivi

Dopo questo capitolo saprai:

- spiegare i paradossi di Russell e Cantor, e dire come gli assiomi li evitano;
- scrivere una proprietà di insiemi come formula nel linguaggio di $\in$ ed $=$, e distinguere insiemi da classi proprie;
- enunciare ogni assioma di ZFC, e dire quali insiemi dà;
- dimostrare che l'insieme vuoto è unico, che non esiste l'insieme di tutti gli insiemi, e che nessun insieme è elemento di sé stesso;
- derivare la separazione e la coppia dal rimpiazzamento;
- codificare gli insiemi ereditariamente finiti con i numeri naturali, e calcolare unioni, coppie e insiemi delle parti sui codici;
- leggere gli assiomi come enunciati sul tipo `ZFSet` di Mathlib.

## Prerequisiti

Ti serve il Capitolo 4 di F1: insiemi, sottoinsiemi, le operazioni sugli insiemi e gli insiemi delle parti, e il paradosso di Russell (@thm:russell). Ti serve il teorema di Cantor (@thm:cantor-power-set) dal Capitolo 10 di F1, e l'induzione e l'induzione forte (@thm:strong-induction) dal Capitolo 7. La Sezione 1.2 usa i quantificatori di F1, Capitolo 2. La Sezione 1.8 usa il Lean di F1, Capitolo 12. Le domande della @sec:f3-are-you-ready verificano queste conoscenze.
