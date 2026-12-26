---
title: Mapte proprie
source: content/G1-topology/05-compact-spaces/06-tcpt-proper.md
source_hash: "4227594a"
translator: agent
reviewed_by: ""
---

Un'applicazione continua manda gli insiemi compatti in insiemi compatti. In alcune applicazioni è compatta anche la controimmagine di ogni insieme compatto, e queste si comportano quasi come applicazioni tra spazi compatti.

::: definition def:tcpt-proper (Applicazione propria)
Un'applicazione continua $f \colon X \to Y$ è **propria** quando $f^{-1}(K)$ è compatto per ogni insieme compatto $K \subseteq Y$.
:::

::: lean def:tcpt-proper
:::

Alcuni esempi:

- Un'applicazione continua da uno spazio compatto a uno spazio di Hausdorff è propria. L'insieme $f^{-1}(K)$ è chiuso, poiché $K$ è chiuso, e un sottoinsieme chiuso di uno spazio compatto è compatto.
- L'inclusione di un sottoinsieme chiuso $F$ di $X$ è propria, poiché $F \cap K$ è chiuso in $K$.
- Un'applicazione polinomiale $p \colon \mathbb{R} \to \mathbb{R}$ di grado almeno $1$ è propria. Infatti $|p(x)| \to \infty$ per $|x| \to \infty$, quindi la controimmagine di un insieme limitato è limitata, e la controimmagine di un insieme chiuso è chiusa.
- Un'applicazione costante $\mathbb{R} \to \mathbb{R}$ non è propria, e nemmeno lo è $x \mapsto e^x$: la controimmagine di $[0, 1]$ è $(-\infty, 0]$.

La @fig:tcpt-proper confronta un'applicazione propria con un'applicazione che non è propria.

::: figure fig:tcpt-proper {fig=g1-tcpt-proper width=0.9}
A sinistra: il grafico di $x^3 - x$. La controimmagine dell'intervallo $[-1, 1]$ sull'asse verticale è un insieme limitato e chiuso, indicato sull'asse orizzontale. A destra: il grafico di $\arctan x$. La controimmagine di $[-2, 2]$ è la retta intera, che non è compatta.
:::

::: proposition prop:tcpt-proper-closed (Le applicazioni proprie sono chiuse)
Sia $f \colon X \to Y$ propria e sia $Y$ uno spazio di Hausdorff localmente compatto. Allora $f$ è un'applicazione chiusa.
:::

::: proof
Sia $C \subseteq X$ chiuso e sia $y$ un punto della chiusura di $f(C)$. Scegli $U$ aperto e $K$ compatto con $y \in U \subseteq K$. L'insieme $C \cap f^{-1}(K)$ è chiuso nell'insieme compatto $f^{-1}(K)$, quindi è compatto, e la sua immagine $f(C) \cap K$ è compatta, quindi è chiusa in $Y$. Per ogni insieme aperto $W$ che contiene $y$, anche $W \cap U$ è aperto e contiene $y$, quindi incontra $f(C)$ in un punto di $K$. Quindi $y$ appartiene alla chiusura di $f(C) \cap K$, che è $f(C) \cap K$. Perciò $y \in f(C)$ e $f(C)$ è chiuso.
:::

::: lean prop:tcpt-proper-closed
:::

Un'applicazione propria ha fibre $f^{-1}(y)$ compatte, poiché un punto è compatto. Il viceversa non vale. L'applicazione $\arctan \colon \mathbb{R} \to \mathbb{R}$ è iniettiva, quindi ogni fibra contiene al più un punto, e non è propria. Non è nemmeno chiusa: la sua immagine $(-\pi/2, \pi/2)$ non è chiusa. L'@exr:tcpt-closed-fibres mostra che un'applicazione chiusa con fibre compatte è propria. Quindi le applicazioni proprie sono, per spazi abbastanza buoni, le applicazioni chiuse con fibre compatte.

Le applicazioni proprie si accordano anche con la compattificazione a un punto. Un'applicazione continua $f \colon X \to Y$ si prolunga a $f^* \colon X^* \to Y^*$ con $f^*(\infty) = \infty$. Quando $X$ e $Y$ sono spazi di Hausdorff localmente compatti, $f^*$ è continua esattamente quando $f$ è propria, poiché gli intorni di $\infty$ sono i complementari degli insiemi compatti. A parole, un'applicazione propria manda punti che vanno all'infinito in punti che vanno all'infinito.

::: check chk:tcpt-proper
1. L'applicazione $\mathbb{R}^2 \to \mathbb{R}$ definita da $(x, y) \mapsto x^2 + y^2$ è propria? E $(x, y) \mapsto x$?
2. Dimostra che la composta di due applicazioni proprie è propria.
3. Dimostra che un omeomorfismo è un'applicazione propria.
:::
