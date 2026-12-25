---
title: Coordinate omogenee
source: content/G2-classical-geometry/08-projective-plane/02-rpp-homogeneous.md
source_hash: "50125ac1"
translator: agent
reviewed_by: ""
---

Il modello delle rette per l'origine funziona per ogni spazio vettoriale su ogni campo. Sia $F$ un [[field|campo]] e $V$ uno [[vector-space|spazio vettoriale]] su $F$ di [[dimension|dimensione]] finita.

::: definition def:rpp-projective-space (Spazio proiettivo)
Lo **spazio proiettivo** $\mathbf{P}(V)$ è l'insieme dei sottospazi di dimensione $1$ di $V$. I suoi punti sono questi sottospazi. Le sue rette sono i sottospazi di dimensione $2$, e un punto appartiene a una retta quando è contenuto in essa. Se $V$ ha dimensione $n + 1$, allora $\mathbf{P}(V)$ ha dimensione $n$, e $\mathbf{P}^n(F)$ è $\mathbf{P}(F^{n+1})$.
:::

::: lean def:rpp-projective-space
:::

Un punto di $\mathbf{P}^2(F)$ è l'insieme dei multipli $\lambda v$ di un vettore non nullo $v = (x, y, z)$. Lo scriviamo $[x : y : z]$. Queste sono le coordinate omogenee di A1 (@def:homogeneous-coordinates), ora su un campo qualsiasi. Sono definite a meno di un fattore comune: $[x : y : z] = [\lambda x : \lambda y : \lambda z]$ per ogni $\lambda \ne 0$, e $[0 : 0 : 0]$ non è un punto. Il piano proiettivo reale $\mathbb{RP}^2$ è $\mathbf{P}^2(\mathbb{R})$, il modello della @sec:rpp-perspective.

## Le rette come punti del duale

Un sottospazio di dimensione $2$ di $F^3$ è l'insieme delle soluzioni di un'equazione $ax + by + cz = 0$, con $(a, b, c) \ne 0$. Due equazioni danno lo stesso sottospazio esattamente quando una è un multiplo dell'altra. Quindi una retta di $\mathbf{P}^2(F)$ ha anch'essa coordinate omogenee $[a : b : c]$, e il punto $[x : y : z]$ appartiene alla retta $[a : b : c]$ quando
$$ax + by + cz = 0.$$
Questa condizione è simmetrica: le rette di $\mathbf{P}^2(F)$ formano un secondo piano proiettivo, i punti del duale di $F^3$. La @sec:rpp-duality torna su questa simmetria.

Il prodotto vettoriale di A1 (@def:cross-product) è definito su ogni campo dalla stessa formula. Le sue regole nella @prop:cross-rules sono identità di polinomi, quindi valgono su ogni campo. In particolare $u \cdot (u \times v) = v \cdot (u \times v) = 0$, e $u \times v = 0$ esattamente quando $u$ e $v$ sono linearmente dipendenti. Il secondo fatto vale su ogni campo. Se $u \ne 0$, per esempio $u_1 \ne 0$, e $u \times v = 0$, allora $v = (v_1 / u_1) u$ dalle tre equazioni $u_i v_j = u_j v_i$.

::: theorem thm:rpp-join-meet (Congiungente e intersezione) {lean="none: this library has not stated it yet"}
Siano $P = [u]$ e $Q = [v]$ punti distinti di $\mathbf{P}^2(F)$. La retta per $P$ e $Q$ è $[u \times v]$. Analogamente, il punto comune a due rette distinte $[l]$ e $[m]$ è $[l \times m]$.
:::

::: proof
Poiché $P \ne Q$, i vettori $u$ e $v$ sono linearmente indipendenti, quindi $u \times v \ne 0$. È ortogonale a $u$ e a $v$, quindi la retta $[u \times v]$ contiene $P$ e $Q$. Il sottospazio generato da $u$ e $v$ ha dimensione $2$, quindi è l'unica retta per $P$ e $Q$. Il secondo enunciato è lo stesso calcolo con i ruoli scambiati: $[l \times m]$ appartiene a entrambe le rette, e due sottospazi distinti di dimensione $2$ di $F^3$ si intersecano esattamente in un sottospazio di dimensione $1$.
:::

