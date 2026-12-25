---
title: Convergenza uniforme
source: content/N1-calculus/14-function-series/02-fs-uniform.md
source_hash: "94c19e15"
translator: agent
reviewed_by: ""
---

Per $f_n(x) = x/n$ su $[0, 1]$ un'unica stima vale in tutti i punti: $|f_n(x) - 0| \le 1/n$ per ogni $x \in [0, 1]$. Quindi per $\varepsilon > 0$ ogni $N > 1/\varepsilon$ va bene in tutti i punti insieme. Per $x^n$ su $[0, 1)$, il @pit:fs-n-depends-on-x ha mostrato che nessun $N$ va bene da solo. La differenza è di nuovo l'ordine dei quantificatori, come per la continuità uniforme nel Capitolo 6.

::: definition def:uniform-convergence (Convergenza uniforme)
Siano $f_n, f : D \to \mathbb{R}$. La successione $(f_n)$ **converge uniformemente** a $f$ su $D$ quando per ogni $\varepsilon > 0$ esiste un $N$ tale che
$$ |f_n(x) - f(x)| < \varepsilon \quad\text{per ogni } n \ge N \text{ e ogni } x \in D . $$ {#eq:fs-uniform}
:::

Qui $N$ dipende solo da $\varepsilon$. La convergenza uniforme implica quella puntuale, con la stessa $f$: fissa $x$ nell'@eq:fs-uniform. In un grafico, il grafico di $f_n$ sta dentro la fascia di semiampiezza $\varepsilon$ attorno al grafico di $f$, su tutto $D$, per ogni $n \ge N$. La @fig:fs-uniform-band mostra una successione che entra in ogni fascia e una successione che esce dalla fascia per ogni $n$.

::: figure fig:fs-uniform-band {fig=n1-uniform-band width=1}
(a) La fascia di semiampiezza $\varepsilon = 0.25$ attorno a $|x|$ su $[-1, 1]$, con $f_n(x) = \sqrt{x^2 + 1/n^2}$ per $n = 2$ (tratteggiata) e $n = 5$. L'errore è al massimo $1/n$, quindi $f_5$ resta nella fascia; $f_2$ la lascia vicino a 0. (b) La fascia di semiampiezza $0.2$ attorno al limite 0 di $x^n$ su $[0, 1)$. Il grafico di $x^n$ esce dalla fascia in $x = 0.2^{1/n}$, cioè in $0.7248$ per $n = 5$ e in $0.9227$ per $n = 20$. Ogni $x^n$ la lascia, per quanto grande sia $n$.
:::

L'errore massimo su $D$ decide la questione, quindi gli diamo un nome.

::: definition def:uniform-norm (Norma uniforme)
Sia $g : D \to \mathbb{R}$ limitata. La **norma uniforme** di $g$ su $D$ è
$$ \lVert g \rVert_D = \sup_{x \in D} |g(x)| . $$
Quando $D$ è chiaro scriviamo $\lVert g \rVert$.
:::

L'estremo superiore esiste per l'assioma di completezza (@def:reals-supremum), poiché $\{|g(x)| : x \in D\}$ è limitato e non vuoto. Per $g$ continua su $[a, b]$ l'estremo superiore è un massimo per il @thm:extreme-value. La norma misura la distanza tra funzioni: $\lVert f - g \rVert_D$ è la massima distanza verticale tra i due grafici su $D$, oppure l'estremo superiore delle distanze quando nessuna è massima.

::: proposition prop:fs-norm-rules (Proprietà della norma uniforme)
Siano $g, h : D \to \mathbb{R}$ limitate e $c \in \mathbb{R}$. Allora $\lVert g \rVert_D \ge 0$, con uguaglianza solo per $g = 0$; $\lVert cg \rVert_D = |c|\,\lVert g \rVert_D$; e
$$ \lVert g + h \rVert_D \le \lVert g \rVert_D + \lVert h \rVert_D . $$
:::

::: proof
Le prime due proprietà seguono dalle stesse proprietà per $|g(x)|$ in ogni punto. Per la terza, $|g(x) + h(x)| \le |g(x)| + |h(x)| \le \lVert g \rVert_D + \lVert h \rVert_D$ per ogni $x \in D$ per il @thm:reals-triangle. Quindi il membro di destra è un maggiorante dell'insieme $\{|g(x) + h(x)| : x \in D\}$, e l'estremo superiore è al massimo questo maggiorante.
:::

::: lean prop:fs-norm-rules
:::

::: proposition prop:fs-uniform-norm (Convergenza uniforme tramite la norma)
Siano $f_n, f : D \to \mathbb{R}$. Allora $f_n \to f$ uniformemente su $D$ se e solo se $f_n - f$ è limitata per ogni $n$ abbastanza grande e $\lVert f_n - f \rVert_D \to 0$.
:::

::: proof
Supponiamo $f_n \to f$ uniformemente, e sia $\varepsilon > 0$. Prendiamo $N$ come nell'@eq:fs-uniform. Per $n \ge N$ il numero $\varepsilon$ è un maggiorante di $|f_n(x) - f(x)|$ su $D$, quindi $f_n - f$ è limitata e $\lVert f_n - f \rVert_D \le \varepsilon$. Quindi $\lVert f_n - f \rVert_D \to 0$. Viceversa, supponiamo $\lVert f_n - f \rVert_D < \varepsilon$ per $n \ge N$. Allora $|f_n(x) - f(x)| \le \lVert f_n - f \rVert_D < \varepsilon$ per ogni $x \in D$ e $n \ge N$.
:::

Questo dà il metodo per una data successione. Prima trova il limite puntuale $f$. Poi calcola o stima $M_n = \lVert f_n - f \rVert_D$. Se $M_n \to 0$, la convergenza è uniforme. Se $M_n \not\to 0$, non lo è; per mostrarlo basta trovare punti $x_n \in D$ e un $\varepsilon > 0$ con $|f_n(x_n) - f(x_n)| \ge \varepsilon$ per infiniti $n$.

::: example ex:fs-uniform (Decidere la convergenza uniforme)
1. $x^n$ su $[0, a]$ con $0 < a < 1$. Il limite è 0, e $\lVert x^n \rVert_{[0, a]} = a^n \to 0$, poiché $x^n$ è crescente. La convergenza è uniforme. Su $[0, 1)$ la norma è 1 per ogni $n$, quindi la convergenza lì non è uniforme.
2. $f_n(x) = \sqrt{x^2 + 1/n^2}$ su $[-1, 1]$, con limite $|x|$. Moltiplica e dividi per $\sqrt{x^2 + 1/n^2} + |x| \ge 1/n$:
$$ 0 \le f_n(x) - |x| = \frac{1/n^2}{\sqrt{x^2 + 1/n^2} + |x|} \le \frac{1/n^2}{1/n} = \frac1n , $$
con uguaglianza in $x = 0$. Quindi $\lVert f_n - |x| \rVert = 1/n \to 0$, e la convergenza è uniforme.
3. $h_n(x) = \dfrac{nx}{1 + n^2x^2}$ su $[0, 1]$. In $x = 0$ tutti i valori sono 0, e per $x > 0$ si ha $0 \le h_n(x) \le nx/(n^2x^2) = 1/(nx) \to 0$. Quindi $h_n \to 0$ puntualmente. Ma $h_n(1/n) = \tfrac12$ per ogni $n$, quindi i punti $x_n = 1/n$ e $\varepsilon = \tfrac12$ mostrano che la convergenza non è uniforme. Su $[a, 1]$ con $a > 0$ la stima $1/(nx) \le 1/(na)$ dà $\lVert h_n \rVert_{[a, 1]} \le 1/(na) \to 0$, quindi lì è uniforme.
:::

Nel terzo esempio il limite 0 è continuo, ma la convergenza non è comunque uniforme: una gobba di altezza fissa si avvicina al punto 0. Per dimostrare la convergenza uniforme senza conoscere il limite usiamo un criterio di Cauchy, come per le serie nel Capitolo 4.

::: proposition prop:uniform-cauchy (Criterio di Cauchy per la convergenza uniforme)
Una successione di funzioni $f_n : D \to \mathbb{R}$ converge uniformemente su $D$ a una qualche funzione se e solo se per ogni $\varepsilon > 0$ esiste un $N$ tale che
$$ |f_n(x) - f_m(x)| < \varepsilon \quad\text{per ogni } m, n \ge N \text{ e ogni } x \in D . $$ {#eq:fs-uniform-cauchy}
:::

::: proof
Supponiamo $f_n \to f$ uniformemente, e prendiamo $N$ con $|f_n(x) - f(x)| < \varepsilon/2$ per $n \ge N$ e ogni $x$. Per $m, n \ge N$ si ha $|f_n(x) - f_m(x)| \le |f_n(x) - f(x)| + |f(x) - f_m(x)| < \varepsilon$.

Viceversa, supponiamo l'@eq:fs-uniform-cauchy. Per ogni $x \in D$ fissato la successione $(f_n(x))$ è una successione di Cauchy di numeri, quindi ha un limite per il @thm:cauchy-criterion; chiamiamolo $f(x)$. Sia $\varepsilon > 0$, e prendiamo $N$ per $\varepsilon/2$ nell'@eq:fs-uniform-cauchy. Fissiamo $n \ge N$ e $x \in D$. Per ogni $m \ge N$ si ha $|f_n(x) - f_m(x)| < \varepsilon/2$. Facciamo tendere $m \to \infty$: per la @prop:limit-preserves-le si ha $|f_n(x) - f(x)| \le \varepsilon/2 < \varepsilon$. Questo vale per ogni $n \ge N$ e ogni $x \in D$, quindi $f_n \to f$ uniformemente.
:::

::: pitfall pit:fs-uniform-pieces
La convergenza uniforme su ogni insieme di una famiglia non dà la convergenza uniforme sulla loro unione. Le potenze $x^n$ convergono uniformemente su ogni $[0, a]$ con $a < 1$, ma non su $[0, 1)$, unione di questi intervalli: la stima $a^n$ peggiora quando $a$ si avvicina a 1. Per l'unione di due insiemi, o di un numero finito, l'enunciato è vero; basta prendere il più grande degli $N$.
:::

::: check chk:fs-uniform
1. Calcola $\lVert x - x^2 \rVert_{[0, 1]}$.
2. La funzione $f_n(x) = \dfrac{x}{1 + nx}$ tende uniformemente a 0 su $[0, \infty)$?
3. La funzione $f_n(x) = x/n$ tende uniformemente a 0 su $\mathbb{R}$? Su $[-5, 5]$?
:::
