---
title: Forma canonica vicino a un punto regolare
source: content/G4-manifolds/05-vector-fields-flows/07-vff-canonical.md
source_hash: "75e81f72"
translator: agent
reviewed_by: ""
---

Un punto $p$ con $X_p \ne 0$ è un punto regolare del campo $X$, e un punto con $X_p = 0$ è un punto singolare. Vicino a un punto regolare ogni campo ha lo stesso aspetto: dopo un cambio di carta è il campo costante $\partial/\partial x^1$. Le curve integrali diventano le rette parallele con $x^2, \dots, x^n$ costanti, come nella @fig:vff-flow-box.

::: theorem thm:vff-flow-box (Teorema della scatola di flusso) {lean="none: the proof needs the inverse function theorem for manifolds, which Mathlib does not have"}
Sia $X$ un campo vettoriale liscio su $M$ e sia $p \in M$ con $X_p \ne 0$. Esiste una carta liscia $(U, (x^i))$ in $p$ in cui $X = \partial/\partial x^1$ su $U$.
:::

::: proof
Scegli una carta $(V, (y^i))$ con $y(p) = \mathbf{0}$. Dopo un cambio lineare di coordinate possiamo supporre $X_p = \partial/\partial y^1|_p$. Sia $\theta$ il flusso di $X$. Per il @thm:vff-fundamental-flows esistono un $\varepsilon > 0$ e un insieme aperto $W \ni \mathbf{0}$ di $\mathbb{R}^{n - 1}$ tali che
$$ \psi(t, u^2, \dots, u^n) = \theta_t\big( y^{-1}(0, u^2, \dots, u^n) \big) $$
sia definita e liscia su $(-\varepsilon, \varepsilon) \times W$. La curva $t \mapsto \psi(t, \mathbf{u})$ è una curva integrale, quindi
$$ d\psi_{(t, \mathbf{u})}\Big( \frac{\partial}{\partial t} \Big) = X_{\psi(t, \mathbf{u})} . $$ {#eq:vff-flow-box}
Nell'origine, $\psi(0, \mathbf{u}) = y^{-1}(0, \mathbf{u})$ dà $d\psi(\partial/\partial u^j) = \partial/\partial y^j|_p$ per $j \ge 2$, e l'@eq:vff-flow-box dà $d\psi(\partial/\partial t) = X_p = \partial/\partial y^1|_p$. Quindi $d\psi_{\mathbf{0}}$ è invertibile. Per il @thm:tgt-inverse-function, $\psi$ è un diffeomorfismo di un intorno $N$ di $\mathbf{0}$ su un insieme aperto $U \ni p$. Sia $x = \psi^{-1} \colon U \to N$, con $x^1 = t$. Allora $\psi$ è l'inversa della carta $x$, e $d\psi(\partial/\partial t) = \partial/\partial x^1$ per definizione dei campi coordinati. Con l'@eq:vff-flow-box, $X = \partial/\partial x^1$ su $U$.
:::

La carta è una **scatola di flusso**: la coordinata $x^1$ è il tempo lungo le curve, misurato a partire dalla sezione $x^1 = 0$, e le altre coordinate indicano su quale curva si trova un punto. Il teorema è chiamato anche teorema di raddrizzamento. In un punto singolare, dove la curva è costante, non c'è niente di simile.

::: example ex:vff-polar (Una scatola di flusso del campo di rotazione)
Su $\mathbb{R}^2 \setminus \{\mathbf{0}\}$, considera il campo di rotazione $X = -y \, \partial/\partial x + x \, \partial/\partial y$ e $p = (1, 0)$. Usa la sezione $\{ (s, 0) : s > 0 \}$ passante per $p$. La costruzione dà
$$ \psi(t, s) = \theta_t(s, 0) = (s\cos t, \ s\sin t) , $$
cioè le coordinate polari. Il suo determinante jacobiano ha modulo $s$, quindi $\psi$ è un diffeomorfismo di $(-\pi, \pi) \times (0, \infty)$ sul piano privato della semiretta $x \le 0$, $y = 0$. Nella carta $(t, s)$ il campo è $\partial/\partial t$, il campo spesso scritto $\partial/\partial\theta$. La @fig:vff-flow-box mostra la scatola $|t| \le 0.6$, $0.6 \le s \le 1.4$.
:::

::: figure fig:vff-flow-box {fig=g4-vff-flow-box width=1.0}
(a) Una scatola di flusso del campo di rotazione vicino a $p = (1, 0)$: gli archi di circonferenza sono le curve integrali, e i segmenti radiali sono le curve con $t$ costante. (b) La stessa scatola nella carta $(t, s)$, il rettangolo $\lvert t \rvert \le 0.6$, $0.6 \le s \le 1.4$, dove il campo è $\partial/\partial t$ e le sue curve sono rette orizzontali.
:::

## Più campi insieme

Si possono raddrizzare più campi insieme? I campi coordinati commutano, poiché $[\partial/\partial x^i, \partial/\partial x^j] = 0$, e sono indipendenti in ogni punto. Quindi due campi $X$ e $Y$ con $[X, Y] \ne 0$ non possono mai essere i primi due campi coordinati di una carta. I campi $\partial/\partial x$ e $x \, \partial/\partial y$ della @sec:vff-bracket sono indipendenti in ogni punto con $x \ne 0$, ma non si possono raddrizzare insieme vicino a un punto di questo tipo. Vale il viceversa: se $X_1, \dots, X_k$ commutano e sono indipendenti in $p$, allora esiste una carta in $p$ tale che $X_i = \partial/\partial x^i$ per $i \le k$. Il Capitolo 11 dimostra questo fatto con il teorema di Frobenius, usando i flussi che commutano del @thm:vff-commuting-flows.

## Punti singolari

In un punto singolare il teorema della scatola di flusso non dice niente, e le curve possono comportarsi in molti modi. I campi lineari su $\mathbb{R}^2$ mostrano i casi principali. Per una matrice $A$, $2 \times 2$, il campo $X(\mathbf{x}) = A\mathbf{x}$ ha flusso $\theta_t(\mathbf{x}) = e^{tA}\mathbf{x}$, con l'esponenziale di matrice, e il suo unico zero è $\mathbf{0}$ quando $A$ è invertibile.

- Una sorgente, $A = I$: le curve $e^t \mathbf{x}$ si allontanano lungo i raggi.
- Un pozzo, $A = -I$: le curve $e^{-t}\mathbf{x}$ convergono verso l'origine.
- Un punto di sella, $A = \operatorname{diag}(1, -1)$: le curve $(e^t x, e^{-t} y)$ sono le iperboli $xy = \text{const}$ e i due assi.
- Un centro, la matrice di rotazione $A = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$: le curve sono circonferenze.

La @fig:vff-singular-points le disegna. I poli del campo di rotazione di $S^2$ sono centri, e il polo sud diventa l'origine del piano nell'@eq:vff-stereographic-rotation.

::: figure fig:vff-singular-points {fig=g4-vff-singular-points width=1.0}
I quattro campi lineari $A\mathbf{x}$ vicino al loro zero nell'origine, con alcune curve integrali $e^{tA}\mathbf{x}_0$: una sorgente ($A = I$), un pozzo ($A = -I$), un punto di sella ($A = \operatorname{diag}(1, -1)$) e un centro (la rotazione di un angolo retto).
:::

Per un campo su una varietà con $X_p = 0$, la parte lineare in $p$ è la matrice $A = D\hat{X}(\hat{p})$ in una carta. Con un cambio di carta passa a una matrice coniugata, vedi l'@exr:vff-linear-part, quindi i suoi autovalori non dipendono dalla carta. Quando nessun autovalore ha parte reale $0$, il teorema di Hartman-Grobman afferma che le curve vicino a $p$ hanno lo stesso aspetto di quelle del campo lineare, a meno di un omeomorfismo. I volumi N4 e N10 trattano queste questioni.

::: check chk:vff-canonical
1. Trova una carta di scatola di flusso per $X = \partial/\partial x + \partial/\partial y$ su $\mathbb{R}^2$.
2. Quale dei quattro disegni della @fig:vff-singular-points ha un campo le cui curve integrali sono tutte chiuse?
3. Il campo $x \, \partial/\partial x$ su $\mathbb{R}$ ha un punto singolare in $0$. Trova una carta di scatola di flusso vicino a $x = 1$.
:::
