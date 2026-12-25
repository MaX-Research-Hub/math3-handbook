---
title: Il teorema cinese del resto
source: content/F1-proofs/09-primes-congruences/06-chinese-remainder.md
source_hash: "30bbfb64"
translator: agent
reviewed_by: ""
---

Una donna ha un cesto di uova. Quando le prende a gruppi di tre, ne restano due. Quando le prende a gruppi di cinque, ne restano tre. Quante uova possono esserci? Prova i numeri con resto 3 modulo 5: 3, 8, 13, 18, e così via. I loro resti modulo 3 sono 0, 2, 1, 0, e così via. Quindi 8 uova vanno bene, e vanno bene anche $8 + 15 = 23$, $38$, e ogni numero $\equiv 8 \pmod{15}$. Le due condizioni insieme dicono esattamente una cosa modulo 15.

## Due congruenze insieme

::: theorem thm:chinese-remainder (Teorema cinese del resto)
Siano $m, n \geq 1$ con $\gcd(m, n) = 1$, e siano $a$ e $b$ interi. Esiste un intero $x$ tale che
$$ x \equiv a \pmod{m} \quad \text{e} \quad x \equiv b \pmod{n} . $$
Se $x'$ è un altro intero con questa proprietà, allora $x' \equiv x \pmod{mn}$. Quindi esiste esattamente una soluzione $x$ con $0 \leq x < mn$.
:::

::: proof
Per l'identità di Bézout (@thm:bezout) esistono interi $u$ e $v$ tali che $um + vn = 1$. Allora $vn = 1 - um \equiv 1 \pmod{m}$ e $vn \equiv 0 \pmod{n}$. Allo stesso modo $um \equiv 0 \pmod{m}$ e $um \equiv 1 \pmod{n}$. Sia
$$ x = a \cdot vn + b \cdot um . $$
Modulo $m$ questo dà $a \cdot 1 + b \cdot 0 = a$, e modulo $n$ dà $a \cdot 0 + b \cdot 1 = b$.

Per l'unicità, sia $x'$ una seconda soluzione. Allora $m \mid x' - x$ e $n \mid x' - x$. Poiché $\gcd(m, n) = 1$, anche $mn \mid x' - x$ (@cor:div-coprime-product).
:::

::: lean thm:chinese-remainder
:::

Questo è il **teorema cinese del resto**. Il nome viene dal problema più antico di questo tipo, contenuto nel libro cinese di Sunzi, scritto tra il III e il V secolo. Per le uova, $m = 3$ e $n = 5$, e $2 \cdot 3 + (-1) \cdot 5 = 1$, quindi $u = 2$ e $v = -1$. La dimostrazione dà
$$ x = 2 \cdot (-1) \cdot 5 + 3 \cdot 2 \cdot 3 = -10 + 18 = 8 . $$
La @fig:crt-grid mostra il quadro completo per $m = 3$ e $n = 5$. Metti ogni numero da 0 a 14 nella riga del suo resto modulo 3 e nella colonna del suo resto modulo 5. Ogni cella contiene esattamente un numero, come afferma il teorema.

::: figure fig:crt-grid {fig=f1-crt-grid width=0.55}
I numeri da 0 a 14 in una griglia, secondo i loro resti modulo 3 (righe) e modulo 5 (colonne). Passando da $x$ a $x + 1$ ci si sposta di una riga in basso e di una colonna a destra, e ai bordi si rientra dal lato opposto. Il percorso visita ciascuna delle 15 celle una volta. La cella colorata contiene 8, la risposta al problema delle uova.
:::

La dimostrazione è anche un algoritmo: esegui l'algoritmo di Euclide esteso per trovare $u$ e $v$, poi calcola $x$. In Go:

```go file=examples/F1/crt/crt.go region=crt
// Solve returns the x with 0 <= x < m*n, x = a mod m and x = b mod n. The
// moduli must be coprime, with m, n >= 1; ok is false when gcd(m, n) != 1.
// With u*m + v*n = 1 from the extended algorithm, the number v*n is 1 mod m
// and 0 mod n, and u*m is 0 mod m and 1 mod n. So a*v*n + b*u*m works.
func Solve(a, m, b, n int64) (x int64, ok bool) {
    g, u, v := extendedGCD(m, n)
    if g != 1 {
        return 0, false
    }
    x = mod(a*v, m)*n + mod(b*u, n)*m
    return x % (m * n), true
}
```

Il teorema si estende a più di due congruenze, per induzione sul loro numero.

