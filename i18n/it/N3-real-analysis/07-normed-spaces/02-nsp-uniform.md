---
title: Convergenza uniforme di applicazioni
source: content/N3-real-analysis/07-normed-spaces/02-nsp-uniform.md
source_hash: "f5204e53"
translator: agent
reviewed_by: ""
---

N1 ha definito la convergenza uniforme per funzioni reali su un insieme $D \subseteq \mathbb{R}$. La definizione usa solo la distanza $|f_n(x) - f(x)|$ tra due valori. Funziona quindi anche per applicazioni da un insieme qualsiasi in uno spazio metrico qualsiasi, come curve in $\mathbb{R}^m$ o applicazioni a valori in uno spazio di funzioni.

::: definition def:nsp-uniform-convergence (Convergenza uniforme)
Sia $X$ un insieme, sia $(Y, d)$ uno spazio metrico e siano $f_n, f \colon X \to Y$. La successione $(f_n)$ **converge uniformemente** a $f$ su $X$ quando per ogni $\varepsilon > 0$ esiste un $N$ tale che
$$ d\big( f_n(x), f(x) \big) < \varepsilon \quad \text{per ogni } n \ge N \text{ e ogni } x \in X . $$
Converge [puntualmente]{.idx} a $f$ quando $f_n(x) \to f(x)$ in $Y$ per ogni $x \in X$.
:::

::: lean def:nsp-uniform-convergence
:::

Come in N1, $N$ dipende da $\varepsilon$ e non da $x$, e la convergenza uniforme dà la convergenza puntuale allo stesso limite. Per applicazioni in uno spazio normato $Y$ la condizione si scrive $\sup_{x \in X} \lVert f_n(x) - f(x) \rVert \to 0$. Per funzioni reali limitate significa che $f_n \to f$ nello spazio $B(X)$ del Capitolo 1, e quindi nello spazio normato $B(X)$ dell'@ex:nsp-normed-spaces.

Quindi in uno spazio di funzioni limitate con la norma del sup la convergenza uniforme è convergenza di punti, e la palla $B(f, \varepsilon)$ si può disegnare. È l'insieme delle funzioni il cui grafico sta in una banda di semilarghezza $\varepsilon$ attorno al grafico di $f$, nel senso che $\sup |g - f| < \varepsilon$. La @fig:nsp-function-ball mostra la palla in $C[0, 1]$.

::: figure fig:nsp-function-ball {fig=n3-nsp-function-ball width=0.6}
La palla di raggio $\varepsilon = 0.15$ attorno a $f$ in $C[0, 1]$ è un tubo attorno al grafico di $f$. La funzione $g$ appartiene alla palla. La funzione tratteggiata $h$ esce dal tubo vicino a $x = 0.7$, quindi $\lVert h - f \rVert_\infty > \varepsilon$, benché $h$ sia vicina a $f$ nella maggior parte dei punti.
:::

Nei due esempi seguenti la convergenza uniforme non vale, per due motivi diversi. Nel primo il limite fa un salto. Nel secondo il limite è continuo, e le funzioni se ne allontanano.

::: example ex:nsp-two-failures (Puntuale e non uniforme)
1. Su $[0, 1]$ sia $f_n(x) = x^n$. Il limite è $0$ per $x < 1$ e $1$ per $x = 1$, come nella @fig:nsp-power-functions. Per ogni $n$ i punti $x$ vicini a $1$ soddisfano $x^n > \tfrac12$, quindi $\sup_{x < 1} |f_n(x) - 0| = 1$. La convergenza non è uniforme su $[0, 1]$, né su $[0, 1)$. Su $[0, a]$ con $a < 1$ l'estremo superiore è $a^n \to 0$ e lì la convergenza è uniforme.
2. Sia $b$ la funzione a tenda di altezza $1$ su $[0, 1]$, con $b(x) = 1 - |2x - 1|$ su $[0, 1]$ e $b = 0$ altrove, e sia $f_n(x) = b(x - n)$ su $\mathbb{R}$. Per un $x$ fissato, $f_n(x) = 0$ per ogni $n > x$, quindi $f_n \to 0$ puntualmente. Ma $f_n(n + \tfrac12) = 1$, quindi $\lVert f_n - 0 \rVert_\infty = 1$ per ogni $n$. La gobba si sposta a destra e non si appiattisce mai, come nella @fig:nsp-moving-bump.
:::

::: figure fig:nsp-power-functions {fig=n3-nsp-power-functions width=0.55}
Le potenze $x$, $x^2$, $x^4$, $x^8$ e $x^{32}$ su $[0, 1]$. Il loro limite puntuale è $0$ su $[0, 1)$ e $1$ in $1$, disegnato come il segmento spesso e il punto pieno. Ogni potenza supera $\tfrac12$ prima che $x$ raggiunga $1$.
:::

::: figure fig:nsp-moving-bump {fig=n3-nsp-moving-bump width=0.8}
La gobba mobile $f_n(x) = b(x - n)$ per $n = 0, 1, 2, 3$. Nel punto tratteggiato $x = 2.3$ i valori sono $0$ per $n \ge 3$. Ogni $f_n$ ha altezza $1$, quindi la distanza uniforme da $f_n$ a $0$ è $1$.
:::

