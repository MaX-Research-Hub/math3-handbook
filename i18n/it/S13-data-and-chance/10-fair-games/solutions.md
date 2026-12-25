---
title: Soluzioni
source: content/S13-data-and-chance/10-fair-games/solutions.md
source_hash: "54839e8b"
translator: agent
reviewed_by: ""
---

::: answer chk:fair-game
1. Ogni giocatore vince con probabilità $\tfrac{3}{6} = \tfrac{1}{2}$, quindi il gioco è equo.
2. Mai vince con $\tfrac{2}{6}$ e Leo con $\tfrac{1}{6}$, quindi il gioco non è equo.
3. Più teste significa 2 o 3 teste: $\tfrac{3}{8} + \tfrac{1}{8} = \tfrac{1}{2}$. Anche più croci ha probabilità $\tfrac{1}{2}$, quindi il gioco è equo.
4. I due numeri sono uguali nelle 6 coppie da (1, 1) a (6, 6), quindi Mai vince con $\tfrac{6}{36} = \tfrac{1}{6}$. Leo vince con $\tfrac{5}{6}$, quindi il gioco non è equo.
:::

::: answer chk:fair-expected
1. $\tfrac{1}{5} \times 10 + \tfrac{4}{5} \times 0 = 2$.
2. $\tfrac{1}{2} \times 4 + \tfrac{1}{2} \times 1 = 2.5$.
3. $\tfrac{1}{3} \times 3 + \tfrac{1}{3} \times 6 + \tfrac{1}{3} \times 0 = 3$.
4. La vincita media per partita è $120 \div 50 = 2.4$, quindi il valore atteso è circa 2.4.
:::

::: answer chk:fair-price
1. $\tfrac{1}{4} \times 10 = 2.5$.
2. Il prezzo equo è 3.5, che è più del prezzo 2. I giocatori guadagnano circa $3.5 - 2 = 1.5$ per partita.
3. $q : p = \tfrac{1}{3} : \tfrac{2}{3}$, che equivale a $1 : 2$, quindi Leo dovrebbe ricevere 2 punti.
4. I giocatori perdono circa $3 - 2 = 1$ per partita, quindi alla classe restano circa $400 \times 1 = 400$.
:::

::: answer chk:fair-memory
1. $\tfrac{1}{6}$. Il dado non ha memoria.
2. Sono ugualmente probabili: ciascuna lista ha probabilità $\tfrac{1}{16}$.
3. CC, T, CCC e TT. La lista ha 3 cambiamenti.
4. Ci sono 20 coppie di vicini, quindi circa $20 \div 2 = 10$ cambiamenti.
:::

::: solution exr:fair-die-high
Mai vince con $\tfrac{2}{6} = \tfrac{1}{3}$ e Leo con $\tfrac{4}{6} = \tfrac{2}{3}$, quindi il gioco non è equo. Se Mai vince con 4, 5 o 6, ogni giocatore vince con probabilità $\tfrac{1}{2}$ e per la @prop:fair-half il gioco è equo.
:::

::: solution exr:fair-two-heads
TT, TC, CT e CC sono equiprobabili. Mai vince con TT e Leo con CC, ciascuno con probabilità $\tfrac{1}{4}$. Quindi il gioco è equo, anche se metà delle partite finisce in pareggio.
:::

::: solution exr:fair-coin-win
$E = \tfrac{1}{2} \times 5 + \tfrac{1}{2} \times 1 = 3$.
:::

::: solution exr:fair-spinner-win
$E = \tfrac{1}{2} \times 0 + \tfrac{1}{4} \times 4 + \tfrac{1}{4} \times 8 = 0 + 1 + 2 = 3$.
:::

::: solution exr:fair-mean-games
Il totale delle vincite è $10 \times 6 + 12 \times 2 + 18 \times 0 = 84$, quindi la vincita media per partita è $84 \div 40 = 2.1$. Per la @prop:fair-mean questo è anche $\tfrac{10}{40} \times 6 + \tfrac{12}{40} \times 2 + \tfrac{18}{40} \times 0 = 1.5 + 0.6 = 2.1$.
:::

::: solution exr:fair-price-die
Il prezzo equo è $E = 3.5$ e il prezzo 4 è maggiore. Quindi il gioco non è equo. Alla lunga il banco guadagna circa $4 - 3.5 = 0.5$ per partita.
:::

::: solution exr:fair-next-toss
$\tfrac{1}{2}$, per la @prop:fair-memory. La moneta non ricorda le 8 croci.
:::

::: solution exr:fair-sum-seven
La somma 7 ha 6 coppie, quindi Mai vince con $\tfrac{6}{36}$. Le somme 2, 3 e 12 hanno $1 + 2 + 1 = 4$ coppie, quindi Leo vince con $\tfrac{4}{36}$. Il gioco non è equo. La somma 11 ha 2 coppie, (5, 6) e (6, 5). Con 2, 3, 11 e 12, Leo ha 6 coppie e il gioco è equo.
:::

::: solution exr:fair-six-low
Nessun 6 si verifica in $5 \times 5 = 25$ coppie, quindi almeno un 6 si verifica in $36 - 25 = 11$ coppie e $p = \tfrac{11}{36}$. Entrambi i dadi mostrano 3 o meno in $3 \times 3 = 9$ coppie, quindi $q = \tfrac{9}{36}$. Il gioco non è equo. Il rapporto $q : p$ è $9 : 11$, quindi Mai prende 9 punti per una vittoria e Leo 11. Allora entrambi i valori attesi sono $\tfrac{11 \times 9}{36} = \tfrac{9 \times 11}{36} = \tfrac{99}{36}$.
:::

