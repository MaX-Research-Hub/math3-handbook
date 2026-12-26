---
title: Moduli di peso massimo
source: content/A9-lie-algebras/11-highest-weight-modules/index.md
source_hash: "27b8a856"
translator: agent
reviewed_by: ""
---

Il Capitolo 2 ha trovato un modulo irriducibile di $\mathfrak{sl}_2$ per ogni dimensione, e i suoi pesi formano una catena. Per un'algebra più grande i pesi sono punti in uno spazio di dimensione superiore. La @fig:hwm-opening mostra i pesi di due moduli di $\mathfrak{sl}_3$.

::: figure fig:hwm-opening {fig=a9-hwm-opening width=0.95}
I pesi di $\mathbb{C}^3$ a sinistra e quelli del suo duale a destra, per $\mathfrak{sl}_3$. Ogni insieme è l'insieme dei vertici di un triangolo, e i triangoli sono opposti. L'anello contrassegna il peso per cui il vettore è annullato da $E_{12}$, $E_{23}$ e $E_{13}$.
:::

Ogni modulo ha un peso che è il più alto rispetto a un ordine opportuno. Questo capitolo dimostra che il peso massimo determina un modulo irriducibile, e che ogni funzione lineare sulla sottoalgebra di Cartan è il peso massimo di uno. La dimensione è finita esattamente quando il peso massimo assume valori interi $\geq 0$ sulle coradici semplici. Costruiamo tutti questi moduli come quozienti di moduli dell'algebra inviluppante. I moduli dell'algebra inviluppante hanno tutti dimensione infinita.

## Obiettivi

Dopo questo capitolo saprai:

- calcolare con il reticolo dei pesi, i pesi fondamentali e le orbite del gruppo di Weyl;
- trovare i vettori di peso massimo di un modulo e i sottomoduli che generano;
- descrivere i pesi di un modulo di peso massimo, e dimostrare che esso ha un quoziente irriducibile;
- costruire il modulo di Verma di un peso e trovare una base e le molteplicità;
- dimostrare che i moduli irriducibili di dimensione finita appartengono ai pesi dominanti;
- trovare i pesi di $L(\lambda)$ e del suo duale, per $\mathfrak{sl}_n$ e in rango due;
- trovare tutti i sottomoduli dei moduli di Verma di $\mathfrak{sl}_2$, ed enunciare quali applicazioni esistono tra moduli di Verma.

## Prerequisiti

Dal Capitolo 2 servono i moduli irriducibili $V(m)$ di $\mathfrak{sl}_2$, i [[primitive-vector|vettori primitivi]] e le formule @eq:sltw-action. Dal Capitolo 5 serve il teorema di Weyl (@thm:ssla-weyl). Il Capitolo 6 dà la [[cartan-subalgebra|sottoalgebra di Cartan]] $H$, gli [[weight-space|spazi di peso]], la [[root-space-decomposition|decomposizione in spazi delle radici]] e le [[coroot|coradici]]. Il Capitolo 7 dà le radici semplici, le radici positive e il reticolo delle radici $Q$, e il Capitolo 8 dà il [[weyl-group|gruppo di Weyl]] $W$ e le sue orbite. Dal Capitolo 10 servono l'[[universal-enveloping-algebra|algebra inviluppante universale]] e il [[pbw-theorem|teorema PBW]]. Da «Moduli» servono i [[tensor-product|prodotti tensoriali]] su un anello non necessariamente commutativo, e da «Algebra lineare avanzata» le potenze esterne.

## Convenzioni

Tutti gli spazi vettoriali sono su $\mathbb{C}$. La lettera $\mathfrak{g}$ è una [[semisimple-lie-algebra|algebra di Lie semisemplice]] di dimensione finita, e $\mathfrak{g} \neq 0$. Fissiamo una sottoalgebra di Cartan $H$ con le radici $\Phi \subseteq H^*$ e gli spazi delle radici $L_\alpha$. La coradice di una radice $\alpha$ è $h_\alpha \in H$. Fissiamo una base $\Delta = \{\alpha_1, \dots, \alpha_\ell\}$ di $\Phi$ (@def:rsys-base), con l'insieme $\Phi^+$ delle radici positive (@def:rsys-positive). Per $\mathfrak{sl}_n$, $H$ è l'insieme delle matrici diagonali di traccia $0$, e $\varepsilon_i$ dà l'$i$-esimo elemento diagonale. Lì $\alpha_i = \varepsilon_i - \varepsilon_{i+1}$, e le radici positive sono le $\varepsilon_i - \varepsilon_j$ con $i < j$.

I moduli possono avere dimensione infinita. Per un $\mathfrak{g}$-modulo $V$ e $\mu \in H^*$ poniamo $V_\mu = \{v \in V : hv = \mu(h)v \text{ per ogni } h \in H\}$. Chiamiamo $\mu$ un peso di $V$ se $V_\mu \neq 0$, e $\dim V_\mu$ è la sua molteplicità.
