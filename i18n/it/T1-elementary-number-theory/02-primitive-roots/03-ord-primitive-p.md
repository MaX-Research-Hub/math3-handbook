---
title: Radici primitive modulo un primo
source: content/T1-elementary-number-theory/02-primitive-roots/03-ord-primitive-p.md
source_hash: "3fb6f3e0"
translator: agent
reviewed_by: ""
---

Un elemento invertibile le cui potenze danno tutti gli elementi invertibili è il più utile di tutti. Questa sezione mostra che ogni primo ne ha uno, e dà un criterio rapido e un programma per trovarlo.

::: definition def:ord-primitive-root (Radice primitiva)
Sia $n \geq 2$. Un intero $g$ con $\gcd(g, n) = 1$ è una **radice primitiva** modulo $n$ se $\operatorname{ord}_n(g) = \varphi(n)$.
:::

Se $g$ è una radice primitiva modulo $n$, allora le $\varphi(n)$ potenze $1, g, \dots, g^{\varphi(n)-1}$ sono elementi invertibili distinti per la @prop:ord-divides. Esistono solo $\varphi(n)$ elementi invertibili, quindi ogni elemento invertibile è una potenza di $g$. Modulo 11, 2 è una radice primitiva, e 3 non lo è.

::: theorem thm:ord-primitive-p (Radici primitive modulo un primo)
Ogni primo $p$ ha una radice primitiva. Esistono esattamente $\varphi(p - 1)$ radici primitive modulo $p$ tra $1, \dots, p - 1$. Se $g$ è una di queste, le altre sono le potenze $g^k$ con $1 \leq k < p - 1$ e $\gcd(k, p - 1) = 1$.
:::

::: proof
Prendi $d = p - 1$ nella @prop:ord-count-of-order-d: ci sono $\varphi(p - 1) \geq 1$ elementi invertibili di ordine $p - 1$. Ogni elemento invertibile è una potenza $g^k$ con $0 \leq k < p - 1$, e per la @prop:ord-order-of-power ha ordine $p - 1$ esattamente quando $\gcd(k, p - 1) = 1$.
:::

Modulo 11 ci sono $\varphi(10) = 4$ radici primitive: $2$, $2^3 = 8$, $2^7 \equiv 7$ e $2^9 \equiv 6$. Modulo 13 ce ne sono $\varphi(12) = 4$: 2, 6, 7 e 11. La dimostrazione non ci dice come trovarne una. Le conta, e il conteggio mostra che sono numerose. Sono la frazione $\varphi(p - 1)/(p - 1)$ di tutti gli elementi invertibili, che è almeno un quarto quando $p - 1$ ha solo i fattori primi 2 e 3.

## Un criterio per le radici primitive

Per verificare che $g$ è una radice primitiva calcolando tutte le sue potenze servono $p - 2$ moltiplicazioni. Bastano poche potenze.

::: proposition prop:ord-test (Un criterio per le radici primitive)
Sia $n \geq 2$ e $\gcd(g, n) = 1$. Allora $g$ è una radice primitiva modulo $n$ se e solo se
$$
g^{\varphi(n)/q} \not\equiv 1 \pmod n
$$
per ogni primo $q$ che divide $\varphi(n)$.
:::

::: proof
Sia $d = \operatorname{ord}_n(g)$, un divisore di $\varphi(n)$. Se $d = \varphi(n)$, allora $d$ non divide $\varphi(n)/q$, quindi $g^{\varphi(n)/q} \not\equiv 1$ per la @prop:ord-divides. Se $d < \varphi(n)$, allora $\varphi(n)/d > 1$ ha un fattore primo $q$. Questo $q$ divide $\varphi(n)$, e $d$ divide $\varphi(n)/q$, quindi $g^{\varphi(n)/q} \equiv 1$.
:::

::: example ex:ord-test-41 (La radice primitiva minima modulo 41)
Qui $p - 1 = 40 = 2^3 \cdot 5$, quindi proviamo gli esponenti $40/2 = 20$ e $40/5 = 8$. Poiché $2^{10} = 1024 = 25 \cdot 41 - 1$, ottieni $2^{20} \equiv 1$, e 2 non funziona. Poiché $3^4 = 81 \equiv -1$, ottieni $3^8 \equiv 1$, e 3 non funziona. Neppure il quadrato $4 = 2^2$ funziona, perché $4^{20} = 2^{40}$. Per 5, $5^4 = 625 \equiv 10$ e $5^{20} = (5^4)^5 \equiv 10^5 \equiv 1$, e 5 non funziona. Per 6, $6^2 \equiv -5$, $6^4 \equiv 25$, $6^8 \equiv 625 \equiv 10$ e $6^{20} = (6^4)^5 \equiv 25^5 \equiv -1$. Quindi 6 è la radice primitiva minima modulo 41.
:::

