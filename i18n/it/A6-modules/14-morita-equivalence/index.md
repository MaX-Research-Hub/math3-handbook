---
title: Equivalenza di Morita
source: content/A6-modules/14-morita-equivalence/index.md
source_hash: "e687b640"
translator: agent
reviewed_by: ""
---

Un modulo su $M_2(k)$ è una coppia di vettori su $k$ con un'azione di matrici, e un modulo su $k$ è uno spazio vettoriale. Le due categorie di moduli sembrano uguali: sottomoduli, moduli semplici e moduli proiettivi corrispondono, mentre i moduli liberi no (@fig:mrt-opening). Gli anelli con la stessa categoria di moduli sono equivalenti secondo Morita, e il teorema di Morita li trova tutti a partire da un modulo, un progeneratore.

::: figure fig:mrt-opening {fig=a6-mrt-opening width=0.85}
L'equivalenza tra moduli su $k$ e moduli su $M_2(k)$. Uno spazio vettoriale $M$ va nel modulo delle colonne $M^2$, e un modulo $N$ ritorna in $E_{11}N$. Le righe mostrano $k$, $k^2$ e $k^3$ con le dimensioni delle loro immagini, $2$, $4$ e $6$.
:::

## Obiettivi

Dopo questo capitolo saprai:

- scrivere ogni modulo su $M_n(R)$ come $M^n$ per un $R$-modulo $M$, e far corrispondere i loro sottomoduli;
- stabilire quali proprietà dei moduli sono conservate da un'equivalenza, e dimostrare che la libertà non è una di queste;
- trovare progeneratori, idempotenti pieni e gli anelli angolari $eRe$;
- dimostrare il teorema di Morita per un progeneratore, ed elencare gli anelli equivalenti secondo Morita a un anello semisemplice;
- dimostrare che il centro e gli ideali sono invarianti di Morita, e trovare l'anello basico di un anello artiniano a sinistra.

## Prerequisiti

Servono gli idempotenti, i bimoduli e gli anelli degli endomorfismi del Capitolo 1 (@thm:lmod-end-of-r, @thm:lmod-end-free, @def:lmod-bimodule) e il lemma dei cinque del Capitolo 2 (@thm:exsq-five). Servono i [[projective-module|moduli proiettivi]] del Capitolo 3 (@prop:proj-columns), i [[tensor-product-modules|prodotti tensoriali]] e l'[[tensor-hom-adjunction|aggiunzione tensore-Hom]] dei Capitoli 5 e 6 (@thm:tnsm-right-exact, @thm:hadj-adjunction), e dai Capitoli da 9 a 13 il @thm:flen-krull-schmidt, il @thm:ssm-end-isotypic, il @thm:artw-matrix-simple, la @def:jrad-principal-indecomposable e la @def:csa-brauer-equivalence. Da F6 servono i funtori e gli isomorfismi naturali (@def:eqv-equivalence).
