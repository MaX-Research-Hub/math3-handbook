---
title: L'integrale di una funzione semplice
source: content/N6-measure/05-lebesgue-integral/01-lint-simple.md
source_hash: "d4940eba"
translator: agent
reviewed_by: ""
---

La funzione semplice $\varphi$ della @fig:lint-opening assume il valore $2$ su un insieme di misura circa $0.56$. Su quell'insieme l'area sotto $\varphi$ è un'unione di rettangoli di altezza $2$ e larghezza totale $0.56$, quindi vale $2 \cdot 0.56$. Gli altri livelli aggiungono i loro rettangoli. Quindi l'area sotto una funzione semplice è una somma di prodotti «valore per misura», e questa somma non richiede alcun limite.

## La definizione

Su uno spazio di misura $(X, \mathcal{A}, \mu)$ la misura di un insieme può essere $\infty$. Usiamo quindi l'aritmetica di $[0, \infty]$: $a + \infty = \infty$, $a \cdot \infty = \infty$ per $a > 0$, e $0 \cdot \infty = 0$. L'ultima regola dice che il valore $0$ su un insieme di misura infinita non aggiunge area, come per la funzione $0$ su $\mathbb{R}$.

::: definition def:lint-simple-integral (Integrale di una funzione semplice)
Sia $\varphi \ge 0$ una funzione semplice su uno spazio di misura $(X, \mathcal{A}, \mu)$, nella forma standard $\varphi = \sum_{i=1}^k a_i \mathbf{1}_{A_i}$ della @def:mfn-simple. L'**integrale della funzione semplice** $\varphi$ è
$$ \int \varphi \, d\mu = \sum_{i=1}^k a_i \, \mu(A_i) \in [0, \infty] . $$
:::

Per esempio, $\mathbf{1}_{\mathbb{Q}}$ su $\mathbb{R}$ con la misura di Lebesgue $m$ ha integrale $1 \cdot m(\mathbb{Q}) + 0 \cdot m(\mathbb{R} \setminus \mathbb{Q}) = 0 + 0 \cdot \infty = 0$. L'integrale di Riemann di N1 non è nemmeno definito per questa funzione (@prop:ri-dirichlet).

## Altre forme della stessa funzione

Nel Capitolo 4 la funzione $\varphi = \mathbf{1}_{[0, 2]} + 2 \cdot \mathbf{1}_{[1, 3]}$ aveva la forma standard con valore $1$ su $[0, 1)$, $3$ su $[1, 2]$ e $2$ su $(2, 3]$. La definizione dà $1 \cdot 1 + 3 \cdot 1 + 2 \cdot 1 = 6$. La prima forma dà direttamente lo stesso numero: $1 \cdot m([0, 2]) + 2 \cdot m([1, 3]) = 2 + 4 = 6$. La @fig:lint-refinement mostra perché: sui pezzi del raffinamento comune ci sono gli stessi rettangoli, impilati in due modi.

::: figure fig:lint-refinement {fig=n6-lint-refinement width=0.9}
Due forme di $\varphi = \mathbf{1}_{[0, 2]} + 2 \cdot \mathbf{1}_{[1, 3]}$. A sinistra: i due termini, un blocco di altezza $1$ su $[0, 2]$ e un blocco di altezza $2$ su $[1, 3]$, impilati. A destra: la forma standard, con i valori $1$, $3$ e $2$ sui tre pezzi $[0, 1)$, $[1, 2]$ e $(2, 3]$. Entrambi i disegni hanno area $6$.
:::

