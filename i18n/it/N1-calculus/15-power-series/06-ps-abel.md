---
title: Il teorema di Abel
source: content/N1-calculus/15-power-series/06-ps-abel.md
source_hash: "d18dfb29"
translator: agent
reviewed_by: ""
---

La serie $L(x) = x - \frac{x^2}{2} + \frac{x^3}{3} - \cdots$ dell'@eq:ps-log-series ha raggio 1, e in $x = 1$ è la serie armonica a segni alterni $1 - \frac12 + \frac13 - \cdots$, che converge per il @thm:alternating-series-test. All'interno di $(-1, 1)$ la somma è $\ln(1 + x)$ (Capitolo 16), che tende a $\ln 2$ per $x \to 1$. La somma in $x = 1$ è uguale a $\ln 2$? Il @thm:ps-uniform non può deciderlo, ma il teorema di Abel può: se la serie converge in un estremo dell'intervallo di convergenza, la sua somma in quell'estremo è il limite dall'interno.

::: theorem thm:abel (Teorema di Abel)
Sia $\sum_{n=0}^\infty c_n$ convergente con somma $s$. Allora $\sum c_n x^n$ converge per $|x| < 1$, e la sua somma $f$ soddisfa
$$ \lim_{x \to 1^-} f(x) = s . $$
:::

::: proof
La serie converge in $x = 1$, quindi converge assolutamente per $|x| < 1$ per il @lem:ps-domination. Sia $s_n = c_0 + \dots + c_n$, e poniamo $s_{-1} = 0$, così che $c_n = s_n - s_{n-1}$ per $n \ge 0$.

