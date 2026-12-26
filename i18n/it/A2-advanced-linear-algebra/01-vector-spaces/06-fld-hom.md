---
title: Lo spazio delle applicazioni lineari
source: content/A2-advanced-linear-algebra/01-vector-spaces/06-fld-hom.md
source_hash: "3f3e4f92"
translator: agent
reviewed_by: ""
---

A1 ha studiato un'applicazione lineare alla volta. Le applicazioni lineari da $V$ a $W$ possono anche essere sommate e moltiplicate per scalari, e allora formano uno spazio tutto loro. La dualità nel Capitolo 3, gli operatori della Parte II e i tensori della Parte IV vivono tutti in spazi di questo tipo. Le applicazioni lineari sono definite su un campo qualsiasi come nella @def:linear-map: $T(u + v) = Tu + Tv$ e $T(cv) = cTv$ per tutti i vettori $u$, $v$ e scalari $c$ in $F$.

## Hom(V, W)

::: definition def:fld-hom-space (Lo spazio delle applicazioni lineari)
Siano $V$ e $W$ spazi su $F$. L'insieme $\operatorname{Hom}(V, W)$ delle applicazioni lineari da $V$ a $W$, con le operazioni
$$ (S + T)v = Sv + Tv , \qquad (cT)v = c(Tv) , $$
è lo **spazio delle applicazioni lineari** da $V$ a $W$. Scriviamo $\operatorname{End}(V)$ per $\operatorname{Hom}(V, V)$, lo spazio degli operatori su $V$.
:::

::: lean def:fld-hom-space
:::

Le somme e i multipli di applicazioni lineari sono lineari, e l'applicazione nulla $v \mapsto 0$ è lineare, quindi $\operatorname{Hom}(V, W)$ è un sottospazio dello spazio $W^V$ di tutte le funzioni da $V$ a $W$. Il nome deriva da «omomorfismo», un'applicazione che conserva le operazioni. In $\operatorname{End}(V)$ c'è anche un prodotto, la composizione $ST$, e la Parte II di questo volume riguarda proprio questo prodotto.

## Un'applicazione è libera su una base

A1 ha mostrato che un'applicazione lineare su $F^n$ è determinata dalle immagini dei vettori di una base, e che tali immagini possono essere scelte liberamente (@prop:map-from-basis). Lo stesso vale per qualsiasi base.

