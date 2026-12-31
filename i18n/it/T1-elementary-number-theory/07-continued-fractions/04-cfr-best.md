---
title: Le migliori approssimazioni
source: content/T1-elementary-number-theory/07-continued-fractions/04-cfr-best.md
source_hash: "5504cbf3"
translator: agent
reviewed_by: ""
---

Quanto bene le frazioni con denominatori piccoli possono approssimare un numero irrazionale $x$? Ogni $x$ dista meno di $1/(2q)$ da qualche frazione $p/q$, per ogni $q$. Le convergenti fanno molto meglio, poiché $|x - p_n/q_n| < 1/q_n^2$. Questa sezione mostra che sono le migliori frazioni di tutte.

## Le convergenti sono le migliori

La misura della qualità è $|qx - p|$, l'errore moltiplicato per il denominatore.

::: definition def:cfr-best-approximation (Migliore approssimazione)
Sia $x$ reale. Una frazione $p/q$ con $q \geq 1$ è una **migliore approssimazione** di $x$ se $|q' x - p'| > |qx - p|$ per ogni frazione $p'/q' \neq p/q$ con $1 \leq q' \leq q$.
:::

::: theorem thm:cfr-best-approximation (Le convergenti sono le migliori approssimazioni)
Sia $x$ irrazionale con convergenti $p_n/q_n$ e sia $n \geq 0$. Se $1 \leq q < q_{n+1}$ e $p/q \neq p_n/q_n$, allora $|qx - p| > |q_n x - p_n|$. Quindi ogni convergente $p_n/q_n$ con $n \geq 1$ è una migliore approssimazione di $x$, e inoltre $|x - p/q| > |x - p_n/q_n|$ per ogni altra frazione con $q \leq q_n$.
:::

::: proof
La matrice con colonne $(p_n, q_n)$ e $(p_{n+1}, q_{n+1})$ ha determinante $\pm 1$, quindi esistono interi $u$ e $v$ tali che $p = u p_n + v p_{n+1}$ e $q = u q_n + v q_{n+1}$. Se $v = 0$, allora $p/q = p_n/q_n$, il che è escluso. Se $u = 0$, allora $q = v q_{n+1} \geq q_{n+1}$, il che è escluso. Altrimenti $u$ e $v$ hanno segni opposti, poiché $0 < q < q_{n+1}$. Per il @thm:cfr-error, $q_n x - p_n$ e $q_{n+1} x - p_{n+1}$ hanno anch'essi segni opposti. Quindi i due termini di
$$
qx - p = u (q_n x - p_n) + v (q_{n+1} x - p_{n+1})
$$
hanno lo stesso segno, e $|qx - p| \geq |q_n x - p_n| + |q_{n+1} x - p_{n+1}| > |q_n x - p_n|$. Per le affermazioni finali, sia $n \geq 1$, così che $q_n < q_{n+1}$, e dividi per $q \leq q_n$.
:::

Vale anche il viceversa: ogni migliore approssimazione di $x$ è una convergente (@exr:cfr-best-converse). La @fig:cfr-lattice-sail dà il significato geometrico. Il numero $|qx - p|/\sqrt{1 + x^2}$ è la distanza del punto a coordinate intere $(q, p)$ dalla retta $p = xq$. Quindi le migliori approssimazioni sono i punti a coordinate intere che si avvicinano alla retta più di tutti i punti che li precedono.

::: figure fig:cfr-lattice-sail {fig=t1-cfr-lattice-sail width=0.6}
I punti a coordinate intere $(q, p)$ e la retta $p = \sqrt 2\, q$. L'inviluppo convesso dei punti sotto la retta (blu) ha vertici in $(1, 1)$, $(5, 7)$, $(29, 41), \dots$, le convergenti pari; l'inviluppo dei punti sopra (verde) ha vertici in $(2, 3)$, $(12, 17), \dots$, le dispari.
:::

## Dirichlet e Legendre

Il principio dei cassetti dà buone frazioni per ogni numero irrazionale, senza frazioni continue.

::: proposition prop:cfr-dirichlet (Teorema di approssimazione di Dirichlet)
Sia $x$ irrazionale e sia $N \geq 1$. Esistono interi $p$ e $q$ con $1 \leq q \leq N$ e $|qx - p| < 1/N$. Quindi esistono infinite frazioni $p/q$ con $|x - p/q| < 1/q^2$.
:::

