---
title: L'algebra esterna
source: content/A2-advanced-linear-algebra/12-exterior-algebra/04-wedge-algebra.md
source_hash: "fef3246c"
translator: agent
reviewed_by: ""
---

Finora abbiamo fatto prodotti esterni di vettori. Si possono moltiplicare così anche un $k$-vettore e un $l$-vettore, e il risultato è un $(k + l)$-vettore. Con questo prodotto le potenze esterne di tutti i gradi formano un'unica algebra.

::: proposition prop:wedge-product-exists (Prodotto esterno di un $k$-vettore e di un $l$-vettore) {lean="none: Mathlib has the wedge map of exterior powers, but this library has not stated its uniqueness for the book's exterior power yet"}
Siano $k, l \ge 0$. Esiste esattamente un'applicazione bilineare $\Lambda^k V \times \Lambda^l V \to \Lambda^{k+l} V$, scritta $(\alpha, \beta) \mapsto \alpha \wedge \beta$, tale che
$$ (v_1 \wedge \dots \wedge v_k) \wedge (w_1 \wedge \dots \wedge w_l) = v_1 \wedge \dots \wedge v_k \wedge w_1 \wedge \dots \wedge w_l $$
per ogni $v_1, \dots, v_k, w_1, \dots, w_l \in V$. Per $k = 0$ o $l = 0$ si tratta della moltiplicazione per uno scalare.
:::

::: proof
Fissati $w_1, \dots, w_l$, l'applicazione $(v_1, \dots, v_k) \mapsto v_1 \wedge \dots \wedge v_k \wedge w_1 \wedge \dots \wedge w_l$ è $k$-lineare e alternante, quindi la @def:wedge-exterior-power fornisce un'applicazione lineare $L_w$ su $\Lambda^k V$. Fissato $\alpha$, l'applicazione $(w_1, \dots, w_l) \mapsto L_w(\alpha)$ è $l$-lineare e alternante, e la proprietà universale fornisce un'applicazione lineare $M_\alpha$ su $\Lambda^l V$. Poniamo $\alpha \wedge \beta = M_\alpha(\beta)$. L'applicazione è unica perché i prodotti esterni generano $\Lambda^k V$ e $\Lambda^l V$.
:::

::: definition def:wedge-exterior-product (Prodotto esterno) {lean="none: the definition is the map of the statement on the wedge of a k-vector and an l-vector, which this library has not stated yet"}
L'applicazione della @prop:wedge-product-exists è il **prodotto esterno**, o prodotto wedge, di un $k$-vettore e di un $l$-vettore.
:::

::: proposition prop:wedge-product-rules (Regole del prodotto esterno) {lean="none: the statement uses the wedge of a k-vector and an l-vector, which this library has not stated yet"}
Siano $\alpha \in \Lambda^k V$, $\beta \in \Lambda^l V$ e $\gamma \in \Lambda^m V$.

1. Il prodotto è associativo: $(\alpha \wedge \beta) \wedge \gamma = \alpha \wedge (\beta \wedge \gamma)$.
2. Il prodotto è commutativo graduato: $\beta \wedge \alpha = (-1)^{kl} \, \alpha \wedge \beta$.
3. Se $k$ è dispari e $1 + 1 \ne 0$ in $F$, allora $\alpha \wedge \alpha = 0$.
4. Per sottoinsiemi $S$ e $T$ di $\{1, \dots, n\}$, $e_S \wedge e_T = 0$ se $S$ e $T$ hanno intersezione non vuota. Altrimenti $e_S \wedge e_T = (-1)^m e_{S \cup T}$, dove $m$ è il numero di coppie $(s, t)$ con $s \in S$, $t \in T$ e $s > t$.
:::

