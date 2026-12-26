---
title: Il gruppo di Weyl
source: content/A9-lie-algebras/08-weyl-group/index.md
source_hash: "49fb9d6b"
translator: agent
reviewed_by: ""
---

Il sistema di radici $A_2$ ha tre specchi, che dividono il piano in sei camere. Parti dalla camera colorata della @fig:wgrp-opening e usa le riflessioni nei tre specchi una dopo l'altra, quante volte vuoi. Quali camere puoi raggiungere, e in quanti modi? Raggiungi tutte e sei. I prodotti delle riflessioni sono solo sei applicazioni diverse del piano, una per ogni camera.

::: figure fig:wgrp-opening {fig=a9-wgrp-opening width=0.62}
L'esagono delle radici di $A_2$ con i suoi tre specchi, tratteggiati. La camera colorata $C$ è etichettata $e$. Ogni altra camera è $wC$ per una permutazione $w$ di tre lettere, e questa $w$ è la sua etichetta.
:::

Nel Capitolo 7 abbiamo trovato che $B_2$ ha $8$ camere, $G_2$ ne ha $12$ e $A_3$ ne ha $24$. In questo capitolo studiamo il gruppo generato dalle riflessioni di un sistema di radici. Dimostriamo che ha un elemento per ogni camera. Ne determiniamo l'ordine, un modo di misurare la lunghezza dei suoi elementi e un elenco di relazioni che lo determina.

## Obiettivi

Dopo questo capitolo saprai:

- calcolare nel gruppo di Weyl di un sistema di radici e descriverlo per i tipi $A_n$, $B_n$, $C_n$ e $D_n$;
- scrivere elementi come prodotti di riflessioni semplici e trovare la lunghezza di un elemento contando le radici;
- accorciare una parola che non ha lunghezza minima;
- dimostrare che il gruppo di Weyl agisce liberamente e transitivamente sulle camere;
- trovare il punto di un'orbita nella camera fondamentale chiusa e lo stabilizzatore di questo punto;
- trovare l'elemento più lungo e decidere se è $-1$;
- scrivere una presentazione del gruppo di Weyl e dimostrare che è quella giusta;
- calcolare l'ordine del gruppo di Weyl e il numero di Coxeter, anche per $F_4$, $E_6$, $E_7$ ed $E_8$.

## Prerequisiti

Dal Capitolo 7 servono gli assiomi di un [[root-system|sistema di radici]], le basi, le [[weyl-chamber|camere di Weyl]] e la @prop:rsys-add-simple. Da «Gruppi» servono i [[dihedral-group|gruppi diedrali]] e le permutazioni (Capitoli 1 e 4), e le [[group-action|azioni di gruppo]] con il teorema orbita-stabilizzatore (Capitolo 6). Servono anche le permutazioni segnate (Capitolo 7) e le [[group-presentation|presentazioni]] (Capitolo 11). Nelle dimostrazioni non compare alcuna algebra di Lie.

## Convenzioni

$\Phi$ è un sistema di radici nello spazio euclideo $E \neq 0$. Fissiamo una base $\Delta = \{\alpha_1, \dots, \alpha_\ell\}$ con le radici positive $\Phi^+$. La lettera $\ell$ è il rango e $N = \lvert\Phi^+\rvert$. La camera fondamentale è $C = C(\Delta)$. Come nel Capitolo 7, $\langle v, \alpha\rangle = 2(v, \alpha)/(\alpha, \alpha)$ è lineare in $v$, e $\alpha_1$ è la radice semplice corta di $G_2$.

Le applicazioni agiscono a sinistra. Quindi in un prodotto $s_1s_2$ la riflessione $s_2$ agisce per prima, e $s_1s_2v = s_1(s_2v)$. Moltiplichiamo le permutazioni nello stesso modo. L'applicazione identità è $e$, e $-1$ è l'applicazione $v \mapsto -v$.
