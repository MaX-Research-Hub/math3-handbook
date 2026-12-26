---
title: Iperpiani e interpolazione
source: content/A2-advanced-linear-algebra/03-duality/07-dual-interpolation.md
source_hash: "b97c2487"
translator: agent
reviewed_by: ""
---

Questa sezione usa la dualità per due compiti concreti. Il primo è descrivere l'insieme delle soluzioni di un sistema lineare come intersezione di nuclei di funzionali. Il secondo è trovare il polinomio che passa per valori assegnati e integrarlo. Entrambi si riducono a un unico fatto: una base di $V^{*}$ ha una base duale in $V$.

## Iperpiani

N2 definisce un [[hyperplane>|iperpiano]] per l'origine di $\mathbb{R}^n$ come l'insieme delle soluzioni di un'equazione $a \cdot x = 0$ con $a \neq 0$. Nel linguaggio di questo capitolo, è il nucleo di un funzionale non nullo. Questa descrizione funziona in ogni spazio vettoriale.

::: proposition prop:dual-hyperplane (Gli iperpiani sono nuclei di funzionali)
Sia $H$ un sottospazio di $V$. Allora $H$ è il nucleo di un funzionale non nullo esattamente quando $H$ ha codimensione 1. Due funzionali non nulli hanno lo stesso nucleo esattamente quando ciascuno è un multiplo non nullo dell'altro.
:::

::: proof
Se $\varphi \neq 0$, allora $V / \ker \varphi \cong F$, come mostrato nella @sec:dual-functionals, quindi $\ker \varphi$ ha codimensione 1. Viceversa, se $V/H$ ha dimensione 1, scegliamo un isomorfismo $\lambda \colon V/H \to F$. Con l'applicazione quoziente $q \colon V \to V/H$, il funzionale $\varphi = \lambda \circ q$ è non nullo e ha nucleo $H$.

Siano $\varphi$ e $\psi$ non nulli con lo stesso nucleo $H$, e scegliamo $v$ con $\varphi(v) \neq 0$. Allora $v \notin H$, e $V = H + Fv$ poiché $H$ ha codimensione 1. Il funzionale $\psi - \frac{\psi(v)}{\varphi(v)} \varphi$ è nullo su $H$ e su $v$, quindi è nullo. Qui $\psi(v) \neq 0$, perché $v \notin \ker \psi$.
:::

::: lean prop:dual-hyperplane
:::

Ora prendi $m$ funzionali $\varphi_1, \dots, \varphi_m$ su uno spazio $V$ di dimensione $n$. L'insieme delle soluzioni del sistema omogeneo
$$ \varphi_1(v) = 0, \quad \dots, \quad \varphi_m(v) = 0 $$
è l'intersezione dei nuclei, l'insieme degli zeri comuni $Z(U)$ del sottospazio $U$ generato dai $\varphi_i$. Per la dimostrazione della @prop:dual-annihilator-match, la sua dimensione è $n - \dim U$. A parole: ogni equazione indipendente dalle precedenti riduce la dimensione di 1. Le equazioni che sono combinazioni delle precedenti non riducono nulla. Questo è di nuovo il teorema del rango, visto dal lato delle equazioni.

::: example ex:dual-two-planes (Due piani si incontrano in una retta)
In $\mathbb{R}^3$ prendi $\varphi_1 = x - z$ e $\varphi_2 = y - z$. Sono indipendenti, quindi il sistema $\varphi_1 = \varphi_2 = 0$ ha un insieme di soluzioni di dimensione $3 - 2 = 1$. È la retta generata da $(1, 1, 1)$, che sta in entrambi i nuclei. Aggiungere l'equazione $x - y = 0$ non cambia nulla, poiché $x - y = \varphi_1 - \varphi_2$. La @fig:dual-hyperplanes-meet disegna i due piani e la loro retta.
:::

::: figure fig:dual-hyperplanes-meet {fig=a2-dual-hyperplanes-meet width=0.55}
I nuclei di $\varphi_1 = x - z$ e $\varphi_2 = y - z$ sono due piani per l'origine di $\mathbb{R}^3$. Si incontrano nella retta generata da $(1, 1, 1)$, l'insieme delle soluzioni delle due equazioni.
:::

La retta è $Z(U)$ per il piano $U$ di funzionali generato da $\varphi_1$ e $\varphi_2$. Poiché $x - z = (x - y) + (y - z)$, questo $U$ è l'annullatore $L^0$ dell'@ex:dual-annihilator-line, e infatti $Z(L^0) = L$.

## L'interpolazione di Lagrange come base duale

