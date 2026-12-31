---
title: Varietà lisce
source: content/G4-manifolds/01-smooth-manifolds/index.md
source_hash: "87cbc326"
translator: agent
reviewed_by: ""
---

I quattro spazi della @fig:smf-opening sono gli spazi di prova di questo libro. La sfera $S^2$ e il toro $T^2$ stanno in $\mathbb{R}^3$ e possiamo vederli. Gli altri due sono più difficili da vedere. Il piano proiettivo reale $\mathbb{R}P^2$ è l'insieme delle rette per $0$ in $\mathbb{R}^3$ e il gruppo delle rotazioni $SO(3)$ è l'insieme delle rotazioni dello spazio. La figura disegna $\mathbb{R}P^2$ come un disco e $SO(3)$ come una palla, con i punti di bordo opposti incollati in tutti e due i casi. Tutti e quattro gli spazi hanno una cosa in comune: vicino a ogni punto assomigliano a un pezzo del piano o dello spazio, e lì possiamo fare analisi.

::: figure fig:smf-opening {fig=g4-smf-opening width=1.0}
I quattro spazi di prova. (a) La sfera $S^2$. (b) Il toro $T^2$. (c) Il piano proiettivo reale: un disco i cui punti del bordo $p$ e $-p$ sono incollati, come mostrano le frecce corrispondenti. (d) Il gruppo delle rotazioni: il vettore $t\mathbf{n}$ della palla di raggio $\pi$ è la rotazione di angolo $t$ attorno all'asse $\mathbf{n}$, e i punti del bordo $\pi\mathbf{n}$ e $-\pi\mathbf{n}$ rappresentano la stessa rotazione.
:::

Una carta è un'applicazione da un pezzo di uno spazio a un insieme aperto di $\mathbb{R}^n$. In G1 abbiamo usato le carte per definire una varietà topologica. Per fare analisi serve di più: dove due carte si sovrappongono, il passaggio dall'una all'altra deve essere liscio. Una famiglia di carte di questo tipo è un atlante liscio, e una varietà liscia è uno spazio con un atlante liscio. In questo capitolo diamo le definizioni, le verifichiamo sui quattro spazi di prova e costruiamo molti altri esempi: prodotti, spazi proiettivi, grassmanniane e varietà con bordo.

## Obiettivi

Dopo questo capitolo potrai:

- spiegare perché una varietà deve essere di Hausdorff e a base numerabile, con la retta con due origini e la retta lunga come esempi;
- calcolare l'applicazione di transizione tra due carte e verificare se due carte sono compatibili in modo liscio;
- descrivere l'atlante massimale di un atlante liscio e mostrare che le carte $x$ e $x^3$ di $\mathbb{R}$ danno due strutture lisce distinte;
- costruire una varietà liscia a partire da un insieme e una famiglia di applicazioni con il lemma delle carte;
- dare atlanti lisci per insiemi aperti, grafici, prodotti, le sfere $S^n$, i tori $T^n$, gli spazi proiettivi reali e le grassmanniane;
- descrivere $SO(3)$ con asse e angolo e con la trasformazione di Cayley, e metterlo in relazione con $\mathbb{R}P^3$;
- definire una varietà con bordo e determinarne il bordo e l'interno;
- calcolare le applicazioni di transizione e le loro matrici jacobiane in alcuni punti con un programma.

## Prerequisiti

Da G1 servono le [[topological-manifold|varietà topologiche]] (@def:ury-manifold), gli [[hausdorff-space|spazi di Hausdorff]] (@def:tcpt-hausdorff), gli [[second-countable|spazi a base numerabile]] (@def:sax-second-countable), la [[subspace-topology|topologia di sottospazio]] e la [[product-topology|topologia prodotto]], la [[quotient-topology|topologia quoziente]] (@def:spq-quotient) e gli [[orbit-space|spazi delle orbite]] (@def:spq-orbit-space), e gli [[top-homeomorphism|omeomorfismi]] (@def:tmap-homeomorphism). Da N2 servono le [[smooth-function|applicazioni differenziabili]] tra aperti di $\mathbb{R}^n$, la [[jacobian-matrix|matrice jacobiana]], i [[diffeomorphism|diffeomorfismi]] tra aperti e il teorema della funzione inversa (@thm:inverse-function). Da A1 servono le [[orthogonal-matrix|matrici ortogonali]] (@prop:orth-matrix-group) e il [[determinant|determinante]].
