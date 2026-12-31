---
title: Il teorema del punto fisso
source: content/G5-algebraic-topology/12-lefschetz/04-lef-theorem.md
source_hash: "0de83635"
translator: agent
reviewed_by: ""
---

Questa sezione dimostra che un'applicazione con $L(f) \neq 0$ ha un punto fisso. L'idea è quella della formula di traccia di Hopf: un'applicazione che allontana ogni punto sposta ogni cella piccola fuori da se stessa, quindi tutti gli elementi sulla diagonale delle sue matrici cellulari sono $0$.

## Il teorema

I complessi simpliciali finiti sono complessi CW. Le celle di $|\mathcal{L}|$ sono i suoi simplessi aperti, e l'applicazione caratteristica di un simplesso $s$ è l'applicazione affine da un simplesso standard su $|s|$, un disco della stessa dimensione. Il teorema vale per i retratti di questi spazi: uno spazio $X$ è un retratto di questo tipo se esistono applicazioni $i \colon X \to |\mathcal{K}|$ e $r \colon |\mathcal{K}| \to X$ con $r i = \mathrm{id}_X$, per un complesso simpliciale finito $\mathcal{K}$ (@def:htpy-retraction).

::: theorem thm:lef-lefschetz (Il teorema del punto fisso di Lefschetz) {lean="none: Mathlib has no Lefschetz fixed point theorem"}
Sia $X$ un retratto di un complesso simpliciale finito, e sia $f \colon X \to X$ un'applicazione con $L(f) \neq 0$. Allora $f$ ha un punto fisso.
:::

Questo è il **teorema del punto fisso di Lefschetz**. La dimostrazione suppone prima che $X = |\mathcal{K}|$.

1. Se $f$ sposta ogni punto di più di $\varepsilon$, suddividi finché i simplessi hanno diametro minore di $\frac{\varepsilon}{2}$.
2. Un'approssimazione simpliciale $g$ dista da $f$ meno di $\frac{\varepsilon}{2}$, quindi $g$ sposta ogni simplesso fuori da se stesso.
3. A questo punto la formula di traccia di Hopf dà $L(g) = 0$, e $L(f) = L(g)$.
4. Un retratto si riduce a $|\mathcal{K}|$ per la regola 4 della @prop:lef-homotopy-invariance.

::: proof
Passi da 1 a 3. Sia $X = |\mathcal{K}|$ e supponi che $f(x) \neq x$ per ogni $x$. La funzione $x \mapsto |x - f(x)|$ è continua e positiva sullo spazio compatto $X$, quindi ha un minimo $\varepsilon > 0$. Scegli $s$ tale che $\operatorname{mesh} \operatorname{Sd}^s \mathcal{K} < \frac{\varepsilon}{2}$ e poni $\mathcal{K}' = \operatorname{Sd}^s \mathcal{K}$, una triangolazione di $X$. Per il @thm:lef-simplicial-approximation esiste un'approssimazione simpliciale $g \colon \operatorname{Sd}^r \mathcal{K}' \to \mathcal{K}'$ di $f$, omotopa a $f$. Per l'osservazione dopo la dimostrazione, $|f(x) - g(x)| < \frac{\varepsilon}{2}$, quindi $|x - g(x)| > \frac{\varepsilon}{2}$ per ogni $x$.

Dai a $X$ la struttura CW le cui celle sono i simplessi aperti di $\mathcal{K}'$. Il suo $k$-scheletro è un'unione di simplessi di dimensione al più $k$ di $\operatorname{Sd}^r \mathcal{K}'$, e $g$ li manda nel $k$-scheletro. Quindi $g$ è cellulare. Sia $\sigma$ un $k$-simplesso di $\mathcal{K}'$. Per $x \in |\sigma|$ ottieni $|x - g(x)| > \frac{\varepsilon}{2} > \operatorname{diam} |\sigma|$, quindi $g(x) \notin |\sigma|$. L'elemento diagonale di $g_k$ nel posto di $\sigma$ è il grado della composizione di $g$ su $|\sigma|$ con l'applicazione quoziente verso la sfera $|\sigma| / \partial |\sigma|$ di $X^k / X^{k-1}$. Questa composizione è costante, poiché $g(|\sigma|)$ non incontra il simplesso aperto. Quindi ogni elemento diagonale è $0$, e il @thm:lef-hopf-trace dà $L(g) = 0$. Per la @prop:lef-homotopy-invariance, $L(f) = L(g) = 0$.

