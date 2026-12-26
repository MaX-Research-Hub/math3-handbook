---
title: Raddoppio del periodo
source: content/N10-dynamical-systems/07-logistic-family/02-logi-period-doubling.md
source_hash: "705072f5"
translator: agent
reviewed_by: ""
---

A $\mu = 3$ il punto fisso $p_\mu$ perde la sua stabilità e la ragnatela della @fig:logi-cobwebs si assesta su un ciclo di periodo $2$. Questa sezione segue il ciclo dalla sua nascita fino a quando perde a sua volta la stabilità, e poi tutta la successione di questi eventi, che termina a $\mu_\infty = 3.5699$.

## La nascita del 2-ciclo

L'@ex:orb-logistic-two-cycle ha trovato il $2$-ciclo di $f_\mu$ e il suo moltiplicatore. Raccogliamo che cosa ne segue.

::: proposition prop:logi-two-cycle (Il 2-ciclo)
Per $\mu > 3$ l'applicazione logistica $f_\mu$ ha uno e un solo ciclo di periodo minimo $2$,
$$ q_{1,2} = \frac{(\mu + 1) \mp \sqrt{(\mu + 1)(\mu - 3)}}{2\mu} , $$
con $0 < q_1 < p_\mu < q_2 < 1$. Il suo moltiplicatore è $4 + 2\mu - \mu^2 = 5 - (\mu - 1)^2$. Il ciclo è attrattivo per $3 < \mu < 1 + \sqrt6$ e repulsivo per $\mu > 1 + \sqrt6$, e $q_1, q_2 \to p_3 = \frac23$ per $\mu \to 3$.
:::

::: proof
I punti fissi di $f_\mu^2$ sono le radici di un polinomio di grado $4$ e, per l'@ex:orb-logistic-two-cycle, sono $0$, $p_\mu$, $q_1$ e $q_2$. Per $\mu > 3$ i numeri $q_1 < q_2$ sono reali e distinti, e sono diversi da $0$ e $p_\mu$, poiché un punto fisso di $f_\mu$ non viene scambiato con un altro punto. Quindi $\{ q_1, q_2 \}$ è l'unico $2$-ciclo. I due punti sono positivi, poiché lo sono la loro somma e il loro prodotto. La disuguaglianza $q_2 < 1$ significa $\sqrt{(\mu + 1)(\mu - 3)} < \mu - 1$, che vale poiché $(\mu + 1)(\mu - 3) = (\mu - 1)^2 - 4$.

Per l'@eq:logi-above-diagonal, $f_\mu(x) > x$ su $(0, p_\mu)$ e $f_\mu(x) < x$ su $(p_\mu, 1)$. Se $q_1$ e $q_2$ fossero tutti e due minori di $p_\mu$, varrebbe $q_2 = f_\mu(q_1) > q_1$ e $q_1 = f_\mu(q_2) > q_2$, e questo è impossibile. Lo stesso ragionamento esclude il caso in cui tutti e due superino $p_\mu$. Il moltiplicatore è stato calcolato nell'@ex:orb-logistic-two-cycle. Appartiene a $(-1, 1)$ se e solo se $4 < (\mu - 1)^2 < 6$, cioè per $3 < \mu < 1 + \sqrt6$, ed è minore di $-1$ per $\mu > 1 + \sqrt6$. L'ultima affermazione segue dalla formula, poiché la radice si annulla a $\mu = 3$.
:::

La @fig:logi-two-cycle mostra la nascita. La pendenza di $f_\mu^2$ in $p_\mu$ è $(2 - \mu)^2$, per l'@eq:orb-cycle-derivative. È minore di $1$ per $1 < \mu < 3$ e maggiore di $1$ per $\mu > 3$. Quando supera $1$, il grafico di $f_\mu^2$ ruota attorno a $p_\mu$, e appaiono due nuovi incroci con la diagonale dalle due parti di $p_\mu$. Sono i punti del $2$-ciclo. Il punto fisso cede la sua stabilità al ciclo: dopo $\mu = 3$ il punto fisso è repulsivo e il ciclo è attrattivo. Il Capitolo 5 studia questa biforcazione, la biforcazione flip, in una famiglia qualsiasi di applicazioni; avviene quando un moltiplicatore attraversa $-1$.

