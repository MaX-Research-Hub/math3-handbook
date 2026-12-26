---
title: Misure immagine
source: content/N6-measure/04-measurable-functions/07-mfn-image.md
source_hash: "b56eaa72"
translator: agent
reviewed_by: ""
---

Un'applicazione misurabile trasporta una misura da uno spazio a un altro. Misuriamo un insieme del nuovo spazio tramite la misura della sua controimmagine. Questa sezione comincia con la funzione quadrato su $[0, 1]$, poi dà la definizione e si conclude con la funzione di distribuzione di una funzione misurabile.

## La funzione quadrato

Sia $T(x) = x^2$ su $[0, 1]$, con la misura di Lebesgue $m$ su $[0, 1]$. Scegli un punto $x$ a caso, in modo uniforme, e considera $y = x^2$. Dove cade $y$? Per $0 \le t \le 1$,
$$ \{ x \in [0, 1] : x^2 \le t \} = [0, \sqrt{t}] , $$
quindi $y \le t$ su un insieme di misura $\sqrt{t}$. Definisci $\nu(B) = m(T^{-1}(B))$ per gli insiemi di Borel $B \subseteq [0, 1]$. Allora per $0 < a < b \le 1$,
$$ \nu([a, b]) = \sqrt{b} - \sqrt{a} = \int_a^b \frac{dy}{2 \sqrt{y}} . $$
Quindi $\nu$ ha densità $\frac{1}{2 \sqrt{y}}$, che è grande vicino a $0$. I quattro quarti di $[0, 1]$ vanno negli intervalli $[0, \frac{1}{16}]$, $[\frac{1}{16}, \frac14]$, $[\frac14, \frac{9}{16}]$ e $[\frac{9}{16}, 1]$. Ognuno di essi ha misura $\nu$ pari a $\frac14$, e il primo è il più corto. Lo mostra la @fig:mfn-image.

::: figure fig:mfn-image {fig=n6-mfn-image width=0.95}
A sinistra: il grafico di $y = x^2$ su $[0, 1]$. I quattro quarti dell'asse $x$ vanno in quattro intervalli dell'asse $y$, ciascuno di misura $\nu$ pari a $\frac14$. A destra: la densità $\frac{1}{2\sqrt{y}}$ di $\nu$, con gli stessi quattro intervalli. Ogni strato sotto la curva ha area $\frac14$.
:::

## La definizione

::: definition def:mfn-image (Misura immagine)
Sia $(X, \mathcal{A}, \mu)$ uno spazio di misura, $(Y, \mathcal{B})$ uno spazio misurabile e $T : X \to Y$ un'applicazione misurabile. La **misura immagine** di $\mu$ tramite $T$ è
$$ T_*\mu(B) = \mu(T^{-1}(B)), \qquad B \in \mathcal{B} . $$
Altri nomi sono push-forward di $\mu$ e distribuzione di $T$.
:::

L'insieme $T^{-1}(B)$ appartiene a $\mathcal{A}$ perché $T$ è misurabile, quindi la definizione ha senso. Nell'esempio precedente, $\nu = T_*m$.

::: proposition prop:mfn-image-measure
Nella @def:mfn-image, $T_*\mu$ è una misura su $(Y, \mathcal{B})$ con $T_*\mu(Y) = \mu(X)$. Se $S : Y \to Z$ è una seconda applicazione misurabile, allora $(S \circ T)_*\mu = S_*(T_*\mu)$.
:::

::: proof
Prima di tutto $T_*\mu(\varnothing) = \mu(\varnothing) = 0$ e $T_*\mu(Y) = \mu(X)$. Se $B_1, B_2, \dots$ sono insiemi disgiunti in $\mathcal{B}$, le loro controimmagini sono disgiunte, e l'controimmagine dell'unione è l'unione delle controimmagini. Quindi
$$ T_*\mu\Big(\bigcup_n B_n\Big) = \mu\Big(\bigcup_n T^{-1}(B_n)\Big) = \sum_n \mu(T^{-1}(B_n)) = \sum_n T_*\mu(B_n) . $$
Per l'ultima affermazione, $(S \circ T)^{-1}(C) = T^{-1}(S^{-1}(C))$ per ogni $C$.
:::

Ecco quattro esempi su $\mathbb{R}$, con la misura di Lebesgue $m$.

