---
title: Contare i punti sugli interi modulo m
source: content/G13-schemes/03-schemes-and-gluing/09-schm-computing.md
source_hash: "accffa31"
translator: agent
reviewed_by: ""
---

## Tutti i punti dello spazio proiettivo

Per il @thm:schm-local-points e il teorema cinese dei resti, i punti di $\mathbb{P}^n$ su $\mathbb{Z}/m$ sono i vettori unimodulari a meno di unità. Un vettore di resti è unimodulare esattamente quando il massimo comun divisore delle sue componenti e $m$ è $1$. Così un programma può elencare i punti senza una fattorizzazione di $m$.

::: algorithm alg:schm-points (I punti dello spazio proiettivo su Z/m)
*Input:* $n \ge 0$ e $m \ge 1$. *Output:* un vettore per ogni punto di $\mathbb{P}^n_{\mathbb{Z}}(\mathbb{Z}/m)$.

1. Esamina tutti i vettori $v \in (\mathbb{Z}/m)^{n+1}$ in ordine lessicografico.
2. Se $v$ è marcato oppure $\gcd(v_0, \dots, v_n, m) \ne 1$, passa al vettore successivo.
3. Altrimenti, scrivi $v$ nell'output e marca $uv$ per tutte le unità $u$ di $\mathbb{Z}/m$.
:::

Ogni classe di vettori viene scritta una sola volta, al suo primo vettore. Un'unità $u$ con $uv = v$ è $1$, poiché $v$ è unimodulare. Quindi le marcature richiedono un passo per ogni vettore unimodulare, e il tempo di esecuzione è di $O(m^{n+1})$ visite, a parte i massimi comuni divisori. Nel programma il numero `code` è il vettore $v$ letto in base $m$, e `unitsOf` elenca le unità.

```go file=examples/G13/gluing/gluing.go region=points
units := unitsOf(m)
seen := make([]bool, total)
var points [][]int
for code := range total {
    if seen[code] {
        continue
    }
    v, g := digits(code, n+1, m)
    if g != 1 {
        continue
    }
    points = append(points, v)
    for _, u := range units {
        seen[multiple(u, v, m)] = true
    }
}
return points
```

Il programma e l'@eq:schm-count concordano per $n = 1, 2$ e tutti i $m \le 100$:

| $m$ | $4$ | $6$ | $9$ | $12$ | $60$ | $100$ |
| --- | --- | --- | --- | --- | --- | --- |
| punti di $\mathbb{P}^1$ | $6$ | $12$ | $12$ | $24$ | $144$ | $180$ |
| punti di $\mathbb{P}^2$ | $28$ | $91$ | $117$ | $364$ | $11284$ | $21700$ |

## Dove due sezioni si incontrano

Un numero razionale è una sezione di $\mathbb{P}^1_{\mathbb{Z}}$, e due sezioni $(a : b)$ e $(c : d)$ si incontrano sopra i primi che dividono $\delta = ad - bc$ (@eq:schm-meet). L'esponente di $p$ in $\delta$ dice quanto sono vicine: è il più grande $r$ per cui le due sezioni coincidono su $\mathbb{Z}/p^r$. Lo vediamo per il @lem:schm-vector-map, poiché due vettori unimodulari sull'anello locale $\mathbb{Z}/p^r$ sono proporzionali esattamente quando il loro determinante è $0$.

::: algorithm alg:schm-sections (Gli incontri di due sezioni)
*Input:* vettori unimodulari $(a, b)$ e $(c, d)$ in $\mathbb{Z}^2$ con $\delta = ad - bc \ne 0$. *Output:* i primi sopra i quali le sezioni si incontrano, con l'ordine $r$ e il punto comune.

1. Calcola $\delta$ e fattorizza $|\delta|$ con la divisione per tentativi.
2. Per ogni potenza prima $p^r$ in $\delta$, scrivi $p$, $r$ e il punto $(a : b)$ su $\mathbb{F}_p$.
:::

```go file=examples/G13/gluing/gluing.go region=sections
det := a*d - b*c
det = max(det, -det)
var meetings []Meeting
for p := 2; det > 1; p++ {
    order := 0
    for det%p == 0 {
        det /= p
        order++
    }
    if order > 0 {
        meetings = append(meetings, Meeting{p, order, normal(a, b, p)})
    }
}
return meetings
```

::: example ex:schm-meetings (Alcuni incontri)
1. $3/5$ e $2$ si incontrano modulo $7$, nel punto $2$.
2. $1/2$ e $5/3$ hanno $\delta = 2 \cdot 5 - 1 \cdot 3 = 7$. Si incontrano modulo $7$, nel punto $4$.
3. $0$ e $24/7$ si incontrano modulo $2$ con ordine $3$, e modulo $3$ con ordine $1$.
4. $5$ e $\infty$ hanno $\delta = 1$, e non si incontrano mai.
:::

Questi cammini giacciono sulla superficie $\mathbb{P}^1_{\mathbb{Z}}$. Un numero finito di sezioni diverse ha solo un numero finito di primi di incontro. Nell'@exr:schm-sections-meet dimostri che nessuna sezione di $\mathbb{P}^1_{\mathbb{Z}}$ evita tutti e tre i punti $0$, $1$ e $\infty$.

::: check chk:schm-computing
1. Esegui a mano l'@alg:schm-points per $n = 1$ e $m = 3$. Quali vettori vengono scritti?
2. Quale condizione sostituisce $\gcd(v_0, \dots, v_n, m) = 1$ se $m$ è un numero primo?
3. Dove si incontrano le sezioni $1/3$ e $3$, e con quali ordini?
4. Due sezioni coincidono su $\mathbb{Z}/8$ e su $\mathbb{Z}/9$. Che cosa puoi dire di $\delta$?
:::
