---
title: Teorema di Turán
source: content/D3-graph-theory/08-turan/02-tur-turan.md
source_hash: "3d0d17a5"
translator: agent
reviewed_by: ""
---

Il grafo estremale di Mantel ha due parti. Per evitare $K_{r+1}$, prendiamo $r$ parti.

## Il grafo di Turán

::: definition def:tur-complete-multipartite (Grafo multipartito completo)
Un grafo è un **grafo multipartito completo** se il suo insieme dei vertici ha una partizione in insiemi indipendenti, le parti, tali che due vertici qualsiasi in parti diverse sono adiacenti. Con $r$ parti è un [grafo completo $r$-partito]{.idx}, e con le dimensioni delle parti $n_1, \dots, n_r$ lo scriviamo $K_{n_1, \dots, n_r}$.
:::

::: lean def:tur-complete-multipartite
:::

::: definition def:tur-turan-graph (Grafo di Turán)
Siano $n \ge 0$ e $r \ge 1$. Il **grafo di Turán** $T_r(n)$ è il grafo completo $r$-partito con $n$ vertici le cui parti hanno dimensioni che differiscono al più di 1. Il suo numero di archi è $t_r(n)$.
:::

::: lean def:tur-turan-graph
:::

Scrivi $n = qr + s$ con $0 \le s < r$. Allora $T_r(n)$ ha $s$ parti di dimensione $q + 1$ e $r - s$ parti di dimensione $q$. Se $n < r$, alcune parti sono vuote e $T_r(n) = K_n$. La @fig:tur-turan-graph mostra tre grafi di Turán con dieci vertici. Il grafo $T_2(n)$ è il grafo di Mantel $K_{\lfloor n/2 \rfloor, \lceil n/2 \rceil}$.

::: figure fig:tur-turan-graph {fig=d3-tur-turan-graph width=1.0}
I grafi di Turán con dieci vertici con due, tre e quattro parti. Più parti ci sono, più archi si ottengono: $t_2(10) = 25$, $t_3(10) = 33$ e $t_4(10) = 37$.
:::

::: proposition prop:tur-edge-count (Il grafo di Turán)
1. $T_r(n)$ non contiene $K_{r+1}$.
2. $t_r(n) = \binom{n}{2} - s \binom{q+1}{2} - (r - s) \binom{q}{2}$, e $t_r(n) \le \left(1 - \frac{1}{r}\right) \frac{n^2}{2}$, con uguaglianza quando $r$ divide $n$.
3. Tra i grafi completi $r$-partiti con $n$ vertici, ammettendo parti vuote, $T_r(n)$ ha il maggior numero di archi, e tutti gli altri ne hanno meno.
:::

::: proof
1. Una clique ha al più un vertice in ciascuna parte, poiché una parte è un insieme indipendente. Quindi ha al più $r$ vertici.

2. Gli archi sono le coppie di vertici che non appartengono alla stessa parte, il che dà la formula. Con parti di dimensioni $n_1, \dots, n_r$, il numero di archi è $\frac{1}{2}\big(n^2 - \sum_i n_i^2\big)$. Per la disuguaglianza di Cauchy-Schwarz, $\sum_i n_i^2 \ge n^2/r$, con uguaglianza quando tutti gli $n_i = n/r$.

3. Supponi che due parti abbiano dimensioni $a \ge b + 2$. Sposta un vertice dalla parte di dimensione $a$ alla parte di dimensione $b$. Il vertice perde $b$ vicini e ne guadagna $a - 1$, quindi il numero di archi cresce di $a - 1 - b \ge 1$. Quindi un grafo $r$-partito completo con il massimo numero di archi ha parti le cui dimensioni differiscono al più di 1. Queste dimensioni sono determinate da $n$ e $r$, quindi il grafo è $T_r(n)$.
:::

::: lean prop:tur-edge-count
:::

## Teorema di Turán

