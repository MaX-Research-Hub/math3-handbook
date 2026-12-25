---
title: Cardinali e cardinalità di prodotti e unioni
source: content/F3-set-theory/06-cardinals/index.md
source_hash: "79175909"
translator: agent
reviewed_by: ""
---

Elenca le coppie di numeri naturali quadrato per quadrato: prima $(0, 0)$, poi le tre coppie con voce massima $1$, poi le cinque coppie con voce massima $2$, e così via. Ogni coppia riceve un posto, e ogni posto riceve una coppia. Quindi il numero di coppie di numeri naturali è lo stesso del numero di numeri naturali. La @fig:crd-opening mostra l'elenco sul quadrato $5 \times 5$. Lo stesso ordine, sulle coppie di un ordinale iniziale infinito qualsiasi, dimostra che $\kappa \cdot \kappa = \kappa$ per ogni cardinale infinito $\kappa$.

::: figure fig:crd-opening {fig=f3-crd-opening width=0.55}
L'ordine canonico su $5 \times 5$. Il percorso unisce le coppie in ordine, e accanto a ogni coppia c'è il suo posto. Il percorso riempie il quadrato $1 \times 1$, poi $2 \times 2$, poi $3 \times 3$, e così via, prima di lasciare ogni quadrato. Quindi il quadrato $n \times n$ contiene i posti da $0$ a $n^2 - 1$.
:::

F1 ha confrontato le grandezze degli insiemi, ma non ha detto che cosa sia una grandezza. Questo capitolo trasforma le grandezze in insiemi. Il cardinale di un insieme è il più piccolo ordinale della sua grandezza, e i cardinali sono gli ordinali iniziali. Il teorema di Hartogs dà, per ogni insieme, un ordinale troppo grande per iniettarsi in esso, senza usare l'assioma della scelta. Con esso, i cardinali infiniti formano un unico elenco crescente, gli aleph $\aleph_0 < \aleph_1 < \aleph_2 < \dots$. Poi il capitolo definisce la somma, il prodotto e la potenza di cardinali, dimostra che somme e prodotti di cardinali infiniti sono massimi, e calcola le grandezze degli insiemi dell'analisi. L'ultima sezione enuncia gli stessi fatti in Lean.

## Obiettivi

Dopo questo capitolo saprai:

- riconoscere quali ordinali sono cardinali e trovare il cardinale di un insieme ben ordinato;
- dimostrare il teorema di Hartogs e definire gli aleph $\aleph_\alpha$ e gli ordinali iniziali $\omega_\alpha$;
- sommare, moltiplicare ed elevare a potenza cardinali, e usare le leggi di queste operazioni;
- dimostrare che $\kappa \cdot \kappa = \kappa$ per ogni cardinale infinito, e che $\kappa + \lambda = \kappa \cdot \lambda = \max(\kappa, \lambda)$ quando uno di essi è infinito ed entrambi sono non nulli;
- calcolare la funzione di accoppiamento di Cantor e l'ordine canonico di $\omega \times \omega$, con l'@alg:crd-cantor-pairing e l'@alg:crd-canonical-order;
- limitare la grandezza di un'unione di insiemi, e indicare dove interviene l'assioma della scelta;
- trovare le grandezze di $\mathbb{R}$, $\mathbb{R}^n$, $C(\mathbb{R})$ e $\mathbb{R}^{\mathbb{R}}$ come numeri beth;
- leggere gli enunciati di Mathlib `Cardinal.mul_eq_self`, `Cardinal.power_def` e `Cardinal.mk_real`.

## Prerequisiti

Ti servono gli insiemi equinumerosi, il teorema di Schröder-Bernstein e il teorema di Cantor dal Capitolo 10 di F1 (@def:equinumerous, @thm:schroeder-bernstein, @thm:cantor-power-set). Ti servono gli ordinali e i tipi d'ordine dal Capitolo 3 (@def:wo-ordinal, @thm:wo-ordinal-type), e l'induzione e la ricorsione transfinite dal Capitolo 4 (@thm:tfr-induction, @thm:tfr-recursion). Il Capitolo 5 dà le operazioni sugli ordinali che questo capitolo mette a confronto con quelle sui cardinali. La Sezione 6.8 usa il Lean dei capitoli precedenti.
