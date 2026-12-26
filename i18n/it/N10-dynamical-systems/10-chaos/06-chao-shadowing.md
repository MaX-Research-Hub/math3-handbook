---
title: Lo shadowing
source: content/N10-dynamical-systems/10-chaos/06-chao-shadowing.md
source_hash: "deaf522d"
translator: agent
reviewed_by: ""
---

Un calcolatore commette un errore di circa $10^{-16}$ a ogni passo e, per la @fig:chao-sensitive, l'orbita calcolata di $L$ non ha più niente in comune con l'orbita vera del suo punto iniziale dopo circa $53$ passi. Figure come la @fig:chao-henon-zoom richiedono milioni di passi. Perché dovrebbero mostrare qualcosa di vero? La risposta è che l'orbita calcolata resta vicina a un'orbita vera, che parte da un punto diverso: le fa da ombra, e per questo si parla di *shadowing*.

::: definition def:chao-pseudo-orbit (Pseudo-orbita e shadowing)
Sia $f$ un'applicazione di uno spazio metrico e sia $\delta > 0$. Una successione finita o infinita $(y_k)$ è una **$\delta$-pseudo-orbita** se $d(f(y_k), y_{k+1}) \le \delta$ per ogni $k$. Un punto $x$ **segue** la pseudo-orbita a distanza $\varepsilon$ se $d(f^k(x), y_k) \le \varepsilon$ per ogni $k$. L'applicazione $f$ ha la proprietà di **shadowing** se per ogni $\varepsilon > 0$ esiste $\delta > 0$ tale che ogni $\delta$-pseudo-orbita è seguita da un punto a distanza $\varepsilon$.
:::

Per l'applicazione del gatto possiamo scrivere in modo esplicito l'orbita vera che segue la pseudo-orbita. Sia $\lambda = \frac{3 + \sqrt5}{2}$ e siano $e_u$ ed $e_s$ gli autovettori unitari della matrice simmetrica $A$ dell'@eq:sst-cat-matrix relativi a $\lambda$ e $\lambda^{-1}$. Sono ortogonali.

