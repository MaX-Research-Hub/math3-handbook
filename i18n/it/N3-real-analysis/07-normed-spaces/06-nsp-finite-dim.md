---
title: Spazi normati di dimensione finita
source: content/N3-real-analysis/07-normed-spaces/06-nsp-finite-dim.md
source_hash: "349ee304"
translator: agent
reviewed_by: ""
---

Negli spazi di funzioni due norme possono dare successioni convergenti diverse, e un'applicazione lineare può non essere continua. Su $\mathbb{R}^n$ nessuna di queste cose può accadere. Questa sezione spiega il perché, con la compattezza della sfera, e mostra che la compattezza della palla unitaria vale esattamente in dimensione finita.

Un elenco $e_1, \dots, e_n$ di vettori di $V$ è una [base]{.idx} di $V$ quando ogni $x \in V$ è una somma $x = c_1 e_1 + \dots + c_n e_n$ con un solo elenco di numeri reali $c_1, \dots, c_n$, le coordinate di $x$. Uno spazio vettoriale con una base finita è uno spazio di dimensione finita, e tutte le sue basi hanno lo stesso numero $n$ di vettori, la sua [dimensione]{.idx}. Le coordinate identificano $V$ con $\mathbb{R}^n$: l'applicazione $c \mapsto \sum c_k e_k$ è una biiezione lineare da $\mathbb{R}^n$ a $V$. Gli spazi $\ell^1$ e $C[0, 1]$ non sono di dimensione finita. Per esempio, le funzioni $1, x, x^2, \dots$ di $C[0, 1]$ sono linearmente indipendenti: una somma $\sum_{k \le n} c_k x^k$ è la funzione nulla solo quando tutti i $c_k$ sono $0$.

::: proposition prop:nsp-norms-equivalent (Norme in dimensione finita)
Su uno spazio vettoriale di dimensione finita, due norme qualsiasi sono equivalenti.
:::

::: proof
Fissiamo una base $e_1, \dots, e_n$ di $V$, e poniamo $\lVert x \rVert_1 = \sum_k |c_k|$ per $x = \sum_k c_k e_k$. Questa è una norma su $V$. L'equivalenza tra norme è una relazione di equivalenza, quindi basta mostrare che ogni norma $\lVert \cdot \rVert$ su $V$ è equivalente a $\lVert \cdot \rVert_1$. Sia $B = \max_k \lVert e_k \rVert$. La disuguaglianza triangolare dà
$$ \lVert x \rVert \le \sum_k |c_k| \, \lVert e_k \rVert \le B \lVert x \rVert_1 . $$
Per l'altra disuguaglianza, poniamo $\varphi(c) = \lVert \sum_k c_k e_k \rVert$ per $c \in \mathbb{R}^n$. Per la stessa disuguaglianza e per la @prop:nsp-norm-metric, $|\varphi(c) - \varphi(c')| \le B \sum_k |c_k - c_k'|$. Quindi $\varphi$ è continua su $\mathbb{R}^n$ munito della norma $\lVert \cdot \rVert_1$. La sfera $S = \{ c \in \mathbb{R}^n : \sum_k |c_k| = 1 \}$ è chiusa e limitata, e le norme $\lVert \cdot \rVert_1$ e $\lVert \cdot \rVert_2$ di $\mathbb{R}^n$ sono equivalenti. Quindi $S$ è compatta per il @thm:cpt-heine-borel. Per il @thm:mcont-extreme-value, $\varphi$ ammette un minimo $a$ su $S$ in un punto $c$. Allora $a > 0$, poiché $\sum_k c_k e_k \ne 0$ per $c \ne 0$. Per $x \ne 0$ il vettore $x/\lVert x \rVert_1$ ha le coordinate in $S$, quindi $\lVert x \rVert \ge a \lVert x \rVert_1$.
:::

::: corollary cor:nsp-finite-dim (Conseguenze)
Sia $V$ uno spazio normato di dimensione finita.

1. Lo spazio $V$ è completo.
2. Ogni sottospazio di dimensione finita di uno spazio normato $W$ è un insieme chiuso di $W$.
3. Ogni applicazione lineare da $V$ a uno spazio normato è limitata.
4. Un sottoinsieme di $V$ è compatto esattamente quando è chiuso e limitato.
:::

