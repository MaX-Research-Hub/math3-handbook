---
title: Il massimo comun divisore
source: content/F1-proofs/08-integers/04-gcd.md
source_hash: "02401591"
translator: agent
reviewed_by: ""
---

Vuoi ricoprire un pavimento di 30 per 12 unità con tessere quadrate, tutte della stessa dimensione, senza tagliarne nessuna. Il lato di una tessera deve dividere 30, così che una fila di tessere riempia il muro lungo, e deve dividere 12, così che una colonna riempia il muro corto. Le dimensioni che dividono entrambi sono 1, 2, 3 e 6, e la tessera più grande ha lato 6. Questo numero, il massimo comun divisore di 30 e 12, è l'oggetto di questa sezione. Per numeri piccoli puoi elencare i divisori. Per numeri di cinquanta cifre nessuno può elencarli, e serve un metodo migliore. Euclide ne descrisse uno intorno al 300 a.C., ed è ancora il metodo che usano i computer.

## Divisori comuni

::: definition def:gcd (Massimo comune divisore)
Siano $a$ e $b$ interi. Un intero $d$ con $d \mid a$ e $d \mid b$ è un **divisore comune** di $a$ e $b$. Se $a$ e $b$ non sono entrambi 0, il **massimo comun divisore** $\gcd(a, b)$ è il più grande tra i loro divisori comuni. Poniamo anche $\gcd(0, 0) = 0$.
:::

Il massimo comun divisore esiste. Il numero 1 è un divisore comune, quindi l'insieme dei divisori comuni non è vuoto. Se, per esempio, $a \neq 0$, ogni divisore comune $d$ soddisfa $d \leq \lvert a \rvert$ per la @prop:divides-rules, punto 4, quindi l'insieme è finito, e un insieme finito non vuoto di interi ha un elemento massimo. Poiché 1 è un divisore comune, $\gcd(a, b) \geq 1$ quando $a$ e $b$ non sono entrambi 0. Ogni intero divide 0, quindi $0$ e $0$ non hanno un divisore comune più grande di tutti; il valore $\gcd(0, 0) = 0$ è una convenzione che fa valere senza eccezioni i teoremi che seguono.

::: example ex:div-gcd-small (Alcuni massimi comun divisori)
1. I divisori positivi di 12 sono 1, 2, 3, 4, 6, 12, e quelli di 18 sono 1, 2, 3, 6, 9, 18. Quelli comuni sono 1, 2, 3, 6, quindi $\gcd(12, 18) = 6$.
2. Anche $\gcd(-12, 18) = 6$, poiché $d \mid -12$ se e solo se $d \mid 12$. In generale $\gcd(a, b) = \gcd(\lvert a \rvert, \lvert b \rvert)$, quindi possiamo supporre $a, b \geq 0$.
3. $\gcd(7, 0) = 7$, poiché ogni divisore di 7 divide 0. In generale $\gcd(a, 0) = \lvert a \rvert$.
4. $\gcd(1, b) = 1$ e $\gcd(a, a) = \lvert a \rvert$.
5. $\gcd(15, 28) = 1$: i divisori positivi di 15 sono 1, 3, 5, 15, e di questi solo 1 divide 28.
:::

## Il passo di Euclide

Il metodo di Euclide si fonda su un'osservazione. Se sottrai un multiplo di $b$ da $a$, i divisori comuni con $b$ non cambiano.

::: lemma lem:gcd-step (Passo di Euclide)
Siano $a$, $b$, $q$ e $r$ interi con $a = qb + r$. Allora $a$ e $b$ hanno gli stessi divisori comuni di $b$ e $r$. In particolare $\gcd(a, b) = \gcd(b, r)$.
:::

::: proof
Sia $d$ un divisore comune di $a$ e $b$. Allora $d$ divide $r = a - qb$, per la @prop:divides-rules, punto 3, quindi $d$ è un divisore comune di $b$ e $r$. Viceversa, sia $d$ un divisore comune di $b$ e $r$. Allora $d$ divide $a = qb + r$, per la stessa regola. Quindi le due coppie hanno lo stesso insieme di divisori comuni, e lo stesso elemento massimo. Se $b = r = 0$, allora anche $a = 0$, ed entrambi i membri dell'equazione sono $\gcd(0, 0) = 0$.
:::

::: lean lem:gcd-step
:::

