---
title: La forma di Lorentz
source: content/G2-classical-geometry/10-hyperboloid/01-hyb-lorentz.md
source_hash: "124d49de"
translator: agent
reviewed_by: ""
---

Il prodotto scalare di $\mathbb{R}^3$ è positivo su ogni vettore non nullo. In questa sezione cambiamo il segno dell'ultimo termine. La nuova forma assume anche valori negativi, e la disuguaglianza di Cauchy-Schwarz si capovolge.

::: definition def:hyb-lorentz-form (Forma di Lorentz)
La **forma di Lorentz** su $\mathbb{R}^3$ è
$$\langle x, y \rangle = x_1 y_1 + x_2 y_2 - x_3 y_3 = x^{\mathsf{T}} J y, \qquad J = \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & -1 \end{pmatrix}.$$
:::

::: lean def:hyb-lorentz-form
:::

Nei Capitoli 10-12 le parentesi $\langle x, y \rangle$ indicano la forma di Lorentz, mentre $x \cdot y$ è il prodotto scalare. La forma è simmetrica e bilineare (@def:form-bilinear). La sua matrice $J$ è invertibile, quindi la forma è non degenere (@def:form-nondegenerate), e la sua segnatura è $(2, 1)$ (@def:form-signature). Per la legge d'inerzia di Sylvester (@thm:form-sylvester), ogni forma di segnatura $(2, 1)$ su $\mathbb{R}^3$ ha matrice $J$ in una base opportuna. Quindi una sola forma copre tutti i casi. Osserva che $J^2 = I$ e $\langle J a, x \rangle = a \cdot x$.

## Tre tipi di vettori

::: definition def:hyb-timelike (Vettori di tipo tempo, di tipo spazio e di tipo luce)
Sia $x \ne 0$ un vettore di $\mathbb{R}^3$. È un **vettore di tipo tempo** quando $\langle x, x \rangle < 0$, un **vettore di tipo spazio** quando $\langle x, x \rangle > 0$ e un **vettore di tipo luce** quando $\langle x, x \rangle = 0$.
:::

::: lean def:hyb-timelike
:::

::: definition def:hyb-light-cone (Cono di luce)
Il **cono di luce** è l'insieme dei vettori $x$ con $\langle x, x \rangle = 0$, cioè $x_1^2 + x_2^2 = x_3^2$.
:::

::: lean def:hyb-light-cone
:::

Poniamo $x' = (x_1, x_2)$. Un vettore è di tipo tempo quando $|x'| < |x_3|$, all'interno del doppio cono della @fig:hyb-light-cone, ed è di tipo spazio quando $|x'| > |x_3|$, all'esterno. I nomi vengono dalla fisica. Nel 1908 Hermann Minkowski unì lo spazio e il tempo in un unico spazio con una forma di questo tipo, con $x_3$ come tempo [@minkowski1909]. La luce che parte da $0$ si propaga lungo il cono, e un corpo più lento si muove al suo interno.

::: figure fig:hyb-light-cone {fig=g2-hyb-light-cone width=0.62}
Il piano $x_2 = 0$. Il cono di luce lo interseca nelle due rette tratteggiate, e la regione colorata contiene i vettori di tipo tempo con $x_3 > 0$. Il ramo superiore, che passa per $e_3 = (0, 0, 1)$, fa parte della falda $\mathbf{H}^2$ della @sec:hyb-model.
:::

Il complemento ortogonale di $x$ è $x^{\perp} = \{ y : \langle x, y \rangle = 0 \}$. Per $x \ne 0$ è un piano che passa per $0$. A differenza del prodotto scalare, $x$ appartiene a $x^{\perp}$ quando $x$ è di tipo luce.

::: lemma lem:hyb-complement (Il complemento ortogonale di un vettore di tipo tempo)
Sia $x$ di tipo tempo. Allora $\langle y, y \rangle > 0$ per ogni $y$ non nullo in $x^{\perp}$, e ogni vettore $v$ è della forma $a x + z$ per un unico numero $a$ e un unico $z$ in $x^{\perp}$.
:::

::: proof
Sia $y \ne 0$ in $x^{\perp}$, quindi $x' \cdot y' = x_3 y_3$. Se $y_3 = 0$, allora $\langle y, y \rangle = |y'|^2 > 0$. Altrimenti la disuguaglianza di Cauchy-Schwarz in $\mathbb{R}^2$ dà
$$|x_3| \, |y_3| = |x' \cdot y'| \le |x'| \, |y'| < |x_3| \, |y'|.$$
Quindi $|y_3| < |y'|$ e $\langle y, y \rangle > 0$. Per la seconda affermazione, $a = \langle v, x \rangle / \langle x, x \rangle$ e $z = v - a x$ sono l'unica scelta possibile.
:::

::: lean lem:hyb-complement
:::

Quindi sul piano $x^{\perp}$ la forma di Lorentz è un prodotto scalare, con lunghezze e angoli. È per questo che gli angoli hanno senso nel piano iperbolico.

## La disuguaglianza invertita

::: theorem thm:hyb-reverse-cauchy-schwarz (Disuguaglianza di Cauchy-Schwarz invertita) {lean="none: this library has not stated it yet"}
Sia $x$ di tipo tempo e $y$ un vettore qualsiasi.

1. $\langle x, y \rangle^2 \ge \langle x, x \rangle \langle y, y \rangle$, con uguaglianza esattamente quando $y$ è un multiplo di $x$.
2. Se anche $y$ è di tipo tempo, allora $\langle x, y \rangle < 0$ quando $x_3$ e $y_3$ hanno lo stesso segno, e $\langle x, y \rangle > 0$ quando hanno segno opposto.
:::

::: proof
Per la prima parte, scriviamo $y = a x + z$ con $z$ in $x^{\perp}$, per il @lem:hyb-complement. Allora
$$\langle x, y \rangle^2 - \langle x, x \rangle \langle y, y \rangle = a^2 \langle x, x \rangle^2 - \langle x, x \rangle (a^2 \langle x, x \rangle + \langle z, z \rangle) = -\langle x, x \rangle \langle z, z \rangle,$$
che è positivo a meno che $z = 0$. Per la seconda parte, $|x' \cdot y'| \le |x'| \, |y'| < |x_3 y_3|$, quindi $\langle x, y \rangle = x' \cdot y' - x_3 y_3$ ha il segno di $-x_3 y_3$.
:::

Per i vettori di tipo spazio $(1, 0, 0)$ e $(0, 1, 0)$ il punto 1 non vale, poiché $0 < 1$.

::: check chk:hyb-lorentz
1. Classifica i vettori $(1, 1, 2)$, $(3, 4, 5)$ e $(2, 0, 1)$ come di tipo tempo, di tipo spazio o di tipo luce.
2. Verifica il punto 1 del @thm:hyb-reverse-cauchy-schwarz per $x = (0, 0, 1)$ e $y = (1, 1, 2)$.
3. Trova un vettore non nullo in $e_3^{\perp}$. Di quale tipo è e perché il @lem:hyb-complement lo prevede?
:::