::: corollary cor:pc-crt-many (Più congruenze)
Siano $n_1, \dots, n_k \geq 1$ a due a due coprimi, cioè $\gcd(n_i, n_j) = 1$ per $i \neq j$. Allora per ogni scelta di interi $a_1, \dots, a_k$ le congruenze $x \equiv a_i \pmod{n_i}$ hanno una soluzione comune, ed essa è unica modulo $n_1 n_2 \cdots n_k$.
:::

::: proof
Per induzione su $k$. Il caso $k = 1$ è ovvio. Per $k \geq 2$, l'ipotesi induttiva fornisce una soluzione $y$ delle prime $k - 1$ congruenze, unica modulo $N = n_1 \cdots n_{k-1}$. Quindi $x$ risolve tutte le $k$ congruenze esattamente quando $x \equiv y \pmod{N}$ e $x \equiv a_k \pmod{n_k}$. Ogni fattore primo di $N$ divide qualche $n_i$ con $i < k$, quindi non divide $n_k$. Quindi $\gcd(N, n_k) = 1$, e il @thm:chinese-remainder fornisce una soluzione, unica modulo $N n_k$.
:::

::: example ex:pc-sunzi (Il problema di Sunzi)
Sunzi chiede un numero con resto 2 nella divisione per 3, resto 3 nella divisione per 5 e resto 2 nella divisione per 7. Le prime due condizioni danno $x \equiv 8 \pmod{15}$, come per le uova. Ora prova $8, 23, 38, \dots$ modulo 7: $8 \equiv 1$ e $23 \equiv 2$. Quindi $x \equiv 23 \pmod{105}$, e 23 è la risposta che Sunzi dà.
:::

## Ancora la funzione phi di Eulero

Il teorema rende facile calcolare $\varphi$. Nella @fig:crt-grid, un numero $x$ è coprimo con 15 esattamente quando è coprimo con 3 e con 5. Cioè quando la sua riga non è la riga 0 e la sua colonna non è la colonna 0. Ci sono $2 \cdot 4 = 8$ celle così, quindi $\varphi(15) = 8 = \varphi(3) \varphi(5)$.

::: proposition prop:pc-phi-multiplicative (Phi di un prodotto)
Se $\gcd(m, n) = 1$, allora $\varphi(mn) = \varphi(m) \varphi(n)$.
:::

::: proof
Mandiamo ogni $x$ con $0 \leq x < mn$ alla coppia $(x \bmod m, x \bmod n)$. Per il @thm:chinese-remainder questa è una biiezione sulle coppie $(r, s)$ con $0 \leq r < m$ e $0 \leq s < n$. Un numero $x$ è coprimo con $mn$ se e solo se è coprimo con $m$ e con $n$, perché un primo divide $mn$ esattamente quando divide $m$ o $n$ (@thm:euclid-lemma). Inoltre $\gcd(x, m) = \gcd(x \bmod m, m)$ (@lem:gcd-step). Quindi la biiezione manda gli $x$ coprimi con $mn$ esattamente sulle coppie con $r$ coprimo con $m$ e $s$ coprimo con $n$. Ci sono $\varphi(m) \varphi(n)$ coppie così.
:::

Per una potenza di un primo $p^k$, i numeri da 1 a $p^k$ che non sono coprimi con $p^k$ sono i multipli di $p$, e ce ne sono $p^{k-1}$. Quindi $\varphi(p^k) = p^k - p^{k-1}$. Con la proposizione puoi calcolare $\varphi(n)$ dalla scomposizione di $n$. Per esempio $\varphi(100) = \varphi(4) \varphi(25) = 2 \cdot 20 = 40$. Per due primi distinti $p$ e $q$,
$$ \varphi(pq) = (p - 1)(q - 1) . $$
Questo caso è alla base della sezione successiva.

::: pitfall pit:pc-crt-coprime
Il teorema richiede moduli coprimi. Le congruenze $x \equiv 1 \pmod{4}$ e $x \equiv 2 \pmod{6}$ non hanno soluzione comune: la prima rende $x$ dispari e la seconda rende $x$ pari. Quando esiste una soluzione per moduli non coprimi, essa è unica solo modulo il minimo comune multiplo, non modulo il prodotto. Inoltre $\varphi(mn) = \varphi(m) \varphi(n)$ non vale senza la condizione: $\varphi(4) = 2$, ma $\varphi(2) \varphi(2) = 1$.
:::

::: check chk:pc-crt
1. Risolvi $x \equiv 1 \pmod{4}$ e $x \equiv 2 \pmod{5}$.
2. Trova il più piccolo $x$ positivo che lascia resto 1 nella divisione per 2, 3, 4, 5 e 6, ed è multiplo di 7.
3. Calcola $\varphi(100)$ in un secondo modo, contando i numeri da 1 a 100 che non sono divisibili né per 2 né per 5.
:::