::: figure fig:logi-two-cycle {fig=n10-logi-two-cycle panels=2 width=1.0}
La nascita del $2$-ciclo. (a) Il grafico di $f_\mu^2$ vicino a $p_\mu$ per $\mu = 2.8$, $3$ e $3.2$, con la diagonale (tratteggiata). La sua pendenza in $p_\mu$ è $(2 - \mu)^2$, che è minore di $1$, uguale a $1$ e maggiore di $1$. A $\mu = 3.2$ il grafico incontra la diagonale in $q_1 < p_\mu < q_2$. (b) Il punto fisso $p_\mu$ e il $2$-ciclo $q_1, q_2$ in funzione di $\mu$, con linea continua dove sono attrattivi e tratteggiata dove sono repulsivi. Le tacche indicano $3$ e $1 + \sqrt6$.
:::

## La cascata

A $\mu_2 = 1 + \sqrt6$ il moltiplicatore del $2$-ciclo attraversa $-1$, e la storia si ripete per $f_\mu^2$. Ogni punto $q_j$ del ciclo è un punto fisso di $f_\mu^2$ il cui moltiplicatore attraversa $-1$. Vicino a $q_j$ il grafico di $f_\mu^2$ ruota come faceva il grafico di $f_\mu$ vicino a $p_\mu$, e appare un $2$-ciclo di $f_\mu^2$ attorno a $q_j$. Insieme formano un ciclo di $f_\mu$ di periodo minimo $4$, che è attrattivo mentre il $2$-ciclo è repulsivo. Numericamente, il $4$-ciclo perde la sua stabilità a $\mu_3 = 3.544090$, dove appare un ciclo attrattivo di periodo $8$, e così via.

Questa è la **cascata di raddoppio del periodo** della famiglia logistica: una successione $\mu_1 < \mu_2 < \mu_3 < \cdots$ di parametri tali che per $\mu_n < \mu < \mu_{n+1}$ l'applicazione $f_\mu$ ha un ciclo attrattivo di periodo $2^n$. Questo ciclo nasce a $\mu_n$ dal ciclo di periodo $2^{n-1}$, quando il moltiplicatore di quel ciclo attraversa $-1$. I primi valori sono

| $n$ | $1$ | $2$ | $3$ | $4$ | $5$ | $6$ |
| --- | --- | --- | --- | --- | --- | --- |
| $\mu_n$ | $3$ | $3.449490$ | $3.544090$ | $3.564407$ | $3.568759$ | $3.569692$ |