::: theorem thm:tur-turan (Teorema di Turán)
Sia $r \ge 1$. Un grafo con $n$ vertici privo di $K_{r+1}$ ha al più $t_r(n)$ archi. Quindi $\operatorname{ex}(n, K_{r+1}) = t_r(n) \le \left(1 - \frac{1}{r}\right) \frac{n^2}{2}$.
:::

::: lean thm:tur-turan
:::

Per $r = 2$ questo è il teorema di Mantel, poiché $t_2(n) = \lfloor n^2/4 \rfloor$.

::: proof
Procediamo per induzione su $n$. Se $n \le r$, allora $t_r(n) = \binom{n}{2}$ e non c'è nulla da dimostrare. Sia $n > r$ e sia $G$ un grafo che non contiene un $K_{r+1}$ e che ha il maggior numero di archi tra questi grafi con $n$ vertici. Allora $G$ contiene un $K_r$. Infatti $G$ non è completo. Se aggiungiamo un arco mancante, otteniamo un $K_{r+1}$, che deve contenere il nuovo arco. Gli altri $r - 1$ vertici di questo $K_{r+1}$, insieme a un estremo dell'arco nuovo, formano un $K_r$ in $G$.

Sia $A$ l'insieme dei vertici di un $K_r$ in $G$. Un vertice esterno ad $A$ ha al più $r - 1$ vicini in $A$, altrimenti formerebbe un $K_{r+1}$ con $A$. Il grafo $G - A$ ha $n - r$ vertici e nessun $K_{r+1}$. Quindi
$$ e(G) \le \binom{r}{2} + (n - r)(r - 1) + t_r(n - r) . $$
Ora togli un vertice da ogni parte di $T_r(n)$. I vertici tolti formano un $K_r$, ogni altro vertice è adiacente a $r - 1$ di essi, e ciò che resta è $T_r(n - r)$. Quindi il secondo membro è uguale a $t_r(n)$.
:::

La dimostrazione mostra che un grafo estremale contiene un $K_r$ i cui vertici sono collegati al resto come in $T_r(n)$. Con più attenzione essa mostra che $T_r(n)$ è l'unico grafo estremale (@exr:tur-turan-unique). Una seconda dimostrazione dà subito l'unicità.

## Simmetrizzazione di Zykov

::: definition def:tur-symmetrization (Simmetrizzazione di Zykov)
Siano $u$ e $v$ due vertici di un grafo $G$ non adiacenti. La **simmetrizzazione di Zykov** di $u$ in $v$ toglie tutti gli archi in $u$ e unisce $u$ a ogni vicino di $v$. Allora $u$ e $v$ hanno gli stessi vicini.
:::

::: lean def:tur-symmetrization
:::

La @fig:tur-symmetrization mostra un passo. Due fatti lo rendono utile. Primo, il numero di archi cambia di $\deg v - \deg u$, poiché $u$ non è un vicino di $v$. Secondo, non crea nuove clique. Una clique del nuovo grafo che contiene $u$ non contiene $v$, poiché $u$ e $v$ non sono adiacenti. Mettendo $v$ al posto di $u$ si ottiene una clique di $G$ della stessa dimensione.

::: figure fig:tur-symmetrization {fig=d3-tur-symmetrization width=0.75}
Un passo della simmetrizzazione di Zykov. (a) I vertici $u$ e $v$ non sono adiacenti, e $\deg u = 1 < 3 = \deg v$. (b) Il vertice $u$ perde l'arco verso $d$ e diventa una copia di $v$. Il grafo non contiene ancora triangoli, ma ha due archi in più.
:::

::: theorem thm:tur-turan-unique (Il grafo estremale è unico)
Sia $r \ge 1$. Ogni grafo con $n$ vertici senza $K_{r+1}$ con $t_r(n)$ archi è isomorfo a $T_r(n)$.
:::

