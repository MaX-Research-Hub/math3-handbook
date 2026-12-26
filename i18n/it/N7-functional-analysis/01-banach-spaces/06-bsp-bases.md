---
title: Separabilità e basi
source: content/N7-functional-analysis/01-banach-spaces/06-bsp-bases.md
source_hash: "1e8da29c"
translator: agent
reviewed_by: ""
---

Uno spazio metrico è [[separable-space|separabile]] quando ha un sottoinsieme denso numerabile (@def:mtop-separable). La maggior parte degli spazi di questo libro è separabile, e di solito una famiglia numerabile di elementi semplici approssima ogni elemento.

- $\ell^p$ per $p < \infty$, e $c_0$. Dato $x$ e $\varepsilon > 0$, scegli $N$ in modo che la coda sia $\sum_{k > N} |x_k|^p < \varepsilon^p$ oppure, in $c_0$, che sia $|x_k| < \varepsilon$ per $k > N$. Poi sostituisci $x_1, \dots, x_N$ con razionali vicini. Così le successioni di $c_{00}$ a termini razionali sono dense.
- $C[0, 1]$, dove i polinomi a coefficienti razionali sono densi (@cor:sw-separable).
- $L^p(\mathbb{R}^n)$ per $p < \infty$. Le funzioni a gradini sono dense (@thm:lsp-dense), e ogni funzione a gradini è vicina a una con valori razionali su scatole con vertici razionali.

## Uno spazio non separabile

N3 ha dimostrato che $\ell^\infty$ non è separabile (@thm:mtop-linf-not-separable). Due successioni diverse di zeri e uni distano $1$ tra loro, e sono un'infinità non numerabile. La @fig:bsp-nonseparable ne mostra otto, attraverso i primi tre termini.

::: figure fig:bsp-nonseparable {fig=n7-bsp-nonseparable width=0.45}
Il cubo $[0, 1]^3$ con i suoi otto vertici, etichettati da tre cifre $0$ o $1$. Un vertice dà i primi tre termini di una successione di zeri e uni. Due vertici qualsiasi distano $1$ nella norma del massimo, lungo uno spigolo come lungo la diagonale da $000$ a $111$ (linea tratteggiata).
:::

::: proposition prop:bsp-ellinfty-nonseparable (Due spazi non separabili)
Gli spazi $\ell^\infty$ e $L^\infty[0, 1]$ non sono separabili.
:::

::: proof
Il caso di $\ell^\infty$ è il @thm:mtop-linf-not-separable. In $L^\infty[0, 1]$, prendi le funzioni $f_t = \mathbf{1}_{[0, t]}$ per $0 < t \le 1$. Per $s < t$, $|f_t - f_s| = 1$ sull'intervallo $(s, t]$ di misura positiva, quindi $\lVert f_t - f_s \rVert_\infty = 1$. Così le palle aperte di raggio $\frac12$ centrate negli $f_t$ sono disgiunte. Un insieme denso ha un punto in ciascuna di queste palle, che sono un'infinità non numerabile, quindi non è numerabile.
:::

::: lean prop:bsp-ellinfty-nonseparable
:::

## Basi di Schauder

::: definition def:bsp-schauder-basis (Base di Schauder)
Una successione $(e_n)_{n \ge 1}$ in uno spazio di Banach $X$ è una **base di Schauder** se ogni $x \in X$ si scrive in un solo modo come $x = \sum_{n = 1}^\infty a_n e_n$ con $a_n$ reali, dove la serie converge in norma.
:::

::: lean def:bsp-schauder-basis
:::

L'ordine dei termini conta, poiché la serie può non convergere assolutamente. I vettori unitari $e_n$ formano una base di Schauder di $\ell^p$ per $p < \infty$ e di $c_0$. La somma parziale $\sum_{n \le N} x_n e_n$ differisce da $x$ per la coda di $x$, che tende a $0$. I coefficienti sono unici, poiché il termine $k$-esimo di una somma $\sum a_n e_n$ che converge in norma è $a_k$. In $\ell^\infty$ i vettori unitari non formano una base: ogni loro combinazione finita dista almeno $1$ da $\mathbf{1} = (1, 1, \ldots)$.

Lo spazio $c$ ha la base di Schauder $\mathbf{1}, e_1, e_2, \ldots$ (@exr:bsp-basis-c).

## Il sistema di Faber-Schauder

