---
title: Spazi simmetrici
source: content/G8-riemannian-geometry/11-symmetric-spaces/index.md
source_hash: "0978602a"
translator: agent
reviewed_by: ""
---

Prendi un punto $p$ di una superficie e capovolgi ogni geodetica per $p$: $\exp_p(v) \mapsto \exp_p(-v)$. Su un ellissoide questa applicazione cambia le distanze vicino alla maggior parte dei punti $p$. Sulla sfera, sul piano e sul piano iperbolico è un'isometria per ogni $p$, come mostra la @fig:rsym-opening. Uno spazio simmetrico è una varietà riemanniana con questa proprietà. Il tensore di curvatura ha il segno $R(X, Y)Z = \nabla_X \nabla_Y Z - \nabla_Y \nabla_X Z - \nabla_{[X, Y]} Z$, quindi le sfere hanno $K > 0$.

::: figure fig:rsym-opening {fig=g8-rsym-opening width=1.0}
La simmetria in $p$ manda ogni bandierina nell'altra: (a) sulla sfera $S^2$, vista dall'esterno, (b) nel piano, (c) nel modello del disco del piano iperbolico. Ogni geodetica blu per $p$ va in se stessa con gli estremi scambiati.
:::

La condizione sembra riguardare solo le distanze. Contiene però molta algebra. Le simmetrie generano un gruppo che porta ogni punto in ogni altro punto, e il tensore di curvatura non cambia con il trasporto parallelo. Quindi lo spazio tangente in un punto, con un tensore, determina lo spazio a meno di rivestimenti. Lo spazio è un quoziente $G/K$ di gruppi di Lie, e $R(X, Y)Z = -[[X, Y], Z]$ è un commutatore di matrici.

Le Sezioni 11.2 e 11.3 restano nella geometria riemanniana. Le Sezioni 11.4 e 11.5 passano alle coppie di gruppi e calcolano la curvatura con i commutatori. La Sezione 11.6 scompone uno spazio simmetrico semplicemente connesso in uno spazio piatto, uno compatto e uno con curvatura $\le 0$, e mette in relazione gli ultimi due tipi con una dualità. La Sezione 11.7 studia le matrici definite positive. La Sezione 11.8 trova i sottospazi piatti. La Sezione 11.9 ha due usi: i gruppi compatti massimali di matrici, e una media di matrici definite positive.

## Obiettivi

Dopo questo capitolo potrai:

- decidere se una data varietà riemanniana è simmetrica, e spostarti lungo le sue geodetiche con isometrie;
- dimostrare che una varietà è localmente simmetrica esattamente quando $\nabla R = 0$;
- costruire uno spazio simmetrico a partire da un gruppo di Lie con un'involuzione, e calcolare la sua curvatura con i commutatori;
- distinguere il tipo compatto da quello non compatto, e passare dall'uno all'altro;
- calcolare distanze, geodetiche e medie di matrici definite positive;
- trovare i sottospazi piatti massimali di uno spazio simmetrico, e il suo rango;
- dimostrare che ogni sottogruppo compatto di $\mathrm{SL}(n, \mathbb{R})$ è coniugato a un sottogruppo di $\mathrm{SO}(n)$.

## Prerequisiti

Capitolo 1 di questo libro: gli spazi modello, $\mathbb{C}P^n$, e le metriche biinvarianti. Capitolo 2: trasporto parallelo e campi di Killing. Capitolo 3: rigidità delle isometrie, palle normali e sottovarietà totalmente geodetiche. Capitolo 4: il tensore di curvatura, la curvatura sezionale e di Ricci, e le equazioni di Gauss e Codazzi. Capitolo 5: campi di Jacobi e il teorema locale di Cartan. Capitolo 6: varietà complete e isometrie locali. Sezione 7.6: il teorema di Bonnet-Myers. Capitolo 8: varietà di Hadamard e il teorema del punto fisso di Cartan. Da G4: gruppi di Lie, la loro applicazione esponenziale, e spazi omogenei. Da G5: rivestimenti.
