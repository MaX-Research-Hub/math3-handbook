---
title: Il teorema di prolungamento di Tietze
source: content/G1-topology/07-urysohn-tietze/03-ury-tietze.md
source_hash: "6b63e6f1"
translator: agent
reviewed_by: ""
---

Il lemma di Urysohn prolunga una funzione speciale: la funzione che vale $0$ su $A$ e $1$ su $B$, definita sull'insieme chiuso $A \cup B$. Il teorema di Tietze prolunga ogni funzione continua e limitata su un insieme chiuso. Negli spazi metrici questo è l'@exr:mcont-tietze, e la stessa dimostrazione vale in uno spazio normale quando il lemma di Urysohn prende il posto della formula con la distanza.

L'insieme deve essere chiuso. La funzione $\sin(1/x)$ su $(0, 1]$ è continua e limitata, ma non ha un prolungamento continuo a $[0, 1]$, poiché i suoi valori vicino a $0$ non hanno limite.

::: example ex:ury-line (Insiemi chiusi della retta)
Sia $A$ un insieme chiuso di $\mathbb{R}$ e sia $f \colon A \to [-1, 1]$ continua. Il complementare di $A$ è aperto, quindi è unione di intervalli aperti disgiunti, i buchi di $A$. Poni $F = f$ su $A$. Su un buco limitato $(a, b)$ gli estremi appartengono ad $A$, e $F$ è la funzione lineare da $f(a)$ a $f(b)$. Su un buco non limitato, $F$ è costante, uguale al valore in uno dei suoi estremi. Allora $F$ assume valori in $[-1, 1]$. È continua in ogni punto di un buco. È continua anche in ogni punto di $A$, perché i valori di $F$ su un buco vicino al punto sono compresi tra i valori di $f$ vicini al punto. La @fig:ury-tietze-1d mostra un caso con infiniti buchi.
:::

::: figure fig:ury-tietze-1d {fig=g1-ury-tietze-1d width=0.8}
L'insieme chiuso $A = \{ 0 \} \cup \{ 1/n : n \ge 1 \} \cup [\tfrac32, \tfrac52]$, una funzione $f$ su $A$ con $f(1/n) = (-1)^n/n$, e il suo prolungamento $F$, lineare su ogni buco. I buchi si accumulano in $0$, ma i valori di $F$ su $[0, 1/n]$ distano da $0$ al massimo $1/n$, quindi $F$ è continua in $0$.
:::

In uno spazio normale generale non ci sono buchi né funzioni lineari. La dimostrazione costruisce $F$ come somma di funzioni di Urysohn, ognuna ampia un terzo dell'errore precedente.

::: theorem thm:ury-tietze (Il teorema di prolungamento di Tietze)
Sia $A$ un insieme chiuso di uno spazio normale $X$ e sia $f \colon A \to [-1, 1]$ continua. Esiste allora una funzione continua $F \colon X \to [-1, 1]$ con $F = f$ su $A$.
:::

::: proof
Prima vediamo un singolo passo. Sia $u \colon A \to [-c, c]$ continua, con $c > 0$. Gli insiemi $A_- = \{ x \in A : u(x) \le -c/3 \}$ e $A_+ = \{ x \in A : u(x) \ge c/3 \}$ sono chiusi in $A$, quindi sono chiusi in $X$, perché $A$ è chiuso. Sono disgiunti. Quando tutti e due sono non vuoti, il @thm:ury-urysohn dà una funzione continua $g \colon X \to [0, 1]$ con $g = 0$ su $A_-$ e $g = 1$ su $A_+$: poni $v = \tfrac{c}{3} (2g - 1)$. Quando solo $A_-$ è vuoto poni $v = c/3$, quando solo $A_+$ è vuoto poni $v = -c/3$, e quando sono vuoti tutti e due poni $v = 0$. In ogni caso $v \colon X \to [-c/3, c/3]$ è continua e
$$ |u(x) - v(x)| \le \tfrac{2c}{3} \qquad \text{per } x \in A . $$
Per $x \in A_-$, sia $u(x)$ sia $v(x)$ appartengono a $[-c, -c/3]$; per $x \in A_+$ tutti e due appartengono a $[c/3, c]$; per gli altri punti di $A$, $|u(x)| < c/3$ e $|v(x)| \le c/3$.

