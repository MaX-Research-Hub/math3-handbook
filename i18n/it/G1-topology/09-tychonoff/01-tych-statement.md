---
title: L'enunciato
source: content/G1-topology/09-tychonoff/01-tych-statement.md
source_hash: "34bab00e"
translator: agent
reviewed_by: ""
---

Sia $(X_i)_{i \in I}$ una famiglia di spazi, e dai a $\prod_{i \in I} X_i$ la topologia prodotto della @def:spq-product. Un aperto della base è un insieme $\prod_i U_i$ con ogni $U_i$ aperto in $X_i$ e $U_i = X_i$ per tutti gli $i$ tranne un numero finito. L'insieme di indici $I$ può essere finito, numerabile o non numerabile.

::: theorem thm:tych-tychonoff (Teorema di Tychonoff)
Un prodotto di spazi compatti è compatto.
:::

::: lean thm:tych-tychonoff
:::

La dimostrazione è nella Sezione 2. Se qualche $X_i$ è vuoto, il prodotto è vuoto e quindi compatto. Altrimenti il prodotto non è vuoto, ma questo richiede già l'assioma di scelta: un punto di $\prod_i X_i$ è una funzione di scelta per la famiglia $(X_i)$.

## Il caso finito e i suoi limiti

Per due fattori, il Capitolo 5 ha dimostrato il teorema con il lemma del tubo (@thm:tcpt-tube). Sia $\mathcal{C}$ un ricoprimento aperto di $X \times Y$. Ogni fetta $\{ x \} \times Y$ è compatta, quindi un numero finito di elementi di $\mathcal{C}$ la ricopre, e per il lemma del tubo la loro unione contiene un tubo $W_x \times Y$. Un numero finito degli aperti $W_x$ ricopre $X$, e quindi un numero finito di elementi di $\mathcal{C}$ ricopre $X \times Y$. L'induzione dà allora il @thm:tcpt-finite-product.

L'induzione non arriva a un prodotto infinito. Dà ogni prodotto finito $X_1 \times \dots \times X_n$, ma un prodotto infinito non è l'ultimo passo di una catena di prodotti finiti. Possiamo scrivere $[0, 1]^{\mathbb{N}}$ come $[0, 1] \times Y$, con $Y$ il prodotto delle coordinate $n \ge 1$. Il lemma del tubo richiederebbe allora che $Y$ sia compatto, ma $Y$ è a sua volta un prodotto di infiniti intervalli, quindi il ragionamento gira in tondo (@fig:tych-tube).

::: figure fig:tych-tube {fig=g1-tych-tube width=1.0}
(a) Il lemma del tubo in $X \times Y$ con $Y$ compatto: un insieme aperto che contiene la fetta $\{ x \} \times Y$ contiene un tubo $W \times Y$. (b) Il cubo $[0, 1]^{\mathbb{N}}$ come $[0, 1] \times Y$, con $Y$ il prodotto delle altre coordinate. Il lemma del tubo richiede che $Y$ sia compatto, ma $Y$ è un cubo dello stesso tipo.
:::

La dimostrazione della Sezione 2 usa invece gli ultrafiltri. Tratta tutte le coordinate insieme, quindi la cardinalità di $I$ non conta.

## La topologia box

La topologia box della @def:spq-box ha più insiemi aperti della topologia prodotto. Con più insiemi aperti ci sono più ricoprimenti aperti, e la compattezza può venire a mancare.

::: proposition prop:tych-box (La topologia box è troppo fine)
Con la topologia box, il prodotto $\{ 0, 1 \}^{\mathbb{N}}$ di copie dello spazio discreto $\{ 0, 1 \}$ è discreto, e $[0, 1]^{\mathbb{N}}$ non è compatto.
:::

::: proof
Per $x \in \{ 0, 1 \}^{\mathbb{N}}$ la box $\prod_n \{ x_n \}$ è aperta e coincide con $\{ x \}$. Quindi ogni punto è aperto e lo spazio è discreto. È infinito, quindi il ricoprimento con i singoli punti non ha un sottoricoprimento finito. Un prodotto di insiemi chiusi è chiuso nella topologia box, poiché il suo complementare è unione di scatole. Quindi $\{ 0, 1 \}^{\mathbb{N}}$ è un sottospazio chiuso di $[0, 1]^{\mathbb{N}}$ con la topologia box, e questo sottospazio ha la topologia box di $\{ 0, 1 \}^{\mathbb{N}}$. Se $[0, 1]^{\mathbb{N}}$ fosse compatto, allora questo sottospazio chiuso sarebbe compatto per il @thm:tcpt-closed-subset. Non lo è, quindi $[0, 1]^{\mathbb{N}}$ non è compatto.
:::

Quindi la topologia prodotto è la scelta giusta per due motivi. Rende continue le applicazioni in un prodotto quando sono continue le loro coordinate (@thm:spq-product-universal), e rende compatti i prodotti di spazi compatti. In un prodotto di un numero finito di spazi le due topologie coincidono.

::: check chk:tych-statement
1. L'insieme $\prod_n (0, 1)$ è aperto in $[0, 1]^{\mathbb{N}}$ con la topologia prodotto? Con la topologia box?
2. Perché l'induzione su $n$ non riesce a dimostrare che $[0, 1]^{\mathbb{N}}$ è compatto?
3. $\{ 0, 1 \}^{\mathbb{N}}$ con la topologia prodotto è discreto?
:::
