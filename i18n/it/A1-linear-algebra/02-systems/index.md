---
title: Sistemi di equazioni lineari
source: content/A1-linear-algebra/02-systems/index.md
source_hash: "ad8bf1da"
translator: agent
reviewed_by: ""
---

Circa duemila anni fa, un libro cinese di problemi, i *Nove capitoli sull'arte matematica*, poneva questa domanda. Tre fasci di un buon raccolto, due fasci di un raccolto mediocre e un fascio di un raccolto scarso danno 39 misure di grano. Due buoni, tre mediocri e uno scarso danno 34 misure. Uno buono, due mediocri e tre scarsi danno 26 misure. Quanto grano produce un fascio di ciascun raccolto? Il libro lo risolveva con bastoncini su una tavoletta da calcolo, con un metodo che usiamo e insegniamo ancora oggi [@hart2011, Capitolo 1]. Nella nostra notazione la domanda è un sistema di tre equazioni in tre incognite:

$$ \begin{aligned} 3x + 2y + z &= 39 \\ 2x + 3y + z &= 34 \\ x + 2y + 3z &= 26 \end{aligned} $$

Qui tirare a indovinare non porta lontano; la risposta non è un numero intero. Questo capitolo presenta il metodo, che funziona allo stesso modo con tre equazioni o con tremila. Presenta anche due disegni che mostrano ciò che il metodo trova. La @fig:systems-opening li disegna entrambi per un sistema che usiamo in tutto il capitolo. A sinistra, ogni equazione è un piano nello spazio, e la soluzione è l'unico punto comune ai tre piani. A destra, le colonne del sistema sono frecce, e la soluzione dice quante copie di ogni freccia bisogna sommare per arrivare al secondo membro.

::: figure fig:systems-opening {fig=a1-systems-opening width=1.0}
Le due immagini del sistema $x + y + z = 6$, $2x + y - z = 1$, $x - y + 2z = 5$. (a) Ogni equazione è un piano; i tre piani si incontrano nell'unico punto $(1, 2, 3)$, e ogni coppia si incontra in una retta grigia che passa per quel punto. (b) Gli stessi numeri $1, 2, 3$ sono i pesi delle colonne: $\mathbf{a}_1 + 2\mathbf{a}_2 + 3\mathbf{a}_3$ arriva al secondo membro $\mathbf{b}$.
:::

Il metodo è l'eliminazione. Lo userai in ogni capitolo che segue: per decidere se dei vettori sono indipendenti, per invertire una matrice, per trovare autovettori, per adattare una retta a dei dati. Quindi lo prendiamo con calma, dimostriamo che è corretto e contiamo quanto costa.

## Obiettivi

Dopo questo capitolo saprai:

- disegnare un piccolo sistema in due modi, come rette o piani che si incontrano e come una combinazione di colonne che arriva al secondo membro;
- risolvere un sistema per eliminazione e sostituzione all'indietro, e ridurre una qualsiasi matrice alla sua forma a scala ridotta a mano e con i listing in Go;
- decidere dalla forma a scala ridotta se un sistema non ha soluzioni, ne ha una oppure ne ha infinite, e scrivere tutte le soluzioni come una soluzione particolare più le soluzioni del sistema omogeneo;
- dimostrare che le operazioni per righe non cambiano le soluzioni, e che la forma a scala ridotta di una matrice è unica;
- impostare un sistema per le correnti in un circuito, i flussi in una rete stradale e gli atomi di una reazione chimica;
- contare le operazioni di eliminazione, e spiegare perché un computer sceglie i suoi pivot e perde cifre.

## Prerequisiti

Ti servono i [[vector>|vettori]], le [[linear-combination>|combinazioni lineari]], le [[line>|rette]] e i [[plane>|piani]] del Capitolo 1, e le [[linear-equation|equazioni lineari]] e gli [[solution-set|insiemi di soluzione]] dell'algebra scolastica (S11). La @sec:networks usa la legge di Ohm per una resistenza, che la sezione enuncia di nuovo.
