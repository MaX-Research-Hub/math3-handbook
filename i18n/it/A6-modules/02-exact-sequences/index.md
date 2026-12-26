---
title: Successioni esatte e lemma del serpente
source: content/A6-modules/02-exact-sequences/index.md
source_hash: "1ec5ac32"
translator: agent
reviewed_by: ""
---

Prendiamo due successioni esatte brevi di moduli, una sopra l'altra, e tre applicazioni dalla prima alla seconda. Ogni applicazione ha un nucleo e un conucleo, sei moduli in tutto. Il lemma del serpente li unisce in un'unica successione esatta, e l'anello di congiunzione al centro è un'applicazione da un nucleo a destra a un conucleo a sinistra. La @fig:exsq-opening traccia il percorso di questa applicazione nel diagramma, che al lemma dà il nome.

::: figure fig:exsq-opening {fig=a6-exsq-opening width=0.95}
Il lemma del serpente. Due successioni esatte brevi $0 \to A \to B \to C \to 0$ e $0 \to A' \to B' \to C' \to 0$ sono collegate dalle applicazioni $a$, $b$ e $c$. Al di sopra di esse si trovano i nuclei di tali applicazioni e al di sotto i conuclei. L'applicazione di connessione $\delta$ parte da $\ker c$ e attraversa il diagramma fino a $\operatorname{coker} a$.
:::

In A2 e A4 le successioni esatte sono state usate per affermare che un modulo è costruito a partire da un sottomodulo e da un quoziente. In questo capitolo le rendiamo uno strumento per le dimostrazioni. Un inseguimento nel diagramma segue un elemento attraverso un diagramma, un passo alla volta, e dimostra il lemma dei cinque e il lemma del serpente. Poi il lemma del serpente si mette all'opera: fornisce l'indice di un'applicazione composta e trasforma una successione esatta breve di complessi in una successione esatta lunga di omologia. Nel mezzo, il capitolo si chiede quando una successione esatta breve si spezza e in quanti modi un modulo può essere costruito a partire da due moduli dati. Il pacchetto Go del capitolo calcola l'omologia di un complesso di $\mathbb{Z}$-moduli liberi a partire dalle forme normali di Smith, e i sei termini di un serpente per gruppi abeliani finiti.

## Obiettivi

Dopo questo capitolo saprai:

- verificare che una successione di moduli è esatta, trovare il nucleo e il conucleo di un'applicazione e disegnare un diagramma commutativo per un problema;
- dimostrare il lemma dei cinque e il lemma del serpente mediante un inseguimento nel diagramma e calcolare l'omomorfismo di connessione in esempi;
- stabilire se una successione esatta breve si spezza e dimostrare che ogni successione esatta breve su un anello a divisione si spezza;
- elencare le estensioni di $\mathbb{Z}/p$ per $\mathbb{Z}/p$ a meno di equivalenza e distinguere estensioni equivalenti da termini centrali isomorfi;
- calcolare l'indice di un'applicazione con nucleo e conucleo finiti e dimostrare che l'indice di una composizione è il prodotto degli indici;
- calcolare l'omologia di un piccolo complesso di $\mathbb{Z}$-moduli liberi e usare la successione esatta lunga di omologia.

## Prerequisiti

Da A4, Capitolo 8 servono i [[module|moduli]], i [[quotient-module|moduli quoziente]], i teoremi di isomorfismo (@thm:modh-isomorphism-theorems), le [[short-exact-sequence|successioni esatte brevi]] e il lemma di spezzamento (@thm:modh-split). Da A4, Capitolo 9 serve la forma normale di Smith di una matrice a coefficienti interi (@thm:snf-smith). Da A2, Capitolo 2 servono le [[exact-sequence|successioni esatte]] di spazi vettoriali. Dal Capitolo 1 servono i moduli sinistri su un anello qualsiasi.
