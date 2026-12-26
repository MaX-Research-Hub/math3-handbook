---
title: L'algebra tensoriale
source: content/A6-modules/08-tensor-algebras/01-talg-tensor-algebra.md
source_hash: "20fc1895"
translator: agent
reviewed_by: ""
---

## Potenze tensoriali

In questo capitolo $R$ è un anello commutativo e un modulo è un $R$-modulo. Un'applicazione $f: M^k \to N$ è $k$-lineare quando è lineare in ciascuna variabile. La potenza tensoriale $T^k(M) = M \otimes \dots \otimes M$, con $k$ fattori, è costruita come nella @def:tnsm-tensor-product, a partire dal modulo libero su $M^k$. Ogni applicazione $k$-lineare $f$ determina esattamente un'applicazione lineare $L: T^k(M) \to N$ con $L(x_1 \otimes \dots \otimes x_k) = f(x_1, \dots, x_k)$. Poniamo $T^0(M) = R$ e $T^1(M) = M$. I tensori puri $x_1 \otimes \dots \otimes x_k$ generano $T^k(M)$.

::: lemma lem:talg-words (Potenze tensoriali di un modulo libero)
Sia $M$ libero con base $e_1, \dots, e_n$. Allora $T^k(M)$ è libero e gli $n^k$ tensori $e_{i_1} \otimes \dots \otimes e_{i_k}$, uno per ogni successione $(i_1, \dots, i_k)$ di numeri in $\{1, \dots, n\}$, ne formano una base.
:::

::: proof
Sviluppando per $k$-linearità si vede che questi tensori generano. Per una successione $w = (i_1, \dots, i_k)$, sia $x_{j,i}$ la coordinata $i$ di $x_j$. Il prodotto $x_{1,i_1} \cdots x_{k,i_k}$ è $k$-lineare. Determina quindi una forma lineare $L_w$ su $T^k(M)$ che vale $1$ sul tensore di $w$ e $0$ sugli altri. Applicando ciascuna $L_w$ a una relazione di dipendenza lineare si vede che i suoi coefficienti sono $0$.
:::

::: lean lem:talg-words
:::

Per $M = R^2$ con base $x, y$, leggiamo la base $x \otimes x$, $x \otimes y$, $y \otimes x$, $y \otimes y$ di $T^2(R^2)$ come le parole $xx$, $xy$, $yx$, $yy$.

## L'algebra di tutte le potenze tensoriali

::: definition def:talg-tensor-algebra (Algebra tensoriale)
Sia $M$ un modulo. L'**algebra tensoriale** di $M$ è la somma diretta
$$ T(M) = \bigoplus_{k \geq 0} T^k(M) = R \oplus M \oplus (M \otimes M) \oplus \dots , $$
con il prodotto che scrive un tensore dopo l'altro:
$$ (x_1 \otimes \dots \otimes x_p) \cdot (y_1 \otimes \dots \otimes y_q) = x_1 \otimes \dots \otimes x_p \otimes y_1 \otimes \dots \otimes y_q . $$ {#eq:talg-concatenate}
Gli elementi di $T^k(M)$ sono omogenei di grado $k$.
:::

::: lean def:talg-tensor-algebra
:::

Il membro destro dell'@eq:talg-concatenate è $p$-lineare negli $x_i$ e $q$-lineare negli $y_j$, quindi la proprietà universale determina un prodotto bilineare $T^p(M) \times T^q(M) \to T^{p+q}(M)$. Sui tensori puri $(uv)w$ e $u(vw)$ danno lo stesso tensore, quindi il prodotto è associativo, con identità $1 \in R$. Dunque $T(M)$ è un'$R$-algebra (@def:tnsm-algebra). Per $M = R$, $T(R) = R[x]$. Per $M = R^2$, $xy \neq yx$, quindi $T(R^2)$ non è commutativa.

## Algebre libere

Le parole fatte di lettere hanno senso per ogni insieme di lettere.

::: definition def:talg-free-algebra (Algebra libera)
Sia $X$ un insieme. L'**algebra libera** $R\langle X \rangle$ è l'$R$-modulo libero che ha per base tutte le parole $x_1 x_2 \cdots x_k$ in lettere $x_i \in X$, con $k \geq 0$. La parola vuota è $1$. Il prodotto di due parole le scrive una dopo l'altra, e si estende a $R\langle X \rangle$ per bilinearità. Per $X = \{x_1, \dots, x_n\}$ scriviamo $R\langle x_1, \dots, x_n \rangle$.
:::

::: lean def:talg-free-algebra
:::

Per il @lem:talg-words, l'applicazione $e_{i_1} \otimes \dots \otimes e_{i_k} \mapsto x_{i_1} \cdots x_{i_k}$ è un isomorfismo di algebre $T(R^n) \to R\langle x_1, \dots, x_n \rangle$ (@fig:talg-words).

::: figure fig:talg-words {fig=a6-talg-words width=0.9}
Le parole in $x$ e $y$ come un albero: ogni parola $w$ ha come figli $wx$ e $wy$. Il percorso verso $xyx$ è evidenziato.
:::

## La proprietà universale

::: theorem thm:talg-universal (La proprietà universale dell'algebra tensoriale)
Sia $M$ un modulo, $A$ un'$R$-algebra e $f: M \to A$ un'applicazione lineare. Esiste esattamente un omomorfismo di $R$-algebre $F: T(M) \to A$ tale che $F(x) = f(x)$ per ogni $x \in M$. Questo omomorfismo è
$$ F(x_1 \otimes \dots \otimes x_k) = f(x_1) f(x_2) \cdots f(x_k) . $$
:::

::: proof
Il prodotto $f(x_1) \cdots f(x_k)$ è $k$-lineare, quindi determina un'applicazione lineare $F_k: T^k(M) \to A$. Poniamo $F_0(r) = r \cdot 1$ e $F = \sum_k F_k$. Sui tensori puri $F(uv) = F(u)F(v)$, poiché entrambi i membri sono lo stesso prodotto di valori di $f$. Entrambi i membri sono bilineari, quindi ciò vale per tutti gli $u, v$. Unicità: $M$ genera $T(M)$ come algebra, poiché $x_1 \otimes \dots \otimes x_k = x_1 \cdots x_k$.
:::

::: lean thm:talg-universal
:::

Possiamo quindi mandare le lettere di un'algebra libera in elementi qualsiasi di un'$R$-algebra, anche non commutativa. È l'analogo della @prop:pring-universal.

::: example ex:talg-matrix-units (Due lettere come matrici)
Mandiamo $x$ in $E_{12}$ e $y$ in $E_{21}$, elementi di $M_2(\mathbb{Z})$. Questo determina $F: \mathbb{Z}\langle x, y \rangle \to M_2(\mathbb{Z})$ con $F(xy) = E_{11}$, $F(yx) = E_{22}$ e $F(xyx) = E_{12}$. I valori $F(xy)$, $F(x)$, $F(y)$, $F(yx)$ sono le matrici elementari, quindi $F$ è suriettiva. Non è iniettiva, poiché $F(x^2) = 0$.
:::

::: check chk:talg-tensor-algebra
1. Sviluppa $(x + y)^2$ e $(x + y)^3$ in $\mathbb{Z}\langle x, y \rangle$. Quante parole compaiono in $(x + y)^3$?
2. Trova i ranghi di $T^3(\mathbb{Z}^3)$ e di $T^0(\mathbb{Z}^3) \oplus \dots \oplus T^3(\mathbb{Z}^3)$.
3. Nell'@ex:talg-matrix-units, trova $F(yxy)$ e $F((xy)^5)$.
:::
