---
title: Il test di Fermat e i suoi limiti
source: content/T1-elementary-number-theory/11-primality-factoring/02-prt-fermat.md
source_hash: "c7d291bb"
translator: agent
reviewed_by: ""
---

Per il teorema di Fermat (@thm:fermat-little), un numero primo $n$ soddisfa $a^{n-1} \equiv 1 \pmod n$ per ogni $a$ con $1 \leq a \leq n - 1$. Quindi una singola base $a$ con $a^{n-1} \not\equiv 1$ dimostra che $n$ è composto, senza trovare un fattore.

::: algorithm alg:prt-fermat (Il test di Fermat)
1. dati $n \geq 5$ e un numero $t$ di giri
2. ripeti $t$ volte
3. | scegli un $a$ casuale con $2 \leq a \leq n - 2$
4. | se $a^{n-1} \bmod n \neq 1$, restituisci "composto"
5. restituisci "probabilmente primo"
:::

```go file=examples/T1/primality/primality.go region=fermat
// Fermat reports whether n >= 2 passes the Fermat test to the base a, that
// is, whether a^(n-1) ≡ 1 (mod n). A prime n passes for every a with
// gcd(a, n) = 1. A composite n that passes is a pseudoprime to the base a.
func Fermat(n, a uint64) bool {
    return modarith.PowMod(a, n-1, n) == 1
}
```

La risposta "composto" è sempre corretta. La risposta "probabilmente primo" può essere errata, come mostra il resto di questa sezione.

## Pseudoprimi

::: definition def:prt-pseudoprime (Pseudoprimo)
Sia $a \geq 2$. Un numero composto $n$ con $a^{n-1} \equiv 1 \pmod n$ è uno **pseudoprimo** nella base $a$.
:::

Nel 1820 Sarrus notò che $341 = 11 \cdot 31$ è uno pseudoprimo nella base 2 [@sarrus1820]. Infatti $2^{10} = 1024 = 3 \cdot 341 + 1$, quindi $2^{340} = (2^{10})^{34} \equiv 1 \pmod{341}$. La base 3 lo smaschera, poiché $3^{340} \equiv 56 \pmod{341}$. Gli pseudoprimi sono rari. Sotto $10^6$ ci sono 78498 numeri primi ma solo 245 pseudoprimi nella base 2, come mostra la @fig:prt-pseudoprimes.

::: figure fig:prt-pseudoprimes {fig=t1-prt-pseudoprimes width=0.85}
Il numero di primi, di pseudoprimi nella base 2 e di numeri di Carmichael fino a $x$, per $10^2 \leq x \leq 10^6$, su scale logaritmiche. Fino a $10^6$ i conteggi sono 78498, 245 e 43. Il primo pseudoprimo nella base 2 è 341, e ce ne sono 22 sotto $10^4$.
:::

Se $n$ fallisce il test per un elemento invertibile $b$, allora fallisce per almeno metà degli elementi invertibili. Infatti se $a$ è un bugiardo, cioè $a^{n-1} \equiv 1$, allora $(ab)^{n-1} \equiv b^{n-1} \not\equiv 1$. Quindi l'applicazione $a \mapsto ab$ manda i bugiardi in altri elementi invertibili, tutti diversi e non bugiardi, e quindi i bugiardi sono al massimo $\varphi(n)/2$. Ogni giro dell'@alg:prt-fermat dimezza così la probabilità di una risposta errata. Il problema è che alcuni numeri composti non hanno nessun $b$ di questo tipo.

## I numeri di Carmichael

::: definition def:prt-carmichael (Numero di Carmichael)
Un **numero di Carmichael** è un composto $n$ tale che $a^{n-1} \equiv 1 \pmod n$ per ogni $a$ con $\gcd(a, n) = 1$.
:::

Per la @def:ord-carmichael, un composto $n$ è un numero di Carmichael esattamente quando $\lambda_C(n) \mid n - 1$. Korselt trovò nel 1899 il criterio seguente, il **criterio di Korselt**, prima che si conoscesse un esempio [@korselt1899].

::: theorem thm:prt-korselt (Criterio di Korselt)
Un numero composto $n$ è un numero di Carmichael se e solo se $n$ è privo di quadrati e $p - 1 \mid n - 1$ per ogni primo $p \mid n$.
:::

::: proof
Per la @prop:ord-carmichael-formula, $\lambda_C(n)$ è il minimo comune multiplo dei $\lambda_C(p^e)$ al variare delle potenze di primi $p^e$ che dividono esattamente $n$. Quindi $\lambda_C(n) \mid n - 1$ esattamente quando ogni $\lambda_C(p^e)$ divide $n - 1$.

Sia $n$ pari. Un numero composto pari $n$ è divisibile per 4 o per un primo dispari $p$, e allora $\lambda_C(4) = 2$, $\lambda_C(2^e) = 2^{e-2}$ per $e \geq 3$, oppure $\lambda_C(p^e) = p^{e-1}(p - 1)$ è pari. Quindi $\lambda_C(n)$ è pari e non divide $n - 1$, che è dispari, e $n$ non è un numero di Carmichael. Anche la condizione di Korselt fallisce, poiché $n$ non è privo di quadrati, oppure $p - 1$ è pari e non divide $n - 1$.

Sia $n$ dispari. Ogni $\lambda_C(p^e) = p^{e-1}(p - 1)$ divide $n - 1$ esattamente quando $e = 1$ e $p - 1 \mid n - 1$, poiché $p \mid n$ non può dividere $n - 1$.
:::

Il numero $561 = 3 \cdot 11 \cdot 17$ è privo di quadrati, e $2$, $10$ e $16$ dividono $560$. Quindi 561 è un numero di Carmichael, il più piccolo. Carmichael lo pubblicò nel 1910 [@carmichael1910], e i due successivi sono $1105 = 5 \cdot 13 \cdot 17$ e $1729 = 7 \cdot 13 \cdot 19$. Il criterio di Korselt mostra inoltre che un numero di Carmichael è dispari e ha almeno tre fattori primi (@exr:prt-carmichael-shape). Ce ne sono 43 sotto $10^6$. Nel 1994 Alford, Granville e Pomerance dimostrarono che ce ne sono infiniti, e che anzi ce ne sono più di $x^{2/7}$ sotto $x$ per ogni $x$ sufficientemente grande [@alford1994].

Per un numero di Carmichael, il test di Fermat risponde "composto" solo per una base $a$ con $\gcd(a, n) > 1$. Se i fattori primi di $n$ sono grandi, queste basi sono rare e il test risponde quasi sempre "probabilmente primo". Le due sezioni seguenti danno un rimedio.

::: check chk:prt-fermat
1. 15 è uno pseudoprimo nella base 4? Nella base 2?
2. Usa il criterio di Korselt per stabilire se $2821 = 7 \cdot 13 \cdot 31$ è un numero di Carmichael.
3. Calcola $\lambda_C(561)$ e verifica che divida 560.
:::
