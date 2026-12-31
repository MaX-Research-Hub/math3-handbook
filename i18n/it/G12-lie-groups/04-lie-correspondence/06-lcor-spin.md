---
title: Gruppi di spin e gruppi di dimensione bassa
source: content/G12-lie-groups/04-lie-correspondence/06-lcor-spin.md
source_hash: "f5726ae9"
translator: agent
reviewed_by: ""
---

Per il @thm:gsub-pi1-classical il gruppo $\pi_1(SO(n))$ ha due elementi per $n \ge 3$. Quindi il rivestimento universale di $SO(n)$ ha due falde.

::: definition def:lcor-spin (Il gruppo di spin) {lean="none: Mathlib has the spin group from the Clifford algebra, but not as the universal covering group"}
Sia $n \ge 3$. Il **gruppo di spin** $\mathrm{Spin}(n)$ è il gruppo rivestimento universale di $SO(n)$.
:::

È compatto, poiché $SO(n)$ è unione di un numero finito di insiemi coperti equamente compatti, e l'controimmagine di ognuno di essi consta di due copie di esso. La sua dimensione è $n(n - 1)/2$ e è unico a meno di isomorfismo su $SO(n)$. Il nucleo di $\mathrm{Spin}(n) \to SO(n)$ è un sottogruppo centrale con due elementi. Per $n \le 6$ il gruppo di spin è un gruppo classico del Capitolo 1, oppure per $n = 4$ è un prodotto di due.

::: theorem thm:lcor-low-rank (Rivestimenti in dimensione bassa) {lean="none: the proof is long and is left to a later pass"}
Le seguenti applicazioni sono omomorfismi di gruppi di Lie suriettivi sul gruppo a destra, e ogni nucleo ha due elementi.

1. $SU(2) \to SO(3)$, dove $q$ agisce sui quaternioni immaginari con $v \mapsto qv\bar q$.
2. $SU(2) \times SU(2) \to SO(4)$, dove $(p, q)$ agisce sui quaternioni con $x \mapsto px\bar q$.
3. $Sp(2) \to SO(5)$, dove $A$ agisce con $X \mapsto AXA^*$ sulle matrici quaternioniche $2 \times 2$ con $X^* = X$ e traccia $0$.
4. $SU(4) \to SO(6)$, dove $A$ agisce con $S \mapsto ASA^T$ su uno spazio reale di matrici complesse $4 \times 4$ antisimmetriche.
5. $SL(2, \mathbb{C}) \to SO(1, 3)_0$, dove $A$ agisce con $X \mapsto AXA^*$ sulle matrici complesse $2 \times 2$ con $X^* = X$.
6. $SL(2, \mathbb{R}) \to SO(1, 2)_0$, dove $A$ agisce con $X \mapsto AXA^T$ sulle matrici reali simmetriche $2 \times 2$.

Le applicazioni da 1 a 5 sono i rivestimenti universali. Quindi $\mathrm{Spin}(3) \cong SU(2)$, $\mathrm{Spin}(4) \cong SU(2) \times SU(2)$, $\mathrm{Spin}(5) \cong Sp(2)$ e $\mathrm{Spin}(6) \cong SU(4)$.
:::

Tutte e sei le dimostrazioni hanno la stessa forma. Si trova uno spazio vettoriale reale con una forma quadratica che il gruppo lascia invariata. Ciò fornisce un omomorfismo in un gruppo ortogonale. Il primo gruppo è connesso, quindi l'immagine appartiene alla componente dell'identità. Se il nucleo è discreto, allora il differenziale è iniettivo (@prop:gliea-constant-rank). Se anche le dimensioni sono uguali, il differenziale è biiettivo, e il @lem:lcor-covering-hom mostra che l'applicazione è un rivestimento. La @fig:lcor-low-rank elenca le sei applicazioni.