::: proof
Tutti i prodotti nei punti 1 e 2 sono bilineari o trilineari, e i prodotti esterni generano ogni $\Lambda^j V$, quindi basta considerare i prodotti esterni $\alpha = v_1 \wedge \dots \wedge v_k$, $\beta = w_1 \wedge \dots \wedge w_l$ e $\gamma = x_1 \wedge \dots \wedge x_m$. Entrambi i membri del punto 1 sono allora il prodotto esterno di tutti i $k + l + m$ vettori nel loro ordine. Per il punto 2, si porta $w_1$ in testa a $v_1 \wedge \dots \wedge v_k \wedge w_1 \wedge \dots \wedge w_l$ mediante $k$ scambi di elementi contigui, poi $w_2$ in seconda posizione con altri $k$ scambi, e così via. Ogni scambio cambia il segno, e ce ne sono $kl$. Il punto 3 segue dal punto 2 con $\beta = \alpha$: $\alpha \wedge \alpha = -\alpha \wedge \alpha$, quindi $2\, \alpha \wedge \alpha = 0$. Per il punto 4, un indice comune produce un vettore ripetuto, e il prodotto esterno è 0. Se $S$ e $T$ sono disgiunti, si ordinano gli indici di $e_{s_1} \wedge \dots \wedge e_{s_k} \wedge e_{t_1} \wedge \dots \wedge e_{t_l}$ spostando ogni $e_t$ verso sinistra oltre gli $e_s$ con $s > t$. Serve uno scambio per ciascuna di queste coppie.
:::

Il punto 4 è tutto ciò che serve a un programma. Un $k$-vettore è una lista di $\binom{n}{k}$ numeri, e la funzione `Wedge` di `examples/A2/exterior` moltiplica due liste con i segni del punto 4. Calcola $S \cup T$ con la funzione `merge` qui sotto, che fonde due liste ordinate e conta le coppie $s > t$ man mano che procede.

```go file=examples/A2/exterior/exterior.go region=merge
// merge sorts the concatenation of s and t. It returns the union, the
// sign of the sorting permutation, and false if s and t meet.
func merge(s, t []int) ([]int, float64, bool) {
    u := make([]int, 0, len(s)+len(t))
    sign := 1.0
    i, j := 0, 0
    for i < len(s) || j < len(t) {
        switch {
        case j == len(t) || (i < len(s) && s[i] < t[j]):
            u = append(u, s[i])
            i++
        case i == len(s) || t[j] < s[i]:
            // t[j] jumps over the len(s)-i elements of s still waiting.
            if (len(s)-i)%2 == 1 {
                sign = -sign
            }
            u = append(u, t[j])
            j++
        default:
            return nil, 0, false
        }
    }
    return u, sign, true
}
```

::: pitfall pit:wedge-square (Un 2-vettore moltiplicato per sé stesso)
Il punto 3 della @prop:wedge-product-rules vale solo per $k$ dispari. Un prodotto esterno $u \wedge v$ ha quadrato 0, ma una somma di prodotti esterni può avere quadrato non nullo. Per $\omega = e_1 \wedge e_2 + e_3 \wedge e_4$ in $\Lambda^2 F^4$,
$$ \omega \wedge \omega = e_1 \wedge e_2 \wedge e_3 \wedge e_4 + e_3 \wedge e_4 \wedge e_1 \wedge e_2 = 2\, e_1 \wedge e_2 \wedge e_3 \wedge e_4 , $$
per il punto 2. La @sec:wedge-plucker usa questo fatto per dimostrare che $\omega$ non è un prodotto esterno di due vettori.
:::

## Un'unica algebra per tutti i gradi

::: definition def:wedge-exterior-algebra (Algebra esterna)
Sia $V$ uno spazio vettoriale di dimensione $n$. L'**algebra esterna** di $V$ è la somma diretta
$$ \Lambda V = \Lambda^0 V \oplus \Lambda^1 V \oplus \dots \oplus \Lambda^n V $$
con il prodotto che estende per bilinearità il prodotto esterno della @def:wedge-exterior-product: $(\sum_k \alpha_k) \wedge (\sum_l \beta_l) = \sum_{k, l} \alpha_k \wedge \beta_l$, dove $\alpha_k \wedge \beta_l = 0$ quando $k + l > n$. Un elemento di $\Lambda^k V$ è omogeneo di grado $k$.
:::

::: lean def:wedge-exterior-algebra
:::

