---
title: Coomologia di de Rham
source: content/G4-manifolds/10-de-rham/index.md
source_hash: "4af1fa8d"
translator: agent
reviewed_by: ""
---

Una forma chiusa che non è esatta rivela un buco. La forma angolare sulla circonferenza, le forme $d\theta$ e $d\varphi$ sul toro e la forma d'area sulla sfera sono chiuse. Il teorema di Stokes mostra che nessuna di esse è esatta, poiché ognuna ha integrale non nullo su una curva o su una superficie chiusa. La coomologia di de Rham è lo spazio vettoriale delle forme chiuse modulo le forme esatte. Le sue dimensioni, i numeri di Betti, contano i buchi di ogni dimensione. La @fig:drc-opening mostra i tre esempi.

::: figure fig:drc-opening {fig=g4-drc-opening width=1.0}
Forme chiuse non esatte. (a) La circonferenza con la forma angolare $d\theta$, disegnata con tacche di angolo uguale, e il suo integrale $2\pi$. (b) Il toro con i suoi due lacci $a$ e $b$. Le forme $d\theta$ e $d\varphi$ hanno integrali $2\pi$ e $0$ su $a$, e $0$ e $2\pi$ su $b$. (c) La sfera con il flusso uscente del campo che varia come l'inverso del quadrato della distanza, la cui $2$-forma ha integrale $4\pi$ su ogni sfera centrata nell'origine.
:::

La Sezione 10.1 definisce i gruppi di de Rham, le applicazioni indotte e il prodotto delle classi, e calcola la circonferenza. La Sezione 10.2 dimostra che applicazioni omotope inducono le stesse applicazioni, con un operatore di omotopia, e deduce il lemma di Poincaré. La Sezione 10.3 costruisce la successione di Mayer-Vietoris per l'unione di due insiemi aperti, e calcola la sua applicazione di connessione per la circonferenza. La Sezione 10.4 calcola le sfere e il toro e definisce i numeri di Betti e la caratteristica di Eulero.

La Sezione 10.5 calcola gli spazi proiettivi a partire dalla sfera e mostra che il grado massimo rivela l'orientabilità. La Sezione 10.6 definisce il grado di un'applicazione con l'integrale, dimostra che conta le controimmagini con i segni, e deduce il teorema della palla pelosa e il teorema fondamentale dell'algebra. La Sezione 10.7 enuncia il teorema di de Rham, che identifica i gruppi di de Rham con la coomologia singolare su $\mathbb{R}$, e la dualità di Poincaré. La Sezione 10.8 dimostra che la caratteristica di Eulero $V - E + F$ di G3 è la somma alternata dei numeri di Betti, e legge il teorema di Gauss-Bonnet come identità tra classi.

## Obiettivi

Dopo questo capitolo potrai:

- calcolare i gruppi di de Rham con il lemma di Poincaré, l'invarianza per omotopia e la successione di Mayer-Vietoris;
- trovare i gruppi di de Rham di sfere, tori, superfici, spazi proiettivi e insiemi aperti con buchi;
- decidere se una forma chiusa è esatta, con i suoi integrali su curve e superfici chiuse;
- calcolare il grado di un'applicazione con l'integrale e contando le controimmagini con i segni;
- dimostrare il teorema della palla pelosa e il teorema fondamentale dell'algebra con il grado;
- enunciare il teorema di de Rham e la dualità di Poincaré, e usarli per verificare i numeri di Betti;
- calcolare i numeri di Betti di superfici triangolate dalle matrici di bordo, e i gradi di applicazioni di $S^2$, al computer.

## Prerequisiti

Capitolo 8: forme chiuse ed esatte, il pullback e la formula di Cartan. Capitolo 9: orientamenti, integrazione e teorema di Stokes. Capitolo 4: partizioni dell'unità, omotopie lisce, teorema di Sard e grado modulo $2$. Da A2, spazi quoziente e successioni esatte. Da N2, il lemma di Poincaré e l'integrazione su catene di cubi. Da G3, la caratteristica di Eulero e il teorema di Gauss-Bonnet, per la @sec:drc-link-g3.