::: figure fig:lcor-low-rank {fig=g12-lcor-low-rank width=1.0}
I rivestimenti del @thm:lcor-low-rank. Ogni freccia ha due falde, e i due gruppi in una riga hanno la stessa dimensione. Il gruppo fondamentale del gruppo a sinistra è a destra: è banale tranne nell'ultima riga.
:::

::: proof
*Parte 1* è il @thm:lgp-su2-so3, e $SU(2)$ è semplicemente connesso come la sfera $S^3$.

*Parte 2.* Per i quaternioni unitari $p$ e $q$ si ha $|px\bar q| = |x|$. Quindi $(p, q)$ va in un elemento di $O(4)$, e in $SO(4)$ poiché la sorgente è connessa. Se $px\bar q = x$ per ogni $x$, allora $x = 1$ dà $p = q$, e allora $p$ commuta con tutti i quaternioni. Quindi $p$ è reale, e il nucleo è $\{(1, 1), (-1, -1)\}$. Tutte e due le dimensioni sono $6$.

*Parte 3.* Le matrici sono
$$ X = \begin{pmatrix} t & u \\ \bar u & -t \end{pmatrix} , \quad t \in \mathbb{R}, \; u \in \mathbb{H} , \qquad X^2 = (t^2 + |u|^2)I . $$ {#eq:lcor-spin5}
Formano uno spazio reale $V$ di dimensione $5$, con la norma $|X|^2 = t^2 + |u|^2$. Sia $A \in Sp(2)$, quindi $A^* = A^{-1}$, e sia $X' = AXA^*$. Allora $(X')^* = X'$, quindi i suoi elementi diagonali sono reali. Per i quaternioni $a$ e $b$ le parti reali di $ab$ e $ba$ sono uguali, quindi $\operatorname{Re} \operatorname{tr}(MN) = \operatorname{Re} \operatorname{tr}(NM)$ per matrici quaternioniche. Quindi $\operatorname{tr} X' = \operatorname{Re} \operatorname{tr}(AXA^{-1}) = \operatorname{Re} \operatorname{tr} X = 0$, e $X' \in V$. Da $(X')^2 = AX^2A^{-1} = |X|^2I$ ottieni $|X'| = |X|$. Quindi $Sp(2)$, che è connesso, si applica in $SO(5)$.

Sia $A$ nel nucleo. Allora $AX = XA$ per ogni $X \in V$. Per $t = 1$ e $u = 0$ ciò rende $A$ diagonale con elementi $a$ e $b$. Per $t = 0$ dice $au = ub$ per ogni $u$. Con $u = 1$ ottieni $a = b$, quindi $a$ commuta con tutti i quaternioni e è reale. Poiché $|a| = 1$, il nucleo è $\{I, -I\}$. Tutte e due le dimensioni sono $10$ (@prop:gliea-classical-dimensions), e $Sp(2)$ è semplicemente connesso per il @thm:gsub-pi1-classical.

