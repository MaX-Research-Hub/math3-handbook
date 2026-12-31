---
title: Dimostrazioni di primalità
source: content/T1-elementary-number-theory/11-primality-factoring/05-prt-proofs.md
source_hash: "0a7fe16d"
translator: agent
reviewed_by: ""
---

I test visti finora dimostrano che un numero è composto. Per dimostrare che $n$ è primo, basta trovare un elemento invertibile di ordine $n - 1$, poiché allora tutti i numeri $1, \dots, n - 1$ sono invertibili. Gli ordini del Capitolo 2 permettono di verificarlo quando i fattori di $n - 1$ sono noti.

## Lucas e Pocklington

::: theorem thm:prt-lucas (Test di Lucas)
Sia $n \geq 2$ e sia $a$ un intero tale che $a^{n-1} \equiv 1 \pmod n$ e $a^{(n-1)/q} \not\equiv 1 \pmod n$ per ogni primo $q \mid n - 1$. Allora $n$ è primo.
:::

::: proof
Per la prima congruenza $a$ è invertibile. Per la @prop:ord-divides il suo ordine divide $n - 1$ ma nessuno dei numeri $(n - 1)/q$, quindi è $n - 1$, come nella @prop:ord-test. L'ordine divide anche $\varphi(n)$ per la @prop:euler-theorem, quindi $n - 1 \leq \varphi(n)$. Allora ogni $k$ con $1 \leq k \leq n - 1$ è coprimo con $n$, e $n$ è primo.
:::

Questo è il **test di Lucas**, che Lucas diede nel 1876 [@lucas1878]. Richiede i fattori primi di $n - 1$, e questi sono noti per numeri costruiti appositamente per averli, come $k \cdot 2^m + 1$. Basta anche una scomposizione parziale.

::: theorem thm:prt-pocklington (Test di Pocklington)
Sia $n - 1 = FR$ con $F \geq \sqrt n$, dove i fattori primi di $F$ sono noti. Supponi che per ogni primo $q \mid F$ esista $a_q$ tale che $a_q^{n-1} \equiv 1 \pmod n$ e $\gcd(a_q^{(n-1)/q} - 1, n) = 1$. Allora $n$ è primo.
:::

::: proof
Sia $p$ un fattore primo di $n$ e sia $q^e$ una potenza di un primo che divide esattamente $F$. L'ordine di $a_q$ modulo $p$ divide $n - 1$ ma non $(n - 1)/q$, poiché $p \nmid a_q^{(n-1)/q} - 1$. Quindi $q^e$ divide tale ordine, che a sua volta divide $p - 1$. Quindi $F \mid p - 1$, e $p > F \geq \sqrt n$. Un numero composto $n$ ha un fattore primo $p \leq \sqrt n$ per la @prop:pc-trial-division, quindi $n$ è primo.
:::

Pocklington pubblicò il test nel 1914 [@pocklington1914]. Il test dimostra la primalità di un primo $p$ quando sono noti i fattori per circa metà delle cifre di $p - 1$.

Per i numeri di Fermat $F_n = 2^{2^n} + 1$ della @sec:rcp-applications, $F_n - 1$ è una potenza di 2, e una sola base basta.

::: proposition prop:prt-pepin (Test di Pépin)
Sia $n \geq 1$. Allora $F_n$ è primo se e solo se $3^{(F_n - 1)/2} \equiv -1 \pmod{F_n}$.
:::

::: proof
La @sec:rcp-applications dimostra la congruenza quando $F_n$ è primo. Viceversa, se vale, allora $3^{F_n - 1} \equiv 1$. L'unico fattore primo di $F_n - 1 = 2^{2^n}$ è 2 e $3^{(F_n - 1)/2} \equiv -1 \not\equiv 1$. Quindi $F_n$ è primo per il @thm:prt-lucas.
:::

Pépin diede il test nel 1877 [@pepin1877]. Richiede $2^n - 1$ elevamenti al quadrato modulo $F_n$. I **numeri di Fermat** $F_0, \dots, F_4$ sono primi, e non si conosce nessun altro primo di Fermat.

## I numeri di Mersenne

Per la @prop:arf-mersenne-prime-exponent, $M_p = 2^p - 1$ può essere primo solo se $p$ è primo. Qui $M_p + 1$ è una potenza di 2, e un test di Lucas, messo nella sua forma definitiva da Lehmer nel 1930, ne fa uso [@lucas1878; @lehmer1930].

::: theorem thm:prt-lucas-lehmer (Test di Lucas-Lehmer)
Sia $p$ un primo dispari. Sia $s_0 = 4$ e $s_{k+1} = s_k^2 - 2$ per $k \geq 0$. Allora $M_p$ è primo se e solo se $M_p \mid s_{p-2}$.
:::

