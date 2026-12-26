---
title: Autovettori generalizzati
source: content/A2-advanced-linear-algebra/06-jordan-form/01-jor-generalized.md
source_hash: "7f795666"
translator: agent
reviewed_by: ""
---

Lo scorrimento $\begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ ha un solo autovalore, $1$, e i suoi autovettori riempiono solo la retta di $e_1$. Il vettore $e_2$ non è un autovettore, ma $(A - I) e_2 = e_1$ e $(A - I)^2 e_2 = 0$. Una potenza di $A - I$ lo annulla. Vettori di questo tipo riempiono lo spazio e sostituiscono gli autovettori quando questi sono troppo pochi. In questo capitolo $T$ è un operatore su uno spazio $V$ di dimensione $n \geq 1$ su un campo $F$, e scriviamo $T - \lambda$ per $T - \lambda I$.

::: definition def:jor-generalized-eigenvector (Autovettore generalizzato)
Sia $\lambda$ un elemento di $F$. Un **autovettore generalizzato** di $T$ relativo a $\lambda$ è un vettore $v \neq 0$ tale che $(T - \lambda)^k v = 0$ per un certo $k \geq 1$.
:::

::: lean def:jor-generalized-eigenvector
:::

::: definition def:jor-generalized-eigenspace (Autospazio generalizzato)
L'**autospazio generalizzato** di $T$ relativo a $\lambda$ è
$$ G_\lambda(T) = \{ v \in V : (T - \lambda)^k v = 0 \text{ per qualche } k \geq 1 \}. $$
:::

::: lean def:jor-generalized-eigenspace
:::

Ogni autovettore è un autovettore generalizzato, con $k = 1$. Quindi l'autospazio $E_\lambda = \ker(T - \lambda)$ è contenuto in $G_\lambda$. L'insieme $G_\lambda$ è un sottospazio: è l'unione dei nuclei $\ker (T - \lambda)^k$, e questi nuclei crescono al crescere di $k$. Il lemma successivo mostra che smettono di crescere, così che $G_\lambda$ coincide con uno di essi.

::: lemma lem:jor-kernel-chain (I nuclei crescono e si stabilizzano)
Sia $S$ un operatore su $V$, con $\dim V = n$. Allora
$$ \{0\} = \ker S^0 \subseteq \ker S^1 \subseteq \ker S^2 \subseteq \cdots. $$
Se $\ker S^k = \ker S^{k+1}$ per un certo $k$, allora $\ker S^{k+j} = \ker S^k$ per ogni $j \geq 0$. La catena si stabilizza per un certo $k \leq n$, quindi $\ker S^n = \ker S^{n+1} = \cdots$.
:::

::: proof
Se $S^k v = 0$, allora $S^{k+1} v = S(S^k v) = 0$. Quindi i nuclei crescono. Supponiamo ora che $\ker S^k = \ker S^{k+1}$ e che $S^{k+2} v = 0$. Allora $S^{k+1}(Sv) = 0$, dunque $Sv$ appartiene a $\ker S^{k+1} = \ker S^k$. Quindi $S^{k+1} v = S^k(Sv) = 0$ e $\ker S^{k+2} = \ker S^{k+1}$. Un'induzione su $j$ dà la seconda affermazione. Finché la catena cresce, ogni passo aumenta la dimensione di almeno $1$ e la dimensione è al massimo $n$. Quindi la catena cresce al massimo $n$ volte e $\ker S^n = \ker S^{n+1}$.
:::

::: lean lem:jor-kernel-chain
:::

Quindi $G_\lambda(T) = \ker (T - \lambda)^n$ con $n = \dim V$. Per un calcolo, determiniamo i ranghi $r_k = \operatorname{rank}(A - \lambda I)^k$ finché due ranghi consecutivi non sono uguali. Allora $\dim \ker (A - \lambda I)^k = n - r_k$.

::: example ex:jor-four (I nuclei di una matrice 4 per 4)
Sia
$$ A = \begin{bmatrix} 2 & -1 & 0 & 0 \\ -1 & 2 & 1 & 0 \\ 0 & -1 & 2 & 0 \\ -1 & -2 & 1 & 2 \end{bmatrix}, \qquad N = A - 2I = \begin{bmatrix} 0 & -1 & 0 & 0 \\ -1 & 0 & 1 & 0 \\ 0 & -1 & 0 & 0 \\ -1 & -2 & 1 & 0 \end{bmatrix}. $$
Allora
$$ N^2 = \begin{bmatrix} 1 & 0 & -1 & 0 \\ 0 & 0 & 0 & 0 \\ 1 & 0 & -1 & 0 \\ 2 & 0 & -2 & 0 \end{bmatrix}, \qquad N^3 = 0. $$
I ranghi sono $r_0 = 4$, $r_1 = 2$, $r_2 = 1$ e $r_3 = 0$. Quindi i nuclei di $N^k$ hanno dimensioni $0, 2, 3, 4$, e $G_2(A) = \mathbb{Q}^4$. L'autospazio $E_2 = \ker N$ è il piano generato da $(1, 0, 1, 0)$ ed $e_4$. Il vettore $e_1$ è un autovettore generalizzato con $N e_1 \neq 0$, $N^2 e_1 = (1, 0, 1, 2) \neq 0$ e $N^3 e_1 = 0$. Il polinomio caratteristico è $(x - 2)^4$ e il polinomio minimo è $(x - 2)^3$. Useremo questa matrice in tutto il capitolo.
:::

