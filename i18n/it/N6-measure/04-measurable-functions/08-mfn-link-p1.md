---
title: "Collegamento: variabili casuali e loro leggi"
source: content/N6-measure/04-measurable-functions/08-mfn-link-p1.md
source_hash: "1bdd19c1"
translator: agent
reviewed_by: ""
---

P1 ha costruito la probabilità sulle variabili casuali, le loro leggi e le loro funzioni di ripartizione. Questa sezione legge quelle tre nozioni nel linguaggio di questo capitolo. I capitoli successivi non dipendono da essa.

## Variabili casuali nel linguaggio della misura {#sec:mfn-probability link=P1}

### Le variabili casuali sono funzioni misurabili

Una [[random-variable|variabile casuale]] (@def:random-variable) su uno spazio di probabilità $(\Omega, \mathcal{F}, \mathbb{P})$ è un'applicazione misurabile $X : \Omega \to \mathbb{R}$ nel senso della @def:mfn-measurable, con $\mathcal{F}$ su $\Omega$ e gli insiemi di Borel su $\mathbb{R}$. P1 ha dimostrato che bastano le semirette (@prop:rv-halflines). Questa è la @prop:mfn-test-sets con gli insiemi $\{X \le x\}$ al posto degli insiemi $\{f > t\}$.

I teoremi di questo capitolo danno allora a P1 le sue regole operative. Se $X$ e $Y$ sono variabili casuali, anche $X + Y$, $XY$, $\max(X, Y)$ e $g(X)$ sono variabili casuali per ogni funzione di Borel $g$, per il @thm:mfn-operations e la @prop:mfn-composition. Se $X_1, X_2, \dots$ sono variabili casuali, allora $\sup_n X_n$ e $\limsup_n X_n$ sono variabili casuali a valori in $\overline{\mathbb{R}}$ (@thm:mfn-limits). L'insieme in cui la successione converge è un evento (@exr:mfn-convergence-set), quindi la probabilità nella definizione di [[almost-sure-convergence|convergenza quasi certa]] (@def:almost-sure-convergence) ha un senso.

### La legge è la misura immagine

La [[distribution|legge]] di $X$ è $\mu_X(B) = \mathbb{P}(X \in B)$ (@def:distribution). Poiché $\{X \in B\} = X^{-1}(B)$,
$$ \mu_X = X_*\mathbb{P} , $$
cioè l'immagine di $\mathbb{P}$ tramite $X$. Per la @prop:mfn-image-measure è una probabilità sugli insiemi di Borel di $\mathbb{R}$. Per la stessa proposizione, la legge di $g(X)$ per una funzione di Borel $g$ è
$$ \mu_{g(X)} = (g \circ X)_*\mathbb{P} = g_*\mu_X . $$
Quindi la legge di $g(X)$ dipende solo da $g$ e dalla legge di $X$, non dallo spazio $\Omega$. Per esempio, sia $U$ uniforme su $[0, 1]$, così che $\mu_U = m$ su $[0, 1]$. La legge di $U^2$ è l'immagine di $m$ tramite $x \mapsto x^2$. Questa è la misura $\nu$ della @fig:mfn-image, con la [[density|densità]] $\frac{1}{2\sqrt{y}}$ su $(0, 1]$ (@def:density).

La [[distribution-function|funzione di ripartizione]] di $X$ è $F_X(x) = \mu_X((-\infty, x])$ (@def:distribution-function). Quindi è la funzione di ripartizione della misura $\mu_X$, nel senso del Capitolo 3. La funzione di distribuzione $\lambda_X$ della @sec:mfn-image è la coda di $|X|$:
$$ \lambda_X(t) = \mathbb{P}(|X| > t) = 1 - F_{|X|}(t) . $$
Il metodo di inversione di P1 (@thm:inverse-transform) è l'enunciato $G_*m = \mu_F$ della @sec:mfn-image: la funzione quantile $G$ trasporta la legge uniforme su $(0, 1)$ nella legge con funzione di ripartizione $F$.

### La convergenza quasi certa è quasi uniforme

Uno spazio di probabilità ha misura finita, quindi il teorema di Egorov gli si applica. Se $X_n \to X$ quasi certamente, allora per ogni $\varepsilon > 0$ esiste un evento $A$ con $\mathbb{P}(A) > 1 - \varepsilon$ su cui $X_n \to X$ uniformemente. Quindi per ogni $\delta > 0$ esiste un $N$ tale che $|X_n - X| < \delta$ su $A$ per ogni $n \ge N$, e dunque $\mathbb{P}(|X_n - X| \ge \delta) \le \varepsilon$ per $n \ge N$. Questo dimostra di nuovo che la convergenza quasi certa implica la convergenza in probabilità (@prop:as-implies-probability). La successione «macchina da scrivere» dell'@ex:lln-typewriter non converge in alcun punto, quindi il teorema di Egorov non dice nulla su di essa.

::: check chk:mfn-link-p1
1. Sia $U$ uniforme su $[0, 1]$ e $X = 2U$. Scrivi la legge di $X$ come misura immagine e trova $\mu_X([0, 1])$.
2. Sia $X$ una variabile casuale che assume i valori $1$ e $-1$ con probabilità $\frac12$ ciascuno. Trova la legge di $X^2$.
:::
