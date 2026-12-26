---
title: I gruppi semplici come mattoni
source: content/A3-groups/09-composition-series/05-jh-simple.md
source_hash: "1407abc2"
translator: agent
reviewed_by: ""
---

Per la @prop:jh-existence e il @thm:jh-jordan-holder, ogni gruppo finito ha un elenco ben definita di fattori di composizione, e ogni fattore è un gruppo semplice. I gruppi semplici svolgono il ruolo dei numeri primi, e un gruppo finito è costruito a partire da essi per strati. Vengono quindi subito due domande: quali gruppi finiti sono semplici, e come si possono assemblare gruppi semplici?

## I gruppi semplici incontrati finora

Un gruppo abeliano è semplice esattamente quando è ciclico di ordine primo (@sec:alt-simplicity). Quindi i fattori di composizione abeliani sono i gruppi $\mathbb{Z}/p$. Gli altri gruppi semplici incontrati in questo volume sono i seguenti.

1. I gruppi alternati $A_n$ per $n \geq 5$ (@thm:alt-an-simple). Il più piccolo è $A_5$, di ordine 60.
2. Il gruppo $\mathrm{GL}_3(\mathbb{F}_2)$ di ordine 168 della @sec:syl-matrix. È semplice, anche se qui non lo dimostriamo. È il gruppo di simmetrie del piano di Fano, ed è isomorfo al gruppo $\mathrm{PSL}_2(\mathbb{F}_7)$ delle matrici $2 \times 2$ di determinante 1 su $\mathbb{F}_7$, con $M$ e $-M$ identificate.

Un gruppo i cui fattori di composizione sono tutti di ordine primo è costruito a partire da pezzi abeliani. Il Capitolo 10 chiama risolubili i gruppi di questo tipo, e mostra che $S_4$ lo è mentre $S_5$ non lo è. Il fattore $A_5$ di $S_5$ è l'ostacolo, e A5 lo usa per mostrare che l'equazione generale di grado 5 non è risolubile per radicali.

## La classificazione

I gruppi semplici finiti sono noti. Ogni gruppo semplice finito è uno dei seguenti [@wilson2009]:

1. un gruppo ciclico $\mathbb{Z}/p$ di ordine primo;
2. un gruppo alternato $A_n$ con $n \geq 5$;
3. un gruppo di tipo Lie, in una delle 16 famiglie infinite di gruppi di matrici su campi finiti, come i gruppi $\mathrm{PSL}_n(\mathbb{F}_q)$;
4. uno dei 26 gruppi sporadici, che non rientrano in nessuna di queste famiglie.

La dimostrazione di questa classificazione riempie molte migliaia di pagine di riviste, per opera di molti autori, e noi non la usiamo in questo libro. Le sue prime due famiglie sono quelle di questo volume. Il gruppo $\mathrm{GL}_3(\mathbb{F}_2)$ qui sopra appartiene alla terza famiglia, come $\mathrm{PSL}_3(\mathbb{F}_2)$.

## Assemblare i pezzi

I fattori di composizione non determinano il gruppo (@fig:jh-factor-bars). Anche con due fattori, le possibilità sono diverse. I gruppi $\mathbb{Z}/4$ e $\mathbb{Z}/2 \times \mathbb{Z}/2$ hanno entrambi i fattori $\mathbb{Z}/2, \mathbb{Z}/2$. I gruppi $\mathbb{Z}/6$ e $S_3$ hanno entrambi i fattori $\mathbb{Z}/2, \mathbb{Z}/3$. E $S_5$ e $A_5 \times \mathbb{Z}/2$ hanno entrambi i fattori $\mathbb{Z}/2, A_5$.

Quindi lo studio dei gruppi finiti ha due parti: i gruppi semplici, e i modi per costruire un gruppo $G$ a partire da un sottogruppo normale $N$ e da un quoziente $G/N$. Il Capitolo 7 ha costruito gruppi di questo tipo come prodotti diretti e semidiretti. Il Capitolo 12 elenca tutti i gruppi di ordine al più 15, il che tratta entrambe le parti su scala ridotta.

::: check chk:jh-simple
1. Quali gruppi finiti hanno esattamente un fattore di composizione?
2. Trova i fattori di composizione di $S_5 \times \mathbb{Z}/6$.
3. Trova due gruppi non isomorfi che hanno entrambi i fattori di composizione $\mathbb{Z}/3, \mathbb{Z}/3$.
:::
