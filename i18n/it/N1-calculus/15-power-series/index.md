---
title: Serie di potenze
source: content/N1-calculus/15-power-series/index.md
source_hash: "f30caf0b"
translator: agent
reviewed_by: ""
---

Per $|x| < 1$ la serie geometrica dà $1 + x + x^2 + \cdots = \frac{1}{1 - x}$, e per $|x| \ge 1$ diverge, il che è naturale, poiché $1/(1 - x)$ non è definita in $x = 1$. Ora metti $-x^2$ al posto di $x$:
$$ 1 - x^2 + x^4 - x^6 + \cdots = \frac{1}{1 + x^2} \qquad\text{per } |x| < 1 . $$
La funzione $1/(1 + x^2)$ è definita e liscia su tutto $\mathbb{R}$, ma anche questa serie si ferma in $|x| = 1$. La @fig:ps-opening mostra entrambe. Perché la seconda serie si ferma, se lì la funzione non ha nulla che non va?

::: figure fig:ps-opening {fig=n1-geometric-partial-sums width=1}
Somme parziali di due serie geometriche. (a) $1/(1 - x)$ e le somme parziali $s_2$, $s_5$ e $s_{10}$ di $\sum x^n$. Si avvicinano alla funzione dentro $(-1, 1)$, e la funzione cresce senza limite in $x = 1$. (b) $1/(1 + x^2)$ e le somme parziali di $\sum (-1)^n x^{2n}$ di grado 4, 10 e 20. Si separano dalla funzione in $|x| = 1$, benché lì la funzione non abbia nulla che non va.
:::

Una serie di potenze $\sum c_n x^n$ è un polinomio di grado infinito. Questo capitolo mostra che una serie di potenze converge su un intervallo, simmetrico rispetto a 0, con un raggio determinato dai coefficienti. Dentro l'intervallo la serie si comporta come un polinomio: converge uniformemente su intervalli più piccoli, e puoi derivarla e integrarla termine a termine. Questo dà la serie per $\ln(1 + x)$ e $\arctan x$, la serie binomiale, il teorema di Abel per gli estremi, e $\pi$ a 1000 cifre. Le note rispondono alla domanda della @fig:ps-opening con i numeri complessi.

## Obiettivi

Dopo questo capitolo saprai:

- determinare il raggio di convergenza di una serie di potenze e studiare i due estremi;
- derivare e integrare una serie di potenze termine a termine dentro il suo intervallo;
- determinare la serie di Taylor di una funzione e dimostrare che converge alla funzione;
- usare la serie binomiale per calcolare radici;
- usare il teorema di Abel per determinare la somma di una serie in un estremo;
- moltiplicare serie di potenze e calcolare $\pi$ con una stima dell'errore dimostrata.

## Prerequisiti

Dal Capitolo 4 ti servono le serie e i loro criteri (@def:series-converges, @prop:ser-geometric, @thm:comparison-test, @thm:ratio-test, @thm:alternating-series-test, @def:absolute-convergence) e il prodotto di Cauchy (@thm:cauchy-product). Dai Capitoli 2 e 3 ti servono $\sqrt[n]{n} \to 1$ (@prop:seq-nth-root-n) e il limite superiore (@def:limsup, @prop:limsup-characterization). Dai Capitoli da 7 a 11 ti servono le derivate (@def:derivative, @thm:derivative-rules, @thm:chain-rule, @def:higher-derivative, @def:class-ck, @prop:zero-derivative-constant), il teorema di Taylor (@thm:taylor-lagrange) e il teorema fondamentale (@thm:ftc-second). Dal Capitolo 14 ti servono la convergenza uniforme e i suoi teoremi (@def:uniform-convergence, @thm:weierstrass-m-test, @thm:uniform-limit-continuous, @thm:uniform-limit-integral, @thm:uniform-limit-derivative). Le funzioni $\exp$, $\ln$, $\sin$, $\cos$ e $\arctan$ compaiono solo negli esempi e negli esercizi. Il Capitolo 16 le definisce, e nessun teorema qui dipende da esse.
