---
title: Limiti puntuali di funzioni continue
source: content/N3-real-analysis/09-baire/05-baire-class-one.md
source_hash: "9cd77572"
translator: agent
reviewed_by: ""
---

Un limite uniforme di funzioni continue è continuo (@thm:nsp-uniform-limit). Un limite puntuale può non esserlo. Nella @fig:baire-class-one le funzioni continue $f_n(x) = \tfrac{2}{\pi} \arctan(nx)$ convergono in ogni punto a una funzione che salta in $0$. Baire si chiese quanto possa essere irregolare un limite di questo tipo. La sua risposta è che il limite è continuo nei punti di un insieme residuale.

::: figure fig:baire-class-one {fig=n3-baire-class-one width=0.6}
Le funzioni continue $f_n(x) = \tfrac{2}{\pi} \arctan(nx)$ su $[-1, 1]$ per $n = 1, 4, 16, 64$. In ogni punto convergono alla funzione che vale $-1$ per $x < 0$, $0$ in $0$ e $1$ per $x > 0$ (spessa). Il limite è continuo in ogni punto tranne che in $0$.
:::

::: definition def:baire-class-one (Prima classe di Baire)
Sia $X$ uno spazio metrico. Una funzione $f \colon X \to \mathbb{R}$ è di **prima classe di Baire** quando esistono funzioni continue $f_n \colon X \to \mathbb{R}$ tali che $f_n(x) \to f(x)$ per ogni $x \in X$.
:::

::: lean def:baire-class-one
:::

Baire chiamava le funzioni continue funzioni di classe zero. Una funzione continua è anche di classe uno, con $f_n = f$ per ogni $n$.

::: example ex:baire-class-one (Funzioni di prima classe di Baire)
1. Il limite della @fig:baire-class-one è di prima classe di Baire.
2. Sia $F$ un insieme chiuso di uno spazio metrico $X$, e sia $f_n(x) = \max(0, 1 - n \, d(x, F))$. Ciascuna $f_n$ è continua, con valori in $[0, 1]$. Per $x \in F$, $f_n(x) = 1$. Per $x \notin F$, $d(x, F) > 0$ poiché $F$ è chiuso, e $f_n(x) = 0$ appena $n > 1/d(x, F)$. Quindi la funzione indicatrice $\mathbf{1}_F$ è di prima classe di Baire. Un esempio è la funzione $\mathbf{1}_C$ dell'insieme di Cantor nell'@ex:baire-continuity-sets.
3. Sia $f$ derivabile su un intervallo aperto $I$, e sia $[c, d] \subseteq I$ con $d + \delta \in I$ per un certo $\delta > 0$. Per $n > 1/\delta$ le funzioni $g_n(x) = n \big( f(x + \tfrac1n) - f(x) \big)$ sono continue su $[c, d]$, e $g_n(x) \to f'(x)$ per la @def:derivative. Quindi $f'$ è di prima classe di Baire su $[c, d]$.
:::

::: theorem thm:baire-class-one (Teorema di Baire sui limiti di funzioni continue)
Sia $X$ uno spazio metrico completo e sia $f \colon X \to \mathbb{R}$ di prima classe di Baire. Allora l'insieme dei punti in cui $f$ è continua è un insieme $G_\delta$ denso di $X$. In particolare è residuale.
:::

::: proof
Siano $G_n$ gli insiemi aperti del @thm:baire-continuity-points. L'insieme dei punti di continuità è $\bigcap_n G_n$, un insieme $G_\delta$. Per il @thm:baire-category è denso se lo è ogni $G_n$. Fissiamo $n$, poniamo $\delta = \tfrac{1}{4n}$ e sia $W$ un aperto non vuoto. Troviamo un punto di $G_n$ in $W$.

Sia $f_m \to f$ in ogni punto, con ogni $f_m$ continua. Per $N \ge 1$ sia
$$ F_N = \{ x \in X : |f_m(x) - f_k(x)| \le \delta \text{ per ogni } m, k \ge N \} . $$
Ogni insieme $\{ x : |f_m(x) - f_k(x)| \le \delta \}$ è chiuso, poiché $f_m - f_k$ è continua. Quindi $F_N$ è chiuso, come intersezione di insiemi chiusi. In ogni $x$ la successione $(f_m(x))$ converge, dunque è una successione di Cauchy, e $x \in F_N$ per qualche $N$. Quindi $X = \bigcup_N F_N$. Per il punto 3 del @cor:baire-category l'insieme $\bigcup_N \operatorname{int} F_N$ è denso, quindi interseca $W$. Scegliamo $N$ e un punto $x_0$ con $x_0 \in W \cap \operatorname{int} F_N$, e un $r > 0$ con $B(x_0, r) \subseteq W \cap F_N$.