::: proof
Supponi che $G$ non contenga $K_{r+1}$ e che abbia il maggior numero di archi tra questi grafi con $n$ vertici. Per il @thm:tur-turan, ogni grafo dell'enunciato è uno di questi grafi. Mostriamo che «essere uguali o non adiacenti» è una relazione di equivalenza sui suoi vertici. È riflessiva e simmetrica. Supponi che non sia transitiva. Allora esistono vertici $x$, $y$, $z$ tali che $y$ non è adiacente né a $x$ né a $z$, ma $x$ è adiacente a $z$.

Se $\deg y < \deg x$, la simmetrizzazione di $y$ in $x$ produce un grafo senza $K_{r+1}$ con più archi, il che è impossibile. Allo stesso modo $\deg y \ge \deg z$. Ora simmetrizza $x$ in $y$, e poi $z$ in $y$. Il primo passo elimina l'arco $xz$, quindi il secondo passo elimina $\deg z - 1$ archi. Il numero di archi cambia di
$$ (\deg y - \deg x) + (\deg y - \deg z + 1) \ge 1 , $$
di nuovo una contraddizione.

Quindi le classi della relazione sono insiemi indipendenti, e due vertici qualsiasi in classi diverse sono adiacenti: $G$ è completo multipartito. Non contiene $K_{r+1}$, quindi ha al più $r$ parti. Per la @prop:tur-edge-count si tratta di $T_r(n)$. Questo dimostra di nuovo il teorema di Turán, e mostra che ogni grafo senza $K_{r+1}$ e con $t_r(n)$ archi è $T_r(n)$.
:::

::: lean thm:tur-turan-unique
:::

La dimostrazione è un algoritmo: se eseguiamo i passi su un grafo qualsiasi senza $K_{r+1}$, ogni passo aggiunge almeno un arco, quindi il ciclo si ferma dopo al più $\binom{n}{2}$ passi.

::: algorithm alg:tur-symmetrization (Simmetrizzazione di Zykov)
Input: un grafo $G$ con $n$ vertici senza $K_{r+1}$.

1. finché esistono $x, y, z$ con $xz \in E$ e $xy, yz \notin E$: se $\deg y < \deg x$, simmetrizza $y$ in $x$; altrimenti, se $\deg y < \deg z$, simmetrizza $y$ in $z$; altrimenti simmetrizza $x$ in $y$ e poi $z$ in $y$
2. ora $G$ è un grafo multipartito completo con al più $r$ parti; finché ha meno di $r$ parti e una parte con due vertici, sposta un vertice in una nuova parte
3. finché due parti hanno dimensioni $a \ge b + 2$, sposta un vertice dalla parte più grande alla più piccola
4. restituisci $G$, che è $T_r(n)$
:::

In `examples/D3/extremal` la funzione `Symmetrize` esegue questo algoritmo. Il suo ciclo principale è il passo 1:

```go file=examples/D3/extremal/extremal.go region=symmetrize
for {
    x, y, z := triple(adj) // y is adjacent to neither x nor z, and x is adjacent to z
    if y < 0 {
        break
    }
    switch {
    case deg[y] < deg[x]:
        clone(y, x)
    case deg[y] < deg[z]:
        clone(y, z)
    default:
        clone(x, y)
        clone(z, y)
    }
    steps = append(steps, m)
}
```

Il test parte da grafi casuali privi di $K_{r+1}$ per $n \le 11$ e $r \le 4$. Verifica che ogni passo aggiunga un arco e che il risultato sia $T_r(n)$, quindi controlla il teorema di Turán su ciascun grafo.

::: check chk:tur-turan
1. Calcola $t_3(7)$ e $t_4(7)$ dalla formula.
2. Dimostra che $t_r(n) - t_r(n-1) = n - \lceil n/r \rceil$.
3. Perché non si può usare la simmetrizzazione di $u$ in $v$ quando $u$ e $v$ sono adiacenti?
:::