Il criterio richiede i fattori primi di $\varphi(n)$. Per un primo $p$ con centinaia di cifre, fattorizzare $p - 1$ può essere difficile. Per questo i programmi che hanno bisogno di una radice primitiva spesso scelgono $p$ con $p - 1 = 2q$ per un primo $q$. Allora $g$ è una radice primitiva esattamente quando $g^2 \not\equiv 1$ e $g^q \not\equiv 1$.

## Due algoritmi

La stessa idea calcola l'ordine di qualsiasi elemento invertibile. Si parte da $k = \varphi(n)$. Per ogni primo $q$ di $\varphi(n)$, si divide $k$ per $q$ finché $q \mid k$ e $a^{k/q} \equiv 1$.

::: algorithm alg:ord-order (L'ordine dai fattori di phi(n))
1. dati $n \geq 2$, un elemento invertibile $a$, e i primi $q_1, \dots, q_r$ che dividono $\varphi(n)$
2. sia $k = \varphi(n)$
3. per $i = 1$ a $r$
4. | finché $q_i \mid k$ e $a^{k/q_i} \equiv 1 \pmod n$
5. | | sostituisci $k$ con $k/q_i$
6. restituisci $k$, che è $\operatorname{ord}_n(a)$
:::

A ogni passo $a^k \equiv 1$, quindi l'ordine divide $k$. Quando il ciclo per $q_i$ termina, l'esponente di $q_i$ in $k$ è uguale al suo esponente nell'ordine, e i passi successivi non lo modificano. Quindi il risultato è l'ordine. La funzione Go `Order` del pacchetto `modarith` segue l'algoritmo, con $\varphi(n)$ e i suoi primi ottenuti con divisioni per tentativi.

```go file=examples/T1/modarith/order.go region=order
    k := Phi(n) // a^k ≡ 1 by Euler's theorem
    qs, _ := Factor(k)
    for _, q := range qs {
        for k%q == 0 && PowMod(a, k/q, n) == 1 {
            k /= q // a^(k/q) ≡ 1 too, so the order divides k/q
        }
    }
    return k, true
```

Per trovare la radice primitiva minima modulo $p$, prova $g = 2, 3, \dots$ con il criterio della @prop:ord-test.

::: algorithm alg:ord-primitive-root (La radice primitiva minima modulo p)
1. dati un primo dispari $p$ e i primi $q_1, \dots, q_r$ che dividono $p - 1$
2. per $g = 2, 3, \dots$
3. | se $g^{(p-1)/q_i} \not\equiv 1 \pmod p$ per $i = 1, \dots, r$, restituisci $g$
:::

```go file=examples/T1/modarith/order.go region=primroot
    qs, _ := Factor(p - 1)
    for g := uint64(2); ; g++ {
        ok := true
        for _, q := range qs {
            if PowMod(g, (p-1)/q, p) == 1 {
                ok = false // the order of g divides (p-1)/q
                break
            }
        }
        if ok {
            return g
        }
    }
```

Il ciclo termina, per il @thm:ord-primitive-p. Le radici primitive minime dei primi minori di 100 sono

$$
\begin{array}{c|ccccccccccccc} p & 3 & 5 & 7 & 11 & 13 & 17 & 19 & 23 & 29 & 31 & 37 & 41 & 43 \\ g & 2 & 2 & 3 & 2 & 2 & 3 & 2 & 5 & 2 & 3 & 2 & 6 & 3 \\ \hline p & 47 & 53 & 59 & 61 & 67 & 71 & 73 & 79 & 83 & 89 & 97 & & \\ g & 5 & 2 & 2 & 2 & 2 & 7 & 5 & 3 & 2 & 3 & 5 & & \end{array}
$$

La @fig:ord-least-root rappresenta la radice primitiva minima di ogni primo minore di 1000. Di solito è piccola, e il valore massimo in questo intervallo è 21, per $p = 409$. Non si conosce una formula per essa, e a dicembre 2026 non c'è una dimostrazione pubblicata che sia minore di una potenza fissa di $\log p$ per ogni $p$ dispari.

::: figure fig:ord-least-root {fig=t1-ord-least-root width=0.95}
La radice primitiva minima $g(p)$ di ogni primo $p < 1000$. La maggior parte dei valori è 2, 3, 5 o 6. Il massimo è $g(409) = 21$ (arancione).
:::

::: check chk:ord-primitive-p
1. Trova tutte le radici primitive modulo 7.
2. Usa la @prop:ord-test per dimostrare che 2 è una radice primitiva modulo 29.
3. Sapendo che 3 è una radice primitiva modulo 17, elenca tutte le radici primitive modulo 17.
:::
