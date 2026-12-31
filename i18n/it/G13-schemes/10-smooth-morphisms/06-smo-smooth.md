---
title: Morfismi lisci
source: content/G13-schemes/10-smooth-morphisms/06-smo-smooth.md
source_hash: "507d95eb"
translator: agent
reviewed_by: ""
---

## La forma standard

Sia $f = (f_1, \dots, f_r)$ un insieme di $r$ funzioni di $n$ variabili. In analisi l'insieme $f = c$ è una varietà di dimensione $n - r$ dove la matrice delle derivate ha rango $r$. Trasformiamo ciò in una definizione. La matrice ha rango $r$ se un suo minore $r \times r$ non è $0$. Ordiniamo le variabili in modo che questo minore sia il primo.

::: definition def:smo-smooth (Morfismo liscio)
Un'algèbra $B$ su $A$ è *standard liscia* se è isomorfa a
$$ A[x_1, \dots, x_n]/(f_1, \dots, f_r) \quad\text{con}\quad 0 \le r \le n \quad\text{e}\quad \det\Bigl(\frac{\partial f_i}{\partial x_j}\Bigr)_{1 \le i, j \le r} \in B^\times . $$ {#eq:smo-standard}
Un morfismo $f : X \to S$ di schemi è *liscio* in $x \in X$ se esistono aperti affini $U = \operatorname{Spec} B \ni x$ e $V = \operatorname{Spec} A$ con $f(U) \subseteq V$ tali che $B$ sia standard liscia su $A$. Il numero $n - r$ è la **dimensione relativa** di $f$ in $x$. È un **morfismo liscio di schemi** se è liscio in ogni punto, ed è *liscio di dimensione relativa $d$* se inoltre $n - r = d$ in ogni punto.
:::

::: lean def:smo-smooth
:::

L'insieme dei punti in cui $f$ è liscio è aperto. La proposizione seguente mostra che $n - r$ non dipende dalla presentazione. La definizione in [@grothendieck1967] è diversa: $f$ è localmente di presentazione finita e ha la proprietà di sollevamento della @sec:smo-lifting. Una forma equivalente là è «piatto, localmente di presentazione finita, con fibre geometricamente regolari». Che i morfismi lisci siano piatti è il @thm:flm-smooth nel Capitolo 11, e non lo usiamo prima.

::: proposition prop:smo-locally-free (Differenziali di un morfismo liscio)
1. Sia $B$ standard liscia su $A$ come nell'@eq:smo-standard. Allora $\Omega_{B/A}$ è libera con base $dx_{r + 1}, \dots, dx_n$. Quindi se $f : X \to S$ è liscio in $x$, allora $\Omega_{X/S}$ è libera vicino a $x$, e il suo rango è la dimensione relativa in $x$.
2. Sia $f : X \to Y$ un morfismo liscio di schemi su $S$. Allora
$$ 0 \to f^\ast\Omega_{Y/S} \to \Omega_{X/S} \to \Omega_{X/Y} \to 0 $$ {#eq:smo-smooth-sequence}
è esatta, e si scinde su aperti sufficientemente piccoli.
:::

::: proof
1. Per la @prop:smo-jacobian le relazioni sono $\sum_j (\partial f_i/\partial x_j)dx_j = 0$ per $i = 1, \dots, r$. Le prime $r$ colonne di questo sistema formano una matrice invertibile (A6, @prop:talg-det-unit). Quindi possiamo risolvere rispetto a $dx_1, \dots, dx_r$, e non resta alcuna relazione per le altre $dx_j$. La fibra di $\Omega_{X/S}$ in $x$ ha dimensione $n - r$, per ogni presentazione.
2. La questione è locale. Quindi per la @def:smo-smooth possiamo prendere $S = \operatorname{Spec} A$, $Y = \operatorname{Spec} B$ e $X = \operatorname{Spec} C$, con $C = B[x_1, \dots, x_n]/(f_1, \dots, f_r)$ standard liscia su $B$. Sia $D : B \to M$ una derivazione $A$-lineare a valori in un $C$-modulo. Ponendo $D(x_{r + 1}) = \dots = D(x_n) = 0$, gli elementi $D(x_1), \dots, D(x_r)$ devono risolvere
$$ f_i^D(x) + \sum_{j = 1}^{r} \frac{\partial f_i}{\partial x_j}\,D(x_j) = 0 \qquad (i = 1, \dots, r), $$
dove $f_i^D$ ha i coefficienti di $f_i$ dopo l'applicazione di $D$. La matrice è invertibile su $C$, quindi esiste una soluzione, e $D$ si estende a $C$. Per il @thm:smo-sequences la prima applicazione è iniettiva e si scinde.
:::

::: lean prop:smo-locally-free
:::

Un minore che non è $0$ in un punto è sufficiente, dato che possiamo invertirlo.

::: lemma lem:smo-minor (Un minore in un punto) {lean="none: the proof is long and is left to a later pass"}
Sia $B = A[x_1, \dots, x_n]/(f_1, \dots, f_r)$ e $x \in \operatorname{Spec} B$. Supponi che un minore $r \times r$ della matrice $(\partial f_i/\partial x_j)$ non sia $0$ in $\kappa(x)$. Allora $\operatorname{Spec} B \to \operatorname{Spec} A$ è liscio in $x$ di dimensione relativa $n - r$. Se $B$ è standard liscia su $A$ e $b \in B$, allora $B_b$ è standard liscia su $A$.
:::

::: proof
Ordina le variabili in modo che il minore sia $h = \det(\partial f_i/\partial x_j)_{i, j \le r}$. Per ogni $b \in B$ con un sollevamento $g \in A[x_1, \dots, x_n]$ si ha
$$ B_b = A[y, x_1, \dots, x_n]/(gy - 1, f_1, \dots, f_r) . $$
Il minore di questa presentazione nelle variabili $y, x_1, \dots, x_r$ è $g \cdot h$, perché $y$ non compare negli $f_i$. Nella prima affermazione prendi $b = h$. Nella seconda affermazione $h$ è invertibile in $B$. In entrambi i casi $gh$ è invertibile in $B_b$, e la dimensione relativa è $(n + 1) - (r + 1)$.
:::

## Esempi

Gli spazi $\mathbb{A}^n_S$ e $\mathbb{P}^n_S$ sono lisci su $S$ di dimensione relativa $n$, con $r = 0$. Le immersioni aperte sono lisce di dimensione relativa $0$.

::: example ex:smo-circles (Circonferenze)
Sia $q : \mathbb{A}^2_k \to \mathbb{A}^1_k$ l'applicazione $(x, y) \mapsto x^2 + y^2$, e sia la caratteristica di $k$ diversa da $2$. Con la coordinata $c$ sul codominio, la fonte è $\operatorname{Spec} k[c][x, y]/(x^2 + y^2 - c)$. Le derivate sono $2x$ e $2y$. Quindi $q$ è liscio di dimensione relativa $1$ in ogni punto tranne l'origine (@fig:smo-standard). Nell'origine la fibra di $\Omega_{\mathbb{A}^2/\mathbb{A}^1}$ ha dimensione $2$, mentre nelle vicinanze ha dimensione $1$. Quindi questo fascio non è libero vicino all'origine, e $q$ non è liscio lì. In caratteristica $2$ il fascio è libero di rango $2$, ma le fibre di $q$ sono curve. Per il @thm:smo-regular $q$ non è liscio in nessun punto.
:::

::: figure fig:smo-standard {fig=g13-smo-standard width=0.65}
Punti reali di alcune fibre di $(x, y) \mapsto x^2 + y^2$. In ogni punto tranne l'origine il vettore $(2x, 2y)$ delle derivate ha rango $1$. La fibra è liscia lì, e il suo spazio tangente è ortogonale al vettore. I vettori sono disegnati a un quarto della loro lunghezza.
:::

::: example ex:smo-good-reduction (Una curva su $\mathbb{Z}[1/2]$)
Sia $B = \mathbb{Z}[x, y]/(y^2 - x^3 + x)$ e $X = \operatorname{Spec} B$. Il calcolo dell'@ex:smo-tangent-line funziona in ogni campo residuo. Le due derivate $2y$ e $1 - 3x^2$ hanno uno zero comune su $X$ solo nei punti di caratteristica $2$. Quindi $X$ è liscio di dimensione relativa $1$ su $\mathbb{Z}[1/2]$, per il @lem:smo-minor. La fibra sopra $2$ è la curva $y^2 = x^3 - x$ su $\mathbb{F}_2$. Le sue derivate sono $0$ e $(1 + x)^2$. Quindi $X \to \operatorname{Spec}\mathbb{Z}$ è liscio in ogni punto tranne $z = (2, x - 1, y)$. In $z$ la fibra di $\Omega_{X/\mathbb{Z}}$ ha dimensione $2$. Se $X$ fosse liscio in $z$, la dimensione relativa sarebbe $2$ nelle vicinanze di $z$. Ma è $1$ negli altri punti, e ogni intorno di $z$ ne contiene alcuni.
:::

## Cambio di base e composizione

::: proposition prop:smo-permanence (Cambio di base e composizione)
1. Se $X \to S$ è liscio di dimensione relativa $d$ e $S' \to S$ è un morfismo qualsiasi, allora $X \times_S S' \to S'$ è liscio di dimensione relativa $d$. In particolare le fibre $X_s$ sono lisce sui campi $\kappa(s)$.
2. Se $f : X \to Y$ è liscio in $x$ e $g : Y \to S$ è liscio in $f(x)$, allora $g \circ f$ è liscio in $x$. Le dimensioni relative si sommano.
:::

::: lean prop:smo-permanence
:::

La dimostrazione della parte 1 è breve: una presentazione @eq:smo-standard di $B$ su $A$ è una presentazione di $B \otimes_A A'$ su $A'$, e un omomorfismo di anelli manda invertibili in invertibili. La dimostrazione della parte 2 è l'@exr:smo-composition.

Le fibre lisce non bastano per un morfismo liscio. L'immersione chiusa dell'origine in $\mathbb{A}^1_k$ ha fibre $\operatorname{Spec} k$ e $\varnothing$, che sono lisce. Ma il morfismo non è liscio. Altrimenti l'identità di $\operatorname{Spec} k$ si solleverebbe a un morfismo $\operatorname{Spec} k[t]/(t^2) \to \operatorname{Spec} k$ sopra la retta, per il @thm:smo-lifting. Allora $t = 0$ in $k[t]/(t^2)$, il che è falso. La proprietà mancante è la piattezza (Capitolo 11).

::: check chk:smo-smooth
1. Per quali anelli $A$ è $\operatorname{Spec} A[x]/(x^2 - 2)$ liscio su $\operatorname{Spec} A$? Prova con $A = \mathbb{Z}$, $\mathbb{Z}[1/2]$ e $\mathbb{F}_2$.
2. Dimostra che $\mathbb{G}_{m, S}$ è liscio su $S$. Quale presentazione usi?
3. Dove è liscio il proiettore del nodo $xy = 0$ sull'asse $x$? Usa la dimensione delle fibre di $\Omega$.
4. Sia $X \to S$ liscio di dimensione relativa $d$ e $S' \to S$ un morfismo. Può $X \times_S S'$ essere vuoto? Qual è allora la sua dimensione relativa?
:::
