---
title: "Il valore medio di una variabile aleatoria"
source: content/S21-counting-and-probability/11-numbers-from-chance/03-rvr-expected.md
source_hash: "30d5875a"
translator: agent
reviewed_by: ""
---

In S13, Capitolo 10, hai trovato il [[expected-value|valore atteso]] di un gioco: moltiplica ogni vincita per la sua probabilità e somma i prodotti. Una vincita è una variabile aleatoria, quindi la stessa regola vale per ogni variabile aleatoria.

## Il valore atteso

::: definition def:rvr-expected (Il valore atteso di una variabile aleatoria) {lean="none: the school form of the expectation of a random variable with finitely many values, a finite sum of values times probabilities"}
Sia $X$ una variabile aleatoria con valori distinti $x_1, \dots, x_k$. Il valore atteso di $X$ è
$$ E(X) = x_1 P(X = x_1) + x_2 P(X = x_2) + \dots + x_k P(X = x_k). $$
:::

Il valore atteso si chiama anche media o speranza matematica di $X$. Come in S13, è il valore medio di $X$ in molte ripetizioni dell'esperimento: in $n$ ripetizioni, il valore $x_i$ esce circa $n P(X = x_i)$ volte, quindi il totale dei valori è circa $n E(X)$.

::: example ex:rvr-die-mean (Un dado, quattro monete)
Per un dado, ogni numero da 1 a 6 ha probabilità $\frac{1}{6}$, quindi $E(X) = \frac{1 + 2 + \dots + 6}{6} = \frac{21}{6} = 3.5$. Per il numero $X$ di teste in quattro monete, la tabella della @sec:rvr-distribution dà
$$ E(X) = 0 \cdot \frac{1}{16} + 1 \cdot \frac{4}{16} + 2 \cdot \frac{6}{16} + 3 \cdot \frac{4}{16} + 4 \cdot \frac{1}{16} = \frac{32}{16} = 2. $$
:::

## Il punto di equilibrio

Pensa all'istogramma come a un'asse sottile con dei pesi: un peso $P(X = x_i)$ in posizione $x_i$. L'asse sta in equilibrio su un punto d'appoggio in $E(X)$. Se l'istogramma è simmetrico rispetto a un valore $c$, come l'istogramma della somma di due dadi rispetto a 7, allora l'asse sta in equilibrio in $c$, quindi $E(S) = 7$. I valori $c - d$ e $c + d$ hanno la stessa probabilità, e i loro due prodotti danno insieme $2c$ volte quella probabilità.

::: example ex:rvr-max-mean (Il numero maggiore)
Per il numero maggiore $M$ di due dadi, l'@ex:rvr-max dà $P(M = m) = \frac{2m - 1}{36}$. Quindi
$$ E(M) = \frac{1 \cdot 1 + 2 \cdot 3 + 3 \cdot 5 + 4 \cdot 7 + 5 \cdot 9 + 6 \cdot 11}{36} = \frac{161}{36} \approx 4.47. $$
L'istogramma è più alto a destra, e il punto di equilibrio è a destra del valore centrale 3.5. La @fig:rvr-balance lo mostra.
:::

::: figure fig:rvr-balance {fig=s21-rvr-balance width=0.8}
La distribuzione del numero maggiore $M$ di due dadi come pesi su un'asse. L'asse sta in equilibrio sul triangolo in $E(M) = \frac{161}{36} \approx 4.47$.
:::

## Una somma sugli esiti

Possiamo anche sommare sugli esiti, senza la tabella della distribuzione. Questa è la forma che usiamo nelle dimostrazioni.

::: theorem thm:rvr-outcomes (Il valore atteso sugli esiti)
In un modello di probabilità con spazio campionario $\Omega$ e probabilità $p(\omega)$ degli esiti,
$$ E(X) = \sum_{\omega \in \Omega} X(\omega)\, p(\omega). $$
:::

::: proof
Raggruppiamo gli esiti secondo il valore di $X$. Gli esiti con $X(\omega) = x_i$ formano l'evento $\{X = x_i\}$. I loro termini nella somma sono $x_i p(\omega)$, e la loro somma è $x_i P(X = x_i)$. Ogni esito appartiene a uno solo di questi gruppi, quindi la somma su tutti gli esiti è $x_1 P(X = x_1) + \dots + x_k P(X = x_k) = E(X)$.
:::

Per la somma di due dadi, il teorema dà $E(S) = \frac{1}{36} \sum (r + b)$ sulle 36 coppie. Ogni numero da 1 a 6 è il primo numero in 6 coppie e il secondo in altre 6, quindi la somma è $12 \cdot 21 = 252$, e $E(S) = \frac{252}{36} = 7$.

::: proposition prop:rvr-linear (Cambio di scala)
Per ogni variabile aleatoria $X$ e per tutti i numeri $a$ e $b$,
$$ E(aX + b) = aE(X) + b. $$
:::

::: proof
Per il @thm:rvr-outcomes, $E(aX + b) = \sum (aX(\omega) + b)\, p(\omega) = a \sum X(\omega)\, p(\omega) + b \sum p(\omega) = aE(X) + b$, perché i numeri $p(\omega)$ hanno somma 1.
:::

::: example ex:rvr-game-mean (Il gioco equo)
Nell'@ex:rvr-game, la vincita $W$ vale 10 con probabilità $\frac{6}{36} = \frac{1}{6}$ e 0 negli altri casi. Quindi $E(W) = \frac{10}{6} = \frac{5}{3}$, e il guadagno $G = W - 3$ ha $E(G) = \frac{5}{3} - 3 = -\frac{4}{3}$. In media un giocatore perde circa 1.33 per partita, e il banco li guadagna. Un prezzo equo è $\frac{5}{3} \approx 1.67$, il prezzo che rende $E(G) = 0$.
:::

::: pitfall pit:rvr-square (La media del quadrato)
Sam dice: «$E(X) = 3.5$ per un dado, quindi $E(X^2) = 3.5^2 = 12.25$.» Ma per definizione,
$$ E(X^2) = \frac{1 + 4 + 9 + 16 + 25 + 36}{6} = \frac{91}{6} \approx 15.17. $$
La @prop:rvr-linear vale solo per $aX + b$. Per altre regole, come $X^2$, trova i valori della nuova variabile aleatoria e usa di nuovo la definizione. Nota inoltre che $E(X)$ può non essere un valore di $X$: un dado non mostra mai 3.5.
:::

::: check chk:rvr-expected
1. Usa la tua tabella del punto 1 del @chk:rvr-distribution per trovare il numero atteso di sei in due lanci di un dado.
2. Una variabile aleatoria assume i valori $-2$, 0 e 5 con probabilità 0.5, 0.3 e 0.2. Trova $E(X)$ e $E(4X - 1)$.
3. Un biglietto costa 2. Vince 100 con probabilità 0.01, 10 con probabilità 0.05, e niente negli altri casi. Trova il guadagno atteso di un biglietto.
4. Per gli assi $A$ in due carte (@ex:rvr-aces), trova $E(A)$ e semplifica la frazione.
:::
