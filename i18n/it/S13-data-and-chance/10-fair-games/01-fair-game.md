---
title: Giochi equi
source: content/S13-data-and-chance/10-fair-games/01-fair-game.md
source_hash: "9ad381ab"
translator: agent
reviewed_by: ""
---

Mai e Leo lanciano due monete. Mai guadagna un punto quando le monete mostrano la stessa faccia, e Leo guadagna un punto quando mostrano facce diverse. Leo non è contento. Vede tre risultati: due teste, due croci, una testa e una croce. Due di questi sono a favore di Mai. Il gioco è equo per Leo?

## La stessa probabilità di vincere

::: definition def:fair-game (Gioco equo) {lean="none: the school name for a game in which the players have equal probabilities of winning"}
Un **gioco equo** è un gioco in cui ogni giocatore ha la stessa probabilità di vincere. Un gioco in cui le probabilità sono diverse è un gioco non equo.
:::

Un gioco può anche finire con un pareggio, quando nessuno vince. La definizione confronta solo le probabilità di vincere.

La tabella delle due monete ha quattro esiti equiprobabili: TT, TC, CT e CC. Mai vince con TT e CC, e Leo vince con TC e CT. Ogni giocatore vince con probabilità $\tfrac{2}{4} = \tfrac{1}{2}$, quindi il gioco è equo. I tre risultati di Leo non sono equiprobabili, perché «una testa e una croce» contiene due esiti.

::: proposition prop:fair-half (Due giocatori e un vincitore)
Supponiamo che ogni partita di un gioco tra due giocatori abbia esattamente un vincitore. Allora il gioco è equo esattamente quando ogni giocatore vince con probabilità $\tfrac{1}{2}$.
:::

::: proof
Leo vince esattamente quando Mai non vince, quindi «Leo vince» è l'evento contrario di «Mai vince». Per la @sec:prb-not, $P(\text{vince Leo}) = 1 - P(\text{vince Mai})$. Se il gioco è equo, le due probabilità sono uguali; chiamiamole $p$. Allora $p = 1 - p$, quindi $2 \times p = 1$ e $p = \tfrac{1}{2}$. Se invece Mai vince con probabilità $\tfrac{1}{2}$, allora Leo vince con probabilità $1 - \tfrac{1}{2} = \tfrac{1}{2}$ e il gioco è equo.
:::

::: example ex:fair-sum (Un esempio: somme pari e dispari)
Si lanciano due dadi. Mai vince quando la somma è pari, e Leo vince quando è dispari. In ogni riga della tabella dei due dadi, il secondo dado va da 1 a 6, quindi le somme sono alternate, una pari e una dispari. Ogni riga ha 3 somme pari e 3 somme dispari. Quindi 18 delle 36 coppie danno una somma pari, e Mai vince con probabilità $\tfrac{18}{36} = \tfrac{1}{2}$. Per la @prop:fair-half il gioco è equo.
:::

::: example ex:fair-product (Un controesempio: prodotti pari e dispari)
Ora Mai vince quando il prodotto dei due dadi è pari, e Leo vince quando è dispari. Un prodotto è dispari solo quando entrambi i numeri sono dispari. Per la regola del prodotto ci sono $3 \times 3 = 9$ coppie di questo tipo, quindi 27 coppie danno un prodotto pari, come mostra la @fig:fair-opening. Mai vince con probabilità $\tfrac{27}{36} = \tfrac{3}{4}$, e Leo con $\tfrac{1}{4}$. Il gioco non è equo.
:::

## Giochi con pareggi

Mai e Leo cercano un gioco equo con le due ruote della @fig:fair-spin-sums. Ogni ruota ha quattro parti uguali con i numeri da 1 a 4.

::: figure fig:fair-spin-sums {fig=s13-fair-spin-sums width=0.9}
Due ruote con quattro parti uguali, e la tabella delle 16 somme. Mai vince con una somma di 6 o più (evidenziata), e Leo vince con una somma di 4 o meno (bianca). Una somma di 5 è un pareggio (cerchiata).
:::

::: example ex:fair-spinners (Un gioco con pareggi)
Ogni giocatore fa girare una ruota, e si sommano i due numeri. Mai vince con una somma di 6 o più, Leo vince con una somma di 4 o meno, e una somma di 5 è un pareggio. Il gioco è equo?

Passo 1. Per la regola del prodotto, la tabella degli esiti ha $4 \times 4 = 16$ coppie equiprobabili.

Passo 2. Conta le celle di ogni giocatore. Le somme 6, 7 e 8 riempiono $3 + 2 + 1 = 6$ celle, e le somme 2, 3 e 4 riempiono $1 + 2 + 3 = 6$ celle. La somma 5 riempie le altre 4 celle.

Passo 3. Mai e Leo vincono ciascuno con probabilità $\tfrac{6}{16} = \tfrac{3}{8}$, quindi il gioco è equo. Un pareggio si verifica con probabilità $\tfrac{4}{16} = \tfrac{1}{4}$.
:::

Qui ogni giocatore vince con probabilità $\tfrac{3}{8}$, non $\tfrac{1}{2}$. La @prop:fair-half non si applica, perché una partita può finire senza vincitore. Se un pareggio contasse come vittoria per Leo, Leo vincerebbe con probabilità $\tfrac{10}{16}$ e il gioco non sarebbe equo.

::: pitfall pit:fair-kinds (I tipi di risultato non sono esiti)
Leo ha contato tre tipi di risultato per due monete, e Mai ha contato due tipi di prodotto. I tipi di risultato non sono sempre equiprobabili. Per decidere se un gioco è equo, elenca gli esiti equiprobabili in una tabella o in un diagramma ad albero, e conta gli esiti di ogni giocatore.
:::

::: check chk:fair-game
1. Mai e Leo lanciano un dado. Mai vince con 1, 2 o 3, e Leo con 4, 5 o 6. Il gioco è equo?
2. Mai e Leo lanciano un dado. Mai vince con 1 o 2, Leo vince con 6, e gli altri numeri sono pareggi. Il gioco è equo?
3. Si lanciano tre monete. Mai vince quando ci sono più teste che croci, e Leo quando ci sono più croci che teste. Il gioco è equo?
4. Si lanciano due dadi. Mai vince quando mostrano lo stesso numero, e Leo quando mostrano numeri diversi. Calcola la probabilità che Mai vinca. Il gioco è equo?
:::
