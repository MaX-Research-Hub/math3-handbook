---
title: Il prezzo migliore
source: content/S15-polynomials-and-quadratic-equations/10-max-min/04-mm-best-price.md
source_hash: "e70a059e"
translator: agent
reviewed_by: ""
---

Un gruppo di studenti vende tazze di succo a una fiera. Un prezzo alto porta molto denaro per ogni tazza, ma pochi acquirenti. Un prezzo basso porta molti acquirenti, ma poco denaro per ogni tazza. Da qualche parte in mezzo c'è il prezzo migliore. Contiamo il denaro in monete.

## Ricavo

Dalle fiere precedenti, il gruppo sa che al prezzo di $p$ monete per tazza, vende circa $100 - 2p$ tazze, con $0 \le p \le 50$. Il denaro che entra è il ricavo, cioè il prezzo moltiplicato per il numero di tazze vendute:
$$ R(p) = p(100 - 2p). $$

::: example ex:mm-revenue
Trova il prezzo con il ricavo massimo.

Le radici di $R$ sono $0$ e $50$, quindi il vertice si trova in $p = 25$ per la @prop:par-factored-axis. Qui $a = -2 < 0$, quindi $R(25) = 25 \cdot 50 = 1250$ monete è il ricavo massimo (@fig:mm-revenue, pannello (a)). A questo prezzo il gruppo vende 50 tazze.
:::

::: figure fig:mm-revenue {fig=s15-mm-revenue width=1}
(a) Il ricavo $R(p) = p(100 - 2p)$, con il suo punto più alto $(25, 1250)$. (b) Il profitto $(p - 10)(100 - 2p)$, con il suo punto più alto $(30, 800)$. Il costo del succo sposta il prezzo migliore verso l'alto.
:::

## Profitto

Il succo costa al gruppo 10 monete per tazza. Il profitto è il ricavo meno il costo:
$$ G(p) = p(100 - 2p) - 10(100 - 2p) = (p - 10)(100 - 2p). $$

::: example ex:mm-profit
Trova il prezzo con il profitto massimo.

Le radici di $G$ sono $10$ e $50$. A $p = 10$ ogni tazza non rende nulla, e a $p = 50$ nessuno compra. Il vertice è a metà strada: $p = 30$. Il profitto massimo è $G(30) = 20 \cdot 40 = 800$ monete, con 40 tazze vendute (@fig:mm-revenue, pannello (b)).
:::

Il costo di 10 monete per tazza ha spostato il prezzo migliore da 25 a 30, cioè di metà del costo. Questo vale in generale.

::: proposition prop:mm-best-price (Il prezzo migliore)
Siano $N > 0$, $k > 0$ e $0 \le c < \frac{N}{k}$. Supponi che al prezzo $p$ le vendite siano $N - kp$, e che ogni articolo costi $c$. Allora il profitto $(p - c)(N - kp)$ è massimo al prezzo
$$ p = \frac{1}{2}\left(c + \frac{N}{k}\right), $$
a metà strada tra il costo e il prezzo al quale le vendite si annullano.
:::

::: proof
Il profitto è $-k(p - c)\left(p - \frac{N}{k}\right)$, una funzione quadratica con coefficiente direttore $-k < 0$ e radici $c$ e $\frac{N}{k}$. Per la @prop:par-factored-axis il suo vertice si trova nella media delle radici, e per il @thm:mm-quadratic-extreme il vertice dà il valore massimo.
:::

Con $c = 0$ il profitto coincide con il ricavo, e il prezzo migliore è $\frac{N}{2k}$. Un costo $c$ vi aggiunge $\frac{c}{2}$. Quindi il venditore scarica sul compratore metà del costo, non tutto.

## Un numero intero di passi

::: example ex:mm-cinema
Un cinema fa pagare 50 monete un biglietto e ha 300 spettatori al giorno. Un sondaggio dice che ogni aumento di 5 monete del prezzo fa perdere 20 spettatori. Il prezzo cambia solo a passi di 5 monete. Quale prezzo dà il ricavo massimo?

Dopo $n$ passi il prezzo è $50 + 5n$ e il numero di visitatori è $300 - 20n$. Il ricavo è
$$ R(n) = (50 + 5n)(300 - 20n) = 100(10 + n)(15 - n). $$
Le radici sono $-10$ e $15$, quindi il vertice si trova in $n = 2.5$. Ma $n$ deve essere un numero intero. I valori in $n = 2$ e $n = 3$ sono alla stessa distanza dall'asse, quindi sono uguali: $100 \cdot 12 \cdot 13 = 100 \cdot 13 \cdot 12 = 15\,600$ monete. I prezzi 60 monete e 65 monete danno entrambi il ricavo massimo (@fig:mm-cinema).
:::

::: figure fig:mm-cinema {fig=s15-mm-cinema width=0.8}
Il ricavo del cinema dopo $n$ passi da 5 monete. Sono ammessi solo valori interi di $n$ (i punti). Il vertice della parabola si trova in $n = 2.5$, tra due passi ammessi con lo stesso ricavo.
:::

::: pitfall pit:mm-round
Quando la variabile deve essere un numero intero, non arrotondare ciecamente il vertice. Confronta i numeri interi sui due lati del vertice. Vince quello più vicino all'asse, e quando sono ugualmente vicini, vincono entrambi.
:::

::: check chk:mm-best-price
1. Al prezzo $p$, un negozio vende $200 - 4p$ cappellini. Trova il prezzo con il ricavo massimo, e il ricavo.
2. I cappellini dell'esercizio 1 costano al negozio 20 monete ciascuno. Trova il prezzo migliore per il profitto con la @prop:mm-best-price.
3. Una gita in autobus costa 30 monete per ciascuno di 20 studenti. Per ogni studente in più, il prezzo cala di 1 moneta per tutti. Con quanti studenti la compagnia di autobus ha il ricavo massimo?
:::
