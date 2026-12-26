---
title: Similitudine
source: content/A4-rings/10-canonical-forms/04-canf-similarity.md
source_hash: "fcf08a64"
translator: agent
reviewed_by: ""
---

A2 ha usato la forma di Smith di $xI - A$ per controllare la similitudine (@thm:rcf-similarity). Il modulo $V_A$ spiega perché il criterio funziona: un cambio di base non modifica il modulo, e il modulo determina i suoi fattori invarianti.

::: theorem thm:canf-similarity (La similitudine è isomorfismo di moduli)
Siano $A$ e $B$ matrici $n \times n$ su un campo $F$. Sono equivalenti:

1. $A$ e $B$ sono simili su $F$;
2. $V_A \cong V_B$ come $F[x]$-moduli;
3. $xI - A$ e $xI - B$ sono equivalenti su $F[x]$ (@def:snf-equivalent);
4. $xI - A$ e $xI - B$ hanno la stessa forma normale di Smith;
5. $A$ e $B$ hanno gli stessi fattori invarianti.
:::

::: proof
1 e 2. Sia $\varphi: V_B \to V_A$ un'applicazione e sia $S$ la sua matrice nelle basi standard, in modo che $\varphi(v) = Sv$. L'applicazione $\varphi$ è un omomorfismo di $F[x]$-moduli esattamente quando è $F$-lineare e $\varphi(Bv) = A\varphi(v)$ per ogni $v$, cioè $SB = AS$. È biiettiva esattamente quando $S$ è invertibile. Quindi un isomorfismo $V_B \to V_A$ equivale a una matrice invertibile $S$ con $B = S^{-1}AS$.

2 e 5. Per il @thm:canf-rational, $V_A$ ha come fattori invarianti del modulo i fattori invarianti di $A$, e lo stesso vale per $B$. Per il @thm:snf-uniqueness, due moduli di torsione finitamente generati sono isomorfi esattamente quando hanno gli stessi fattori invarianti.

3, 4 e 5. Matrici equivalenti hanno la stessa forma normale di Smith, per la @prop:snf-minors. Matrici con la stessa forma normale di Smith $D$ sono entrambe equivalenti a $D$, quindi anche tra loro. La forma normale di Smith di $xI - A$ è $\operatorname{diag}(1, \dots, 1, d_1, \dots, d_s)$ con $n - s$ volte $1$, quindi è determinata dai fattori invarianti e dalla dimensione $n$.
:::

Chiamiamo i fattori invarianti $d_1, \dots, d_s$ di $A$ i suoi **invarianti di similitudine**. Il teorema dice che costituiscono un elenco completo di invarianti per la similitudine. Due matrici sono simili esattamente quando i loro elenchi coincidono, e ogni elenco $d_1 \mid \dots \mid d_s$ di polinomi monici di grado almeno $1$ con $\deg d_1 + \dots + \deg d_s = n$ si realizza, come elenco di $C(d_1) \oplus \dots \oplus C(d_s)$. Quindi le classi di similitudine delle matrici $n \times n$ su $F$ corrispondono biunivocamente a questi elenchi.

Il polinomio caratteristico e il polinomio minimo non bastano. Sono rispettivamente $d_1 \cdots d_s$ e $d_s$ (@sec:canf-cayley-hamilton), ed elenchi diversi possono condividere entrambi.

::: example ex:canf-similar-pair (Stessi polinomi, non simili)
Siano $N_1 = J_2(0) \oplus J_2(0)$ e $N_2 = J_2(0) \oplus J_1(0) \oplus J_1(0)$, di dimensione $4$. Entrambe hanno $\chi = x^4$ e $m = x^2$. Il blocco $xI - J_2(0) = \begin{pmatrix} x & -1 \\ 0 & x \end{pmatrix}$ ha l'elemento invertibile $-1$ e il determinante $x^2$, quindi è equivalente a $\operatorname{diag}(1, x^2)$. Le forme normali di Smith sono dunque
$$ xI - N_1 \approx \operatorname{diag}(1, 1, x^2, x^2), \qquad xI - N_2 \approx \operatorname{diag}(1, x, x, x^2) . $$
I fattori invarianti $x^2, x^2$ e $x, x, x^2$ sono diversi, quindi $N_1$ e $N_2$ non sono simili. I ranghi lo confermano: $N_1$ ha rango $2$ e $N_2$ ha rango $1$. La @fig:canf-similar-pair rappresenta le due matrici.
:::

