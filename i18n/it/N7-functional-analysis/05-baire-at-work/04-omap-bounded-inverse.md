---
title: Il teorema dell'inverso limitato
source: content/N7-functional-analysis/05-baire-at-work/04-omap-bounded-inverse.md
source_hash: "bea4d986"
translator: agent
reviewed_by: ""
---

Il Capitolo 3 ha costruito a mano alcuni inversi di operatori e ha trovato operatori iniettivi come $V$ i cui inversi non sono limitati. In quegli esempi l'immagine non era chiusa. Il teorema dell'applicazione aperta mostra che un inverso definito su tutto uno spazio di Banach è sempre limitato.

::: theorem thm:omap-bounded-inverse (Teorema dell'inverso limitato)
Siano $X$ e $Y$ spazi di Banach e sia $T \in B(X, Y)$.

1. Se $T$ è biiettivo, allora $T^{-1}$ è limitato.
2. Se $T$ è iniettivo e la sua immagine è chiusa, allora $T$ è limitato inferiormente.
:::

::: proof
1. Per la parte 2 del @thm:omap-open-mapping, $x = T^{-1} y$ soddisfa $\lVert x \rVert \le c \lVert y \rVert$.
2. L'immagine $R$ è un sottospazio chiuso di $Y$, quindi è uno spazio di Banach. La parte 1 si applica a $T \colon X \to R$ e dà $\lVert x \rVert \le \lVert T^{-1} \rVert \, \lVert T x \rVert$.
:::

::: lean thm:omap-bounded-inverse
:::

La parte 1 è il **teorema dell'inverso limitato** e la parte 2 è il viceversa del @thm:bop-closed-range promesso nel Capitolo 3. Insieme dicono che un operatore iniettivo tra spazi di Banach ha immagine chiusa esattamente quando è limitato inferiormente. Quando $T$ ha un nucleo, la parte 2 del @thm:omap-open-mapping sceglie una buona soluzione in ogni classe $x + \ker T$. Nell'esempio della Sezione 5.3 il nucleo di $D$ è formato dalle costanti e la costante migliore $\frac32$ viene dalla scelta migliore in ogni classe $V g + C$.

Per esempio, sia $\varphi \in C[0, 1]$ e sia $(M_\varphi f)(x) = \varphi(x) f(x)$ su $L^2[0, 1]$. Se gli zeri di $\varphi$ formano un insieme di misura nulla, allora $M_\varphi$ è iniettivo. Se $|\varphi| \ge c > 0$ su $[0, 1]$, allora $\lVert M_\varphi f \rVert \ge c \lVert f \rVert$ e l'immagine è chiusa. Ora supponiamo che gli zeri di $\varphi$ formino un insieme di misura nulla e sia $\varphi(x_0) = 0$. Allora per ogni $\varepsilon > 0$ esiste un intervallo $I$ intorno a $x_0$ con $|\varphi| < \varepsilon$ su $I$. La funzione $f = \mathbb{1}_I / \sqrt{|I|}$ ha $\lVert f \rVert = 1$ e $\lVert M_\varphi f \rVert \le \varepsilon$. Quindi $M_\varphi$ non è limitato inferiormente e, per la parte 2, la sua immagine non è chiusa. L'operatore $M$ del Capitolo 3 è il caso $\varphi(x) = x$.

## Confronto tra norme

Due norme su uno spazio vettoriale sono equivalenti se ciascuna è maggiorata da un multiplo costante dell'altra.

::: proposition prop:omap-equivalent-norms (Due norme complete)
Siano $\lVert \cdot \rVert_a$ e $\lVert \cdot \rVert_b$ due norme su uno spazio vettoriale $X$ e sia $X$ completo rispetto a entrambe. Se $\lVert x \rVert_b \le C \lVert x \rVert_a$ per ogni $x$, allora le due norme sono equivalenti.
:::

::: proof
L'identità da $(X, \lVert \cdot \rVert_a)$ a $(X, \lVert \cdot \rVert_b)$ è una biiezione limitata tra spazi di Banach. Il suo inverso è limitato per il @thm:omap-bounded-inverse, quindi $\lVert x \rVert_a \le C' \lVert x \rVert_b$.
:::

::: lean prop:omap-equivalent-norms
:::

Su $C[0, 1]$ si ha $\lVert f \rVert_1 \le \lVert f \rVert_\infty$ e la norma del sup è completa. Quindi la proposizione permette di decidere se $\lVert \cdot \rVert_1$ è completa su $C[0, 1]$, come chiede l'@exr:omap-l1-incomplete.

## I coefficienti di Fourier di una funzione integrabile

Per $f \in L^1[-\pi, \pi]$ siano $a_k$ e $b_k$ i suoi coefficienti di Fourier, con il fattore $\frac{1}{\pi}$ come in N3, e sia $F f = (a_0, a_1, b_1, a_2, b_2, \ldots)$. Allora $|a_k|, |b_k| \le \frac{1}{\pi} \lVert f \rVert_1$, quindi $F$ è un operatore limitato in $\ell^\infty$ con $\lVert F \rVert \le \frac{1}{\pi}$.

::: proposition prop:omap-fourier-not-onto (L'applicazione di Fourier non è suriettiva)
L'applicazione $F$ è un operatore iniettivo da $L^1[-\pi, \pi]$ in $c_0$ e non è suriettiva su $c_0$.
:::

::: proof
*In $c_0$.* La funzione indicatrice di un intervallo $[c, d]$ ha $a_k = (\sin k d - \sin k c)/(k \pi)$ e $b_k = (\cos k c - \cos k d)/(k \pi)$ per $k \ge 1$, e questi coefficienti tendono a $0$. Quindi $F$ manda le funzioni a gradini in $c_0$. Le funzioni a gradini sono dense in $L^1[-\pi, \pi]$ per il @thm:lsp-dense, $F$ è limitato e $c_0$ è chiuso in $\ell^\infty$. Quindi $F$ manda $L^1[-\pi, \pi]$ in $c_0$.

*Iniettivo.* Sia $F f = 0$ e sia $G(x) = \int_{-\pi}^x f$. Allora $G$ è continua con $G(-\pi) = 0 = \pi a_0 = G(\pi)$. Un'integrazione per parti mostra che i coefficienti $a_k$ e $b_k$ di $G$ sono $0$ per $k \ge 1$. Per il @thm:hilb-trig-complete, $G$ è costante, quindi $G = 0$ e $f = G' = 0$ quasi ovunque per il @thm:ldiff-lebesgue-differentiation. L'@exr:omap-fourier-injective dà i dettagli.

*Non suriettiva.* Se $F$ fosse suriettiva su $c_0$, allora il @thm:omap-bounded-inverse darebbe una costante $C$ con $\lVert f \rVert_1 \le C \lVert F f \rVert_\infty$ per ogni $f$. Il nucleo di Dirichlet $D_n = 1 + 2 \sum_{k=1}^n \cos k t$ dell'@eq:baire-dirichlet-kernel ha $a_k = 2$ per $0 \le k \le n$ e tutti gli altri coefficienti uguali a $0$. Quindi $\lVert F D_n \rVert_\infty = 2$, mentre $\lVert D_n \rVert_1 = 2 \pi L_n \to \infty$ per l'@eq:baire-lebesgue-constants.
:::

::: lean prop:omap-fourier-not-onto
:::

La prima parte è il lemma di Riemann-Lebesgue. La dimostrazione che $F$ non è suriettiva non esibisce una particolare successione infinitesima fuori dall'immagine di $F$. I coefficienti delle funzioni in $L^1$ tendono a $0$ con velocità molto diverse, come mostra la @fig:omap-fourier.

::: figure fig:omap-fourier {fig=n7-omap-fourier width=0.7}
Il massimo tra $|a_k|$ e $|b_k|$ per tre funzioni di $L^1[-\pi, \pi]$, su scala logaritmica: $|t|$ (circa $1/k^2$), la funzione indicatrice di $[0, \pi]$ (circa $1/k$) e $|t|^{-1/2}$ (circa $1/\sqrt{k}$). La successione infinitesima $1 / \log(k + 1)$ tende a $0$ più lentamente di tutte e tre. La figura non dice che questa successione è fuori dall'immagine.
:::

## Ogni spazio di Banach separabile è un quoziente di $\ell^1$

::: proposition prop:omap-quotient-ell1 (Quozienti di $\ell^1$)
Sia $X \ne \{0\}$ uno spazio di Banach separabile. Esiste un sottospazio chiuso $M$ di $\ell^1$ tale che $\ell^1 / M$ è isomorfo a $X$.
:::

::: proof
La sfera unitaria di $X$ è separabile, come sottoinsieme di uno spazio metrico separabile. Sia $(x_k)$ una successione densa nella sfera e sia $T a = \sum_k a_k x_k$ per $a \in \ell^1$. La serie converge assolutamente e $\lVert T a \rVert \le \lVert a \rVert_1$. Sia $y \in B_X$ con $y \ne 0$ e sia $\varepsilon > 0$. Scegli $k$ tale che $\lVert x_k - y / \lVert y \rVert \rVert < \varepsilon$. Allora $a = \lVert y \rVert e_k$ appartiene alla palla unitaria di $\ell^1$ e $\lVert T a - y \rVert < \varepsilon$. Quindi la chiusura di $T(B_{\ell^1})$ contiene $B_X$, e il passo 2 della dimostrazione del @thm:omap-open-mapping, con $\delta = 1$, mostra che $T$ è suriettiva.

Sia $M$ il nucleo di $T$, un sottospazio chiuso. L'applicazione $\tilde T [a] = T a$ è ben definita su $\ell^1 / M$, lineare e biiettiva. È limitata, poiché $\lVert T a \rVert = \lVert T (a - m) \rVert \le \lVert a - m \rVert_1$ per ogni $m \in M$. Lo spazio $\ell^1 / M$ è uno spazio di Banach per il @thm:bsp-ellp-complete e il @thm:bsp-quotient-banach. Per il @thm:omap-bounded-inverse, $\tilde T$ è un isomorfismo (@def:bsp-isomorphism).
:::

::: lean prop:omap-quotient-ell1
:::

Infatti $\tilde T$ conserva la norma (@exr:omap-quotient-isometric).

::: check chk:omap-bounded-inverse
1. L'operatore di Volterra $V$ su $L^2[0, 1]$ è limitato e iniettivo, ma il suo inverso non è limitato. Perché questo non contraddice il @thm:omap-bounded-inverse?
2. Su $\ell^1$ si ha $\lVert x \rVert_\infty \le \lVert x \rVert_1$. Dimostra che le due norme non sono equivalenti. Che cosa ne segue per $(\ell^1, \lVert \cdot \rVert_\infty)$?
3. Sia $D x = (x_k / k)$ su $\ell^2$. Dimostra che $D$ è iniettivo con immagine densa. È suriettivo?
:::
