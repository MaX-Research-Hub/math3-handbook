---
title: La presentazione data da xI - A
source: content/A4-rings/10-canonical-forms/02-canf-presentation.md
source_hash: "1d8b7047"
translator: agent
reviewed_by: ""
---

Il Capitolo 8 ha affermato che $xI - A$ è una matrice di presentazione di $V_A$, con una dimostrazione presa da A2 (@prop:modh-operator-presentation). Questa sezione dimostra di nuovo questo fatto nel linguaggio delle successioni esatte, per ogni campo $F$, e aggiunge che la prima applicazione è iniettiva.

Scriviamo $F[x]^n$ per l'$F[x]$-modulo libero delle colonne di $n$ polinomi, con la base standard $e_1, \dots, e_n$. Contiene $F^n$, le colonne costanti. Una matrice $M$ su $F[x]$ di dimensione $n \times n$ vi agisce tramite $g \mapsto Mg$.

::: theorem thm:canf-presentation (La presentazione di un operatore)
Sia $A$ una matrice $n \times n$ su un campo $F$, e sia $\varepsilon: F[x]^n \to V_A$ l'omomorfismo con $\varepsilon(e_i) = e_i$, cioè
$$ \varepsilon(f_1, \dots, f_n) = f_1(A) e_1 + \dots + f_n(A) e_n . $$
Allora la successione di $F[x]$-moduli
$$ 0 \longrightarrow F[x]^n \xrightarrow{\ xI - A\ } F[x]^n \xrightarrow{\ \varepsilon\ } V_A \longrightarrow 0 $$
è esatta. Quindi $V_A \cong F[x]^n / (xI - A) F[x]^n$.
:::

::: proof
L'applicazione $\varepsilon$ esiste ed è un omomorfismo per il @thm:modh-free-universal, poiché $F[x]^n$ è libero con base $e_1, \dots, e_n$. È l'identità sulle colonne costanti, quindi è suriettiva. Scriviamo $K = (xI - A) F[x]^n$, l'immagine della prima applicazione.

$K \subseteq \ker \varepsilon$. La colonna $j$ di $xI - A$ è $x e_j - \sum_i a_{ij} e_i$. La sua immagine è $A e_j - \sum_i a_{ij} e_i = 0$, poiché $\sum_i a_{ij} e_i$ è la colonna $j$ di $A$. Quindi $\varepsilon$ annulla le colonne di $xI - A$, e quindi il sottomodulo $K$ che esse generano.

$\ker \varepsilon \subseteq K$. Mostriamo prima che ogni $f \in F[x]^n$ sia congruente modulo $K$ a una colonna costante. Per una colonna costante $c$, la colonna $(xI - A)c = xc - Ac$ appartiene a $K$, quindi $xc \equiv Ac$, ancora una colonna costante. Per induzione su $k$, $x^k c$ è congruente alla colonna costante $A^k c$. Ogni $f$ è una somma di termini $x^k c$, quindi $f \equiv c'$ per una colonna costante $c'$. Ora sia $\varepsilon(f) = 0$. Poiché $K \subseteq \ker \varepsilon$, $\varepsilon(c') = \varepsilon(f) = 0$. Ma $\varepsilon(c') = c'$, quindi $c' = 0$ e $f \in K$.

La prima applicazione è iniettiva. Sia $M = xI - A$ e $\chi_A = \det M$, un polinomio monico di grado $n$, quindi $\chi_A \neq 0$. La matrice aggiunta soddisfa $\operatorname{adj}(M)\, M = \chi_A I$ su ogni anello commutativo, poiché è un'identità polinomiale negli elementi (@prop:adjugate). Se $Mg = 0$, allora $\chi_A g = 0$, quindi ogni elemento di $g$ è $0$, poiché $F[x]$ è un dominio d'integrità.

Il primo teorema di isomorfismo per i moduli (@thm:modh-isomorphism-theorems) dà $V_A \cong F[x]^n / K$.
:::

Il teorema dice che i vettori $e_1, \dots, e_n$ generano $V_A$, e che le relazioni tra essi sono le colonne $x e_j = A e_j$ e le loro conseguenze. Diamo un nome alla successione, poiché il resto del capitolo si fonda su di essa.

