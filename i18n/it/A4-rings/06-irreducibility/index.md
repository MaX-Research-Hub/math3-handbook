---
title: Criteri di irriducibilità per i polinomi
source: content/A4-rings/06-irreducibility/index.md
source_hash: "7105644b"
translator: agent
reviewed_by: ""
---

Nel Capitolo 5 abbiamo dimostrato che $\mathbb{Z}[x]$ e $\mathbb{Q}[x]$ hanno fattorizzazione unica, e il lemma di Gauss mette in relazione questi due anelli. Ma la dimostrazione non ci dice come trovare i fattori, né come dimostrare che un dato polinomio non ne ha. Consideriamo tre polinomi di grado 4 e 5:
$$ x^4 + 4 , \qquad x^4 + 1 , \qquad x^5 - x - 1 . $$
Nessuno di essi ha una radice razionale. Il primo si scompone comunque, poiché $x^4 + 4 = (x^2 + 2x + 2)(x^2 - 2x + 2)$. Gli altri due sono irriducibili su $\mathbb{Q}$, ma ciascuno richiede un argomento diverso. Questo capitolo raccoglie gli argomenti in una serie di criteri (@fig:irrt-opening).

::: figure fig:irrt-opening {fig=a4-irrt-opening width=0.95}
Uno schema dei criteri di questo capitolo per un polinomio primitivo $f$ in $\mathbb{Z}[x]$. A sinistra: le domande, dall'alto in basso. I polinomi di grado 2 e 3 richiedono solo una ricerca di radici. Segue la riduzione modulo primi piccoli, poi il criterio di Eisenstein dopo una traslazione $x \mapsto x + a$, e infine una ricerca completa dei fattori. A destra: il passo con cui ciascuno di tre polinomi di esempio ottiene la risposta.
:::

Il primo criterio è il più antico. Un polinomio di grado 2 o 3 su un campo si scompone esattamente quando ha una radice, e il criterio delle radici razionali del Capitolo 5 trova tutte le radici razionali. Il secondo criterio studia il polinomio modulo un primo $p$. Una scomposizione su $\mathbb{Z}$ induce una scomposizione modulo $p$, quindi un polinomio irriducibile modulo $p$ è irriducibile su $\mathbb{Z}$. Il terzo è il criterio di Eisenstein. Richiede solo di esaminare la divisibilità dei coefficienti per un primo, e con esso dimostriamo che $x^n - 2$ e il polinomio ciclotomico $\Phi_p$ sono irriducibili per ogni $n$ e per ogni primo $p$.

Il secondo criterio porta ai polinomi sul campo finito $\mathbb{F}_p$. Poiché esiste solo un numero finito di polinomi di ciascun grado, possiamo contare quelli irriducibili. Gauss trovò questo conteggio dalla scomposizione di $x^{p^n} - x$. Poi $x^4 + 1$ mostra i limiti del secondo criterio: è irriducibile su $\mathbb{Q}$, ma si scompone modulo ogni primo. Il capitolo si conclude con i metodi che i calcolatori usano per scomporre i polinomi, e con un collegamento ai polinomi ciclotomici di T1. Un pacchetto Go esegue i calcoli.

## Obiettivi

Dopo questo capitolo saprai:

- stabilire se un polinomio di grado 2 o 3 è irriducibile su $\mathbb{Q}$ o su $\mathbb{F}_p$, mediante una ricerca di radici;
- ridurre un polinomio a coefficienti interi modulo un primo, e usare i gradi dei fattori modulo vari primi per dimostrare l'irriducibilità su $\mathbb{Q}$;
- enunciare e dimostrare il criterio di Eisenstein, e applicarlo dopo una traslazione $x \mapsto x + a$, per esempio a $\Phi_p$;
- dimostrare che $x^{p^n} - x$ è il prodotto dei polinomi monici irriducibili su $\mathbb{F}_p$ di grado che divide $n$, e contare questi polinomi con la formula di Gauss;
- dimostrare che $x^4 + 1$ è irriducibile su $\mathbb{Q}$ e riducibile modulo ogni primo;
- descrivere come si scompongono i polinomi su $\mathbb{F}_p$ e su $\mathbb{Z}$ nella pratica.

## Prerequisiti

Dal Capitolo 5 servono l'[[polynomial-ring|anello dei polinomi]] $R[x]$, il [[polynomial-content|contenuto]] di un polinomio, i [[primitive-polynomial|polinomi primitivi]] e il [[gauss-lemma|lemma di Gauss]], con la conseguenza che un polinomio primitivo è irriducibile su $\mathbb{Z}$ esattamente quando è irriducibile su $\mathbb{Q}$ (@prop:pring-irreducible-over-fraction-field). Dal Capitolo 3 servono la [[characteristic|caratteristica]] e l'[[frobenius-map|applicazione di Frobenius]], e dal Capitolo 2 il [[quotient-ring|quoziente]] $F[x]/(f)$ e il fatto che esso è un campo quando $f$ è irriducibile. Da A2, Capitolo 5 servono i [[irreducible-polynomial|polinomi irriducibili]] e la fattorizzazione unica in $F[x]$. Da A3 servono il teorema di Lagrange e il fatto che il gruppo degli elementi non nulli di un campo finito è ciclico.
