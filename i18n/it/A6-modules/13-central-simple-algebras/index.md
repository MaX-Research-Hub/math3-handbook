---
title: Algebre centrali semplici e gruppo di Brauer
source: content/A6-modules/13-central-simple-algebras/index.md
source_hash: "e5d70537"
translator: agent
reviewed_by: ""
---

Su $\mathbb{R}$ le algebre centrali semplici sono $M_n(\mathbb{R})$ e $M_n(\mathbb{H})$. A meno della dimensione delle matrici ce ne sono due, $\mathbb{R}$ e $\mathbb{H}$, e il prodotto tensoriale le moltiplica come nel gruppo $\mathbb{Z}/2$, con $\mathbb{H} \otimes_{\mathbb{R}} \mathbb{H} \cong M_4(\mathbb{R})$ (@fig:csa-opening). Questo capitolo costruisce quel gruppo, il gruppo di Brauer, per ogni campo; gli strumenti sono i teoremi di Skolem-Noether e del doppio centralizzatore. Si comincia con le algebre di quaternioni $(a, b)_k$.

::: figure fig:csa-opening {fig=a6-csa-opening width=0.8}
Il gruppo di Brauer di $\mathbb{R}$. Ogni punto è una classe di algebre centrali semplici: $[\mathbb{R}]$ contiene gli anelli $M_n(\mathbb{R})$, e $[\mathbb{H}]$ contiene gli anelli $M_n(\mathbb{H})$. La tabella dà il prodotto $[A][B] = [A \otimes_{\mathbb{R}} B]$.
:::

## Obiettivi

Dopo questo capitolo saprai:

- calcolare in un'algebra di quaternioni e stabilire se è un anello a divisione o $M_2(k)$;
- dimostrare che ogni automorfismo di un'algebra centrale semplice è interno, e scrivere gli automorfismi di $\mathbb{H}$ come rotazioni;
- trovare centralizzatori e sottocampi massimali con il teorema del doppio centralizzatore;
- calcolare nel gruppo di Brauer e determinare $\operatorname{Br}(\mathbb{R})$, $\operatorname{Br}(\mathbb{C})$ e $\operatorname{Br}(\mathbb{F}_q)$;
- dimostrare che un anello a divisione finito è un campo, e spezzare un'algebra di quaternioni su $\mathbb{F}_p$ con un algoritmo.

## Prerequisiti

Servono gli [[simple-ring|anelli semplici]] e il teorema di Wedderburn del Capitolo 11 (@def:artw-simple-ring, @thm:artw-matrix-simple, @thm:artw-wedderburn, @cor:artw-closed), il [[tensor-product-algebras|prodotto tensoriale di algebre]] del Capitolo 5 (@thm:tnsm-algebra, @thm:tnsm-free) e le [[clifford-algebra|algebre di Clifford]] del Capitolo 8 (@def:talg-clifford-algebra). Da A4 servono i quaternioni (@sec:rng-examples), e da A3 l'[[class-equation|equazione delle classi]] (@thm:act-class-equation). La Sezione 13.2 usa una chiusura algebrica di $k$, da A5 (@thm:aclo-existence).
