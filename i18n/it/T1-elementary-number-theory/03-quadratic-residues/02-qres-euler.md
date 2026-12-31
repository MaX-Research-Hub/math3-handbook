---
title: Il simbolo di Legendre e il criterio di Eulero
source: content/T1-elementary-number-theory/03-quadratic-residues/02-qres-euler.md
source_hash: "4965eadf"
translator: agent
reviewed_by: ""
---

Legendre scrisse come un numero la risposta alla domanda «$a$ è un quadrato modulo $p$?».

::: definition def:qres-legendre (Simbolo di Legendre)
Sia $p$ un primo dispari e $a$ un intero. Il **simbolo di Legendre** di $a$ modulo $p$ è
$$
\left(\frac{a}{p}\right) = \begin{cases} 1 & \text{se } a \text{ è un residuo quadratico modulo } p, \\ -1 & \text{se } a \text{ non è un residuo quadratico modulo } p, \\ 0 & \text{se } p \mid a. \end{cases}
$$
:::

Il simbolo non è una frazione e si legge «$a$ su $p$». Dipende solo da $a \bmod p$. Con esso, la congruenza $x^2 \equiv a \pmod p$ ha esattamente $1 + \left(\frac{a}{p}\right)$ soluzioni modulo $p$, per la @prop:qres-half: due per un residuo, nessuna per un non residuo, e una, $x \equiv 0$, quando $p \mid a$.

Per calcolare un simbolo dalla definizione, dobbiamo cercare una radice quadrata. Eulero trovò un criterio con una sola potenza, ora chiamato **criterio di Eulero**.

::: theorem thm:qres-euler-criterion (Criterio di Eulero)
Sia $p$ un primo dispari e $a$ un intero. Allora
$$
\left(\frac{a}{p}\right) \equiv a^{(p-1)/2} \pmod p.
$$
:::

::: proof
Se $p \mid a$, tutti e due i membri sono $\equiv 0$. Sia $p \nmid a$ e $b = a^{(p-1)/2}$. Allora $b^2 = a^{p-1} \equiv 1$ per il piccolo teorema di Fermat, quindi $b \equiv 1$ oppure $b \equiv -1$ per la @prop:qres-half. Se $a \equiv x^2$ è un residuo, allora $b \equiv x^{p-1} \equiv 1$. Quindi i $(p - 1)/2$ residui sono radici di $x^{(p-1)/2} - 1$. Per il @thm:zn-lagrange questo polinomio ha al massimo $(p - 1)/2$ radici modulo $p$, quindi nessun non residuo è una radice. Per un non residuo $a$, quindi, $b \not\equiv 1$, e $b \equiv -1$.
:::

La dimostrazione non usa nessuna radice primitiva. Con una radice primitiva $g$ il criterio è ancora più chiaro: $g^{(p-1)/2} \equiv -1$, poiché il suo quadrato è 1 e non è 1, quindi $(g^k)^{(p-1)/2} \equiv (-1)^k$. Questo vale $1$ per $k$ pari e $-1$ per $k$ dispari, come afferma la @prop:qres-even-index. La @fig:qres-euler mostra il criterio modulo 11.

::: figure fig:qres-euler {fig=t1-qres-euler width=0.7}
Il criterio di Eulero modulo 11. Per ogni $a$, lo stelo mostra $a^5 \bmod 11$, che è $1$ oppure $10 \equiv -1$. Gli steli salgono in 1, 3, 4, 5 e 9, i quadrati modulo 11.
:::

::: example ex:qres-euler-19 (5 è un quadrato modulo 19?)
Calcoliamo $5^9 \bmod 19$ con l'elevamento al quadrato ripetuto: $5^2 = 25 \equiv 6$, $5^4 \equiv 36 \equiv 17$ e $5^8 \equiv 289 \equiv 4$. Quindi $5^9 = 5^8 \cdot 5 \equiv 20 \equiv 1$, e $\left(\frac{5}{19}\right) = 1$. Infatti $9^2 = 81 = 4 \cdot 19 + 5$. Il criterio di Eulero dice che una radice esiste, ma non la dà; la @sec:qres-roots la trova.
:::