::: proof
I $N + 1$ numeri $kx - \lfloor kx \rfloor$ per $k = 0, \dots, N$ appartengono a $[0, 1)$. Dividi $[0, 1)$ negli $N$ intervalli $[j/N, (j + 1)/N)$. Per il principio dei cassetti (@cor:card-pigeonhole), due di questi numeri, per $k < l$, cadono nello stesso intervallo. Allora $q = l - k$ e $p = \lfloor lx \rfloor - \lfloor kx \rfloor$ danno $|qx - p| < 1/N$, e $|x - p/q| < 1/(qN) \leq 1/q^2$. Poiché $x$ è irrazionale, $|qx - p| > 0$. Scegliendo $N > 1/|qx - p|$ si ottiene una nuova frazione, e così via.
:::

Le convergenti danno la stessa stima per il @thm:cfr-error. Un viceversa parziale permette di stabilire se una data frazione è una convergente.

::: theorem thm:cfr-legendre-criterion (Criterio di Legendre)
Sia $x$ irrazionale. Se $q \geq 1$ e $|x - p/q| < 1/(2q^2)$, allora $p/q$ è una convergente di $x$.
:::

::: proof
Puoi supporre che $p/q$ sia ridotta ai minimi termini, dato che con un $q$ più piccolo la disuguaglianza vale ancora. Supponi che $p/q$ non sia una convergente. Poiché $q_0 = 1 \leq q$ e $q_n \to \infty$, esiste un $n \geq 0$ tale che $q_n \leq q < q_{n+1}$. Per il @thm:cfr-best-approximation, $|q_n x - p_n| < |qx - p| < 1/(2q)$, quindi $|x - p_n/q_n| < 1/(2 q q_n)$. Poiché $p/q \neq p_n/q_n$, l'intero $p q_n - p_n q$ non è 0, quindi
$$
\frac{1}{q q_n} \leq \left| \frac{p}{q} - \frac{p_n}{q_n} \right| \leq \left| x - \frac{p}{q} \right| + \left| x - \frac{p_n}{q_n} \right| < \frac{1}{2q^2} + \frac{1}{2 q q_n} .
$$
Questo dà $1/(2 q q_n) < 1/(2q^2)$, quindi $q < q_n$, una contraddizione.
:::

Di due convergenti consecutive, almeno una soddisfa $|x - p/q| < 1/(2q^2)$ (@exr:cfr-two-consecutive). Quindi il criterio riconosce infinite convergenti. Hurwitz trovò la costante ottimale.

::: proposition prop:cfr-hurwitz (Teorema di Hurwitz)
Ogni $x$ irrazionale ha infinite frazioni $p/q$ con $|x - p/q| < 1/(\sqrt 5\, q^2)$. Per $x = \varphi$, la costante $\sqrt 5$ non può essere sostituita con una più grande.
:::

Questo è il **teorema di Hurwitz**, dimostrato da Hurwitz nel 1891 con le frazioni di Farey [@hurwitz1891]. Una dimostrazione mostra che una su tre convergenti consecutive soddisfa la stima (@exr:cfr-hurwitz-proof). Per $\varphi$ le convergenti sono $F_{n+2}/F_{n+1}$, e $F_{n+1}^2 |\varphi - F_{n+2}/F_{n+1}| \to 1/\sqrt 5$, quindi nessuna costante più grande funziona.

## Il numero $\pi$ e il calendario

Lo sviluppo $\pi = [3; 7, 15, 1, 292, 1, 1, 1, 2, \dots]$ ha per convergenti $3$, $\frac{22}{7}$, $\frac{333}{106}$, $\frac{355}{113}$, $\frac{103993}{33102}$, $\dots$. Il grande quoziente parziale 292 rende $355/113$ estremamente buona: $|\pi - 355/113| < 2.7 \cdot 10^{-7}$, mentre $1/113^2 \approx 7.8 \cdot 10^{-5}$. Zu Chongzhi, nella Cina del V secolo, diede $22/7$ come valore approssimato di $\pi$ e $355/113$ come valore accurato, e dimostrò che $3.1415926 < \pi < 3.1415927$ [@oconnor2003zc]. La @fig:cfr-best-pi mostra come si confrontano le frazioni vicine a $\pi$.

::: figure fig:cfr-best-pi {fig=t1-cfr-best-pi width=0.95}
Per ogni $q \leq 120$, la distanza di $\pi$ dalla frazione $p/q$ più vicina, su scala logaritmica. I punti verde sono i record, più vicini di tutte le frazioni con denominatori più piccoli. I quattro punti arancioni sono le convergenti $3$, $\frac{22}{7}$, $\frac{333}{106}$ e $\frac{355}{113}$.
:::