Su $B(x_0, r)$ si ha $|f_m - f_N| \le \delta$ per ogni $m \ge N$. Per $m \to \infty$ si ottiene $|f - f_N| \le \delta$ su $B(x_0, r)$. La funzione $f_N$ è continua in $x_0$, quindi esiste un $r' \le r$ tale che $|f_N(y) - f_N(x_0)| < \delta$ per $y \in B(x_0, r')$. Per $y, z \in B(x_0, r')$,
$$ |f(y) - f(z)| \le |f(y) - f_N(y)| + |f_N(y) - f_N(x_0)| + |f_N(x_0) - f_N(z)| + |f_N(z) - f(z)| < 4 \delta = \tfrac1n . $$
Quindi $x_0 \in G_n \cap W$, e $G_n$ è denso.
:::

La dimostrazione usa la completezza solo attraverso il @cor:baire-category, quindi il teorema vale in ogni spazio di Baire. Applicato ai sottoinsiemi chiusi di $X$, fornisce un criterio per la classe uno (@exr:baire-class-one-closed).

## Derivate

Il terzo esempio qui sopra dà un fatto sulle derivate che non menziona limiti.

::: corollary cor:baire-derivative (Punti di continuità di una derivata)
Sia $f$ derivabile su un intervallo aperto $I$. Allora $f'$ è continua in ogni punto di un insieme $G_\delta$ denso di $I$. In particolare $f'$ è continua in una quantità non numerabile di punti di ogni sottointervallo.
:::

::: proof
Per il @thm:baire-continuity-points, applicato a $f' \colon I \to \mathbb{R}$, i punti di continuità di $f'$ formano un insieme $G_\delta$ di $I$. Sia $(c', d')$ un intervallo aperto contenuto in $I$ con $c' < d'$, e scegliamo $c < d$ con $[c, d] \subseteq (c', d')$. Per il punto 3 dell'@ex:baire-class-one, la restrizione di $f'$ a $[c, d]$ è di prima classe di Baire, e $[c, d]$ è completo. Per il @thm:baire-class-one questa restrizione è continua nei punti di un insieme denso di $[c, d]$, quindi in qualche punto di $(c, d)$. In un punto dell'intervallo aperto $(c, d)$, la continuità della restrizione è la continuità di $f'$. Quindi ogni sottointervallo contiene un punto di continuità di $f'$, e l'insieme di questi punti è denso. È non numerabile in ogni sottointervallo per l'@exr:baire-dense-g-delta.
:::

::: example ex:baire-derivatives (Derivate e loro punti di continuità)
1. Sia $f(x) = x^2 \sin(1/x)$ per $x \ne 0$ e $f(0) = 0$, come nel @pit:fs-chord-straddle. Allora $f'(0) = 0$, e $f'(x) = 2x \sin(1/x) - \cos(1/x)$ per $x \ne 0$. La derivata esiste in ogni punto, ma è discontinua in $0$, poiché $\cos(1/x)$ assume i valori $1$ e $-1$ intorno a $0$. È continua in ogni $x \ne 0$, in accordo con il @cor:baire-derivative.
2. La funzione di Dirichlet $\mathbf{1}_{\mathbb{Q}}$ non è continua in nessun punto (@prop:cont-dirichlet). Per il @thm:baire-class-one non è di prima classe di Baire su $\mathbb{R}$. Quindi non è un limite puntuale di funzioni continue, e per il @cor:baire-derivative non è la derivata di una funzione su $\mathbb{R}$.
:::

Il teorema di Darboux dà un'altra proprietà delle derivate: assumono tutti i valori compresi tra due dei loro valori (@prop:darboux). Nemmeno questo criterio è soddisfatto dalla funzione di Dirichlet. Il corollario di questa sezione consente alla derivata di essere discontinua in molti punti, ma solo nei punti di un insieme magro.

La funzione di Dirichlet è un limite di limiti di funzioni continue. Per ogni $x$,
$$ \mathbf{1}_{\mathbb{Q}}(x) = \lim_{m \to \infty} \lim_{n \to \infty} \big( \cos(m! \, \pi x) \big)^{2n} . $$
Se $x = p/q$, allora $m! \, x$ è un intero per $m \ge q$, e il limite interno è $1$. Se $x$ è irrazionale, allora $m! \, x$ non è mai un intero, $|\cos(m! \, \pi x)| < 1$, e il limite interno è $0$. Baire mise funzioni come questa nella classe due, e le classi proseguono attraverso tutti gli ordinali numerabili [@kechris1995].

::: check chk:baire-class-one
1. Trova funzioni continue $f_n$ su $\mathbb{R}$ che convergano in ogni punto alla funzione che vale $1$ in $0$ e $0$ altrove.
2. Nella dimostrazione del @thm:baire-class-one, perché l'insieme $F_N$ è chiuso?
3. La funzione $\mathbf{1}_{\mathbb{Z}}$ è la derivata di una funzione su $\mathbb{R}$? Usa la @prop:darboux.
:::