e convergono a
$$ \mu_\infty = 3.5699456\ldots . $$ {#eq:logi-mu-infinity}
Gli intervalli $\mu_{n+1} - \mu_n$ si riducono dei fattori $4.75$, $4.66$, $4.67$, $4.67$. La @sec:logi-feigenbaum spiega questi fattori. A $\mu_\infty$ l'applicazione ha cicli di ogni periodo $2^n$, tutti repulsivi, e nessun altro ciclo. Oltre $\mu_\infty$ l'attrattore della @fig:logi-opening riempie strisce dell'intervallo, e l'orbita di $\frac12$ non mostra nessun periodo. Le strisce sono interrotte da finestre, in cui un ciclo di un altro periodo è attrattivo. La finestra più ampia, di periodo tre, è l'argomento della @sec:logi-li-yorke.

## Calcolo del diagramma di biforcazione

Un diagramma di biforcazione, come per le equazioni differenziali, rappresenta l'attrattore in funzione del parametro. Per un'applicazione lo calcoliamo seguendo un'orbita, scartando l'inizio e registrando il resto. Quale orbita seguire? La @sec:logi-schwarzian dimostra che se $f_\mu$ ha un ciclo attrattivo, allora l'orbita del punto critico $\frac12$ tende a quel ciclo, e che esiste al più un ciclo di questo tipo. Quindi l'orbita di $\frac12$ basta.

::: algorithm alg:logi-diagram (L'attrattore dell'applicazione logistica)
1. In ingresso: un parametro $\mu$, una lunghezza $T$ del transiente, un periodo massimo $P$, un numero $N$ di campioni e una tolleranza $\varepsilon$.
2. Poni $x \leftarrow \frac12$. Ripeti $T$ volte: $x \leftarrow f_\mu(x)$.
3. Poni $y \leftarrow x$. Per $p = 1, \ldots, P$: poni $y \leftarrow f_\mu(y)$; se $|y - x| < \varepsilon$, fermati. In uscita: i $p$ punti $y, f_\mu(y), \ldots, f_\mu^{p-1}(y)$ in ordine crescente e il periodo $p$.
4. In uscita, se non ti sei fermato prima: gli $N$ punti successivi dell'orbita e il periodo $0$.
:::

Il passo 3 trova un ciclo quando l'orbita gli si avvicina a meno di $\varepsilon$, e quindi dà il periodo minimo $p$ tale che $|f_\mu^p(x) - x| < \varepsilon$. La funzione `Attractor` del pacchetto Go `logistic` segue l'algoritmo.

```go file=examples/N10/logistic/logistic.go region=diagram
x := 0.5
for k := 0; k < transient; k++ {
    x = F(mu, x)
}
y := x
for p := 1; p <= maxPeriod; p++ {
    y = F(mu, y)
    if math.Abs(y-x) < tol {
        pts := make([]float64, p)
        for i := range pts {
            pts[i] = y
            y = F(mu, y)
        }
        sort.Float64s(pts)
        return pts, p
    }
}
pts := make([]float64, samples)
for i := range pts {
    x = F(mu, x)
    pts[i] = x
}
return pts, 0
```

I test usano $T = 5000$, $P = 64$ e $\varepsilon = 10^{-9}$. Trovano i periodi $1$, $2$, $4$ e $8$ a $\mu = 2.5$, $3.2$, $3.5$ e $3.55$, i periodi $3$ e $5$ a $\mu = 3.83$ e $3.74$, e nessun periodo a $\mu = 3.9$. La @fig:logi-opening segue le stesse orbite per $260$ valori di $\mu$, con un transiente di $1000$. Usa $5000$ campioni al posto della ricerca del periodo e colora le celle di una griglia in base al numero di campioni che vi cadono dentro.

::: pitfall pit:logi-near-flip
Vicino a una biforcazione flip il ciclo attrattivo ha un moltiplicatore vicino a $-1$ appena prima, e il nuovo ciclo ha un moltiplicatore vicino a $1$ appena dopo. Quindi le orbite si avvicinano lentamente al ciclo, e un transiente di lunghezza fissa può non bastare. A $\mu = 3.45$, leggermente sopra $\mu_2$, il $4$-ciclo ha moltiplicatore $0.99$. Dopo $T = 1000$ passi da $\frac12$ il punto $x$ soddisfa $|f_\mu^4(x) - x| = 3 \cdot 10^{-6}$, ben lontano da $\varepsilon = 10^{-9}$. L'algoritmo quindi non trova nessun periodo, benché esista un ciclo attrattivo. Vicino a $\mu_n$ il diagramma mostra un ramo più spesso del ciclo.
:::

::: check chk:logi-period-doubling
1. Calcola il $2$-ciclo di $f_\mu$ per $\mu = 1 + \sqrt5$, e il suo moltiplicatore.
2. Qual è il moltiplicatore del $2$-ciclo a $\mu = 1 + \sqrt6$, e che cosa accade al ciclo in quel punto?
3. A $\mu = 3.5$ l'orbita di $\frac12$ tende a un $4$-ciclo. $f_{3.5}$ ha un $2$-ciclo, ed è attrattivo?
:::
