---
title: Applicazioni lisce e spazi tangenti
source: content/G4-manifolds/02-tangent-spaces/index.md
source_hash: "f7bd98c6"
translator: agent
reviewed_by: ""
---

Sulla sfera $S^2$ in $\mathbb{R}^3$ possiamo tracciare un piano tangente in ogni punto, come nella @fig:tgt-opening. È il piano delle velocità delle curve per quel punto, e in N2 lo abbiamo trovato come piano ortogonale al punto. Su $\mathbb{R}P^2$ non possiamo tracciare un piano così. Non c'è uno spazio attorno a $\mathbb{R}P^2$ in cui il piano possa vivere, solo la varietà e le sue carte. Eppure $\mathbb{R}P^2$ sembra un pezzo del piano vicino a ogni punto, quindi dovrebbe avere lì un piano tangente di dimensione $2$.

::: figure fig:tgt-opening {fig=g4-tgt-opening width=1.0}
(a) La sfera $S^2$ con i suoi piani tangenti in tre punti, ognuno ortogonale al proprio punto. (b) Il piano proiettivo come disco con i punti opposti del bordo incollati. Non si può tracciare un piano nei suoi punti allo stesso modo, poiché $\mathbb{R}P^2$ non è contenuto in $\mathbb{R}^3$.
:::

Questo capitolo definisce le applicazioni lisce tra varietà e uno spazio tangente in ogni punto di una varietà, senza uno spazio ambiente. L'idea è di conservare solo ciò che fa un vettore tangente: derivare le funzioni. Un vettore tangente in $p$ è un'applicazione lineare sulle funzioni lisce che soddisfa la regola del prodotto in $p$. Queste applicazioni formano uno spazio vettoriale $T_pM$ di dimensione $n$, e un'applicazione liscia $F$ ha un differenziale lineare $dF_p$ tra spazi tangenti. Per una sfera in $\mathbb{R}^3$ ritroviamo il vecchio piano tangente. Gli spazi tangenti si uniscono nel fibrato tangente $TM$, una varietà di dimensione $2n$. Il teorema della funzione inversa di N2 funziona allora sulle varietà e dimostra l'invarianza della dimensione usata nel Capitolo 1.

## Obiettivi

Dopo questo capitolo potrai:

- verificare se un'applicazione tra varietà è liscia in carte, e fare esempi di applicazioni lisce e diffeomorfismi su $S^2$, $\mathbb{R}P^2$ e $SO(3)$;
- definire i vettori tangenti come derivazioni in un punto, e dimostrare che lo spazio tangente di una varietà di dimensione $n$ ha dimensione $n$;
- calcolare il differenziale di un'applicazione liscia in carte, con la regola della catena e la regola di cambio di coordinate;
- calcolare la velocità di una curva e metterla in relazione con lo spazio tangente di un insieme di livello in N2;
- costruire il fibrato tangente e il fibrato cotangente con le loro carte;
- usare il teorema della funzione inversa sulle varietà, e dimostrare che $S^2 \to \mathbb{R}P^2$ è un diffeomorfismo locale;
- calcolare differenziali e verificare la regola del prodotto con un programma.

## Prerequisiti

Dal Capitolo 1 servono le varietà lisce, le loro carte e le applicazioni di transizione (@def:smf-smooth-manifold, @def:smf-transition), e gli spazi modello $S^2$, $\mathbb{R}P^2$ e $SO(3)$ (@thm:smf-sphere, @thm:smf-projective, @thm:smf-so3). Da N2 servono la [[total-derivative|derivata totale]] (@def:total-derivative), la [[jacobian-matrix|matrice jacobiana]] (@def:jacobian-matrix), la [[chain-rule|regola della catena]] (@thm:chain-rule-rn), la [[directional-derivative|derivata direzionale]] (@def:directional-derivative), lo [[tangent-space-level-set|spazio tangente]] di un insieme di livello (@def:tangent-space-level-set) e il teorema della funzione inversa (@thm:inverse-function). Da A2 servono lo [[dual-space|spazio duale]] (@def:dual-space) e la [[dual-basis|base duale]] (@def:dual-basis).
