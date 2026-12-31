---
title: Curve piane e loro singolarità
source: content/G7-algebraic-varieties/06-plane-curves/index.md
source_hash: "dec04719"
translator: agent
reviewed_by: ""
---

Sei curve di grado $3$ e $4$ sono disegnate nella @fig:pcrv-opening, ognuna con un punto segnato. Nel primo punto la curva attraversa se stessa, nel terzo ha una punta, e nel quarto due sue parti si toccano. L'ultima curva sembra liscia, ma tutte e due le derivate parziali della sua equazione si annullano nel punto segnato. Come possiamo distinguere questi punti senza un disegno, su un campo qualsiasi?

::: figure fig:pcrv-opening {fig=g7-pcrv-opening width=0.95}
I punti reali di sei curve. Ognuna è singolare nel punto segnato, l'origine. Le loro equazioni sono $y^2 = x^3 + x^2$, $y^2 = x^3 - x^2$ e $y^2 = x^3$ nella prima riga, e $y^2 - y^3 = x^4$, $(x^2 + y^2)^2 + 3x^2y = y^3$ e $y^3 = x^4$ nella seconda riga.
:::

Il primo strumento è semplice. Porta il punto nell'origine e tieni solo i termini di grado più basso. Per $y^2 = x^3 + x^2$ questi termini sono $y^2 - x^2 = (y - x)(y + x)$. Il grado $2$ è la molteplicità del punto, e i due fattori sono le sue rette tangenti.

I termini di grado più basso non distinguono la terza curva dalla quarta: tutte e due hanno i termini $y^2$. Lì completiamo un quadrato, come per un'equazione di secondo grado, ma con serie di potenze come coefficienti. Se la caratteristica non è $2$, ogni punto doppio sembra l'origine su $y^2 = x^{n + 1}$ per esattamente un $n$, oppure sta su una componente contata due volte.

Il determinante delle derivate seconde individua i punti in cui la retta tangente aderisce troppo bene. Con un punto così portiamo ogni cubica liscia nella forma $y^2 = x^3 + ax + b$, se la caratteristica non è $2$ né $3$. Alla fine contiamo le curve di grado $d$ che hanno molteplicità assegnate in punti assegnati.

## Obiettivi

Dopo questo capitolo potrai:

- determinare la molteplicità e le rette tangenti di una curva piana in un punto, anche all'infinito;
- calcolare l'ordine di una funzione in un punto liscio di una curva;
- stabilire il tipo $A_n$ di un punto doppio completando un quadrato con serie di potenze;
- trovare i flessi di una curva con la sua hessiana, e dire quando il metodo non funziona;
- portare una cubica irriducibile in forma normale e leggere se è liscia, se ha un nodo o se ha una cuspide;
- contare le condizioni che i punti con molteplicità impongono alle curve di grado $d$.

## Prerequisiti

Da questo libro ti servono lo spazio proiettivo con i suoi cambi di coordinate (Capitolo 2), l'anello locale di un punto e le varietà razionali (Capitolo 3), la dimensione (Capitolo 4) e i punti lisci (Capitolo 5).

Da A7 ti servono il [[adic-completion|completamento]] di un anello con il lemma di Hensel (Capitolo 8), gli [[discrete-valuation-ring|anelli di valutazione discreta]] (Capitolo 10) e gli [[regular-local-ring|anelli locali regolari]] (Capitolo 11). Per una seconda dimostrazione ti serve la [[local-multiplicity|molteplicità di un anello locale]] (Capitolo 9).