Prendi $a = 30$ e $b = 12$: $30 = 2 \cdot 12 + 6$, quindi $\gcd(30, 12) = \gcd(12, 6)$. Poi $12 = 2 \cdot 6 + 0$, quindi $\gcd(12, 6) = \gcd(6, 0) = 6$. Due divisioni hanno dato la risposta, senza elencare nessun divisore.

## L'algoritmo di Euclide

Ripeti il passo: sostituisci la coppia $(a, b)$ con la coppia $(b, a \bmod b)$, finché il secondo numero è 0. Allora il primo numero è la risposta. Questo è l'**algoritmo di Euclide**.

::: algorithm alg:euclid (Algoritmo di Euclide)
1. dati $a, b \in \mathbb{N}$
2. finché $b \neq 0$
3. | poni $(a, b) = (b, a \bmod b)$
4. restituisci $a$
:::

La @fig:euclid-table mostra l'algoritmo per $a = 252$ e $b = 198$. Fa quattro divisioni, e l'ultimo resto non nullo, 18, è $\gcd(252, 198)$.

::: figure fig:euclid-table {fig=f1-euclid-table width=0.5}
L'algoritmo di Euclide per 252 e 198. Ogni riga è una divisione $a = q \cdot b + r$. Il divisore e il resto di una riga diventano i due numeri della riga successiva, come mostrano le frecce. L'ultimo resto non nullo è $\gcd(252, 198) = 18$.
:::

Controlla la risposta: $252 = 18 \cdot 14$ e $198 = 18 \cdot 11$, quindi 18 è un divisore comune. Che 18 sia il massimo è ciò che dimostra il teorema successivo.

