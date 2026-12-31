---
title: Varietà affini e Nullstellensatz in geometria
source: content/G7-algebraic-varieties/01-affine-varieties/index.md
source_hash: "c413a993"
translator: agent
reviewed_by: ""
---

La curva $y^2 = x^3 + x^2$ si incontra da sé nell'origine (@fig:avar-opening). Metti da parte la figura e tieni a mente una cosa: i polinomi in $x$ e $y$, come funzioni sulla curva. Non vedi più nessun punto. Che cosa sai ancora sulla curva? Riesci a ritrovarne i punti, a contarne i pezzi e a dire che si incontra da sé?

::: figure fig:avar-opening {fig=g7-avar-opening width=0.8}
I punti reali della curva $y^2 = x^3 + x^2$, disegnati con l'applicazione $t \mapsto (t^2 - 1, \, t^3 - t)$. Il numero accanto a ogni punto è il suo valore di $t$. I due valori $t = 1$ e $t = -1$ danno lo stesso punto, l'origine.
:::

Su un campo algebricamente chiuso la risposta è che sai tutto. I punti di una varietà sono gli ideali massimali del suo anello di funzioni polinomiali. I suoi sottoinsiemi chiusi sono gli ideali radicali, e i suoi sottoinsiemi chiusi irriducibili sono gli ideali primi. Un'applicazione fra due varietà data da polinomi è la stessa cosa di un omomorfismo fra i loro anelli, in direzione inversa. Anche l'incrocio si vede: l'anello della curva è un sottoanello di $k[t]$, ed è più piccolo di $k[t]$ perché le sue funzioni non sanno distinguere $t = 1$ da $t = -1$. Il teorema alla base di questo dizionario è il Nullstellensatz di A7. In questo capitolo lo leggiamo come geometria.

## Obiettivi

Dopo questo capitolo potrai:

- passare da una varietà al suo ideale e al suo anello delle coordinate;
- determinare le chiusure nella topologia di Zariski e dimostrare identità su un aperto denso;
- decomporre una varietà nelle sue componenti irriducibili, e un'ipersuperficie fattorizzandone l'equazione;
- calcolare il pullback di un'applicazione polinomiale e leggere da esso se l'applicazione è dominante o un isomorfismo su una sottovarietà chiusa;
- lavorare con prodotti e con aperti principali, e vedere $\mathrm{GL}_n$ e $\mathrm{SL}_n$ come varietà affini;
- determinare l'equazione di una curva data da polinomi in $t$, e contare i punti di una varietà su $\mathbb{F}_p$ con un programma.

## Prerequisiti

Da A7 servono lo [[prime-spectrum|spettro primo]], la [[zariski-topology|topologia di Zariski]], gli [[irreducible-space|spazi irriducibili]] e le loro [[irreducible-component|componenti]] (Capitolo 1) e l'anello $A_f$ in cui un elemento $f$ è invertito (Capitolo 2). Un esempio usa le [[integral-extension|estensioni intere]] (Capitolo 5). Da A7, Capitolo 6 servono il [[hilbert-nullstellensatz|Nullstellensatz]] e l'[[coordinate-ring|anello delle coordinate]]; tutti e due sono enunciati di nuovo nella @sec:avar-dictionary. Da A4 servono le [[affine-variety|varietà affini]] e gli [[noetherian-ring|anelli noetheriani]] (Capitolo 11), e la [[unique-factorization-domain|fattorizzazione unica]] negli [[multivariate-polynomial-ring|anelli polinomiali in più variabili]] con il lemma di Gauss (Capitolo 5). Da A5 serve il [[resultant|risultante]] (Capitolo 2). Da A6 serve il [[tensor-product-algebras|prodotto tensoriale di due algebre]] (Capitolo 5). Da G1 servono le [[topological-space|topologie]], le basi, le chiusure, le applicazioni continue, i sottospazi, i prodotti e gli spazi connessi (Capitoli 1-4), e gli spazi di Hausdorff (Sezione 5.2).