Per la @prop:wedge-product-rules il prodotto su $\Lambda V$ è associativo e bilineare, e $1 \in \Lambda^0 V$ è l'unità. Quindi $\Lambda V$ è un'algebra associativa con unità. La sua dimensione è $2^n$, con base gli $e_S$, uno per ogni sottoinsieme di $\{1, \dots, n\}$ (@fig:wedge-subsets). Gli elementi di grado pari commutano con tutto, per il punto 2.

## Indipendenza in un solo test

Il punto 4 della @prop:wedge-alternating-rules afferma che un prodotto esterno di vettori linearmente dipendenti è 0. Vale anche il viceversa, e ciò trasforma una questione su tutte le combinazioni dei vettori in un unico calcolo.

::: theorem thm:wedge-independence (Indipendenza tramite un prodotto esterno)
Sia $V$ di dimensione finita. I vettori $v_1, \dots, v_k \in V$ sono linearmente indipendenti se e solo se $v_1 \wedge \dots \wedge v_k \ne 0$.
:::

::: proof
Se i vettori sono linearmente dipendenti, il loro prodotto esterno è 0 per il punto 4 della @prop:wedge-alternating-rules. Se sono linearmente indipendenti, li estendiamo a una base $v_1, \dots, v_n$ di $V$. Per il @thm:wedge-basis, applicato a questa base, $v_1 \wedge \dots \wedge v_k = e_{\{1, \dots, k\}}$ è un elemento della base di $\Lambda^k V$, quindi non è 0.
:::

::: lean thm:wedge-independence
:::

In coordinate, $[v_1 \; \cdots \; v_k]$ ha rango $k$ se e solo se uno dei suoi minori $k \times k$ non è 0.

::: corollary cor:wedge-span (Appartenenza a un sottospazio generato) {lean="none: the statement uses the wedge of a vector and a k-vector, which this library has not stated yet"}
Siano $v_1, \dots, v_k$ linearmente indipendenti e $\omega = v_1 \wedge \dots \wedge v_k$. Un vettore $v$ appartiene al sottospazio generato da $v_1, \dots, v_k$ se e solo se $v \wedge \omega = 0$.
:::

::: proof
Il vettore $v$ appartiene al sottospazio generato se e solo se $v, v_1, \dots, v_k$ sono linearmente dipendenti, poiché $v_1, \dots, v_k$ sono linearmente indipendenti. Per il @thm:wedge-independence ciò vale se e solo se $v \wedge v_1 \wedge \dots \wedge v_k = 0$.
:::

::: example ex:wedge-plane-equation (L'equazione di un piano da un prodotto esterno)
Nell'@ex:wedge-r3, $\omega = u \wedge v = e_1 \wedge e_2 + 3\, e_1 \wedge e_3 + 6\, e_2 \wedge e_3$ con $u = (1, 2, 0)$ e $v = (0, 1, 3)$. Per $w = (x, y, z)$, il punto 4 della @prop:wedge-product-rules dà $w \wedge e_1 \wedge e_2 = z\, e_{123}$, $w \wedge e_1 \wedge e_3 = -y\, e_{123}$ e $w \wedge e_2 \wedge e_3 = x\, e_{123}$, dove $e_{123} = e_1 \wedge e_2 \wedge e_3$. Quindi
$$ w \wedge \omega = (6x - 3y + z)\, e_1 \wedge e_2 \wedge e_3 , $$
e per il @cor:wedge-span il piano generato da $u$ e $v$ è $6x - 3y + z = 0$. Il vettore $(6, -3, 1)$ è il prodotto vettoriale $u \times v$, come spiega la @sec:wedge-volume.
:::

::: check chk:wedge-algebra
1. Scrivi $(e_1 + e_4) \wedge e_2 \wedge e_3$ nella base $e_S$ di $\Lambda^3 F^4$.
2. Calcola $e_{\{2, 4\}} \wedge e_{\{1, 3\}}$ in $\Lambda F^4$.
3. I vettori $(1, 1, 0)$, $(0, 1, 1)$ e $(1, 0, -1)$ sono linearmente indipendenti? Rispondi con un solo prodotto esterno.
4. Qual è la dimensione di $\Lambda F^5$, e della parte di grado pari?
:::