::: example ex:rpp-join-meet (Una congiungente e un'intersezione)
La retta per $[1 : 0 : 1]$ e $[0 : 1 : 1]$ è $[1 : 0 : 1] \times [0 : 1 : 1] = [-1 : -1 : 1]$, la retta $x + y = z$. Nella carta $z = 1$ essa è $x + y = 1$. Le rette $y = 0$ e $y = z$, cioè $[0 : 1 : 0]$ e $[0 : 1 : -1]$, si intersecano in $[0 : 1 : 0] \times [0 : 1 : -1] = [-1 : 0 : 0] = [1 : 0 : 0]$. Le due rette sono parallele nella carta, e si incontrano nel punto all'infinito delle rette orizzontali.
:::

::: theorem thm:rpp-collinear-det (Punti allineati) {lean="none: this library has not stated it yet"}
Tre punti $[u]$, $[v]$, $[w]$ di $\mathbf{P}^2(F)$ sono allineati se e solo se il [[determinant|determinante]] con righe $u$, $v$, $w$ è $0$. Dualmente, tre rette $[l]$, $[m]$, $[n]$ sono concorrenti se e solo se il determinante con righe $l$, $m$, $n$ è $0$.
:::

::: proof
Il determinante è $0$ esattamente quando $u$, $v$, $w$ sono linearmente dipendenti, cioè quando appartengono a un sottospazio di dimensione $2$. Questo sottospazio è una retta che contiene i tre punti. Il secondo enunciato è il primo per il piano duale.
:::

Quando $u$ e $v$ sono indipendenti, il determinante è il prodotto triplo $(u \times v) \cdot w$, come nella @prop:triple-product. Quindi il criterio dice che $w$ appartiene alla retta $u \times v$.

## Carte affini

I punti $[x : y : z]$ con $z \ne 0$ hanno un solo rappresentante con $z = 1$. Formano una copia di $F^2$, e gli altri formano la retta $z = 0$.

::: definition def:rpp-affine-chart (Carta affine)
La **carta affine** $z \ne 0$ di $\mathbf{P}^2(F)$ è l'applicazione $F^2 \to \mathbf{P}^2(F)$, $(x, y) \mapsto [x : y : 1]$. La sua immagine è il complemento della retta $z = 0$, che è la retta all'infinito della carta. Le carte $x \ne 0$ e $y \ne 0$ sono definite nello stesso modo.
:::

::: lean def:rpp-affine-chart
:::

La carta manda la retta $ax + by + c = 0$ di $F^2$ nella retta $[a : b : c]$, che ha in più il punto $[b : -a : 0]$ sulla retta all'infinito. Le rette parallele di $F^2$ hanno $(a, b)$ proporzionali, quindi condividono questo punto. Quindi il piano $\mathbf{P}^2(F)$ è il piano esteso di $F^2$ della @def:rpp-point-at-infinity. Le tre carte coprono $\mathbf{P}^2(F)$, poiché un punto ha almeno una coordinata non nulla, quindi nessun punto di $\mathbf{P}^2(F)$ è speciale.

::: example ex:rpp-chart-change (Una conica in due carte)
Nella carta $z \ne 0$ l'iperbole $xy = 1$ ha equazione omogenea $xy = z^2$. Incontra la retta $z = 0$ dove $xy = 0$, in $[1 : 0 : 0]$ e $[0 : 1 : 0]$. Questi sono i punti all'infinito dei suoi due asintoti. Nella carta $x \ne 0$, con $x = 1$, la stessa curva è $y = z^2$, una parabola per il punto $(y, z) = (0, 0)$.
:::

::: check chk:rpp-homogeneous
1. Trova la retta per $[1 : 2 : 3]$ e $[1 : 1 : 1]$ di $\mathbf{P}^2(\mathbb{Q})$.
2. I punti $[1 : 0 : 1]$, $[2 : 1 : 3]$ e $[0 : 1 : 1]$ sono allineati?
3. Trova il punto all'infinito della retta $2x - 3y + 5 = 0$ nella carta $z \ne 0$.
:::
