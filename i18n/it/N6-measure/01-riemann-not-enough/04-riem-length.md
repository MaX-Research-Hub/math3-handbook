---
title: Che cosa deve fare una lunghezza
source: content/N6-measure/01-riemann-not-enough/04-riem-length.md
source_hash: "704f03cc"
translator: agent
reviewed_by: ""
---

La @sec:riem-slicing si è conclusa con una richiesta: una lunghezza per insiemi come $\{f > t\}$ quando $f$ è un limite. Questa sezione formula la richiesta come tre regole.

## Un caso svolto

Prendi gli intervalli aperti $I_n = \left(\frac{1}{n+1}, \frac{1}{n}\right)$ per $n = 1, 2, 3, \dots$, quindi $I_1 = (\frac12, 1)$, $I_2 = (\frac13, \frac12)$, $I_3 = (\frac14, \frac13)$, e sia $U$ la loro unione. L'insieme $U$ è $(0, 1)$ privato dei punti $\frac12, \frac13, \dots$, quindi dovrebbe avere lunghezza $1$. Le lunghezze dei pezzi disgiunti si sommano allo stesso numero:
$$ \sum_{n=1}^{N} \left( \frac{1}{n} - \frac{1}{n+1} \right) = 1 - \frac{1}{N+1} \longrightarrow 1 . $$
Le somme parziali sono le lunghezze delle unioni finite $I_1 \cup \dots \cup I_N$. Per ottenere la lunghezza di $U$ serve una regola che valga per infiniti pezzi insieme.

## Tre regole

Cerchiamo una funzione $m$ che assegni a ogni sottoinsieme $A \subseteq \mathbb{R}$ un numero $m(A) \in [0, \infty]$, con tre proprietà.

1. (L1) Estende la lunghezza: $m(I) = b - a$ per ogni intervallo $I$ con estremi $a \le b$.
2. (L2) Non dipende dalla posizione: $m(A + x) = m(A)$ per ogni $A$ e ogni $x \in \mathbb{R}$, dove $A + x = \{a + x : a \in A\}$.
3. (L3) È additiva sulle successioni: $m\left(\bigcup_n A_n\right) = \sum_n m(A_n)$ per ogni successione di insiemi disgiunti $A_1, A_2, \dots$.

Le regole L2 e L3 hanno nomi che questo libro usa per ogni misura.

::: definition def:riem-translation-invariant (Invarianza per traslazioni e additività numerabile)
Sia $\mathcal{A}$ una famiglia di sottoinsiemi di $\mathbb{R}$ e sia $m \colon \mathcal{A} \to [0, \infty]$.

1. La funzione $m$ è **invariante per traslazioni** se $A + x \in \mathcal{A}$ e $m(A + x) = m(A)$ per ogni $A \in \mathcal{A}$ e $x \in \mathbb{R}$.
2. La funzione $m$ è **numerabilmente additiva** se $m\left(\bigcup_{n=1}^\infty A_n\right) = \sum_{n=1}^\infty m(A_n)$ ogni volta che $A_1, A_2, \dots$ sono insiemi disgiunti di $\mathcal{A}$ la cui unione appartiene ad $\mathcal{A}$.
:::

La regola per un numero finito di insiemi disgiunti si dice additività finita. Segue da L3 appena $m(\emptyset) = 0$: prendi $A_n = \emptyset$ per tutti gli $n$ dopo l'ultimo insieme. E $m(\emptyset) = 0$ segue da L1, poiché $\emptyset = (0, 0)$ è un intervallo con estremi uguali.

## Che cosa danno le regole

Le regole determinano molte lunghezze prima ancora che sappiamo se possano valere.

::: proposition prop:riem-wish-consequences (Conseguenze delle tre regole)
Sia $m$ definita su tutti i sottoinsiemi di $\mathbb{R}$ e soddisfi L1 e L3. Allora:

1. se $A \subseteq B$ allora $m(A) \le m(B)$;
2. ogni insieme numerabile $A$ ha $m(A) = 0$;
3. se $A_1 \subseteq A_2 \subseteq \dots$, allora $m\left(\bigcup_n A_n\right) = \lim_{n \to \infty} m(A_n)$.
:::

::: proof
Per 1, $B$ è l'unione disgiunta di $A$ e $B \setminus A$, quindi $m(B) = m(A) + m(B \setminus A) \ge m(A)$ per additività finita. Per 2, un punto $\{x\} = [x, x]$ è un intervallo di lunghezza $0$, e un insieme numerabile è un'unione disgiunta di una quantità numerabile di punti, quindi L3 dà $m(A) = 0$. Per 3, poni $B_1 = A_1$ e $B_n = A_n \setminus A_{n-1}$ per $n \ge 2$. Gli insiemi $B_n$ sono disgiunti, $B_1 \cup \dots \cup B_n = A_n$, e la loro unione è $\bigcup_n A_n$. Per L3 e additività finita,
$$ m\left(\bigcup_n A_n\right) = \sum_{n=1}^\infty m(B_n) = \lim_{N \to \infty} \sum_{n=1}^{N} m(B_n) = \lim_{N \to \infty} m(A_N) . $$
:::

La parte 2 dà $m(\mathbb{Q} \cap [0, 1]) = 0$, come nella @prop:riem-rationals-null. La parte 3 è il caso generale. Con questa parte le fette di un limite si comportano bene: se $f_n$ cresce verso $f$, allora gli insiemi $\{f_n > t\}$ crescono verso $\{f > t\}$ per l'@eq:riem-union-of-slices, quindi
$$ m(\{ f > t \}) = \lim_{n \to \infty} m(\{ f_n > t \}) \qquad \text{per ogni } t . $$
Ogni strato dell'@eq:riem-layer-cake per $f_n$ tende allora allo strato di $f$. Questo è il meccanismo del teorema della convergenza monotona, che il Capitolo 6 dimostra.

L'additività finita da sola darebbe a $\mathbb{Q} \cap [0, 1]$ soltanto i limiti $0$ e $1$, e alle fette di un limite soltanto $m(\{f > t\}) \ge \lim_n m(\{f_n > t\})$.

::: check chk:riem-length
1. Usa le tre regole per trovare $m([0, 1] \setminus \mathbb{Q})$ e $m(\mathbb{Q})$.
2. Sia $A_n = [0, 1 - \frac{1}{n}]$. Verifica la parte 3 della @prop:riem-wish-consequences per questi insiemi.
3. Dimostra con L1 e L3 che $m$ dell'aperto $\bigcup_{n \ge 1} (n, n + 2^{-n})$ è $1$.
:::
