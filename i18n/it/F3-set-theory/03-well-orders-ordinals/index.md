---
title: Buoni ordinamenti e ordinali
source: content/F3-set-theory/03-well-orders-ordinals/index.md
source_hash: "d189fd66"
translator: agent
reviewed_by: ""
---

Conta gli elementi di un insieme finito e li metti in fila: un primo, un secondo, e così via fino all'ultimo. Il numero che ottieni non dipende dall'ordine in cui li hai contati. Per gli insiemi infiniti l'ordine conta. Puoi mettere i numeri naturali in fila nel modo solito, oppure tenere da parte 0 e metterlo dopo tutti gli altri, e le due file hanno forme diverse. La prima fila non ha ultimo elemento, la seconda sì. La @fig:wo-opening mostra quattro file di questo tipo.

::: figure fig:wo-opening {fig=f3-wo-opening width=0.95}
Quattro buoni ordinamenti, disegnati come file di punti in $[0, 1]$. La fila $\omega$ è quella dei numeri naturali, che si affollano verso l'estremità destra. La fila $\omega + 1$ ha un punto in più dopo tutti gli altri. La fila $\omega \cdot 2$ ha due copie di $\omega$, una dopo l'altra. La fila $\omega^2$ ha una copia di $\omega$ per ogni numero naturale, e le copie si affollano verso l'estremità destra.
:::

Le file nella figura sono buoni ordinamenti: ogni parte non vuota di una fila ha un primo elemento. Questo capitolo mostra che i buoni ordinamenti si possono confrontare come numeri. Di due buoni ordinamenti, uno ha la stessa forma dell'altro, oppure la forma di una parte iniziale dell'altro. Assegniamo poi a ogni forma un insieme, l'ordinale di quella forma, nel modo in cui il numero naturale $n$ è l'insieme $\{0, 1, \dots, n - 1\}$. Gli ordinali proseguono i numeri naturali oltre $\omega$, e formano una retta senza fine. Quella retta è troppo lunga per essere un insieme, ed è questa la contraddizione di Burali-Forti. Le ultime sezioni collocano molti ordinali numerabili come insiemi di numeri razionali e li mostrano in Lean.

## Obiettivi

Dopo questo capitolo saprai:

- decidere se un ordine lineare è un buon ordinamento, a mano e con l'@alg:wo-check;
- dimostrare che un'applicazione crescente di un buon ordinamento in sé stesso non manda mai un punto più in basso, e trarne le conseguenze;
- dimostrare che di due buoni ordinamenti, uno è isomorfo all'altro o a un suo segmento iniziale;
- definire gli ordinali di von Neumann, e dimostrare che sono linearmente ordinati da $\in$;
- trovare il tipo d'ordine di un buon ordinamento, e distinguere gli ordinali successori dagli ordinali limite;
- spiegare perché non esiste un insieme di tutti gli ordinali;
- collocare un ordinale numerabile come $\omega^2$ in $\mathbb{Q}$;
- leggere gli enunciati di Mathlib `IsWellOrder`, `Ordinal.type`, `Ordinal.typein` e `not_small_ordinal`.

## Prerequisiti

Ti servono gli ordini del Capitolo 6 di F1 (@def:partial-order, @def:total-order), l'elemento minimo e il principio di buon ordinamento del Capitolo 7 di F1 (@def:least-element, @thm:well-ordering), e gli insiemi numerabili del Capitolo 10 di F1. Da questo libro ti servono gli assiomi di separazione, unione e rimpiazzamento del Capitolo 1, e i numeri naturali come insiemi del Capitolo 2: $0 = \varnothing$, $n + 1 = n \cup \{n\}$ e l'insieme $\omega$. La Sezione 3.8 usa il Lean del Capitolo 12 di F1.