La @fig:jor-kernel-chain rappresenta le dimensioni dei nuclei in funzione di $k$. Ogni curva cresce e poi resta piatta. I passi diventano sempre più piccoli, un fatto che la Sezione 6.3 dimostra e utilizza.

::: figure fig:jor-kernel-chain {fig=a2-jor-kernel-chain width=0.75}
La dimensione di $\ker (A - \lambda I)^k$ in funzione di $k$. Per la matrice $4 \times 4$ dell'@ex:jor-four e $\lambda = 2$, i valori sono $0, 2, 3, 4, 4$. Per la matrice $3 \times 3$ dell'@ex:jor-three e $\lambda = 3$, sono $0, 1, 2, 2$. Ogni curva si ferma alla dimensione dell'autospazio generalizzato, e i suoi passi non crescono.
:::

::: proposition prop:jor-generalized-invariant (L'autospazio generalizzato)
Sia $\lambda \in F$ e sia $G = G_\lambda(T)$.

1. $G$ è invariante per $T$.
2. Su $G$, l'operatore $T - \lambda$ è nilpotente.
3. Per $\mu \neq \lambda$, la restrizione di $T - \mu$ a $G$ è invertibile.
4. $G \neq \{0\}$ esattamente quando $\lambda$ è un autovalore di $T$.
:::

::: proof
1. $G = \ker (T - \lambda)^n$ è il nucleo di un polinomio in $T$, quindi è invariante (@cor:minp-kernel-invariant).
2. $(T - \lambda)^n$ è $0$ su $G$.
3. Sia $v$ un elemento di $G$ con $(T - \mu) v = 0$. Allora $(T - \lambda) v = (\mu - \lambda) v$, quindi $0 = (T - \lambda)^n v = (\mu - \lambda)^n v$. Poiché $\mu \neq \lambda$, si ha $v = 0$. Quindi $T - \mu$ è iniettiva sul sottospazio invariante $G$ di dimensione finita, e quindi è invertibile su di esso.
4. Se $\lambda$ è un autovalore, i suoi autovettori stanno in $G$. Viceversa, sia $v \neq 0$ in $G$ e sia $k \geq 1$ il più piccolo esponente con $(T - \lambda)^k v = 0$. Allora $w = (T - \lambda)^{k-1} v \neq 0$ e $(T - \lambda) w = 0$, quindi $w$ è un autovettore.
:::

::: lean prop:jor-generalized-invariant
:::

La parte 3 afferma che un autovettore generalizzato per $\lambda$ non è un autovettore generalizzato per alcun altro $\mu$. Gli autospazi generalizzati di autovalori distinti hanno in comune solo $0$.

::: example ex:jor-three (Due autospazi generalizzati)
Sia
$$ B = \begin{bmatrix} 3 & 1 & 0 \\ 0 & 3 & 0 \\ 1 & 1 & 2 \end{bmatrix}, \qquad \chi_B = (x - 3)^2 (x - 2). $$
Per $\lambda = 3$:
$$ B - 3I = \begin{bmatrix} 0 & 1 & 0 \\ 0 & 0 & 0 \\ 1 & 1 & -1 \end{bmatrix}, \qquad (B - 3I)^2 = \begin{bmatrix} 0 & 0 & 0 \\ 0 & 0 & 0 \\ -1 & 0 & 1 \end{bmatrix}. $$
L'autospazio $E_3$ è la retta di $(1, 0, 1)$, e $G_3 = \ker (B - 3I)^2$ è il piano $z = x$, generato da $(1, 0, 1)$ ed $e_2$. Il vettore $e_2$ è un autovettore generalizzato: $(B - 3I) e_2 = (1, 0, 1)$. Per $\lambda = 2$, $G_2 = E_2$ è la retta di $e_3$, poiché $(B - 2I) e_3 = 0$ e la molteplicità di $2$ è $1$. Il piano e la retta generano insieme $\mathbb{R}^3$ (@fig:jor-generalized-spaces nella sezione successiva).
:::

L'autospazio $E_3$ dell'@ex:jor-three ha dimensione $1$, minore della molteplicità $2$ della radice $3$ di $\chi_B$. L'autospazio generalizzato $G_3$ ha dimensione $2$. La sezione successiva dimostra che ciò accade sempre: la dimensione di $G_\lambda$ è la molteplicità algebrica di $\lambda$.

::: check chk:jor-generalized
Trova l'autospazio e l'autospazio generalizzato di $\begin{bmatrix} 5 & 1 & 0 \\ 0 & 5 & 0 \\ 0 & 0 & 5 \end{bmatrix}$ per $\lambda = 5$, e i ranghi $r_0, r_1, r_2$ delle potenze di $A - 5I$.
:::
