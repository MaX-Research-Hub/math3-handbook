---
title: Le rappresentazioni di $\mathfrak{sl}_2$
source: content/A9-lie-algebras/02-sl2-representations/index.md
source_hash: "16f3673e"
translator: agent
reviewed_by: ""
---

L'operatore $y\, \partial/\partial x$ manda $x^3$ in $3x^2y$, poi in $6xy^2$, poi in $6y^3$ e infine in $0$. L'operatore $x\, \partial/\partial y$ risale, e il commutatore dei due moltiplica ogni monomio per un numero (@fig:sltw-opening). Questi tre operatori soddisfano le regole delle matrici $f$, $e$ e $h$ di $\mathfrak{sl}_2$. Quindi i polinomi di grado $3$ formano un modulo di dimensione $4$.

::: figure fig:sltw-opening {fig=a9-sltw-opening width=0.95}
La scala dei monomi di grado $3$. L'operatore $f = y\, \partial/\partial x$ si sposta di un passo a destra ed $e = x\, \partial/\partial y$ di un passo a sinistra, con i coefficienti sulle frecce. Il numero sotto ogni monomio è il suo autovalore per $h = x\, \partial/\partial x - y\, \partial/\partial y$.
:::

Questo capitolo mostra che su $\mathbb{C}$ non esistono altri moduli irriducibili di dimensione finita: una scala per ogni grado $m \ge 0$. Ogni modulo di dimensione finita è una somma diretta di scale, e contando gli autovalori le troviamo.

## Obiettivi

Dopo questo capitolo saprai:

- trovare i pesi e i vettori primitivi di un modulo di $\mathfrak{sl}_2$, e usare la regola per $[e, f^k]$;
- dimostrare che i moduli irriducibili di dimensione finita su $\mathbb{C}$ sono i moduli $V(m)$, uno per ogni intero $m \ge 0$, e scrivere le loro matrici;
- leggere gli addendi irriducibili di un modulo dalle molteplicità dei suoi pesi;
- riconoscere una terna sl2 in un'algebra di Lie, e decomporre il modulo aggiunto di $\mathfrak{sl}_3$ rispetto a due di queste terne;
- decomporre i prodotti tensoriali $V(m) \otimes V(n)$ e le potenze simmetriche di $V(1)$;
- dimostrare, con l'operatore centrale $ef + fe + \tfrac12 h^2$, che ogni modulo di dimensione finita su $\mathbb{C}$ è semisemplice;
- mostrare con esempi che cosa non funziona in caratteristica $3$, in dimensione infinita e su $\mathbb{R}$.

## Prerequisiti

Dal Capitolo 1 servono la base $e, h, f$ di $\mathfrak{sl}_2$ e le sue parentesi, i [[lie-module|moduli]] e i [[irreducible-lie-module|moduli irriducibili]], la [[adjoint-representation|rappresentazione aggiunta]] e i quozienti, somme dirette e prodotti tensoriali di moduli. Da «Algebra lineare» servono [[eigenvector|autovettori]] e il polinomio caratteristico. Da «Algebra lineare avanzata» servono il [[tensor-product|prodotto tensoriale]] (Capitolo 11), le [[symmetric-power|potenze simmetriche]] e le [[exterior-power|potenze esterne]] (Capitolo 12), e la decomposizione di uno spazio in [[generalized-eigenspace|autospazi generalizzati]] (Capitolo 6). Da «Moduli», Capitolo 10, servono il [[schur-lemma|lemma di Schur]] e i [[semisimple-module|moduli semisemplici]]. Solo la Sezione 2.9 usa «Combinatoria», Capitolo 4.