Le regole della @prop:qres-even-index diventano un'unica formula.

::: proposition prop:qres-multiplicative (Il simbolo di Legendre è moltiplicativo)
Sia $p$ un primo dispari e $a$, $b$ interi. Allora
$$
\left(\frac{ab}{p}\right) = \left(\frac{a}{p}\right) \left(\frac{b}{p}\right),
$$
e $\left(\frac{a}{p}\right) = \left(\frac{b}{p}\right)$ quando $a \equiv b \pmod p$. Inoltre $\sum_{a=0}^{p-1} \left(\frac{a}{p}\right) = 0$.
:::

::: proof
Per il criterio di Eulero, tutti e due i membri della formula sono $\equiv (ab)^{(p-1)/2} = a^{(p-1)/2} b^{(p-1)/2}$ modulo $p$. Tutti e due sono tra $0, 1, -1$, e due di questi numeri congruenti modulo $p \geq 3$ sono uguali. La seconda affermazione vale perché il simbolo dipende dalla classe di $a$. La somma ha $(p - 1)/2$ termini uguali a 1 e $(p - 1)/2$ uguali a $-1$, per la @prop:qres-half.
:::

Quindi il simbolo di un prodotto è il prodotto dei simboli, e basta conoscere $\left(\frac{q}{p}\right)$ per $q = -1$ e per i primi $q$. Per esempio, $\left(\frac{12}{13}\right) = \left(\frac{4}{13}\right) \left(\frac{3}{13}\right) = \left(\frac{3}{13}\right)$, poiché $\left(\frac{b^2}{p}\right) = 1$ per $p \nmid b$. E $\left(\frac{3}{13}\right) = 1$, poiché $3^6 = 729 = 56 \cdot 13 + 1$. Il Capitolo 4 calcola $\left(\frac{q}{p}\right)$ per i primi $q$ con la legge di reciprocità quadratica. In termini degli [[unit-mod-n|elementi invertibili]], la proposizione dice che $a \mapsto \left(\frac{a}{p}\right)$ manda gli elementi invertibili modulo $p$ su $\{1, -1\}$ e conserva i prodotti.

## Un algoritmo

Il criterio di Eulero dà un algoritmo che non richiede né una tabella né una ricerca.

::: algorithm alg:qres-legendre (Il simbolo di Legendre con il criterio di Eulero)
1. dati un primo dispari $p$ e un intero $a$
2. calcola $r = a^{(p-1)/2} \bmod p$ con l'elevamento al quadrato ripetuto
3. se $r = 0$, restituisci 0; se $r = 1$, restituisci 1; altrimenti $r = p - 1$, e restituisci $-1$
:::

Richiede una sola potenza, circa $2 \log_2 p$ moltiplicazioni modulo $p$ (@prop:zn-power-cost). Il pacchetto `qres` lo implementa con `PowMod` del pacchetto `modarith`.

```go file=examples/T1/qres/qres.go region=legendre
    r := modarith.PowMod(a%p, (p-1)/2, p) // Euler's criterion
    switch r {
    case 0:
        return 0
    case 1:
        return 1
    }
    return -1 // r = p - 1
```

I test verificano `Legendre` confrontandolo con `big.Jacobi` della libreria Go per ogni $a$ e ogni primo $p < 2000$, e verificano che metà degli elementi invertibili siano residui. Il Capitolo 4 dà un metodo più veloce, che non richiede potenze e funziona come l'algoritmo di Euclide.

::: check chk:qres-euler
1. Usa il criterio di Eulero per calcolare $\left(\frac{2}{7}\right)$, $\left(\frac{3}{7}\right)$ e $\left(\frac{6}{7}\right)$, e verifica la regola del prodotto.
2. Calcola $\left(\frac{10}{13}\right)$ a partire da $\left(\frac{2}{13}\right) = -1$ e $\left(\frac{5}{13}\right) = -1$.
3. Calcola $\left(\frac{50}{13}\right)$ e $\left(\frac{-36}{17}\right)$ con il minor lavoro possibile.
:::
