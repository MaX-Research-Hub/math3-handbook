---
title: Esercizi
source: content/A6-modules/12-jacobson-radical/exercises.md
source_hash: "088e1ec9"
translator: agent
reviewed_by: ""
---

::: exercise exr:jrad-z360 {level=1}
Sia $R = \mathbb{Z}/360$.

1. Trova $J(R)$, il suo numero di elementi e il più piccolo $m$ tale che $J(R)^m = 0$.
2. Scrivi $R/J(R)$ come prodotto di campi.
:::

::: exercise exr:jrad-kx3 {level=1}
1. Trova il radicale di $k[x]/(x^3)$ e le sue potenze.
2. Trova il radicale di $k[x]/(x^3 - x)$. La risposta dipende dalla caratteristica di $k$.
:::

::: exercise exr:jrad-one-minus {level=1}
1. Sia $x = \begin{bmatrix} 0 & 1 & 2 \\ 0 & 0 & 3 \\ 0 & 0 & 0 \end{bmatrix}$ su $\mathbb{Q}$. Trova $(1 - x)^{-1}$ con la serie geometrica e verifica il prodotto.
2. Sia $u$ un elemento invertibile e $x$ un elemento nilpotente con $ux = xu$. Dimostra che $u + x$ è un elemento invertibile.
3. Dimostra che il punto 2 non vale senza $ux = xu$: prendi $u = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$ e $x = -E_{12}$ in $M_2(\mathbb{Q})$.
:::

::: exercise exr:jrad-which {level=1}
Trova il radicale di Jacobson di $\mathbb{Q}[x]$, di $\mathbb{Z}[x]$, di $k[[x]] \times k$ e di $M_2(\mathbb{F}_2)$.
:::

::: exercise exr:jrad-product {level=2}
1. Dimostra che $J(R \times S) = J(R) \times J(S)$.
2. Usa il punto 1 e $\mathbb{Z}/72 \cong \mathbb{Z}/8 \times \mathbb{Z}/9$ per trovare di nuovo $J(\mathbb{Z}/72)$.
:::

::: exercise exr:jrad-matrix {level=2}
1. Dimostra che $J(M_n(R)) = M_n(J(R))$. (Suggerimento: per $A \in M_n(J(R))$, elimina la prima riga e la prima colonna di $1 - A$ con operazioni sulle righe e sulle colonne. Per l'altra inclusione, considera $E_{1i} X E_{j1}$.)
2. Trova $J(M_2(\mathbb{Z}/4))$ e $J(M_2(k[[x]]))$.
:::

::: exercise exr:jrad-semilocal-fractions {level=2}
Sia $R$ l'anello delle frazioni $a/b$ con $\gcd(b, 6) = 1$.

1. Trova gli elementi invertibili e gli ideali massimali di $R$, e dimostra che $J(R) = 6R$ e $R/J(R) \cong \mathbb{Z}/6$.
2. Dimostra che $R$ non è locale. Confronta $J(R)$ con $J(\mathbb{Z})$, per il sottoanello $\mathbb{Z} \subset R$.
:::

::: exercise exr:jrad-kxy {level=2}
Sia $R = k[[x, y]]$ e $\mathfrak{m} = (x, y)$.

1. Dimostra che ogni insieme minimale di generatori di $\mathfrak{m}$ ha due elementi, quindi $\mathfrak{m}$ non è principale.
2. Dimostra che $x + y^2$ e $y + x^3$ generano $\mathfrak{m}$.
3. $\{x, y, x + y\}$ è un insieme minimale di generatori? Quali dei suoi sottoinsiemi con due elementi generano $\mathfrak{m}$?
:::

::: exercise exr:jrad-nakayama-fails {level=2}
1. Dimostra che se $J = J(R)$ è nilpotente, per esempio se $R$ è artiniano a sinistra, allora $JM = M$ implica $M = 0$ per ogni modulo $M$, finitamente generato o no.
2. Sia $I$ un ideale sinistro di un anello $R$ tale che $IM = M$ implica $M = 0$ per ogni modulo sinistro $M$ finitamente generato. Dimostra che $I \subseteq J(R)$.
:::

::: exercise exr:jrad-lift-z {level=2}
1. In $\mathbb{Z}/100$ con $N = (10)$, solleva gli idempotenti $5$ e $6$ di $\mathbb{Z}/10$ con l'@alg:jrad-lift. Dimostra che i due sollevamenti sono ortogonali e hanno somma $1$, e mettili in corrispondenza con $\mathbb{Z}/100 \cong \mathbb{Z}/4 \times \mathbb{Z}/25$.
2. In $\mathbb{Z}/1000$, solleva l'idempotente $5$ di $\mathbb{Z}/10$. Prima di calcolare, stima il numero di passi con le potenze di $5^2 - 5$.
:::

::: exercise exr:jrad-klein {level=3}
Sia $R = \mathbb{F}_2[C_4]$ e $R' = \mathbb{F}_2[C_2 \times C_2]$, dove $C_2 \times C_2 = \{1, g, h, gh\}$.

1. Sia $a = 1 + g$ e $b = 1 + h$. Dimostra che $R'$ è locale, con $J(R')$ generato da $a$, $b$ e $ab$, che $J(R')^2 = \mathbb{F}_2 ab$ e che $J(R')^3 = 0$.
2. Conta gli ideali di $R$ e di $R'$, contando $0$ e l'anello intero. Deduci che $R \not\cong R'$, benché entrambi abbiano dimensione $4$ e un modulo semplice.
:::

