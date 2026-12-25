---
title: Mettere in ordine le pagine web
source: content/A1-linear-algebra/09-markov-graphs-odes/02-pagerank.md
source_hash: "1ac19e04"
translator: agent
reviewed_by: ""
---

Un motore di ricerca trova migliaia di pagine per una ricerca e deve decidere quali mostrare per prime. Nel 1998 Sergey Brin e Lawrence Page proposero di classificare le pagine in base ai link che le uniscono [@brin1998]. Un link dalla pagina $j$ alla pagina $i$ è un voto di $j$ per $i$. Ma un voto da una pagina importante dovrebbe contare più di un voto da una pagina sconosciuta. Quindi il rango di una pagina dipende dai ranghi delle pagine che hanno un link verso di essa, e i ranghi sono definiti da un sistema di equazioni. Questa sezione mostra che la soluzione del sistema è lo stato stazionario di una catena di Markov e che il metodo delle potenze lo trova.

## La matrice dei link

Numeriamo le pagine $1, \dots, n$ e supponiamo che la pagina $j$ abbia $d_j$ link verso altre pagine. La pagina $j$ divide il suo rango in parti uguali tra le pagine verso cui ha un link. I ranghi $r_1, \dots, r_n$ devono allora soddisfare
$$ r_i = \sum_{j \text{ ha un link a } i} \frac{r_j}{d_j} \qquad \text{per ogni } i . $$
In forma matriciale questo è $\mathbf{r} = M\mathbf{r}$, dove la [matrice dei link]{.idx} $M$ ha l'elemento $m_{ij} = 1/d_j$ se la pagina $j$ ha un link alla pagina $i$, e 0 altrimenti. La colonna $j$ di $M$ ha $d_j$ elementi uguali a $1/d_j$, quindi la sua somma è 1. Se ogni pagina ha almeno un link, $M$ è una matrice stocastica e un vettore di ranghi con somma 1 è uno stato stazionario di $M$.

La catena di $M$ si può immaginare così. Un [navigatore casuale]{.idx} parte da una pagina e, a ogni passo, segue uno dei link della pagina in modo casuale. L'elemento $i$ di $M^k\mathbf{x}_0$ è la probabilità che il navigatore si trovi sulla pagina $i$ dopo $k$ clic. Lo stato stazionario dà la frazione di tempo che un navigatore che clicca a lungo trascorre su ciascuna pagina.

::: example ex:mk-four-pages (Un web di quattro pagine)
La pagina 1 ha un link alle pagine 2 e 3, la pagina 2 alla pagina 3, la pagina 3 alla pagina 1 e la pagina 4 alle pagine 1 e 3. Allora
$$ M = \begin{bmatrix} 0 & 0 & 1 & \tfrac12 \\ \tfrac12 & 0 & 0 & 0 \\ \tfrac12 & 1 & 0 & \tfrac12 \\ 0 & 0 & 0 & 0 \end{bmatrix} . $$
Le equazioni $M\mathbf{r} = \mathbf{r}$ danno $r_4 = 0$, $r_2 = r_1/2$, $r_1 = r_3 + r_4/2$ e $r_3 = r_1/2 + r_2 + r_4/2$. Quindi $r_4 = 0$, $r_3 = r_1$ e $\mathbf{r} = (0.4, 0.2, 0.4, 0)$. Le pagine 1 e 3 sono prime a pari merito, e la pagina 4, verso cui non c'è nessun link, non ottiene nulla.
:::

La matrice dei link di un web reale presenta tre difetti. Primo, una pagina senza link produce una colonna nulla e $M$ non è stocastica. Secondo, un gruppo di pagine con link solo tra loro intrappola il navigatore, e le altre pagine ottengono rango 0, come la pagina 4. Se il web ha due gruppi di questo tipo, lo stato stazionario non è unico, come per l'identità nell'@ex:mk-non-convergent. Terzo, il navigatore può girare in un ciclo, e allora $M^k\mathbf{x}_0$ potrebbe non convergere. Brin e Page risolsero tutti e tre i difetti con una sola modifica.

## Smorzamento

