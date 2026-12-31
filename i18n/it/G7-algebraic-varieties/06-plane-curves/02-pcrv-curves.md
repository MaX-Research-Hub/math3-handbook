---
title: Curve con molteplicità
source: content/G7-algebraic-varieties/06-plane-curves/02-pcrv-curves.md
source_hash: "6388df55"
translator: agent
reviewed_by: ""
---

## Una conica che diventa una retta

Le curve $x(x - tz) = 0$ in $\mathbb{P}^2$ sono coppie di rette per $t \ne 0$. Per $t = 0$ le due rette coincidono e l'insieme $V(x^2)$ ha dimenticato di essere una conica. Perciò non definiamo una curva come un insieme. La definiamo come un'equazione.

Scriviamo $[x : y : z]$ per i punti di $\mathbb{P}^2$ e $S = k[x, y, z]$. Il piano affine è la parte $z \ne 0$, con $(x, y) = [x : y : 1]$, e $z = 0$ è la retta all'infinito. Quindi $z$ fa la parte della variabile $x_0$ del Capitolo 2.

::: definition def:pcrv-curve (Curva algebrica piana)
Sia $d \ge 1$. Una **curva algebrica piana** di grado $d$ è una forma non nulla $F \in S_d$ a meno di un fattore costante: $F$ e $cF$ con $c \ne 0$ in $k$ sono la stessa curva. I suoi *punti* sono i punti di $V(F) \subseteq \mathbb{P}^2$. Sia $F = cF_1^{e_1} \cdots F_r^{e_r}$ con forme irriducibili $F_i$, a due a due non proporzionali. Le curve $F_i$ sono le *componenti* della curva, e $e_i$ è la *molteplicità della componente* $F_i$. Se $e_i \ge 2$, chiamiamo $F_i$ una *componente ripetuta* e anche un fattore ripetuto.
:::

::: lean def:pcrv-curve
:::

Diciamo «la curva $F$» oppure «la curva $y^2z = x^3$». Un'equazione affine $f(x, y) = 0$ con $f$ non costante rappresenta la curva data dall'omogeneizzazione $f^{\mathrm{h}}$. Nella direzione opposta $f(x, y) = F(x, y, 1)$ è la deomogeneizzazione. Perde solo i fattori $z$ di $F$ (@lem:pvar-homogenization). Una curva di grado $1$, $2$, $3$, $4$ è una retta, una conica, una cubica, una quartica.

Quando l'insieme $V(F)$ determina la curva? Per la @prop:avar-hypersurface, applicata in $\mathbb{A}^3$ al cono affine, l'ideale di $V(F)$ è
$$ I(V(F)) = (F_1F_2 \cdots F_r) . $$ {#eq:pcrv-ideal}
Quindi una curva senza fattori ripetuti è determinata dai suoi punti, e $V(F)$ ha le componenti $V(F_1), \dots, V(F_r)$. Ognuna ha dimensione $1$ (@thm:vdim-hypersurface).

::: proposition prop:pcrv-finite-singular (Pochi punti singolari) {lean="none: Mathlib has no finiteness of the common zeros of two coprime plane curves, which needs resultants or Bezout's theorem"}
Sia $F$ una curva senza fattori ripetuti. Allora $V(F)$ ha solo un numero finito di punti singolari.
:::

::: proof
I punti lisci della varietà $V(F)$ sono aperti e densi (@thm:tspc-smooth-dense). Quindi $\operatorname{Sing} V(F)$ è chiuso e non contiene nessuna delle componenti. La sua intersezione con una componente è un sottoinsieme chiuso proprio di una curva irriducibile. Un insieme così ha dimensione al più $0$ ed è finito.
:::

## Lo spazio di tutte le curve di grado d

Ci sono $\binom{d + 2}{2}$ monomi $x^iy^jz^l$ con $i + j + l = d$. I coefficienti di $F$ sono quindi le coordinate di un punto in uno spazio proiettivo di dimensione
$$ \binom{d + 2}{2} - 1 = \frac{d(d + 3)}{2} . $$ {#eq:pcrv-dimension}
Le rette formano un $\mathbb{P}^2$, le coniche un $\mathbb{P}^5$, le cubiche un $\mathbb{P}^9$.

Per esempio, supponi $\operatorname{char} k \ne 2$. Una conica è una matrice simmetrica non nulla $A$ di ordine $3$ a meno di un fattore, e per il @thm:pvar-quadrics è irriducibile esattamente quando $\det A \ne 0$. Le altre coniche formano un'ipersuperficie cubica in $\mathbb{P}^5$.

Una retta $L$ è data da una forma lineare, e la restrizione di $F$ a $L$ è una forma in due variabili di grado $d$ o $0$. Se non è $0$, ha esattamente $d$ zeri quando si conta ogni fattore lineare (@prop:pvar-line-hypersurface).

::: check chk:pcrv-curves
1. Trova le componenti e le loro molteplicità per la curva $x^2y^2z - x^2z^3$, dove $\operatorname{char} k \ne 2$. Come cambia la risposta in caratteristica $2$?
2. Qual è la dimensione dello spazio proiettivo delle curve di grado $5$?
3. Quali punti all'infinito ha la curva $x^3 + y^3 = 3xy$ per $k = \mathbb{C}$?
:::