I record nella @fig:cfr-best-pi misurano $|x - p/q|$, non $|qx - p|$, e alcuni di essi non sono convergenti. Sono frazioni intermedie $(p_{n-1} + t p_n)/(q_{n-1} + t q_n)$ con $1 \leq t < a_{n+1}$, come $311/99$. La frazione più vicina con $q \leq N$ è sempre l'ultima convergente con $q_n \leq N$ oppure una di queste frazioni intermedie, e l'algoritmo prova tutte e due.

::: algorithm alg:cfr-best (La frazione più vicina con denominatore limitato)
1. dati $x$ e un limite $N \geq 1$
2. calcola le convergenti $p_n/q_n$ di $x$ finché $q_{n+1} > N$
3. sia $t = \lfloor (N - q_{n-1})/q_n \rfloor$
4. restituisci la più vicina a $x$ tra $p_n/q_n$ e $(p_{n-1} + t p_n)/(q_{n-1} + t q_n)$
:::

```go file=examples/T1/contfrac/contfrac.go region=best
// Best returns the fraction p/q nearest to x among those with 1 <= q <= n.
// It walks the convergents until the next denominator exceeds n, then
// compares the last convergent with the best intermediate fraction
// (p_{k-1} + t p_k)/(q_{k-1} + t q_k).
func Best(x *big.Rat, n int64) *big.Rat {
    a := ExpandRat(x)
    N := big.NewInt(n)
    p0, q0 := big.NewInt(1), big.NewInt(0)
    p1, q1 := new(big.Int).Set(a[0]), big.NewInt(1)
    for _, an := range a[1:] {
        q2 := new(big.Int).Add(new(big.Int).Mul(an, q1), q0)
        if q2.Cmp(N) > 0 {
            break
        }
        p2 := new(big.Int).Add(new(big.Int).Mul(an, p1), p0)
        p0, q0, p1, q1 = p1, q1, p2, q2
    }
    best := new(big.Rat).SetFrac(p1, q1)
    t := new(big.Int).Quo(new(big.Int).Sub(N, q0), q1)
    if t.Sign() > 0 {
        pt := new(big.Int).Add(p0, new(big.Int).Mul(t, p1))
        qt := new(big.Int).Add(q0, new(big.Int).Mul(t, q1))
        cand := new(big.Rat).SetFrac(pt, qt)
        if dist(x, cand).Cmp(dist(x, best)) < 0 {
            best = cand
        }
    }
    return best
}
```

I test verificano `Best` con una ricerca su tutti i denominatori fino a 300, per $\pi$, $\sqrt 2$, $e$ e due razionali. Per $\pi$ la risposta è $311/99$ per $N = 100$, e $355/113$ per $113 \leq N \leq 16603$. La prima frazione migliore di questa è $52163/16604$.

Un calendario pone lo stesso problema. Un anno dura circa $365.2422$ giorni, quindi richiede circa $0.2422$ giorni bisestili per anno. Lo sviluppo $0.2422 = [0; 4, 7, 1, 3, 4, 1, 1, 1, 2]$ ha per convergenti $\frac14, \frac{7}{29}, \frac{8}{33}, \frac{31}{128}, \dots$. Il calendario giuliano aggiunge un giorno bisestile ogni 4 anni. Il calendario gregoriano ne sopprime 3 su 400 anni, cioè $97/400$, che non è una convergente. La @fig:cfr-calendar confronta le regole.

::: figure fig:cfr-calendar {fig=t1-cfr-calendar width=0.95}
Cinque regole per gli anni bisestili con $p$ anni bisestili ogni $q$ anni, e il numero di anni $1/|p/q - 0.2422|$ prima che ognuna sia fuori di un giorno. Le convergenti $\frac14$, $\frac{7}{29}$, $\frac{8}{33}$ e $\frac{31}{128}$ sono blu; la regola gregoriana $\frac{97}{400}$ è arancione.
:::

::: check chk:cfr-best
1. È $\frac{7}{5}$ una migliore approssimazione di $\sqrt 2$? È $\frac{4}{3}$?
2. Verifica il criterio di Legendre per $p/q = 22/7$ e $x = \pi$.
3. Esegui l'@alg:cfr-best per $x = \sqrt 2$ e $N = 10$.
:::