A ogni passo il navigatore segue un link casuale con probabilità $\alpha$ e salta a una pagina scelta a caso tra tutte le $n$ pagine con probabilità $1 - \alpha$. Brin e Page scelsero $\alpha = 0.85$. Su una pagina senza link il navigatore salta sempre, quindi prima sostituiamo ogni colonna nulla di $M$ con la colonna $\mathbf{1}/n$. Allora $M$ è stocastica e la catena del navigatore ha matrice
$$ G = \alpha M + \frac{1 - \alpha}{n} J , $$ {#eq:mk-google}
dove $J = \mathbf{1}\mathbf{1}^{\mathsf T}$ è la matrice $n \times n$ di tutti 1. Il numero $\alpha$ è il [fattore di smorzamento]{.idx}. Il **PageRank** del web è lo stato stazionario di $G$.

Ogni colonna di $G$ è $\alpha$ volte un vettore di probabilità più $(1 - \alpha)$ volte il vettore di probabilità $\mathbf{1}/n$, quindi $G$ è stocastica e ogni elemento di $G$ è almeno $(1 - \alpha)/n > 0$. Per il @thm:perron-positive, $G$ ha esattamente uno stato stazionario $\mathbf{r}$, i cui elementi sono tutti positivi, e la catena di $G$ converge a $\mathbf{r}$ da qualsiasi stato iniziale. Lo smorzamento risolve i tre difetti in una volta e controlla anche la velocità.

::: proposition prop:mk-pagerank-rate (Il secondo autovalore di $G$)
Sia $M$ una matrice stocastica, $0 \le \alpha < 1$, e $G$ come nell'@eq:mk-google. Ogni autovalore $\lambda \ne 1$ di $G$ soddisfa $|\lambda| \le \alpha$.
:::

::: proof
Sia $G\mathbf{v} = \lambda\mathbf{v}$ con $\mathbf{v} \ne \mathbf{0}$ e $\lambda \ne 1$. Poiché $\mathbf{1}^{\mathsf T}G = \mathbf{1}^{\mathsf T}$, si ottiene $\lambda\,\mathbf{1}^{\mathsf T}\mathbf{v} = \mathbf{1}^{\mathsf T}G\mathbf{v} = \mathbf{1}^{\mathsf T}\mathbf{v}$, e quindi $\mathbf{1}^{\mathsf T}\mathbf{v} = 0$. Allora $J\mathbf{v} = \mathbf{1}(\mathbf{1}^{\mathsf T}\mathbf{v}) = \mathbf{0}$ e $\lambda\mathbf{v} = G\mathbf{v} = \alpha M\mathbf{v}$. Se $\lambda = 0$ non c'è nulla da dimostrare. Altrimenti $\alpha \ne 0$ e $\mathbf{v}$ è un autovettore di $M$ relativo all'autovalore $\lambda/\alpha$. Per il @thm:stochastic-eigenvalue, $|\lambda/\alpha| \le 1$.
:::

::: lean prop:mk-pagerank-rate
:::

Per l'@eq:mk-expansion con il metodo delle potenze su $G$ l'errore si moltiplica al massimo per $\alpha$ a ogni passo, qualunque sia il web. Con $\alpha = 0.85$, cinquanta passi moltiplicano l'errore per $0.85^{50} \approx 3 \cdot 10^{-4}$ e 142 passi per $10^{-10}$. Questo vale per un web di otto pagine e per un web di miliardi.

::: example ex:mk-four-damped (Le quattro pagine con smorzamento)
Per il web dell'@ex:mk-four-pages e $\alpha = 0.85$, ogni elemento di $G$ è $0.85\,m_{ij} + 0.0375$. Il metodo delle potenze da $\mathbf{1}/4$ dà
$$ \mathbf{r} = (0.3797,\ 0.1989,\ 0.3839,\ 0.0375) . $$
La pagina 4 ora ha rango $0.0375 = 0.15/4$: nessuna pagina ha un link verso di essa, quindi il navigatore la raggiunge solo con un salto. La pagina 3 ora ha un rango leggermente superiore alla pagina 1, perché raccoglie i link di tre pagine.
:::

## L'algoritmo

::: algorithm alg:pagerank (PageRank)
1. costruisci $G$ dai link: ogni elemento è $(1 - \alpha)/n$; aggiungi $\alpha/d_j$ nella colonna $j$ per ogni link della pagina $j$, oppure $\alpha/n$ in ogni posizione della colonna $j$ se la pagina $j$ non ha link
2. parti da $\mathbf{x} = \mathbf{1}/n$
3. itera la catena $\mathbf{x} \gets G\mathbf{x}$ con l'@alg:markov-iterate finché due passi consecutivi coincidono
:::

```go file=examples/A1/markov/pagerank.go region=matrix
g := make(Matrix, n)
for i := range g {
    g[i] = make([]float64, n)
}
for j := range n {
    for i := range n {
        g[i][j] = (1 - alpha) / float64(n) // the jump to a random page
    }
    if len(links[j]) == 0 { // a page with no links: jump anywhere
        for i := range n {
            g[i][j] += alpha / float64(n)
        }
        continue
    }
    for _, i := range links[j] {
        g[i][j] += alpha / float64(len(links[j]))
    }
}
return g
```

```go file=examples/A1/markov/pagerank.go region=power
n := len(g)
x := make([]float64, n)
for i := range x {
    x[i] = 1 / float64(n) // start with the uniform vector
}
return Iterate(g, x, tol, max) // the entries stay positive and add up to 1
```

La @fig:pagerank-web mostra un web di otto pagine e i suoi ranghi. La @fig:pagerank-convergence misura la velocità del metodo per tre fattori di smorzamento. Per questo web il secondo autovalore di $G$ ha modulo esattamente $\alpha$, perché le pagine da 5 a 8 hanno link solo tra loro e il navigatore che è lì passa alternativamente dalla pagina 5 a una delle altre. Quindi la stima della @prop:mk-pagerank-rate non si può migliorare.

::: figure fig:pagerank-web {fig=a1-pagerank-web width=0.75}
Un web di otto pagine. Ogni freccia è un link e l'area di ogni disco è proporzionale al PageRank della sua pagina per $\alpha = 0.85$. Le pagine da 5 a 8 hanno link solo tra loro; la pagina 5 raccoglie i link delle pagine 4, 6, 7 e 8 e ha il rango massimo, 0.31.
:::

::: figure fig:pagerank-convergence {fig=a1-pagerank-convergence width=0.7}
L'errore $\sum_i |x_i - r_i|$ del metodo delle potenze sulla matrice $G$ del web della @fig:pagerank-web, su scala logaritmica in base 10, per i fattori di smorzamento 0.85, 0.95 e 0.99. Ogni linea decresce con pendenza $\log_{10} \alpha$: dopo 100 passi l'errore è inferiore a $10^{-7}$ per $\alpha = 0.85$, ma ancora circa $0.1$ per $\alpha = 0.99$.
:::

Un web reale ha miliardi di pagine e $G$ non ha elementi nulli, quindi nessun computer la può memorizzare. Ma il prodotto $G\mathbf{x}$ non richiede $G$. Per un vettore di probabilità $\mathbf{x}$ si ha $J\mathbf{x} = \mathbf{1}$, quindi
$$ G\mathbf{x} = \alpha M\mathbf{x} + \frac{1 - \alpha}{n}\mathbf{1} . $$
La matrice $M$ ha un elemento per ogni link e il prodotto $M\mathbf{x}$ costa una moltiplicazione per ogni link. Le pagine senza link aggiungono la stessa quantità a ogni elemento e un programma la aggiunge in una volta sola.

::: pitfall pit:mk-damping (Un $\alpha$ più grande non è meglio)
Con $\alpha$ vicino a 1 la matrice $G$ è più vicina ai link del web, ma il metodo è più lento e i ranghi cambiano molto quando $\alpha$ varia. Per il web della @fig:pagerank-web il rango della pagina 1 è $0.12$ per $\alpha = 0.85$ e $0.03$ per $\alpha = 0.99$. Il gruppo delle pagine da 5 a 8 prende quasi tutto il rango, come la catena senza smorzamento dell'@ex:mk-four-pages lo toglieva alla pagina 4.
:::

::: check chk:mk-pagerank
1. Scrivi la matrice dei link $M$ di un web di tre pagine in cui ogni pagina ha un link verso le altre due. Qual è il suo PageRank, per ogni $\alpha$?
2. Nell'@eq:mk-google, che cos'è $G$ per $\alpha = 0$ e qual è il suo stato stazionario?
3. Perché il @thm:perron-positive non basta per dimostrare che il metodo converge per $\alpha = 1$?
:::
