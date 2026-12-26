---
title: Cubi piccoli e applicazioni di classe $C^1$
source: content/N6-measure/11-change-of-variables-rn/02-cvar-cubes.md
source_hash: "3be37e13"
translator: agent
reviewed_by: ""
---

In questa sezione $U \subseteq \mathbb{R}^n$ è aperto e $\varphi : U \to \mathbb{R}^n$ è di classe $C^1$ (@def:class-c1-rn). La sua derivata $D\varphi(x)$ è una matrice $n \times n$, e $\det D\varphi(x)$ è il suo determinante jacobiano (@def:jacobian-determinant). Scriviamo $\lVert A \rVert$ per la norma operatore di una matrice $A$, e $Q(x, s)$ per il cubo chiuso di centro $x$ e lato $s$. Vicino a $x$, l'applicazione $\varphi$ è vicina all'applicazione affina $y \mapsto \varphi(x) + D\varphi(x)(y - x)$. Quindi $\varphi(Q(x, s))$ è vicino a un parallelepipedo di misura $|\det D\varphi(x)| \, s^n$. La @fig:cvar-cube lo mostra per l'applicazione della @fig:cvar-opening.

::: figure fig:cvar-cube {fig=n6-cvar-cube width=0.85}
A sinistra: il quadrato $Q = [0.8, 1.2] \times [0.3, 0.7]$ di centro $x_0 = (1, 0.5)$. A destra: la sua immagine tramite $\varphi(x, y) = (x^2 - y^2, 2xy)$ (in ombra), il parallelogramma $P = \varphi(x_0) + D\varphi(x_0)(Q - x_0)$ (in nero), e le copie di $P$ riscalate dei fattori $0.8$ e $1.2$ rispetto a $\varphi(x_0)$ (tratteggiate). Qui $\det D\varphi(x_0) = 5$, quindi $m(P) = 0.8$, e $m(\varphi(Q)) \approx 0.817$.
:::