Cominciamo con la somma per parti. Per $|x| < 1$ e $N \ge 1$,
$$ \sum_{n=0}^N c_n x^n = \sum_{n=0}^N s_n x^n - x \sum_{n=0}^{N-1} s_n x^n = (1 - x) \sum_{n=0}^{N-1} s_n x^n + s_N x^N . $$
La successione $(s_n)$ converge, quindi è limitata, $|s_n| \le B$. Quindi $\sum s_n x^n$ converge assolutamente per confronto con $\sum B |x|^n$, e $s_N x^N \to 0$. Facendo tendere $N \to \infty$:
$$ f(x) = (1 - x) \sum_{n=0}^\infty s_n x^n . $$
Poiché $(1 - x) \sum_{n=0}^\infty x^n = 1$, possiamo scrivere $s = (1 - x) \sum s x^n$ e sottrarre:
$$ f(x) - s = (1 - x) \sum_{n=0}^\infty (s_n - s) x^n . $$ {#eq:ps-abel-identity}
Sia $\varepsilon > 0$. Scegliamo $N$ tale che $|s_n - s| < \varepsilon/2$ per $n > N$, e poniamo $C = \sum_{n=0}^N |s_n - s|$. Per $0 < x < 1$, spezziamo la serie in $N$:
$$ |f(x) - s| \le (1 - x) C + (1 - x) \sum_{n > N} \frac{\varepsilon}{2} x^n \le (1 - x) C + \frac{\varepsilon}{2} , $$
perché $(1 - x) \sum_{n > N} x^n \le (1 - x) \sum_{n \ge 0} x^n = 1$. Poniamo $\delta = \varepsilon/(2C + 1)$. Per $1 - \delta < x < 1$ si ha $(1 - x) C < \varepsilon/2$, quindi $|f(x) - s| < \varepsilon$. Questo è il limite laterale della @def:one-sided-limit.
:::

::: lean thm:abel
:::

Con $x/R$ oppure $-x/R$ al posto di $x$, il teorema vale in entrambi gli estremi di un qualsiasi raggio $R$: la somma è continua sull'intervallo di convergenza, estremi inclusi.

::: example ex:ps-log2-leibniz (Due somme classiche)
1. La serie $L(1) = \sum (-1)^{n+1}/n$ converge. Per il @thm:abel e la continuità di $\ln$ (Capitolo 16),
$$ 1 - \frac12 + \frac13 - \frac14 + \cdots = \lim_{x \to 1^-} \ln(1 + x) = \ln 2 . $$
2. La serie $A(1) = \sum (-1)^n/(2n + 1)$ dell'@eq:ps-arctan-series converge per il @thm:alternating-series-test. Per il @thm:abel e $\arctan 1 = \pi/4$ (Capitolo 16),
$$ 1 - \frac13 + \frac15 - \frac17 + \cdots = \frac{\pi}{4} . $$
:::

::: example ex:ps-abel-converse (L'inverso non vale)
La serie $\sum (-1)^n x^n$ ha somma $1/(1 + x) \to \frac12$ per $x \to 1^-$. In $x = 1$ è $1 - 1 + 1 - \cdots$, che diverge. La @fig:ps-abel confronta questo caso con quello convergente.
:::

::: figure fig:ps-abel {fig=n1-abel-limit width=1}
Due somme per $x \to 1^-$. (a) $L(x) = \ln(1 + x)$ tende a $\ln 2$, e le somme parziali $s_1, \dots, s_8$ di $1 - \frac12 + \frac13 - \cdots$, a destra di $x = 1$, si avvicinano allo stesso valore. (b) $1/(1 + x)$ tende a $\frac12$, ma le somme parziali di $1 - 1 + 1 - \cdots$ oscillano tra 1 e 0 e non hanno limite.
:::

Alfred Tauber dimostrò nel 1897 che l'inverso vale se $n c_n \to 0$ [@tauber1897]; vedi l'@exr:ps-tauber.

### Serie veloci per $\pi$

La serie dell'@ex:ps-log2-leibniz per $\pi/4$ è lenta: sei cifre esatte richiedono circa mezzo milione di termini. Per $x$ piccolo i termini di $A(x)$ decrescono del fattore $x^2$, come mostra la @fig:ps-arctan. Scriviamo quindi $\pi/4$ con valori di $A$ in punti vicini a 0, con la formula di Machin, che si dimostra nel Capitolo 16:
$$ \frac{\pi}{4} = 4 \arctan \frac15 - \arctan \frac{1}{239} . $$ {#eq:ps-machin}

::: figure fig:ps-arctan {fig=n1-arctan-series width=1}
Le somme parziali di grado 1, 3, 9 e 21 della serie $x - x^3/3 + x^5/5 - \cdots$ e la somma $A(x) = \arctan x$. In $x = \frac15$ a occhio coincidono tutte con $A$. In $x = 1$ si avvicinano lentamente a $\pi/4$, e per $|x| > 1$ si allontanano dalla funzione.
:::

Con $\arctan(1/m) = \sum_{k \ge 0} (-1)^k / \bigl((2k + 1) m^{2k+1}\bigr)$, ogni termine per $m = 5$ è circa $25$ volte più piccolo del precedente, e per $m = 239$ circa $57000$ volte. Un computer lavora con interi: moltiplica tutto per $S = 10^{n + g}$, dove $n$ è il numero di cifre e $g$ è il numero di cifre di guardia. Arrotonda ogni termine per difetto.

::: algorithm alg:machin (Cifre di $\pi$ con la formula di Machin)
1. dato il numero $n$ di cifre, poni $g = 10$ e $S = 10^{n + g}$
2. per $m = 5$ e per $m = 239$
3. | poni $t = \lfloor S/m \rfloor$, $a_m = 0$ e $k = 0$
4. | finché $t > 0$
5. | | aggiungi $(-1)^k \lfloor t/(2k + 1) \rfloor$ ad $a_m$
6. | | poni $t = \lfloor t/m^2 \rfloor$ e $k = k + 1$
7. | poni $K_m = k$
8. poni $P = 16 a_5 - 4 a_{239}$ ed $E = 16(K_5 + 1) + 4(K_{239} + 1)$
9. se $\lfloor (P - E)/10^g \rfloor = \lfloor (P + E)/10^g \rfloor$, restituisci questo intero; altrimenti ricomincia con un $g$ più grande
:::

::: proposition prop:ps-machin-correct (Le cifre sono esatte)
Se l'@alg:machin restituisce un intero $D$, allora $D = \lfloor 10^n \pi \rfloor$, quindi $D$ è il 3 seguito dalle prime $n$ cifre decimali di $\pi$.
:::

::: proof
Per $u \ge 0$ e $b, c \ge 1$ interi, $\lfloor \lfloor u/b \rfloor / c \rfloor = \lfloor u/(bc) \rfloor$. Quindi nel ciclo $t = \lfloor S/m^{2k+1} \rfloor$, e il numero aggiunto al passo 5 è $\lfloor S/((2k + 1) m^{2k+1}) \rfloor$, il termine esatto $S/((2k + 1) m^{2k+1})$ di $S \arctan(1/m)$ arrotondato per difetto, con un errore in $[0, 1)$. Il ciclo si ferma quando $t = 0$, cioè quando $S/m^{2k+1} < 1$ per $k = K_m$. I termini della serie hanno segni alterni e decrescono, quindi per l'@eq:ser-alternating-bound la coda a partire dal termine $K_m$ è minore del termine $K_m$ stesso, che è minore di 1. Di conseguenza, $|a_m - S \arctan(1/m)| < K_m + 1$. Per l'@eq:ps-machin, $S\pi = 16 S \arctan \frac15 - 4 S \arctan \frac{1}{239}$, quindi $|P - S\pi| < E$. Dividiamo per $10^g$: il numero $10^n \pi$ sta strettamente tra $(P - E)/10^g$ e $(P + E)/10^g$. Quindi $\lfloor 10^n \pi \rfloor$ è compreso tra le due parti intere uguali del passo 9.
:::

La funzione Go `ArctanInv` è il ciclo dei passi da 3 a 6 con interi di `math/big`.

```go file=examples/N1/machin/machin.go region=arctan
m2 := big.NewInt(m * m)
t := new(big.Int).Quo(scale, big.NewInt(m)) // t = floor(S/m)
a = new(big.Int)
term := new(big.Int)
for k = 0; t.Sign() > 0; k++ {
    term.Quo(t, big.NewInt(2*k+1)) // floor(S/((2k+1) m^(2k+1)))
    if k%2 == 0 {
        a.Add(a, term)
    } else {
        a.Sub(a, term)
    }
    t.Quo(t, m2) // t = floor(S/m^(2k+3))
}
```

Per $n = 1000$ il programma usa $K_5 = 722$ e $K_{239} = 212$ termini, quindi $E = 12420$, e $|P/S - \pi| < 1.25 \times 10^{-1006}$. Il passo 9 riesce con $g = 10$. L'esempio `ExamplePi` stampa i conteggi, la stima, e le prime e le ultime 50 cifre:

```text
terms: 722 212 bound: 12420
first: 3.14159265358979323846264338327950288419716939937510
last:  18577805321712268066130019278766111959092164201989
```

Il test controlla le prime 50 cifre, i sei nove a partire dalla 762ª cifra decimale, e che le 1100 cifre comincino con le 1000.

::: pitfall pit:ps-abel-converse
Il teorema di Abel richiede la convergenza di $\sum c_n$ come ipotesi. Un limite di $f(x)$ per $x \to 1^-$ non la dimostra, come mostra l'@ex:ps-abel-converse.
:::

::: check chk:ps-abel
1. Per $\sum_{n=0}^\infty x^n$, quale ipotesi del @thm:abel non è soddisfatta in $x = 1$? Che cosa fa la somma per $x \to 1^-$?
2. Calcola $\lim_{x \to 1^-} \sum_{n=0}^\infty (-1)^n x^{2n}$. La serie $\sum (-1)^n$ converge?
3. Quanti termini della serie per $\arctan \frac15$ usa l'@alg:machin per $n = 100$ cifre? Usa $S/5^{2k+1} < 1$ con $S = 10^{110}$.
:::
