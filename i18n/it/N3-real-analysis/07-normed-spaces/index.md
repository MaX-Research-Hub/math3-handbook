---
title: Convergenza uniforme, spazi normati e $C(K)$
source: content/N3-real-analysis/07-normed-spaces/index.md
source_hash: "4121aaff"
translator: agent
reviewed_by: ""
---

N1 ha studiato la convergenza uniforme di funzioni reali, e il Capitolo 1 l'ha trasformata in convergenza nello spazio $B(X)$ delle funzioni limitate con la distanza uniforme. Questo capitolo porta più avanti quel punto di vista. Una successione di funzioni diventa una successione di punti di uno spazio, e una questione sulle funzioni diventa una questione su quello spazio. Nella @fig:nsp-opening i grafici di $f_n$ entrano in una banda attorno al grafico di $f$, e i punti $f_n$ entrano in una palla attorno al punto $f$.

::: figure fig:nsp-opening {fig=n3-nsp-opening width=1}
Due punti di vista sulla convergenza uniforme. A sinistra, i grafici di $f_4$ e $f_8$ stanno nella banda di semilarghezza $\varepsilon$ attorno al grafico di $f$. A destra, le funzioni sono punti dello spazio $C[0, 1]$, e i punti $f_n$ con $n \ge 4$ stanno nella palla di raggio $\varepsilon$ attorno a $f$.
:::

Gli spazi di funzioni e di successioni dei capitoli precedenti hanno qualcosa in più di una metrica. Sono spazi vettoriali, e le loro distanze provengono da una lunghezza, la norma, che si comporta bene rispetto a somme e multipli. Uno spazio con questa struttura è uno spazio normato, e uno spazio normato completo è uno spazio di Banach. Lo spazio $C(K)$ delle funzioni continue su uno spazio metrico compatto è uno spazio di Banach, così come $\ell^1$, $\ell^2$ e $\ell^\infty$.

La completezza dà un criterio per le serie: in uno spazio di Banach ogni serie le cui norme hanno somma finita converge. Il criterio di Weierstrass è questo criterio nello spazio $B(X)$. L'integrale e la derivata sono applicazioni lineari tra spazi normati, e il capitolo si chiede quali applicazioni lineari siano continue. La risposta è: quelle limitate. L'integrale è una di queste, la derivata no. Il capitolo si conclude con gli spazi di dimensione finita, dove tutte le norme sono equivalenti e la palla unitaria chiusa è compatta. Un lemma di Riesz mostra che la palla unitaria chiusa non è compatta in nessun altro spazio normato.

## Obiettivi

Dopo questo capitolo saprai:

- verificare gli assiomi di una norma e calcolare le norme di successioni e funzioni in $\ell^p$, $B(X)$ e $C(K)$;
- stabilire se una successione di applicazioni converge uniformemente e usare la convergenza uniforme per dimostrare che un limite è continuo;
- dimostrare che uno spazio normato è completo, oppure trovare una successione di Cauchy senza limite;
- usare il criterio di Weierstrass e scambiare limite con integrale e con derivata;
- calcolare o limitare la norma operatore di un'applicazione lineare, come un operatore integrale, e dimostrare che un'applicazione lineare non è limitata;
- usare l'equivalenza delle norme in dimensione finita e il lemma di Riesz in dimensione infinita;
- calcolare una norma del sup con una stima d'errore certificata mediante un programma.

## Prerequisiti

Dal Capitolo 1 servono gli spazi $\ell^1$, $\ell^2$, $\ell^\infty$ e $B(X)$ (@def:ms-sequence-spaces, @thm:ms-uniform-distance). Dal Capitolo 3 servono gli spazi completi e la completezza di $B(X)$ (@def:cmpl-complete, @prop:cmpl-cauchy-bounded, @thm:cmpl-closed-subspace, @thm:cmpl-bounded-functions). Dai Capitoli 4 e 5 servono gli insiemi compatti, il teorema di Weierstrass e la continuità uniforme (@def:cpt-compact, @thm:cpt-heine-borel, @thm:mcont-extreme-value, @thm:mcont-heine-cantor). Da N1 servono la convergenza uniforme di funzioni reali e l'integrale di Riemann (@def:uniform-convergence, @thm:uniform-limit-continuous, @thm:uniform-limit-derivative, @thm:riemann-criterion).