1. Traslazione. Sia $T(x) = x + c$. Allora $T^{-1}(B) = B - c$, e $m(B - c) = m(B)$ per la @prop:omeas-translate-line. Quindi $T_*m = m$: la traslazione non cambia la misura di Lebesgue.
2. Dilatazione. Sia $T(x) = r x$ con $r \ne 0$. Allora $T^{-1}(B) = r^{-1} B$, quindi $T_*m = |r|^{-1} m$. La funzione $x \mapsto 2x$ distribuisce la massa su una lunghezza doppia, quindi ogni insieme riceve metà della misura.
3. Una funzione costante. Se $T(x) = c$ per ogni $x$ e $\mu$ è una misura qualsiasi, allora $T^{-1}(B)$ è $X$ quando $c \in B$ e $\varnothing$ altrimenti. Quindi $T_*\mu = \mu(X) \, \delta_c$, un multiplo della [[dirac-measure|misura di Dirac]] in $c$.
4. La funzione quantile. Sia $F$ una funzione di ripartizione e $G$ la sua funzione quantile su $(0, 1)$. Per la @prop:omeas-quantile, $G^{-1}(B)$ è un insieme di Borel e $m(G^{-1}(B)) = \mu_F(B)$. Nel linguaggio di questo capitolo, $G$ è una funzione misurabile e $G_*m = \mu_F$. Quindi ogni probabilità di Borel su $\mathbb{R}$ è un'immagine della misura di Lebesgue su $(0, 1)$.

## La funzione di distribuzione di una funzione

Sia $f$ una funzione misurabile su $(X, \mathcal{A}, \mu)$. La funzione di distribuzione di $f$ è
$$ \lambda_f(t) = \mu\{ x : |f(x)| > t \}, \qquad t \ge 0 . $$
È la misura immagine di $\mu$ tramite $|f|$, valutata sulle semirette: $\lambda_f(t) = |f|_*\mu((t, \infty])$. La funzione $\lambda_f$ dimentica dove $f$ è grande e ricorda solo quanta parte dello spazio ha $|f|$ sopra ciascun livello. Il Capitolo 7 dimostra la formula a strati, che calcola l'integrale di $|f|$ a partire solo da $\lambda_f$.

Per esempio, sia $\mu = m$ su $[0, 1]$, e sia $f(x) = 2x$ su $[0, \frac12]$, $f(x) = 1$ su $[\frac12, \frac34]$ e $f(x) = 4x - 2$ su $[\frac34, 1]$. Per $0 \le t < 1$, $f(x) > t$ esattamente quando $x > \frac{t}{2}$, quindi $\lambda_f(t) = 1 - \frac{t}{2}$. Per $1 \le t < 2$, $f(x) > t$ esattamente quando $x > \frac{t + 2}{4}$, quindi $\lambda_f(t) = \frac{2 - t}{4}$. E $\lambda_f(t) = 0$ per $t \ge 2$. In $t = 1$ il valore scende da $\frac12$ a $\frac14$. L'ampiezza del salto è $\frac14 = m\{f = 1\}$, la lunghezza del pezzo piatto di $f$. La @fig:mfn-distribution mostra $f$ e $\lambda_f$.

::: figure fig:mfn-distribution {fig=n6-mfn-distribution width=0.95}
A sinistra: la funzione $f$ su $[0, 1]$, con un pezzo piatto a livello $1$ su $[\frac12, \frac34]$. A destra: la sua funzione di distribuzione $\lambda_f(t) = m\{f > t\}$. È decrescente, continua a destra, e salta verso il basso di $\frac14$ in $t = 1$, la quota del pezzo piatto.
:::

::: proposition prop:mfn-distribution-function
La funzione $\lambda_f$ è decrescente e continua a destra su $[0, \infty)$. Se $\lambda_f(t_0) < \infty$ per qualche $t_0$, allora $\lambda_f(t) \to \mu\{|f| = \infty\}$ per $t \to \infty$.
:::

::: proof
Se $s < t$ allora $\{|f| > t\} \subseteq \{|f| > s\}$, quindi $\lambda_f(t) \le \lambda_f(s)$. Fissa $t$. Al crescere di $n$, gli insiemi $\{|f| > t + \frac1n\}$ crescono, e la loro unione è $\{|f| > t\}$. Per la continuità dal basso nel @thm:salg-continuity, $\lambda_f(t + \frac1n) \to \lambda_f(t)$. Poiché $\lambda_f$ è decrescente, questo dà la continuità a destra. Per l'ultima affermazione, gli insiemi $\{|f| > n\}$ con $n \ge t_0$ decrescono, il primo ha misura finita, e la loro intersezione è $\{|f| = \infty\}$. La continuità dall'alto completa la dimostrazione.
:::

I salti di $\lambda_f$ provengono dai pezzi piatti di $|f|$: $\lambda_f$ salta in $t$ esattamente quando $\mu\{|f| = t\} > 0$, e allora il salto è $\mu\{|f| = t\}$ (@exr:mfn-distribution-jumps).

::: check chk:mfn-image
1. Sia $T(x) = 2x$ su $[0, 1]$ con la misura di Lebesgue. Calcola $T_*m([0, 1])$ e $T_*m([1, 2])$.
2. Sia $\mu = \delta_0 + \delta_1$ su $\mathbb{R}$ e $T(x) = x^2 - x$. Calcola $T_*\mu$.
3. Calcola $\lambda_f$ per $f = \mathbf{1}_{[0, 1]} + 2 \cdot \mathbf{1}_{[1, 4]}$ su $\mathbb{R}$ con la misura di Lebesgue.
:::