Una base di $C[0, 1]$ si costruisce con funzioni «a cappello». Per $j \ge 0$ e $0 \le k < 2^j$, il cappello $h_{j,k}$ di livello $j$ e posizione $k$ è la funzione che vale $0$ fuori da $[k 2^{-j}, (k + 1) 2^{-j}]$, vale $1$ nel punto medio di questo intervallo, ed è lineare su ogni metà. Il **sistema di Faber-Schauder** è la successione
$$ 1, \; x, \; h_{0,0}, \; h_{1,0}, \; h_{1,1}, \; h_{2,0}, \dots, h_{2,3}, \; h_{3,0}, \dots $$
con i livelli in ordine e, dentro un livello, le posizioni in ordine. La @fig:bsp-faber-schauder mostra i suoi primi sette cappelli.

::: figure fig:bsp-faber-schauder {fig=n7-bsp-faber-schauder width=0.95}
I cappelli di livello $0$, $1$ e $2$ del sistema di Faber-Schauder: un cappello su $[0, 1]$, due sulle metà e quattro sui quarti. Ogni cappello ha altezza $1$ nel punto medio del suo intervallo.
:::

I coefficienti di una funzione $f \in C[0, 1]$ si ricavano dai suoi valori nei punti diadici $m/2^n$. Sia $L_n f$ la poligonale per i punti $(m/2^n, f(m/2^n))$, $m = 0, \dots, 2^n$: è l'interpolante di $f$ di livello $n$. Allora $L_0 f = f(0) + (f(1) - f(0)) x$. La differenza $L_{j+1} f - L_j f$ è una poligonale che si annulla nei punti $m/2^j$, quindi è una somma di cappelli di livello $j$. Il suo valore nel punto medio di un cappello dà il coefficiente
$$ a_{j,k} = f\big((2k + 1) 2^{-j-1}\big) - \tfrac12 \big( f(k 2^{-j}) + f((k + 1) 2^{-j}) \big) , $$
e $L_n f = f(0) + (f(1) - f(0)) x + \sum_{j < n} \sum_k a_{j,k} h_{j,k}$.

::: example ex:bsp-faber-square (La parabola)
Per $f(x) = x^2$ e un cappello su $[l, r]$ con $r - l = 2^{-j}$, il coefficiente è $\big(\frac{l + r}{2}\big)^2 - \frac{l^2 + r^2}{2} = -\frac{(r - l)^2}{4} = -4^{-j-1}$. Su una cella $[l, r]$ di ampiezza $2^{-n}$, $L_n f(x) - f(x) = (x - l)(r - x)$, quindi $\lVert L_n f - f \rVert_\infty = 4^{-n-1}$. Ogni nuovo livello divide l'errore per $4$. La @fig:bsp-interpolants mostra $L_1 f$, $L_2 f$ e gli scarti.
:::

::: figure fig:bsp-interpolants {fig=n7-bsp-interpolants width=0.95}
A sinistra: $f(x) = x^2$ con le sue poligonali $L_1 f$ e $L_2 f$, che coincidono con $f$ nei punti diadici. A destra: gli scarti $L_n f - f$ per $n = 1, \dots, 4$. Ogni curva ha il doppio degli archi della precedente, alti un quarto: $\frac1{16}$, $\frac1{64}$, $\frac1{256}$ e $\frac1{1024}$.
:::

::: theorem thm:bsp-faber-schauder (Base di Faber-Schauder)
Il sistema di Faber-Schauder è una base di Schauder di $C[0, 1]$. I coefficienti di $f$ sono $f(0)$, $f(1) - f(0)$ e i numeri $a_{j,k}$.
:::

::: proof
1. Una somma parziale della serie di $f$ con almeno un cappello si ferma dopo un cappello $h_{n,k}$. È $L_n f$ più i cappelli $h_{n,0}, \dots, h_{n,k}$ con i loro coefficienti, quindi è la poligonale per i punti del grafico di $f$ nei punti diadici $m 2^{-n-1}$ in $[0, (k + 1) 2^{-n}]$ e $m 2^{-n}$ nel resto di $[0, 1]$. Due nodi vicini distano al più $2^{-n}$.
2. Sia $g$ una poligonale per i punti del grafico di $f$ in nodi vicini distanti al più $\eta$. Su un pezzo $[u, v]$, il valore $g(x)$ sta tra $f(u)$ e $f(v)$, quindi $|g(x) - f(x)| \le \max(|f(u) - f(x)|, |f(v) - f(x)|)$. Per la continuità uniforme questo tende a $0$ con $\eta$, uniformemente in $x$. Con il punto 1, le somme parziali convergono a $f$ in $C[0, 1]$.
3. Per l'unicità, supponi che una serie $b_0 + b_1 x + \sum b_{j,k} h_{j,k}$, nell'ordine del sistema, converga uniformemente a $0$. Tutti i cappelli si annullano in $0$ e $1$, quindi $b_0 = 0$ e $b_0 + b_1 = 0$. Nel punto medio $t = (2k + 1) 2^{-j-1}$ di $h_{j,k}$, ogni cappello successivo si annulla. Un cappello $h_{j,k'}$ con $k' > k$ vale $0$ fuori da $[k' 2^{-j}, (k' + 1) 2^{-j}]$, che non contiene $t$. Un cappello di livello $j' > j$ vale $0$ in $t$, poiché $t$ è un multiplo di $2^{-j'}$. Quindi il valore della serie in $t$ è $b_{j,k}$ più i termini precedenti. Per induzione lungo l'ordine, ogni coefficiente è $0$. Applica questo alla differenza di due sviluppi di $f$.
:::

