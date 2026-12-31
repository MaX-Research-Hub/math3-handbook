---
title: Tre modi di fattorizzare una matrice
source: content/G12-lie-groups/11-noncompact-groups/01-ncss-opening.md
source_hash: "6a0b4b05"
translator: agent
reviewed_by: ""
---

Sia $G = SL(2, \mathbb{R})$. Ha il sottogruppo $K = SO(2)$ delle rotazioni, il sottogruppo $A$ delle matrici diagonali con elementi positivi e il sottogruppo $N$ delle matrici $\begin{pmatrix} 1 & x \\ 0 & 1 \end{pmatrix}$.

::: example ex:ncss-three (Una matrice, tre fattorizzazioni)
Sia $g = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$.

*Rotazione, diagonale, triangolare.* La prima colonna ha lunghezza $\sqrt5$. La rotazione $k$ che porta $e_1$ nella sua direzione dà
$$ g = kan = \begin{pmatrix} 0.8944 & -0.4472 \\ 0.4472 & 0.8944 \end{pmatrix} \begin{pmatrix} 2.2361 & 0 \\ 0 & 0.4472 \end{pmatrix} \begin{pmatrix} 1 & 0.6 \\ 0 & 1 \end{pmatrix} . $$ {#eq:ncss-kan}
Qui $k = \frac{1}{\sqrt5}\begin{pmatrix} 2 & -1 \\ 1 & 2 \end{pmatrix}$, $a = \operatorname{diag}(\sqrt5, \frac{1}{\sqrt5})$ e $n$ ha elemento $\frac35$.

*Rotazione per matrice positiva.* Per la decomposizione polare (@thm:spec-polar) $g = kp$, dove $p$ è la radice quadrata positiva di $g^Tg$. La nostra $g$ è se stessa simmetrica con autovalori positivi, quindi qui $p = g$ e $k = 1$.

*Rotazione, diagonale, rotazione.* Gli autovalori di $g$ sono $\frac{3 \pm \sqrt5}{2}$ e $g = kDk^{-1}$ con
$$ D = \operatorname{diag}(2.6180, 0.3820) = \exp\operatorname{diag}(0.9624, -0.9624) . $$ {#eq:ncss-kdk}
Il numero $2.6180$ è $\varphi^2$, dove $\varphi = \frac{1 + \sqrt5}{2}$ è il rapporto aureo, e $0.9624 = 2\log\varphi$.
:::

Le due matrici diagonali sono diverse. Quella nell'@eq:ncss-kan ha la lunghezza di una colonna, mentre quella nell'@eq:ncss-kdk ha i semiassi dell'ellisse $g(S^1)$.

Ogni fattorizzazione dice qualcosa di diverso sul moto $\tau \mapsto \frac{2\tau + 1}{\tau + 1}$ del semipiano superiore. Il punto $i$ va in $g(i) = \frac{2i + 1}{i + 1} = \frac{3 + i}{2}$. Nell'@eq:ncss-kan il fattore $n$ porta $i$ in $i + 0.6$ lungo una retta orizzontale. Poi $a$ moltiplica per $5$ e dà $3 + 5i$. Infine $k$ ruota attorno al suo punto fisso $i$. Nell'@eq:ncss-kdk il primo fattore fissa $i$ e $D$ lo porta verticalmente in $\varphi^4i$. L'ultimo fattore ruota di nuovo attorno a $i$. Quindi $i$ si muove di distanza iperbolica $4\log\varphi = 1.9248$, il doppio dell'elemento di $\log D$.

## Il contesto {#sec:ncss-setting}

In questo capitolo $\mathfrak{g} \ne 0$ è un algebra di Lie reale semisemplice di dimensione finita con la forma di Killing $\kappa$. La lettera $G$ denota un gruppo di Lie connesso con algebra di Lie $\mathfrak{g}$. Noi *non* supponi che $G$ sia un gruppo di matrici, né che il suo centro $Z(G)$ sia finito. Se un enunciato richiede una di queste ipotesi, lo dice. Il centro è discreto, poiché il centro di $\mathfrak{g}$ è $0$. L'applicazione $\operatorname{Ad} \colon G \to \operatorname{Aut}(\mathfrak{g})$ ha nucleo $Z(G)$ (@cor:gliea-center).

Tre gruppi mettono alla prova ogni teorema.

1. $SL(2, \mathbb{R})$, oppure il suo quoziente per $\pm 1$. Qui possiamo calcolare tutto.
2. Il rivestimento universale $\widetilde{SL}(2, \mathbb{R})$. Il suo centro è ciclico infinito e non è un gruppo di matrici (@thm:lcor-not-matrix). Il gruppo $K$ dei teoremi sarà $\mathbb{R}$, che non è compatto.
3. Un gruppo compatto come $SU(2)$. Lì $K = G$ e gli altri fattori sono banali. Un prodotto come $SU(2) \times SL(2, \mathbb{R})$ ha un fattore semplice compatto e uno non compatto.

Nel Capitolo 8 la lettera $\Phi$ denota le radici di un toro massimale. In questo capitolo denota le radici ristrette della Sezione 11.4.

::: check chk:ncss-opening
1. Trova le matrici $k$, $a$, $n$ per $g = \begin{pmatrix} 0 & -1 \\ 1 & 1 \end{pmatrix}$.
2. Trova $k_1$, $D$, $k_2$ per $g = \begin{pmatrix} 0 & -2 \\ \frac12 & 0 \end{pmatrix}$, con una matrice diagonale $D$ il cui primo elemento sia almeno $1$.
3. Di quanto $\operatorname{diag}(e^t, e^{-t})$ sposta il punto $i$?
:::
