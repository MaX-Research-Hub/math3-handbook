---
title: Divisori e teorema di Riemann-Roch sulle curve
source: content/G7-algebraic-varieties/08-divisors-riemann-roch/index.md
source_hash: "9a480b23"
translator: agent
reviewed_by: ""
---

Quante funzioni vivono su una curva? Sulla retta proiettiva puoi scegliere gli zeri e i poli come vuoi. L'unica condizione è che ci siano tanti zeri quanti poli, quando ognuno è contato con il suo ordine (@fig:cdiv-opening). Su una cubica liscia la stessa condizione è necessaria, ma non è sufficiente. Nessuna funzione su una cubica così ha un polo semplice e nessun altro polo. Quindi quali zeri e poli può avere una funzione su una data curva?

::: figure fig:cdiv-opening {fig=g7-cdiv-opening width=0.95}
La funzione $f = t^2(t - 2)/(t - 1)$ sulla retta proiettiva. Ha uno zero doppio in $0$, uno zero semplice in $2$, un polo semplice in $1$ e un polo doppio in $\infty$. Gli ordini $2$, $1$, $-1$ e $-2$ hanno somma $0$.
:::

In questo capitolo rispondiamo alla domanda per tutte le curve proiettive lisce su un campo algebricamente chiuso, in ogni caratteristica. Scriviamo la richiesta su zeri e poli come un divisore $D$, una somma finita di punti con coefficienti interi. Le funzioni i cui poli non sono peggiori di $D$ formano uno spazio vettoriale $L(D)$ di dimensione finita $l(D)$. Il teorema di Riemann-Roch calcola questa dimensione:
$$ l(D) - l(K - D) = \deg D + 1 - g . $$
Il numero $g$ è il genere della curva e $K$ è un divisore che appartiene alla curva, a meno del divisore di una funzione. La retta ha genere $0$ e una cubica liscia ha genere $1$.

La dimostrazione usa il campo delle funzioni della curva e l'algebra lineare. Non servono integrali né superfici con manici. Poi usiamo il teorema per immergere le curve negli spazi proiettivi, per descrivere tutte le curve di genere $0$ e $1$ e per trovare il genere di una curva piana e di un rivestimento. L'ultima sezione confronta questa dimostrazione con quella che usa l'analisi su $\mathbb{C}$.

## Obiettivi

Dopo questo capitolo potrai:

- trovare l'ordine di una funzione in un punto di una curva liscia, e il suo divisore;
- trovare il grado di un morfismo di curve e contare i punti delle sue fibre con molteplicità;
- calcolare la dimensione di $L(D)$ sulla retta, su una cubica e sulle curve $y^2 = h(x)$, a mano e con un programma;
- dimostrare il teorema di Riemann-Roch con le ripartizioni, e dire che cosa conta ognuno dei suoi quattro termini;
- usare il teorema per immergere una curva e per trovare un'equazione di una curva di genere piccolo;
- trovare il genere di una curva dai differenziali, dal suo grado nel piano o da un rivestimento.

## Prerequisiti

Da questo libro ti servono questi capitoli.

- Capitolo 3: morfismi e applicazioni razionali, l'immagine chiusa di una varietà proiettiva, il campo delle funzioni.
- Capitolo 4: morfismi finiti, e la dimensione di un insieme definito da un'equazione.
- Capitolo 5: punti lisci, e la serie di potenze di una funzione in un punto liscio.
- Capitolo 7: i teoremi di Bézout e di Max Noether sulle curve piane, con i numeri di intersezione. Servono nelle sezioni 8.2, 8.3, 8.7 e 8.8.

Da A2 ti servono gli [[quotient-space|spazi quoziente]] e gli [[dual-space|spazi duali]]. Da A5 ti servono il [[transcendence-degree|grado di trascendenza]], le [[separable-extension|estensioni separabili]] e la [[field-trace|traccia]] di un'estensione di campi. Il [[nakayama-lemma|lemma di Nakayama]] è in A6. Da A7 ti servono gli [[local-ring|anelli locali]], la [[integral-closure|chiusura integrale]] (Capitolo 5) e gli [[discrete-valuation-ring|anelli di valutazione discreta]] con i [[dedekind-domain|domini di Dedekind]] (Capitolo 10). La sezione 8.10 confronta i risultati con G6. Puoi leggere tutte le altre sezioni senza questa.