::: lean thm:bsp-faber-schauder
:::

L'algoritmo calcola i coefficienti dei livelli inferiori a $n$ a partire dai $2^n + 1$ valori $f(m/2^n)$.

::: algorithm alg:bsp-faber (I coefficienti di Faber-Schauder)
1. dato $f$ su $[0, 1]$ e un livello $n$
2. sia $a_0 = f(0)$ e $a_1 = f(1) - f(0)$
3. per $j = 0, \dots, n - 1$
4. | sia $w = 2^{-j}$
5. | per $k = 0, \dots, 2^j - 1$
6. | | sia $a_{j,k} = f(kw + w/2) - \frac12 (f(kw) + f(kw + w))$
7. restituisci $a_0$, $a_1$ e gli $a_{j,k}$
:::

```go file=examples/N7/normspace/normspace.go region=faber
a0, a1 = f(0), f(1)-f(0)
c = make([][]float64, n)
for j := 0; j < n; j++ {
    w := math.Ldexp(1, -j) // the width of a hat of level j
    c[j] = make([]float64, 1<<j)
    for k := range c[j] {
        l := float64(k) * w
        c[j][k] = f(l+w/2) - (f(l)+f(l+w))/2
    }
}
return a0, a1, c
```

I test verificano che la serie di questi coefficienti è uguale a $L_n f$, che ogni coefficiente di $x^2$ al livello $j$ è $-4^{-j-1}$ e che $\lVert L_n x^2 - x^2 \rVert_\infty = 4^{-n-1}$.

## Le basi danno la separabilità

::: theorem thm:bsp-basis-separable (Una base rende uno spazio separabile)
Uno spazio di Banach con una base di Schauder è separabile.
:::

::: proof
Sia $(e_n)$ una base di Schauder di $X$. Le somme finite $\sum_{n \le N} q_n e_n$ con $q_n$ razionali formano un insieme numerabile $D$. Dato $x = \sum a_n e_n$ e $\varepsilon > 0$, scegli $N$ tale che $\lVert x - \sum_{n \le N} a_n e_n \rVert < \varepsilon/2$. Poi scegli i razionali $q_n$ con $|a_n - q_n| \, \lVert e_n \rVert < \varepsilon/(2N)$ per $n \le N$. La disuguaglianza triangolare dà $\lVert x - \sum_{n \le N} q_n e_n \rVert < \varepsilon$, quindi $D$ è denso.
:::

::: lean thm:bsp-basis-separable
:::

Quindi $\ell^\infty$ e $L^\infty[0, 1]$ non hanno una base di Schauder. Banach chiese nel suo libro del 1932 se ogni spazio di Banach separabile ha una base di Schauder [@banach1932]. Enflo rispose no nel 1973 [@enflo1973]. Costruì uno spazio di Banach separabile privo della seguente proprietà più debole. Uno spazio di Banach $X$ ha la **proprietà di approssimazione** se per ogni insieme compatto $K \subseteq X$ e ogni $\varepsilon > 0$ esiste un operatore limitato $T$ su $X$ con immagine di dimensione finita tale che $\lVert T x - x \rVert < \varepsilon$ per ogni $x \in K$. Uno spazio con una base di Schauder ha la proprietà di approssimazione. La dimostrazione maggiora le applicazioni «somma parziale» con il teorema dell'applicazione aperta e il principio di limitatezza uniforme del Capitolo 5, e qui diamo solo l'enunciato.

::: check chk:bsp-bases
1. Trova i coefficienti di Faber-Schauder di $f(x) = |2x - 1|$.
2. Dimostra che le successioni di zeri e uni con solo un numero finito di uni formano un insieme numerabile. Perché questo non contraddice la @prop:bsp-ellinfty-nonseparable?
3. $(e_1, e_1 + e_2, e_1 + e_2 + e_3, \ldots)$ è una base di Schauder di $c_0$?
:::