::: proposition prop:lint-well-defined (L'integrale di una funzione semplice)
Siano $\varphi, \psi \ge 0$ funzioni semplici su $(X, \mathcal{A}, \mu)$.

1. Se $\varphi = \sum_{j=1}^m c_j \mathbf{1}_{E_j}$ con $c_j \ge 0$ e insiemi misurabili $E_j$, che possono sovrapporsi, allora $\int \varphi \, d\mu = \sum_{j=1}^m c_j \, \mu(E_j)$.
2. Per $a, b \ge 0$, $\int (a\varphi + b\psi) \, d\mu = a \int \varphi \, d\mu + b \int \psi \, d\mu$.
3. Se $\varphi \le \psi$, allora $\int \varphi \, d\mu \le \int \psi \, d\mu$.
:::

::: proof
1. Per ogni insieme $J \subseteq \{1, \dots, m\}$ sia $B_J$ l'insieme dei punti che appartengono a $E_j$ esattamente per $j \in J$. Gli insiemi $B_J$ sono misurabili e disgiunti, e $\varphi = \sum_{j \in J} c_j$ su $B_J$. Ciascun $E_j$ è unione disgiunta dei $B_J$ con $j \in J$. Ciascun insieme $A_i$ della forma standard è unione disgiunta dei $B_J$ con $\sum_{j \in J} c_j = a_i$. Per l'additività di $\mu$,
$$ \sum_i a_i \, \mu(A_i) = \sum_J \Big( \sum_{j \in J} c_j \Big) \mu(B_J) = \sum_j c_j \sum_{J \ni j} \mu(B_J) = \sum_j c_j \, \mu(E_j) . $$
Tutti i termini stanno in $[0, \infty]$, quindi l'ordine delle somme non conta.

2. Scrivi $\varphi = \sum a_i \mathbf{1}_{A_i}$ e $\psi = \sum b_l \mathbf{1}_{B_l}$ in forma standard. Allora $a\varphi + b\psi = \sum_i a a_i \mathbf{1}_{A_i} + \sum_l b b_l \mathbf{1}_{B_l}$ è una forma con insiemi sovrapposti, e la parte 1 dà la tesi.

3. La funzione $\psi - \varphi \ge 0$ è semplice, e $\psi = \varphi + (\psi - \varphi)$. La parte 2 dà $\int \psi = \int \varphi + \int (\psi - \varphi) \ge \int \varphi$.
:::

La sezione successiva usa un altro fatto. Fissa una funzione semplice $\varphi = \sum a_i \mathbf{1}_{A_i} \ge 0$, e poni $\nu(E) = \int \varphi \mathbf{1}_E \, d\mu = \sum_i a_i \, \mu(A_i \cap E)$ per $E$ misurabile. Ciascuna applicazione $E \mapsto \mu(A_i \cap E)$ è una misura, e una somma finita di misure con pesi $a_i \ge 0$ è una misura. Quindi $\nu$ è una misura, e la continuità del @thm:salg-continuity le si applica.

## Calcoli con frazioni esatte

Il pacchetto `examples/N6/integral` memorizza una funzione semplice sulla retta come una forma: un elenco di termini $c \, \mathbf{1}_E$, dove $E$ è un'unione di intervalli $[a, b)$ con estremi razionali. Calcola l'integrale in due modi, dalla forma e dalla forma standard, con frazioni esatte, e i test verificano che i due coincidano.

::: algorithm alg:lint-simple (L'integrale di una funzione semplice in due modi)
1. dati i termini $c_j \mathbf{1}_{E_j}$, con ogni $E_j$ unione di intervalli disgiunti $[a, b)$
2. dalla forma: restituisci $\sum_j c_j \, m(E_j)$, con $m([a, b)) = b - a$
3. dal raffinamento: ordina tutti gli estremi $a$ e $b$ in $p_0 < p_1 < \dots < p_r$
4. per ogni pezzo $[p_{s-1}, p_s)$
5. | trova il valore $v = \sum \{ c_j : [p_{s-1}, p_s) \subseteq E_j \}$
6. | aggiungi $p_s - p_{s-1}$ alla misura del livello $v$
7. restituisci $\sum_v v \cdot m(\{\varphi = v\})$
:::

Il passo 2 è

```go file=examples/N6/integral/integral.go region=form
s := new(big.Rat)
for _, t := range form {
    s.Add(s, new(big.Rat).Mul(t.C, Measure(t.Set)))
}
return s
```

Per la funzione della @fig:lint-refinement, con intervalli semiaperti al posto di quelli chiusi, entrambi i modi danno $6$. Gli estremi degli intervalli hanno misura $0$, quindi non cambiano l'integrale. Per $\frac12 \mathbf{1}_{[0, 1/3) \cup [1/2, 1)} - \frac34 \mathbf{1}_{[1/4, 3/4)} + \frac13 \mathbf{1}_{[0, 1)}$ entrambi danno $\frac38$. Questa forma ha un coefficiente negativo. Funzioni di questo tipo sono integrabili nel senso della @sec:lint-integrable, e l'algoritmo funziona anche per loro.

::: check chk:lint-simple
1. Calcola $\int \varphi \, dm$ per $\varphi = 3 \cdot \mathbf{1}_{[0, 1]} + \mathbf{1}_{[0, 4]}$ in due modi.
2. Sia $\mu$ la misura di conteggio su $\mathbb{N}$. Calcola $\int \mathbf{1}_{\{1, 2, 3\}} \, d\mu$ e $\int \mathbf{1}_{\mathbb{N}} \, d\mu$.
3. Perché la regola $0 \cdot \infty = 0$ è necessaria per l'integrale di $\mathbf{1}_{[0, 1]}$ su $\mathbb{R}$?
:::
