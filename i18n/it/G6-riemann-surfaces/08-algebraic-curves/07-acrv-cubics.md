---
title: Cubiche lisce
source: content/G6-riemann-surfaces/08-algebraic-curves/07-acrv-cubics.md
source_hash: "e069a85c"
translator: agent
reviewed_by: ""
---

In genere $1$ una superficie compatta è un toro, una cubica piana e un gruppo abeliano.

::: proposition prop:acrv-cubic (Genere 1 e cubiche lisce) {lean="none: the proof uses the theorem that a surface of genus 1 is a torus and the cubic model from the Riemann-Roch theorem, which Mathlib does not have"}
Una superficie di Riemann compatta ha genere $1$ se e solo se è biolomorfa a una curva proiettiva piana liscia di grado $3$. In tal caso è biolomorfa a un toro $\mathbb{C}/\Lambda$.
:::

::: proof
Una superficie di genere $1$ è una cubica piana liscia per la @prop:rroc-genus-one-cubic, ed è un toro per il @thm:ajac-genus-one. Una cubica piana liscia ha genere $1$ per l'@eq:acrv-plane-genus con $d = 3$.
:::

Quindi una cubica piana liscia $C$ non ha una parametrizzazione con funzioni razionali. Un'applicazione olomorfa $\mathbb{P}^1 \to C$ di grado $n \geq 1$ darebbe $-2 = n \cdot 0 + r$ con $r \geq 0$ nell'@eq:brc-riemann-hurwitz. La cubica con un nodo nella @fig:acrv-projection ha la parametrizzazione $(s^2 - 1, s^3 - s)$, ma il suo genere è $0$.

## La legge di gruppo

Sia $C$ una cubica piana liscia. Per la @prop:acrv-plane-genus il divisore di una retta su $C$ ha grado $3$. Diciamo che una retta incontra $C$ in $P, Q, R$ se il suo divisore è $P + Q + R$. Due dei punti sono uguali se la retta è tangente. Un *flesso* è un punto $O$ tale che $3O$ è il divisore di una retta.

::: proposition prop:acrv-group-law (Tre punti su una retta) {lean="none: the proof uses the theorem of Abel and the theorem that a surface of genus 1 is a torus, which Mathlib does not have"}
Sia $C$ una cubica piana liscia, sia $O \in C$ e sia $A \colon C \to \mathbb{C}/\Lambda$ l'applicazione biolomorfa del @thm:ajac-genus-one con punto base $O$. Esiste un $s \in \mathbb{C}/\Lambda$ tale che per ogni $P, Q, R \in C$
$$ P + Q + R \text{ è il divisore di una retta} \iff A(P) + A(Q) + A(R) = s . $$ {#eq:acrv-group-law}
Si ha $s = 0$ se e solo se $O$ è un flesso. La cubica $C$ ha esattamente $9$ flessi.
:::

::: proof
Sia $H = P_0 + Q_0 + R_0$ il divisore della retta $L_0 = 0$, e sia $s = A(P_0) + A(Q_0) + A(R_0)$. Se $D = P + Q + R$ è il divisore di $L = 0$, allora $D - H = \operatorname{div}(L/L_0)$, e il @thm:ajac-abel dà $A(P) + A(Q) + A(R) = s$. Viceversa, supponi che questa equazione valga. Allora $D - H = \operatorname{div} f$ per lo stesso teorema, e $f \in L(H)$. Per la @prop:rroc-large-degree, $l(H) = 3$. Le funzioni $L/L_0$ per le forme lineari $L$ formano un sottospazio di $L(H)$ di dimensione $3$, poiché $C$ non sta su nessuna retta. Quindi $f = L/L_0$ per qualche $L$, e $D$ è il divisore della retta $L = 0$.

Un punto $P$ è un flesso se e solo se $3 A(P) = s$. Per $P = O$ questo significa $s = 0$. L'equazione $3a = s$ ha $9$ soluzioni $a$ in $\mathbb{C}/\Lambda$: da una di esse si ottengono le altre aggiungendo le classi di $\frac{1}{3} \Lambda$.
:::

Scegli un flesso $O$, e porta l'addizione di $\mathbb{C}/\Lambda$ su $C$ con $A$. Allora $O$ è l'elemento zero, e

- tre punti di $C$ hanno somma $O$ se e solo se sono i punti in cui una retta incontra $C$;
- $-P$ è il terzo punto sulla retta per $O$ e $P$;
- $P + Q = -R$, dove $R$ è il terzo punto sulla retta per $P$ e $Q$.

Per $P = O$ oppure $P = Q$ la retta è la tangente. Questa è la regola della corda e della tangente (@fig:acrv-chord). La regola è associativa, poiché lo è l'addizione in $\mathbb{C}/\Lambda$. La scelta del flesso è importante: con un'altra origine i tre punti su una retta hanno somma costante $s$, e la regola cambia (@exr:acrv-origin). Su $Y^2 Z = 4 X^3 - g_2 X Z^2 - g_3 Z^3$ il punto $(0 : 1 : 0)$ è un flesso, poiché $Z = 0$ dà $X^3 = 0$, e si ottiene la regola della @prop:divl-torus-cubic. In coordinate questo è il @thm:ell-addition.

::: figure fig:acrv-chord {fig=g6-acrv-chord width=0.95}
Addizione su una cubica e su un toro. (a) I punti reali di $y^2 = x^3 + 1$ con la retta per $P$, $Q$ e $R$. La retta verticale tratteggiata passa per $O$ all'infinito e porta $R$ a $P + Q$. (b) Il toro come parallelogramma con i lati incollati, con i punti $0, u, \dots, 5u$ per un elemento $u$ di ordine $6$. I tre punti pieni corrispondono a $P$, $Q$ e $R$, e la loro somma è $0$. Il punto vuoto corrisponde a $P + Q$.
:::

::: example ex:acrv-chord (Un sottogruppo di ordine 6)
Su $y^2 = x^3 + 1$ con $O = (0 : 1 : 0)$ sia $R = (2, 3)$. La retta $y = x + 1$ incontra la curva dove $x^3 + 1 = (x + 1)^2$, cioè $x (x + 1)(x - 2) = 0$. Quindi $(0, 1) + (-1, 0) + (2, 3) = O$. La tangente in $R$ ha pendenza $3 \cdot 4/(2 \cdot 3) = 2$. La retta $y = 2x - 1$ dà $x^3 + 1 = (2x - 1)^2$, cioè $x (x - 2)^2 = 0$. Il terzo punto è $(0, -1)$, quindi $2R = (0, 1)$. La tangente in $(0, 1)$ è $y = 1$, con $x^3 = 0$. Quindi $(0, 1)$ è un flesso, e $3 (0, 1) = O$. Il punto $(-1, 0)$ ha ordine $2$. Quindi $R$ ha ordine $6$, e i suoi multipli sono $(2, 3), (0, 1), (-1, 0), (0, -1), (2, -3), O$.
:::

::: check chk:acrv-cubics
1. Su $y^2 = x^3 + 1$ con $O = (0 : 1 : 0)$, calcola $(0, 1) + (-1, 0)$.
2. Sia $h$ di grado $3$ con radici distinte. Quali punti $P$ di $y^2 = h(x)$ soddisfano $2P = O$ con $O = (0 : 1 : 0)$?
3. Dimostra che $O = (1 : -1 : 0)$ è un flesso di $x^3 + y^3 + z^3 = 0$, e trova $-(x : y : z)$.
:::
