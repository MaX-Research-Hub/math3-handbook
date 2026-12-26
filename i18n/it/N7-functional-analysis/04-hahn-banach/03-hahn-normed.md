---
title: Conseguenze negli spazi normati
source: content/N7-functional-analysis/04-hahn-banach/03-hahn-normed.md
source_hash: "a68ffa89"
translator: agent
reviewed_by: ""
---

In uno spazio normato applichiamo il @thm:hahn-dominated con un multiplo della norma come funzionale sublineare. Questo dà estensioni con la stessa norma e funzionali che raggiungono la norma di un dato vettore.

## Estensione con la stessa norma

::: theorem thm:hahn-norming (Estensione e funzionali normanti)
Sia $X$ uno spazio normato.

1. Sia $M$ un sottospazio di $X$ e sia $f \in M^*$. Allora esiste $F \in X^*$ con $F = f$ su $M$ e $\lVert F \rVert = \lVert f \rVert$.
2. Sia $x_0 \in X$ con $x_0 \ne 0$. Allora esiste $f \in X^*$ con $\lVert f \rVert = 1$ e $f(x_0) = \lVert x_0 \rVert$.
:::

::: proof
1. Sia $p(x) = \lVert f \rVert \lVert x \rVert$. Allora $p$ è sublineare e $f(m) \le |f(m)| \le p(m)$ per $m \in M$. Per il @thm:hahn-dominated esiste $F$ lineare su $X$ con $F = f$ su $M$ e $F \le p$. Allora $-p(-x) \le F(x) \le p(x)$, quindi $|F(x)| \le \lVert f \rVert \lVert x \rVert$. Dunque $F$ è limitato, con $\lVert F \rVert \le \lVert f \rVert$. Inoltre $\lVert F \rVert \ge \lVert f \rVert$, poiché $F$ estende $f$.
2. Sia $M = \mathbb{R} x_0$ e $g(t x_0) = t \lVert x_0 \rVert$. Allora $|g(t x_0)| = \lVert t x_0 \rVert$, quindi $\lVert g \rVert = 1$. La parte 1 estende $g$ a un $f \in X^*$ con $\lVert f \rVert = 1$ e $f(x_0) = g(x_0) = \lVert x_0 \rVert$.
:::

::: lean thm:hahn-norming
:::

Un funzionale $f$ come nella parte 2 è un funzionale normante per $x_0$. Geometricamente, l'iperpiano $f = \lVert x_0 \rVert$ tocca la palla chiusa di raggio $\lVert x_0 \rVert$ centrata in $0$ nel punto $x_0$, e la palla sta nel semispazio $f \le \lVert x_0 \rVert$. La @fig:hahn-supporting mostra un caso in $\mathbb{R}^2$.

::: figure fig:hahn-supporting {fig=n7-hahn-supporting width=0.55}
La palla di $\lVert \cdot \rVert_3$ in $\mathbb{R}^2$ con raggio $\lVert x \rVert_3$, per $x = (1, 0.8)$, e la retta $f = \lVert x \rVert_3$ per il funzionale normante $f(y) = (x_1^2 y_1 + x_2^2 y_2)/\lVert x \rVert_3^2$. La retta tocca la palla in $x$, e la palla sta tutta da una parte.
:::

Il funzionale della @fig:hahn-supporting viene dal vettore di prova nella dimostrazione del @thm:bop-dual-ellp. In $\ell^p$ con $1 < p < \infty$, un vettore $x \ne 0$ ha il funzionale normante
$$ f(y) = \frac{1}{\lVert x \rVert_p^{p-1}} \sum_k \operatorname{sgn}(x_k) |x_k|^{p-1} y_k . $$
Infatti $f(x) = \lVert x \rVert_p^p / \lVert x \rVert_p^{p-1} = \lVert x \rVert_p$, e la successione dei coefficienti ha norma $1$ in $\ell^q$, poiché $(p - 1) q = p$. In uno spazio generale una formula di questo tipo non c'è, e il @thm:hahn-norming dà il funzionale normante.

## I funzionali bastano

::: corollary cor:hahn-separates-points (Il duale separa i punti)
Sia $X \ne \{0\}$ uno spazio normato.

1. Il duale $X^*$ non è $\{0\}$.
2. Se $x, y \in X$ e $x \ne y$, allora $f(x) \ne f(y)$ per qualche $f \in X^*$.
3. Per ogni $x \in X$,
$$ \lVert x \rVert = \max \{ |f(x)| : f \in X^*, \ \lVert f \rVert \le 1 \} , $$
e il massimo è raggiunto.
:::

