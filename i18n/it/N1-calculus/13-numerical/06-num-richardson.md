---
title: Estrapolazione di Richardson e metodo di Romberg
source: content/N1-calculus/13-numerical/06-num-richardson.md
source_hash: "0bee5c19"
translator: agent
reviewed_by: ""
---

Nella tabella della @sec:num-quadrature ogni errore dei trapezi è vicino a un quarto di quello precedente. Un errore che segue una legge nota si può stimare ed eliminare.

::: proposition prop:num-trapezoid-expansion (Il termine principale dell'errore dei trapezi)
Sia $f$ derivabile quattro volte su $[a, b]$, con $\lvert f^{(4)}(x) \rvert \le M_4$ per ogni $x$. Allora
$$ \Bigl\lvert T_n(f) - \int_a^b f - \frac{h^2}{12} \bigl( f'(b) - f'(a) \bigr) \Bigr\rvert \le \frac{(b - a) h^4}{288} M_4 . $$ {#eq:num-trapezoid-expansion}
:::

::: proof
Prendiamo un pannello $[c, d]$ con punto medio $\bar t$, e sia $w$ il peso del @lem:num-trapezoid-panel. Poniamo $v = -w - h^2/12$. Allora $\int_c^d v = h^3/12 - h^3/12 = 0$, e il lemma dà
$$ \frac{h}{2} \bigl( f(c) + f(d) \bigr) - \int_c^d f = -\int_c^d w f'' = \frac{h^2}{12} \int_c^d f'' + \int_c^d v f'' . $$
Con $s = t - \bar t$ si ha $v = h^2/24 - s^2/2$, quindi $v$ è pari in $s$ e $\lvert v \rvert \le h^2/12$ sul pannello. Per il @thm:taylor-lagrange applicato a $f''$, $f''(t) = f''(\bar t) + f'''(\bar t) s + R(t)$ con $\lvert R(t) \rvert \le M_4 s^2/2$. Il termine costante dà $f''(\bar t) \int v = 0$, e il termine $f'''(\bar t) s$ dà 0 perché $v s$ è dispari in $s$. Quindi
$$ \Bigl\lvert \int_c^d v f'' \Bigr\rvert = \Bigl\lvert \int_c^d v R \Bigr\rvert \le \frac{h^2}{12} \cdot \frac{M_4}{2} \int_{-h/2}^{h/2} s^2\,ds = \frac{M_4 h^5}{288} . $$
Sommiamo sui $n$ pannelli. I termini $\tfrac{h^2}{12} \int f''$ hanno somma $\tfrac{h^2}{12} \int_a^b f'' = \tfrac{h^2}{12} (f'(b) - f'(a))$ per il @thm:ftc-second, e i resti danno al massimo $n M_4 h^5/288 = (b - a) h^4 M_4/288$.
:::

::: lean prop:num-trapezoid-expansion
:::

Quindi $T_n(f) = \int_a^b f + c h^2 + O(h^4)$ con la costante $c = (f'(b) - f'(a))/12$, che non dipende da $n$. Per $1/x$ su $[1, 2]$, $c = (-\tfrac14 + 1)/12 = \tfrac1{16}$. Le differenze $T_n - \ln 2 - h^2/16$ sono $-4.4 \cdot 10^{-4}$, $-3.0 \cdot 10^{-5}$, $-1.9 \cdot 10^{-6}$ per $n = 2, 4, 8$. La regola corretta $T_n - h^2 (f'(b) - f'(a))/12$ ha errore $O(h^4)$, ma richiede $f'$.

Un secondo modo per eliminare il termine $h^2$ non richiede derivate. Scrivi $I = \int_a^b f$. Poiché $T_n = I + c h^2 + O(h^4)$ e $T_{2n} = I + c h^2/4 + O(h^4)$, la combinazione
$$ \frac{4 T_{2n} - T_n}{3} = I + O(h^4) $$ {#eq:num-richardson-trapezoid}
elimina $c$ senza conoscerlo. Questa è l'**estrapolazione di Richardson**. La regola generale: se una quantità $A(h)$ calcolata con passo $h$ soddisfa $A(h) = A + c h^p + O(h^q)$ con $q > p$, allora
$$ \frac{2^p A(h/2) - A(h)}{2^p - 1} = A + O(h^q) . $$ {#eq:num-richardson}
Si calcola per due valori di $h$ e si estrapola fino a $h = 0$ seguendo la legge nota.

Per la regola dei trapezi l'@eq:num-richardson-trapezoid dà una regola nota. Con $2n$ pannelli di ampiezza $h' = h/2$,
$$ 4 T_{2n} - T_n = h' \bigl( 2 f_0 + 4 f_1 + 4 f_2 + \cdots + 2 f_{2n} \bigr) - h' \bigl( f_0 + 2 f_2 + 2 f_4 + \cdots + f_{2n} \bigr) , $$
e dopo la divisione per 3 si ottiene $S_{2n}$ dell'@eq:num-simpson. La regola di Simpson è l'estrapolazione di Richardson della regola dei trapezi.

Per una funzione liscia $f$ l'errore di $T_n$ ha ulteriori termini dello stesso tipo: $T_n = I + c_1 h^2 + c_2 h^4 + c_3 h^6 + \cdots$, con $c_j$ che non dipendono da $n$. Questa è la formula di Eulero-Maclaurin [@suli2003], e la @prop:num-trapezoid-expansion ne è il primo passo. Ogni passo di Richardson elimina un altro termine. Disposti in una tabella, i passi danno il **metodo di Romberg**:
$$ R(k, 0) = T_{2^k}(f) , \qquad R(k, j) = R(k, j-1) + \frac{R(k, j-1) - R(k-1, j-1)}{4^j - 1} \quad (1 \le j \le k) . $$ {#eq:num-romberg}
La colonna $j = 1$ è la regola di Simpson, e la colonna $j$ elimina il termine $c_j h^{2j}$.

::: algorithm alg:romberg (Metodo di Romberg)
1. dati $f$, un intervallo $[a, b]$ e un numero $m$ di righe
2. poni $h = b - a$ e $R(0, 0) = h (f(a) + f(b))/2$
3. per $k = 1, \ldots, m$
4. | poni $h = h/2$ e $R(k, 0) = R(k-1, 0)/2 + h \sum f(a + ih)$ sugli $i$ dispari con $0 < i < 2^k$
5. | per $j = 1, \ldots, k$
6. | | poni $R(k, j) = R(k, j-1) + (R(k, j-1) - R(k-1, j-1))/(4^j - 1)$
7. restituisci la tabella $R$
:::

La riga 4 riusa i valori di $T_{2^{k-1}}$, quindi ogni riga costa solo i nuovi valori di $f$ nei punti medi.

```go file=examples/N1/quadrature/quadrature.go region=romberg
R := make([][]float64, m+1)
h := b - a
R[0] = []float64{h * (f(a) + f(b)) / 2}
for k := 1; k <= m; k++ {
    h /= 2
    mid := 0.0 // the new points a + h, a + 3h, ..., b - h
    for i := 1; i < 1<<k; i += 2 {
        mid += f(a + float64(i)*h)
    }
    R[k] = make([]float64, k+1)
    R[k][0] = R[k-1][0]/2 + h*mid // T_{2n} = T_n/2 + h * (new values)
    p := 1.0
    for j := 1; j <= k; j++ {
        p *= 4
        R[k][j] = R[k][j-1] + (R[k][j-1]-R[k-1][j-1])/(p-1)
    }
}
return R
```

Per $\int_1^2 dx/x$ il test stampa le righe $k = 0$ a 4:

```text
0  0.7500000000
1  0.7083333333  0.6944444444
2  0.6970238095  0.6932539683  0.6931746032
3  0.6941218504  0.6931545307  0.6931479015  0.6931474776
4  0.6933912022  0.6931476528  0.6931471943  0.6931471831  0.6931471819
```

L'ultima voce ha errore $1.3 \cdot 10^{-9}$, a partire dai 17 valori di $f$ che usa $T_{16}$, con errore $2.4 \cdot 10^{-4}$. La @fig:num-romberg mostra una riga in più.

::: figure fig:num-romberg {fig=n1-romberg-table width=0.75}
La tabella di Romberg per $\int_1^2 dx/x$, righe $k = 0$ a 5, con il numero di cifre decimali corrette in ogni voce; le celle più scure hanno più cifre. La prima colonna è la regola dei trapezi, con $1.2$ cifre per $T_1$ e $4.2$ per $T_{32}$. La seconda colonna è la regola di Simpson. L'ultima voce $R(5, 5)$ ha $11.6$ cifre da 33 valori di $f$.
:::

Lungo una riga il guadagno diminuisce: nella riga 5 le cifre sono $4.2, 7.5, 9.6, 10.9, 11.4, 11.6$. Le colonne successive usano le prime righe, come $T_1$ con $h = 1$, dove i termini $c_j h^{2j}$ non sono piccoli.

::: pitfall pit:num-extrapolation (L'estrapolazione ha bisogno della legge dell'errore)
L'@eq:num-richardson elimina il termine $c h^p$ solo se l'errore ha questa forma. Per $\int_0^1 \sqrt x\,dx$ l'errore di $T_n$ si comporta come $h^{1.5}$, e il passo con il fattore 4 elimina il termine sbagliato. Una verifica aiuta: se i rapporti $(A(h) - A(h/2))/(A(h/2) - A(h/4))$ sono vicini a $2^p$, la legge vale con la potenza $p$; se non lo sono, non estrapolare con $p$.
:::

::: check chk:num-richardson
1. Da $T_1 = 0.75$ e $T_2 = 17/24$ per $\int_1^2 dx/x$, calcola $(4T_2 - T_1)/3$ come frazione e confrontalo con $S_2$.
2. Un metodo ha $A(h) = A + c h + O(h^2)$. Quale combinazione di $A(h)$ e $A(h/2)$ ha errore $O(h^2)$?
3. Usa l'@eq:num-trapezoid-expansion per calcolare il valore corretto $T_2 - h^2/16$ per $\int_1^2 dx/x$, e il suo errore.
:::
