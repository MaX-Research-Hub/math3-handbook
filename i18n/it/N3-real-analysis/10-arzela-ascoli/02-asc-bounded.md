---
title: Limitatezza puntuale e uniforme
source: content/N3-real-analysis/10-arzela-ascoli/02-asc-bounded.md
source_hash: "07e353fa"
translator: agent
reviewed_by: ""
---

D'ora in poi $K$ è uno spazio metrico compatto e $C(K)$ è lo spazio di Banach delle funzioni reali continue su $K$, con la norma del sup $\lVert f \rVert_\infty = \max_{x \in K} |f(x)|$ (@thm:nsp-ck-banach). Un insieme limitato di $C(K)$ è una famiglia con una sola limitazione, valida per tutti i valori di tutte le sue funzioni. Una condizione più debole chiede una limitazione in ogni punto.

::: definition def:asc-pointwise-bounded (Famiglia puntualmente limitata)
Una famiglia $\mathcal{F}$ di funzioni reali su un insieme $X$ è **puntualmente limitata** se $\sup_{f \in \mathcal{F}} |f(x)| < \infty$ per ogni $x \in X$. È **uniformemente limitata** se $\sup_{f \in \mathcal{F}} \sup_{x \in X} |f(x)| < \infty$.
:::

::: lean def:asc-pointwise-bounded
:::

Un sottoinsieme di $C(K)$ è uniformemente limitato esattamente quando è un insieme limitato dello spazio normato $C(K)$. Una famiglia uniformemente limitata è puntualmente limitata. Il viceversa non vale, nemmeno su $[0, 1]$.

::: example ex:asc-pointwise-not-uniform (Limitata in ogni punto, ma non uniformemente)
Per $n \ge 1$ sia $f_n$ la funzione a tenda su $[0, 1]$ che vale $0$ fuori da $(\tfrac1{2n}, \tfrac1n)$ e assume il valore $n$ nel punto medio $\tfrac{3}{4n}$. In $x = 0$ tutti i valori sono $0$. Per $x > 0$, solo gli $n$ tali che $\tfrac{1}{2n} < x$ e $x < \tfrac1n$ danno un valore diverso da $0$, e questi $n$ sono in numero finito. Quindi la famiglia è puntualmente limitata. Ma $\lVert f_n \rVert_\infty = n$, dunque non è uniformemente limitata. Non è equicontinua in $0$: per ogni $\delta > 0$ e ogni $n > 1/\delta$, il punto $\tfrac{3}{4n}$ dista da $0$ meno di $\delta$, e $f_n$ varia di $n \ge 1$ tra i due punti.
:::

Le tende diventano più ripide man mano che si innalzano. L'equicontinuità lo esclude, e su uno spazio compatto le limitazioni nei singoli punti diventano una sola limitazione.

::: proposition prop:asc-uniform-bound (Le famiglie equicontinue sono limitate)
Sia $\mathcal{F} \subseteq C(K)$ equicontinua e puntualmente limitata. Allora $\mathcal{F}$ è uniformemente limitata.
:::

::: proof
Per il @thm:asc-uniform-equicontinuity la famiglia è uniformemente equicontinua. Prendiamo $\delta$ per $\varepsilon = 1$ nell'@eq:asc-uniformly-equicontinuous. Lo spazio compatto $K$ è totalmente limitato, quindi ammette una $\delta$-rete finita $x_1, \dots, x_m$ (@def:cpt-epsilon-net). Sia $M_i = \sup_{f \in \mathcal{F}} |f(x_i)|$, che è finito poiché la famiglia è puntualmente limitata. Per $x \in K$ scegliamo $i$ tale che $d(x, x_i) < \delta$. Allora per ogni $f \in \mathcal{F}$,
$$ |f(x)| \le |f(x_i)| + |f(x) - f(x_i)| < \max(M_1, \dots, M_m) + 1 . $$
:::

::: lean prop:asc-uniform-bound
:::

L'equicontinuità estende la limitazione da un numero finito di punti a tutto $K$, e la @sec:asc-theorem usa la stessa idea per la convergenza.

Le ipotesi su $K$ e su $\mathcal{F}$ servono entrambe. Le funzioni $f_n(x) = \min(x, n)$ su $[0, \infty)$ hanno pendenze al più $1$, quindi formano una famiglia uniformemente equicontinua. In ogni $x$ sono limitate da $x$. Ma $\sup_x f_n(x) = n$, quindi nessun numero le limita tutte. Qui lo spazio $[0, \infty)$ non è compatto.

## Di nuovo il teorema di Osgood

La @prop:baire-osgood dava una limitazione su una palla per qualsiasi famiglia di funzioni continue su uno spazio completo che è limitata in ogni punto. Deriva dal teorema di Baire e non dice nulla al di fuori di quella palla. La @prop:asc-uniform-bound dà la limitazione su tutto $K$, ma richiede l'equicontinuità, un'ipotesi forte che vale per famiglie speciali, come le soluzioni di un'equazione differenziale.

## Chiusure di famiglie equicontinue

Il teorema della sezione successiva riguarda gli insiemi chiusi di $C(K)$.

::: lemma lem:asc-closure (La chiusura conserva l'equicontinuità)
Sia $\mathcal{F}$ una famiglia di funzioni reali su uno spazio metrico $X$, e sia $\overline{\mathcal{F}}$ l'insieme delle funzioni $g \colon X \to \mathbb{R}$ che sono limiti puntuali di successioni in $\mathcal{F}$. Se $\mathcal{F}$ è equicontinua in $x_0$, o uniformemente equicontinua, allora lo è anche $\overline{\mathcal{F}}$, con lo stesso $\delta$ per ogni $\varepsilon$. Se $\mathcal{F}$ è puntualmente limitata, allora lo è anche $\overline{\mathcal{F}}$. In particolare, la chiusura in $C(K)$ di un insieme equicontinuo e puntualmente limitato è equicontinua e puntualmente limitata.
:::

::: proof
Sia $g = \lim f_n$ puntualmente con $f_n \in \mathcal{F}$. Sia $\varepsilon > 0$ e sia $\delta$ valido per $\varepsilon/2$ in $x_0$ per la famiglia $\mathcal{F}$. Se $d(x, x_0) < \delta$, allora $|f_n(x) - f_n(x_0)| < \varepsilon/2$ per ogni $n$, e al limite $|g(x) - g(x_0)| \le \varepsilon/2 < \varepsilon$. Lo stesso ragionamento vale per la condizione uniforme. Anche la disuguaglianza $|f_n(x)| \le \sup_{f \in \mathcal{F}} |f(x)|$ si conserva al limite. La convergenza uniforme implica la convergenza puntuale, quindi la chiusura in $C(K)$ è contenuta in $\overline{\mathcal{F}}$.
:::

::: check chk:asc-bounded
1. La famiglia $\{ f_n(x) = \sin(nx) \}$ su $[0, \pi]$ è puntualmente limitata? È uniformemente limitata?
2. La famiglia $\{ f_n(x) = n x \}$ su $[0, 1]$ è puntualmente limitata? È equicontinua in $0$?
3. Nella dimostrazione della @prop:asc-uniform-bound, perché non si può usare direttamente la limitazione puntuale in ogni punto di $K$?
:::