::: proof
Sia $\Phi(c) = \sum_k c_k e_k$ per una base di $V$. Per la @prop:nsp-norms-equivalent esistono $a, b > 0$ tali che $a \lVert c \rVert_1 \le \lVert \Phi(c) \rVert \le b \lVert c \rVert_1$. Quindi $\Phi$ e la sua inversa sono applicazioni lipschitziane. Esse mandano successioni di Cauchy in successioni di Cauchy, successioni convergenti in successioni convergenti e insiemi limitati in insiemi limitati. Il punto 1 segue dalla completezza di $\mathbb{R}^n$ (@prop:cmpl-rm-complete). Il punto 2 segue dal punto 1 e dal @thm:cmpl-closed-subspace. Per il punto 3, sia $T$ lineare. Allora
$$ \lVert Tx \rVert \le \sum_k |c_k| \, \lVert Te_k \rVert \le \Big( \max_k \lVert Te_k \rVert \Big) \lVert x \rVert_1 \le \frac{\max_k \lVert Te_k \rVert}{a} \lVert x \rVert . $$
Per il punto 4, sia $A \subseteq V$ chiuso e limitato. La controimmagine di $A$ tramite $\Phi$ è chiusa e limitata in $\mathbb{R}^n$, quindi è compatta per il @thm:cpt-heine-borel. La sua immagine $A$ tramite $\Phi$ è compatta per il @thm:mcont-compact-image. Gli insiemi compatti sono chiusi e limitati in ogni spazio metrico, per la @prop:cpt-closed-bounded.
:::

::: lean cor:nsp-finite-dim
:::

## Lemma di Riesz

In dimensione infinita il punto 4 non vale. In $\ell^2$ i versori $e_k$ soddisfano $d_2(e_j, e_k) = \sqrt 2$ per $j \ne k$, e quindi la palla unitaria chiusa non è compatta (@prop:cpt-l2-ball). Quella dimostrazione usa gli angoli retti tra i $e_k$. Uno spazio normato generale non ha angoli, e il lemma seguente li sostituisce.

::: theorem thm:nsp-riesz-lemma (Lemma di Riesz)
Sia $V$ uno spazio normato, sia $Y$ un sottospazio chiuso con $Y \ne V$, e sia $0 < \theta < 1$. Esiste allora un $x \in V$ con $\lVert x \rVert = 1$ e $\lVert x - y \rVert \ge \theta$ per ogni $y \in Y$.
:::

