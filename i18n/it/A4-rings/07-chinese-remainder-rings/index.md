---
title: Il teorema cinese dei resti per gli anelli
source: content/A4-rings/07-chinese-remainder-rings/index.md
source_hash: "f55609e7"
translator: agent
reviewed_by: ""
---

Scrivi ciascuno dei quindici numeri $0, 1, \dots, 14$ nella casella di una griglia con tre righe e cinque colonne. La riga di $k$ è il suo resto modulo $3$ e la colonna è il suo resto modulo $5$. Ogni casella contiene allora esattamente un numero. Questo è il teorema cinese dei resti di F1 (@thm:chinese-remainder): una classe modulo $15$ è la stessa cosa di una coppia di classi modulo $3$ e modulo $5$. La @fig:rcrt-opening mostra la griglia.

::: figure fig:rcrt-opening {fig=a4-rcrt-opening width=0.8}
Le quindici classi di $\mathbb{Z}/15$, ciascuna nella casella corrispondente alla sua coppia di resti. Le righe sono i resti modulo $3$ e le colonne sono i resti modulo $5$. Le due caselle evidenziate contengono $10$, con resti $(1, 0)$, e $6$, con resti $(0, 1)$.
:::

La griglia rispetta anche i prodotti. I resti di $k\ell$ sono i prodotti dei resti di $k$ e di $\ell$. Quindi $\mathbb{Z}/15$ e $\mathbb{Z}/3 \times \mathbb{Z}/5$ sono lo stesso anello, non solo lo stesso insieme. Due numeri della griglia contengono tutta la struttura. Il numero $10$ si trova in $(1, 0)$ e il numero $6$ in $(0, 1)$. Essi soddisfano
$$ 10^2 = 10, \qquad 6^2 = 6, \qquad 10 \cdot 6 = 0, \qquad 10 + 6 = 1 $$
in $\mathbb{Z}/15$. La classe in $(a, b)$ è $10a + 6b$.

In questo capitolo dimostriamo il teorema per un anello commutativo qualsiasi. I moduli diventano ideali $I_1, \dots, I_k$. La condizione $\gcd(m, n) = 1$ diventa $I + J = R$ e i numeri $10$ e $6$ diventano elementi idempotenti. Lo stesso teorema dà il teorema cinese dei resti di F1 per $R = \mathbb{Z}$ e l'interpolazione di Lagrange per $R = F[x]$. Permette inoltre a un computer di moltiplicare interi grandi tramite i loro resti modulo primi piccoli. Infine trova gli elementi invertibili, gli idempotenti e le radici quadrate di $1$ in $\mathbb{Z}/n$.

In questo capitolo ogni anello è commutativo.

## Obiettivi

Dopo questo capitolo saprai:

- stabilire quando due ideali sono coprimi e dimostrare che $IJ = I \cap J$ per ideali coprimi;
- enunciare e dimostrare il teorema cinese dei resti per ideali a due a due coprimi e trovare gli elementi $e_i$ della sua dimostrazione;
- risolvere un sistema di congruenze con questi elementi e sapere perché i moduli devono essere coprimi;
- calcolare con un prodotto di anelli, i suoi elementi invertibili, i suoi ideali e i suoi idempotenti, e spezzare un anello con un idempotente $e \neq 0, 1$;
- leggere l'interpolazione di Lagrange e di Hermite come il teorema in $F[x]$;
- moltiplicare interi e polinomi tramite i loro resti modulo vari primi e ricostruire il risultato;
- contare gli elementi invertibili, gli idempotenti e le radici quadrate di $1$ in $\mathbb{Z}/n$.

## Prerequisiti

Dai Capitoli 1 e 2 servono gli [[commutative-ring|anelli commutativi]], gli [[ring-unit|elementi invertibili]], gli [[idempotent-element|elementi idempotenti]], gli [[ring-homomorphism|omomorfismi di anelli]], gli [[ideal|ideali]] con le loro somme, intersezioni e prodotti, gli [[quotient-ring|anelli quoziente]], il primo teorema di isomorfismo e gli [[maximal-ideal|ideali massimali]]. Dai Capitoli 4 e 5 servono i [[principal-ideal-domain|domini a ideali principali]], l'[[polynomial-ring|anello dei polinomi]] $F[x]$ e il teorema sul fattore. Da F1 servono gli [[coprime|interi coprimi]], l'[[bezout-identity|identità di Bézout]], il [[chinese-remainder-theorem|teorema cinese dei resti]] per gli interi e la [[euler-phi|funzione di Eulero]]. Da A2, Capitolo 3, serve la [[lagrange-basis|base di Lagrange]], e da A3, Capitoli 7 e 8, servono i [[direct-product|prodotti diretti]] e i [[group-of-units|gruppi degli elementi invertibili]] modulo $n$. I volumi scolastici trattano l'interpolazione per punti assegnati (S17).