::: proof
Qui è dimostrato che da $M_p \mid s_{p-2}$ segue che $M = M_p$ è primo. Il viceversa è l'@exr:prt-ll-converse. Sia $\omega = 2 + \sqrt 3$ e $\bar\omega = 2 - \sqrt 3$, quindi $\omega \bar\omega = 1$. Per induzione $s_k = \omega^{2^k} + \bar\omega^{2^k}$, poiché
$$
\big(\omega^{2^k} + \bar\omega^{2^k}\big)^2 - 2 = \omega^{2^{k+1}} + \bar\omega^{2^{k+1}} + 2(\omega \bar\omega)^{2^k} - 2 .
$$
Supponi che $M$ sia composto e sia $q$ il suo più piccolo fattore primo, quindi $q^2 \leq M$ e $q$ è dispari. Sia $X$ l'insieme degli $a + b\sqrt 3$ con $a, b \in \mathbb{Z}_q$, con la regola $(\sqrt 3)^2 = 3$. È un anello con $q^2$ elementi, quindi al più $q^2 - 1$ di essi sono invertibili. Poiché $q \mid s_{p-2}$, in $X$
$$
\omega^{2^{p-2}} = -\bar\omega^{2^{p-2}}, \qquad \text{quindi} \qquad \omega^{2^{p-1}} = -(\omega \bar\omega)^{2^{p-2}} = -1 .
$$
Quindi $\omega$ è un elemento invertibile di $X$ con $\omega^{2^p} = 1$ e $\omega^{2^{p-1}} \neq 1$, e il suo ordine è $2^p$ per il ragionamento della @prop:ord-divides. Le sue potenze $\omega, \omega^2, \dots, \omega^{2^p}$ sono elementi invertibili distinti, quindi $2^p \leq q^2 - 1 < M = 2^p - 1$, una contraddizione.
:::

::: algorithm alg:prt-lucas-lehmer (Test di Lucas-Lehmer)
1. dato un primo dispari $p$, sia $M = 2^p - 1$ e $s = 4$
2. ripeti $p - 2$ volte: sostituisci $s$ con $(s^2 - 2) \bmod M$
3. restituisci "primo" se $s = 0$, altrimenti "composto"
:::

```go file=examples/T1/primality/primality.go region=lucas-lehmer
// LucasLehmer reports whether the Mersenne number M = 2^p - 1 is prime, for
// an odd prime p. It computes s_0 = 4 and s_(k+1) = s_k^2 - 2 modulo M, and
// M is prime exactly when s_(p-2) ≡ 0 (mod M).
func LucasLehmer(p uint) bool {
    two := big.NewInt(2)
    m := new(big.Int).Lsh(big.NewInt(1), p)
    m.Sub(m, big.NewInt(1))
    s := big.NewInt(4)
    for range p - 2 {
        s.Mul(s, s).Sub(s, two).Mod(s, m)
    }
    return s.Sign() == 0
}
```

Questo è il **test di Lucas-Lehmer**. La @fig:prt-lucas-lehmer lo esegue per $p = 7$ e $p = 11$. Il test costa $p - 2$ elevamenti al quadrato di numeri di $p$ bit, e la riduzione modulo $2^p - 1$ è uno spostamento e un'addizione.

::: figure fig:prt-lucas-lehmer {fig=t1-prt-lucas-lehmer width=0.9}
Il test di Lucas-Lehmer. Nel primo riquadro i termini $s_0, \dots, s_5 = 4, 14, 67, 42, 111, 0$ modulo $M_7 = 127$, disegnati su una circonferenza di 127 resti; $s_5 = 0$, quindi 127 è primo. Nel secondo i termini $s_0, \dots, s_9$ modulo $M_{11} = 2047 = 23 \cdot 89$, che terminano in $1736 \neq 0$.
:::

Dal 1952, quando Robinson trovò $M_{521}$ con un computer, la maggior parte dei primati da record sono stati numeri di Mersenne trovati con questo test, come mostra la @fig:prt-record-primes. Il progetto Great Internet Mersenne Prime Search (GIMPS) lo esegue dal 1996. Nell'ottobre 2024 Luke Durant trovò $M_{136279841}$, con 41 024 320 cifre [@gimps].

::: figure fig:prt-record-primes {fig=t1-prt-record-primes width=0.85}
Il numero di cifre del più grande primo noto, dal 1952 al 2024, su scala logaritmica. Tutti i record tranne uno sono numeri di Mersenne; l'eccezione è $391581 \cdot 2^{216193} - 1$ del 1989. I record trovati da GIMPS, da $M_{1398269}$ in poi nel novembre 1996, sono nel secondo colore.
:::

## La primalità in tempo polinomiale

Nel 2002 Agrawal, Kayal e Saxena trovarono un test che decide la primalità senza casualità e senza ipotesi non dimostrate [@agrawal2004]. Il suo numero di operazioni sulle cifre è al più una potenza del numero di cifre. Si basa sull'identità $(x + a)^n \equiv x^n + a$ modulo $n$, che vale per $n$ primo, verificata modulo $x^r - 1$ per un piccolo $r$. Il loro test è un traguardo teorico, ma in pratica è molto più lento dei test precedenti.

::: check chk:prt-proofs
1. Dimostra che 97 è primo con il @thm:prt-lucas con $a = 5$, dato che $5^{48} \equiv 96$ e $5^{32} \equiv 35 \pmod{97}$. Perché $a = 3$ non funziona, dato che $3^{48} \equiv 1$?
2. Calcola $s_0, \dots, s_3$ modulo $M_5 = 31$, e concludi.
3. Quanti elevamenti al quadrato richiede il test di Pépin per $F_{20}$?
:::
