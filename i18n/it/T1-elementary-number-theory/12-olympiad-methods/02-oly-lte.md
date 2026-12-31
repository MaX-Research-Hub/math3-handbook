---
title: Il sollevamento dell'esponente
source: content/T1-elementary-number-theory/12-olympiad-methods/02-oly-lte.md
source_hash: "968349b9"
translator: agent
reviewed_by: ""
---

Quanti fattori 3 ha $2^n + 1$ per $n$ dispari? Scrivi $2^n + 1 = 2^n - (-1)^n$. Qui $3 = 2 - (-1)$, e la risposta è $1 + v_3(n)$, dove $v_p(m)$ è l'esponente di $p$ in $m$ (@def:cheb-valuation). La @fig:oly-lte verifica questo per $n \leq 40$. La regola generale è il **lemma del sollevamento dell'esponente**.

::: theorem thm:oly-lte (Il lemma del sollevamento dell'esponente)
Sia $p$ un primo dispari e siano $a$ e $b$ interi con $p \mid a - b$ e $p \nmid ab$. Allora per ogni $n \geq 1$
$$
v_p(a^n - b^n) = v_p(a - b) + v_p(n) .
$$
:::

::: proof
Scrivi $a^n - b^n = (a - b) S_n$ con $S_n = a^{n-1} + a^{n-2} b + \cdots + b^{n-1}$. Per trovare $v_p(S_n)$ servono due casi.

Se $p \nmid n$: poiché $a \equiv b \pmod p$, ognuno degli $n$ termini di $S_n$ è $\equiv b^{n-1}$, quindi $S_n \equiv n b^{n-1} \not\equiv 0 \pmod p$ e $v_p(S_n) = 0$.

Se $n = p$: scrivi $a = b + t$ con $p \mid t$. Per la formula del binomio $a^j \equiv b^j + j t b^{j-1} \pmod{p^2}$, poiché gli altri termini contengono $t^2$. Sommando i termini $a^j b^{p-1-j}$ di $S_p$ si ottiene
$$
S_p \equiv p b^{p-1} + t b^{p-2} (0 + 1 + \cdots + (p - 1)) = p b^{p-1} + t b^{p-2} \cdot p \cdot \tfrac{p - 1}{2} \pmod{p^2} .
$$
Poiché $p$ è dispari, $\frac{p-1}{2}$ è un intero, quindi l'ultimo termine è un multiplo di $pt$ e di $p^2$. Quindi $S_p \equiv p b^{p-1} \pmod{p^2}$ e $v_p(S_p) = 1$.

Quindi $v_p(a^n - b^n) = v_p(a - b)$ se $p \nmid n$, e $v_p(a^p - b^p) = v_p(a - b) + 1$. In generale scrivi $n = p^k m$ con $p \nmid m$. La coppia $a^{p^j}, b^{p^j}$ soddisfa di nuovo le ipotesi, quindi applicando il caso $n = p$ per $j = 0, \dots, k - 1$ e poi il caso $p \nmid m$ si aggiunge $k = v_p(n)$ a $v_p(a - b)$.
:::

::: figure fig:oly-lte {fig=t1-oly-lte width=0.85}
Le barre rappresentano $v_3(2^n - (-1)^n)$ per $n = 1, \dots, 40$, calcolate dagli interi. I punti sono $1 + v_3(n)$, come prevede il lemma con $a = 2$, $b = -1$ e $v_3(a - b) = 1$. La barra in $n = 27$ raggiunge 4.
:::

Il passo $n = p$ è la @prop:ord-lift-step in un'altra forma. Per $p = 2$ non funziona, poiché $3^2 - 1 = 8$ ha tre fattori 2, non $v_2(3 - 1) + v_2(2) = 2$. Il caso pari ha un termine in più.

::: theorem thm:oly-lte-two (Il lemma per $p = 2$)
Siano $a$ e $b$ interi dispari. Se $n$ è dispari, allora $v_2(a^n - b^n) = v_2(a - b)$. Se $n$ è pari, allora
$$
v_2(a^n - b^n) = v_2(a - b) + v_2(a + b) + v_2(n) - 1 .
$$
:::

Il caso dispari si dimostra come sopra, poiché $S_n$ è allora una somma di $n$ termini dispari. L'@exr:oly-lte-two dimostra il caso pari a partire dalla scomposizione $a^{2m} - b^{2m} = (a^m - b^m)(a^m + b^m)$. Per esempio, $v_2(3^n - 1) = 1$ per $n$ dispari e $v_2(3^n - 1) = v_2(n) + 2$ per $n$ pari.

## Usare il lemma

Il lemma trasforma una domanda sulla divisibilità in un confronto tra esponenti. Il numero $R_n = 11\ldots1$ con $n$ cifre 1 è $(10^n - 1)/9$. Con $a = 10$, $b = 1$ e $v_3(10 - 1) = 2$ il lemma dà $v_3(10^n - 1) = 2 + v_3(n)$, quindi $v_3(R_n) = v_3(n)$. Quindi $3^k \mid R_n$ esattamente quando $3^k \mid n$. Per esempio $R_9 = 111111111 = 3^2 \cdot 37 \cdot 333667$.

Il lemma dà anche gli ordini modulo potenze di un primo. Sia $p$ dispari, $p \nmid a$, sia $d$ l'ordine di $a$ modulo $p$ e sia $s = v_p(a^d - 1)$. Una potenza $a^n$ con $p^k \mid a^n - 1$ richiede $d \mid n$, e allora $v_p(a^n - 1) = s + v_p(n/d)$. Quindi per $k \geq s$ l'ordine di $a$ modulo $p^k$ è $d p^{k-s}$. Per $a = 2$ e $p = 3$ si ha $d = 2$ e $s = v_3(3) = 1$, quindi 2 ha ordine $2 \cdot 3^{k-1} = \varphi(3^k)$ ed è una radice primitiva modulo ogni potenza di 3.

La funzione Go seguente confronta i due membri del lemma per tutti i casi piccoli, come nell'@alg:oly-lte-check. Il test la esegue per $p \leq 11$, $|a|, |b| \leq 20$ e $n \leq 30$, cioè 26280 casi, e per $p = 2$ nella forma del @thm:oly-lte-two.

::: algorithm alg:oly-lte-check (Verifica del lemma)
1. dati gli intervalli per $a$, $b$, $n$ e il primo dispari $p$
2. per ogni $a$, $b$ con $p \mid a - b$ e $p \nmid ab$, e ogni $n$
3. | calcola $v_p(a^n - b^n)$ dividendo per $p$ finché è possibile
4. | se differisce da $v_p(a - b) + v_p(n)$, segnala $(a, b, n, p)$
:::

```go file=examples/T1/olympiad/olympiad.go region=lte-check
// LTE compares the two sides of the lifting the exponent lemma for an odd
// prime p with p | a - b and p ∤ ab: it returns v_p(a^n - b^n) and
// v_p(a - b) + v_p(n). The lemma says that they are equal.
func LTE(a, b int64, n int, p int64) (left, right int) {
    left = V(diff(a, b, n), p)
    right = V(big.NewInt(a-b), p) + V(big.NewInt(int64(n)), p)
    return left, right
}

// LTETwo does the same for p = 2, with a and b odd and n even: the right
// side is v_2(a - b) + v_2(a + b) + v_2(n) - 1.
func LTETwo(a, b int64, n int) (left, right int) {
    left = V(diff(a, b, n), 2)
    right = V(big.NewInt(a-b), 2) + V(big.NewInt(a+b), 2) + V(big.NewInt(int64(n)), 2) - 1
    return left, right
}
```

::: check chk:oly-lte
1. Trova $v_7(8^{49} - 1)$ e $v_5(6^{100} - 1)$.
2. Trova $v_2(5^{12} - 1)$ con il @thm:oly-lte-two e verifica scomponendo $5^{12} - 1 = 244140624$.
3. Perché il @thm:oly-lte richiede $p \nmid ab$? Prova con $p = 3$, $a = 6$, $b = 3$, $n = 3$.
:::
