---
title: Lo scoppiamento di un punto del piano
source: content/G7-algebraic-varieties/09-blowing-up/02-blw-point.md
source_hash: "ac3c1908"
translator: agent
reviewed_by: ""
---

## Coppie di un punto e una retta

Scriviamo $[u : v]$ per la retta per l'origine di $\mathbb{A}^2$ che contiene il punto $(u, v)$. Un punto $(x, y)$ sta su questa retta esattamente quando $xv = yu$.

::: definition def:blw-plane (Scoppiamento del piano)
Lo **scoppiamento di un punto**, qui dell'origine $0$ di $\mathbb{A}^2$, è l'insieme
$$ B = \{ ((x, y), [u : v]) \in \mathbb{A}^2 \times \mathbb{P}^1 : xv = yu \} $$ {#eq:blw-plane}
con il morfismo $\sigma : B \to \mathbb{A}^2$, $((x, y), [u : v]) \mapsto (x, y)$. L'insieme $E = \sigma^{-1}(0) = \{ 0 \} \times \mathbb{P}^1$ è la **curva eccezionale** dello scoppiamento.
:::

::: lean def:blw-plane
:::

Per la @prop:mrat-product, $B$ è chiuso in $\mathbb{A}^2 \times \mathbb{P}^1$. Gli insiemi aperti $u \ne 0$ e $v \ne 0$ lo ricoprono. Nel primo possiamo porre $u = 1$. Allora $y = xv$, e $x$ e $v = y/x$ sono liberi. Poni $y_1 = v$. Nel secondo, $v = 1$ e $x = yu$, e poni $x_1 = u$. Quindi $B$ è l'unione di due insiemi aperti isomorfi a $\mathbb{A}^2$ (@fig:blw-charts). Lì $\sigma$ è
$$ (x, y_1) \mapsto (x, xy_1) \qquad \text{e} \qquad (x_1, y) \mapsto (x_1y, y) . $$ {#eq:blw-charts}
La curva $E$ è la retta $x = 0$ nella prima carta e la retta $y = 0$ nella seconda. Sulla parte comune $x_1 = 1/y_1$ e $y = xy_1$.

::: figure fig:blw-charts {fig=g7-blw-charts width=0.95}
Il piano e le due carte del suo scoppiamento. La curva $E$ è la retta verticale spessa nella prima carta e quella orizzontale nella seconda. L'altra retta spessa è $y = 2x$ in ogni figura. Le rette per l'origine del piano diventano rette parallele, che incontrano $E$ in punti diversi. La prima carta esclude la retta $x = 0$, e la seconda esclude la retta $y = 0$.
:::

::: proposition prop:blw-plane (Lo scoppiamento del piano)
1. $B$ è una superficie liscia e irriducibile.
2. $\sigma$ è suriettiva, e si restringe a un isomorfismo $B \setminus E \to \mathbb{A}^2 \setminus \{ 0 \}$.
3. $E$ è isomorfa a $\mathbb{P}^1$, e $B$ è la chiusura di $B \setminus E$ in $\mathbb{A}^2 \times \mathbb{P}^1$.
:::

::: proof
Le due carte sono isomorfe a $\mathbb{A}^2$, quindi $B$ è liscia di dimensione $2$. Sono insiemi aperti irriducibili con punti in comune, e quindi la loro unione $B$ è irriducibile. Se $(x, y) \ne 0$, allora $[x : y]$ è l'unico $[u : v]$ con $xv = yu$. L'inversa di $\sigma$ su $\mathbb{A}^2 \setminus \{ 0 \}$ è il morfismo $q \mapsto (q, [x(q) : y(q)])$. Questo dimostra la parte 2, poiché $\sigma(E) = \{ 0 \}$. Un sottoinsieme aperto non vuoto dello spazio irriducibile $B$ è denso in $B$, e $B$ è chiuso.
:::

::: lean prop:blw-plane
:::

Su $\mathbb{R}$ possiamo disegnare $B$. Fai ruotare una retta attorno all'origine di un piano orizzontale, facendola intanto salire. Le rette descrivono una superficie attorta (@fig:blw-surface). Dopo mezzo giro la retta torna la stessa, quindi il bordo superiore e quello inferiore della figura devono essere incollati. Vicino a $E$ si ottiene un nastro di Möbius.

::: figure fig:blw-surface {fig=g7-blw-surface width=0.62}
Lo scoppiamento reale del piano in un punto. Ogni retta per il punto è disegnata all'altezza che corrisponde alla sua direzione. L'asse verticale è $E$. La retta più alta e la retta più bassa sono la stessa retta dello scoppiamento.
:::

## Un punto di una varietà

Le coppie in $B$ con $q \ne 0$ sono il grafico dell'applicazione $q \mapsto [x(q) : y(q)]$, la proiezione dall'origine. Questo funziona per ogni varietà.

::: definition def:blw-variety (Scoppiamento di una varietà in un punto) {lean="none: Mathlib has no projection from a point and no products of quasi-projective varieties, so the scoppiamenti of a variety at a point has no statement there"}
Sia $X \subseteq \mathbb{P}^n$ una varietà quasi-proiettiva, $p \in X$, e $\pi_p$ la proiezione da $p$ (@def:vdim-projection). Lo *scoppiamento di $X$ in $p$* è la chiusura $\widetilde{X}$ del grafico
$$ \{ (q, \pi_p(q)) : q \in X, \ q \ne p \} \subseteq X \times \mathbb{P}^{n - 1} $$
in $X \times \mathbb{P}^{n - 1}$, con la prima proiezione $\sigma : \widetilde{X} \to X$. L'insieme $E = \sigma^{-1}(p)$ è l'*insieme eccezionale*, ed è la curva eccezionale se è una curva.
:::

Un'altra base delle forme lineari che si annullano in $p$ cambia solo le coordinate di $\mathbb{P}^{n - 1}$. Il grafico è chiuso in $(X \setminus \{ p \}) \times \mathbb{P}^{n - 1}$ (@prop:mrat-graph). Quindi è $\widetilde{X} \setminus E$, e
$$ \sigma : \widetilde{X} \setminus E \to X \setminus \{ p \} \quad \text{è un isomorfismo.} $$ {#eq:blw-outside}
Se $X$ è proiettiva, allora $\widetilde{X}$ è proiettiva, come sottoinsieme chiuso di $X \times \mathbb{P}^{n - 1}$ (@prop:mrat-segre). Se $X$ è irriducibile e non è un punto, allora $\widetilde{X}$ è irriducibile della stessa dimensione. Per un insieme aperto $U \subseteq X$ con $p \in U$ lo scoppiamento di $U$ è $\sigma^{-1}(U)$. Sia $p$ l'origine di una carta affine $\mathbb{A}^n$ con coordinate $x_1, \dots, x_n$. Allora $\pi_p(q) = [x_1(q) : \dots : x_n(q)]$, e per $X = \mathbb{A}^2$ si ottiene di nuovo $B$.

La definizione usa l'embedding di $X$. Su una superficie liscia contano solo due funzioni, e ogni scelta di parametri locali dà lo stesso risultato.

::: proposition prop:blw-local (Scoppiamento di un punto liscio di una superficie) {lean="none: Mathlib has no local parameters at a point of a variety as regular functions, so the local form of the scoppiamenti has no statement there"}
Sia $X$ una varietà quasi-proiettiva e $p$ un punto liscio di $X$ con $\dim_p X = 2$. Siano $s, t$ parametri locali in $p$. Allora $p$ ha un intorno aperto $U$ su cui $s$ e $t$ sono regolari, con $p$ come unico zero comune, e con un isomorfismo su $U$
$$ \sigma^{-1}(U) \;\cong\; U_{s, t} = \{ (q, [a : b]) \in U \times \mathbb{P}^1 : s(q)\,b = t(q)\,a \} . $$ {#eq:blw-local}
Quindi $E$ è isomorfa a $\mathbb{P}^1$. Tutti i punti di $E$ sono lisci su $\widetilde{X}$. Nel punto $(p, [1 : c])$ le funzioni $s$ e $t/s - c$ sono parametri locali, e lì $E$ ha l'equazione $s = 0$.
:::

::: proof
Siano $x_1, \dots, x_n$ coordinate affini con $p$ come origine. Sia gli $x_i$ sia $s, t$ generano l'ideale $\mathfrak{m}_p$. Quindi esistono funzioni con
$$ x_i = a_is + b_it , \qquad s = \sum_i c_ix_i , \qquad t = \sum_i d_ix_i $$
su un intorno aperto affine $U$ di $p$. Sia $A$ la matrice con righe $(a_i, b_i)$, e sia $D$ la matrice con righe $(c_i)$ e $(d_i)$. Sostituisci le prime equazioni nelle ultime due. Poiché $s$ e $t$ sono indipendenti modulo $\mathfrak{m}_p^2$, la matrice $D(p)A(p)$ è la matrice identità. Quindi $A(p)$ ha rango $2$. Ristringiamo $U$ in modo che $A(q)$ abbia rango $2$ per ogni $q \in U$ e $U$ sia irriducibile (@prop:tspc-one-component). Se $s(q) = t(q) = 0$, allora tutti gli $x_i(q)$ sono $0$, quindi $q = p$.

*La chiusura.* L'insieme $U_{s, t}$ è chiuso in $U \times \mathbb{P}^1$. In ognuna delle due carte di $\mathbb{P}^1$ è dato da un'equazione in una varietà irriducibile di dimensione $3$. Quindi tutte le sue componenti hanno dimensione almeno $2$ (@cor:vdim-many-equations). La parte $\{ p \} \times \mathbb{P}^1$ ha dimensione $1$ e non contiene nessuna componente. Quindi $U_{s, t}$ è la chiusura della sua parte sopra $U \setminus \{ p \}$, dove $[a : b] = [s(q) : t(q)]$.

*L'isomorfismo.* Considera le applicazioni
$$ (q, w) \mapsto (q, A(q)w) , \qquad (q, v) \mapsto (q, D(q)v) $$
per vettori colonna $w$ di lunghezza $2$ e $v$ di lunghezza $n$, a meno dei fattori. La prima è un morfismo su $U_{s, t}$, poiché $A(q)$ ha rango $2$. Per $q \ne p$ manda il vettore $(s, t)$ in $(x_1, \dots, x_n)$. Per la parte sulla chiusura manda $U_{s, t}$ in $\sigma^{-1}(U)$. Il vettore $v = (x_1, \dots, x_n)(q)$ soddisfa $v = A(q)D(q)v$. Questa è una condizione chiusa in $(q, v)$, quindi vale anche su $\sigma^{-1}(U)$. Quindi lì $D(q)v \ne 0$, e la seconda applicazione è un morfismo da $\sigma^{-1}(U)$ a $U_{s, t}$, di nuovo per chiusura. Le due applicazioni sono inverse l'una dell'altra su $U \setminus \{ p \}$, e quindi dappertutto (@prop:mrat-graph).

*Punti lisci.* Sia $e = (p, [1 : c])$. Nella carta $a = 1$ l'insieme $U_{s, t}$ è $\{ (q, b) : t(q) = b\,s(q) \} \subseteq U \times \mathbb{A}^1$. Le funzioni $s$, $t$ e $b - c$ generano l'ideale massimale dell'anello locale in $e$, e $t = bs$. Quindi $s$ e $b - c$ lo generano. Ogni componente per $e$ ha dimensione almeno $2$, quindi $e$ è un punto liscio con questi parametri locali. Su $E$ si ha $s = 0$. Viceversa $s = 0$ dà $t = 0$ e $q = p$. Per $e = (p, [0 : 1])$ scambia $s$ e $t$.
:::

Quindi vicino a $E$ lo scoppiamento assomiglia allo scoppiamento del piano, con $s$ e $t$ al posto di $x$ e $y$. Un isomorfismo di superfici vicino a $p$ induce un isomorfismo degli scoppiamenti vicino a $E$. Chiamiamo un punto di $E$ una *direzione* in $p$.

::: corollary cor:blw-smooth-surface (Gli scoppiamenti si possono ripetere) {lean="none: Mathlib has no scoppiamenti of a variety and no smooth projective surfaces, so this corollary has no statement there"}
Sia $X$ una superficie liscia, irriducibile e proiettiva, e $p \in X$. Allora $\widetilde{X}$ è una superficie liscia, irriducibile e proiettiva. Se ogni punto di $X$ ha un intorno isomorfo a un sottoinsieme aperto di $\mathbb{A}^2$, allora $\widetilde{X}$ ha questa proprietà.
:::

::: proof
La prima affermazione segue dall'@eq:blw-outside insieme alla @prop:blw-local. Per la seconda affermazione sia $U$ un intorno di $p$ con un isomorfismo a un sottoinsieme aperto di $\mathbb{A}^2$ che manda $p$ in $0$. Allora $\sigma^{-1}(U)$ è isomorfo a un sottoinsieme aperto di $B$, e le due carte di $B$ sono piani. Fuori da $E$ non cambia niente.
:::

Ogni punto di $\mathbb{P}^2$ appartiene a un piano affine. Quindi dopo un numero qualsiasi di scoppiamenti possiamo ancora lavorare con due coordinate e con polinomi vicino a ogni punto.

::: check chk:blw-point
1. Quale punto di $E$ non è nella prima carta di $B$, e a quale retta del piano corrisponde?
2. Sia $p$ un punto liscio di una curva $X$. Dimostra che $\sigma : \widetilde{X} \to X$ è biiettiva.
3. Sia $X = V(xy, xz) \subseteq \mathbb{A}^3$ e $p = 0$. Qual è l'insieme $E$?
:::
