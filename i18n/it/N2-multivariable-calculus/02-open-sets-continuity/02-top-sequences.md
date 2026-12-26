---
title: Successioni in $\mathbb{R}^n$
source: content/N2-multivariable-calculus/02-open-sets-continuity/02-top-sequences.md
source_hash: "57bc7323"
translator: agent
reviewed_by: ""
---

Una successione $(\mathbf{x}_k)$ di punti di $\mathbb{R}^n$ assegna un punto $\mathbf{x}_k$ per ogni $k \ge 1$. Ogni punto ha $n$ coordinate, quindi la successione è $n$ successioni di numeri affiancate. Scriviamo $\mathbf{x}_k = (x_{k,1}, \dots, x_{k,n})$. La definizione di limite riprende N1, con la norma al posto del valore assoluto.

::: definition def:top-sequence-limit (Limite di una successione in $\mathbb{R}^n$)
Una successione $(\mathbf{x}_k)$ di punti di $\mathbb{R}^n$ converge a $\mathbf{a} \in \mathbb{R}^n$, e scriviamo $\mathbf{x}_k \to \mathbf{a}$, se per ogni $\varepsilon > 0$ esiste un $N$ tale che $\lVert \mathbf{x}_k - \mathbf{a} \rVert < \varepsilon$ per ogni $k \ge N$.
:::

::: lean def:top-sequence-limit
:::

A parole, la distanza $\lVert \mathbf{x}_k - \mathbf{a} \rVert$ tende a 0, e i punti, da un certo indice in poi, stanno dentro ogni palla $B(\mathbf{a}, \varepsilon)$. La dimostrazione di N1 (@thm:limit-unique) mostra che il limite è unico: due limiti $\mathbf{a}$ e $\mathbf{b}$ danno $\lVert \mathbf{a} - \mathbf{b} \rVert \le \lVert \mathbf{a} - \mathbf{x}_k \rVert + \lVert \mathbf{x}_k - \mathbf{b} \rVert \to 0$. Per il @thm:norms-equivalent, la norma del massimo o la norma 1 danno le stesse successioni convergenti e gli stessi limiti.

::: proposition prop:coordinatewise-convergence (Convergence coordinata per coordinata)
Una successione $(\mathbf{x}_k)$ in $\mathbb{R}^n$ converge a $\mathbf{a}$ se e solo se $x_{k,i} \to a_i$ per ogni coordinata $i = 1, \dots, n$.
:::

::: proof
Per ogni $i$, l'@eq:rn-coordinate-bound dà $|x_{k,i} - a_i| \le \lVert \mathbf{x}_k - \mathbf{a} \rVert$. Quindi se $\mathbf{x}_k \to \mathbf{a}$, ogni coordinata converge, per il teorema del confronto (@thm:squeeze). Viceversa, la norma euclidea è al più la norma 1 (@eq:rn-norm-inequalities), quindi
$$ \lVert \mathbf{x}_k - \mathbf{a} \rVert \le |x_{k,1} - a_1| + \dots + |x_{k,n} - a_n| . $$
Se ogni coordinata converge, il secondo membro è una somma di $n$ successioni che tendono a 0, quindi tende a 0, e $\mathbf{x}_k \to \mathbf{a}$ per il teorema del confronto.
:::

::: lean prop:coordinatewise-convergence
:::

::: example ex:top-sequence-limits (Limiti in $\mathbb{R}^3$)
La successione $\mathbf{x}_k = \big( 1/k, \ k/(k + 1), \ 2^{-k} \big)$ converge a $(0, 1, 0)$, poiché le tre coordinate convergono a 0, 1 e 0. La successione $\mathbf{y}_k = \big( 1/k, (-1)^k \big)$ in $\mathbb{R}^2$ diverge: la sua seconda coordinata non ha limite. I suoi punti saltano tra due gruppi, vicino a $(0, 1)$ e vicino a $(0, -1)$.
:::

Con la @prop:coordinatewise-convergence le regole di N1 per i limiti si estendono (@thm:limit-algebra). Se $\mathbf{x}_k \to \mathbf{a}$, $\mathbf{y}_k \to \mathbf{b}$ e $c_k \to c$ in $\mathbb{R}$, allora $\mathbf{x}_k + \mathbf{y}_k \to \mathbf{a} + \mathbf{b}$, $c_k \mathbf{x}_k \to c\mathbf{a}$ e $\mathbf{x}_k \cdot \mathbf{y}_k \to \mathbf{a} \cdot \mathbf{b}$. Ciascuna coordinata di queste successioni è una somma o un prodotto di successioni di numeri convergenti.

