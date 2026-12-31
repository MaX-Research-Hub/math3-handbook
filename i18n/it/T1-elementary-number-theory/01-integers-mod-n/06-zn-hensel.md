---
title: Sollevamento a potenze di primi
source: content/T1-elementary-number-theory/01-integers-mod-n/06-zn-hensel.md
source_hash: "7cd9a454"
translator: agent
reviewed_by: ""
---

Per la @prop:zn-root-count, le radici di $f$ modulo $n$ derivano dalle radici modulo le potenze di primi $p^k$ che dividono $n$. Questa sezione le trova a partire dalle radici modulo $p$, una potenza di $p$ alla volta.

## Un passo alla volta

Prendi $x^2 \equiv 2 \pmod 7$. Le sue radici sono 3 e 4, poiché $9 = 7 + 2$ e $16 = 14 + 2$. Una radice modulo 49 deve essere una radice modulo 7, quindi ha la forma $3 + 7t$ oppure $4 + 7t$. Prova $3 + 7t$:
$$ (3 + 7t)^2 - 2 = 7 + 42t + 49t^2 \equiv 7(1 + 6t) \pmod{49} . $$
Questo numero è 0 modulo 49 esattamente quando $1 + 6t \equiv 0 \pmod 7$, cioè $t \equiv 1$. Quindi 10 è una radice modulo 49, e infatti $100 - 2 = 98 = 2 \cdot 49$. La condizione su $t$ era lineare, e il suo coefficiente 6 era la derivata $2x$ in $x = 3$. Questo accade in generale.

Per un polinomio $f(x) = \sum c_k x^k$ a coefficienti interi, la sua derivata è $f'(x) = \sum k c_k x^{k-1}$, di nuovo a coefficienti interi. La formula del binomio dà, per interi $a$ e $h$,
$$ f(a + h) = f(a) + h f'(a) + h^2 g(a, h) , $$
dove $g$ è un polinomio in $a$ e $h$ a coefficienti interi. Non serve nessuna divisione, quindi la formula vale modulo ogni $n$.

::: theorem thm:zn-hensel (Sollevamento di Hensel)
Sia $p$ un primo, sia $f$ a coefficienti interi, sia $j \geq 1$, e sia $f(a) \equiv 0 \pmod{p^j}$ con $p \nmid f'(a)$. Allora tra le $p$ classi $a + t p^j$ con $0 \leq t < p$, esattamente una è una radice di $f$ modulo $p^{j+1}$. Ha
$$ t \equiv -\frac{f(a)}{p^j} \cdot f'(a)^{-1} \pmod p . $$
Quindi ogni radice $a$ modulo $p$ con $p \nmid f'(a)$ è congruente a esattamente una radice modulo $p^k$, per ogni $k \geq 1$.
:::

