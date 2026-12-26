---
title: Le applicazioni lineari
source: content/N6-measure/11-change-of-variables-rn/01-cvar-linear.md
source_hash: "4377cdd3"
translator: agent
reviewed_by: ""
---

Un'applicazione lineare $T : \mathbb{R}^n \to \mathbb{R}^n$ trasforma il cubo unitario in un parallelepipedo, e A1 ha mostrato che il suo volume è $|\det T|$ (@thm:det-volume). N2 ha esteso questo risultato agli insiemi misurabili secondo Jordan (@thm:linear-change-volume), e su insiemi di questo tipo il contenuto di Jordan coincide con la misura di Lebesgue (@prop:omeas-jordan). Qui dimostriamo il risultato per tutti gli insiemi misurabili secondo Lebesgue. Cominciamo con due applicazioni del piano, nella @fig:cvar-linear.

::: example ex:cvar-shear-scaling
Il taglio $S(x, y) = (x + y, y)$ trasforma il quadrato unitario $[0, 1]^2$ nel parallelogramma di vertici $(0, 0)$, $(1, 0)$, $(2, 1)$ e $(1, 1)$. La retta all'altezza $y$ interseca il quadrato in un segmento di lunghezza $1$, e $S$ sposta questo segmento verso destra di $y$. Quindi ogni sezione orizzontale dell'immagine ha lunghezza $1$, e per il teorema di Tonelli l'area dell'immagine è $1 = \det S$. La dilatazione $D(x, y) = (2x, 1.5y)$ trasforma il quadrato nel rettangolo $[0, 2] \times [0, 1.5]$, di area $3 = \det D$.
:::

::: figure fig:cvar-linear {fig=n6-cvar-linear width=0.85}
Il quadrato unitario (contorno) e le sue immagini tramite il taglio $S$ (a sinistra) e la dilatazione $D$ (a destra) dell'@ex:cvar-shear-scaling. In entrambi i casi l'area è $|\det|$.
:::