::: proof
Per la parte 2, applica il @thm:hahn-norming a $x_0 = x - y \ne 0$. Il funzionale $f$ ha $f(x) - f(y) = \lVert x - y \rVert \ne 0$. La parte 1 segue dalla parte 2, poiché $X$ ha due punti distinti. Per la parte 3, ogni $f$ con $\lVert f \rVert \le 1$ ha $|f(x)| \le \lVert x \rVert$. Per $x \ne 0$ il funzionale normante del @thm:hahn-norming raggiunge questo valore, e per $x = 0$ il funzionale $0$ lo raggiunge.
:::

::: lean cor:hahn-separates-points
:::

La parte 1 completa un ragionamento del Capitolo 3. Lì serviva un funzionale $\varphi \ne 0$ su $X$ per mostrare che $B(X, Y)$ è completo solo quando $Y$ è completo. La parte 1 dà un funzionale di questo tipo su ogni spazio normato $X \ne \{0\}$. Dunque per $X \ne \{0\}$, $B(X, Y)$ è uno spazio di Banach esattamente quando $Y$ è uno spazio di Banach.

## La distanza da un sottospazio

L'annullatore di un sottospazio $M$ di uno spazio normato $X$ è $M^0 = \{ f \in X^* : f = 0 \text{ su } M \}$. È l'annullatore di A2 (@def:dual-annihilator), con il duale $X^*$ al posto dello spazio duale di tutti i funzionali lineari.

::: proposition prop:hahn-distance (Distanza da un sottospazio)
Sia $M$ un sottospazio di uno spazio normato $X$ e sia $x_0 \in X$. Allora
$$ \operatorname{dist}(x_0, M) = \max \{ f(x_0) : f \in M^0, \ \lVert f \rVert \le 1 \} , $$
e il massimo è raggiunto.
:::

::: proof
Sia $d = \operatorname{dist}(x_0, M)$. Per $f \in M^0$ con $\lVert f \rVert \le 1$ e per ogni $m \in M$, si ha $f(x_0) = f(x_0 - m) \le \lVert x_0 - m \rVert$. Passa all'estremo inferiore su $m$ e ottieni $f(x_0) \le d$.

Se $d = 0$, allora $f = 0$ raggiunge il valore $d$. Sia $d > 0$. Allora $x_0 \notin M$, quindi ogni vettore di $N = M + \mathbb{R} x_0$ si scrive in un solo modo come $m + t x_0$. Sia $g(m + t x_0) = t d$ su $N$. Per $t \ne 0$ si ha $-m/t \in M$, quindi
$$ |g(m + t x_0)| = |t| \, d \le |t| \, \lVert x_0 + m/t \rVert = \lVert m + t x_0 \rVert . $$
Per $t = 0$ la maggiorazione $|g(m)| \le \lVert m \rVert$ vale ugualmente. Dunque $\lVert g \rVert \le 1$. Per il @thm:hahn-norming, $g$ ha un'estensione $f \in X^*$ con $\lVert f \rVert \le 1$. Allora $f = 0$ su $M$ e $f(x_0) = d$.
:::

::: lean prop:hahn-distance
:::

Due conseguenze servono spesso. Un vettore $x_0$ appartiene alla chiusura $\overline{M}$ esattamente quando ogni $f \in M^0$ ha $f(x_0) = 0$, poiché entrambe le condizioni dicono che $\operatorname{dist}(x_0, M) = 0$. In particolare $M$ è denso in $X$ esattamente quando $M^0 = \{0\}$.

::: example ex:hahn-dist-c0 (La distanza da $c_0$)
Sia $X = \ell^\infty$, $M = c_0$ e $x \in c$, con limite $L$. La successione $x - L \mathbf{1}$ appartiene a $c_0$, quindi $\operatorname{dist}(x, c_0) \le \lVert L \mathbf{1} \rVert_\infty = |L|$. Per l'altra disuguaglianza, il limite è un funzionale su $c$ con norma $1$, ed è $0$ su $c_0$. Per il @thm:hahn-norming ha un'estensione $f \in (\ell^\infty)^*$ con $\lVert f \rVert = 1$. Allora $\pm f \in M^0$, e $\pm f(x) = \pm L$. Dunque $\operatorname{dist}(x, c_0) = |L|$ per la @prop:hahn-distance.
:::

## I sottospazi di dimensione finita sono complementati

Il Capitolo 1 ha definito un sottospazio complementato di uno spazio di Banach (@def:bsp-complemented) e ha mostrato che un sottospazio chiuso di codimensione finita è complementato. Prometteva lo stesso risultato per i sottospazi di dimensione finita.

