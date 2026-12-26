---
title: La chiusura integrale è finita
source: content/A7-commutative-algebra/05-integral-extensions/07-intx-finite.md
source_hash: "6ded7144"
translator: agent
reviewed_by: ""
---

La chiusura integrale di $\mathbb{Z}$ in $\mathbb{Q}(\sqrt d)$ ha una $\mathbb{Z}$-base di due elementi, per la @prop:intx-quadratic. Questa sezione dimostra che una tale base finita esiste per ogni campo numerico e, più in generale, che la chiusura integrale è un modulo finito (@thm:intx-finite-closure). Lo strumento è la traccia di A5 (@def:fext-norm-trace), che trasforma una base del campo in una base duale che contiene la chiusura integrale nel suo sottomodulo generato. La dimostrazione ha tre passi, ciascuno un lemma. In tutta la sezione, $K$ è un campo delle frazioni, $L/K$ è finita, $n = [L : K]$ e $\operatorname{Tr}$ è la traccia da $L$ a $K$.

::: lemma lem:intx-denominators (Eliminare i denominatori)
Sia $A$ un dominio con campo delle frazioni $K$ e sia $L/K$ algebrica. Per ogni $y \in L$ esiste un $a \in A$ non nullo tale che $ay$ sia intero su $A$. Quindi $L$ ha una $K$-base che appartiene alla chiusura integrale di $A$ in $L$.
:::

::: proof
Sia $y^m + c_1 y^{m-1} + \dots + c_m = 0$ con $c_i \in K$, e sia $a \ne 0$ un denominatore comune, così che ogni $ac_i \in A$. Moltiplicando per $a^m$ si ottiene
$$ (ay)^m + (ac_1)(ay)^{m-1} + (a^2 c_2)(ay)^{m-2} + \dots + a^m c_m = 0 , $$
un'equazione monica su $A$. Per la base, moltiplichiamo ogni vettore di una qualsiasi $K$-base di $L$ per un tale $a$.
:::

::: lean lem:intx-denominators
:::

::: lemma lem:intx-trace-integral (Tracce di elementi interi)
Sia $A$ un dominio integralmente chiuso con campo delle frazioni $K$ e sia $L/K$ finita. Se $y \in L$ è intero su $A$, allora $\operatorname{Tr}(y) \in A$.
:::

::: proof
Sia $m_y$ il polinomio minimo di $y$ su $K$, di grado $r$, e sia $s = [L : K(y)]$. Scegliamo una $K(y)$-base $e_1, \dots, e_s$ di $L$. Allora $L$ è la somma diretta dei sottospazi $K(y)e_j$, e la moltiplicazione per $y$ manda ciascuno di essi in sé. Su ciascuno, la sua matrice nella base $e_j, ye_j, \dots, y^{r-1}e_j$ è la matrice compagna di $m_y$, per la @prop:fext-operator-minpoly. Quindi il polinomio caratteristico di $\mu_y$ su $L$ è $m_y^s$, e $\operatorname{Tr}(y) = -s u_1$, dove $u_1$ è il coefficiente di $x^{r-1}$ in $m_y$. Per il @lem:intx-minpoly, $m_y \in A[x]$, quindi $\operatorname{Tr}(y) \in A$.
:::

::: lean lem:intx-trace-integral
:::

Per $y = \omega$ in $\mathbb{Q}(\sqrt{-3})$, $m_\omega = x^2 - x + 1$ dà $\operatorname{Tr}(\omega) = 1$. Per $y = 1/2$, che non è intero, si ha comunque $\operatorname{Tr}(1/2) = 1 \in \mathbb{Z}$, quindi il viceversa del lemma non vale.

## La forma traccia