Sia $\mathcal{P}_n$ lo spazio dei polinomi su $F$ di grado al massimo $n$. Ha dimensione $n + 1$. Fissa $n + 1$ nodi distinti $t_0, \dots, t_n$ in $F$. Le valutazioni $\operatorname{ev}_{t_0}, \dots, \operatorname{ev}_{t_n}$ sono $n + 1$ funzionali su $\mathcal{P}_n$. Se formano una base di $\mathcal{P}_n^{*}$, allora per il @thm:dual-double-dual sono la base duale di un'unica base di $\mathcal{P}_n$: i polinomi $l_0, \dots, l_n$ con $l_i(t_j) = \delta_{ij}$. Questi polinomi sono facili da scrivere:
$$ l_i(x) = \prod_{k \neq i} \frac{x - t_k}{t_i - t_k} . $$ {#eq:dual-lagrange}
Il prodotto ha $n$ fattori di grado 1, quindi $l_i$ appartiene a $\mathcal{P}_n$. In $x = t_i$ ogni fattore è 1. In un altro nodo $t_j$ il fattore con $k = j$ è 0.

::: definition def:dual-lagrange-basis (Base di Lagrange)
I polinomi $l_0, \dots, l_n$ dell'@eq:dual-lagrange formano la **base di Lagrange** di $\mathcal{P}_n$ per i nodi $t_0, \dots, t_n$.
:::

::: lean def:dual-lagrange-basis
:::

::: proposition prop:dual-lagrange (Interpolazione di Lagrange)
Siano $t_0, \dots, t_n$ elementi distinti di $F$. I polinomi $l_0, \dots, l_n$ formano una base di $\mathcal{P}_n$, e le valutazioni $\operatorname{ev}_{t_0}, \dots, \operatorname{ev}_{t_n}$ formano la sua base duale. Quindi per ogni $p$ in $\mathcal{P}_n$ e ogni funzionale $\Lambda$ su $\mathcal{P}_n$
$$ p = \sum_{i=0}^{n} p(t_i) \, l_i , \qquad \Lambda = \sum_{i=0}^{n} \Lambda(l_i) \, \operatorname{ev}_{t_i} . $$ {#eq:dual-lagrange-expansions}
:::

::: proof
I $l_i$ sono indipendenti: se $\sum_i c_i l_i = 0$, valuta in $t_j$ per ottenere $c_j = 0$. Sono $n + 1$ vettori indipendenti in uno spazio di dimensione $n + 1$, quindi formano una base. Le uguaglianze $\operatorname{ev}_{t_j}(l_i) = l_i(t_j) = \delta_{ij}$ dicono che le valutazioni sono la base duale. Le due formule sono l'@eq:dual-expansions per questa coppia di basi.
:::

::: lean prop:dual-lagrange
:::

La prima formula dell'@eq:dual-lagrange-expansions è il teorema di interpolazione (@thm:rft-interpolation), ora su un campo qualsiasi. Dati i valori $y_0, \dots, y_n$, il polinomio $\sum_i y_i l_i$ è l'unico in $\mathcal{P}_n$ con questi valori nei nodi. La dimostrazione qui non richiede un argomento di unicità con le radici: l'unicità è l'indipendenza delle valutazioni. La @fig:dual-lagrange-basis mostra la base di Lagrange per i nodi 0, 1, 2, 3.

::: figure fig:dual-lagrange-basis {fig=a2-dual-lagrange-basis width=0.85}
La base di Lagrange di $\mathcal{P}_3$ per i nodi 0, 1, 2, 3. Il polinomio cubico $l_i$ assume il valore 1 nel nodo $i$ e 0 negli altri tre nodi. Per esempio $l_0 = 1 - \frac{11}{6} x + x^2 - \frac{1}{6} x^3$.
:::

Il programma calcola i coefficienti di ogni $l_i$ sviluppando il prodotto dell'@eq:dual-lagrange, su qualsiasi campo del Capitolo 1. Ogni $l_i$ costa circa $n^2$ operazioni nel campo.

::: algorithm alg:dual-lagrange (Base di Lagrange e pesi di quadratura)
1. per $i = 0, \dots, n$
2. | poni $p = 1$ e $d = 1$
3. | per ogni $k \neq i$
4. | | sostituisci $p$ con $p \cdot (x - t_k)$ e $d$ con $d \cdot (t_i - t_k)$
5. | poni $l_i = p / d$
6. | poni il peso $w_i = \Lambda(l_i)$ per il funzionale $\Lambda$ da scrivere nelle valutazioni
7. restituisci $l_0, \dots, l_n$ e $w_0, \dots, w_n$
:::

```go file=examples/A2/dual/dual.go region=lagrange
for i := 0; i < n; i++ {
    p := []E{f.One()} // the product of (x - t_k) over k != i
    den := f.One()    // the product of (t_i - t_k) over k != i
    for k := 0; k < n; k++ {
        if k == i {
            continue
        }
        q := make([]E, len(p)+1)
        for j := range q {
            q[j] = f.Zero()
        }
        for j, c := range p { // q = p * (x - t_k)
            q[j+1] = f.Add(q[j+1], c)
            q[j] = f.Add(q[j], f.Neg(f.Mul(t[k], c)))
        }
        p = q
        den = f.Mul(den, f.Add(t[i], f.Neg(t[k])))
    }
    inv := f.Inv(den) // nonzero, since the nodes are distinct
    for j := range p {
        p[j] = f.Mul(inv, p[j])
    }
    l[i] = p
}
```

## Regole di quadratura

La seconda formula dell'@eq:dual-lagrange-expansions dice che ogni funzionale su $\mathcal{P}_n$ è una combinazione delle valutazioni nei nodi. Prendi per $\Lambda$ l'integrale su $[a, b]$, sui polinomi reali. Allora
$$ \int_a^b p(x) \, dx = \sum_{i=0}^{n} w_i \, p(t_i) , \qquad w_i = \int_a^b l_i(x) \, dx , $$ {#eq:dual-quadrature}
per ogni $p$ di grado al massimo $n$. Una formula di questa forma è una regola di quadratura. I pesi $w_i$ sono le coordinate dell'integrale nella base duale delle valutazioni, quindi esistono e sono unici.

::: example ex:dual-simpson (Regola di Simpson)
Prendi $[a, b] = [0, 1]$ e i nodi $0, \frac12, 1$. Allora $l_0 = 2(x - \frac12)(x - 1)$, $l_1 = -4x(x - 1)$ e $l_2 = 2x(x - \frac12)$. I loro integrali sono
$$ w_0 = 2 \Big( \frac13 - \frac34 + \frac12 \Big) = \frac16 , \qquad w_1 = -4 \Big( \frac13 - \frac12 \Big) = \frac23 , \qquad w_2 = \frac16 , $$
l'ultimo per simmetria. Quindi
$$ \int_0^1 p(x) \, dx = \frac{p(0) + 4p(\frac12) + p(1)}{6} $$
per ogni $p$ di grado al massimo 2. Questa è la [[simpson-rule>|regola di Simpson]] di N1. La @fig:dual-simpson mostra che è esatta anche su un polinomio cubico.
:::

La regola è esatta anche sui polinomi cubici, per un motivo che la dualità rende evidente. Il polinomio cubico $c(x) = x(x - \frac12)(x - 1)$ è 0 in tutti e tre i nodi, quindi la regola dà 0 per esso. Anche il suo integrale è 0: $\frac14 - \frac12 + \frac14 = 0$. I polinomi di grado al massimo 2 insieme a $c$ generano $\mathcal{P}_3$, ed entrambi i membri della regola sono lineari. Quindi la regola è esatta su $\mathcal{P}_3$. Su $x^4$ fallisce: la regola dà $\frac{0 + 4/16 + 1}{6} = \frac{5}{24}$, mentre l'integrale è $\frac15$.

::: figure fig:dual-simpson {fig=a2-dual-simpson width=0.8}
Un polinomio cubico $g = \frac12 + 3x - 6x^2 + \frac72 x^3$ e la parabola $p$ che coincide con $g$ in $0$, $\frac12$ e $1$. La differenza $g - p$ è un multiplo di $x(x - \frac12)(x - 1)$, il cui integrale su $[0, 1]$ è 0. Quindi l'area colorata sotto $g$ è uguale all'area sotto $p$, e la regola di Simpson le dà entrambe.
:::

La figura lo mostra per un polinomio cubico. I test del pacchetto Go verificano i pesi $\frac16, \frac23, \frac16$, l'esattezza su $1, x, x^2, x^3$, e il valore $\frac{5}{24}$ per $x^4$, tutto in aritmetica esatta con i razionali.

::: pitfall pit:dual-equal-nodes (Più nodi non aiutano sempre)
L'@eq:dual-quadrature è esatta su $\mathcal{P}_n$ per qualsiasi scelta di $n + 1$ nodi distinti. Si è tentati di prendere molti nodi equidistanti. Per $n$ grande alcuni pesi diventano negativi e grandi, e gli errori di arrotondamento nei valori $p(t_i)$ vengono multipli per numeri grandi. Le regole pratiche usano pochi nodi su molti intervalli corti, oppure nodi collocati con cura, come nelle regole di Gauss di un esercizio di livello 3.
:::

::: check chk:dual-interpolation
1. Trova la base di Lagrange di $\mathcal{P}_1$ per i nodi 0 e 1, e scrivi $p(x) = 3 + 5x$ in essa.
2. Scrivi il funzionale $p \mapsto p(2)$ su $\mathcal{P}_1$ come combinazione di $\operatorname{ev}_0$ e $\operatorname{ev}_1$.
3. Trova i pesi della regola $\int_0^1 p = w_0 p(0) + w_1 p(1)$ che è esatta su $\mathcal{P}_1$. Quale regola di N1 è?
:::