Il primo esempio non può convergere uniformemente, perché un limite uniforme di applicazioni continue è continuo. La dimostrazione di N1 vale parola per parola.

::: theorem thm:nsp-uniform-limit (Limiti uniformi di applicazioni continue)
Siano $X$ e $Y$ spazi metrici e sia $f_n \colon X \to Y$ una successione che converge uniformemente a $f$. Se ogni $f_n$ è continua in $a \in X$, allora $f$ è continua in $a$. In particolare, un limite uniforme di applicazioni continue è un'applicazione continua.
:::

::: proof
Sia $\varepsilon > 0$. Scegliamo $n$ tale che $d(f_n(x), f(x)) < \varepsilon/3$ per ogni $x \in X$. Poiché $f_n$ è continua in $a$, esiste un $\delta > 0$ tale che $d(f_n(x), f_n(a)) < \varepsilon/3$ per $d(x, a) < \delta$. Per questi $x$ la disuguaglianza triangolare dà
$$ d\big( f(x), f(a) \big) \le d\big( f(x), f_n(x) \big) + d\big( f_n(x), f_n(a) \big) + d\big( f_n(a), f(a) \big) < \varepsilon . $$
:::

::: lean thm:nsp-uniform-limit
:::

La continuità in $a$ richiede solo i valori vicini ad $a$. Quindi il teorema vale anche quando ogni punto di $X$ è il centro di una palla su cui $f_n \to f$ uniformemente. La serie geometrica $\sum x^k$ converge uniformemente su $[-r, r]$ per ogni $r < 1$, poiché la coda dopo il termine $x^n$ è al più $r^{n+1}/(1 - r)$. Non converge uniformemente su $(-1, 1)$, perché lì la sua somma $1/(1 - x)$ non è limitata. Ogni punto di $(-1, 1)$ è interno a qualche $[-r, r]$, quindi la somma è continua su $(-1, 1)$.

Per mostrare che una successione converge uniformemente senza conoscerne il limite, serve una condizione di Cauchy.

::: definition def:nsp-uniformly-cauchy (Successione uniformemente di Cauchy)
Sia $X$ un insieme e $(Y, d)$ uno spazio metrico. Una successione di applicazioni $f_n \colon X \to Y$ è una **successione uniformemente di Cauchy** quando per ogni $\varepsilon > 0$ esiste un $N$ tale che
$$ d\big( f_n(x), f_m(x) \big) < \varepsilon \quad \text{per ogni } m, n \ge N \text{ e ogni } x \in X . $$
:::

::: lean def:nsp-uniformly-cauchy
:::

::: proposition prop:nsp-uniformly-cauchy (Le successioni uniformemente di Cauchy convergono)
Sia $X$ un insieme e $Y$ uno spazio metrico completo. Una successione di applicazioni $f_n \colon X \to Y$ converge uniformemente a un'applicazione esattamente quando è uniformemente di Cauchy.
:::

::: proof
Se $f_n \to f$ uniformemente, prendiamo $N$ tale che $d(f_n(x), f(x)) < \varepsilon/2$ per $n \ge N$ e usiamo la disuguaglianza triangolare. Viceversa, sia $(f_n)$ uniformemente di Cauchy. Per ogni $x$, la successione $(f_n(x))$ è una successione di Cauchy in $Y$, quindi ha un limite $f(x)$ poiché $Y$ è completo. Sia $\varepsilon > 0$ e prendiamo $N$ come nella definizione. Fissiamo $n \ge N$ e $x \in X$. Per ogni $m \ge N$,
$$ d\big( f_n(x), f(x) \big) \le d\big( f_n(x), f_m(x) \big) + d\big( f_m(x), f(x) \big) < \varepsilon + d\big( f_m(x), f(x) \big) . $$
L'ultimo termine tende a $0$ per $m \to \infty$, quindi $d(f_n(x), f(x)) \le \varepsilon$. Ciò vale per ogni $n \ge N$ e per ogni $x$, quindi $f_n \to f$ uniformemente.
:::

::: lean prop:nsp-uniformly-cauchy
:::

La dimostrazione è quella del @thm:cmpl-bounded-functions con $\mathbb{R}$ sostituito da $Y$. Non serve che le applicazioni siano limitate, e la completezza di $Y$ sostituisce quella di $\mathbb{R}$. La curva di Hilbert dell'@exr:mcont-hilbert-curve è un limite uniforme di questo tipo, di applicazioni da $[0, 1]$ nello spazio completo $\mathbb{R}^2$.

::: check chk:nsp-uniform
1. Sia $f_n(x) = x/(1 + n x^2)$ su $\mathbb{R}$. Trova $\lVert f_n \rVert_\infty$ e stabilisci se $f_n \to 0$ uniformemente.
2. Sia $\gamma_n(t) = \big( t, \tfrac1n \sin(n t) \big)$ per $t \in [0, 1]$, un'applicazione in $\mathbb{R}^2$ con $d_2$. La successione $\gamma_n$ converge uniformemente? A che cosa?
3. La gobba mobile dell'@ex:nsp-two-failures è uniformemente di Cauchy?
:::