::: theorem thm:chao-shadowing (Shadowing per l'applicazione del gatto)
Sia $f_A$ l'applicazione del gatto su $T^2$ con la distanza della @prop:sst-expansive e sia $\delta > 0$. Ogni $\delta$-pseudo-orbita $(y_k)_{0 \le k \le N}$ è seguita da un punto a distanza $\sqrt3\,\delta$. Lo stesso vale per le pseudo-orbite con indici $k \in \mathbb{Z}$ e, se $\sqrt3\,\delta \le \frac18$, in questo caso il punto che segue la pseudo-orbita è unico.
:::

::: proof
Scegli un sollevamento $\tilde y_0 \in \mathbb{R}^2$ di $y_0$ e poi i sollevamenti $\tilde y_{k+1}$ uno alla volta con $\tilde y_{k+1} = A \tilde y_k + e_k$, dove $|e_k| = d(f_A(y_k), y_{k+1}) \le \delta$. Per una pseudo-orbita con indici in $\mathbb{Z}$, scegli i sollevamenti all'indietro da $\tilde y_0$ nello stesso modo. Per una pseudo-orbita finita, poni $e_k = 0$ per $k < 0$ e $k \ge N$ e prolunga la successione con $\tilde y_{k+1} = A \tilde y_k$. Cerchiamo un'orbita vera $\tilde x_k = \tilde y_k + u_k$ con $\tilde x_{k+1} = A \tilde x_k$, cioè
$$ u_{k+1} = A u_k - e_k . $$ {#eq:chao-shadow-u}
Scrivi $u_k = u_k^u e_u + u_k^s e_s$, e lo stesso per $e_k$. Allora l'@eq:chao-shadow-u si spezza in $u^u_{k+1} = \lambda u^u_k - e^u_k$ e $u^s_{k+1} = \lambda^{-1} u^s_k - e^s_k$. La parte instabile si risolve all'indietro nel tempo, a partire dagli errori successivi, e quella stabile in avanti, a partire da quelli precedenti:
$$ u^u_k = \sum_{j \ge 0} \lambda^{-(j+1)} e^u_{k+j} , \qquad u^s_k = -\sum_{j \ge 1} \lambda^{-(j-1)} e^s_{k-j} . $$ {#eq:chao-shadow-series}
Le due serie convergono, e la sostituzione conferma l'@eq:chao-shadow-u. Poiché $|e^u_k|, |e^s_k| \le \delta$,
$$ |u^u_k| \le \frac{\delta}{\lambda - 1} , \qquad |u^s_k| \le \frac{\lambda \delta}{\lambda - 1} , \qquad |u_k| \le \frac{\sqrt{1 + \lambda^2}}{\lambda - 1} \, \delta = \sqrt3 \, \delta , $$
dato che $\lambda - 1 = \frac{1 + \sqrt5}{2}$ e $1 + \lambda^2 = 3\lambda = 3 (\lambda - 1)^2$. Il punto $x = \tilde x_0 + \mathbb{Z}^2$ soddisfa $f_A^k(x) = \tilde x_k + \mathbb{Z}^2$, quindi $d(f_A^k(x), y_k) \le |u_k| \le \sqrt3\,\delta$.

Se $x$ e $x'$ seguono la stessa pseudo-orbita con indici in $\mathbb{Z}$, allora $d(f_A^k(x), f_A^k(x')) \le 2\sqrt3\,\delta \le \frac14$ per ogni $k \in \mathbb{Z}$. Quindi $x = x'$ per la @prop:sst-expansive.
:::

Le serie dell'@eq:chao-shadow-series danno l'unica soluzione limitata dell'@eq:chao-shadow-u. In generale la soluzione è il punto fisso di una contrazione sullo spazio delle successioni limitate, ed è così che la dimostrazione si estende ad altre applicazioni. La @fig:chao-shadowing mostra una pseudo-orbita con errori grandi e l'orbita vera che la segue.

::: figure fig:chao-shadowing {fig=n10-chao-shadowing panels=2 width=1.0}
(a) Una $0.03$-pseudo-orbita $y_0, \ldots, y_8$ dell'applicazione del gatto che parte da $(0.12, 0.31)$, con errori casuali (cerchietti vuoti), e l'orbita vera $x_k$ dell'@eq:chao-shadow-series che la segue (punti pieni); un segmento unisce ogni coppia. (b) Le distanze $|x_k - y_k|$, rispetto alla maggiorazione $\sqrt3\,\delta$ del @thm:chao-shadowing (tratteggiata) e a $\delta$ (punteggiata).
:::

Un'orbita calcolata dell'applicazione del gatto con errore di arrotondamento $\delta = 10^{-16}$ dista quindi al più $2 \cdot 10^{-16}$ da un'orbita vera, qualunque sia il numero di passi. Bowen dimostrò il lemma di shadowing per tutti gli insiemi iperbolici, quelli del Capitolo 9 sui quali un'applicazione dilata e contrae in modo uniforme in due direzioni complementari [@bowen1975]. La costante $\sqrt3$ diventa una costante che dipende dai tassi di dilatazione e contrazione.

::: pitfall pit:chao-shadow-typical
Lo shadowing dice che un'orbita calcolata è vicina a un'orbita vera. Non dice che l'orbita vera sia tipica. Un calcolatore ha solo un numero finito di numeri, quindi ogni orbita calcolata è definitivamente periodica e, su una griglia di passo $2^{-k}$, l'applicazione del gatto permuta i punti. Gli attrattori di Lorenz e di Hénon non sono insiemi iperbolici e per questi lo shadowing è dimostrato, quando lo è, solo per tratti finiti di orbita e con l'aiuto di un calcolatore.
:::

::: check chk:chao-shadowing
1. Verifica che le serie dell'@eq:chao-shadow-series soddisfano $u^u_{k+1} = \lambda u^u_k - e^u_k$ e $u^s_{k+1} = \lambda^{-1} u^s_k - e^s_k$.
2. Una $\delta$-pseudo-orbita dell'applicazione del gatto ha $e_k = \delta e_u$ per ogni $k$. Trova l'orbita che la segue e $|u_k|$.
3. Perché la dimostrazione risolve la parte instabile all'indietro nel tempo e non in avanti?
:::
