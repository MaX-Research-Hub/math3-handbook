---
title: Il teorema di completezza di Gödel con il metodo di Henkin
source: content/F2-logic/07-first-order-completeness/index.md
source_hash: "d0572909"
translator: agent
reviewed_by: ""
---

Il Capitolo 6 ha dimostrato la correttezza: ogni formula che una teoria deriva è vera in ogni modello della teoria. Questo capitolo dimostra il viceversa. Se un enunciato è vero in ogni modello di una teoria, allora la teoria lo deriva. Nella forma in cui viene usata la dimostrazione, ogni teoria coerente ha un modello. Quindi le regole del Capitolo 6 bastano: nessun'altra regola può derivare una conseguenza che queste non derivino già.

Per dimostrare che una teoria ha un modello, dobbiamo costruirne uno, e l'unico materiale a disposizione è la teoria stessa. La dimostrazione costruisce l'universo a partire dai termini chiusi del linguaggio, cioè i termini senza variabili, e identifica due termini quando la teoria dimostra che sono uguali. La @fig:henk-opening mostra questo per una teoria piccola.

::: figure fig:henk-opening {fig=f2-henk-opening width=0.95}
Il modello dei termini della teoria $\{f(f(f(c))) = c\}$ nel linguaggio con una costante $c$ e un simbolo di funzione unario $f$. I termini chiusi $c$, $f(c)$, $f(f(c))$ e così via stanno in scatole. La teoria dimostra $f^{n + 3}(c) = f^{n}(c)$ per ogni $n$, e i termini che si dimostrano uguali stanno nella stessa scatola. Ci sono tre scatole, e $f$ manda ogni scatola nella successiva. Le tre scatole, con questa applicazione, formano un modello della teoria.
:::

Si presentano due problemi. Primo, una teoria che dimostra $\exists x \, \varphi$ potrebbe non avere alcun termine chiuso $t$ con $\varphi[t/x]$ tra i suoi teoremi, e allora il modello dei termini non ha alcun elemento che renda vera $\varphi$. Aggiungiamo nuove costanti, i testimoni di Henkin, al linguaggio, una per ogni enunciato di questo tipo. Secondo, una teoria potrebbe non dimostrare né $\sigma$ né $\neg \sigma$, e allora i termini non ci dicono se $\sigma$ debba essere vero. Estendiamo la teoria a una teoria massimale, come faceva il lemma di Lindenbaum nel Capitolo 4. Dopo questi due passi il modello dei termini è un modello della teoria, e il lemma di verità dice che esso rende veri esattamente gli enunciati della teoria.

Questo metodo è dovuto a L. Henkin, nel 1949 [@henkin1949]. K. Gödel dimostrò per primo il teorema, nel 1930, per un'altra via [@godel1930]. Il piano segue il Capitolo 4 passo per passo, con i testimoni e i termini come elementi nuovi, e la @fig:henk-plan mostra i quattro passi. La @sec:henk-statement enuncia il teorema e il piano. Nelle sezioni dalla @sec:henk-witnesses alla @sec:henk-term-model costruiamo il modello, e la @sec:henk-completeness mette insieme la dimostrazione. La @sec:henk-uncountable elimina la condizione che il linguaggio sia numerabile, e la @sec:henk-consequences dice che cosa il teorema dà e che cosa non dà.

## Obiettivi

Dopo questo capitolo saprai:

- enunciare il teorema di completezza di Gödel e il teorema di esistenza del modello, e spiegare perché i due sono equivalenti;
- aggiungere testimoni di Henkin a una teoria e dimostrare che ciò mantiene la teoria coerente;
- estendere una teoria coerente a una teoria di Henkin coerente massimale;
- costruire il modello dei termini di una teoria, dimostrare che è ben definito e calcolarlo per un insieme finito di equazioni tra termini chiusi;
- dimostrare il lemma di verità e il teorema di completezza, e dedurne il modello numerabile e la forma forte della completezza;
- spiegare perché gli enunciati validi possono essere elencati da un programma, e perché ciò non rende decidibile la validità.

## Prerequisiti

Ti serve il Capitolo 4 per il piano della dimostrazione: insiemi coerenti massimali, lemma di Lindenbaum e lemma di verità (@def:psc-maximal-consistent, @prop:psc-maximal-properties, @thm:psc-lindenbaum, @lem:psc-truth-lemma). Dal Capitolo 5 ti servono termini, enunciati, strutture, soddisfazione e lemma di sostituzione (@def:fol-term, @def:fol-sentence, @def:fol-structure, @def:fol-satisfaction, @def:fol-model, @thm:fol-substitution). Dal Capitolo 6 ti servono le regole per i quantificatori e per l'uguaglianza, la correttezza e le teorie (@def:fnd-derivable, @def:fnd-eigenvariable, @prop:fnd-equality-derived, @prop:fnd-quantifier-negation, @thm:fnd-soundness, @def:fnd-consistent-theory, @prop:fnd-closure). Da F1 ti servono gli [[quotient-set|insiemi quoziente]] (@def:quotient-set) e il fatto che le liste finite di numeri naturali formano un insieme numerabile (@prop:card-finite-sequences).
