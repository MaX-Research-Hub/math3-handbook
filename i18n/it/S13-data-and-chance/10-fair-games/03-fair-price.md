---
title: Rendere equo un gioco
source: content/S13-data-and-chance/10-fair-games/03-fair-price.md
source_hash: "b4ea8efd"
translator: agent
reviewed_by: ""
---

La classe vuole far pagare 3 per una partita alla ruota. Leo dice che il prezzo è equo, perché un giocatore può vincere 6, il doppio del prezzo. Chi ci guadagna alla lunga, i giocatori o la classe?

## Il prezzo equo

::: definition def:fair-price (Prezzo equo) {lean="none: the school name for the price of a game equal to the expectation of its win"}
Il **prezzo equo** di un gioco è il valore atteso della sua vincita. Un gioco a pagamento è equo quando il suo prezzo è il prezzo equo.
:::

In ogni partita il giocatore paga il prezzo e riceve la vincita. Quando la vincita è maggiore del prezzo, il giocatore guadagna la differenza; quando è minore, perde la differenza. La @fig:fair-level mostra i guadagni e le perdite delle quattro parti della ruota a due prezzi.

::: figure fig:fair-level {fig=s13-fair-level width=0.95}
Le quattro parti uguali della ruota pagano 6, 2, 0 e 0, e una linea segna il prezzo. Sopra la linea, una barra mostra quanto il giocatore guadagna rispetto al prezzo. Sotto la linea, uno spazio mostra quanto il giocatore perde. (a) Al prezzo 3 la somma dei guadagni è 3 e quella delle perdite è 7. (b) Al prezzo 2 le due somme sono uguali a 4.
:::

::: proposition prop:fair-balance (Guadagni e perdite si bilanciano al prezzo equo)
Un gioco dà le vincite $w_1, \ldots, w_k$ con le probabilità $p_1, \ldots, p_k$, e ha il prezzo $c$. Sia $G$ la somma di $p_i \times (w_i - c)$ sulle vincite superiori a $c$, e $L$ la somma di $p_i \times (c - w_i)$ sulle vincite inferiori a $c$. Allora $E = c + G - L$. Quindi $G = L$ esattamente quando $c$ è il prezzo equo.
:::

::: proof
Scriviamo ogni vincita con il prezzo. Una vincita superiore a $c$ è $w_i = c + (w_i - c)$, una vincita inferiore a $c$ è $w_i = c - (c - w_i)$, e una vincita uguale a $c$ è $c$. Moltiplichiamo ciascuna per la sua probabilità $p_i$ e sommiamo tutto. Le parti con $c$ danno $c \times (p_1 + \ldots + p_k) = c \times 1 = c$. Le altre parti danno $G$ per le vincite superiori a $c$ e sottraggono $L$ per le vincite inferiori a $c$. Quindi $E = c + G - L$. Questo è $c$ esattamente quando $G = L$.
:::

$G$ e $L$ sono il guadagno atteso e la perdita attesa del giocatore. Ogni parte della ruota ha probabilità $\tfrac{1}{4}$. Al prezzo 3, $G = \tfrac{1}{4} \times 3$ e $L = \tfrac{1}{4} \times 7$, quindi il giocatore perde in media $\tfrac{1}{4} \times 4 = 1$ per partita. In 400 partite la classe incassa 1200 e paga circa 800. Al prezzo 2 i guadagni e le perdite si bilanciano, e il gioco è equo.

::: example ex:fair-raffle-price (Un esempio: il prezzo della lotteria)
La lotteria dell'@ex:fair-raffle ha il prezzo equo 0.9. La scuola vende i biglietti a 2 ciascuno. I 100 biglietti portano 200, i premi costano 90, e la scuola tiene 110. La lotteria non è equa per chi compra i biglietti, ed è fatta apposta così: il denaro serve per una gita scolastica.
:::

::: example ex:fair-top-prize (Un controesempio: il prezzo e il premio massimo)
Leo ha confrontato il prezzo 3 con il premio massimo 6. Questo confronto non dice nulla sull'equità. Un gioco che paga 1000 con probabilità $\tfrac{1}{1000000}$, e nulla negli altri casi, ha un premio massimo molto superiore al prezzo 1. Ma il suo prezzo equo è solo $\tfrac{1000}{1000000} = 0.001$.
:::

## Punti per un gioco non equo

Possiamo anche rendere equo un gioco tra due giocatori con i punti. Chiamiamo equo un gioco a punti quando i due giocatori hanno lo stesso valore atteso dei punti per partita. Quando ogni vincita dà 1 punto, questo è il gioco equo della @sec:fair-game.

::: proposition prop:fair-points (Punti che rendono equo un gioco)
In un gioco tra due giocatori, Mai vince con probabilità $p$ e Leo con probabilità $q$. Mai ottiene $a$ punti per una vittoria e Leo ottiene $b$ punti. Se $a : b$ è equivalente a $q : p$, allora il gioco a punti è equo.
:::

::: proof
I punti di Mai per partita sono $a$ con probabilità $p$ e 0 negli altri casi, quindi il loro valore atteso è $p \times a$. Allo stesso modo, il valore atteso dei punti di Leo è $q \times b$. Poiché i rapporti $a : b$ e $q : p$ sono [[equivalent-ratios|rapporti equivalenti]], esiste un numero $t$ con $a = q \times t$ e $b = p \times t$. Allora $p \times a = p \times q \times t = q \times b$.
:::

::: example ex:fair-make-product (Rendere equo il gioco del prodotto)
Nel gioco del prodotto dell'@ex:fair-product, quanti punti dovrebbe ottenere ogni giocatore per una vittoria?

Passo 1. Mai vince con $p = \tfrac{3}{4}$ e Leo con $q = \tfrac{1}{4}$.

Passo 2. Il rapporto $q : p$ è $\tfrac{1}{4} : \tfrac{3}{4}$, che è equivalente a $1 : 3$. Quindi Mai ottiene 1 punto per una vittoria e Leo ne ottiene 3.

Passo 3. Verifica con le 36 coppie, ciascuna una volta. Mai vince 27 partite e ottiene 27 punti, e Leo vince 9 partite e ottiene $9 \times 3 = 27$ punti. Entrambi i valori attesi sono $\tfrac{3}{4} \times 1 = \tfrac{1}{4} \times 3 = \tfrac{3}{4}$.
:::

::: pitfall pit:fair-scores (Equo non significa punteggi uguali)
Il gioco delle monete all'inizio della @sec:fair-game è equo, ma dopo 20 partite Mai potrebbe avere 13 punti e Leo 7. Leo non deve concludere da poche partite che il gioco non è equo. L'equità riguarda le probabilità e i valori attesi, e poche partite non li mostrano.
:::

::: check chk:fair-price
1. Un gioco paga 10 con probabilità $\tfrac{1}{4}$, e nulla negli altri casi. Trova il suo prezzo equo.
2. Un banco fa pagare 2 per il gioco del dado dell'@ex:fair-die. Chi ci guadagna alla lunga, e quanto in media per partita?
3. Mai vince un gioco con probabilità $\tfrac{2}{3}$ e Leo con $\tfrac{1}{3}$. Mai ottiene 1 punto per una vittoria. Quanti punti dovrebbe ottenere Leo?
4. La classe fa pagare 3 per una partita alla ruota. Circa quanto resta alla classe dopo 400 partite?
:::
