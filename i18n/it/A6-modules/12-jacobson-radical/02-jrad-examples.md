---
title: Esempi
source: content/A6-modules/12-jacobson-radical/02-jrad-examples.md
source_hash: "d288edc4"
translator: agent
reviewed_by: ""
---

## Ideali nil e nilpotenti

::: definition def:jrad-nil-ideal (Ideali nil e nilpotenti)
Un ideale sinistro $I$ di $R$ è un **ideale nil** quando ogni elemento di $I$ è nilpotente. È un **ideale nilpotente** quando $I^m = 0$ per un certo $m \geq 1$, dove $I^m$ è l'insieme delle somme di prodotti $x_1 \cdots x_m$ con tutti gli $x_i \in I$.
:::

::: lean def:jrad-nil-ideal
:::

Un ideale sinistro nilpotente è nil, poiché $x^m \in I^m$. Il viceversa non vale. In $R = k[x_1, x_2, \dots]/(x_1^2, x_2^3, x_3^4, \dots)$, sia $I$ l'ideale generato dagli $x_i$. Ogni elemento di $I$ è un polinomio in un numero finito di elementi nilpotenti che commutano tra loro, con termine noto $0$, quindi è nilpotente. Ma $x_n^n \neq 0$ appartiene a $I^n$, dunque $I^n \neq 0$ per ogni $n$.

::: proposition prop:jrad-nil-in-radical (Gli ideali nil stanno nel radicale)
Ogni ideale nil $I$ di $R$ sta in $J(R)$.
:::

::: proof
Sia $x \in I$ e $r \in R$. Allora $rx \in I$ è nilpotente, quindi $1 - rx$ è un elemento invertibile per la @prop:jrad-unit-criterion. Per il @thm:jrad-characterizations, $x \in J(R)$.
:::

::: lean prop:jrad-nil-in-radical
:::

In un anello commutativo gli elementi nilpotenti formano un ideale, quindi stanno in $J(R)$.

## Interi e anelli locali

**Gli interi.** Gli ideali massimali di $\mathbb{Z}$ sono i $p\mathbb{Z}$, e $\bigcap_p p\mathbb{Z} = 0$. Quindi $J(\mathbb{Z}) = 0$. Tuttavia $\mathbb{Z}$ non è semisemplice: ogni ideale $n\mathbb{Z} \neq 0$ contiene l'ideale più piccolo $2n\mathbb{Z}$, quindi $\mathbb{Z}$ non ha ideali sinistri semplici. Un anello con radicale $0$ non è necessariamente semisemplice.

**Gli anelli $\mathbb{Z}/n$.** Sia $n \geq 2$ e sia $r$ il prodotto dei primi distinti $p$ che dividono $n$. Gli ideali massimali di $\mathbb{Z}/n$ sono i $p\mathbb{Z}/n$ con $p \mid n$, quindi
$$ J(\mathbb{Z}/n) = \bigcap_{p \mid n} p\mathbb{Z}/n = r\mathbb{Z}/n . $$
Questi sono anche gli elementi nilpotenti: $x$ è nilpotente modulo $n$ esattamente quando ogni primo di $n$ divide $x$. Quindi $J(\mathbb{Z}/n) = 0$ esattamente quando $n$ non ha fattori quadrati. Per $n = 72$ si ha $r = 6$, $J^2 = (36)$, $J^3 = 0$ e $(\mathbb{Z}/72)/J \cong \mathbb{Z}/6$.

**Anelli locali.** Sia $R$ un anello locale, con $\mathfrak{m}$ l'insieme dei elementi non invertibili (@def:flen-local-ring). Per la @prop:flen-local-ideal, $\mathfrak{m}$ è l'unico ideale sinistro massimale, quindi $J(R) = \mathfrak{m}$ e $R/J(R)$ è un anello a divisione. Viceversa, sia $R/J(R)$ un anello a divisione. Allora $R \neq 0$. Ogni $u \notin J(R)$ ha immagine invertibile, quindi $u$ è un elemento invertibile per la @prop:jrad-unit-criterion. Inoltre $J(R)$ è un ideale sinistro proprio, quindi non contiene elementi invertibili. Dunque i elementi non invertibili sono esattamente $J(R)$, e una somma di due elementi non invertibili è un elemento non invertibile. Quindi $R$ è locale.

Quindi $J(k[[x]]) = (x)$, poiché una serie formale di potenze è un elemento invertibile esattamente quando il suo termine noto non è $0$. Allo stesso modo $J(\mathbb{Z}_{(p)}) = p\mathbb{Z}_{(p)}$ e $J(\mathbb{Z}/p^k) = (p)$. In $k[[x]]$ il radicale non è nil: $x^m \neq 0$ per ogni $m$.

## Matrici triangolari

Sia $T_n(k)$ l'anello delle matrici $n \times n$ triangolari superiori su un campo $k$, e $N_n$ l'insieme di quelle strettamente triangolari superiori.

::: proposition prop:jrad-triangular (Il radicale di un anello triangolare) {lean="none: the proof needs the ring of upper triangular matrices and a count of the entries of the powers of its strictly upper part, a long computation that is not in Lean yet"}
$J(T_n(k)) = N_n$. La potenza $N_n^i$ è l'insieme delle matrici $a$ con $a_{jl} = 0$ a meno che $l - j \geq i$, quindi $N_n^n = 0$ e $\dim_k N_n^i = (n - i)(n - i + 1)/2$.
:::