Passo 4. Sia $r i = \mathrm{id}_X$ con $i \colon X \to |\mathcal{K}|$, e sia $F = i f r \colon |\mathcal{K}| \to |\mathcal{K}|$. Per la regola 4 della @prop:lef-homotopy-invariance, $L(F) = L((i f) r) = L(r (i f)) = L(f) \neq 0$. Per i passi da 1 a 3, $F(y) = y$ per un $y$. Allora $y \in i(X)$, diciamo $y = i(x)$ con $x = r(y)$, e $i(f(x)) = i f r (y) = y = i(x)$. Poiché $r i = \mathrm{id}$, l'applicazione $i$ è iniettiva, quindi $f(x) = x$.
:::

Il teorema richiede solo l'omologia a coefficienti razionali, ma non dice niente quando $L(f) = 0$. La riflessione di $S^2$ nella Sezione 12.1 ha $L = 0$ e una circonferenza di punti fissi.

Ogni varietà compatta, e ogni complesso CW finito, è un retratto di un complesso simpliciale finito [@hatcher2002, Sezione 2.C]. Qui il fatto resta senza dimostrazione. Comprende le sfere, gli spazi proiettivi e le superfici.

## Spazi con la proprietà del punto fisso

Uno spazio $X$ ha la **proprietà del punto fisso** se ogni applicazione $X \to X$ ha un punto fisso.

::: proposition prop:lef-brouwer (Il teorema di Brouwer di nuovo) {lean="none: the proof needs the Lefschetz fixed point theorem, which Mathlib does not have"}
Sia $X$ un retratto di un complesso simpliciale finito con $H_0(X; \mathbb{Q}) \cong \mathbb{Q}$ e $H_k(X; \mathbb{Q}) = 0$ per $k > 0$. Allora $X$ ha la proprietà del punto fisso. In particolare, questo vale quando $X$ è contraibile, come il disco $D^n$.
:::

::: proof
Lo spazio $X$ è connesso per archi, quindi $f_*$ manda la classe di un punto nella classe di un punto, cioè nello stesso generatore di $H_0(X; \mathbb{Q})$. Quindi $L(f) = 1$, e puoi usare il @thm:lef-lefschetz. Uno spazio contraibile ha l'omologia di un punto (@def:htpy-contractible, @thm:shom-homotopy-invariance). Il disco $D^n$ è omeomorfo a un simplesso chiuso, che è un complesso simpliciale finito.
:::

Questa è la terza dimostrazione del teorema di Brouwer in questo libro, dopo il @thm:fgrp-brouwer e il @cor:exc-brouwer. Vale anche per spazi come il cono su un complesso simpliciale finito, o un albero finito.

Non puoi togliere la compattezza. La retta $\mathbb{R}$ e l'intervallo aperto $(0, 1)$ sono contraibili, ma le applicazioni $x \mapsto x + 1$ e $x \mapsto x^2$ spostano tutti i loro punti. Un retratto di un complesso simpliciale finito è compatto, essendo l'immagine di uno spazio compatto con la retrazione, quindi la @prop:lef-brouwer non vale per loro.

La proprietà del punto fisso passa ai retratti. Sia $r \colon X \to A$ una retrazione su un sottospazio $A$ (@def:htpy-retraction), e sia $f \colon A \to A$ un'applicazione. Se $X$ ha la proprietà del punto fisso, allora $f r \colon X \to X$ fissa un $x$. Questo $x = f(r(x))$ sta in $A$, quindi $r(x) = x$ e $f(x) = x$. La circonferenza non ha la proprietà, poiché $z \mapsto -z$ sposta ogni punto. Quindi $S^1$ non è un retratto di $D^2$, e questo è di nuovo il @cor:fgrp-no-retraction.

::: proposition prop:lef-even-projective (Spazi proiettivi di dimensione pari) {lean="none: the proof needs the Lefschetz fixed point theorem, which Mathlib does not have"}
Sia $n \ge 1$. Gli spazi $\mathbb{R}P^{2n}$ e $\mathbb{C}P^{2n}$ hanno la proprietà del punto fisso. Gli spazi $\mathbb{R}P^{2n-1}$ e $\mathbb{C}P^{2n-1}$ non l'hanno.
:::

::: proof
Per la @prop:cell-rpn i gruppi $H_k(\mathbb{R}P^{2n})$ con $k > 0$ sono finiti. Quindi $H_k(\mathbb{R}P^{2n}; \mathbb{Q}) = 0$ per $k > 0$, e puoi usare la @prop:lef-brouwer.

