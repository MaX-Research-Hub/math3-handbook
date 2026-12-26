---
title: La forma di Killing e i criteri di Cartan
source: content/A9-lie-algebras/04-killing-form/index.md
source_hash: "633f4e0d"
translator: agent
reviewed_by: ""
---

Ogni elemento $x$ di un'algebra di Lie $L$ agisce su $L$ tramite l'applicazione lineare $\operatorname{ad} x$. Per due elementi, il numero $\operatorname{tr}(\operatorname{ad} x \operatorname{ad} y)$ definisce una forma bilineare simmetrica su $L$. Possiamo calcolarla a partire da una tabella di parentesi di Lie (@fig:kill-opening).

::: figure fig:kill-opening {fig=a9-kill-opening width=0.55}
La matrice della forma $\kappa(x, y) = \operatorname{tr}(\operatorname{ad} x \operatorname{ad} y)$ su $\mathfrak{sl}_2$ nella base $e$, $h$, $f$. I suoi tre elementi non nulli sono evidenziati. Il determinante è $-128$.
:::

Cartan dimostrò che questa forma decide due domande in caratteristica $0$. Stabilisce se $L$ è risolubile e se $L$ è semisemplice. Le algebre semisemplice si decompongono allora in ideali semplici e tutte le loro derivazioni sono interne.

## Obiettivi

Dopo questo capitolo saprai:

- calcolare la forma di Killing di un'algebra di Lie a partire dalle sue parentesi di Lie, e determinarne il radicale e, su $\mathbb{R}$, la segnatura;
- dimostrare che una forma di traccia è invariante e che lo spazio ortogonale di un ideale è un ideale;
- dedurre le forme di Killing di $\mathfrak{gl}_n$, $\mathfrak{sl}_n$, $\mathfrak{so}_n$ e $\mathfrak{sp}_{2n}$ dalla traccia dell'applicazione $z \mapsto azb$;
- dimostrare i criteri di Cartan per la risolubilità e la semisemplicità a partire dal lemma sulla traccia;
- decomporre un'algebra di Lie semisemplice nei suoi ideali semplici ed elencarne tutti gli ideali;
- dimostrare che ogni derivazione di un'algebra di Lie semisemplice è interna;
- usare la segnatura per dimostrare che due algebre di Lie reali non sono isomorfe.

## Prerequisiti

Dal Capitolo 1 servono gli ideali, il centro $Z(L)$, l'algebra derivata $[L, L]$, le algebre di Lie semplici, i moduli e le derivazioni. Servono inoltre le algebre $\mathfrak{gl}_n$, $\mathfrak{sl}_n$, $\mathfrak{so}_n$ e $\mathfrak{sp}_{2n}$. Dal Capitolo 3 servono le [[solvable-lie-algebra|algebre di Lie risolubili]], il [[engel-theorem|teorema di Engel]], il [[lie-theorem-solvable|teorema di Lie]] e le [[semisimple-lie-algebra|algebre di Lie semisemplici]]. Da «Algebra lineare avanzata» servono le [[bilinear-form|forme bilineari]], le [[nondegenerate-form|forme non degeneri]] e la [[signature|segnatura]] (Capitolo 10), le complessificazioni (Capitolo 11) e la decomposizione di Jordan-Chevalley (Capitolo 5).

## Convenzioni

Ogni algebra di Lie e ogni modulo in questo capitolo hanno dimensione finita. Dalla Sezione 4.4 in poi, $k$ è un sottocampo di $\mathbb{C}$, come $\mathbb{Q}$, $\mathbb{R}$ o $\mathbb{C}$. Gli stessi teoremi valgono su ogni campo di caratteristica $0$, con una chiusura algebrica al posto di $\mathbb{C}$. Nelle Sezioni da 4.1 a 4.3 indichiamo il campo di volta in volta.
