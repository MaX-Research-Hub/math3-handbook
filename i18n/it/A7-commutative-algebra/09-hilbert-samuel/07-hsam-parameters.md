---
title: I sistemi di parametri
source: content/A7-commutative-algebra/09-hilbert-samuel/07-hsam-parameters.md
source_hash: "0e1743f9"
translator: agent
reviewed_by: ""
---

Per il teorema della dimensione, un anello locale noetheriano di dimensione $d$ ha un ideale di definizione con $d$ generatori, e nessuno con meno generatori. Questi generatori fanno la parte delle coordinate.

::: definition def:hsam-parameters (Sistema di parametri)
Sia $(A, \mathfrak{m}, k)$ un anello locale noetheriano di dimensione $d$. Un **sistema di parametri** di $A$ è una successione di $d$ elementi $x_1, \dots, x_d \in \mathfrak{m}$ che generano un ideale di definizione di $A$.
:::

::: lean def:hsam-parameters
:::

Non è necessario che questi elementi generino $\mathfrak{m}$. Devono individuare il punto chiuso, quindi $A/(x_1, \dots, x_d)$ deve avere lunghezza finita. Se $d = 0$, la successione vuota è l'unico sistema di parametri. In $k[x_1, \dots, x_r]_{(x_1, \dots, x_r)}$ le variabili formano un sistema di parametri, e lo formano anche le potenze $x_1^{a_1}, \dots, x_r^{a_r}$ con $a_i \ge 1$.

::: proposition prop:hsam-parameters-exist (Esistenza e prolungamento dei parametri)
Sia $(A, \mathfrak{m}, k)$ un anello locale noetheriano di dimensione $d$.

1. $A$ ha un sistema di parametri.
2. Per ogni scelta di $x_1, \dots, x_i \in \mathfrak{m}$ si ha $\dim A/(x_1, \dots, x_i) \ge d - i$.
3. Gli elementi $x_1, \dots, x_i \in \mathfrak{m}$ con $i \le d$ sono l'inizio di un sistema di parametri esattamente quando $\dim A/(x_1, \dots, x_i) = d - i$.
:::

::: proof
1. Questa è l'uguaglianza $\delta(A) = \dim A$ del @thm:hsam-dimension.
2. Applichiamo il punto 1 della @prop:hsam-hypersurface $i$ volte.
3. Poniamo $B = A/(x_1, \dots, x_i)$. Sia $x_1, \dots, x_d$ un sistema di parametri. Allora, dividendo $B$ per $d - i$ elementi, si ottiene un anello di dimensione $0$, per cui il punto 2 applicato a $B$ dà $0 \ge \dim B - (d - i)$. Con il punto 2 applicato ad $A$, si ha $\dim B = d - i$. Viceversa, supponiamo $\dim B = d - i$. Per il punto 1 applicato a $B$ esistono $x_{i + 1}, \dots, x_d \in \mathfrak{m}$ le cui immagini formano un sistema di parametri di $B$. Quindi $A/(x_1, \dots, x_d)$ ha lunghezza finita, e dunque $x_1, \dots, x_d$ è un sistema di parametri di $A$.
:::

::: lean prop:hsam-parameters-exist
:::

Per il punto 3 e la @prop:hsam-hypersurface, un elemento $f \in \mathfrak{m}$ che non è divisore dello zero è il primo elemento di un sistema di parametri.

## Due coppie sul cono

Sia $A$ l'anello locale del cono $xz = y^2$ nell'origine, quindi $\dim A = 2$.

La coppia $(x, z)$ è un sistema di parametri. Il quoziente $A/(x, z)$ è $k[y]/(y^2)$, di lunghezza $2$. In altre parole, da $y^2 = xz$ segue $\mathfrak{m}^2 \subseteq (x, z)$.

La coppia $(x, y)$ non è un sistema di parametri. Il quoziente $A/(x, y)$ è $k[z]_{(z)}$, di dimensione $1$. Geometricamente, il piano $x = 0$ tocca il cono lungo la retta $x = y = 0$, su cui $y$ si annulla già, quindi la seconda equazione non toglie nulla. Il piano $z = 0$ incontra quella retta solo nel vertice (@fig:hsam-parameters).

::: figure fig:hsam-parameters {fig=a7-hsam-parameters width=0.55}
Il cono $xz = y^2$ con le due rette lungo cui lo toccano i piani $x = 0$ e $z = 0$. Le rette si incontrano nel vertice. Le equazioni $x = z = 0$ lasciano l'anello $k[y]/(y^2)$ di lunghezza $2$, un punto «spesso», indicato dal cerchio intorno al vertice.
:::

::: check chk:hsam-parameters
1. Per quali $a, b \ge 1$ la coppia $(x^a, z^b)$ è un sistema di parametri del cono nell'origine?
2. Quali tra $x$, $y$ e $y - x$ sono sistemi di parametri del nodo nell'origine?
3. Trova un sistema di parametri dell'anello locale di $k[x, y, z]/(xy, xz)$ nell'origine.
:::