## Insiemi chiusi e limiti

Gli insiemi chiusi hanno un criterio con le successioni, che in pratica è quello più usato.

::: proposition prop:top-closed-sequences (Gli insiemi chiusi contengono i loro limiti)
Sia $A \subseteq \mathbb{R}^n$.

1. Un punto $\mathbf{a}$ appartiene alla chiusura $\overline{A}$ se e solo se $\mathbf{a}$ è il limite di una successione di punti di $A$.
2. L'insieme $A$ è chiuso se e solo se il limite di ogni successione convergente di punti di $A$ appartiene ad $A$.
:::

::: proof
1. Se $\mathbf{a} \in \overline{A}$, allora ogni palla $B(\mathbf{a}, 1/k)$ contiene un punto $\mathbf{x}_k$ di $A$, e $\lVert \mathbf{x}_k - \mathbf{a} \rVert < 1/k$, quindi $\mathbf{x}_k \to \mathbf{a}$. Viceversa, se $\mathbf{x}_k \to \mathbf{a}$ con $\mathbf{x}_k \in A$, ogni palla $B(\mathbf{a}, r)$ contiene i punti $\mathbf{x}_k$ per $k$ sufficientemente grande, quindi incontra $A$, e $\mathbf{a} \in \overline{A}$.
2. Per il punto 1, i limiti delle successioni convergenti di $A$ sono i punti di $\overline{A}$. Appartengono tutti ad $A$ esattamente quando $\overline{A} \subseteq A$, cioè quando $A = \overline{A}$. Per la @prop:top-interior-closure questo significa che $A$ è chiuso.
:::

::: lean prop:top-closed-sequences
:::

Per esempio, la sfera unitaria $\{\mathbf{x} : \lVert \mathbf{x} \rVert = 1\}$ è chiusa. Se $\lVert \mathbf{x}_k \rVert = 1$ e $\mathbf{x}_k \to \mathbf{a}$, allora $\lVert \mathbf{x}_k \rVert \to \lVert \mathbf{a} \rVert$ per la disuguaglianza triangolare inversa (@exr:rn-reverse-triangle), quindi $\lVert \mathbf{a} \rVert = 1$. Allo stesso modo ogni insieme $\{\mathbf{x} : \mathbf{a} \cdot \mathbf{x} = b\}$ è chiuso, quindi gli iperpiani sono chiusi. L'insieme $\{(x, y) : 0 < x \le 1\}$ non è chiuso: i punti $(1/k, 0)$ vi appartengono, e il loro limite $(0, 0)$ no.

## Successioni di Cauchy

Una successione $(\mathbf{x}_k)$ in $\mathbb{R}^n$ è una [successione di Cauchy]{.idx} se per ogni $\varepsilon > 0$ esiste un $N$ tale che $\lVert \mathbf{x}_k - \mathbf{x}_l \rVert < \varepsilon$ per ogni $k, l \ge N$. La definizione non nomina un limite, ed è proprio il suo vantaggio: si può verificare con i termini della successione e nient'altro.

::: proposition prop:top-cauchy-complete (Le successioni di Cauchy convergono)
Ogni successione di Cauchy in $\mathbb{R}^n$ converge.
:::

::: proof
Per l'@eq:rn-coordinate-bound, $|x_{k,i} - x_{l,i}| \le \lVert \mathbf{x}_k - \mathbf{x}_l \rVert$, quindi ogni successione di coordinate $(x_{k,i})_k$ è una successione di Cauchy di numeri. Per il criterio di Cauchy di N1 (@thm:cauchy-criterion) converge a un certo $a_i$. Per la @prop:coordinatewise-convergence, $\mathbf{x}_k \to (a_1, \dots, a_n)$.
:::

::: lean prop:top-cauchy-complete
:::

Il Capitolo 8 usa questa proposizione per trovare l'inversa di un'applicazione come limite di una successione di approssimazioni, senza conoscere in anticipo il limite.

::: check chk:top-sequences
1. Trova il limite di $\mathbf{x}_k = \big( (k + 1)/(2k), \ (1 - 1/k)^2 \big)$.
2. Usa le successioni per dimostrare che l'insieme $\{(x, y) : x^2 + y^2 < 1\}$ non è chiuso.
:::