::: proof
L'applicazione $f : T_n(k) \to k^n$ che prende la diagonale è un omomorfismo di anelli suriettivo con nucleo $N_n$, quindi $N_n$ è un ideale bilatero. Il prodotto $ab$ con $a \in N_n^i$ e $b \in N_n$ ha elementi $(ab)_{jl} = \sum_m a_{jm} b_{ml}$, e un termine è non nullo solo se $m - j \geq i$ e $l - m \geq 1$. Quindi $ab$ è nullo a meno che $l - j \geq i + 1$. Viceversa $E_{jl} = E_{j,j+1} E_{j+1,l}$, quindi per induzione su $i$ ogni $E_{jl}$ con $l - j \geq i$ sta in $N_n^i$. Il numero degli elementi con $l - j \geq i$ è $(n - i) + (n - i - 1) + \dots + 1$. In particolare $N_n^n = 0$, quindi $N_n \subseteq J(T_n(k))$ per la @prop:jrad-nil-in-radical.

Gli ideali massimali di $k^n$ sono i nuclei delle $n$ proiezioni sulle coordinate, e la loro intersezione è $0$, quindi $J(k^n) = 0$. Per la @prop:jrad-quotient, $f(J(T_n(k))) \subseteq J(k^n) = 0$, quindi $J(T_n(k)) \subseteq \ker f = N_n$.
:::

Per $T_4(k)$ il radicale $J$ ha dimensione $6$, $J^2$ ha dimensione $3$, $J^3 = k E_{14}$ e $J^4 = 0$ (@fig:jrad-triangular). I quozienti $T_4(k)/J$, $J/J^2$, $J^2/J^3$ e $J^3$ hanno dimensioni $4$, $3$, $2$ e $1$.

::: figure fig:jrad-triangular {fig=a6-jrad-triangular width=0.95}
Le potenze del radicale $J$ di $T_4(k)$. I punti nel colore in evidenza sono gli elementi che possono essere non nulli: $6$ in $J$, $3$ in $J^2$ e $1$ in $J^3$. Ogni potenza perde la diagonale più vicina a quella principale, e $J^4 = 0$.
:::

## Algebre di gruppo dei gruppi ciclici

Sia $k$ un campo di caratteristica $p$ e sia $C_n = \langle g \rangle$. Per la @def:lmod-group-algebra, $k[C_n] \cong k[t]/(t^n - 1)$, con $t = g$. Scriviamo $n = p^a m$ con $p \nmid m$, e $q = p^a$. Poiché $(u - 1)^p = u^p - 1$ in caratteristica $p$, si ottiene $t^n - 1 = (t^m - 1)^q$.

::: proposition prop:jrad-group-algebra (Il radicale dell'algebra di un gruppo ciclico) {lean="none: the proof needs the group algebra of a cyclic group as a quotient of a polynomial ring and a factorization in characteristic p, a long argument that is not in Lean yet"}
Sia $\operatorname{char} k = p$ e $n = qm$ come sopra, e sia $h = t^m - 1$. Allora $J(k[C_n]) = (h)$, la potenza $J^i$ è $(h^i)$, e $J^i/J^{i+1}$ ha dimensione $m$ per $0 \leq i < q$. Quindi $J^q = 0$ e $J^{q-1} \neq 0$. In particolare $J(\mathbb{F}_p[C_p]) = (g - 1)$.
:::

::: proof
Sia $A = k[t]/(h^q)$ e $I = (h)$. Allora $I^i = (h^i)$, e $I^q = 0$, quindi $I \subseteq J(A)$ per la @prop:jrad-nil-in-radical. Il quoziente è $A/I \cong k[t]/(h)$. La derivata $h' = mt^{m-1}$ non è $0$, poiché $m \neq 0$ in $k$, e $\gcd(h, h') = 1$. Quindi $h$ non ha fattori ripetuti, e $k[t]/(h)$ è un prodotto di campi per il @thm:rcrt-crt. Il suo radicale è $0$, come per $k^n$ qui sopra. Per la @prop:jrad-quotient, l'immagine di $J(A)$ in $A/I$ è $0$, quindi $J(A) = I$. Infine $(h^i)/(h^q)$ ha dimensione $qm - im$, quindi ogni strato $J^i/J^{i+1}$ ha dimensione $m$.
:::

Per $\mathbb{F}_3[C_3]$ il radicale $J$ ha base $g - 1$, $(g - 1)^2$, e $J^2$ è generato da $(g - 1)^2 = 1 + g + g^2$, la somma degli elementi del gruppo. Gli strati hanno ciascuno dimensione $1$ (@fig:jrad-group-algebra). Per $\mathbb{F}_2[C_6]$ si ha $q = 2$ e $m = 3$: il radicale è $(g^3 - 1)$, con due strati di dimensione $3$.

::: figure fig:jrad-group-algebra {fig=a6-jrad-group-algebra width=0.8}
La serie del radicale di $\mathbb{F}_3[C_3]$, con $J = (g - 1)$. L'algebra ha dimensione $3$, il radicale $J$ dimensione $2$ e $J^2$, generato da $1 + g + g^2$, dimensione $1$. Ogni passo riduce la dimensione di uno, e $J^3 = 0$.
:::

::: check chk:jrad-examples
1. Trova $J(\mathbb{Z}/45)$ e il più piccolo $m$ tale che $J^m = 0$.
2. Trova le dimensioni di $J$ e $J^2$ per $T_3(k)$.
3. Trova $J(\mathbb{F}_5[C_{10}])$ e le dimensioni dei suoi strati.
:::
