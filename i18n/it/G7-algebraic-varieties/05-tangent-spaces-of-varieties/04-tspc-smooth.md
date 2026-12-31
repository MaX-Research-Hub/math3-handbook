---
title: Punti lisci
source: content/G7-algebraic-varieties/05-tangent-spaces-of-varieties/04-tspc-smooth.md
source_hash: "a38e8292"
translator: agent
reviewed_by: ""
---

## La definizione

Per l'@eq:tspc-dim-bound lo spazio tangente in $p$ ha almeno la dimensione di $X$ in $p$. I punti buoni sono quelli in cui vale l'uguaglianza.

::: definition def:tspc-smooth (Punto liscio)
Sia $X$ una varietà quasi-proiettiva. Un punto $p \in X$ è un **punto liscio della varietà** $X$ se $\dim T_pX = \dim_p X$. Altrimenti $p$ è *singolare*. L'insieme dei punti singolari è il **luogo singolare** $\operatorname{Sing} X$. Se è vuoto, $X$ è una **varietà liscia**.
:::

::: lean def:tspc-smooth
:::

Qui $\dim_p X$ è la massima dimensione di una componente per $p$. Per un piano insieme a una retta che non lo incontra, i punti della retta sono lisci, poiché lì $\dim_p X = 1$.

Per il @thm:tspc-cotangent, $p$ è liscio esattamente quando $\operatorname{edim} \mathcal{O}_{X,p} = \dim \mathcal{O}_{X,p}$. Questo significa che $\mathcal{O}_{X,p}$ è un [[regular-local-ring|anello locale regolare]] (A7, @def:rlr-regular-local). Per $X \subseteq \mathbb{A}^n$ e generatori $f_1, \dots, f_m$ di $I(X)$, l'@eq:tspc-kernel dà di nuovo il criterio jacobiano:
$$ p \text{ è liscio} \iff \operatorname{rank} J(p) = n - \dim_p X . $$ {#eq:tspc-smooth-rank}

Il rango non è mai maggiore di $n - \dim_p X$. Quindi per la liscezza basta trovare $n - \dim_p X$ polinomi in $I(X)$ con parti lineari indipendenti in $p$. Non serve che generino $I(X)$.

::: example ex:tspc-threefold (Un punto singolare)
Sia $X = V(f) \subseteq \mathbb{A}^4$ con $f = xy - z^2 - w^3$. Come polinomio in $x$, $f$ ha grado $1$ e i suoi coefficienti $y$ e $-z^2 - w^3$ non hanno fattore comune. Quindi $f$ è irriducibile, $I(X) = (f)$ e $\dim X = 3$. Le derivate parziali sono
$$ \frac{\partial f}{\partial x} = y , \quad \frac{\partial f}{\partial y} = x , \quad \frac{\partial f}{\partial z} = -2z , \quad \frac{\partial f}{\partial w} = -3w^2 . $$
Un punto singolare ha $x = y = 0$. Se $\operatorname{char} k \ne 2, 3$, si ottiene anche $z = w = 0$. In caratteristica $2$ la terza derivata è $0$. Si ottiene $w = 0$ e l'equazione $f = 0$ dà allora $z^2 = 0$. In caratteristica $3$ la quarta derivata è $0$. Si ottiene $z = 0$ e $f = 0$ dà $w^3 = 0$. Quindi in ogni caratteristica l'origine è l'unico punto singolare.
:::

Gli ultimi due casi mostrano una regola: un punto singolare deve soddisfare anche l'equazione, non solo le derivate.

Le superfici possono avere curve di punti singolari (@fig:tspc-singular).

::: figure fig:tspc-singular {fig=g7-tspc-singular width=0.95}
Tre superfici e i loro luoghi singolari: il vertice del cono $xz = y^2$, la retta comune dei piani $xy = 0$ e la retta $x = y = 0$ dell'ombrello $x^2 = y^2z$. In un disegno reale la parte $z < 0$ dell'ultima retta è un manico sottile fuori dalle falde.
:::

In un punto dove due componenti si incontrano ci sono troppe direzioni. Questo è un teorema (@fig:tspc-singular, al centro).

::: proposition prop:tspc-one-component (Una sola componente) {lean="none: Mathlib has no regular local rings of varieties at points and no components through a point, so this statement is not there"}
Un punto liscio di $X$ appartiene a una sola componente di $X$.
:::

::: proof
Se $p$ è liscio, $\mathcal{O}_{X,p}$ è un anello locale regolare, quindi è un dominio (A7, @thm:rlr-domain). Allora ha un solo ideale primo minimale, cioè $0$. Gli ideali primi minimali di $\mathcal{O}_{X,p}$ corrispondono alle componenti di $X$ per $p$.
:::

Il viceversa non vale. La cuspide $y^2 = x^3$ è irriducibile e la sua origine è singolare.

## La maggior parte dei punti è liscia

::: theorem thm:tspc-smooth-dense (I punti lisci sono densi) {lean="none: Mathlib has no Jacobian criterion over a variety, so the openness and density of the smooth points have no statement there"}
Sia $X$ una varietà quasi-proiettiva non vuota. L'insieme dei punti lisci di $X$ è aperto e denso in $X$. In particolare $\operatorname{Sing} X$ è un insieme chiuso.
:::

::: proof
*$X$ irriducibile: chiuso.* Sia $r = \dim X$. Allora $\dim_p X = r$ per ogni $p$. Ricopri $X$ con un numero finito di aperti affini. In ognuno di essi, come sottoinsieme chiuso di qualche $\mathbb{A}^n$, un punto è singolare esattamente quando $\operatorname{rank} J(p) \le n - r - 1$. Questo è espresso dai minori di $J$ di ordine $n - r$, quindi è una condizione chiusa.

*$X$ irriducibile: non tutti i punti.* Per il @thm:vdim-hypersurface-model $X$ è birazionale a un'ipersuperficie irriducibile $Y = V(G) \subseteq \mathbb{A}^{r + 1}$. Quindi ci sono aperti non vuoti $U \subseteq X$ e $U' \subseteq Y$ isomorfi (@cor:mrat-birational). La liscezza dipende solo dall'anello locale e gli aperti non vuoti di $Y$ si incontrano a due a due. Quindi basta trovare un punto liscio su $Y$, poiché i punti lisci di $Y$ formano un insieme aperto.

Supponi che tutti i punti di $Y$ siano singolari. Allora ogni $\partial G/\partial x_i$ si annulla su $Y$, quindi è un multiplo di $G$. Il suo grado è minore di quello di $G$, quindi $\partial G/\partial x_i = 0$ per ogni $i$. In caratteristica $0$ questo rende $G$ costante. In caratteristica $p$ significa che in $G$ compaiono solo potenze $p$-esime delle variabili. Anche i coefficienti sono potenze $p$-esime, poiché $k$ è algebricamente chiuso. Quindi $G$ è la potenza $p$-esima di un polinomio. Tutte e due le cose contraddicono l'irriducibilità di $G$.

*$X$ generale.* Siano $X_1, \dots, X_l$ le componenti. Se $p$ appartiene a una sola di esse, diciamo $X_i$, allora $X$ e $X_i$ coincidono intorno a $p$, quindi $p$ è liscio su $X$ esattamente quando è liscio su $X_i$. Se $p$ appartiene a due componenti, è singolare per la @prop:tspc-one-component. Perciò
$$ \operatorname{Sing} X = \bigcup_i \operatorname{Sing} X_i \ \cup \ \bigcup_{i < j} (X_i \cap X_j) . $$ {#eq:tspc-sing-union}
Questa è un'unione finita di insiemi chiusi e non contiene nessuna $X_i$: gli insiemi chiusi $\operatorname{Sing} X_i$ e $X_i \cap X_j$ con $j \ne i$ sono sottoinsiemi propri dell'insieme irriducibile $X_i$. Quindi i punti lisci di $X$ incontrano ogni $X_i$ in un aperto non vuoto di $X_i$, che è denso in $X_i$.
:::

A volte un punto liscio basta per tutti i punti. In un gruppo dato da polinomi, la moltiplicazione porta ogni punto in ogni altro punto, quindi tutti i punti sono lisci (@exr:tspc-group). Perciò $\mathrm{SL}_n(k)$ è una varietà liscia di dimensione $n^2 - 1$.

::: pitfall pit:tspc-real-picture (Un disegno liscio non è una dimostrazione)
Su $\mathbb{R}$ la curva $y^3 = x^4$ è il grafico di $y = x^{4/3}$, una funzione con derivata continua. Il disegno non mostra nessuna punta nell'origine. Ma lì le derivate parziali di $y^3 - x^4$ si annullano, quindi l'origine è singolare. Su $\mathbb{C}$ tre valori piccoli di $y$ corrispondono a ogni $x \ne 0$ piccolo. Il disegno reale ne mostra uno.
:::

::: check chk:tspc-smooth
1. Trova i punti singolari di $y^2 = x^3 + x$ in $\mathbb{A}^2$ in ogni caratteristica.
2. Sia $X \subseteq \mathbb{A}^4$ l'unione dei piani $x = y = 0$ e $z = w = 0$. Trova $\operatorname{Sing} X$ e la dimensione dello spazio tangente in quei punti.
3. Siano $X$ e $Y$ varietà non vuote. Dimostra che $(p, q)$ è un punto liscio di $X \times Y$ esattamente quando $p$ e $q$ sono punti lisci.
:::
