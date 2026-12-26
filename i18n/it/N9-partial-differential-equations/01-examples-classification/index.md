---
title: "Esempi e classificazione"
source: content/N9-partial-differential-equations/01-examples-classification/index.md
source_hash: "098a7372"
translator: agent
reviewed_by: ""
---

Una sottile barra di metallo occupa l'intervallo $[0, \pi]$, e i suoi due estremi restano a temperatura $0$. Che cosa devi sapere adesso per conoscere la temperatura in un istante successivo? La @fig:pcl-opening mostra tre barre con temperature diverse all'inizio. L'equazione del calore è la stessa per tutte e tre, e non determina la temperatura finché non conosci la temperatura iniziale.

::: figure fig:pcl-opening {fig=n9-pcl-opening width=0.95}
Tre temperature di una barra con gli estremi mantenuti a $0$. (a) Al tempo $t = 0$: $\sin x$, $\sin x + \frac12 \sin 3x$ e $\sin x - \frac12 \sin 2x$. (b) Le stesse barre per $t = 0.4$, quando l'equazione è $u_t = u_{xx}$. La parte $\sin 3x$ è quasi scomparsa, e la parte $\sin 2x$ è piccola.
:::

Un'equazione alle derivate parziali è una relazione tra una funzione di più variabili e le sue derivate parziali. Per un'equazione ordinaria di ordine $m$, il valore e le $m - 1$ derivate in un punto individuano una sola soluzione. Per un'equazione alle derivate parziali i dati giusti dipendono dall'equazione: possono stare su tutto il bordo, o in un istante, o su entrambi. Con dati sbagliati un piccolo errore può crescere senza limite.

Questo capitolo classifica le equazioni del libro secondo l'algebra delle loro derivate di ordine più alto. Per ogni tipo ci chiediamo quali dati danno una e una sola soluzione, che varia poco quando i dati variano poco.

## Obiettivi

Dopo questo capitolo potrai:

- determinare l'ordine di un'equazione e la sua classe;
- ricavare le equazioni del trasporto, del calore, delle onde e di Laplace da una legge di bilancio;
- determinare il tipo di un'equazione del secondo ordine e ridurla a forma canonica in due variabili;
- calcolare un simbolo principale e le sue superfici caratteristiche;
- dimostrare che il problema di Cauchy per l'equazione di Laplace non è ben posto;
- dimostrare il teorema di Cauchy-Kovalevskaya per sistemi lineari, con l'intervallo di tempo dato dalla dimostrazione;
- spiegare perché l'equazione del calore con dati analitici può avere una serie di potenze divergente.

## Prerequisiti

Da N2 ti servono il teorema di Schwarz (@thm:schwarz), la regola della catena (@thm:chain-rule-rn), il teorema della funzione inversa (@thm:inverse-function) e il teorema della divergenza (@thm:gauss-general). Da N4 ti servono il teorema di esistenza per le equazioni ordinarie e la dipendenza regolare dal dato iniziale (@thm:exu-picard-lindelof, @cor:dep-ck). Da N5 ti servono le stime di Cauchy e le serie di funzioni olomorfe (@thm:cif-estimates, @cor:cif-series). La Sezione 1.4 usa il teorema spettrale e il teorema d'inerzia di Sylvester (@thm:spectral-real, @thm:form-sylvester). La Sezione 1.5 usa l'equazione del calore sulla circonferenza di N8 (@thm:fwrk-heat), e un esercizio usa il principio di riflessione di N5 (@thm:harm-schwarz-reflection).

Gli indici inferiori denotano derivate parziali: $u_t = \partial u/\partial t$ e $u_{xy} = \partial^2 u / \partial y \, \partial x$. Per $x \in \mathbb{R}^n$ il gradiente $\nabla u$ e il [[laplacian|laplaciano]] $\Delta u = \sum_j u_{x_j x_j}$ usano solo le variabili dello spazio. $U$ è un aperto in $\mathbb{R}^n$.