::: figure fig:canf-similar-pair {fig=a4-canf-similar-pair width=0.9}
Le matrici $N_1$ e $N_2$ dell'@ex:canf-similar-pair, con lo stesso polinomio caratteristico $x^4$ e lo stesso polinomio minimo $x^2$. A sinistra: $N_1$ e la forma normale di Smith di $xI - N_1$. A destra: $N_2$ e la forma normale di Smith di $xI - N_2$. Le diagonali sono diverse, quindi le matrici non sono simili.
:::

Una matrice su $F$ è anche una matrice su ogni campo esteso $E$. La similitudine su $E$ ammette più matrici $S$, quindi potrebbe unire classi distinte su $F$. Non lo fa.

::: proposition prop:canf-field-extension (La similitudine non dipende dal campo)
Siano $F \subseteq E$ campi e siano $A$ e $B$ matrici $n \times n$ su $F$.

1. La forma normale di Smith di $xI - A$ su $E[x]$ coincide con la sua forma normale di Smith su $F[x]$. Quindi $A$ ha gli stessi fattori invarianti su $F$ e su $E$.
2. $A$ e $B$ sono simili su $E$ esattamente quando lo sono su $F$.
:::

::: proof
1. Sia $D = P(xI - A)Q$ la forma normale di Smith su $F[x]$, con $P$ e $Q$ invertibili su $F[x]$. Le inverse di $P$ e $Q$ hanno elementi in $F[x] \subseteq E[x]$, quindi $P$ e $Q$ sono invertibili anche su $E[x]$. Gli elementi diagonali di $D$ sono monici e ciascuno divide il successivo in $F[x]$, quindi anche in $E[x]$. Quindi $D$ è una forma normale di Smith di $xI - A$ su $E[x]$. Per la @prop:snf-minors è l'unica con elementi monici.

2. Se $A$ e $B$ sono simili su $F$, lo sono su $E$ con la stessa $S$. Viceversa, se sono simili su $E$, per il @thm:canf-similarity su $E$ hanno gli stessi fattori invarianti su $E$. Per il punto 1 questi sono i loro fattori invarianti su $F$, e il @thm:canf-similarity su $F$ li rende simili su $F$.
:::

Questo è il @thm:rcf-field-independent di A2. La dimostrazione non fornisce una matrice $S$ su $F$. Mostra che ne esiste una, poiché entrambe le matrici sono simili alla stessa forma razionale su $F$, e la forma razionale deriva da un calcolo su $F$.

::: example ex:canf-field-extension (Due matrici reali)
Siano
$$ A = \begin{pmatrix} 1 & -1 \\ 1 & 1 \end{pmatrix}, \qquad B = \begin{pmatrix} 0 & -2 \\ 1 & 2 \end{pmatrix} = C(x^2 - 2x + 2) . $$
Entrambe hanno traccia $2$ e determinante $2$, quindi $\chi_A = \chi_B = x^2 - 2x + 2$. Questo polinomio ha radici $1 \pm i$, quindi è irriducibile su $\mathbb{R}$. Una matrice $2 \times 2$ con polinomio caratteristico irriducibile $\chi$ ha un unico fattore invariante $\chi$, poiché $d_1 \mid d_2$ e $d_1 d_2 = \chi$ imporrebbe $d_1 = 1$. Quindi $A$ e $B$ sono simili su $\mathbb{R}$, e anzi su $\mathbb{Q}$. Su $\mathbb{C}$ entrambe sono simili a $\operatorname{diag}(1 + i, 1 - i)$. La @sec:canf-jordan riprende questa coppia.
:::

::: check chk:canf-similarity
1. Le matrici $\begin{pmatrix} 2 & 1 \\ 0 & 2 \end{pmatrix}$ e $\begin{pmatrix} 2 & 0 \\ 1 & 2 \end{pmatrix}$ sono simili su $\mathbb{Q}$? Usa i fattori invarianti.
2. Determina gli invarianti di similitudine di $\operatorname{diag}(1, 2, 2)$.
3. Due matrici $3 \times 3$ hanno lo stesso polinomio caratteristico e lo stesso polinomio minimo. Sono necessariamente simili?
:::
