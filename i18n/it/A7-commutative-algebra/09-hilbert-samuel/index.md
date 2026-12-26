---
title: Funzioni di Hilbert-Samuel e teorema della dimensione
source: content/A7-commutative-algebra/09-hilbert-samuel/index.md
source_hash: "e8db9018"
translator: agent
reviewed_by: ""
---

Il cono $xz = y^2$ è una superficie, e la sua dimensione $2$ è stata definita tramite catene di ideali primi. C'è un altro modo per vedere il numero $2$: contare. Tra i polinomi in $x, y, z$ di grado $n$, quanti restano linearmente indipendenti sul cono? La risposta è $2n + 1$, un polinomio di grado $1$ in $n$ (@fig:hsam-opening). Per tutto lo spazio il conteggio è $\binom{n + 2}{2}$, di grado $2$. La dimensione supera di uno il grado della crescita.

::: figure fig:hsam-opening {fig=a7-hsam-opening width=0.9}
A sinistra, i punti reali del cono $xz = y^2$. A destra, il numero $2n + 1$ di forme indipendenti di grado $n$ su di esso, per $n \le 6$. I punti stanno su una retta, quindi la crescita ha grado $1$, uno in meno della dimensione della superficie.
:::

Questo capitolo trasforma il conteggio in una teoria. Il teorema di Hilbert afferma che un conteggio di questo tipo è un polinomio per tutti i gradi sufficientemente grandi. Per un anello locale noetheriano $(A, \mathfrak{m}, k)$ il conteggio è la lunghezza di $A/\mathfrak{m}^n$, ed è anch'esso un polinomio. Il suo grado $d(A)$ è uguale alla lunghezza della catena più lunga di primi, ed è uguale al numero minimo di elementi che definiscono il punto chiuso. Questo è il teorema della dimensione. Il coefficiente direttore dà un numero più fine, la molteplicità, che è $1$ in un punto liscio e $2$ in un nodo, una cuspide o il vertice del cono.

## Obiettivi

Dopo questo capitolo saprai:

- stabilire se un ideale è omogeneo e calcolare l'anello graduato associato all'anello locale di un'ipersuperficie;
- calcolare funzioni di Hilbert, polinomi di Hilbert e serie di Hilbert di quozienti di anelli di polinomi, a mano e con un programma;
- enunciare e dimostrare il teorema di Hilbert e la sua forma locale, il teorema di Samuel;
- dimostrare che la dimensione definita con le catene, il grado $d(A)$ e il numero minimo $\delta(A)$ di generatori coincidono;
- usare il teorema per i quozienti rispetto a un elemento e per i completamenti, e stabilire se certi elementi formano un sistema di parametri;
- calcolare la molteplicità di un anello locale e leggerla per le curve piane come ordine dell'equazione.

## Prerequisiti

Da A4 servono i moduli noetheriani e il teorema della base di Hilbert, con gli [[monomial-ideal|ideali monomiali]] e i monomi standard (Capitolo 11). Da A6 servono la [[module-length|lunghezza]] di un modulo e la sua additività (Capitolo 9), il lemma di Nakayama (Capitolo 12) e la serie di Hilbert di un anello di polinomi (Capitolo 8). Da questo volume servono la [[krull-dimension|dimensione di Krull]] (Capitolo 1), la [[ring-localization|localizzazione]] (Capitolo 2), gli [[artinian-ring|anelli artiniani]] (Capitolo 3) e i [[associated-prime|primi associati]] (Capitolo 4). Il Capitolo 7 dà il viceversa del teorema dell'altezza, e il Capitolo 8 dà il lemma di Artin-Rees e il completamento.