::: exercise exr:jrad-commutative-artinian {level=3}
1. Dimostra che un anello commutativo artiniano è un prodotto finito di anelli locali. (Suggerimento: solleva gli idempotenti di $R/J(R)$.)
2. Scrivi $R = k[x]/(x^2(x - 1))$ come prodotto di anelli locali. Parti dall'idempotente $x$ di $R/J(R)$ e sollevalo con un passo dell'@alg:jrad-lift.
:::

::: exercise exr:jrad-lift-conjugate {level=3}
1. Sia $R$ commutativo, $N$ un ideale nilpotente, ed $e$, $f$ idempotenti con $e - f \in N$. Dimostra che $e = f$. (Suggerimento: calcola $(e - f)^3$.)
2. Dimostra che gli idempotenti $E_{11} + bE_{12}$ di $T_2(k)$ sono coniugati a $E_{11}$.
3. Siano $e$, $f$ idempotenti di un anello qualsiasi $R$ con $e - f \in J(R)$. Dimostra che $u = ef + (1 - e)(1 - f)$ è un elemento invertibile con $eu = uf$, e deduci $Re \cong Rf$.
:::

::: exercise exr:jrad-triangular-ring {level=3}
1. Sia $R$ un anello qualsiasi. Dimostra che $J(T_2(R))$ è l'insieme delle matrici $\begin{bmatrix} a & b \\ 0 & c \end{bmatrix}$ con $a, c \in J(R)$.
2. Trova $J(T_2(\mathbb{Z}))$ e $J(T_2(\mathbb{Z}/4))$, e il più piccolo $m$ tale che $J(T_2(\mathbb{Z}/4))^m = 0$.
:::

::: exercise exr:jrad-jacobson1945 {level=4 source=jacobson1945}
Il radicale di [@jacobson1945] è definito in anelli che non necessariamente hanno un $1$. Usa l'operazione $x \circ y = x + y - xy$.

1. Dimostra che $\circ$ è associativa con elemento neutro $0$, e che $1 - x \circ y = (1 - x)(1 - y)$ in un anello con $1$.
2. Chiama $x$ quasi-regolare a sinistra quando $y \circ x = 0$ per un certo $y$. In un anello con $1$, dimostra che questo vale esattamente quando $1 - x$ ha un inverso sinistro. Deduci che $J(R)$ è il più grande ideale sinistro i cui elementi sono tutti quasi-regolari a sinistra.
3. Nell'anello $2\mathbb{Z}$, che non ha $1$, trova gli elementi $x$ tali che $y \circ x = 0$ per un certo $y \in 2\mathbb{Z}$. Dimostra che il più grande ideale formato da elementi di questo tipo è $0$.
:::

::: exercise exr:jrad-hopkins1939 {level=4 source=hopkins1939}
Hopkins studiò anch'egli anelli che non necessariamente hanno un $1$. Questo esercizio mostra che il @thm:jrad-hopkins-levitzki richiede l'$1$.

1. Considera su $\mathbb{Z}(p^\infty)$ il prodotto $ab = 0$. Dimostra che questo è un anello senza $1$ che è artiniano a sinistra ma non noetheriano a sinistra.
2. Su $R' = \mathbb{Z} \times \mathbb{Z}(p^\infty)$ definisci $(m, a)(n, b) = (mn, mb + na)$. Dimostra che $R'$ è un anello con $1$, e che $0 \times \mathbb{Z}(p^\infty)$ è un ideale con quadrato $0$. Dimostra che $R'$ non è né artiniano né noetheriano a sinistra.
3. Sia $R$ un anello artiniano a sinistra con $1$. Dimostra che $R$ non ha un ideale sinistro $I \cong \mathbb{Z}(p^\infty)$ di cui ogni sottogruppo sia un ideale sinistro.
:::

::: exercise exr:jrad-compute {level=2 compute=true}
Usa `CyclicFp`, `GroupFp`, `RadicalFp` e `LayersFp` di `examples/A6/radical`, oppure un programma tuo che segua l'@alg:jrad-radical.

1. Elenca le dimensioni dei fattori $J^i/J^{i+1}$ di $\mathbb{F}_p[C_n]$ per $p = 2$ e $n \leq 12$, per $p = 3$ e $n \leq 7$, e per $p = 5$ e $n \leq 5$. Confrontale con la @prop:jrad-group-algebra.
2. Per quali $n \leq 12$ la serie del radicale di $\mathbb{F}_2[C_n]$ ha esattamente due fattori?
3. Trova i fattori di $\mathbb{F}_2[C_2 \times C_2]$, $\mathbb{F}_3[C_2 \times C_2]$, $\mathbb{F}_2[S_3]$ e $\mathbb{F}_3[S_3]$.
:::

::: exercise exr:jrad-lean {level=2 lean=true}
In Mathlib, `IsNilpotent x` afferma che $x^m = 0$ per un certo $m$. Dimostra che $1 - x$ è un elemento invertibile quando $x$ è nilpotente, come nel punto 1 della @prop:jrad-unit-criterion.

```lean
example {R : Type*} [Ring R] {x : R} (hx : IsNilpotent x) : IsUnit (1 - x) := by
  sorry
```
:::