::: definition def:canf-operator-presentation (Presentazione di un operatore)
Per una matrice $A$ su $F$, di dimensioni $n \times n$, la successione esatta del @thm:canf-presentation è la **presentazione di un operatore** per $A$, cioè per l'operatore $T(v) = Av$. Per un operatore $T$ su uno spazio $V$ con una base, è la presentazione della matrice di $T$ in quella base.
:::

Un cambio di base $B = S^{-1} A S$ trasforma la matrice di presentazione in $xI - B = S^{-1}(xI - A)S$, una matrice equivalente su $F[x]$. Quindi il modulo, e tutto ciò che vi leggiamo, non dipende dalla base. Per la @prop:modh-change-presentation, ogni matrice equivalente a $xI - A$ presenta comunque $V_A$. Questo include la sua forma normale di Smith.

::: example ex:canf-presentation (La presentazione della matrice iniziale)
Per la matrice $A$ dell'@ex:canf-module,
$$ xI - A = \begin{pmatrix} x & 0 & -1 \\ 2 & x - 3 & 0 \\ 2 & -2 & x - 1 \end{pmatrix} . $$
La riduciamo su $\mathbb{Q}[x]$. Scambiamo la prima e l'ultima colonna, per portare l'elemento invertibile $-1$ nell'angolo. Aggiungiamo $x - 1$ volte la prima riga all'ultima riga, e poi $x$ volte la prima colonna all'ultima colonna. Così azzeriamo il resto della prima riga e della prima colonna:
$$ \begin{pmatrix} -1 & 0 & x \\ 0 & x - 3 & 2 \\ x - 1 & -2 & 2 \end{pmatrix} \approx \begin{pmatrix} -1 & 0 & 0 \\ 0 & x - 3 & 2 \\ 0 & -2 & x^2 - x + 2 \end{pmatrix} . $$
Il blocco $2 \times 2$ che resta ha l'elemento invertibile $-2$, quindi il massimo comune divisore dei suoi elementi è $1$. Il suo determinante è $(x - 3)(x^2 - x + 2) + 4 = x^3 - 4x^2 + 5x - 2$. Per la @prop:snf-minors la forma normale di Smith è
$$ \operatorname{diag}\big(1,\ 1,\ (x - 1)^2 (x - 2)\big) . $$
Quindi $V_A \cong \mathbb{Q}[x]/(1) \oplus \mathbb{Q}[x]/(1) \oplus \mathbb{Q}[x]/((x - 1)^2(x - 2)) \cong \mathbb{Q}[x]/((x - 1)^2(x - 2))$. Questo è coerente con l'@ex:canf-module, dove $e_3$ generava $V_A$. La @fig:canf-presentation mostra i passi.
:::

::: figure fig:canf-presentation {fig=a4-canf-presentation width=0.95}
Dalla matrice $xI - A$ dell'@ex:canf-presentation alla sua forma normale di Smith e al modulo che questa presenta. A sinistra: $xI - A$, con l'elemento invertibile $-1$ ombreggiato. Al centro: la forma normale di Smith, con i due $1$ e il fattore invariante $(x - 1)^2(x - 2)$. A destra: il modulo $V_A$, un modulo ciclico su $\mathbb{Q}[x]$ con base $v, Av, A^2 v$ su $\mathbb{Q}$.
:::

Il determinante di $xI - A$ è $\chi_A$, e il prodotto degli elementi diagonali della forma normale di Smith è lo stesso a meno di un elemento invertibile. Quindi nessun elemento diagonale è $0$, e la forma normale di Smith è $\operatorname{diag}(1, \dots, 1, d_1, \dots, d_s)$ con i $d_i$ monici di grado almeno $1$. Questi $d_i$ sono i fattori invarianti di A2 (@def:rcf-invariant-factors).

::: check chk:canf-presentation
1. Scrivi la matrice di presentazione di $V_A$ per $A = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$, e trova la sua forma normale di Smith.
2. Per $A = \begin{pmatrix} 2 & 0 \\ 0 & 3 \end{pmatrix}$, quale colonna costante è congruente a $x^2 e_1 + x e_2$ modulo $(xI - A) F[x]^2$?
3. Perché una matrice di presentazione $xI - A$ non può mai avere uno zero sulla diagonale della sua forma normale di Smith?
:::