::: proposition prop:cvar-cube-image (L'immagine di un cubo piccolo)
Sia $x \in U$ e $\varepsilon > 0$. Esiste $\delta > 0$ tale che per $0 < s < \delta$ il cubo $Q(x, s)$ è contenuto in $U$ e
$$ m\big( \varphi(Q(x, s)) \big) \le \big( |\det D\varphi(x)| + \varepsilon \big) \, s^n . $$ {#eq:cvar-cube}
Se $K \subseteq U$ è compatto, un solo $\delta$ vale per tutti i punti $x \in K$ con $\det D\varphi(x) = 0$.
:::

::: proof
La dimostrazione ha tre passi. Vicino a $x$ l'applicazione $\varphi$ è vicina alla sua derivata $A$. Se $\det A = 0$, l'immagine del cubo sta in una scatola sottile. Se $\det A \ne 0$, allora $A^{-1}$ riporta l'immagine in un cubo appena più grande.

Sia $A = D\varphi(x)$. Fissiamo $r > 0$ tale che il compatto $K_r = \{ y : |y - z| \le r \text{ per qualche } z \in K \}$ sia contenuto in $U$, dove $K = \{x\}$ nella prima affermazione. Sia $M = \max_{K_r} \lVert D\varphi \rVert$. Dato $\eta > 0$, la continuità uniforme di $D\varphi$ su $K_r$ dà $\delta \le r / \sqrt{n}$ con $\lVert D\varphi(y) - D\varphi(z) \rVert \le \eta$ per $z \in K$ e $|y - z| \le \sqrt{n} \, \delta$. Sia $|h| \le \frac{\sqrt n}{2} s$ con $s < \delta$. La disuguaglianza del valor medio (@thm:mean-value-inequality) per $y \mapsto \varphi(y) - Ay$ dà
$$ |\varphi(x + h) - \varphi(x) - Ah| \le \eta \, |h| \le \tfrac{\sqrt{n}}{2} \eta s . $$
Quindi ogni punto di $\varphi(Q(x, s)) - \varphi(x)$ dista al più $\frac{\sqrt n}{2} \eta s$ dall'insieme $A(Q(0, s))$, i cui punti hanno norma al più $\frac{\sqrt n}{2} M s$.

Sia $\det A = 0$. L'immagine di $A$ sta in un iperpiano, e per la @prop:cvar-rotation possiamo ruotarla in $\{ y_n = 0 \}$. Allora $\varphi(Q(x, s))$ sta in una scatola con $n - 1$ lati $\sqrt{n} (M + \eta) s$ e un lato $\sqrt{n} \, \eta s$. La sua misura è al più $n^{n/2} (M + \eta)^{n-1} \eta \, s^n$, che è al più $\varepsilon s^n$ per $\eta$ piccolo. Questo $\eta$ dipende solo da $n$, $M$ ed $\varepsilon$, quindi vale per tutti i punti di $K$ con $\det D\varphi = 0$.

Sia $\det A \ne 0$. Allora $A^{-1}(\varphi(Q(x, s)) - \varphi(x))$ sta in $Q(0, s) + Q(0, t)$ con $t = \sqrt{n} \lVert A^{-1} \rVert \eta s$, cioè nel cubo $Q(0, s + t)$. Per il @thm:cvar-linear,
$$ m\big( \varphi(Q(x, s)) \big) \le |\det A| \, \big( 1 + \sqrt{n} \lVert A^{-1} \rVert \eta \big)^n s^n , $$
e un $\eta$ piccolo rende questa quantità al più $(|\det A| + \varepsilon) s^n$.
:::

L'immagine di un insieme di misura nulla ha misura nulla, se l'applicazione non dilata troppo. Per questo un'applicazione di classe $C^1$ conserva la misurabilità. La @fig:cvar-lipschitz mostra l'idea per un segmento nel piano: ricopri l'insieme di misura nulla con quadrati piccoli, e l'immagine di ogni quadrato sta in un quadrato più grande di un fattore fisso.

::: figure fig:cvar-lipschitz {fig=n6-cvar-lipschitz width=0.95}
A sinistra: il segmento $N = [0.25, 1.25] \times \{0.5\}$, un insieme di misura nulla, ricoperto da $8$ quadrati di lato $s = \frac18$. A destra: la sua immagine tramite $\psi(x, y) = (x, y + 0.25 \sin 2\pi x)$, che è di Lipschitz con $L \approx 2.06$. Le immagini dei quadrati sono in ombra, e ciascuna sta in un quadrato di lato $L \sqrt{2} \, s$. Questi quadrati hanno area totale $2L^2 / 8 \approx 1.06$, un multiplo fisso di $\frac18$.
:::

::: theorem thm:cvar-lipschitz-null (Le applicazioni di Lipschitz conservano gli insiemi di misura nulla)
Sia $E \subseteq \mathbb{R}^n$, e sia $\psi : E \to \mathbb{R}^n$ tale che $|\psi(x) - \psi(y)| \le L |x - y|$ per ogni $x, y \in E$. Se $Z \subseteq E$ e $m^*(Z) = 0$, allora $m^*(\psi(Z)) = 0$.
:::

::: proof
Sia $\varepsilon > 0$. Per il @lem:omeas-outer-regular (in $\mathbb{R}^n$ per la @sec:omeas-rn) esiste un aperto $G \supseteq Z$ con $m(G) < \varepsilon$. Per la @prop:salg-dyadic, $G$ è un'unione numerabile di cubi diadici disgiunti $Q_k$ di lati $s_k$. Il diametro di $Z \cap Q_k$ è al più $\sqrt{n} \, s_k$, quindi il diametro di $\psi(Z \cap Q_k)$ è al più $L \sqrt{n} \, s_k$. Un insieme di diametro $d$ sta in un cubo di lato $d$. Quindi
$$ m^*(\psi(Z)) \le \sum_k (L \sqrt{n} \, s_k)^n = (L \sqrt{n})^n m(G) < (L \sqrt{n})^n \varepsilon . $$
:::

::: corollary cor:cvar-c1-measurable
Un'applicazione di classe $C^1$ $\varphi : U \to \mathbb{R}^n$ trasforma gli insiemi di misura nulla in insiemi di misura nulla, e gli insiemi misurabili in insiemi misurabili.
:::

::: proof
L'aperto $U$ è un'unione numerabile di palle chiuse $B_j \subseteq U$. Su ogni $B_j$ la norma $\lVert D\varphi \rVert$ ha un massimo $M_j$, e la disuguaglianza del valor medio rende $\varphi$ di Lipschitz su $B_j$ con costante $M_j$. Se $m(Z) = 0$, allora $\varphi(Z) = \bigcup_j \varphi(Z \cap B_j)$ ha misura nulla per il @thm:cvar-lipschitz-null. Un insieme misurabile $E \subseteq U$ è $H \cup N$ con $H$ insieme $F_\sigma$ e $m(N) = 0$. Scrivi $H = \bigcup_i F_i$ con $F_i$ insiemi chiusi. Allora $H$ è l'unione numerabile dei compatti $F_i \cap B_j$, quindi $\varphi(H)$ è un'unione numerabile di compatti. Dunque $\varphi(E) = \varphi(H) \cup \varphi(N)$ è misurabile.
:::

Un punto $x \in U$ tale che $\det D\varphi(x) = 0$ è un punto critico di $\varphi$ e $\varphi(x)$ è un valore critico. Non è il punto critico di una funzione reale di N2 (@def:critical-point), dove il gradiente è $0$. Qui $D\varphi(x)$ è una matrice quadrata non invertibile.

::: example ex:cvar-fold
La piega $\varphi(x, y) = (x, y^2)$ ha $\det D\varphi(x, y) = 2y$. I suoi punti critici formano la retta $\{ y = 0 \}$, e i suoi valori critici formano la stessa retta, un insieme di misura nulla. Ogni punto $(u, v)$ con $v > 0$ è immagine dei due punti $(u, \pm\sqrt{v})$.
:::

Il teorema seguente è il caso facile del **teorema di Sard per applicazioni di $\mathbb{R}^n$ in $\mathbb{R}^n$**: l'insieme dei valori critici ha misura nulla.

::: theorem thm:cvar-sard (Valori critici)
Sia $\varphi : U \to \mathbb{R}^n$ di classe $C^1$, e sia $C = \{ x \in U : \det D\varphi(x) = 0 \}$. Allora $m(\varphi(C)) = 0$.
:::

::: proof
L'insieme $U$ è un'unione numerabile di cubi chiusi $K \subseteq U$, quindi basta mostrare che $m(\varphi(C \cap K)) = 0$. Sia $K$ di lato $a$ e sia $\varepsilon > 0$. Prendi $\delta$ dalla @prop:cvar-cube-image per $K$. Dividi $K$ in $k^n$ cubi di lato $a / k$ con $2a / k < \delta$. Se uno di essi contiene un punto $y \in C$, allora il cubo è contenuto in $Q(y, 2a/k)$, e $m(\varphi(Q(y, 2a/k))) \le \varepsilon (2a / k)^n$. Ci sono al più $k^n$ cubi di questo tipo, quindi $m^*(\varphi(C \cap K)) \le \varepsilon \, 2^n a^n$.
:::

::: check chk:cvar-cubes
1. Per $\varphi(x, y) = (x^2 - y^2, 2xy)$ calcola $\det D\varphi(1, 0.5)$ e l'area del parallelogramma della derivata per un quadrato di lato $0.4$ di centro $(1, 0.5)$.
2. La funzione $\psi(x) = \sqrt{|x|}$ è di Lipschitz su $\mathbb{R}$? Trasforma gli insiemi di misura nulla in insiemi di misura nulla?
3. Trova i punti critici e i valori critici di $\varphi(x, y) = (x^2 - y^2, 2xy)$.
:::
