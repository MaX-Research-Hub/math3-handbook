---
title: Forme armoniche e decomposizione di Hodge su una superficie
source: content/G6-riemann-surfaces/04-hodge-decomposition/index.md
source_hash: "2cf53275"
translator: agent
reviewed_by: ""
---

Una superficie di Riemann compatta non ha funzioni olomorfe se non le costanti, e finora niente mostra che ne abbia una meromorfa non costante. Le superfici dei Capitoli 1 e 2 avevano già delle funzioni, poiché equazioni o applicazioni in $\mathbb{P}^1$ le definivano. Una superficie incollata a pezzi del piano ha solo le sue carte (@fig:hodg-opening). Questo capitolo dimostra che ogni superficie di Riemann compatta ammette funzioni meromorfe non costanti. Il metodo consiste nel cercare una funzione di energia minima, come in fisica. La ricerca ha luogo in uno spazio con prodotto scalare completo di $1$-forme, dove l'energia minima è la distanza da un sottospazio chiuso.

::: figure fig:hodg-opening {fig=g6-hodg-opening width=0.62}
Una superficie di genere $2$: una L con ogni coppia di lati opposti, contrassegnati dalla stessa lettera, incollata mediante una traslazione. Le curve sono curve di livello di una funzione $u$ che è armonica lontano dal punto $p$ e si comporta come $\operatorname{Re}(1/z)$ in $p$. Attraversano ogni lato incollato e proseguono nel punto corrispondente dell'altro lato. Nessuna formula definisce $u$. Il @thm:hodg-singularities dimostra che esiste.
:::

La Sezione 4.1 presenta il problema, e la Sezione 4.2 definisce i differenziali armonici. Le Sezioni 4.3 e 4.4 costruiscono gli strumenti analitici: la proiezione ortogonale e il lemma di Weyl, che trasforma un elemento di un completamento astratto in una forma liscia. La Sezione 4.5 dimostra la decomposizione di Hodge e trova che $\dim \Omega(X) = g$. Le Sezioni 4.6 e 4.7 costruiscono differenziali con poli e poi funzioni. La Sezione 4.8 collega il capitolo a N7.

## Obiettivi

Dopo questo capitolo potrai:

- riconoscere un differenziale armonico e scomporlo in una parte olomorfa e una antiolomorfa;
- dimostrare il teorema di proiezione in uno spazio con prodotto scalare completo e usarlo sulle $1$-forme;
- dimostrare il lemma di Weyl con medie su dischi piccoli;
- scomporre una $1$-forma liscia su una superficie compatta come armonica più $df$ più $\star dg$, e trovare la forma armonica di una classe di coomologia;
- costruire differenziali della seconda e del terzo tipo, e funzioni meromorfe con un polo di ordine al più $g + 1$;
- risolvere un problema di Dirichlet discreto e contare le forme armoniche discrete con il pacchetto Go `harmonic`.

## Prerequisiti

Dal Capitolo 1 servono le superfici di Riemann (@def:rsurf-riemann-surface), il genere (@def:rsurf-genus) e le funzioni meromorfe (@def:rsurf-meromorphic). Dal Capitolo 3 servono i tipi di una $1$-forma (@def:sdf-type), gli operatori $\partial$ e $\bar\partial$ (@def:sdf-dolbeault), e i differenziali olomorfi e meromorfi (@def:sdf-holomorphic-differential, @def:sdf-meromorphic-differential) con i loro residui e periodi (@def:sdf-residue, @def:sdf-period). Servono inoltre l'operatore stella (@def:sdf-star) e il prodotto scalare delle $1$-forme a supporto compatto (@def:sdf-inner-product). Da G4 servono il teorema di Stokes (@thm:stk-stokes), le partizioni dell'unità (@thm:pou-partition-exists, @prop:pou-cutoff) e i gruppi di de Rham (@def:drc-de-rham-group, @thm:drc-de-rham). Da N3 serve il completamento di uno spazio metrico (@def:cmpl-completion), e da N5 le funzioni armoniche (@thm:harm-mean-value, @thm:harm-maximum, @thm:harm-dirichlet-disc). Non si usa alcuna teoria della misura.
