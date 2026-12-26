---
title: Quozienti
source: content/A2-advanced-linear-algebra/02-quotients/index.md
source_hash: "b7e102a4"
translator: agent
reviewed_by: ""
---

Sia $W$ una retta per l'origine nel piano. Le rette parallele a $W$ ricoprono il piano, e ogni punto appartiene esattamente a una di esse. La @fig:quo-opening ne disegna cinque. Una seconda retta $L$ per l'origine, diversa da $W$, interseca ogni retta parallela in esattamente un punto. Quindi le rette parallele corrispondono ai punti di $L$, e l'insieme delle rette parallele è, in un senso preciso, una retta. Questo capitolo rende preciso tale senso. Le rette parallele sono le classi laterali di $W$, formano uno spazio vettoriale $V/W$, e la corrispondenza con $L$ è un isomorfismo.

::: figure fig:quo-opening {fig=a2-quo-opening width=0.85}
Il piano suddiviso nelle rette parallele a $W$, il sottospazio generato da $(2, 1)$. Ogni retta parallela è una classe laterale $v + W$. La retta verticale $L$ interseca ogni classe laterale una volta. I punti $v$ e $v'$ appartengono alla stessa classe laterale, quindi $v + W$ e $v' + W$ sono due nomi di un unico elemento di $\mathbb{R}^2/W$.
:::

Un quoziente dimentica la parte di un vettore che sta in $W$. È lo strumento per enunciati della forma «$T$ è iniettiva quando si ignora il suo nucleo», e fornisce una dimostrazione unica delle formule di dimensione di A1. Non richiede nemmeno una scelta: un complemento di $W$, che A1 e il Capitolo 1 hanno usato allo stesso scopo, va scelto, mentre $V/W$ dipende solo da $V$ e $W$. Ecco perché i quozienti, e non i complementi, si estendono ad anelli, gruppi e moduli nei volumi successivi.

Il capitolo definisce le classi laterali e lo spazio quoziente, dimostra la proprietà universale e i tre teoremi di isomorfismo, e misura la grandezza di $W$ dentro $V$ tramite la sua codimensione. Si conclude con le successioni esatte, un modo compatto di scrivere le formule di dimensione.

## Obiettivi

Dopo questo capitolo saprai:

- stabilire quando due classi laterali $u + W$ e $v + W$ sono uguali, e descrivere le classi laterali di rette e piani;
- definire lo spazio quoziente $V/W$ e l'applicazione quoziente, e dimostrare che le operazioni sulle classi laterali sono ben definite;
- calcolare in $F^n/W$ con una forma normale per ogni classe laterale;
- usare la proprietà universale per definire applicazioni su $V/W$, e dimostrare il primo, il secondo e il terzo teorema di isomorfismo;
- determinare la codimensione di un sottospazio, anche in dimensione infinita;
- verificare che una successione di applicazioni lineari sia esatta, e usare le successioni esatte per contare le dimensioni.

## Prerequisiti

Da A1 servono i [[subspace|sottospazi]], le [[subspace-sum|somme di sottospazi]] (Capitolo 4), le [[basis|basi]] e la [[dimension|dimensione]] (Capitolo 5), e i [[kernel|nuclei]], le [[image|immagini]] e il teorema del rango (Capitolo 6). Da F1 servono le [[equivalence-relation>|relazioni di equivalenza]] e gli [[quotient-set>|insiemi quoziente]] (Capitolo 6). Dal Capitolo 1 servono le basi di spazi a dimensione infinita e lo [[hom-space|spazio delle applicazioni lineari]].