::: theorem thm:fld-free-on-basis (Un'applicazione lineare è libera su una base)
Sia $(v_i)_{i \in I}$ una base di $V$, e sia $(w_i)_{i \in I}$ una qualsiasi famiglia in $W$ con lo stesso insieme di indici. Esiste esattamente un'applicazione lineare $T \colon V \to W$ tale che $Tv_i = w_i$ per ogni $i$.
:::

::: proof
Ogni $v$ in $V$ è $\sum c_i v_i$ per un'unica famiglia $(c_i)$ a supporto finito. Definiamo $Tv = \sum c_i w_i$, una somma finita. Le coordinate di $u + v$ sono le somme delle coordinate di $u$ e $v$, e quelle di $cv$ sono $c$ volte quelle di $v$, quindi $T$ è lineare. Essa manda $v_i$, le cui coordinate sono 1 in posizione $i$ e 0 altrove, in $w_i$. Se $S$ è lineare con $Sv_i = w_i$ per ogni $i$, allora per linearità $Sv = \sum c_i Sv_i = \sum c_i w_i = Tv$, quindi $S = T$.
:::

::: lean thm:fld-free-on-basis
:::

In altri termini, l'applicazione $T \mapsto (Tv_i)_{i \in I}$ è un isomorfismo da $\operatorname{Hom}(V, W)$ allo spazio $W^I$ di tutte le famiglie in $W$ indicizzate da $I$. Le famiglie non devono necessariamente avere supporto finito. Questa è la fonte di un'asimmetria che si incontra nel Capitolo 3: una base di $V$ induce una base di $\operatorname{Hom}(V, F)$ solo quando $V$ è di dimensione finita.

::: example ex:fld-hom-polynomials (Applicazioni lineari sui polinomi)
Un'applicazione lineare $T \colon F[x] \to F$ è determinata dai numeri $a_k = T(x^k)$, e questi possono costituire qualsiasi successione. La successione $a_k = 1$ per ogni $k$ dà l'applicazione $p \mapsto p(1)$, il valore in 1. La successione $a_k = k$ dà $p \mapsto p'(1)$. Quindi $\operatorname{Hom}(F[x], F)$ è una copia di $F^{\mathbb{N}}$, mentre $F[x]$ è una copia di $F^{(\mathbb{N})}$, e questi spazi non sono gli stessi.
:::

## La dimensione di Hom(V, W)

In dimensione finita, le matrici di A1 danno coordinate a $\operatorname{Hom}(V, W)$. Fissa una base $v_1, \dots, v_n$ di $V$ e una base $w_1, \dots, w_m$ di $W$. La matrice di $T$ ha nella colonna $j$ le coordinate di $Tv_j$. L'applicazione che manda $T$ nella sua matrice è lineare, poiché le coordinate di $(S + T)v_j$ sono le somme delle coordinate. Per il @thm:fld-free-on-basis essa è iniettiva e suriettiva, poiché le colonne possono essere scelte liberamente. Quindi è un isomorfismo da $\operatorname{Hom}(V, W)$ a $F^{m \times n}$.

::: proposition prop:fld-dim-hom (La dimensione dello spazio delle applicazioni lineari)
Se $V$ e $W$ sono di dimensione finita, allora $\dim \operatorname{Hom}(V, W) = \dim V \cdot \dim W$. Una base è data dalle applicazioni $E_{ij}$, per $1 \le i \le m$ e $1 \le j \le n$, con $E_{ij} v_j = w_i$ e $E_{ij} v_k = 0$ per $k \neq j$.
:::

::: proof
L'isomorfismo con $F^{m \times n}$ manda $E_{ij}$ nella matrice con 1 in posizione $(i, j)$ e 0 altrove. Queste $mn$ matrici formano una base di $F^{m \times n}$: la matrice $A$ è la combinazione $\sum_{i, j} a_{ij}E_{ij}$, e questa combinazione è nulla solo quando tutti gli $a_{ij}$ sono nulli. Un isomorfismo manda una base in una base.
:::

::: lean prop:fld-dim-hom
:::

La @fig:fld-hom-grid mostra le sei applicazioni per $V = F^3$ e $W = F^2$. Su un campo finito $\mathbb{F}_q$ la proposizione conta le applicazioni lineari: ci sono $q^{mn}$ applicazioni lineari da $\mathbb{F}_q^n$ a $\mathbb{F}_q^m$, una per ogni matrice. Per esempio $\mathbb{F}_2^2$ ha $2^4 = 16$ operatori, e nell'@exr:fld-dim-hom si determina quanti di essi sono invertibili.

::: figure fig:fld-hom-grid {fig=a2-fld-hom-grid width=0.95}
La base di $\operatorname{Hom}(F^3, F^2)$. L'applicazione $E_{ij}$ manda il vettore di base $e_j$ di $F^3$ nel vettore di base $e_i$ di $F^2$ e gli altri due vettori di base in 0. La sua matrice ha un solo elemento uguale a 1. Ogni matrice $2 \times 3$ è una combinazione di queste sei.
:::

::: pitfall pit:fld-hom-infinite (La formula della dimensione non vale in dimensione infinita)
Per un $V$ di dimensione infinita la formula $\dim \operatorname{Hom}(V, W) = \dim V \cdot \dim W$ è falsa. Per l'@ex:fld-hom-polynomials, $\operatorname{Hom}(\mathbb{Q}[x], \mathbb{Q})$ è una copia di $\mathbb{Q}^{\mathbb{N}}$, che non ha una base numerabile (@prop:fld-sequences-no-countable-basis). Invece $\dim \mathbb{Q}[x] \cdot \dim \mathbb{Q}$ è numerabile.
:::

::: check chk:fld-hom
1. Quanto vale $\dim \operatorname{Hom}(\mathbb{R}^3, \mathbb{R}^4)$? Quanto vale $\dim \operatorname{End}(\mathcal{P}_2)$, dove $\mathcal{P}_2$ è lo spazio dei polinomi reali di grado al massimo 2?
2. Scrivi la matrice $\begin{bmatrix} 1 & 2 & 0 \\ 0 & -1 & 3 \end{bmatrix}$ come combinazione delle $E_{ij}$.
3. Esiste un'applicazione lineare $T$ da $\mathbb{R}^2$ a $\mathbb{R}$ tale che $T(1, 0) = 2$, $T(0, 1) = 5$ e $T(1, 1) = 6$?
:::