::: theorem thm:cvar-linear (Cambio lineare di variabili)
Sia $T : \mathbb{R}^n \to \mathbb{R}^n$ lineare e sia $E \subseteq \mathbb{R}^n$ misurabile secondo Lebesgue. Allora $T(E)$ è misurabile secondo Lebesgue e
$$ m(T(E)) = |\det T| \, m(E) . $$ {#eq:cvar-linear}
:::

La dimostrazione scompone $T$ in applicazioni elementari. Una matrice elementare (@def:elementary-matrix) scambia due coordinate, moltiplica una coordinata per un numero $c \ne 0$ oppure aggiunge $c$ volte una coordinata a un'altra. La @fig:cvar-elementary mostra un'applicazione di ciascun tipo.

::: figure fig:cvar-elementary {fig=n6-cvar-elementary width=0.95}
Il quadrato $[1, 2] \times [0.25, 1.25]$ (tratteggiato) e la sua immagine (colorata) tramite tre applicazioni elementari. La freccia è l'immagine del lato inferiore. (a) Lo scambio $(x, y) \mapsto (y, x)$, con $|\det| = 1$. (b) La dilatazione $(x, y) \mapsto (2x, y)$, con $|\det| = 2$. (c) Il taglio $(x, y) \mapsto (x, y + x)$, con $|\det| = 1$.
:::

::: proof
La dimostrazione ha quattro passi. Una $T$ non invertibile manda tutto in un iperpiano, che ha misura nulla. Una $T$ invertibile moltiplica le misure di Borel per una costante $c_T$. Le costanti si moltiplicano, quindi basta considerare le applicazioni elementari. Gli insiemi di misura nulla estendono poi il risultato a tutti gli insiemi misurabili.

Supponiamo dapprima $\det T = 0$. Allora $T(\mathbb{R}^n)$ è contenuto in un iperpiano $H = \{ y : a \cdot y = 0 \}$ con $a \ne 0$. Supponiamo $a_n \ne 0$. Per $y_1, \dots, y_{n-1}$ fissati, la sezione di $H$ nella direzione di $y_n$ è un punto, di misura $0$. Quindi $m(H) = 0$ per il teorema di Tonelli (@thm:fub-tonelli), e il sottoinsieme $T(E)$ di $H$ è misurabile con misura $0$, poiché la misura di Lebesgue è completa.

Ora sia $T$ invertibile. Allora $T$ è un omeomorfismo, quindi trasforma gli insiemi di Borel in insiemi di Borel. Per un insieme di Borel $B$ poniamo $\mu(B) = m(T(B))$. Poiché $T$ è iniettiva, $\mu$ è una misura. Poiché $T(B + x) = T(B) + T(x)$, $\mu$ è invariante per traslazioni. L'insieme $T((0, 1]^n)$ è limitato, quindi $\mu((0, 1]^n) < \infty$. Per il @thm:omeas-translation-unique esiste un numero $c_T \ge 0$ tale che $m(T(B)) = c_T \, m(B)$ per ogni insieme di Borel $B$.

Per $S$ e $T$ invertibili si ha $m(ST(B)) = c_S c_T \, m(B)$, quindi $c_{ST} = c_S c_T$. Inoltre $|\det ST| = |\det S| \, |\det T|$ (@thm:det-product). Ogni matrice invertibile è prodotto di matrici elementari (@thm:invertible-elementary), quindi basta dimostrare che $c_T = |\det T|$ per una $T$ elementare. Uno scambio manda $(0, 1]^n$ in se stesso, quindi $c_T = 1$. La moltiplicazione di una coordinata per $c$ manda $(0, 1]^n$ in una scatola con un lato $|c|$ e gli altri uguali a $1$, quindi $c_T = |c|$. Sia $T$ l'applicazione che aggiunge $c x_j$ a $x_i$ con $i \ne j$. Fissiamo tutte le coordinate tranne $x_i$. La sezione di $T((0, 1]^n)$ nella direzione di $x_i$ è un intervallo di lunghezza $1$, traslato di $c x_j$. Quindi $c_T = 1$ per il teorema di Tonelli.

Infine, sia $E$ misurabile. La dimostrazione del @thm:omeas-regularity vale in $\mathbb{R}^n$ (@sec:omeas-rn), quindi $E = B \cup N$ con $B$ insieme $F_\sigma$ e $m(N) = 0$. Esiste un insieme di Borel $Z \supseteq N$ con $m(Z) = 0$. Allora $m(T(Z)) = c_T \cdot 0 = 0$, quindi $T(N)$ è un insieme di misura nulla. Dunque $T(E) = T(B) \cup T(N)$ è misurabile e $m(T(E)) = m(T(B)) = |\det T| \, m(E)$.
:::

Il teorema comprende anche insiemi che non sono misurabili secondo Jordan, come l'insieme dei punti di $[0, 1]^n$ a coordinate razionali. Un'applicazione ortogonale conserva le distanze e conserva anche la misura di Lebesgue.

::: proposition prop:cvar-rotation (Le rotazioni conservano la misura di Lebesgue)
Sia $R : \mathbb{R}^n \to \mathbb{R}^n$ lineare con $|Rx| = |x|$ per ogni $x$. Allora $m(R(E)) = m(E)$ per ogni insieme misurabile $E$.
:::

::: proof
L'applicazione $R$ è iniettiva e trasforma la palla unitaria aperta $B(0, 1)$ in se stessa. Per l'@eq:cvar-linear, $m(B(0, 1)) = |\det R| \, m(B(0, 1))$, e $0 < m(B(0, 1)) < \infty$. Quindi $|\det R| = 1$.
:::

::: check chk:cvar-linear
1. Calcola l'area dell'immagine del disco $\{ x^2 + y^2 \le 1 \}$ mediante $T(x, y) = (3x, x + 2y)$.
2. Perché $T(\mathbb{R}^2)$ è un insieme di misura nulla per $T(x, y) = (x + y, 2x + 2y)$?
3. Lo scambio $T(x, y) = (y, x)$ ha $\det T = -1$. Trova $m(T(E))$ in termini di $m(E)$.
:::
