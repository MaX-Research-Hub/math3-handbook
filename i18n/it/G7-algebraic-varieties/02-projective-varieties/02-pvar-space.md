---
title: Lo spazio proiettivo
source: content/G7-algebraic-varieties/02-projective-varieties/02-pvar-space.md
source_hash: "9f04546a"
translator: agent
reviewed_by: ""
---

## I punti come rette

Le rette per $0$ della Sezione 1 hanno senso in ogni dimensione e su ogni campo.

::: definition def:pvar-space (Spazio proiettivo)
Lo **spazio proiettivo di dimensione n** $\mathbb{P}^n$ su $k$ è l'insieme dei sottospazi di dimensione 1 di $k^{n + 1}$. Per $a = (a_0, \dots, a_n) \ne 0$ in $k^{n + 1}$ scriviamo $[a]$ oppure $[a_0 : \dots : a_n]$ per la retta generata da $a$. I numeri $a_0, \dots, a_n$ sono coordinate omogenee del punto $[a]$.
:::

::: lean def:pvar-space
:::

Quindi un punto ha molti vettori di coordinate. Per definizione
$$ [a] = [b] \iff b = \lambda a \text{ per qualche } \lambda \in k, \ \lambda \ne 0 , $$
e $[0 : \dots : 0]$ non è un punto. In $\mathbb{P}^2$ su $\mathbb{C}$ si ha $[2 : 4 : 1] = [4 : 8 : 2] = [1 : 2 : \tfrac12]$. Le singole coordinate non hanno significato, ma lo hanno i loro rapporti, così come l'enunciato $a_i = 0$. Lo spazio $\mathbb{P}^0$ è formato da un solo punto. Scriviamo $\mathbb{P}^n(K)$ per lo stesso insieme relativo a un altro campo $K$, per esempio $\mathbb{R}$ o un campo finito $\mathbb{F}_q$. Per $n = 1$, $2$ e $3$ scriviamo spesso $[s : t]$, $[x : y : z]$ e $[x : y : z : w]$.

## I pezzi affini standard

Fissa un indice $i$. Se $a_i \ne 0$, dividi per esso. Il punto $[a]$ ha allora esattamente un vettore di coordinate con $1$ nella posizione $i$, e gli altri $n$ elementi sono liberi.

::: definition def:pvar-piece (Pezzo affine standard)
Per $i = 0, \dots, n$ il **pezzo affine standard** $U_i$ è l'insieme dei punti $[a] \in \mathbb{P}^n$ con $a_i \ne 0$. L'applicazione
$$ \varphi_i : U_i \to \mathbb{A}^n , \qquad [a_0 : \dots : a_n] \longmapsto \left( \frac{a_0}{a_i}, \dots, \frac{a_{i - 1}}{a_i}, \frac{a_{i + 1}}{a_i}, \dots, \frac{a_n}{a_i} \right) , $$
è una biiezione. La sua inversa mette il numero $1$ nella posizione $i$.
:::

::: lean def:pvar-piece
:::

