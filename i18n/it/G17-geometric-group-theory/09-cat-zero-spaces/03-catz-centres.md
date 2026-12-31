---
title: Centri e punti fissi
source: content/G17-geometric-group-theory/09-cat-zero-spaces/03-catz-centres.md
source_hash: "8bba5a27"
translator: agent
reviewed_by: ""
---

Se due palle dello stesso raggio contengono un insieme $Y$, allora lo contiene anche una palla più piccola centrata nel punto medio dei loro centri (@fig:catz-centre). Per la disuguaglianza CN, se $Y \subseteq B(x, r) \cap B(x', r)$ e $m$ è il punto medio di $[x, x']$, allora
$$ d(m, y)^2 \leq r^2 - \tfrac14 d(x, x')^2 \qquad \text{per ogni } y \in Y . $$ {#eq:catz-smaller-ball}

::: figure fig:catz-centre (Due circonferenze e un insieme) {fig=g17-catz-centre width=0.8}
Due circonferenze di raggio $1.5$ i cui centri $x, x'$ distano $1.8$, e un insieme $Y$ contenuto in tutte e due. $Y$ sta anche nella palla di raggio $1.2$ centrata nel punto medio $m$.
:::

::: proposition prop:catz-centre (Il centro di un insieme limitato)
Sia $X$ uno spazio CAT(0) completo, sia $Y \subseteq X$ limitato e non vuoto, e sia $r_Y$ l'estremo inferiore di tutti gli $r$ tali che $Y \subseteq B(x, r)$ per qualche $x \in X$. Esiste esattamente un punto $c_Y$ con $Y \subseteq B(c_Y, r_Y)$.
:::

::: proof
Se $Y \subseteq B(x, r) \cap B(x', r)$, allora l'@eq:catz-smaller-ball e la scelta di $r_Y$ danno $r_Y^2 \leq r^2 - \frac14 d(x, x')^2$, cioè
$$ d(x, x')^2 \leq 4(r^2 - r_Y^2) . $$
Per $r = r_Y$ questo mostra che il centro è al più uno. Ora scegli punti $x_n$ e raggi $r_n$ con $Y \subseteq B(x_n, r_n)$ e $r_n \to r_Y$. Per $k, n \geq N$ si ha $d(x_k, x_n)^2 \leq 4(\max(r_k, r_n)^2 - r_Y^2)$, che è piccolo per $N$ grande. Quindi $(x_n)$ è una successione di Cauchy. Poiché $X$ è completo, ha un limite $c_Y$, e $d(c_Y, y) = \lim d(x_n, y) \leq r_Y$ per ogni $y \in Y$.
:::

Il punto $c_Y$ è il **circocentro di un insieme limitato** $Y$, e $r_Y$ è il suo raggio circoscritto. In uno spazio iperbolico i centri sono unici solo a meno di un errore limitato (@lem:hypg-quasi-centre). Qui invece ogni simmetria di $Y$ deve fissare il centro.

::: theorem thm:catz-fixed-point (Il teorema del punto fisso)
Un gruppo $G$ agisca su uno spazio CAT(0) completo $X$, e supponi che qualche orbita $Gx$ sia limitata. Allora l'insieme dei punti fissi di tutto $G$ è non vuoto, chiuso e convesso. In particolare, ogni gruppo finito che agisce su $X$ ha un punto fisso.
:::

::: proof
Sia $Y = Gx$ e sia $c$ il suo centro. Per $g \in G$ si ha $gY = Y$, quindi $Y = gY \subseteq B(gc, r_Y)$. Per l'unicità, $gc = c$. L'insieme dei punti fissi è chiuso, poiché ogni $g$ è continuo. Se $g$ fissa $y$ e $z$, allora manda la geodetica $[y, z]$ in una geodetica da $y$ a $z$. Questa è la stessa geodetica, quindi $g$ ne fissa ogni punto.
:::

La completezza serve. Lo spazio $X$ di tutte le successioni reali con solo un numero finito di elementi diversi da $0$ ha un prodotto scalare, ma non è completo. Sia $G$ generato dalle applicazioni $g_n$ che sostituiscono l'elemento $v_n$ con $2 \cdot 2^{-n} - v_n$. L'orbita di $0$ è limitata. Un punto fisso avrebbe $v_n = 2^{-n}$ per ogni $n$, e questa successione non sta in $X$.

::: lemma lem:catz-proper (Le azioni geometriche richiedono spazi propri)
Se un gruppo $G$ agisce geometricamente su uno spazio metrico $X$, allora $X$ è proprio, quindi anche completo.
:::

::: proof
Sia $K$ un compatto con $X = \bigcup_{g \in G} gK$, e sia $B$ una palla chiusa. Una palla più grande $B'$ contiene $B$ e $K$. Se $gK \cap B \neq \emptyset$, allora $gB' \cap B' \neq \emptyset$, e questo succede solo per un numero finito di $g$. Quindi $B$ è un sottoinsieme chiuso di un'unione di un numero finito di insiemi compatti $gK$, ed è quindi compatto.
:::

::: corollary cor:catz-finite-subgroups (Sottogruppi finiti)
Un gruppo $G$ agisca geometricamente su uno spazio CAT(0) $X$. Allora $G$ ha solo un numero finito di classi di coniugio di sottogruppi finiti.
:::

::: proof
Sia $K$ un compatto con $X = \bigcup gK$, e sia $B$ una palla che contiene $K$. L'insieme $E = \{ g \in G : gB \cap B \neq \emptyset \}$ è finito. Per il @lem:catz-proper e il @thm:catz-fixed-point un sottogruppo finito $F$ fissa qualche $x \in X$. Sia $x = gy$ con $g \in G$ e $y \in K$. Allora $g^{-1}Fg$ fissa $y$, quindi $g^{-1}Fg \subseteq E$. Un insieme finito ha solo un numero finito di sottoinsiemi.
:::

## Proiezioni

Lo stesso ragionamento trova il punto di un insieme convesso più vicino a un dato punto.

::: proposition prop:catz-projection (Il punto più vicino)
Sia $X$ uno spazio CAT(0), e sia $C \subseteq X$ convesso, non vuoto e completo.

1. Per ogni $x \in X$ esiste esattamente un punto $\pi(x) \in C$ con $d(x, \pi(x)) = \inf_{y \in C} d(x, y)$.
2. Per $y \in C$ si ha $d(x, y)^2 \geq d(x, \pi(x))^2 + d(\pi(x), y)^2$.
3. $d(\pi(x), \pi(x')) \leq d(x, x')$ per ogni $x, x' \in X$.
:::

::: proof
1. Sia $\rho$ l'estremo inferiore. Se $y, y' \in C$ soddisfano $d(x, y), d(x, y') \leq r$, allora il loro punto medio sta in $C$. Quindi l'@eq:catz-cn dà $\rho^2 \leq r^2 - \frac14 d(y, y')^2$, e continui come per la @prop:catz-centre.
2. Sia $c \colon [0, L] \to C$ la geodetica da $\pi(x)$ a $y$, e sia $f(s) = d(x, c(s))^2 - s^2$. Questa funzione è convessa, e $f(s) \geq f(0) - s^2$ poiché $\pi(x)$ è il punto più vicino. Per $0 < s \leq L$ la convessità dà $\frac{f(L) - f(0)}{L} \geq \frac{f(s) - f(0)}{s} \geq -s$. Per $s \to 0$ ottieni $f(L) \geq f(0)$, che è la tesi.
3. Poni $p = \pi(x)$ e $p' = \pi(x')$. Per la parte 2, le diagonali del quadrilatero $x, p, p', x'$ soddisfano
$$ d(x, p')^2 + d(x', p)^2 \geq d(x, p)^2 + d(x', p')^2 + 2d(p, p')^2 . $$
Per l'@eq:catz-four-points il primo membro è al più $d(x, p)^2 + d(p, p')^2 + d(p', x')^2 + d(x', x)^2$. Quindi $d(p, p')^2 \leq d(x, x')^2$.
:::

Se $C$ è un sottospazio chiuso di uno spazio di Hilbert, allora il @thm:hilb-decomposition contiene le parti 1 e 2, e nella parte 2 la disuguaglianza è un'uguaglianza.

::: check chk:catz-centres
1. Trova il centro e il raggio circoscritto dei quattro vertici di un quadrato nel piano, e dei tre estremi di un tripode con gambe di lunghezza $1$, $2$ e $3$.
2. Sia $C$ una retta geodetica in un albero e $x$ un punto esterno. Descrivi $\pi(x)$. Per quali $y \in C$ la parte 2 della @prop:catz-projection è un'uguaglianza?
:::