::: theorem thm:euclid-algorithm (L'algoritmo di Euclide è corretto)
Siano $a, b \in \mathbb{N}$. L'@alg:euclid si ferma dopo al massimo $b$ divisioni e restituisce $\gcd(a, b)$.
:::

La dimostrazione che un algoritmo è corretto ha due parti. La prima mostra che l'algoritmo si ferma. La seconda mostra che la risposta è giusta quando si ferma. Per la seconda parte usiamo un invariante di ciclo, come nel Capitolo 7: un enunciato che è vero prima del ciclo e resta vero a ogni giro.

::: proof
L'algoritmo si ferma. Sia $b_0 = b$, e sia $b_k$ il secondo numero della coppia dopo $k$ giri. Ogni giro sostituisce $b_k$ con il resto di una divisione per $b_k$, quindi $0 \leq b_{k+1} < b_k$, purché $b_k \neq 0$. Una lista strettamente decrescente di numeri naturali che parte da $b$ raggiunge 0 dopo al massimo $b$ giri: per induzione su $k$, $b_k \leq b - k$ per ogni giro $k$ che viene eseguito. Quindi il ciclo termina dopo al massimo $b$ giri.

La risposta è giusta. Sia $(a_k, b_k)$ la coppia dopo $k$ giri, con $(a_0, b_0) = (a, b)$. L'invariante è $\gcd(a_k, b_k) = \gcd(a, b)$. Vale per $k = 0$. Se vale dopo il giro $k$ e $b_k \neq 0$, allora $a_k = q b_k + b_{k+1}$ per il quoziente $q$, quindi per il @lem:gcd-step,
$$ \gcd(a_{k+1}, b_{k+1}) = \gcd(b_k, b_{k+1}) = \gcd(a_k, b_k) = \gcd(a, b) . $$
Per induzione, l'invariante vale dopo ogni giro. Quando il ciclo si ferma, dopo il giro $m$, abbiamo $b_m = 0$, e l'algoritmo restituisce $a_m = \gcd(a_m, 0) = \gcd(a, b)$. (Se $a_m = 0$, allora $a = b = 0$, e la risposta è $0 = \gcd(0, 0)$.)
:::

L'algoritmo si può disegnare. Un rettangolo di $a$ per $b$ con $a \geq b$ contiene $q$ quadrati di lato $b$ lungo il lato maggiore, e avanza una striscia di $b$ per $r$. Ripeti il taglio con la striscia. Il lato dell'ultimo quadrato è il massimo comun divisore, come nella @fig:euclid-rectangle: con quel quadrato si ricopre ogni quadrato precedente, quindi tutto il rettangolo, e con un quadrato più grande non si può.

::: figure fig:euclid-rectangle {fig=f1-euclid-rectangle width=0.95}
L'algoritmo di Euclide fatto con i tagli. (a) Un rettangolo di 30 per 12 contiene due quadrati di lato 12, e la striscia di 12 per 6 che avanza contiene due quadrati di lato 6, quindi $\gcd(30, 12) = 6$. (b) Nel rettangolo di 21 per 13 i quadrati hanno lati 13, 8, 5, 3, 2, 1 e 1, quindi $\gcd(21, 13) = 1$. I quadrati più scuri hanno per lato il massimo comun divisore.
:::

In Go l'algoritmo è un ciclo di tre righe. La variabile `steps` conta le divisioni.

```go file=examples/F1/euclid/euclid.go region=gcd
for b != 0 {
    a, b = b, a%b // gcd(a, b) = gcd(b, a mod b)
    steps++
}
return a, steps
```

## Quanto è veloce?

Ogni divisione rende il secondo numero più piccolo, quindi il @thm:euclid-algorithm dà al massimo $b$ divisioni. È una stima molto larga: per numeri di 50 cifre ammette $10^{49}$ divisioni, più di quante un computer possa farne. La realtà è molto migliore, perché i numeri si riducono in fretta.

::: proposition prop:div-euclid-halving (Due giri dimezzano il numero)
Sia $a \geq b \geq 1$. Allora $a \bmod b < a / 2$. Quindi, nell'@alg:euclid, dopo altri due giri il primo numero della coppia è meno della metà di quello di adesso.
:::

::: proof
Sia $r = a \bmod b$. Se $b \leq a/2$, allora $r < b \leq a/2$. Se $b > a/2$, allora $a < 2b$, quindi il quoziente è 1 e $r = a - b < a - a/2 = a/2$. Per la seconda affermazione: dopo un giro la coppia è $(b, r)$ e dopo due giri è $(r, s)$, con $r < a/2$.
:::

Dopo $2k$ giri il primo numero è minore di $a / 2^k$, e un numero naturale minore di 1 è 0. Quindi il numero di divisioni è al massimo circa $2 \log_2 a$. Per $a$ con 50 cifre, $a < 10^{50} < 2^{167}$, e l'algoritmo fa al massimo circa 334 divisioni. La @fig:gcd-steps-cost mostra quante divisioni servono davvero per numeri piccoli.

::: figure fig:gcd-steps-cost {fig=f1-gcd-steps-cost width=1.0}
Il numero di divisioni dell'algoritmo di Euclide. (a) Ogni cella $(a, b)$ con $1 \leq b < a \leq 40$ è colorata secondo il numero di divisioni; i punti segnano le coppie di numeri di Fibonacci consecutivi come $(34, 21)$. (b) Il numero massimo di divisioni sulle coppie $a > b \geq 1$ con $a \leq n$. Cresce di uno a ogni numero di Fibonacci.
:::

Le coppie peggiori sono i numeri di Fibonacci consecutivi del Capitolo 7 (@def:fibonacci). Sulla coppia $(F_{n+1}, F_n)$, ogni quoziente è 1, poiché $F_{n+1} = 1 \cdot F_n + F_{n-1}$, e i resti scendono lungo i numeri di Fibonacci uno alla volta: $(21, 13) \to (13, 8) \to (8, 5) \to \dots$, come nella @fig:euclid-rectangle. Gabriel Lamé dimostrò nel 1844 che queste coppie sono le più lente, e che il numero di divisioni è al massimo cinque volte il numero di cifre decimali del numero più piccolo. L'@exr:div-lame ti guida nella sua dimostrazione.

::: pitfall pit:div-euclid-wrong-pair
Dopo la divisione $a = qb + r$, la coppia successiva è $(b, r)$, non $(a, r)$. La coppia $(a, r)$ può dare una risposta sbagliata. Prendi $a = 8$ e $b = 3$: $8 = 2 \cdot 3 + 2$, e $\gcd(3, 2) = 1 = \gcd(8, 3)$, ma $\gcd(8, 2) = 2$. Il @lem:gcd-step richiede il divisore $b$, perché un divisore comune di $a$ e $r$ divide $qb$, ma non necessariamente $b$.
:::

::: check chk:div-gcd
1. Calcola $\gcd(84, 36)$ elencando i divisori e con l'@alg:euclid.
2. Esegui l'@alg:euclid su $(13, 21)$, con il numero più piccolo per primo. Che cosa succede al primo giro?
3. Quante divisioni fa l'algoritmo su $(55, 34)$? Su $(55, 33)$?
4. Dimostra che $\gcd(n, n + 1) = 1$ con il @lem:gcd-step.
:::
