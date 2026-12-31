---
title: Rivestimenti ramificati e monodromia
source: content/G6-riemann-surfaces/02-branched-coverings/03-brc-coverings.md
source_hash: "6f27ee82"
translator: agent
reviewed_by: ""
---

Lontano dai suoi punti di diramazione, un'applicazione olomorfa non costante tra superfici compatte è un rivestimento nel senso di G5. Quindi un laccio che evita i punti di diramazione permuta i punti di una fibra. Questa sezione mostra che queste permutazioni determinano come i fogli si incontrano sopra ogni punto di diramazione.

## Rivestimenti lontano dai punti di diramazione

::: definition def:brc-branched-covering (Rivestimento ramificato)
Siano $X$ e $Y$ superfici di Riemann compatte. Un **rivestimento ramificato** di $Y$ è un'applicazione olomorfa non costante $f \colon X \to Y$. Il suo numero di fogli è $\deg f$, e il suo luogo di diramazione è l'insieme finito $B \subset Y$ dei suoi punti di diramazione.
:::

::: lean def:brc-branched-covering
:::

Poiché $B$ è finito e $X$ e $Y$ sono superfici connesse, gli insiemi $Y \setminus B$ e $X \setminus f^{-1}(B)$ sono connessi e aperti.

::: proposition prop:brc-covering-off-branch (Un rivestimento lontano dai punti di diramazione) {lean="none: the proof uses the degree of a holomorphic map between compact surfaces, which Mathlib does not have"}
Sia $f \colon X \to Y$ un rivestimento ramificato di grado $n$ con luogo di diramazione $B$. Allora $f$ si restringe a un rivestimento $X \setminus f^{-1}(B) \to Y \setminus B$ con $n$ fogli, nel senso della @def:covr-covering.
:::

::: proof
Sia $q \in Y \setminus B$, con fibra $\{ p_1, \dots, p_r \}$. Ogni $e_{p_i}$ vale $1$, quindi $r = n$. Considera gli insiemi $U_i$ e $V$ della dimostrazione del @thm:brc-degree, con $V$ un disco aperto nella carta $w$ che non contiene punti di $B$. Ogni $k_i$ vale $1$, quindi $f$ manda $U_i \cap f^{-1}(V)$ omeomorficamente su $V$. Questi $n$ insiemi sono disgiunti e la loro unione è $f^{-1}(V)$. Quindi $V$ è uniformemente rivestito.
:::