*Parte 4.* Sia $E$ lo spazio complesso delle matrici complesse $4 \times 4$ antistrutturate $S$, di dimensione $6$. Ha le coordinate $s_{ij}$ con $i < j$. Per $S \in E$ sia $S' \in E$ la matrice con
$$ s'_{12} = s_{34} , \; s'_{13} = -s_{24} , \; s'_{14} = s_{23} , \; s'_{23} = s_{14} , \; s'_{24} = -s_{13} , \; s'_{34} = s_{12} . $$ {#eq:lcor-dual}
Sia $\operatorname{Pf}(S) = s_{12}s_{34} - s_{13}s_{24} + s_{14}s_{23}$ il Pfaffiano di $S$. Una moltiplicazione diretta dà $SS' = -\operatorname{Pf}(S)I$, e $\det S = \operatorname{Pf}(S)^2$. Affermazione: per $A \in SU(4)$
$$ (ASA^T)' = \bar A S' A^* . $$ {#eq:lcor-dual-rule}
Supponi dapprima che $\det S \ne 0$. Allora $\operatorname{Pf}(ASA^T)^2 = \det(ASA^T) = \det S = \operatorname{Pf}(S)^2$. Quindi la funzione continua $A \mapsto \operatorname{Pf}(ASA^T)$ assume al più due valori sul gruppo connesso $SU(4)$. È costante, e il suo valore è quello in $I$, cioè $\operatorname{Pf}(S)$. Ora $S' = -\operatorname{Pf}(S)S^{-1}$, e
$$ (ASA^T)' = -\operatorname{Pf}(S)(ASA^T)^{-1} = (A^T)^{-1}S'A^{-1} = \bar AS'A^* . $$
Tutti e due i membri dell'@eq:lcor-dual-rule sono lineari in $S$, e le matrici con $\det S \ne 0$ sono dense in $E$. Quindi la regola vale per ogni $S$.

Sia $V = \{ S \in E : S' = \bar S \}$. Per $S \in V$ la regola dà $(ASA^T)' = \bar A\bar SA^* = \overline{ASA^T}$, quindi $SU(4)$ manda $V$ in se stesso. Un elemento di $V$ è determinato dai tre numeri complessi $s_{12}, s_{13}, s_{14}$, poiché $s_{34} = \bar s_{12}$, $s_{24} = -\bar s_{13}$ e $s_{23} = \bar s_{14}$. Quindi $V$ è uno spazio reale di dimensione $6$. Per una matrice unitaria $A$ il numero $\operatorname{tr}(SS^*)$ non cambia sotto $S \mapsto ASA^T$. Su $V$ vale $4(|s_{12}|^2 + |s_{13}|^2 + |s_{14}|^2)$. Quindi $SU(4)$ si applica in $SO(6)$.

Sia $A$ nel nucleo. Allora $ASA^T = S$ per $S \in V$, e quindi per ogni $S \in V + iV = E$. Per $S = uv^T - vu^T$ le colonne di $S$ generano il piano dei vettori $u$ e $v$, se questi sono indipendenti. Le colonne di $ASA^T = (Au)(Av)^T - (Av)(Au)^T$ generano il piano di $Au$ e $Av$. Quindi $A$ manda ogni piano di $\mathbb{C}^4$ in se stesso. Ogni retta è l'intersezione di due piani, quindi $A$ manda ogni retta in se stesso, e $A = cI$. Da $c^2S = S$ ottieni $c = \pm 1$. Tutte e due le dimensioni sono $15$, e $SU(4)$ è semplicemente connesso per il @thm:gsub-pi1-classical.

*Parte 5.* Si scriva una matrice complessa con $X^* = X$ come
$$ X = \begin{pmatrix} x_0 + x_3 & x_1 - ix_2 \\ x_1 + ix_2 & x_0 - x_3 \end{pmatrix} , \qquad \det X = x_0^2 - x_1^2 - x_2^2 - x_3^2 . $$ {#eq:lcor-hermitian}
Per $\det A = 1$ si ha $(AXA^*)^* = AXA^*$ e $\det(AXA^*) = \det X$. Il gruppo $SL(2, \mathbb{C})$ è connesso, quindi si applica in $SO(1, 3)_0$. Se $A$ è nel nucleo, allora $X = I$ dà $AA^* = I$, quindi $AX = XA$ per ogni $X$ con $X^* = X$. Ogni matrice complessa $2 \times 2$ è $X_1 + iX_2$ con tali $X_1$ e $X_2$. Quindi $A = cI$ con $c^2 = 1$. Tutte e due le dimensioni reali sono $6$. Il gruppo $SL(2, \mathbb{C})$ è semplicemente connesso, come nell'@ex:lcor-integrate.

*Parte 6.* Si ponga $x_2 = 0$ nell'@eq:lcor-hermitian e $A$ reale. Il determinante è allora una forma con un segno più e due segni meno. Il nucleo è $\{I, -I\}$: se $AA^T = I$ e $A$ commuta con tutte le matrici reali simmetriche, allora commuta con $\operatorname{diag}(1, -1)$, quindi è diagonale, e con $\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$, quindi è $cI$. Tutte e due le dimensioni sono $3$. Per il @cor:gsub-components il gruppo fondamentale di $SL(2, \mathbb{R})$ è $\mathbb{Z}$, quindi questo rivestimento non è quello universale.
:::

Il teorema fornisce isomorfismi di algebre di Lie:
$$ \mathfrak{so}(4) \cong \mathfrak{su}(2) \oplus \mathfrak{su}(2) , \quad \mathfrak{so}(5) \cong \mathfrak{sp}(2) , \quad \mathfrak{so}(6) \cong \mathfrak{su}(4) , \quad \mathfrak{so}(1, 3) \cong \mathfrak{sl}(2, \mathbb{C}) . $$ {#eq:lcor-low-algebras}
Nell'ultima, $\mathfrak{sl}(2, \mathbb{C})$ è un'algebra di Lie reale di dimensione $6$. Quindi le due serie delle matrici che conservano una forma simmetrica e delle matrici quaternioniche si incontrano in dimensione $10$, come annunciato nel Capitolo 1.

## Il gruppo di Lorentz

Nella parte 5 i punti del cono di luce $x_0^2 = x_1^2 + x_2^2 + x_3^2$ sono le matrici con determinante $0$. La @fig:lcor-lorentz mostra un boost, che è un elemento di $SO(1, 3)_0$ che cambia solo $x_0$ e un'altra coordinata.

::: figure fig:lcor-lorentz {fig=g12-lcor-lorentz width=1.0}
(a) Il cono di luce nelle coordinate $x_1, x_3$ (orizzontale) e $x_0$ (verticale), per $x_2 = 0$. I suoi punti sono le matrici con $\det X = 0$. I punti sopra il cono hanno $\det X > 0$. (b) Il boost di rapidità $1$ nel piano di $x_3$ e $x_0$. Dilata una retta luminosa di un fattore $e$ e l'altra di un fattore $1/e$, e il punto $(0, 1)$ si muove lungo l'iperbole $x_0^2 - x_3^2 = 1$.
:::

::: example ex:lcor-boost (Il boost di rapidità $1$)
Sia $A = \operatorname{diag}(e^{1/2}, e^{-1/2}) \approx \operatorname{diag}(1.6487, 0.6065)$. Allora
$$ AXA^* = \begin{pmatrix} e(x_0 + x_3) & x_1 - ix_2 \\ x_1 + ix_2 & e^{-1}(x_0 - x_3) \end{pmatrix} . $$
Quindi $x_1$ e $x_2$ non cambiano. Metà della somma e metà della differenza degli elementi diagonali sono
$$ x_0' = \cosh(1) \, x_0 + \sinh(1) \, x_3 , \qquad x_3' = \sinh(1) \, x_0 + \cosh(1) \, x_3 , $$
con $\cosh 1 \approx 1.5431$ e $\sinh 1 \approx 1.1752$. Questo è il boost di rapidità $1$ lungo l'asse $x_3$. La matrice $-A$ dà lo stesso boost.
:::

::: pitfall pit:lcor-half (Angoli metà)
Il numero in $SU(2)$ o $SL(2, \mathbb{C})$ è la metà dell'angolo o la metà della rapidità. Un boost di rapidità $1$ deriva da $e^{1/2}$ e non da $e$. Se si omette il fattore, il boost è il quadrato di quello corretto.
:::

::: check chk:lcor-spin
1. Trova tutti e due gli elementi di $SU(2) \times SU(2)$ sopra l'applicazione $x \mapsto ix\bar i$ dei quaternioni. Che cosa fa questa applicazione a $1$, $i$, $j$ e $k$?
2. Esiste un isomorfismo da $SO(4)$ a $SU(2) \times SO(3)$?
3. Quale $A \in SL(2, \mathbb{C})$ dà il boost di rapidità $2$ lungo l'asse $x_3$?
:::
