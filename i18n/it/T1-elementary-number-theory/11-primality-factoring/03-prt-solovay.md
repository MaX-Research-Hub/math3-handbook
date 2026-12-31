---
title: Il test di Solovay-Strassen
source: content/T1-elementary-number-theory/11-primality-factoring/03-prt-solovay.md
source_hash: "cebca7fe"
translator: agent
reviewed_by: ""
---

Il criterio di Eulero (@thm:qres-euler-criterion) dà un test più preciso del teorema di Fermat. Per un primo dispari $n$ e $\gcd(a, n) = 1$,
$$
a^{(n-1)/2} \equiv \left(\frac{a}{n}\right) \pmod n .
$$
Per un $n$ dispari composto il secondo membro ha comunque senso come simbolo di Jacobi (@def:rcp-jacobi), e l'@alg:rcp-jacobi lo calcola con la reciprocità, senza i fattori di $n$. Un elemento invertibile $a$ è un bugiardo di Eulero per $n$ se la congruenza vale. Il **test di Solovay-Strassen** del 1977 sceglie basi $a$ casuali e risponde «composto» appena $\gcd(a, n) > 1$ oppure la congruenza non vale [@solovay1977].

```go file=examples/T1/primality/primality.go region=solovay
// Euler reports whether the odd n >= 3 passes the Solovay-Strassen test to
// the base a, that is, whether a^((n-1)/2) ≡ (a/n) (mod n) with the Jacobi
// symbol (a/n), and (a/n) is not 0.
func Euler(n, a uint64) bool {
    j := qres.Jacobi(a, n)
    x := modarith.PowMod(a, (n-1)/2, n)
    return (j == 1 && x == 1) || (j == -1 && x == n-1)
}
```

Il quadrato della congruenza è $a^{n-1} \equiv 1$, quindi ogni bugiardo di Eulero è un bugiardo di Fermat. Il vantaggio è che nessun numero composto inganna il test con ogni base.

::: proposition prop:prt-solovay (I bugiardi di Eulero sono al massimo metà)
Sia $n$ un numero composto dispari. Allora al massimo $\varphi(n)/2$ degli elementi invertibili modulo $n$ sono bugiardi di Eulero.
:::

::: proof
Supponi dapprima che qualche elemento invertibile $b$ non sia un bugiardo di Eulero. Se $a$ è un bugiardo, allora $(ab)^{(n-1)/2} \equiv \left(\frac{a}{n}\right) b^{(n-1)/2}$ e $\left(\frac{ab}{n}\right) = \left(\frac{a}{n}\right)\left(\frac{b}{n}\right)$, per la @prop:rcp-jacobi-rules. Poiché $\left(\frac{a}{n}\right) = \pm 1$, il prodotto $ab$ non è un bugiardo. Quindi l'applicazione $a \mapsto ab$ manda i bugiardi in altri elementi invertibili, tutti diversi e non bugiardi, e quindi i bugiardi sono al massimo la metà degli elementi invertibili.

Resta da trovare $b$. Supponi prima che $p^e$ divida esattamente $n$ con $e \geq 2$. Per il @thm:ord-which-n esiste una radice primitiva $g$ modulo $p^e$, di ordine $p^{e-1}(p - 1)$. Per il @thm:zn-crt-map esiste $b$ con $b \equiv g \pmod{p^e}$ e $b \equiv 1 \pmod{n/p^e}$. Se $b$ fosse un bugiardo, allora $b^{n-1} \equiv 1 \pmod n$, quindi $p^{e-1}(p - 1) \mid n - 1$ e $p \mid n - 1$, il che è falso.

Altrimenti $n$ è privo di quadrati, e $n = pm$ con un primo $p$ e $m \geq 3$ coprimo con $p$. Sia $c$ un non residuo quadratico modulo $p$, e scegli $b \equiv c \pmod p$ e $b \equiv 1 \pmod m$. Allora $\left(\frac{b}{n}\right) = \left(\frac{c}{p}\right)\left(\frac{1}{m}\right) = -1$. Se $b$ fosse un bugiardo, allora $b^{(n-1)/2} \equiv -1 \pmod m$. Ma $b \equiv 1 \pmod m$ dà $b^{(n-1)/2} \equiv 1 \pmod m$, e $1 \not\equiv -1$ poiché $m \geq 3$.
:::

Quindi per un $n$ composto ogni giro risponde «probabilmente primo» con probabilità al massimo $1/2$, e con $t$ giri indipendenti con probabilità al massimo $2^{-t}$. Per 561 ci sono 320 elementi invertibili che sono bugiardi di Fermat, ma solo 80 che sono bugiardi di Eulero. La base 2 è uno di questi, poiché $2^{280} \equiv 1$ e $\left(\frac{2}{561}\right) = 1$ perché $561 \equiv 1 \pmod 8$. Il test della sezione successiva non richiede il simbolo di Jacobi e sbaglia meno spesso.

::: check chk:prt-solovay
1. Dimostra che 5 non è un bugiardo di Eulero per 561, dato che $5^{280} \equiv 67 \pmod{561}$.
2. Dimostra che $1$ e $n - 1$ sono bugiardi di Eulero per ogni $n \equiv 1 \pmod 4$.
3. Perché il test deve scartare una base con $\left(\frac{a}{n}\right) = 0$, anche se $a^{(n-1)/2} \equiv 0 \pmod n$? Prova con $n = 9$ e $a = 3$.
:::
