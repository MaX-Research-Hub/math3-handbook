---
title: Distribuzioni continue classiche
source: content/P1-probability/06-continuous-distributions/index.md
source_hash: "a2c76b44"
translator: agent
reviewed_by: ""
---

Un negozio arrotonda ogni prezzo al centesimo più vicino. Un autobus arriva in un momento casuale. Un sondaggio chiede quanti elettori sostengono una nuova legge. In ogni caso il risultato è un numero reale, e nessun singolo valore ha probabilità positiva. Il Capitolo 3 ha descritto questi risultati con le densità (@def:density). Questo capitolo studia le sei densità della @fig:cl-laws, che descrivono situazioni di questo tipo.

::: figure fig:cl-laws {fig=p1-continuous-laws width=1}
Sei densità classiche. (a) Uniforme su $[-\frac12, \frac12]$. (b) Esponenziale di tasso 1. (c) Normale standard. (d) $\operatorname{Gamma}(3, 1)$. (e) $\operatorname{Beta}(2, 5)$. (f) Cauchy (colore) rispetto alla legge normale standard (tratteggiata).
:::

Le sei leggi sono collegate tra loro. La legge uniforme è la fonte di tutte le altre, perché una funzione quantile trasforma un numero uniforme in un numero con una legge qualsiasi (@thm:quantile-transform). La legge esponenziale è il limite della legge geometrica del Capitolo 5 e, come questa, non ha memoria. La legge gamma è il limite della legge binomiale negativa. La legge normale è la legge degli errori, e le leggi chi-quadrato e Cauchy derivano da numeri normali con quadrati e quozienti.

La legge normale riceve più spazio. La sua funzione di ripartizione $\Phi$ non ha una formula elementare, quindi un programma la calcola con la regola di Simpson. L'ultima sezione mostra come un calcolatore estragga campioni da ogni legge.

## Obiettivi

Dopo questo capitolo potrai:

- riconoscere le leggi uniforme, esponenziale, normale, gamma, beta, chi-quadrato e Cauchy, e calcolare le loro medie e varianze;
- dimostrare che la legge esponenziale non ha memoria e che una funzione affine di una variabile normale è normale;
- calcolare $\Phi$ mediante integrazione numerica e usare la sua tabella;
- estrarre campioni da ogni legge con numeri casuali uniformi.

## Prerequisiti

Dal Capitolo 1 ti serve la probabilità uniforme su un intervallo (@def:uniform-interval). Dal Capitolo 2 ti serve la regola per i complementari di eventi indipendenti (@prop:cp-independent-complements). Dal Capitolo 3 ti servono le densità, le funzioni di ripartizione, la densità di una funzione monotona e la trasformazione quantile (@def:density, @thm:cdf-properties, @thm:density-transform, @thm:quantile-transform). Dal Capitolo 4 ti servono il valore atteso di una variabile con densità, la legge dello statistico inconsapevole, la varianza e la formula della coda (@def:expectation-density, @thm:lotus, @prop:variance-formula, @prop:tail-formula). Dal Capitolo 5 ti serve la legge geometrica e la sua proprietà di assenza di memoria (@def:geometric, @thm:geometric-memoryless, @prop:dl-slots-limit). Da N1 ti servono gli integrali impropri, l'integrale gaussiano (@thm:gaussian-integral), la funzione gamma (@def:gamma-function) e la regola di Simpson (@def:simpson-rule, @thm:simpson-error).
