---
title: Contare e determinare gli zeri
source: content/N5-complex-analysis/07-argument-principle/06-argp-counting.md
source_hash: "789bb7de"
translator: agent
reviewed_by: ""
---

Il principio dell'argomento trasforma il conteggio degli zeri in un integrale, oppure in una variazione dell'argomento lungo una curva. Entrambi si possono calcolare a partire dai valori di $f$ sulla curva. Con $z^p$ nella funzione integranda, lo stesso integrale fornisce le somme delle potenze degli zeri, e da queste gli zeri stessi.

## Somme di potenze degli zeri

::: theorem thm:argp-power-sums (Somme sugli zeri) {lean="none: rests on thm:argp-argument-principle"}
Siano $f$ e $g$ olomorfe su un insieme aperto $U$, e sia $\gamma$ una curva chiusa che gira una volta attorno a una regione limitata $D$ con $\bar D \subseteq U$. Supponi che $f$ non abbia zeri su $\gamma^*$, e siano $z_1, \dots, z_N$ i suoi zeri in $D$, contati con i loro ordini. Allora
$$ \frac{1}{2\pi i} \oint_\gamma g(z) \, \frac{f'(z)}{f(z)} \, dz = \sum_{j = 1}^{N} g(z_j) . $$ {#eq:argp-sums}
In particolare, le somme di potenze $s_p = z_1^p + \dots + z_N^p$ sono date da $s_p = \frac{1}{2\pi i} \oint_\gamma z^p f'(z)/f(z) \, dz$, e $s_0 = N$.
:::

::: proof
In un intorno di uno zero $a$ di ordine $m$, si ha $f'/f = m/(z - a) + h(z)$ con $h$ olomorfa, come nella dimostrazione della @prop:argp-log-derivative-residues. Quindi $g f'/f = m g(a)/(z - a) + (\text{olomorfa})$, e $\operatorname{Res}(g f'/f, a) = m \, g(a)$. La funzione $g f'/f$ è olomorfa negli altri punti di $D$, e il teorema dei residui (@thm:res-residue-theorem) dà l'@eq:argp-sums.
:::

Le somme di potenze determinano gli zeri. Sia $P(z) = \prod_j (z - z_j) = z^N - e_1 z^{N - 1} + e_2 z^{N - 2} - \dots + (-1)^N e_N$, dove $e_k$ è la somma dei prodotti di $k$ zeri distinti. Per l'@eq:argp-power-series, $P'(z) = P(z) \sum_{p \ge 0} s_p z^{-p - 1}$ per $|z|$ sufficientemente grande. Confronta i coefficienti di $z^{N - k - 1}$ in entrambi i membri. Si ottengono le identità di Newton
$$ k \, e_k = \sum_{i = 1}^{k} (-1)^{i - 1} e_{k - i} \, s_i , \qquad e_0 = 1 , \quad k = 1, \dots, N . $$ {#eq:argp-newton}
Danno $e_1 = s_1$, poi $e_2 = (s_1^2 - s_2)/2$, e così via. Così il polinomio $P$ con gli stessi zeri di $f$ in $D$ si può calcolare da $s_1, \dots, s_N$.

## Il metodo delle somme di potenze

Su una circonferenza $C(c, r)$ gli integrali dell'@eq:argp-sums sono integrali periodici, e il metodo dei trapezi del Capitolo 4 li calcola con pochi punti. Con $z_k = c + r \omega^k$ e $\omega = e^{2\pi i/N_q}$, si ha $dz = i (z - c) \, dt$, e
$$ s_p \approx \frac{1}{N_q} \sum_{k = 0}^{N_q - 1} z_k^p \, \frac{f'(z_k)}{f(z_k)} \, (z_k - c) . $$ {#eq:argp-trapezoid}

::: algorithm alg:argp-power-sums (Zeri in un disco mediante somme di potenze)
1. dati $f$, $f'$, una circonferenza $C(c, r)$ su cui $f$ non ha zeri, e un numero $N_q$ di punti
2. per $k = 0, \dots, N_q - 1$, poni $z_k = c + r e^{2\pi i k/N_q}$ e $q_k = f'(z_k) (z_k - c)/(N_q f(z_k))$
3. per $p = 0, 1, \dots, p_{\max}$, poni $s_p = \sum_k z_k^p q_k$
4. arrotonda $s_0$ all'intero più vicino $N$, il numero di zeri nel disco
5. calcola $e_1, \dots, e_N$ tramite l'@eq:argp-newton
6. restituisci gli zeri di $z^N - e_1 z^{N - 1} + \dots + (-1)^N e_N$
:::

La funzione Go calcola tutte le somme in un solo passaggio sui punti. Il pacchetto trasforma inoltre le somme nei coefficienti di $P$ tramite l'@eq:argp-newton.

```go file=examples/N5/zeros/zeros.go region=sums
s := make([]complex128, pmax+1)
for k := 0; k < n; k++ {
    w := cmplx.Rect(r, 2*math.Pi*float64(k)/float64(n))
    z := c + w
    fz := f(z)
    if fz == 0 {
        return nil, ErrZeroOnPath
    }
    q := df(z) / fz * w / complex(float64(n), 0)
    zp := complex(1, 0)
    for p := 0; p <= pmax; p++ {
        s[p] += zp * q
        zp *= z
    }
}
```

::: example ex:argp-power-sums (Due zeri di $e^z - 5z^2$)
Sia $f(z) = e^{z} - 5z^2$. Sulla circonferenza unitaria $|5z^2| = 5 > e \ge |e^{z}|$, quindi $f$ ha due zeri nel disco unitario per il @thm:argp-rouche. Sono reali: $-0.371418$ e $0.605267$. Il terzo zero reale, $4.7079$, sta all'esterno. @alg:argp-power-sums su $C(0, 1)$ dà questi errori.

| $N_q$ | errore di $s_0$ | errore dello zero $0.605267$ |
|---|---|---|
| $8$ | $1.9 \cdot 10^{-2}$ | $7.5 \cdot 10^{-3}$ |
| $16$ | $3.2 \cdot 10^{-4}$ | $1.4 \cdot 10^{-4}$ |
| $32$ | $1.1 \cdot 10^{-7}$ | $4.4 \cdot 10^{-8}$ |
| $64$ | $1.1 \cdot 10^{-14}$ | $4.7 \cdot 10^{-15}$ |

L'errore decresce come $0.605^{N_q}$. Con $N_q = 64$ il polinomio è $z^2 - 0.233849 z - 0.224807$, corretto in tutte le cifre mostrate.
:::

Il tasso deriva dall'errore di aliasing della @prop:cif-trapezoid-error, come mostra l'@exr:argp-delves-lyness. Uno zero $a$ interno alla circonferenza aggiunge errori di ordine $(|a|/r)^{N_q}$, e uno esterno di ordine $(r/|a|)^{N_q}$. Dunque la circonferenza dovrebbe tenersi a distanza da tutti gli zeri.

Le identità di Newton perdono accuratezza quando $N$ è grande, poiché il passaggio dai coefficienti agli zeri è mal condizionato. Delves e Lyness proposero il metodo per pochi zeri alla volta. Se $s_0$ è grande, dividi il disco in dischi più piccoli e tratta ciascuno separatamente.

## Contare con la variazione dell'argomento

Il conteggio $s_0$ richiede $f'$. La variazione dell'argomento lungo la curva non la richiede. Per l'@eq:argp-winding, il numero di zeri di una funzione olomorfa $f$ dentro un poligono chiuso è $\frac{1}{2\pi}$ volte la variazione di un argomento continuo di $f$ lungo di esso. Come nell'@alg:cint-index, la variazione lungo un passo breve da $z$ a $z'$ è l'argomento principale $\operatorname{Arg}(f(z')/f(z))$, purché la variazione vera sia in valore assoluto minore di $\pi$.

::: algorithm alg:argp-count (Zeri in un poligono mediante la variazione dell'argomento)
1. dati $f$, i vertici $v_0, \dots, v_{m-1}$ di un poligono chiuso, e un numero $n$ di passi per lato
2. poni $s = 0$
3. per ogni lato, e per ciascuno dei suoi $n$ passi $[z, z']$
4. | se $f(z) = 0$ oppure $f(z') = 0$, fermati con un errore
5. | se $|\operatorname{Arg}(f(z')/f(z))| > \pi/4$, dimezza il passo e tratta le due metà
6. | altrimenti aggiungi $\operatorname{Arg}(f(z')/f(z))$ a $s$
7. restituisci l'intero più vicino a $s/2\pi$
:::

```go file=examples/N5/zeros/zeros.go region=count
total := 0.0
for i, a := range vertices {
    b := vertices[(i+1)%len(vertices)]
    z0, f0 := a, f(a)
    for k := 1; k <= n; k++ {
        z1 := a + (b-a)*complex(float64(k)/float64(n), 0)
        f1 := f(z1)
        d, err := step(f, z0, z1, f0, f1, 0)
        if err != nil {
            return 0, err
        }
        total += d
        z0, f0 = z1, f1
    }
}
return int(math.Round(total / (2 * math.Pi))), nil
```

La regola del dimezzamento è euristica. I valori ai due estremi di un passo non possono rivelare quante volte $f$ ha ruotato nel frattempo. Una maggiorazione rende la regola sicura. Se $|f(\zeta) - f(z)| < |f(z)|$ per ogni $\zeta$ sul passo, allora $f(\zeta)/f(z)$ resta in $D(1, 1)$, e l'argomento principale coincide con la variazione vera. Con $|f'| \le M$ in un intorno del poligono, ciò vale per passi più corti di $\min |f|/M$ lungo il poligono.

Per $p(z) = z^5 + 3z + 1$ e i quadrati $|\operatorname{Re} z|, |\operatorname{Im} z| < h$, la funzione Go restituisce $1$, $3$ e $5$ zeri per $h = 0.5$, $1$ e $1.5$, calcolando al massimo $74$ valori di $p$. Ciò è coerente con gli zeri della @fig:argp-annulus.

::: check chk:argp-counting
1. Calcola $\frac{1}{2\pi i} \oint_{C(0, 2)} z^2 \, \frac{f'(z)}{f(z)} \, dz$ per $f(z) = z^3 - z$.
2. Tre zeri hanno somme di potenze $s_1 = 0$, $s_2 = 2$ e $s_3 = 0$. Trova il polinomio con questi zeri.
3. Perché vale $\frac{1}{2\pi i} \oint_{C(0, 3)} \frac{z f'(z)}{f(z)} \, dz = 0$ per $f(z) = \sin z$?
:::
