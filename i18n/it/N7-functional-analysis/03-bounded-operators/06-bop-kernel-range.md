---
title: Nuclei e immagini
source: content/N7-functional-analysis/03-bounded-operators/06-bop-kernel-range.md
source_hash: "05d4e415"
translator: agent
reviewed_by: ""
---

Sia $T \in B(X, Y)$. Il suo nucleo $\ker T = \{ x \in X : T x = 0 \}$ è la controimmagine dell'insieme chiuso $\{0\}$ tramite un'applicazione continua, quindi è un sottospazio chiuso di $X$. La sua immagine $T(X)$ è un sottospazio di $Y$, ma può non essere chiuso. In dimensione finita ogni sottospazio è chiuso (@cor:nsp-finite-dim), quindi questa domanda è nuova.

## L'immagine di $V$

L'immagine di $V$ è uno spazio di funzioni con una derivata in più rispetto a $L^2[0, 1]$.

::: proposition prop:bop-volterra-range (L'immagine di $V$)
L'operatore $V$ su $L^2[0, 1]$ è iniettivo. La sua immagine è
$$ R = \{ F : F \text{ è assolutamente continua su } [0, 1], \ F(0) = 0, \ F' \in L^2[0, 1] \} , $$
e $V^{-1} F = F'$ su $R$. L'immagine è densa in $L^2[0, 1]$, ma non è chiusa.
:::

::: proof
Sia $f \in L^2[0, 1]$, quindi $f \in L^1[0, 1]$, e sia $F = V f$. Per la parte 1 del @thm:ldiff-ftc, $F' = f$ quasi ovunque. Dunque $F$ soddisfa la parte 2 dello stesso teorema, è assolutamente continua, con $F(0) = 0$ e $F' \in L^2$. In particolare $V f = 0$ implica $f = 0$ quasi ovunque, quindi $V$ è iniettivo. Viceversa, sia $F \in R$. Per la parte 2 del @thm:ldiff-ftc, $F(x) = \int_0^x F' = V(F')(x)$.

Per la densità, sia $u \in L^2[0, 1]$ e $\varepsilon > 0$. Prolunga $u$ a $\mathbb{R}$ con il valore $0$. Per il @thm:lsp-dense esiste una funzione continua $g$ tale che $\lVert u - g \rVert < \varepsilon$ su $[0, 1]$. Una funzione continua su $[0, 1]$ è limite uniforme di spezzate, quindi possiamo supporre che $g$ sia una spezzata. Sostituisci poi $g$ su $[0, \delta]$ con il segmento da $(0, 0)$ a $(\delta, g(\delta))$. Questo cambia $g$ al più di $2 \lVert g \rVert_\infty$ su un insieme di lunghezza $\delta$, quindi al più di $2 \lVert g \rVert_\infty \sqrt\delta$ in $L^2$. La nuova spezzata appartiene a $R$ e per $\delta$ abbastanza piccolo dista da $u$ meno di $2 \varepsilon$.

La costante $1$ non appartiene a $R$. Una funzione continua $F$ uguale a $1$ quasi ovunque è uguale a $1$ ovunque, quindi $F(0) \ne 0$. Un sottospazio denso che è chiuso coincide con tutto lo spazio, quindi $R$ non è chiuso.
:::

::: lean prop:bop-volterra-range
:::

La @fig:bop-range mostra come funzioni di $R$ si avvicinano a una funzione fuori da $R$. Il gradino $u = \mathbb{1}_{[1/2, 1]}$ salta in $\frac12$. La rampa $F_n$ vale $0$ fino a $\frac12$, cresce linearmente fino a $1$ in $\frac12 + \frac1n$ e resta $1$ dopo. Allora $F_n = V f_n$ con $f_n = n \, \mathbb{1}_{[1/2, 1/2 + 1/n]}$, e $\lVert F_n - u \rVert^2 = \int_0^{1/n} (1 - n t)^2 \, dt = 1/(3n)$. Dunque $F_n \to u$ in $L^2$, mentre $\lVert f_n \rVert = \sqrt{n} \to \infty$.

::: figure fig:bop-range {fig=n7-bop-range width=0.7}
Il gradino $\mathbb{1}_{[1/2, 1]}$, che non appartiene all'immagine di $V$, e le rampe $F_n$ dell'immagine per $n = 4, 8, 16$. Le rampe tendono al gradino in $L^2[0, 1]$, con $\lVert F_n - \mathbb{1}_{[1/2, 1]} \rVert = 1/\sqrt{3n}$.
:::

Quindi l'equazione $V f = u$ non ha soluzione per il gradino $u$, e ha soluzioni $f_n$ per le funzioni vicine $F_n$, con norme grandi. Una piccola variazione dei dati provoca una grande variazione della soluzione. Un'equazione di questo tipo si dice mal posta, e le equazioni integrali del primo tipo, $T f = g$ con un operatore integrale $T$, sono spesso mal poste.

## Operatori limitati inferiormente

L'immagine di $M$ è densa per lo stesso motivo. Se $u \in L^2[0, 1]$ è $0$ su $[0, \delta]$, allora $u = M (u/x)$, con $|u/x| \le |u|/\delta$. Questi $u$ sono dense, poiché $\lVert u - u \, \mathbb{1}_{[\delta, 1]} \rVert \to 0$ per $\delta \to 0$. Ma $1$ non appartiene all'immagine. Quindi l'immagine di $M$ non è chiusa. In entrambi gli esempi una successione di vettori unitari viene mandata vicino a $0$. Il teorema seguente mostra che questo è l'unico ostacolo.

Un operatore $T \in B(X, Y)$ è limitato inferiormente se esiste $c > 0$ tale che $\lVert T x \rVert \ge c \lVert x \rVert$ per ogni $x \in X$. Allora $T$ è iniettivo.

::: theorem thm:bop-closed-range (Limitato inferiormente implica immagine chiusa)
Sia $X$ uno spazio di Banach e sia $T \in B(X, Y)$ limitato inferiormente con costante $c$. Allora l'immagine di $T$ è chiusa in $Y$ e $T$ è un operatore invertibile da $X$ sulla sua immagine, con $\lVert T^{-1} \rVert \le 1/c$.
:::

::: proof
Sia $T x_n \to y$ in $Y$. Allora $\lVert x_n - x_m \rVert \le c^{-1} \lVert T x_n - T x_m \rVert$, quindi $(x_n)$ è una successione di Cauchy in $X$. Converge a un $x$, e $T x = \lim T x_n = y$ per continuità. Dunque $y$ appartiene all'immagine. L'inverso $T^{-1}$ sull'immagine è lineare e $\lVert T^{-1} y \rVert \le c^{-1} \lVert y \rVert$ per $y = T x$.
:::

::: lean thm:bop-closed-range
:::

Lo shift a destra soddisfa $\lVert S x \rVert = \lVert x \rVert$, quindi è limitato inferiormente con $c = 1$. La sua immagine $\{ x : x_1 = 0 \}$ è chiusa. L'operatore $M$ non è limitato inferiormente. Le funzioni $f_n = \sqrt{n} \, \mathbb{1}_{[0, 1/n]}$ hanno $\lVert f_n \rVert = 1$ e $\lVert M f_n \rVert^2 = n \int_0^{1/n} x^2 \, dx = 1/(3 n^2)$. Lo stesso vale per $V$: per $f_n(x) = \sqrt2 \cos(n \pi x)$, $\lVert f_n \rVert = 1$ e $V f_n = \sqrt2 \sin(n \pi x)/(n \pi)$ ha norma $1/(n\pi)$.

Il viceversa del @thm:bop-closed-range vale anche quando $Y$ è uno spazio di Banach. Un operatore iniettivo con immagine chiusa è limitato inferiormente. Per dimostrarlo serve il teorema dell'applicazione aperta del Capitolo 5. Senza completezza il teorema non vale: su $c_{00}$ con la norma di $\ell^2$, l'applicazione $x \mapsto x$ in $\ell^2$ conserva le norme e la sua immagine $c_{00}$ non è chiusa.

::: check chk:bop-kernel-range
1. Trova il nucleo e l'immagine dello shift a sinistra $S^*$ su $\ell^2$. Sono chiusi?
2. $x^{1/2}$ appartiene all'immagine di $V$? E $x^{3/4}$?
3. $M + I$ è limitato inferiormente? E $M - \frac12 I$?
:::