::: proof
Scrivi $f(a) = c p^j$ e poni $h = t p^j$. Poiché $2j \geq j + 1$, $p^{j+1}$ divide $h^2$, e la formula precedente dà
$$ f(a + t p^j) \equiv p^j (c + t f'(a)) \pmod{p^{j+1}} . $$
Questa è 0 esattamente quando $c + t f'(a) \equiv 0 \pmod p$. Poiché $f'(a)$ è invertibile modulo $p$, per il @thm:zn-linear-congruence esiste esattamente un $t$ modulo $p$, quello dell'enunciato. La nuova radice $a + t p^j$ soddisfa $f'(a + t p^j) \equiv f'(a) \not\equiv 0 \pmod p$, quindi il passo può essere ripetuto da $j = 1$ fino a $j = k - 1$. Una radice modulo $p^k$ che è congruente ad $a$ modulo $p$ si riduce a una radice modulo ogni $p^j$ con $j < k$, quindi è proprio quella che i passi producono.
:::

Questo passo è il **sollevamento di Hensel**. Una radice $a$ con $p \nmid f'(a)$ è una radice semplice modulo $p$. Il teorema dice che una radice semplice si solleva a esattamente una radice modulo ogni potenza di $p$. La sua forma per i numeri $p$-adici è chiamata lemma di Hensel.

::: algorithm alg:zn-hensel (Sollevamento di una radice semplice)
1. dati $f$, un primo $p$, una radice $a$ di $f$ modulo $p$ con $p \nmid f'(a)$, e $k \geq 1$
2. sia $u$ l'inverso di $f'(a)$ modulo $p$, e sia $q = p$
3. ripeti $k - 1$ volte
4. | sia $c = f(a)/q$, calcolato modulo $p$
5. | sostituisci $a$ con $a + q \cdot (-c u \bmod p)$, e $q$ con $qp$
6. restituisci $a$, la radice di $f$ modulo $p^k$ congruente alla $a$ data modulo $p$
:::

L'algoritmo mantiene $u$ fisso, poiché $f'$ della nuova radice è $f'(a)$ modulo $p$. Nel pacchetto Go, l'inverso proviene da `Inverse` della @sec:zn-computing, e `Eval` calcola $f(a)$ modulo $pq$.

```go file=examples/T1/modarith/modarith.go region=hensel
    q := p // a is a root of f modulo q = p^j
    for j := 1; j < k; j++ {
        c := Eval(f, a, q*p) / q // f(a) ≡ c·q (mod pq)
        t := MulMod(p-c, u, p)   // t ≡ -c / f'(a) (mod p)
        a += t * q               // a root modulo pq
        q *= p
    }
    return a, true
```

::: example ex:zn-hensel-two (Le radici quadrate di 2 modulo $7^4$)
Per $f(x) = x^2 - 2$ e $a = 3$, $f'(3) = 6 \equiv -1$, quindi $u = -1$ e $t \equiv c$. Primo passo: $c = 7/7 = 1$, quindi $a = 3 + 7 = 10$. Secondo passo: $f(10) = 98 = 2 \cdot 49$, quindi $a = 10 + 2 \cdot 49 = 108$. Terzo passo: $f(108) = 11662 = 34 \cdot 343$ e $34 \equiv 6$, quindi $a = 108 + 6 \cdot 343 = 2166$. Infatti $2166^2 - 2 = 1954 \cdot 2401$. In base 7 le radici si scrivono $(3)_7$, $(13)_7$, $(213)_7$ e $(6213)_7$: ogni passo aggiunge una cifra a sinistra, come mostra la @fig:zn-hensel-tree.
:::

::: figure fig:zn-hensel-tree {fig=t1-zn-hensel-tree width=0.9}
Le radici di $x^2 \equiv 2$ modulo $7$, $7^2$, $7^3$ e $7^4$, in base 7. Ogni radice modulo $7^j$ ha esattamente una figlia modulo $7^{j+1}$, trovata con una nuova cifra. La radice 3 cresce in 10, 108 e 2166, e la radice 4 in 39, 235 e 235, la cui nuova cifra è 0. Le due radici modulo $7^k$ sommate danno $7^k$.
:::

## Quando la derivata si annulla

Se $p \mid f'(a)$, la dimostrazione mostra che $f(a + t p^j) \equiv f(a) \pmod{p^{j+1}}$ per ogni $t$. Quindi o tutte le $p$ classi $a + t p^j$ sono radici modulo $p^{j+1}$, quando $p^{j+1} \mid f(a)$, oppure nessuna lo è. Le radici possono moltiplicarsi o sparire.

::: example ex:zn-hensel-singular (Le radici quadrate di 1 modulo 16)
Per $f(x) = x^2 - 1$ e $p = 2$, $f'(x) = 2x$ è sempre pari. Modulo 8 le radici sono 1, 3, 5 e 7. Poiché $f(1) = 0$ e $f(7) = 48$ sono multipli di 16, le radici 1 e 7 danno $1, 9$ e $7, 15$ modulo 16. Poiché $f(3) = 8$ e $f(5) = 24$ non lo sono, le radici 3 e 5 non danno niente. Quindi $x^2 \equiv 1 \pmod{16}$ ha di nuovo quattro radici: 1, 7, 9 e 15.
:::

Ora possiamo contare le radici di $x^2 \equiv 1$. Per un primo dispari $p$ le radici $\pm 1$ sono semplici, poiché $f'(\pm 1) = \pm 2$, quindi ci sono due radici modulo ogni $p^k$. Modulo $2^k$ ci sono 1, 2 e 4 radici per $k = 1$, $k = 2$ e $k \geq 3$ (@exr:zn-square-roots-of-one). Per la @prop:zn-root-count, $N(n)$ è una potenza di 2, e la @fig:zn-root-counts mostra i valori per $n \leq 100$.

::: figure fig:zn-root-counts {fig=t1-zn-root-counts width=0.95}
Il numero $N(n)$ di radici di $x^2 \equiv 1 \pmod n$ per $2 \leq n \leq 100$. Ogni potenza di un primo dispari in $n$ raddoppia il conteggio, e la potenza di 2 in $n$ lo moltiplica per 1, 2 o 4. Il valore massimo, 8, si ha in 24, 40, 48, 56, 60, 72, 80, 84, 88 e 96.
:::

::: check chk:zn-hensel
1. Solleva la radice 2 di $x^2 + 1 \equiv 0 \pmod 5$ a una radice modulo 25.
2. Trova le radici di $x^2 \equiv 1 \pmod{36}$.
3. Perché il sollevamento di Hensel non può partire dalla radice 0 di $x^2 \equiv 0 \pmod p$?
:::