La *forma traccia* di $L/K$ è la forma $K$-bilineare $(x, y) \mapsto \operatorname{Tr}(xy)$ su $L$. Per una $K$-base $w_1, \dots, w_n$ di $L$, la sua matrice è $G = (\operatorname{Tr}(w_i w_j))$, e il *discriminante* della base è
$$ \operatorname{disc}(w_1, \dots, w_n) = \det\bigl( \operatorname{Tr}(w_i w_j) \bigr)_{i, j} . $$ {#eq:intx-discriminant}
Se $w'_i = \sum_j p_{ij} w_j$ è un'altra base, la matrice della forma diventa $PGP^{\mathsf T}$, quindi
$$ \operatorname{disc}(w'_1, \dots, w'_n) = \det(P)^2 \operatorname{disc}(w_1, \dots, w_n) . $$ {#eq:intx-disc-change}

::: lemma lem:intx-trace-form (La forma traccia è non degenere)
Sia $L/K$ finita separabile. Allora il discriminante di ogni $K$-base di $L$ è non nullo.
:::

::: proof
Per l'@eq:intx-disc-change, basta dimostrarlo per una base. Per il teorema dell'elemento primitivo (@thm:sepn-primitive-element), $L = K(\alpha)$ per un opportuno $\alpha$. Prendiamo la base $1, \alpha, \dots, \alpha^{n-1}$. Siano $\alpha_1, \dots, \alpha_n$ le radici di $m_\alpha$ in un campo di spezzamento $M$. Sono distinte poiché $L/K$ è separabile. Per la @prop:fext-operator-minpoly, il polinomio caratteristico di $\mu_\alpha$ è $m_\alpha$. Su $M$, l'operatore $\mu_\alpha$ ha gli $n$ autovalori distinti $\alpha_i$, quindi è diagonalizzabile, e $\mu_\alpha^h = \mu_{\alpha^h}$ ha autovalori $\alpha_i^h$. Dunque
$$ \operatorname{Tr}(\alpha^h) = \alpha_1^h + \dots + \alpha_n^h . $$
Sia $V$ la matrice di Vandermonde con elementi $V_{ij} = \alpha_i^{j}$ per $1 \le i \le n$ e $0 \le j \le n - 1$. Allora $\operatorname{Tr}(\alpha^{j}\alpha^{l}) = \sum_i \alpha_i^{j}\alpha_i^{l}$ è l'elemento $(j, l)$ di $V^{\mathsf T}V$. Quindi il discriminante è $\det(V)^2 = \prod_{i < j} (\alpha_j - \alpha_i)^2$, che è non nullo.
:::

::: lean lem:intx-trace-form
:::

Qui la separabilità è necessaria. Per $K = \mathbb{F}_p(t)$ e $L = K(t^{1/p})$, ogni elemento di $L$ ha traccia $0$. Ogni potenza di $\alpha = t^{1/p}$ oppure appartiene a $K$, con traccia $p\,\alpha^h = 0$, oppure ha polinomio minimo $x^p - t^h$, con traccia $0$.

## Il teorema

::: theorem thm:intx-finite-closure (La chiusura integrale è finita)
Sia $A$ un dominio noetheriano integralmente chiuso con campo delle frazioni $K$ e sia $L/K$ un'estensione finita separabile. Allora la chiusura integrale $B$ di $A$ in $L$ è un $A$-modulo finito. In particolare $B$ è un anello noetheriano.
:::

::: proof
Per il @lem:intx-denominators, $L$ ha una $K$-base $w_1, \dots, w_n$ contenuta in $B$. Per il @lem:intx-trace-form, l'applicazione $L \to \operatorname{Hom}_K(L, K)$ che manda $y$ in $x \mapsto \operatorname{Tr}(xy)$ è iniettiva. Entrambi gli spazi hanno dimensione $n$, quindi è biiettiva. Esiste quindi una [[dual-basis|base duale]] $w_1^*, \dots, w_n^*$ di $L$ con $\operatorname{Tr}(w_i w_j^*) = 1$ per $i = j$ e $0$ altrimenti.

Sia $b \in B$ e scriviamo $b = \sum_j c_j w_j^*$ con $c_j \in K$. Allora $\operatorname{Tr}(b w_i) = c_i$. Poiché $b w_i \in B$ è intero su $A$, il @lem:intx-trace-integral dà $c_i \in A$. Quindi
$$ B \subseteq A w_1^* + \dots + A w_n^* , $$
un $A$-modulo finitamente generato. Poiché $A$ è noetheriano, il suo sottomodulo $B$ è finitamente generato (@prop:noeth-fg-module). Ogni ideale di $B$ è un $A$-sottomodulo di $B$, quindi è anch'esso finitamente generato, e $B$ è un anello noetheriano.
:::

::: lean thm:intx-finite-closure
:::

Per $A = \mathbb{Z}$ e $L$ un campo numerico, $B$ è l'*anello degli interi* $\mathcal{O}_L$. È un sottomodulo di un $\mathbb{Z}$-modulo libero di rango $n$ e contiene la base $w_i$, quindi è libero di rango $n$ (@thm:snf-submodule-free). Il Capitolo 10 mostra che $\mathcal{O}_L$ è un dominio di Dedekind, e questo teorema è il passo che gli dà una base finita.

## Il discriminante di un anello quadratico

Per una $\mathbb{Z}$-base di un anello $R \subseteq L$, il discriminante non dipende dalla base. Due basi differiscono per una matrice intera $P$ con inversa intera, quindi $\det P = \pm 1$, e l'@eq:intx-disc-change dà lo stesso valore. Si scrive $\operatorname{disc} R$.

::: proposition prop:intx-discriminant (Discriminanti di anelli quadratici)
Sia $d \ne 0, 1$ un intero privo di quadrati.

1. $\operatorname{disc}\mathbb{Z}[\sqrt d] = 4d$.
2. Per $d \equiv 1 \pmod 4$, $\operatorname{disc}\mathbb{Z}\bigl[\tfrac{1 + \sqrt d}{2}\bigr] = d$.
3. Se $R' \subseteq R$ hanno entrambi $\mathbb{Z}$-basi con $n$ elementi e $R'$ ha indice $m$ in $R$, allora $\operatorname{disc} R' = m^2 \operatorname{disc} R$.
:::

::: proof
1. $\operatorname{Tr}(1) = 2$, $\operatorname{Tr}(\sqrt d) = 0$ e $\operatorname{Tr}(d) = 2d$, quindi la matrice è $\begin{pmatrix} 2 & 0 \\ 0 & 2d \end{pmatrix}$ con determinante $4d$.
2. Per $\omega = (1 + \sqrt d)/2$, $\operatorname{Tr}(\omega) = 1$ e $\omega^2 = (1 + d + 2\sqrt d)/4$ ha traccia $(1 + d)/2$. Il determinante di $\begin{pmatrix} 2 & 1 \\ 1 & (1 + d)/2 \end{pmatrix}$ è $1 + d - 1 = d$.
3. Una base di $R'$ è $P$ volte una base di $R$ per una matrice intera $P$ con $|\det P| = m$. Per vederlo, riduciamo $P$ alla sua forma normale di Smith (@thm:snf-smith): l'indice $m$ è il prodotto degli elementi diagonali. Poi applichiamo l'@eq:intx-disc-change.
:::

::: lean prop:intx-discriminant
:::

Quindi il discriminante della chiusura integrale di $\mathbb{Z}$ in $\mathbb{Q}(\sqrt d)$ è $d$ quando $d \equiv 1 \pmod 4$, e $4d$ altrimenti. L'anello $\mathbb{Z}[\sqrt{-3}]$ ha $\operatorname{disc} = -12 = 2^2 \cdot (-3)$, e il punto 3 conferma che ha indice $2$ in $\mathbb{Z}[\omega]$. Il discriminante dà un criterio. Se $\operatorname{disc} R$ è privo di quadrati, allora $R$ è tutto l'anello degli interi, poiché un anello più grande di indice $m > 1$ introdurrebbe il fattore $m^2$. Il viceversa non vale: $\mathbb{Z}[i]$ è integralmente chiuso, e $\operatorname{disc}\mathbb{Z}[i] = -4$.

La base duale si può disegnare con un reticolo (@fig:intx-trace). Per $\mathbb{Z}[i]$ e $x = a + bi$, $y = c + ei$, la forma traccia è $\operatorname{Tr}(xy) = 2(ac - be)$. La base duale di $1, i$ è $1/2, -i/2$, e il reticolo duale $\tfrac12\mathbb{Z}[i]$ contiene $\mathbb{Z}[i]$ con indice $4 = |\operatorname{disc}\mathbb{Z}[i]|$. Questo vale in generale: poiché $w_i = \sum_j \operatorname{Tr}(w_i w_j) w_j^*$, la matrice che dalla base duale dà la base è $G$, e l'indice è $|\det G|$.

::: figure fig:intx-trace {fig=a7-intx-trace width=0.6}
La forma traccia di $\mathbb{Z}[i]$. I punti pieni sono $\mathbb{Z}[i]$. I punti pieni e vuoti insieme formano il reticolo duale $\tfrac12\mathbb{Z}[i]$ degli $y$ con $\operatorname{Tr}(xy) \in \mathbb{Z}$ per ogni $x \in \mathbb{Z}[i]$. Le frecce mostrano la base duale $1/2$ e $-i/2$. Il quadrato ombreggiato di lato $1$, senza i lati superiore e destro, contiene $4$ punti del reticolo duale, uno per ogni classe laterale di $\mathbb{Z}[i]$.
:::

Il programma seguente calcola il discriminante di una base di un anello quadratico a partire dalla forma traccia, con calcoli esatti sui numeri razionali. I test verificano $-4$ per $\mathbb{Z}[i]$, $-20$ per $\mathbb{Z}[\sqrt{-5}]$, $-12$ per $\mathbb{Z}[\sqrt{-3}]$, $-3$ per $\mathbb{Z}[\omega]$, $8$ per $\mathbb{Z}[\sqrt 2]$ e $5$ per $\mathbb{Z}[(1 + \sqrt 5)/2]$.

::: algorithm alg:intx-discriminant (Il discriminante di un anello quadratico)
Ingressi: due numeri $w_0, w_1$ di $\mathbb{Q}(\sqrt d)$, una $\mathbb{Z}$-base di un anello. Uscita: $\det(\operatorname{Tr}(w_i w_j))$.

```go file=examples/A7/integral/integral.go region=discriminant
var m [2][2]*big.Rat
for i := range 2 {
    for j := range 2 {
        m[i][j] = Trace(Mul(w[i], w[j])) // the trace form on the basis
    }
}
det := new(big.Rat).Mul(m[0][0], m[1][1])
return det.Sub(det, new(big.Rat).Mul(m[0][1], m[1][0]))
```
:::

::: check chk:intx-finite
1. Calcola $\operatorname{disc}\mathbb{Z}[2i]$ e confrontalo con $\operatorname{disc}\mathbb{Z}[i]$.
2. In $\mathbb{Q}(\sqrt 2)$, trova la base duale di $1, \sqrt 2$ rispetto alla forma traccia.
3. Perché il @lem:intx-trace-integral richiede che $A$ sia integralmente chiuso? Prova con $A = \mathbb{Z}[\sqrt{-3}]$, $L = \mathbb{Q}(\sqrt{-3})$ e $y = \omega$.
:::
