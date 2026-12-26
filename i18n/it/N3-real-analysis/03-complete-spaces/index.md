---
title: Completezza e completamento
source: content/N3-real-analysis/03-complete-spaces/index.md
source_hash: "fea789b2"
translator: agent
reviewed_by: ""
---

I numeri razionali hanno lacune. Le approssimazioni decimali $1$, $1.4$, $1.41$, $1.414$, $\dots$ di $\sqrt 2$ sono razionali e, da un certo punto in poi, due di esse sono vicine quanto si vuole. Eppure nessun numero razionale è il loro limite, poiché $\sqrt 2$ non è razionale. In N1 l'assioma di completezza colma queste lacune e da esso segue il criterio di Cauchy: una successione di numeri reali i cui termini si avvicinano tra loro ha un limite.

::: figure fig:cmpl-opening {fig=n3-cmpl-opening width=1}
Le approssimazioni decimali di $\sqrt 2$ come una cascata di ingrandimenti. Ogni riga divide un intervallo in dieci parti ed evidenzia quella che contiene $\sqrt 2$, e la riga successiva ingrandisce quella parte. Gli estremi sinistri $1$, $1.4$, $1.41$, $1.414$ sono razionali e si avvicinano tra loro, ma il punto verso cui convergono non è razionale.
:::

Questo capitolo pone la stessa domanda in ogni spazio metrico. Una successione i cui termini si avvicinano tra loro è una successione di Cauchy, e uno spazio in cui ogni successione di Cauchy converge è completo. La cascata della @fig:cmpl-opening mostra una successione di Cauchy in $\mathbb{Q}$ priva di limite in $\mathbb{Q}$. Gli spazi $\mathbb{R}^m$, $\ell^1$, $\ell^2$, $\ell^\infty$, $B(X)$ e $C[a, b]$ con la distanza uniforme sono completi, mentre $C[a, b]$ con la distanza $L^1$ non lo è. In uno spazio completo una successione di insiemi chiusi incapsulati con diametri che tendono a $0$ ha esattamente un punto in comune. Ogni spazio metrico sta come sottoinsieme denso in uno spazio completo, il suo completamento, e un'applicazione uniformemente continua si estende al completamento. Il completamento di $\mathbb{Q}$ è $\mathbb{R}$, e il completamento di $\mathbb{Q}$ rispetto alla distanza $p$-adica è un nuovo campo, i numeri $p$-adici, in cui $-1$ può avere una radice quadrata.

## Obiettivi

Dopo questo capitolo saprai:

- dimostrare che una successione in uno spazio metrico è una successione di Cauchy e mostrare che una successione di Cauchy può essere priva di limite;
- stabilire se uno spazio metrico è completo e usare il fatto che i sottoinsiemi chiusi di uno spazio completo sono completi;
- dimostrare che $B(X)$, $C[a, b]$, $\ell^2$ e $\ell^\infty$ sono completi e che $C[a, b]$ con la distanza $L^1$ non lo è;
- usare insiemi chiusi incapsulati in uno spazio completo per trovare un punto;
- costruire il completamento di uno spazio metrico a partire dalle classi di successioni di Cauchy ed estendere a esso le applicazioni uniformemente continue;
- calcolare le cifre di una radice quadrata nei numeri $p$-adici.

## Prerequisiti

Dal Capitolo 1 servono gli spazi metrici, gli insiemi limitati, il diametro, gli spazi di successioni, $B(X)$, la distanza $L^1$, la distanza $p$-adica e le isometrie (@def:ms-metric-space, @def:ms-bounded, @def:ms-diameter, @def:ms-sequence-spaces, @thm:ms-uniform-distance, @prop:ms-l1-distance, @def:ms-p-adic, @def:ms-isometry). Dal Capitolo 2 servono i limiti, gli insiemi chiusi e le loro successioni, le chiusure e gli insiemi densi (@def:mtop-limit, @thm:mtop-closed-sequential, @thm:mtop-closure-limits, @def:mtop-dense). Da N1 servono le successioni di Cauchy di numeri reali e il criterio di Cauchy (@def:cauchy-sequence, @thm:cauchy-criterion), l'assioma di completezza (@def:reals-complete-field), gli intervalli incapsulati (@prop:reals-nested-intervals), la continuità uniforme (@def:uniformly-continuous) e i limiti uniformi di funzioni continue (@thm:uniform-limit-continuous). Da F1 servono le relazioni di equivalenza e gli insiemi quoziente (@def:equivalence-relation, @def:quotient-set, @prop:well-defined-quotient-map).
