---
title: La formula di Riemann-Hurwitz
source: content/G6-riemann-surfaces/02-branched-coverings/04-brc-riemann-hurwitz.md
source_hash: "0a299b72"
translator: agent
reviewed_by: ""
---

Un rivestimento a $n$ fogli moltiplica la caratteristica di Eulero per $n$ (@prop:cell-covering-euler). Un rivestimento ramificato fa lo stesso, eccetto che ogni punto di ramificazione $p$ toglie $e_p - 1$ punti da una fibra. Questa sezione trasforma quel conteggio in una formula per il genere.

## La formula

::: theorem thm:brc-riemann-hurwitz (Riemann-Hurwitz) {lean="none: Mathlib has no genus or Euler characteristic of a surface and no degree of a holomorphic map"}
Sia $f \colon X \to Y$ un rivestimento ramificato di grado $n$, dove $X$ ha genere $g$ e $Y$ ha genere $h$. Allora la **formula di Riemann-Hurwitz**
$$ 2g - 2 = n (2h - 2) + \sum_{p \in X} (e_p - 1) $$ {#eq:brc-riemann-hurwitz}
vale. La somma è finita, poiché solo i punti di ramificazione contribuiscono.
:::

::: proof
La dimostrazione si articola in tre passi.

1. Triangola $Y$ in modo che i punti di diramazione siano vertici e ogni triangolo sia piccolo.
2. Solleva ogni triangolo in $n$ triangoli di $X$.
3. Conta le celle di $X$.

Sia $B$ il luogo di diramazione. Per ogni $b \in B$ scegli un disco $D_b$ come nell'@eq:brc-over-disc, con i dischi a due a due disgiunti.

*Una triangolazione di $Y$.* Per la @prop:rsurf-orientable, $Y$ è una superficie liscia compatta, quindi ammette una triangolazione finita per il @thm:pou-triangulation. Se $b \in B$ cade all'interno di un triangolo, uniscilo ai tre vertici, il che divide il triangolo in tre. Se $b$ cade all'interno di un lato, uniscilo ai vertici opposti dei due triangoli che condividono quel lato. Dopo questi passi ogni punto di $B$ è un vertice. La suddivisione baricentrica mantiene i vertici e riduce i simplessi (@lem:exc-diameter). Per il numero di Lebesgue del ricoprimento aperto di $Y$ formato da $Y \setminus B$ e dai dischi $D_b$ (@thm:cpt-lebesgue-number), dopo un numero sufficiente di suddivisioni ogni triangolo chiuso è contenuto in uno di questi insiemi. Un triangolo chiuso incontra $B$ solo nei suoi vertici. Quindi un triangolo chiuso con un vertice $b \in B$ è contenuto in $D_b$, mentre gli altri sono contenuti in $Y \setminus B$.

*Sollevamento dei simplessi.* Sia $T$ un triangolo chiuso o un lato senza vertici in $B$. È semplicemente connesso ed è contenuto in $Y \setminus B$, quindi per la @prop:brc-covering-off-branch e il @cor:covr-simply-connected-lift l'inclusione di $T$ ammette $n$ sollevamenti in $X$, uno per ogni punto sopra un punto di $T$. Un sollevamento è continuo e iniettivo sul compatto $T$, quindi è un omeomorfismo sulla sua immagine. Ora sia $T$ un triangolo con vertice $b \in B$. L'insieme $T \setminus \{ b \}$ è semplicemente connesso ed è contenuto in $D_b \setminus \{ b \}$. Per l'@eq:brc-over-disc, $f^{-1}(D_b \setminus \{ b \})$ è l'unione dei dischi privati del centro $U_i \setminus \{ p_i \}$, sui quali $f$ è il rivestimento $z_i \mapsto z_i^{k_i}$. Quindi $T \setminus \{ b \}$ ha $k_i$ sollevamenti in $U_i$, e $n$ sollevamenti in tutto. Ogni sollevamento si estende in modo continuo a $T$ con $b \mapsto p_i$, poiché $|z_i| = |w|^{1/k_i}$ tende a $0$ con $w$. Anche qui ogni sollevamento è iniettivo (@fig:brc-lifted-triangulation).

*Conteggio.* I vertici, i lati aperti e i triangoli aperti sollevati sono le celle di una struttura CW finita su $X$, con i triangoli chiusi sollevati come celle chiuse $2$-dimensionali. Sia $Y$ dotato di $V$ vertici, $E$ lati e $F$ triangoli. Ogni lato aperto e ogni triangolo aperto ha $n$ sollevamenti. Un vertice esterno a $B$ ha $n$ punti sopra, mentre $b \in B$ ha
$$ |f^{-1}(b)| = n - \sum_{p \in f^{-1}(b)} (e_p - 1) . $$
Quindi $\chi(X) = n V - n E + n F - \sum_{p} (e_p - 1) = n \chi(Y) - \sum_p (e_p - 1)$, per il @thm:cell-euler-invariance. Con $\chi = 2 - 2g$ dall'@eq:rsurf-euler-genus, ottieni @eq:brc-riemann-hurwitz.
:::

::: figure fig:brc-lifted-triangulation {fig=g6-brc-lifted-triangulation width=0.8}
A destra, i triangoli di $Y$ attorno a un punto di diramazione $b$, disegnati come un esagono formato da sei triangoli. A sinistra, il loro sollevamento con un'applicazione con $e_p = 2$ sopra $b$: dodici triangoli attorno a $p$, poiché ogni triangolo ha due sollevamenti e il vertice $b$ ne ha uno.
:::

Per la parte 1 della @prop:brc-monodromy-product, il contributo di un punto di diramazione $b$ è $n$ meno il numero di cicli della sua monodromia locale. Il pacchetto Go `monodromy` fa questo.

::: algorithm alg:brc-genus (Genere dalla monodromia)
In ingresso: il grado $n$, il genere $h$ di $Y$ e le monodromie locali $\sigma_b \in S_n$ per $b \in B$ di un rivestimento ramificato, tale che $X$ sia connesso.

1. Per ogni $b$, conta i cicli $c(\sigma_b)$ di $\sigma_b$, inclusi i punti fissi.
2. Poni $R = \sum_b (n - c(\sigma_b))$.
3. Se $R$ è dispari, fermati: i dati non corrispondono a un rivestimento ramificato. Altrimenti restituisci $g = 1 + n (h - 1) + R/2$.
:::

::: lean alg:brc-genus
:::

L'algoritmo non verifica la connessione. Per $h = 0$ le $\sigma_b$ devono generare un gruppo transitivo: l'elenco $(1 \, 2)$, $(1 \, 2)$ in $S_3$ dà $g = -1$.

```go file=examples/G6/monodromy/genus.go region=genus
// Genus returns the genus g of a branched covering of degree n of a surface
// of genus h with the local monodromies sigmas, by the Riemann-Hurwitz
// formula 2g - 2 = n(2h - 2) + R with R = sum of n - cycles(sigma).
func Genus(n, h int, sigmas [][]int) (int, error) {
    if n < 1 || h < 0 {
        return 0, fmt.Errorf("monodromy: degree %d and genus %d", n, h)
    }
    R := 0
    for _, s := range sigmas {
        if len(s) != n {
            return 0, fmt.Errorf("monodromy: %v is not in S_%d", s, n)
        }
        c, err := Cycles(s)
        if err != nil {
            return 0, err
        }
        R += n - c
    }
    if R%2 != 0 {
        return 0, fmt.Errorf("monodromy: R = %d is odd", R)
    }
    return 1 + n*(h-1) + R/2, nil
}
```

Per il toro e $\wp$, la @prop:brc-wp-degree dà $n = 2$, $h = 0$ e quattro punti con $e = 2$. La formula dice $2g - 2 = 2(-2) + 4 = 0$, quindi $g = 1$, come deve essere. Per $z \mapsto z^n$ dice $-2 = n(-2) + 2(n - 1)$. Poiché la somma nell'@eq:brc-riemann-hurwitz non è negativa, la formula dà $g \ge h$ per ogni rivestimento ramificato.

## Superfici iperellittiche

::: definition def:brc-hyperelliptic (Superficie iperellittica) {lean="none: the definition uses the genus of a compact surface, which Mathlib does not have"}
Una superficie di Riemann compatta di genere $g \ge 2$ è una **superficie di Riemann iperellittica** se ammette un rivestimento ramificato di grado $2$ su $\mathbb{P}^1$.
:::

Sia $h \in \mathbb{C}[x]$ un polinomio di grado $N \ge 1$ con $N$ radici distinte, e sia $m = \lceil N/2 \rceil$. Sia $X$ la curva affine $y^2 = h(x)$, incollata alla curva affine $v^2 = k(u)$ con $k(u) = u^{2m} h(1/u)$ lungo $x \ne 0$, $u \ne 0$, con $u = 1/x$ e $v = y/x^m$. Questa è la costruzione dell'@eq:rsurf-second-chart per $x^5 - 1$.

::: proposition prop:brc-hyperelliptic-genus (Genere di $y^2 = h(x)$) {lean="none: the proof needs the Riemann-Hurwitz formula and the charts of the curve y² = h(x), and Mathlib has neither"}
La superficie $X$ è compatta, la funzione $x$ è un rivestimento ramificato $X \to \mathbb{P}^1$ di grado $2$ con $2m$ punti di diramazione, e $X$ ha genere $m - 1$. Quindi per $N = 2g + 1$ oppure $N = 2g + 2$ con $g \ge 2$, $X$ è iperellittica di genere $g$.
:::

::: proof
Il polinomio $k$ ha le radici $1/a$ per ogni radice $a \ne 0$ di $h$, e anche la radice semplice $0$ quando $N$ è dispari. Quindi $k$ ha radici distinte, la seconda curva affine è liscia e $X$ è compatta come nella Sezione 1.7. È connessa, poiché tutte e due le curve affini sono connesse per la @prop:rsurf-hyperelliptic-chart e si sovrappongono. Sopra $x_0 \in \mathbb{C}$ ci sono due punti se $h(x_0) \ne 0$. Sopra ogni radice di $h$ c'è un punto con $e = 2$, per il calcolo della Sezione 2.1. Se $N$ è pari, $k(0)$ è il coefficiente direttivo di $h$, quindi $u = 0$ dà due punti $v = \pm \sqrt{k(0)}$ e nessuna ramificazione. Se $N$ è dispari, $u = 0$ è una radice semplice di $k$, quindi c'è un punto sopra $\infty$, con $e = 2$. In tutti e due i casi ci sono $2m$ punti di ramificazione con $e = 2$. Allora l'@eq:brc-riemann-hurwitz dà $2g - 2 = 2(-2) + 2m$, quindi $g = m - 1$.
:::

La superficie di $y^2 = x^5 - 1$ ha genere $2$. I casi $N = 3$ e $N = 4$ danno genere $1$; la cubica $y^2 = 4x^3 - g_2 x - g_3$ del @thm:ell-differential-equation è uno di essi. La @fig:brc-hyperelliptic-cuts costruisce la stessa superficie a partire da due sfere tagliate. Ogni superficie iperellittica è la superficie di un'equazione di questo tipo, ma la dimostrazione richiede la forma algebrica del teorema di esistenza della Sezione 2.6, che il Capitolo 8 dimostra.

::: figure fig:brc-hyperelliptic-cuts {fig=g6-brc-hyperelliptic-cuts width=0.85}
Due copie di $\mathbb{P}^1$, ognuna tagliata lungo tre archi che uniscono a coppie i sei punti di diramazione di $y^2 = x^5 - 1$, con un arco che termina in $\infty$. I lati contrassegnati con la stessa lettera vengono incollati a croce. Il risultato sono due sfere unite da tre tubi, una superficie di genere $2$.
:::

::: check chk:brc-riemann-hurwitz
1. Verifica l'@eq:brc-riemann-hurwitz per $z \mapsto z^2 + 1/z^2$, con i punti di ramificazione del @chk:brc-degree.
2. Trova il genere della superficie di $y^2 = x^7 - x$ e il numero dei suoi punti sopra $\infty$.
3. Una superficie di genere $1$ può avere un rivestimento ramificato di grado $3$ su una superficie di genere $2$?
:::