Sia $f$ un'applicazione di $\mathbb{C}P^{2n}$, e sia $\alpha$ un generatore di $H^2(\mathbb{C}P^{2n})$. Allora $f^* \alpha = d \alpha$ per un intero $d$, e $f^*(\alpha^k) = d^k \alpha^k$, poiché $f^*$ è un'applicazione di anelli. Per il @thm:cup-projective, $\alpha^k$ genera $H^{2k}$. Per la @prop:coh-free-case, $H^{2k} \cong \operatorname{Hom}(H_{2k}, \mathbb{Z})$, e $f^*$ è la duale di $f_*$. Quindi anche $f_*$ moltiplica $H_{2k} \cong \mathbb{Z}$ per $d^k$, e
$$ L(f) = 1 + d + d^2 + \cdots + d^{2n} . $$
Per $d = 1$ ottieni $2n + 1$. Altrimenti è $(d^{2n+1} - 1)/(d - 1)$, e $d^{2n+1} \neq 1$ per un intero $d \neq 1$. Quindi $L(f) \neq 0$.

Per gli spazi di dimensione dispari, l'applicazione lineare $(x_1, x_2, \ldots, x_{2n-1}, x_{2n}) \mapsto (-x_2, x_1, \ldots, -x_{2n}, x_{2n-1})$ di $\mathbb{R}^{2n}$ non ha autovettori reali, quindi l'applicazione che induce su $\mathbb{R}P^{2n-1}$ non fissa nessuna retta. Su $\mathbb{C}P^{2n-1}$ usa $[z_1 : z_2 : \cdots] \mapsto [-\bar{z}_2 : \bar{z}_1 : \cdots]$, con la stessa regola su ogni coppia. Un punto fisso darebbe $-\bar{z}_2 = \lambda z_1$ e $\bar{z}_1 = \lambda z_2$ per un $\lambda \in \mathbb{C}$. Allora $-\bar{z}_2 = \lambda \bar{\lambda} \bar{z}_2$, quindi $z_2 = 0$ e $z_1 = 0$, per ogni coppia.
:::

Su $\mathbb{R}P^2$ un'applicazione lineare invertibile di $\mathbb{R}^3$ con esattamente una retta di autovettori induce un'applicazione con esattamente un punto fisso (@fig:lef-rp2). Per un'applicazione che non viene da una matrice il punto fisso c'è lo stesso, ma non c'è una formula che lo dia.

::: figure fig:lef-rp2 {fig=g5-lef-rp2 width=0.55}
Il piano proiettivo come disco $x^2 + y^2 \le 1$, dove un punto $(x, y)$ rappresenta la retta per $(x, y, \sqrt{1 - x^2 - y^2})$, con i punti opposti del bordo incollati. Le frecce mostrano l'applicazione indotta da $M = \begin{pmatrix} \cos \theta & -\sin \theta & 0 \\ \sin \theta & \cos \theta & 0 \\ 0 & 0 & 2 \end{pmatrix}$ con $\theta = \frac{\pi}{6}$. Il suo unico punto fisso è il centro, la retta dell'autovettore $e_3$.
:::

## Applicazioni delle sfere

::: proposition prop:lef-sphere-degree (Applicazioni delle sfere) {lean="none: the proof needs the Lefschetz fixed point theorem, which Mathlib does not have"}
Sia $n \ge 1$, e sia $f \colon S^n \to S^n$ un'applicazione con $\deg f \neq (-1)^{n+1}$. Allora $f$ ha un punto fisso. Se $n$ è pari, ogni applicazione $f$ di $S^n$ ha un punto $x$ tale che $f(x) = x$ oppure $f(x) = -x$.
:::

::: proof
Per l'@eq:lef-sphere, $L(f) = 1 + (-1)^n \deg f$, che è $0$ solo per $\deg f = (-1)^{n+1}$. La sfera è il bordo di un simplesso, quindi puoi usare il @thm:lef-lefschetz. Per $n$ pari la condizione è $\deg f \neq -1$. Se $\deg f = -1$, allora $a f$ ha grado $(-1)(-1) = 1$ per la @prop:cell-antipodal e il @thm:cell-degree-properties. Quindi $a f$ ha un punto fisso $x$, e $f(x) = -x$.
:::

La parte 2 della @prop:cell-antipodal ha dimostrato la prima affermazione in un altro modo: un'applicazione senza punti fissi è omotopa all'applicazione antipodale. La seconda affermazione dice che un campo tangente su $S^{2n}$ deve annullarsi in un punto. Infatti se $v(x) \perp x$ e $v(x) \neq 0$ dappertutto, allora $f(x) = v(x) / |v(x)|$ soddisfa $f(x) \neq \pm x$. Questa è di nuovo la @prop:cell-hairy-ball.

::: check chk:lef-theorem
1. Dimostra che la circonferenza non ha la proprietà del punto fisso, e calcola $L$ di una rotazione.
2. Sia $X$ il wedge di due circonferenze. Trova un'applicazione $X \to X$ senza punti fissi, e calcola il suo numero di Lefschetz.
3. Quali applicazioni $f \colon S^3 \to S^3$ non rientrano nella @prop:lef-sphere-degree? Trovane una senza punti fissi.
:::
