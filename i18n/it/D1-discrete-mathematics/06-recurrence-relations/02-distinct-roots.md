---
title: Ricorrenze lineari e radici distinte
source: content/D1-discrete-mathematics/06-recurrence-relations/02-distinct-roots.md
source_hash: "7f1668c6"
translator: agent
reviewed_by: ""
---

Le ricorrenze $T_n = 2T_{n-1} + 1$, $L_n = L_{n-1} + n$ e $F_n = F_{n-1} + F_{n-2}$ della Sezione 1 hanno un tratto in comune. Ognuna esprime un termine come somma di multipli fissi dei termini precedenti, più eventualmente un termine che dipende solo da $n$. Questa sezione e le due successive risolvono tutte le ricorrenze di questo tipo.

## Ricorrenze lineari

::: definition def:linear-recurrence (Ricorrenza lineare)
Sia $k \ge 1$, siano $c_1, \dots, c_k$ numeri con $c_k \ne 0$ e sia $(f(n))_{n \ge k}$ una successione. La regola
$$ a_n = c_1 a_{n-1} + c_2 a_{n-2} + \dots + c_k a_{n-k} + f(n) \qquad \text{per } n \ge k $$ {#eq:rec-linear}
è una **ricorrenza lineare** di ordine $k$ a coefficienti costanti. È omogenea quando $f(n) = 0$ per ogni $n$. Una soluzione è una [[sequence|successione]] $(a_n)_{n \ge 0}$ che soddisfa la regola per ogni $n \ge k$.
:::

::: lean def:linear-recurrence
:::

La regola di Fibonacci è omogenea di ordine 2 con $c_1 = c_2 = 1$. La regola di Hanoi ha ordine 1, con $c_1 = 2$ e $f(n) = 1$. La regola $D_n = n D_{n-1} + (-1)^n$ del Capitolo 5 è lineare, ma il suo coefficiente $n$ non è costante, quindi i metodi di questo capitolo non si applicano ad essa. La regola $a_n = a_{n-1}^2$ non è lineare. La condizione $c_k \ne 0$ dice che la regola risale esattamente $k$ posti.

::: proposition prop:rec-solutions (Soluzioni di una ricorrenza lineare)
Prendi una ricorrenza lineare di ordine $k$.

1. Per ogni scelta di numeri $u_0, \dots, u_{k-1}$, la ricorrenza ha esattamente una soluzione con $a_i = u_i$ per $i = 0, \dots, k - 1$.
2. Se la ricorrenza è omogenea, $(a_n)$ e $(b_n)$ sono soluzioni e $s$ e $t$ sono numeri, allora $(s a_n + t b_n)$ è una soluzione.
:::

::: proof
La parte 1 è una [[recursive-definition|definizione ricorsiva]] con $k$ valori iniziali: la regola determina ogni termine a partire dai precedenti, quindi esiste esattamente una successione di questo tipo (@prop:recursion-unique). Per la parte 2, moltiplica la regola per $a_n$ per $s$ e quella per $b_n$ per $t$, e somma.
:::

::: lean prop:rec-solutions
:::

Quindi una soluzione è determinata dai suoi primi $k$ termini, e risolvere una ricorrenza significa trovare una formula per la soluzione dati i primi termini. La parte 2 ci permette di costruire soluzioni a partire da soluzioni semplici.

## Soluzioni geometriche

Quali successioni geometriche $a_n = r^n$, con $r \ne 0$, soddisfano una ricorrenza lineare omogenea? Sostituisci $r^n$ nell'@eq:rec-linear con $f = 0$:
$$ r^n - c_1 r^{n-1} - \dots - c_k r^{n-k} = r^{n-k} \left( r^k - c_1 r^{k-1} - \dots - c_{k-1} r - c_k \right) . $$
Questa espressione è zero per ogni $n \ge k$ esattamente quando il polinomio tra parentesi si annulla in $r$.

::: definition def:recurrence-characteristic-polynomial (Polinomio caratteristico)
Il **polinomio caratteristico di una ricorrenza** @eq:rec-linear è
$$ p(x) = x^k - c_1 x^{k-1} - c_2 x^{k-2} - \dots - c_{k-1} x - c_k . $$
:::

::: lean def:recurrence-characteristic-polynomial
:::

Il termine noto di $p$ è $-c_k \ne 0$, quindi 0 non è radice di $p$. La regola $F_n = F_{n-1} + F_{n-2}$ ha polinomio caratteristico $x^2 - x - 1$, e $a_n = 5a_{n-1} - 6a_{n-2}$ ha $x^2 - 5x + 6 = (x - 2)(x - 3)$. Per scrivere $p$, porta tutti i termini della regola a sinistra e sostituisci $a_{n-i}$ con $x^{k-i}$.

::: proposition prop:rec-geometric-solution (Soluzioni geometriche)
Sia $r \ne 0$. La successione $(r^n)$ soddisfa la ricorrenza omogenea di polinomio caratteristico $p$ se e solo se $p(r) = 0$.
:::

::: proof
Per il calcolo precedente, i due membri della regola in $n$ differiscono di $r^{n-k} p(r)$, e $r^{n-k} \ne 0$.
:::

::: lean prop:rec-geometric-solution
:::

Quindi $2^n$ e $3^n$ soddisfano $a_n = 5a_{n-1} - 6a_{n-2}$, e per la @prop:rec-solutions lo soddisfa anche $b_1 2^n + b_2 3^n$ per ogni scelta di numeri $b_1$ e $b_2$. Sono queste tutte le soluzioni? Sì, e il motivo è che ce ne sono abbastanza per ottenere qualsiasi coppia di valori iniziali.

## Il teorema

::: theorem thm:distinct-roots-solution (Radici distinte)
Sia data una ricorrenza lineare omogenea di ordine $k$ il cui polinomio caratteristico ha $k$ radici distinte $r_1, \dots, r_k$, reali o complesse. Allora una successione $(a_n)$ è soluzione se e solo se esistono numeri $b_1, \dots, b_k$ tali che
$$ a_n = b_1 r_1^n + b_2 r_2^n + \dots + b_k r_k^n \qquad \text{per ogni } n \ge 0 . $$
:::

::: proof
Le successioni di questa forma sono soluzioni, per la @prop:rec-geometric-solution e la parte 2 della @prop:rec-solutions. Dimostriamo qui il viceversa per $k = 2$, e per ogni $k$ nella Sezione 3, come caso del @thm:repeated-roots-solution.

Sia $k = 2$, con radici $r_1 \ne r_2$, e sia $(a_n)$ una soluzione. Cerchiamo $b_1$ e $b_2$ tali che
$$ b_1 + b_2 = a_0 , \qquad b_1 r_1 + b_2 r_2 = a_1 . $$
Sottrai $r_1$ volte la prima equazione dalla seconda: $b_2 (r_2 - r_1) = a_1 - r_1 a_0$. Poiché $r_2 \ne r_1$, questo determina $b_2$, e poi $b_1 = a_0 - b_2$. Con questi numeri la successione $b_1 r_1^n + b_2 r_2^n$ è una soluzione con gli stessi primi due termini di $(a_n)$. Per la parte 1 della @prop:rec-solutions le due successioni sono uguali.
:::

::: lean thm:distinct-roots-solution
:::

La dimostrazione è anche il metodo. Per risolvere una ricorrenza omogenea:

1. scrivi il polinomio caratteristico e trova le sue radici;
2. se le radici sono distinte, scrivi la soluzione come $b_1 r_1^n + \dots + b_k r_k^n$ con coefficienti $b_i$ incogniti;
3. determina i $b_i$ dai valori iniziali, che forniscono $k$ equazioni lineari.

::: example ex:rec-two-roots (Due radici)
Risolvi $a_n = a_{n-1} + 6 a_{n-2}$ per $n \ge 2$, con $a_0 = 1$ e $a_1 = 8$. Il polinomio caratteristico è $x^2 - x - 6 = (x - 3)(x + 2)$, con radici 3 e $-2$. Quindi $a_n = b_1 3^n + b_2 (-2)^n$, e i valori iniziali danno $b_1 + b_2 = 1$ e $3b_1 - 2b_2 = 8$. Allora $5b_1 = 10$, da cui $b_1 = 2$, $b_2 = -1$ e
$$ a_n = 2 \cdot 3^n - (-2)^n . $$
Verifica: la regola dà $a_2 = 8 + 6 = 14$, e la formula dà $18 - 4 = 14$. Per $n$ grande il termine $2 \cdot 3^n$ è molto più grande dell'altro, quindi $a_n$ cresce come $3^n$.
:::

La radice di valore assoluto massimo determina la velocità di crescita di una soluzione, a meno che il suo coefficiente sia zero. Una radice negativa fa alternare il segno del proprio termine.

## Radici complesse

Le radici del polinomio caratteristico possono essere numeri complessi, anche quando i coefficienti sono reali. Il teorema e la sua dimostrazione valgono ancora, poiché la dimostrazione usa solo le regole dell'aritmetica, che i numeri complessi soddisfano. La soluzione di una ricorrenza con valori iniziali reali è reale, anche quando la formula usa numeri complessi.

::: example ex:rec-complex-roots (Una regola con periodo 6)
Sia $a_n = a_{n-1} - a_{n-2}$, con $a_0 = 0$ e $a_1 = 1$. I termini sono
$$ 0, 1, 1, 0, -1, -1, 0, 1, 1, 0, \dots , $$
e si ripetono dopo sei passi: $a_{n+3} = a_{n+2} - a_{n+1} = -a_n$, quindi $a_{n+6} = a_n$. Il polinomio caratteristico $x^2 - x + 1$ ha radici $\omega = \frac{1 + i\sqrt{3}}{2}$ e $\bar\omega = \frac{1 - i\sqrt{3}}{2}$. I valori iniziali danno $b_1 + b_2 = 0$ e $b_1 \omega + b_2 \bar\omega = 1$, da cui $b_1 = 1/(\omega - \bar\omega) = 1/(i\sqrt{3})$ e $b_2 = -b_1$. Quindi
$$ a_n = \frac{\omega^n - \bar\omega^n}{i \sqrt{3}} . $$
Le radici stanno sulla circonferenza unitaria, e $\omega^3 = -1$, quindi $\omega^6 = 1$, il che spiega il periodo.
:::

La @fig:rec-roots mostra le radici di tre regole. Le radici della regola di Fibonacci sono reali e distinte; le studiamo nella Sezione 5. La regola del secondo riquadro ha una radice doppia, e il @thm:distinct-roots-solution non si applica ad essa. La sezione successiva tratta questo caso.

::: figure fig:rec-roots {fig=d1-characteristic-roots width=0.9}
Le radici di tre polinomi caratteristici come punti del piano. Nel primo riquadro: $\phi$ e $\psi$ per la regola di Fibonacci, come nella Sezione 5. Nel secondo: la radice doppia 2 di $x^2 - 4x + 4$, disegnata con un anello. Nel terzo: le radici $\omega$ e $\bar\omega$ di $x^2 - x + 1$ sulla circonferenza unitaria, per la regola dell'@ex:rec-complex-roots.
:::

::: check chk:rec-distinct
1. Scrivi il polinomio caratteristico di $a_n = 7a_{n-1} - 12a_{n-2}$ e le sue radici.
2. Risolvi questa ricorrenza con $a_0 = 2$ e $a_1 = 7$.
3. Quali successioni geometriche $r^n$ soddisfano $a_n = 4a_{n-2}$?
:::
