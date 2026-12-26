---
title: Anelli artiniani e teorema di Artin-Wedderburn
source: content/A6-modules/11-artin-wedderburn/index.md
source_hash: "799ff144"
translator: agent
reviewed_by: ""
---

L'algebra di gruppo $\mathbb{C}[S_3]$ ha dimensione $6$. Ogni elemento $x$ agisce su $\mathbb{C}[S_3]$ per moltiplicazione a sinistra e in una buona base la matrice di questa azione si spezza in blocchi di dimensioni $1$, $1$, $2$ e $2$ (@fig:artw-opening). I due blocchi di dimensione $2$ sono uguali. Quindi $x$ è determinato da due numeri e una matrice $2 \times 2$, e $\mathbb{C}[S_3] \cong \mathbb{C} \times \mathbb{C} \times M_2(\mathbb{C})$. Le dimensioni si sommano come $6 = 1^2 + 1^2 + 2^2$. In questo capitolo dimostriamo che ogni anello semisemplice ha questa forma: è un prodotto finito di anelli di matrici su anelli a divisione. Questo è il teorema di Artin-Wedderburn. Rende gli anelli semisemplici del Capitolo 10 concreti quanto le matrici.

::: figure fig:artw-opening {fig=a6-artw-opening width=0.9}
La matrice della moltiplicazione a sinistra per $x \in \mathbb{C}[S_3]$ in una base adattata ai tre idempotenti centrali. I blocchi sono $\varepsilon(x)$, $\operatorname{sgn}(x)$ e due copie della matrice $\rho(x)$, di tipo $2 \times 2$. Tutti gli altri elementi sono $0$.
:::

## Obiettivi

Dopo questo capitolo saprai:

- determinare gli ideali sinistri e bilateri di un anello di matrici, e stabilire se un anello è semplice;
- dimostrare che un anello semplice artiniano a sinistra è un anello di matrici su un anello a divisione, in due modi;
- scrivere un anello semisemplice come prodotto di anelli di matrici, e ricavarne i moduli semplici;
- stabilire se un anello artiniano a sinistra è semisemplice a partire dai suoi ideali sinistri nilpotenti;
- scomporre a mano $\mathbb{Q}[C_n]$, $\mathbb{R}[C_n]$, $\mathbb{C}[S_3]$ e $\mathbb{R}[Q_8]$, e usare $|G| = \sum n_i^2$;
- scrivere un anello commutativo semisemplice, come $k[x]/(f)$, come prodotto di campi.

## Prerequisiti

Servono i moduli e gli anelli semisemplici del Capitolo 10: i [[simple-module|moduli semplici]] e il lemma di Schur (@def:ssm-simple-module, @thm:ssm-schur), gli endomorfismi di un modulo semisemplice (@thm:ssm-end-isotypic) e gli [[semisimple-ring|anelli semisemplici]] (@def:ssm-semisimple-ring, @cor:ssm-ring-finite). Servono anche i [[artinian-module|moduli artiniani]] e gli anelli artiniani (@def:flen-artinian-module, @def:flen-left-artinian) del Capitolo 9, e l'[[opposite-ring|anello opposto]] con il @thm:lmod-end-of-r del Capitolo 1. Gli esempi usano le [[group-algebra|algebre di gruppo]] (@def:lmod-group-algebra), l'[[weyl-algebra|algebra di Weyl]] (@def:lmod-weyl-algebra), il [[quaternion-group|gruppo dei quaternioni]] (@def:cos-quaternion), le [[conjugacy-class|classi di coniugio]] (@def:act-conjugacy-class) e il teorema cinese dei resti (@thm:rcrt-crt).