Ogni punto ha una coordinata non nulla, quindi $\mathbb{P}^n = U_0 \cup \dots \cup U_n$. Che cosa manca in un pezzo? I punti con $a_i = 0$. Sono le rette per $0$ in uno spazio di dimensione $n$, quindi formano una copia di $\mathbb{P}^{n - 1}$. Se non diciamo altro, identifichiamo $\mathbb{A}^n$ con $U_0$ mediante
$$ (a_1, \dots, a_n) \longleftrightarrow [1 : a_1 : \dots : a_n] , $$ {#eq:pvar-embedding}
e chiamiamo $H_\infty = \{ x_0 = 0 \}$ l'*iperpiano all'infinito*. Allora
$$ \mathbb{P}^n = \mathbb{A}^n \sqcup H_\infty = \mathbb{A}^n \sqcup \mathbb{A}^{n - 1} \sqcup \dots \sqcup \mathbb{A}^0 . $$ {#eq:pvar-cells}
Nel piano con le lettere $x, y, z$ seguiamo invece le figure della Sezione 1: $(x, y)$ è $[x : y : 1]$, e $z = 0$ è la retta all'infinito. Quale coordinata si mette all'infinito è una scelta, e la @fig:pvar-pieces mostra che effetto ha su una curva.

::: figure fig:pvar-pieces {fig=g7-pvar-pieces width=0.98}
La curva $x^2 = yz$ nei tre pezzi affini standard del piano. (a) Per $z = 1$ è la parabola $y = x^2$. (b) Per $y = 1$ è la parabola $z = x^2$. (c) Per $x = 1$ è l'iperbole $yz = 1$. I punti $P = [1 : 1 : 1]$ e $Q = [2 : 4 : 1]$ compaiono in tutte e tre le figure.
:::

::: example ex:pvar-pieces (Una curva in tre pezzi)
L'equazione $x^2 = yz$ resta vera se moltiplichi $x$, $y$ e $z$ per $\lambda$, poiché tutti e due i membri vengono moltiplicati per $\lambda^2$. Definisce quindi un insieme di punti di $\mathbb{P}^2$. Ora sia $k = \mathbb{C}$. Il punto $Q = [2 : 4 : 1]$ appartiene alla curva. Nel pezzo $z \ne 0$ è $(x, y) = (2, 4)$. Nel pezzo $y \ne 0$ dividiamo per $4$, e $Q$ è $(x, z) = (\tfrac12, \tfrac14)$. Nel pezzo $x \ne 0$ è $(y, z) = (2, \tfrac12)$. Il primo pezzo non contiene il punto $[0 : 1 : 0]$ della curva, che è l'origine della seconda figura. Il terzo pezzo non contiene $[0 : 1 : 0]$ e $[0 : 0 : 1]$.
:::

## Sottospazi lineari

Per un sottospazio $W$ di $k^{n + 1}$ di dimensione $r + 1$, i punti di $\mathbb{P}^n$ che appartengono a $W$ formano un *sottospazio lineare* di $\mathbb{P}^n$ di dimensione $r$. Lo indichiamo con $\mathbb{P}(W)$. È una copia di $\mathbb{P}^r$: una base di $W$ fornisce le coordinate omogenee. Per $r = 0, 1, 2$ è un punto, una retta e un piano, e per $r = n - 1$ è un iperpiano, l'insieme degli zeri di una forma lineare non nulla. L'insieme vuoto è $\mathbb{P}(0)$, di dimensione $-1$. Due punti distinti $[a]$ e $[b]$ appartengono a esattamente una retta, la retta $\mathbb{P}(\operatorname{span}(a, b))$. I suoi punti sono $[sa + tb]$ con $(s, t) \ne (0, 0)$.

::: proposition prop:pvar-linear (Intersezione di sottospazi lineari) {lean="none: Mathlib has the dimension formula for subspaces, but no linear subspaces of P^n with the projective dimension and the line through a point that meets two of them"}
Siano $L$ e $M$ sottospazi lineari di $\mathbb{P}^n$ di dimensioni $r$ e $s$.

1. Se $r + s \ge n$, allora $L \cap M$ è un sottospazio lineare di dimensione almeno $r + s - n$. In particolare non è vuoto.
2. Se $r + s = n - 1$ e $L \cap M = \emptyset$, allora per ogni punto fuori da $L \cup M$ passa esattamente una retta che incontra sia $L$ sia $M$.
:::

::: proof
L'@exr:pvar-linear dimostra la parte 2. Per la parte 1 siano $L = \mathbb{P}(V)$ e $M = \mathbb{P}(W)$. Una retta di $k^{n + 1}$ appartiene a $V$ e a $W$ esattamente quando appartiene a $V \cap W$, quindi $L \cap M = \mathbb{P}(V \cap W)$. Per la formula della dimensione (A1, @thm:dimension-of-sum),
$$ \dim(V \cap W) = \dim V + \dim W - \dim(V + W) \ge (r + 1) + (s + 1) - (n + 1) = r + s - n + 1 . $$
Quindi $L \cap M$ ha dimensione almeno $r + s - n$.
:::

Due rette in $\mathbb{P}^2$ si incontrano, poiché $1 + 1 \ge 2$. Una retta e un piano in $\mathbb{P}^3$ si incontrano, e due piani in $\mathbb{P}^3$ hanno in comune una retta. Due rette in $\mathbb{P}^3$ possono non incontrarsi, e le rette che non si incontrano sono dette *sghembe*. La parte 2 dice che per ogni punto fuori da due rette sghembe passa una sola retta che le incontra tutte e due.

::: pitfall pit:pvar-coordinates (Le coordinate non sono funzioni)
Sia $k = \mathbb{C}$. Il valore di $x$ in $[1 : 2 : 3]$ non è $1$, perché $[1 : 2 : 3] = [2 : 4 : 6]$. Il rapporto $x/z$ è una funzione sul pezzo $z \ne 0$. Un polinomio come $x + 1$ non ha insieme degli zeri nello spazio proiettivo: vale $0$ nel vettore $(-1, 0, 0)$ e non in $(1, 0, 0)$, e i due sono lo stesso punto.
:::

::: check chk:pvar-space
1. A quali pezzi affini standard di $\mathbb{P}^2$ su $\mathbb{C}$ appartiene il punto $[0 : 3 : 6]$, e quali sono le sue coordinate in essi?
2. Trova il punto comune delle rette $x + y = z$ e $x + y = 2z$ di $\mathbb{P}^2$.
3. Due piani in $\mathbb{P}^4$ si incontrano sempre. In quanti punti, almeno? Che cosa dice la @prop:pvar-linear riguardo a due piani in $\mathbb{P}^5$?
:::