::: proof
Prendiamo $v \in V$ fuori da $Y$, e sia $d = \inf_{y \in Y} \lVert v - y \rVert$ la sua distanza da $Y$. Allora $d > 0$: altrimenti ci sarebbero punti di $Y$ arbitrariamente vicini a $v$, e $v$ apparterrebbe alla chiusura di $Y$, che è $Y$. Poiché $d/\theta > d$, esiste un $y_0 \in Y$ con $\lVert v - y_0 \rVert \le d/\theta$. Poniamo $x = (v - y_0)/\lVert v - y_0 \rVert$, quindi $\lVert x \rVert = 1$. Per $y \in Y$ il vettore $y' = y_0 + \lVert v - y_0 \rVert \, y$ appartiene a $Y$, e
$$ \lVert x - y \rVert = \frac{\lVert v - y' \rVert}{\lVert v - y_0 \rVert} \ge \frac{d}{d/\theta} = \theta . $$
:::

::: lean thm:nsp-riesz-lemma
:::

La @fig:nsp-riesz-lemma mostra la dimostrazione nel piano con la norma $\lVert \cdot \rVert_\infty$, dove la sfera unitaria è un quadrato.

::: figure fig:nsp-riesz-lemma {fig=n3-nsp-riesz-lemma width=0.55}
La dimostrazione del lemma di Riesz in $\mathbb{R}^2$ con la norma del massimo, per una retta $Y$ e $\theta = 0.6$. La banda colorata contiene i punti a distanza minore di $\theta$ da $Y$. Il punto $y_0 \in Y$ soddisfa $\lVert v - y_0 \rVert \le d/\theta$, e il versore $x$ nella direzione di $v - y_0$ sta sul quadrato, fuori dalla banda.
:::

::: corollary cor:nsp-compact-ball (Quando la palla unitaria è compatta)
La palla unitaria chiusa $\{ x \in V : \lVert x \rVert \le 1 \}$ di uno spazio normato $V$ è compatta esattamente quando $V$ è di dimensione finita.
:::

::: proof
Se $V$ è di dimensione finita, la palla è chiusa e limitata, ed è compatta per il @cor:nsp-finite-dim. Sia $V$ di dimensione infinita. Prendiamo un $x_1$ qualsiasi con $\lVert x_1 \rVert = 1$. Supponiamo che siano scelti $x_1, \dots, x_n$. Le loro combinazioni lineari a coefficienti reali formano un sottospazio di dimensione finita $Y_n$, che è chiuso per il @cor:nsp-finite-dim, e $Y_n \ne V$. Il lemma di Riesz con $\theta = \tfrac12$ dà un $x_{n+1}$ con $\lVert x_{n+1} \rVert = 1$ e $\lVert x_{n+1} - y \rVert \ge \tfrac12$ per ogni $y \in Y_n$, in particolare per $y = x_1, \dots, x_n$. La successione $(x_n)$ nella palla unitaria soddisfa $\lVert x_n - x_m \rVert \ge \tfrac12$ per $m \ne n$, quindi nessuna sottosuccessione è una successione di Cauchy e nessuna converge. Per il @thm:cpt-sequential-equivalence la palla non è compatta.
:::

::: lean cor:nsp-compact-ball
:::

Quindi gli insiemi chiusi e limitati di $C[0, 1]$, $\ell^1$ e $c_0$ non sono sempre compatti, e una funzione continua su un insieme di questo tipo può non avere massimo. Il Capitolo 10 descrive gli insiemi compatti di $C(K)$: per il teorema di Arzelà-Ascoli, sono gli insiemi chiusi, limitati ed equicontinui.

::: check chk:nsp-finite-dim
1. Trova le migliori costanti $a$ e $b$ tali che $a \lVert x \rVert_1 \le \lVert x \rVert_\infty \le b \lVert x \rVert_1$ su $\mathbb{R}^3$.
2. Sia $V$ lo spazio dei polinomi di grado al più $2$ su $[0, 1]$. L'applicazione $p \mapsto p'$ è limitata su $V$ con la norma del sup?
3. In $\ell^\infty$, sia $Y$ il sottospazio delle successioni con $x_1 = 0$. Trova un versore $x$ con $\lVert x - y \rVert_\infty \ge 1$ per ogni $y \in Y$.
:::

## Norme su $\mathbb{R}^n$ e matrici {#sec:nsp-link-n2 link=N2,A1}

Questo capitolo riprende il Capitolo 1 di N2 per spazi generali. N2 definisce una [[norm|norma]] su $\mathbb{R}^n$ (@def:rn-norm) e norme equivalenti (@def:equivalent-norms). Dimostra che tutte le norme su $\mathbb{R}^n$ sono equivalenti (@thm:norms-equivalent) mediante il teorema di Bolzano-Weierstrass, coordinata per coordinata. La @prop:nsp-norms-equivalent estende ciò a ogni spazio di dimensione finita, usando la compattezza di una sfera al posto delle successioni. La [[operator-norm|norma operatore]] di una matrice (@def:operator-norm), la disuguaglianza $\lVert Ax \rVert \le \lVert A \rVert \, \lVert x \rVert$ (@prop:operator-norm-bound) e la continuità delle applicazioni lineari di $\mathbb{R}^n$ (@prop:linear-maps-continuous) sono il caso $V = \mathbb{R}^n$ della @def:nsp-operator-norm e del @cor:nsp-finite-dim. N2 le usa per la derivata di un'applicazione di $\mathbb{R}^n$, mentre il Capitolo 11 di questo volume usa $L(V, W)$ per la derivata di un'applicazione tra spazi di Banach.

Gli spazi vettoriali di questo capitolo sono gli [[vector-space|spazi vettoriali]] di A1 (@def:vector-space), sul campo $\mathbb{R}$. A1 definisce i sottospazi (@def:subspace), le basi (@def:basis) e la dimensione (@def:dimension), e dimostra che tutte le basi di uno spazio di dimensione finita hanno la stessa cardinalità. La [[linear-map|applicazione lineare]] di A1 (@def:linear-map) è l'applicazione lineare della @sec:nsp-operators. A1 lavora con tutte le applicazioni lineari. In dimensione infinita la classe utile è quella delle applicazioni lineari limitate, perché solo queste sono continue.
