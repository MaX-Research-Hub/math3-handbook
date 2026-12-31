---
title: Prodotti cup
source: content/G5-algebraic-topology/10-cup-products/index.md
source_hash: "4280943f"
translator: agent
reviewed_by: ""
---

Le cocatene sono funzioni, e questo capitolo le moltiplica. Il prodotto rende la coomologia di uno spazio un anello, che può distinguere spazi con gli stessi gruppi. Sul toro il prodotto di due classi di grado $1$ conta i punti dove due curve si incontrano, e sul wedge $S^1 \vee S^1 \vee S^2$ tutti questi prodotti si annullano (@fig:cup-opening).

::: figure fig:cup-opening {fig=g5-cup-opening width=0.9}
(a) Il toro $T^2$ con le curve $a$ e $b$, che si incontrano in un punto. (b) Il wedge $W = S^1 \vee S^1 \vee S^2$ di due circonferenze e una sfera, con le circonferenze $a$ e $b$. Tutti e due gli spazi hanno una $0$-cella, due $1$-celle e una $2$-cella, e gli stessi gruppi di omologia e coomologia.
:::

La Sezione 10.1 enuncia la domanda. La Sezione 10.2 definisce il prodotto cup con la faccia anteriore e la faccia posteriore di un simplesso, e ne dimostra le regole. La Sezione 10.3 calcola gli anelli delle superfici, di $\mathbb{R}P^2$ e delle somme wedge. La Sezione 10.4 dimostra la formula di Künneth per i prodotti. La Sezione 10.5 trova gli anelli degli spazi proiettivi. La Sezione 10.6 usa l'anello di $\mathbb{R}P^n$ per dimostrare il teorema di Borsuk-Ulam, e la Sezione 10.7 definisce l'invariante di Hopf.

## Obiettivi

Dopo questo capitolo potrai:

- calcolare prodotti cup di cocatene su un complesso Delta, a mano e con il pacchetto Go `cup`;
- trovare gli anelli del toro, delle superfici $M_g$, di $\mathbb{R}P^2$ e della bottiglia di Klein, e delle somme wedge;
- usare la commutatività graduata e la naturalità per dimostrare che due spazi con gli stessi gruppi non sono omotopicamente equivalenti;
- calcolare l'anello di un prodotto di spazi con la formula di Künneth, come l'anello di $T^n$;
- dimostrare che gli anelli di $\mathbb{R}P^n$ e $\mathbb{C}P^n$ sono anelli di polinomi troncati;
- dimostrare il teorema di Borsuk-Ulam e il teorema del panino con il prosciutto;
- calcolare l'invariante di Hopf dell'applicazione di Hopf $S^3 \to S^2$.

## Prerequisiti

Dal Capitolo 9 servono le cocatene e la coomologia (@def:coh-cohomology, @thm:coh-cohomology-axioms) e il caso libero (@prop:coh-free-case, @cor:coh-quasi-iso). Servono anche la coomologia dei complessi Delta e dei complessi CW (@prop:coh-cellular), e i gruppi di $\mathbb{R}P^n$ (@prop:coh-rpn). Dal Capitolo 8 serve l'omologia cellulare delle superfici e di $\mathbb{C}P^n$ (@prop:cell-surfaces, @prop:cell-cpn). Dal Capitolo 7 servono le catene piccole (@prop:exc-small-chains), le coppie buone (@prop:exc-good-pair-quotient) e l'omologia di un wedge (@eq:exc-wedge). Dal Capitolo 6 servono i complessi Delta (@def:shom-delta-complex) e il complesso Delta del toro (@prop:shom-torus). Dal Capitolo 5 servono le celle degli spazi proiettivi (@prop:cw-projective), e dal Capitolo 4 i fogli di un rivestimento (@prop:covr-sheets). Da A2 serve l'algebra esterna (@def:wedge-exterior-algebra).
