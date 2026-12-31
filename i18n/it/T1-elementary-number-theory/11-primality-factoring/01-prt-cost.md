---
title: Il costo dell'aritmetica
source: content/T1-elementary-number-theory/11-primality-factoring/01-prt-cost.md
source_hash: "c5060229"
translator: agent
reviewed_by: ""
---

Un test per un intero di 600 cifre va giudicato dal suo costo. Il costo si misura in operazioni sulle cifre: la somma o il prodotto di due cifre, con un riporto, in una base $b$. Sulla carta $b = 10$. Un computer lavora con parole di 64 bit, quindi $b = 2^{64}$, e una parola contiene circa 19 cifre decimali.

::: proposition prop:prt-power-cost (Il costo dell'aritmetica modulare)
Sia $n \geq 2$ un numero con $k$ cifre nella base $b$. Esiste una costante $c$, che non dipende né da $n$ né da $b$, tale che valgono le seguenti disuguaglianze.

1. Una somma o una differenza di due numeri minori di $n$ costa al più $c k$ operazioni sulle cifre.
2. Un prodotto $xy \bmod n$ di due resti costa al più $c k^2$ operazioni sulle cifre.
3. Una potenza $a^e \bmod n$ con $1 \leq e < n$ costa al più $2 c k^3 \log_2 b$ operazioni sulle cifre.
:::

::: proof
La parte 1 è l'addizione in colonna, una cifra e un riporto alla volta. Per la parte 2, il prodotto in colonna forma i $k^2$ prodotti di una cifra di $x$ per una cifra di $y$, e somma $k$ righe spostate. La divisione in colonna di $xy < n^2$ per $n$ trova al più $k + 1$ cifre del quoziente. Ogni cifra viene stimata dalle cifre più significative e verificata con un prodotto e una sottrazione di $k + 1$ cifre, e Knuth dimostra che la stima è sbagliata al più di 2 [@knuth1997]. Quindi anche il resto costa una costante volte $k^2$. Per la parte 3, la @prop:zn-power-cost usa al più $2 \log_2 e$ prodotti modulo $n$, e $\log_2 e < \log_2 n \leq k \log_2 b$.
:::

Quindi raddoppiare il numero di cifre rende una potenza modulare circa otto volte più costosa. Esistono metodi di moltiplicazione più veloci. Il metodo di Karatsuba del 1962 moltiplica due numeri di $k$ cifre con circa $k^{1.585}$ operazioni sulle cifre [@knuth1997], e il pacchetto `math/big` di Go lo usa per numeri lunghi. Per i test di questo capitolo basta la stima data dal calcolo in colonna.

## La divisione per tentativi

Per la @prop:pc-trial-division, un composto $n$ ha un fattore primo $p \leq \sqrt n$. Quindi $n$ è primo se nessun $p \leq \sqrt n$ lo divide. Per un $n$ con $k$ cifre servono fino a circa $10^{k/2}/2$ divisioni per i numeri dispari minori di $\sqrt n$. Dividere solo per i primi aiuta poco: per il Capitolo 10 ce ne sono circa $\sqrt n/\log \sqrt n$.

Per $k = 600$ la divisione per tentativi richiede circa $10^{300}$ divisioni. Una potenza di Fermat $a^{n-1} \bmod n$ richiede circa 4000 prodotti modulo $n$, ognuno di circa $(600/19)^2 \approx 1000$ prodotti tra parole. La @fig:prt-cost confronta i due metodi. La divisione per tentativi richiede un secondo intorno alle 19 cifre, un anno intorno alle 30 cifre, e supera l'età dell'universo intorno alle 53 cifre. Venti potenze modulo $n$ restano sotto il secondo fino a 1000 cifre.

::: figure fig:prt-cost {fig=t1-prt-cost width=0.85}
Un modello del tempo necessario per testare un intero di $k$ cifre, per $10 \leq k \leq 1000$, su un computer che esegue $10^9$ operazioni su parole di 19 cifre al secondo. La divisione per tentativi richiede circa $10^{k/2}/2$ divisioni. Il test di Miller-Rabin con 20 basi richiede 20 potenze modulo $n$. Le rette tratteggiate indicano un secondo, un anno e l'età dell'universo.
:::

Il resto del capitolo sostituisce la ricerca di un divisore con proprietà delle potenze modulo $n$ che valgono per ogni primo. Un test di questo tipo è veloce, e il lavoro consiste nel dimostrare che i numeri composti non lo superano.

::: check chk:prt-cost
1. Quanti elevamenti al quadrato e moltiplicazioni richiede l'@alg:zn-power-mod per $2^{560} \bmod 561$?
2. Quante divisioni per numeri dispari richiede all'incirca la divisione per tentativi per un primo vicino a $10^{20}$?
3. Una potenza modulo un intero di 300 cifre richiede 1 millisecondo. Quanto tempo richiede all'incirca per 600 cifre, secondo la @prop:prt-power-cost?
:::
