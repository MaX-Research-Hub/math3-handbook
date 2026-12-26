---
title: Algebre di Lie nilpotenti
source: content/A9-lie-algebras/03-nilpotent-solvable/03-nsol-nilpotent.md
source_hash: "f71d6b2e"
translator: agent
reviewed_by: ""
---

Il secondo modo di ripetere le parentesi prende le parentesi con tutto $L$ a ogni passo.

::: definition def:nsol-lower-central (Serie centrale discendente di un'algebra di Lie)
Sia $L$ un'algebra di Lie. Poniamo $L^0 = L$ e $L^{i+1} = [L, L^i]$ per $i \ge 0$. La catena $L = L^0 \supseteq L^1 \supseteq L^2 \supseteq \dots$ è la **serie centrale discendente dell'algebra di Lie** $L$.
:::

::: lean def:nsol-lower-central
:::

Come per la serie derivata, ogni $L^i$ è un ideale e la catena decresce. Il volume *Gruppi* scrive la serie centrale discendente di un gruppo come $\gamma_1(G) = G$, $\gamma_{i+1}(G) = [G, \gamma_i(G)]$ (@def:solv-lower-central). Quindi $L^i$ corrisponde a $\gamma_{i+1}(G)$; il nostro indice parte da $0$, come in [@humphreys1972, Sezione 3.2] e in Mathlib. La @fig:nsol-lower-central-n4 mostra la serie di $\mathfrak{n}_4$ dall'@ex:nsol-n4-lower.

::: figure fig:nsol-lower-central-n4 {fig=a9-nsol-lower-central-n4 width=0.9}
La serie centrale discendente di $\mathfrak{n}_4$ come una scala di caselle sopra la diagonale di una matrice $4 \times 4$. Il termine $L^i$ è il sottospazio generato dalle caselle di livello almeno $i + 1$, quindi i quattro termini $L^0, L^1, L^2, L^3$ hanno $6$, $3$, $1$ e $0$ caselle.
:::

::: definition def:nsol-nilpotent (Algebra di Lie nilpotente)
Un'algebra di Lie $L$ è un'**algebra di Lie nilpotente** quando $L^n = 0$ per un certo $n \ge 0$.
:::

::: lean def:nsol-nilpotent
:::

Quindi $L$ è nilpotente quando tutti le parentesi $[x_1, [x_2, [\dots, [x_n, y] \dots]]]$ si annullano. Si chiama nilpotente un gruppo che ha una serie centrale (@def:solv-nilpotent). Allo stesso modo, $L$ è nilpotente esattamente quando ha una catena di ideali $L = L_0 \supseteq L_1 \supseteq \dots \supseteq L_n = 0$ con $[L, L_i] \subseteq L_{i+1}$. Se esiste una tale catena, allora $L^i \subseteq L_i$ per induzione, e la serie centrale discendente è una di queste catene.

::: example ex:nsol-nilpotent-examples (Nilpotenti e non nilpotenti)
1. Un'algebra di Lie abeliana ha $L^1 = 0$, quindi è nilpotente.
2. In $\mathfrak{n}_n$, la regola dei livelli dà $L^i \subseteq N_{i+1}$, e $N_n = 0$. Quindi $\mathfrak{n}_n$ è nilpotente con $L^{n-1} = 0$. Per $n = 3$ questa è l'algebra di Heisenberg del Capitolo 1, con $[E_{12}, E_{23}] = E_{13}$ e $E_{13}$ centrale.
3. Prendiamo $L = \mathfrak{b}_2$, con base $E_{11}, E_{22}, E_{12}$. Le parentesi sono $[E_{11}, E_{12}] = E_{12}$, $[E_{22}, E_{12}] = -E_{12}$ e $[E_{11}, E_{22}] = 0$. Quindi $L^1 = k E_{12}$ e $L^2 = [L, k E_{12}] = k E_{12}$ ancora. La serie centrale discendente si ferma a $k E_{12}$, e $\mathfrak{b}_2$ non è nilpotente. La sua serie derivata è $\mathfrak{b}_2, k E_{12}, 0$, quindi è risolubile.
4. Allo stesso modo $[\mathfrak{b}_n, \mathfrak{n}_n] = \mathfrak{n}_n$ per $n \ge 2$, poiché $[E_{ii}, E_{ij}] = E_{ij}$ per $i < j$. Quindi $\mathfrak{b}_n$ non è nilpotente per $n \ge 2$.
:::

::: algorithm alg:nsol-lower-central (La serie centrale discendente di un'algebra di Lie di matrici)
Ingressi: matrici $x_1, \dots, x_m$ in $\mathfrak{gl}_n(\mathbb{Q})$ il cui sottospazio generato $L$ è un'algebra di Lie. Uscita: le dimensioni di $L^0, L^1, \dots$, fino al primo termine che è $0$ o è uguale al termine precedente.

1. Riduci per righe le $x_j$ a una base $A$ di $L$, e poni $B = A$.
2. Forma le parentesi $[a, b]$ per tutte le $a$ in $A$ e $b$ in $B$, e riducile per righe a una base $B'$ di $[L, L^i]$.
3. Registra $|B'|$. Se $B'$ è vuota o $|B'| = |B|$, fermati. Altrimenti sostituisci $B$ con $B'$ e passa al passo 2.
:::

Come prima, dimensioni uguali significano che la serie è costante da lì in poi, e allora $L$ non è nilpotente.

```go file=examples/A9/series/series.go region=lower-central
l := Basis(ls)
cur := l
dims := []int{len(cur)}
for len(cur) > 0 {
    next := BracketSpace(l, cur) // L^(i+1) = [L, L^i]
    dims = append(dims, len(next))
    if len(next) == len(cur) {
        break
    }
    cur = next
}
```

La proposizione seguente segue la @prop:solv-nilpotent-solvable.

::: proposition prop:nsol-nilpotent-solvable (Le algebre nilpotenti sono risolubili)
Sia $L$ un'algebra di Lie. Allora $L^{(i)} \subseteq L^i$ per ogni $i$. Quindi ogni algebra di Lie nilpotente è risolubile.
:::

::: proof
Per $i = 0$ entrambi i membri sono $L$. Se $L^{(i)} \subseteq L^i$, allora $L^{(i+1)} = [L^{(i)}, L^{(i)}] \subseteq [L, L^i] = L^{i+1}$. Se $L^n = 0$, allora $L^{(n)} = 0$.
:::

::: lean prop:nsol-nilpotent-solvable
:::

Il viceversa non vale: $\mathfrak{b}_2$ è risolubile e non nilpotente. La @fig:nsol-series-table elenca entrambe le serie per $\mathfrak{b}_n$ e $\mathfrak{n}_n$. La serie derivata di $\mathfrak{n}_n$ passa per $N_1, N_2, N_4, N_8, \dots$. Infatti $[N_a, N_a] = N_{2a}$, poiché ogni elemento $E_{ij}$ di livello almeno $2a$ è $[E_{i,i+a}, E_{i+a,j}]$, una parentesi di due elementi di $N_a$. Quindi questa serie decresce molto più rapidamente della serie centrale discendente $N_1, N_2, N_3, \dots$.

::: figure fig:nsol-series-table {fig=a9-nsol-series-table width=0.95}
Le dimensioni delle due serie di $\mathfrak{b}_n$ e $\mathfrak{n}_n$ per $n = 3, 4, 5, 6$, calcolate dall'@alg:nsol-derived-series e dall'@alg:nsol-lower-central. Una casella ombreggiata termina in $0$, quindi appartiene a un'algebra risolubile o nilpotente. La serie centrale discendente di $\mathfrak{b}_n$ si ferma a $\mathfrak{n}_n$, di dimensione $n(n-1)/2$.
:::

::: proposition prop:nsol-center (Il centro di un'algebra nilpotente)
Sia $L$ un'algebra di Lie.

1. Se $L$ è nilpotente e $L \ne 0$, allora $Z(L) \ne 0$.
2. Se $L/Z(L)$ è nilpotente, allora $L$ è nilpotente.
:::

::: proof
1. Sia $L^n = 0$, e sia $m$ l'indice più grande con $L^m \ne 0$. Allora $[L, L^m] = L^{m+1} = 0$, quindi ogni elemento di $L^m$ è centrale, e $0 \ne L^m \subseteq Z(L)$.
2. Sia $\pi \colon L \to L/Z(L)$ l'applicazione quoziente. Come nel punto 2 della @prop:nsol-solvable-closed, $\pi(L^i) = (L/Z(L))^i$ per ogni $i$. Se $(L/Z(L))^n = 0$, allora $L^n \subseteq Z(L)$, e $L^{n+1} = [L, L^n] \subseteq [L, Z(L)] = 0$.
:::

::: lean prop:nsol-center
:::

Il punto 1 non vale per le algebre risolubili. Nell'algebra con $[x, y] = y$, un elemento $ax + by$ commuta con $x$ solo se $b = 0$, e con $y$ solo se $a = 0$. Quindi il centro è $0$.

In un'algebra $L$ nilpotente, ogni $\operatorname{ad} x$ è un operatore nilpotente su $L$, poiché $(\operatorname{ad} x)^n y \in L^n$.

::: definition def:nsol-ad-nilpotent (Elemento ad-nilpotente)
Un elemento $x$ di un'algebra di Lie $L$ è un **elemento ad-nilpotente** quando $\operatorname{ad} x \colon L \to L$ è un operatore nilpotente (@def:minp-nilpotent).
:::

::: lean def:nsol-ad-nilpotent
:::

In $\mathfrak{b}_2$ l'elemento $E_{12}$ è ad-nilpotente, poiché $\operatorname{ad} E_{12}$ manda $E_{11}$ e $E_{22}$ in multipli di $E_{12}$ e $E_{12}$ in $0$. L'elemento $E_{11}$ non lo è, poiché $\operatorname{ad} E_{11}$ fissa $E_{12}$. Per le matrici, nilpotente implica ad-nilpotente.

::: lemma lem:nsol-ad-of-nilpotent (L'aggiunto di una matrice nilpotente)
Sia $x \in \mathfrak{gl}(V)$ un operatore nilpotente con $x^n = 0$. Allora $(\operatorname{ad} x)^{2n - 1} = 0$ su $\mathfrak{gl}(V)$. Quindi $x$ è un elemento ad-nilpotente di $\mathfrak{gl}(V)$, e di ogni sottoalgebra di $\mathfrak{gl}(V)$ che lo contiene.
:::

::: proof
Siano $\lambda$ e $\rho$ le applicazioni $\lambda(y) = xy$ e $\rho(y) = yx$ su $\mathfrak{gl}(V)$. Commutano, poiché $x(yx) = (xy)x$, e $\operatorname{ad} x = \lambda - \rho$. Inoltre $\lambda^n(y) = x^n y = 0$ e $\rho^n(y) = y x^n = 0$. Poiché $\lambda$ e $\rho$ commutano, lo sviluppo binomiale vale:

$$
(\operatorname{ad} x)^{2n-1} = \sum_{i=0}^{2n-1} \binom{2n-1}{i} (-1)^{2n-1-i} \lambda^i \rho^{2n-1-i}.
$$

In ogni termine $i \ge n$ oppure $2n - 1 - i \ge n$, quindi ogni termine è $0$. Una sottoalgebra $K$ che contiene $x$ è stabile rispetto a $\operatorname{ad} x$, e $\operatorname{ad}_K x$ è la restrizione.
:::

::: lean lem:nsol-ad-of-nilpotent
:::

::: example ex:nsol-ad-e12 (Il limite $2n - 1$ è raggiunto)
Prendiamo $x = E_{12}$ in $\mathfrak{gl}_2$, così che $x^2 = 0$ e $n = 2$. Applichiamo $\operatorname{ad} x$ a $E_{21}$ tre volte:

$$
E_{21} \mapsto [E_{12}, E_{21}] = E_{11} - E_{22} \mapsto [E_{12}, E_{11} - E_{22}] = -2E_{12} \mapsto [E_{12}, -2E_{12}] = 0.
$$

Quindi $(\operatorname{ad} x)^2 \ne 0$ quando la caratteristica non è $2$, e $(\operatorname{ad} x)^3 = 0$, come dice il lemma con $2n - 1 = 3$.
:::

Il viceversa del lemma non vale. L'identità $I$ di $\mathfrak{gl}(V)$ ha $\operatorname{ad} I = 0$, ma $I$ non è nilpotente se $V \ne 0$.

::: check chk:nsol-nilpotent
1. Trova la serie centrale discendente dell'algebra con base $x, y$ e $[x, y] = y$. È nilpotente?
2. $E_{11} - E_{22}$ è un elemento ad-nilpotente di $\mathfrak{b}_2$?
3. Trova un elemento di $\mathfrak{gl}_2$ che è ad-nilpotente ma non nilpotente.
:::