::: proposition prop:hahn-finite-complemented (Sottospazi di dimensione finita)
Sia $X$ uno spazio normato e sia $M$ un sottospazio di dimensione finita $n$, con base $e_1, \dots, e_n$. Esistono $f_1, \dots, f_n \in X^*$ con $f_i(e_j) = 1$ per $i = j$ e $0$ altrimenti. L'applicazione $P x = \sum_i f_i(x) e_i$ è una proiezione limitata di $X$ su $M$. Se $X$ è uno spazio di Banach, allora $M$ è complementato.
:::

::: proof
Ogni $m \in M$ ha un'unica forma $m = \sum_j t_j e_j$. I funzionali delle coordinate $g_i(m) = t_i$ sono lineari su $M$. Sono limitati, poiché ogni applicazione lineare su uno spazio normato di dimensione finita è limitata (@cor:nsp-finite-dim). Per il @thm:hahn-norming ogni $g_i$ ha un'estensione $f_i \in X^*$, e $f_i(e_j) = g_i(e_j)$ è $1$ per $i = j$ e $0$ altrimenti.

L'applicazione $P$ è lineare e $\lVert P x \rVert \le \big( \sum_i \lVert f_i \rVert \lVert e_i \rVert \big) \lVert x \rVert$. La sua immagine è contenuta in $M$, e $P e_j = e_j$ per ogni $j$, quindi $P m = m$ per $m \in M$. Dunque $P^2 = P$ con immagine $M$. Il nucleo $N = \{ x : P x = 0 \}$ è chiuso, $M$ è chiuso per il @cor:nsp-finite-dim, e $x = P x + (x - P x)$ con $P x \in M$ e $x - P x \in N$. Se $x \in M \cap N$, allora $x = P x = 0$. Dunque $M$ è complementato quando $X$ è uno spazio di Banach.
:::

::: lean prop:hahn-finite-complemented
:::

Per esempio, sia $M$ la retta delle costanti in $C[0, 1]$, con base $e_1 = \mathbf{1}$. Il funzionale $f_1(u) = u(0)$ ha $f_1(\mathbf{1}) = 1$, e $P u = u(0) \mathbf{1}$ è una proiezione di norma $1$. Il suo nucleo è il sottospazio chiuso delle $u$ con $u(0) = 0$.

## Duali separabili

::: proposition prop:hahn-dual-separable (Un duale separabile)
Sia $X$ uno spazio normato. Se $X^*$ è separabile, allora $X$ è separabile.
:::

::: proof
Possiamo supporre $X \ne \{0\}$. La sfera unitaria $S$ di $X^*$ è un sottoinsieme di uno spazio metrico separabile, quindi ha una successione densa $(f_n)$. Per ogni $n$ scegli $x_n \in X$ con $\lVert x_n \rVert \le 1$ e $f_n(x_n) \ge \frac12$. Questo è possibile, poiché $\lVert f_n \rVert = 1$. Sia $M$ la chiusura dello spazio generato dagli $x_n$. Le combinazioni finite degli $x_n$ con coefficienti razionali sono dense in $M$, quindi $M$ è separabile.

Supponi $M \ne X$ e sia $x_0 \in X$ con $x_0 \notin M$. Allora $\operatorname{dist}(x_0, M) > 0$, poiché $M$ è chiuso. Per la @prop:hahn-distance esiste $f \in M^0$ con $f(x_0) > 0$, quindi $f \ne 0$, e $f/\lVert f \rVert$ appartiene a $S \cap M^0$. Dunque possiamo supporre $f \in S$. Scegli $n$ tale che $\lVert f - f_n \rVert < \frac12$. Allora $f(x_n) = 0$, e
$$ \tfrac12 \le f_n(x_n) = (f_n - f)(x_n) \le \lVert f_n - f \rVert \lVert x_n \rVert < \tfrac12 . $$
Questo è falso, quindi $M = X$ e $X$ è separabile.
:::

::: lean prop:hahn-dual-separable
:::

Il viceversa è falsa. Lo spazio $\ell^1$ è separabile, ma il suo duale $\ell^\infty$ (@thm:bop-dual-ell1) non è separabile (@prop:bsp-ellinfty-nonseparable).

::: check chk:hahn-normed
1. In $\mathbb{R}^2$ con $\lVert \cdot \rVert_\infty$, trova tutti i funzionali normanti per $x_0 = (1, 1)$ e per $x_0 = (1, 0)$.
2. Per quali $a \in \ell^1$ il funzionale $\varphi_a(x) = \sum_k a_k x_k$ su $c_0$ raggiunge la sua norma in qualche $x$ con $\lVert x \rVert_\infty \le 1$?
3. Sia $M$ un sottospazio di uno spazio normato $X$. Dimostra che $M^0 = (\overline{M})^0$.
:::
