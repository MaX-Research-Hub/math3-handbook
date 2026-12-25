---
title: La vincita media per partita
source: content/S13-data-and-chance/10-fair-games/02-fair-expected.md
source_hash: "f18295ec"
translator: agent
reviewed_by: ""
---

La classe allestisce un banco alla fiera della scuola con la ruota della @fig:fair-mean. La ruota ha quattro parti uguali. Un giocatore vince 6 in una parte, 2 in un'altra parte e niente nelle altre due. Prima di scegliere il prezzo di una partita, la classe deve sapere quanto paga il banco in media per partita, alla lunga.

## Molte partite

Pensa a 400 partite. Ogni parte esce in circa $\tfrac{1}{4}$ delle partite, cioè circa 100 volte. Quindi il banco paga in tutto circa $100 \times 6 + 100 \times 2 + 200 \times 0 = 800$. La vincita media per partita è il totale delle vincite diviso per il numero di partite, circa $800 \div 400 = 2$. Lo stesso numero si ottiene dalle probabilità: $\tfrac{1}{4} \times 6 + \tfrac{1}{4} \times 2 + \tfrac{1}{2} \times 0 = 2$.

::: definition def:fair-expected (Valore atteso) {lean="none: the school form of the expectation of a random variable with finitely many values, as a sum of values times probabilities"}
Supponiamo che un gioco dia le vincite $w_1, w_2, \ldots, w_k$ con le probabilità $p_1, p_2, \ldots, p_k$, dove $p_1 + p_2 + \ldots + p_k = 1$. Il **valore atteso** della vincita è
$$E = p_1 \times w_1 + p_2 \times w_2 + \ldots + p_k \times w_k.$$
:::

Ogni vincita è moltiplicata per la sua probabilità, e i prodotti si sommano. Per il banco, le vincite 6, 2 e 0 hanno le probabilità $\tfrac{1}{4}$, $\tfrac{1}{4}$ e $\tfrac{1}{2}$, quindi $E = 2$. La prossima proposizione collega il valore atteso alla vincita media di partite vere.

::: proposition prop:fair-mean (La vincita media e le frequenze relative)
Gioca $n$ partite dello stesso gioco. Supponiamo che la vincita $w_1$ esca $f_1$ volte, la vincita $w_2$ esca $f_2$ volte, e così via fino alla vincita $w_k$, che esce $f_k$ volte. Allora la vincita media per partita è
$$\tfrac{f_1}{n} \times w_1 + \tfrac{f_2}{n} \times w_2 + \ldots + \tfrac{f_k}{n} \times w_k.$$
:::

::: proof
Le $f_1$ partite con la vincita $w_1$ pagano in tutto $f_1 \times w_1$. Allo stesso modo, le partite con la vincita $w_2$ pagano $f_2 \times w_2$, e così via. Quindi il totale di tutte le vincite è $f_1 \times w_1 + f_2 \times w_2 + \ldots + f_k \times w_k$. La vincita media è questo totale diviso per $n$. Dividendo ogni termine per $n$ si ottiene la formula.
:::

I numeri $\tfrac{f_1}{n}, \ldots, \tfrac{f_k}{n}$ sono le frequenze relative delle vincite. Con molte partite, ogni frequenza relativa si stabilizza vicino alla probabilità della sua vincita (@sec:frq-settle). Quindi la vincita media per partita si stabilizza vicino al valore atteso. La @fig:fair-mean mostra una simulazione di 400 partite al banco.

::: figure fig:fair-mean {fig=s13-fair-mean width=0.95}
La ruota del banco, e la vincita media per partita dopo ciascuna delle 400 partite. Una linea tratteggiata indica il valore atteso 2.
:::

Dopo 10 partite la vincita media era 3, e dopo 50 partite era 1.36. Nelle 400 partite la vincita 6 è uscita 104 volte, la vincita 2 è uscita 92 volte e la vincita 0 è uscita 204 volte. Il totale era $104 \times 6 + 92 \times 2 = 808$, quindi la vincita media era $808 \div 400 = 2.02$, vicino a $E = 2$.

::: example ex:fair-die (Un esempio: il numero di un dado)
Un gioco paga il numero che esce su un dado. Ognuno dei valori da 1 a 6 ha probabilità $\tfrac{1}{6}$, quindi
$$E = \tfrac{1}{6} \times 1 + \tfrac{1}{6} \times 2 + \ldots + \tfrac{1}{6} \times 6 = \tfrac{21}{6} = 3.5.$$
In molte partite il giocatore vince in media circa 3.5 per partita. Quando le vincite sono equiprobabili, come qui, il valore atteso è la media delle vincite possibili.
:::

::: example ex:fair-not-weighted (Un controesempio: la media delle vincite possibili)
Per il banco, Leo calcola la media delle vincite possibili: $(6 + 2 + 0) \div 3 = \tfrac{8}{3}$. Questo non è il valore atteso, perché le tre vincite non sono equiprobabili. La vincita 0 esce il doppio delle volte della vincita 6, quindi ogni vincita deve essere moltiplicata per la sua probabilità.
:::

## Calcolare un valore atteso

::: example ex:fair-raffle (Una lotteria)
La scuola vende 100 biglietti di una lotteria. Un biglietto vince 50, quattro biglietti vincono 10 ciascuno, e gli altri biglietti non vincono niente. Calcola il valore atteso della vincita di un biglietto.

Passo 1. Elenca le vincite e le loro probabilità: 50 con $\tfrac{1}{100}$, 10 con $\tfrac{4}{100}$ e 0 con $\tfrac{95}{100}$. Verifica: $1 + 4 + 95 = 100$.

Passo 2. Moltiplica ogni vincita per la sua probabilità: $\tfrac{1}{100} \times 50 = 0.5$, $\tfrac{4}{100} \times 10 = 0.4$ e $\tfrac{95}{100} \times 0 = 0$.

Passo 3. Somma i prodotti: $E = 0.5 + 0.4 + 0 = 0.9$.

I premi valgono in totale $50 + 40 = 90$, e $90 \div 100 = 0.9$. Il valore atteso divide i premi in parti uguali tra i biglietti.
:::

::: pitfall pit:fair-one-game (Il valore atteso non è la vincita di una partita)
Mai dice che con il dado dell'@ex:fair-die si aspetta di vincere 3.5 alla prossima partita. Ma nessuna partita paga 3.5. Un biglietto della lotteria vince 0, 10 o 50, mai 0.9. Il valore atteso parla della vincita media di molte partite, non sulla vincita di una sola partita.
:::

::: check chk:fair-expected
1. Un gioco paga 10 con probabilità $\tfrac{1}{5}$, e niente negli altri casi. Calcola il valore atteso della vincita.
2. Si lancia una moneta. Testa paga 4 e croce paga 1. Calcola il valore atteso della vincita.
3. Una ruota ha tre parti uguali che pagano 3, 6 e 0. Calcola il valore atteso della vincita.
4. Leo gioca 50 partite di un gioco e vince 120 in tutto. Stima il valore atteso della vincita.
:::