::: solution exr:fair-three-coins
Degli 8 esiti, TTT e CCC mostrano la stessa faccia, quindi Mai vince con $\tfrac{2}{8}$. TTC, TCT e CTT hanno esattamente due teste, quindi Leo vince con $\tfrac{3}{8}$. Il rapporto $q : p$ è $3 : 2$, quindi Mai prende 3 punti e Leo 2. Entrambi i valori attesi sono $\tfrac{2}{8} \times 3 = \tfrac{3}{8} \times 2 = \tfrac{6}{8}$.
:::

::: solution exr:fair-raffle-two
$E = \tfrac{1}{200} \times 100 + \tfrac{10}{200} \times 5 = 0.5 + 0.25 = 0.75$, quindi il prezzo equo è 0.75. I 200 biglietti portano $200 \times 1.5 = 300$, i premi costano $100 + 50 = 150$ e a chi organizza la lotteria restano 150.
:::

::: solution exr:fair-find-win
Il gioco è equo quando $E = 3$, cioè $\tfrac{1}{4} \times (8 + x) = 3$. Quindi $8 + x = 12$ e $x = 4$.
:::

::: solution exr:fair-same-points
Mai vince con $p = \tfrac{1}{6}$ e Leo con $q = \tfrac{5}{6}$. Il rapporto $q : p$ è $5 : 1$, quindi Mai dovrebbe prendere 5 punti quando Leo ne prende 1. Entrambi i valori attesi sono $\tfrac{1}{6} \times 5 = \tfrac{5}{6} \times 1 = \tfrac{5}{6}$.
:::

::: solution exr:fair-digits
$E = \tfrac{2}{10} \times 3 + \tfrac{3}{10} \times 1 + \tfrac{5}{10} \times 0 = 0.6 + 0.3 = 0.9$. Tra le 20 cifre, 0 o 1 esce 4 volte e 2, 3 o 4 esce 7 volte. La vincita totale è $4 \times 3 + 7 \times 1 = 19$, quindi la vincita media per partita è $19 \div 20 = 0.95$, vicino a 0.9.
:::

::: solution exr:fair-streak-list
Le serie sono TT, CCC, T, C, TTTT e C, con lunghezze 2, 3, 1, 1, 4 e 1. La lista ha 5 cambiamenti e 6 serie, e $6 = 5 + 1$.
:::

::: solution exr:fair-hot-coin
Per la @prop:fair-memory, una moneta equilibrata dà testa dopo cinque teste con probabilità $\tfrac{1}{2}$, come dopo qualsiasi altra sequenza. Una moneta non ha memoria, quindi non può essere «calda». Se la moneta sia davvero equilibrata è un'altra domanda. Mai può lanciarla molte volte e confrontare la frequenza relativa delle teste con $\tfrac{1}{2}$.
:::

::: solution exr:fair-bag-game
Chiama i gettoni $\text{R}_1$, $\text{R}_2$ e B. Senza reinserimento ci sono $3 \times 2 = 6$ percorsi e in 2 di essi entrambi i gettoni sono rossi, $\text{R}_1\text{R}_2$ e $\text{R}_2\text{R}_1$. Due gettoni blu non possono uscire. Quindi Mai vince con $\tfrac{2}{6} = \tfrac{1}{3}$ e Leo con $\tfrac{2}{3}$, e il gioco non è equo. Il rapporto $q : p$ è $2 : 1$, quindi Mai prende 2 punti per una vittoria e Leo 1.
:::

::: hint exr:fair-spinner-n
Scrivi la somma $1 + 2 + \ldots + n$ due volte, una volta in ordine crescente e una volta in ordine decrescente, e somma le due righe termine per termine.
:::

::: solution exr:fair-spinner-n
Ogni numero ha probabilità $\tfrac{1}{n}$, quindi $E = \tfrac{1}{n} \times (1 + 2 + \ldots + n)$. Sia $S = 1 + 2 + \ldots + n$. Scrivi $S$ in ordine crescente e decrescente:
$$S = 1 + 2 + \ldots + n, \qquad S = n + (n - 1) + \ldots + 1.$$
La somma dei termini allo stesso posto è $n + 1$, e i posti sono $n$. Quindi $2 \times S = n \times (n + 1)$ e $S = \tfrac{n \times (n + 1)}{2}$. Allora $E = \tfrac{1}{n} \times \tfrac{n \times (n + 1)}{2} = \tfrac{n + 1}{2}$. Per un dado, $n = 6$ e $E = 3.5$, come nell'@ex:fair-die.
:::

::: hint exr:fair-shift
Usa la definizione di valore atteso e il fatto che $p_1 + p_2 + \ldots + p_k = 1$.
:::

::: solution exr:fair-shift
1. Le nuove vincite sono $w_1 + d, \ldots, w_k + d$ con le stesse probabilità. Quindi il nuovo valore atteso è $p_1 \times (w_1 + d) + \ldots + p_k \times (w_k + d)$. Questo è $p_1 \times w_1 + \ldots + p_k \times w_k$ più $(p_1 + \ldots + p_k) \times d$, cioè $E + 1 \times d = E + d$.
2. Il nuovo valore atteso è $p_1 \times (k \times w_1) + \ldots + p_k \times (k \times w_k) = k \times (p_1 \times w_1 + \ldots + p_k \times w_k) = k \times E$.
:::

::: hint exr:fair-streak-count
Leggi la lista da sinistra a destra. Dove inizia ogni serie?
:::

::: solution exr:fair-streak-count
Ogni serie inizia o con il primo risultato della lista o con un risultato diverso da quello che lo precede, cioè con un cambiamento. La prima serie inizia con il primo risultato. A ogni cambiamento inizia una nuova serie, e ogni altra serie inizia con un cambiamento. Quindi c'è una serie per l'inizio della lista e una per ogni cambiamento: in tutto $c + 1$ serie.
:::