Sopra un piccolo disco attorno a un punto di diramazione la situazione è quella della @fig:brc-opening, ripetuta. Sia $b \in B$, con una carta $w$ in $b$, $w(b) = 0$, e sia $D$ il disco $|w| < \delta$, senza altri punti di $B$. Se $\delta$ è piccolo, la dimostrazione del @thm:brc-degree dà
$$ f^{-1}(D) = U_1 \sqcup \dots \sqcup U_r , $$ {#eq:brc-over-disc}
dove $U_i$ è un disco attorno al punto $p_i$ sopra $b$ con una carta $z_i$, e $f$ è $z_i \mapsto z_i^{k_i}$ su $U_i$, con $k_i = e_{p_i}$.

## Monodromia

Fissa un punto base $y_0 \in Y \setminus B$, e numera i punti della sua fibra $F = f^{-1}(y_0)$ come $1, \dots, n$. Per un laccio $\gamma$ in $Y \setminus B$ con base $y_0$ e un punto $x \in F$, sia $x \cdot [\gamma]$ l'estremo del sollevamento di $\gamma$ che parte da $x$ (@cor:covr-path-lifting). Per l'@eq:covr-fiber-action questa è un'azione a destra di $\pi_1(Y \setminus B, y_0)$ su $F$. Lasciamo agire le permutazioni a destra e scriviamo $x^\sigma$ per l'immagine di $x$ secondo $\sigma$. Un prodotto $\sigma \tau$ significa prima $\sigma$, poi $\tau$.

::: definition def:brc-monodromy (Monodromia)
La **rappresentazione di monodromia** di $f$ è l'omomorfismo
$$ \rho \colon \pi_1(Y \setminus B, y_0) \to S_n , \qquad x^{\rho [\gamma]} = x \cdot [\gamma] . $$ {#eq:brc-monodromy}
La sua immagine è il **gruppo di monodromia** di $f$.
:::

::: lean def:brc-monodromy
:::

Poiché un prodotto di lacci si solleva nel prodotto dei sollevamenti, $\rho([\gamma][\delta]) = \rho[\gamma] \, \rho[\delta]$. Un'altra numerazione di $F$ coniuga $\rho$ per una permutazione. Lo fa anche un cammino verso un altro punto base, per sollevamento. Il gruppo di monodromia è transitivo, poiché $X \setminus f^{-1}(B)$ è connesso per archi, come nella dimostrazione della @prop:covr-sheets.

Ora sia $Y = \mathbb{P}^1$ e $B = \{ b_1, \dots, b_m \}$. Scegli dischi chiusi disgiunti $D_i$ attorno ai $b_i$, e archi $c_i$ da $y_0$ a un punto della circonferenza $\partial D_i$. Gli archi si incontrano solo in $y_0$, lasciano $y_0$ nell'ordine $c_1, \dots, c_m$ in senso antiorario, e incontrano i dischi solo ai loro estremi. Sia $\gamma_i$ il laccio che percorre $c_i$, una volta attorno a $\partial D_i$ in senso antiorario, e ritorna lungo $c_i$. Questi sono i lacci standard per $B$ (@fig:brc-monodromy). La monodromia locale in $b_i$ è $\sigma_i = \rho[\gamma_i]$.

::: proposition prop:brc-monodromy-product (Monodromia locale) {lean="none: Mathlib does not make the Riemann sphere a complex manifold and has no generators of the fundamental group of a punctured sphere"}
Sia $f \colon X \to \mathbb{P}^1$ un rivestimento ramificato di grado $n$ con luogo di diramazione contenuto in $B = \{ b_1, \dots, b_m \}$, e siano $\sigma_1, \dots, \sigma_m$ le sue monodromie locali.

1. La permutazione $\sigma_i$ ha un ciclo per ogni punto $p$ sopra $b_i$, di lunghezza $e_p$.
2. $\sigma_1 \sigma_2 \cdots \sigma_m = 1$.
3. Le permutazioni $\sigma_1, \dots, \sigma_m$ generano il gruppo di monodromia, quindi generano un sottogruppo transitivo di $S_n$.
:::

::: proof
1. Prendi $D_i$ dentro un disco $D$ come nell'@eq:brc-over-disc, e sia $y_1$ l'estremo di $c_i$, con $w(y_1) = c \ne 0$. In $U_j$ i punti sopra $y_1$ sono le $k_j$ radici di $z_j^{k_j} = c$. Quando $w$ percorre la circonferenza $|w| = |c|$, il sollevamento dalla radice $a$ va in $a e^{2 \pi i / k_j}$. Quindi il laccio attorno a $\partial D_i$ permuta la fibra sopra $y_1$ con un ciclo di lunghezza $k_j$ per ogni $j$. Il sollevamento di $c_i$ trasporta la fibra sopra $y_0$ alla fibra sopra $y_1$, quindi $\sigma_i$ è coniugata a questa permutazione e ha le stesse lunghezze di ciclo.

2. Sia $E$ un disco chiuso in $\mathbb{P}^1$ che contiene i $D_i$ e gli archi, con $y_0$ sulla sua circonferenza di bordo. Il laccio $\gamma_1 \cdots \gamma_m$ è omotopo in $E \setminus B$ al bordo di $E$, percorso una volta da $y_0$: spingilo verso l'esterno attraverso le regioni di $E$ tra archi consecutivi. Il bordo di $E$ è anche il bordo del disco chiuso $\mathbb{P}^1 \setminus \operatorname{int} E$, che non contiene punti di $B$. Quindi è nullomotopo in $\mathbb{P}^1 \setminus B$, e $\sigma_1 \cdots \sigma_m = \rho(1) = 1$.

3. L'insieme $\mathbb{P}^1 \setminus B$ è omeomorfo al piano meno $m - 1$ punti, con un'applicazione di Möbius che manda $b_m$ in $\infty$. Come nell'@ex:svk-figure-eight, il piano meno $m - 1$ punti ha un gruppo fondamentale libero, generato da lacci attorno ai punti uno alla volta (@prop:svk-wedge). A meno di omotopia questi lacci sono $\gamma_1, \dots, \gamma_{m-1}$, quindi i $\sigma_i$ generano l'immagine di $\rho$.
:::

La dimostrazione mostra di più: $\pi_1(\mathbb{P}^1 \setminus B, y_0)$ è libero su $\gamma_1, \dots, \gamma_{m-1}$, e $\gamma_m = (\gamma_1 \cdots \gamma_{m-1})^{-1}$. La parte 1 vale per qualsiasi $Y$: il tipo di ciclo della monodromia locale in $b$ elenca le molteplicità sopra $b$.

::: figure fig:brc-monodromy {fig=g6-brc-monodromy width=0.62}
I sei punti di diramazione di $x$ sulla superficie di $y^2 = x^5 - 1$, visti nel piano di $x$: le radici quinte dell'unità, e $\infty$ fuori dal disegno. I lacci standard $\gamma_1, \dots, \gamma_5$ da $y_0 = 0$ girano attorno alle radici, e $\gamma_6$ gira attorno a $\infty$. Ognuno scambia i due valori di $y$.
:::

::: example ex:brc-monodromy-examples (Monodromia delle quattro applicazioni)
Per $z \mapsto z^n$, con $B = \{ 0, \infty \}$ e la fibra sopra $1$ numerata con $\zeta^j \mapsto j + 1$, il laccio attorno a $0$ dà il ciclo di lunghezza $n$ $\sigma_0 = (1 \, 2 \, \cdots \, n)$, come nella Sezione 2.1. La parte 2 dà $\sigma_\infty = \sigma_0^{-1}$.

Per $x$ sulla superficie di $y^2 = x^5 - 1$, la fibra sopra $y_0 = 0$ è $\{ (0, i), (0, -i) \}$. Sopra ognuno dei sei punti di diramazione c'è un punto con $e = 2$, quindi ogni $\sigma_i$ è la trasposizione $(1 \, 2)$, e infatti $(1 \, 2)^6 = 1$. La funzione $\wp$ ha anch'essa $\sigma_i = (1 \, 2)$, in quattro punti di diramazione.

Per la curva di Fermat $C_d$, la fibra sopra $x = 0$ è $\{ (0 : \omega^j : 1) \}$ con $\omega = e^{2 \pi i / d}$. Vicino a $x = \zeta$ con $\zeta^d = 1$, la funzione $1 - x^d$ ha uno zero semplice. Quindi lungo $\gamma_k$ attorno a $\zeta^k$ il valore $y = (1 - x^d)^{1/d}$ viene moltiplicato per $\omega$. Ogni $\sigma_k$ è lo spostamento $j \mapsto j + 1$ modulo $d$, un ciclo di lunghezza $d$, e il prodotto dei $d$ spostamenti è $1$.
:::

Il pacchetto Go `monodromy` calcola queste permutazioni seguendo le radici $y$ di $F(x, y) = 0$ lungo i lacci $\gamma_i$, con il prolungamento dell'@alg:rsurf-continue.

::: algorithm alg:brc-monodromy (Monodromia per prolungamento) {lean="none: the proof that the method is correct needs bounds on the distance between the roots along the path, which Mathlib does not have"}
In ingresso: un polinomio $F(x, y)$ di grado $n$ in $y$, un punto base $x_0$, e un laccio poligonale $\gamma$ in $x_0$ che evita i punti di diramazione.

1. Calcola le $n$ radici $y_1, \dots, y_n$ di $F(x_0, y) = 0$, e poni $Y_j = y_j$.
2. Cammina lungo $\gamma$ in passi da $x$ a $x'$, abbastanza corti che le radici si muovano meno della metà della loro distanza minima. A ogni passo sostituisci ogni $Y_j$ con la radice di $F(x', y) = 0$ più vicina, raffinata con il metodo di Newton.
3. Alla fine, $Y_j$ è una radice $y_{\sigma(j)}$ di $F(x_0, y) = 0$. Restituisci la permutazione $j \mapsto \sigma(j)$.
:::

```go file=examples/G6/monodromy/monodromy.go region=loop
// Monodromy follows the roots of F(x, y) = 0 along the closed polygon
// loop[0], loop[1], ..., loop[0] and returns the permutation sigma with
// sigma[j] = k when the root roots[j] at loop[0] ends at roots[k].
func Monodromy(F Curve, loop []complex128) (sigma []int, roots []complex128, err error) {
    roots, err = Roots(F(loop[0]))
    if err != nil {
        return nil, nil, err
    }
    Y := append([]complex128(nil), roots...)
    for s := range loop {
        p, q := loop[s], loop[(s+1)%len(loop)]
        for t, h := 0.0, 1.0/16; t < 1; {
            h = math.Min(h, 1-t)
            a := F(p + complex(t+h, 0)*(q-p))
            Z, ok := make([]complex128, len(Y)), true
            for j := range Y {
                Z[j], ok = newton(a, Y[j])
                if !ok || cmplx.Abs(Z[j]-Y[j]) >= minDist(Y)/2 {
                    ok = false
                    break
                }
            }
            if !ok {
                if h /= 2; h < 1e-12 {
                    x := p + complex(t, 0)*(q-p)
                    return nil, nil, fmt.Errorf("monodromy: the loop meets a branch value near %v", x)
                }
                continue
            }
            Y, t, h = Z, t+h, 2*h
        }
    }
    return match(Y, roots)
}
```

::: check chk:brc-coverings
1. Per quali punti $z \mapsto z^2 + 1/z^2$ del @chk:brc-degree è un rivestimento? Quali sono i tipi di ciclo delle sue monodromie locali?
2. Un rivestimento ramificato di grado $3$ di $\mathbb{P}^1$ ha monodromie locali $(1 \, 2)$, $(2 \, 3)$ e $\sigma_3$. Trova $\sigma_3$ e le molteplicità sopra il terzo punto di diramazione.
3. Perché il gruppo di monodromia di un rivestimento ramificato di grado $n$ con $m = 2$ punti di diramazione è ciclico?
:::
