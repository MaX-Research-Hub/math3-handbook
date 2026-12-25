---
title: Usare la scomposizione
source: content/S10-integers-and-rational-numbers/07-prime-factorization/04-using-the-factorization.md
source_hash: "8a5fe34b"
translator: agent
reviewed_by: ""
---

Una maestra vuole disporre 72 sedie in righe uguali. Quanti numeri diversi di righe sono possibili? Ogni numero possibile di righe è un divisore di 72. Potremmo provare tutti i numeri da 1 a 72. La [[factorization-into-primes|scomposizione in fattori primi]] dà un modo più veloce. Poiché $72 = 2^3 \times 3^2$, ogni divisore di 72 è un prodotto di alcuni di questi primi.

::: proposition prop:prm-divisors (I divisori dalla scomposizione)
Sia $n$ un numero naturale maggiore di 1. Un numero naturale $d$ divide $n$ esattamente quando ogni primo di $d$ è un primo di $n$, e nessun primo compare in $d$ più volte che in $n$.
:::

::: proof
Supponiamo che $d$ divida $n$, quindi $n = d \times e$. Scriviamo la scomposizione in fattori primi di $d$ accanto alla scomposizione in fattori primi di $e$. Insieme danno un prodotto di primi uguale a $n$. Per il @thm:prm-fundamental, questa è la scomposizione in fattori primi di $n$. Quindi ogni primo di $d$ compare nella scomposizione di $n$ almeno tante volte quante in $d$. Viceversa, supponiamo che i primi di $d$ siano parte dei primi di $n$. Sia $e$ il prodotto dei primi di $n$ che restano. Allora $d \times e = n$, quindi $d$ divide $n$.
:::

Quindi un divisore di $72 = 2^3 \times 3^2$ ha la forma $2^i \times 3^j$, dove $i$ è 0, 1, 2 o 3, e $j$ è 0, 1 o 2. Qui $2^0$ e $3^0$ valgono 1: il primo non è usato. La @fig:prm-divisors mostra tutti i divisori in una tabella. Sono $4 \times 3 = 12$, quindi la maestra ha 12 scelte.

::: figure fig:prm-divisors {fig=s10-prm-divisors width=0.4}
I divisori di $72 = 2^3 \times 3^2$. Ogni riga usa una potenza di 2, ogni colonna usa una potenza di 3, e ogni casella è il loro prodotto.
:::

::: proposition prop:prm-count (Il numero di divisori)
Se $n = p^a \times q^b$ per due primi diversi $p$ e $q$, allora $n$ ha $(a + 1) \times (b + 1)$ divisori. La stessa regola vale con più primi: aggiungi 1 a ogni esponente e moltiplica.
:::

::: proof
Per la @prop:prm-divisors, un divisore usa il primo $p$ un certo numero di volte, da 0 ad $a$: sono $a + 1$ scelte. Allo stesso modo ci sono $b + 1$ scelte per $q$. Ogni coppia di scelte dà un divisore, e coppie diverse danno divisori diversi, per il @thm:prm-fundamental. Quindi ci sono $(a + 1) \times (b + 1)$ divisori.
:::

## I quadrati

Un quadrato è un numero naturale uguale a $m \times m$ per un numero naturale $m$, come $36 = 6 \times 6$. Guarda le scomposizioni in fattori primi: $36 = 2^2 \times 3^2$ e $144 = 2^4 \times 3^2$. Tutti gli esponenti sono pari.

::: proposition prop:prm-square (Un quadrato ha esponenti pari)
Un numero naturale maggiore di 1 è un quadrato esattamente quando ogni esponente nella sua scomposizione in fattori primi è pari.
:::

::: proof
Se $n = m \times m$, allora la scomposizione in fattori primi di $n$ è la scomposizione di $m$ scritta due volte. Quindi ogni primo compare un numero pari di volte. Viceversa, se ogni esponente di $n$ è pari, mettiamo in $m$ metà dei fattori di ogni primo. Allora $m \times m = n$.
:::

::: example ex:prm-divisors (Divisori e quadrati)
1. $60 = 2^2 \times 3 \times 5$ ha $3 \times 2 \times 2 = 12$ divisori.
2. $2^5 = 32$ ha 6 divisori: 1, 2, 4, 8, 16 e 32.
3. $900 = 2^2 \times 3^2 \times 5^2$ è un quadrato: $900 = 30 \times 30$.
4. $72 = 2^3 \times 3^2$ non è un quadrato, perché l'esponente 3 è dispari. Ma $2 \times 72 = 144 = 12 \times 12$ è un quadrato.
5. Un primo ha esattamente 2 divisori. Il suo esponente è 1, e $1 + 1 = 2$.
:::

::: example ex:prm-divisors-non (Un controesempio)
Ben conta i divisori di $72 = 2^3 \times 3^2$ come $3 \times 2 = 6$. Ha moltiplicato gli esponenti. Ma l'esponente di 2 in un divisore può anche essere 0, quindi ci sono 4 scelte, non 3. Il conto corretto è $(3 + 1) \times (2 + 1) = 12$.
:::

## Un metodo per contare i divisori

::: example ex:prm-method-count (I divisori di 360)
Quanti divisori ha 360? Quali di questi sono quadrati?

Passo 1. Trova la scomposizione in fattori primi: $360 = 2^3 \times 3^2 \times 5$.

Passo 2. Aggiungi 1 a ogni esponente: $3 + 1 = 4$, $2 + 1 = 3$, e $1 + 1 = 2$.

Passo 3. Moltiplica: $4 \times 3 \times 2 = 24$. Quindi 360 ha 24 divisori.

Passo 4. Un divisore quadrato richiede esponenti pari: $2^0$ o $2^2$, poi $3^0$ o $3^2$, poi $5^0$. Questo dà $2 \times 2 \times 1 = 4$ divisori quadrati: 1, 4, 9 e 36.
:::

::: pitfall pit:prm-plus-one (Ricorda l'esponente 0)
In un divisore ogni primo può anche mancare. Per questo aggiungi 1 a ogni esponente prima di moltiplicare. Controlla su un numero piccolo: $4 = 2^2$ ha i 3 divisori 1, 2 e 4, non 2 divisori.
:::

::: check chk:prm-using-the-factorization
1. Elenca tutti i divisori di $2^2 \times 7 = 28$.
2. Quanti divisori ha $2^4 \times 3^3$?
3. $2^6 \times 5^2$ è un quadrato? Se sì, di quale numero?
4. Trova il più piccolo numero naturale che, moltiplicato per $2 \times 3^2 \times 5$, dà un quadrato.
:::