Usa il passo per $u = f$ con $c = 1$, poi per l'errore $f - v_1$ con $c = \tfrac23$, e così via. Così trovi funzioni continue $v_n \colon X \to \mathbb{R}$ tali che
$$ |v_n| \le \tfrac13 \big( \tfrac23 \big)^{n-1} \quad \text{su } X, \qquad |f - S_n| \le \big( \tfrac23 \big)^n \quad \text{su } A, $$
dove $S_n = v_1 + \dots + v_n$. La serie $\sum_n v_n$ converge in ogni punto, poiché i suoi termini sono dominati da una serie geometrica. Sia $F$ la sua somma. Allora $|F| \le \tfrac13 \sum_n (\tfrac23)^{n-1} = 1$, e $F = f$ su $A$, poiché lì $|f - S_n| \to 0$. La coda dopo $N$ termini dà $|F - S_N| \le (\tfrac23)^N$ in ogni punto di $X$.

Resta da dimostrare che $F$ è continua in un punto $x$. Sia $\varepsilon > 0$ e scegli $N$ tale che $(\tfrac23)^N < \varepsilon/3$. La funzione $S_N$ è continua, quindi esiste un aperto $W \ni x$ con $|S_N(y) - S_N(x)| < \varepsilon/3$ per $y \in W$. Per questi $y$,
$$ |F(y) - F(x)| \le |F(y) - S_N(y)| + |S_N(y) - S_N(x)| + |S_N(x) - F(x)| < \varepsilon . $$
:::

::: lean thm:ury-tietze
:::

La @fig:ury-tietze-steps mostra le prime tre somme parziali per una funzione su due intervalli. Ogni passo usa una volta il lemma di Urysohn, per due insiemi chiusi dove l'errore è grande.

::: figure fig:ury-tietze-steps {fig=g1-ury-tietze-steps width=0.95}
Le somme parziali $S_1$, $S_2$ e $S_3$ della dimostrazione del @thm:ury-tietze, per $f(x) = \sin 2x$ sull'insieme chiuso $A = [0, \tfrac32] \cup [\tfrac52, 4]$, disegnate in grassetto. Qui ogni $v_n$ viene dalla funzione di Urysohn metrica. Su $A$ l'errore di $S_n$ è al massimo $(\tfrac23)^n$, e fuori da $A$ ogni $S_n$ è una funzione continua su tutta la retta.
:::

Si può fare a meno della limitatezza. Per una funzione a valori in $\mathbb{R}$ usiamo un omeomorfismo di $\mathbb{R}$ su $(-1, 1)$ e poi spingiamo il prolungamento lontano dai valori $\pm 1$.

::: theorem thm:ury-tietze-unbounded (Prolungamento di funzioni reali)
Sia $A$ un insieme chiuso di uno spazio normale $X$ e sia $f \colon A \to \mathbb{R}$ continua. Esiste allora una funzione continua $F \colon X \to \mathbb{R}$ con $F = f$ su $A$. Se $f$ assume valori in $(-1, 1)$, possiamo scegliere $F$ a valori in $(-1, 1)$.
:::

::: proof
Dimostriamo prima la seconda affermazione. Per il @thm:ury-tietze, $f$ ha un prolungamento continuo $G \colon X \to [-1, 1]$. L'insieme $D = G^{-1}(\{ -1, 1 \})$ è chiuso e non incontra $A$, poiché $|G| = |f| < 1$ su $A$. Se $D$ è vuoto, prendi $F = G$. Altrimenti il @thm:ury-urysohn dà una funzione continua $\varphi \colon X \to [0, 1]$ con $\varphi = 1$ su $A$ e $\varphi = 0$ su $D$. Poni $F = \varphi G$. Allora $F = G = f$ su $A$. In un punto di $D$, $F = 0$; in qualsiasi altro punto $|F| \le |G| < 1$.

Per la prima affermazione, sia $h \colon \mathbb{R} \to (-1, 1)$ l'omeomorfismo $h(t) = t/(1 + |t|)$. Con la seconda affermazione prolunga $h \circ f$ a una $F' \colon X \to (-1, 1)$, e poni $F = h^{-1} \circ F'$.
:::

::: lean thm:ury-tietze-unbounded
:::

Un'applicazione a valori in $\mathbb{R}^n$, o in un cubo $[0, 1]^J$, si prolunga coordinata per coordinata, per il @thm:spq-product-universal. Non tutti gli spazi di arrivo vanno bene. L'identità della circonferenza $S^1$, un insieme chiuso del piano, non si prolunga a un'applicazione continua dal disco chiuso in $S^1$. La dimostrazione di questo fatto usa gli strumenti della topologia algebrica.

::: check chk:ury-tietze
1. Sia $A = \{ 0, 1 \} \subseteq \mathbb{R}$ con $f(0) = 1$ e $f(1) = -1$. Trova un prolungamento di $f$ a una funzione continua $\mathbb{R} \to [-1, 1]$.
2. Dove nella dimostrazione del @thm:ury-tietze si usa che $A$ è chiuso?
3. Nella dimostrazione, la somma parziale $S_N$ può non coincidere con $f$ su $A$. Perché allora $F$ lì coincide con $f$?
:::
