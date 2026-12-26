---
title: Applicazioni con derivata continua
source: content/N3-real-analysis/11-banach-derivatives/05-bder-c1.md
source_hash: "5aa608bb"
translator: agent
reviewed_by: ""
---

Il teorema della funzione inversa richiede più di una derivata in un punto. Richiede che la derivata nelle vicinanze del punto resti vicina alla derivata nel punto. La condizione naturale è che la derivata dipenda in modo continuo dal punto.

## La classe $C^1$

Sia $U \subseteq X$ un insieme aperto e sia $f \colon U \to Y$ differenziabile. La derivata è allora un'applicazione $Df \colon U \to L(X, Y)$ a valori in uno spazio normato, e possiamo chiederci se sia continua.

::: definition def:bder-c1 (Applicazione $C^1$)
Un'applicazione $f \colon U \to Y$ è una **applicazione di classe $C^1$** quando è differenziabile su $U$ e l'applicazione $Df \colon U \to L(X, Y)$ è continua rispetto alla norma operatore. In questo caso scriviamo $f \in C^1(U, Y)$.
:::

::: lean def:bder-c1
:::

La continuità è rispetto alla norma operatore: $\lVert Df(x) - Df(a) \rVert \to 0$ per $x \to a$. Per $X = Y = \mathbb{R}$ la definizione dà le funzioni con derivata continua. Per $X = \mathbb{R}^n$ e $Y = \mathbb{R}^m$ la norma operatore è equivalente al massimo degli elementi della matrice jacobiana, quindi $f$ è di classe $C^1$ esattamente quando le sue derivate parziali sono continue. Le applicazioni delle sezioni precedenti sono di classe $C^1$.

1. Un'applicazione lineare limitata $A$ ha derivata costante $A$.
2. Un'applicazione bilineare limitata $b$ ha la derivata dell'@eq:bder-bilinear, e $\lVert Db(x, y) - Db(x', y') \rVert \le 2 C \lVert (x - x', y - y') \rVert$.
3. Per $g \in C^1(\mathbb{R})$ l'operatore di sovrapposizione della @prop:bder-superposition soddisfa $\lVert DN(f) - DN(f_1) \rVert \le \lVert g' \circ f - g' \circ f_1 \rVert_\infty$. Questa quantità tende a $0$ per $f_1 \to f$ per la continuità uniforme di $g'$ sugli intervalli limitati.
4. L'inversione $B \mapsto B^{-1}$ della @prop:bder-inverse-operators ha derivata $H \mapsto -B^{-1} H B^{-1}$ in $B$. Dipende in modo continuo da $B$, poiché $B \mapsto B^{-1}$ è continua.

Quando $Df$ è essa stessa differenziabile, la sua derivata $D^2 f(a)$ appartiene a $L(X, L(X, Y))$, e le classi $C^k$ si definiscono nello stesso modo. Questo capitolo richiede solo $C^1$.

## Derivate di Gâteaux che dipendono in modo continuo dal punto

La @sec:bder-gateaux ha mostrato che una derivata di Gâteaux in un punto non è sempre una derivata di Fréchet. Lo è però se esiste su un insieme aperto e vi è continua.

::: proposition prop:bder-gateaux-c1 (Derivate di Gâteaux continue)
Sia $f \colon U \to Y$ dotata di una derivata di Gâteaux $G(x) \in L(X, Y)$ in ogni $x \in U$, e sia $G \colon U \to L(X, Y)$ continua. Allora $f$ è un'applicazione di classe $C^1$ e $Df = G$.
:::

::: proof
Fissiamo $a \in U$ e $\varepsilon > 0$. Scegliamo $\delta > 0$ tale che $B(a, \delta) \subseteq U$ e $\lVert G(x) - G(a) \rVert \le \varepsilon$ per $x \in B(a, \delta)$. Sia $\lVert h \rVert < \delta$ e poniamo
$$ \varphi(t) = f(a + t h) - t \, G(a) h \qquad (0 \le t \le 1) . $$
Per ogni $t$, la definizione di derivata di Gâteaux in $a + t h$ nella direzione $h$ dà
$$ \varphi'(t) = \lim_{s \to 0} \frac{f(a + t h + s h) - f(a + t h)}{s} - G(a) h = \big( G(a + t h) - G(a) \big) h . $$
Quindi $\varphi$ è differenziabile su $[0, 1]$, dunque continua, e $\lVert \varphi'(t) \rVert \le \varepsilon \lVert h \rVert$. Per il @lem:bder-mean-value-curve,
$$ \lVert f(a + h) - f(a) - G(a) h \rVert = \lVert \varphi(1) - \varphi(0) \rVert \le \varepsilon \lVert h \rVert . $$
Questa è l'@eq:bder-frechet con $A = G(a)$. Dunque $Df(a) = G(a)$ e $Df = G$ è continua.
:::

Questo dà un criterio pratico. Per dimostrare che un'applicazione è di classe $C^1$, calcola le derivate direzionali, verifica che formano un'applicazione lineare limitata e verifica che questa applicazione dipenda in modo continuo dal punto. Non serve una stima del resto. Per applicazioni su $\mathbb{R}^n$ un criterio più debole è sufficiente: N2 mostra che derivate parziali continue danno un'applicazione di classe $C^1$.

## Derivate strette

Il teorema della funzione inversa usa una conseguenza della classe $C^1$: l'applicazione lineare $Df(a)$ approssima le differenze $f(x) - f(x')$ per tutte le coppie di punti vicini ad $a$, non solo per le coppie con $x' = a$.

::: definition def:bder-strict (Derivata stretta)
Un'applicazione $f \colon U \to Y$ ha la **derivata stretta** $A \in L(X, Y)$ in $a \in U$ quando
$$ \lim_{\substack{x, x' \to a \\ x \ne x'}} \frac{\lVert f(x) - f(x') - A (x - x') \rVert}{\lVert x - x' \rVert} = 0 . $$ {#eq:bder-strict}
Diciamo allora che $f$ è strettamente differenziabile in $a$.
:::

::: lean def:bder-strict
:::

Con $x' = a$, l'@eq:bder-strict è l'@eq:bder-frechet, quindi una derivata stretta è una derivata di Fréchet. Il viceversa non vale. La funzione $f(x) = x^2 \sin(1/x)$ con $f(0) = 0$ ha $f'(0) = 0$, poiché $|f(x)| \le x^2$. Prendiamo $x_n = 1/(2\pi n)$ e $x_n' = 1/(2\pi n + \pi/2)$. Allora $f(x_n) = 0$ e $f(x_n') = x_n'^2$, e
$$ \frac{f(x_n) - f(x_n')}{x_n - x_n'} = -\frac{x_n'^2}{x_n - x_n'} = -\frac{2\pi n}{(2\pi n + \pi/2)(\pi/2)} \to -\frac{2}{\pi} . $$
Le pendenze delle secanti vicino a $0$ non tendono a $f'(0) = 0$, quindi $f$ non è rigorosamente differenziabile in $0$. Una derivata stretta è importante per l'iniettività. La funzione $x + 2 x^2 \sin(1/x)$ ha derivata $1$ in $0$, ma non è iniettiva su alcun intorno di $0$ (@exr:bder-strict-needed).

::: proposition prop:bder-c1-strict (Le applicazioni di classe $C^1$ sono strettamente differenziabili)
Sia $f \colon U \to Y$ un'applicazione di classe $C^1$ e sia $a \in U$. Allora $f$ è strettamente differenziabile in $a$ con derivata stretta $Df(a)$. Inoltre, per ogni $\varepsilon > 0$ esiste $\delta > 0$ tale che
$$ \lVert f(x) - f(x') \rVert \le (\lVert Df(a) \rVert + \varepsilon) \lVert x - x' \rVert \qquad \text{per } x, x' \in B(a, \delta) . $$
:::

::: proof
Sia $\varepsilon > 0$. Per la continuità di $Df$ esiste $\delta > 0$ tale che $B(a, \delta) \subseteq U$ e $\lVert Df(z) - Df(a) \rVert \le \varepsilon$ per $z \in B(a, \delta)$. La palla è convessa, quindi per $x, x' \in B(a, \delta)$ il segmento $[x', x]$ vi appartiene. La disuguaglianza del valor medio nella forma dell'@eq:bder-mean-value con $T = Df(a)$ dà
$$ \lVert f(x) - f(x') - Df(a)(x - x') \rVert \le \varepsilon \lVert x - x' \rVert . $$
Questa è l'@eq:bder-strict. La disuguaglianza triangolare dà la stima di Lipschitz.
:::

::: lean prop:bder-c1-strict
:::

La stima nella dimostrazione è nella forma in cui il teorema della funzione inversa usa l'ipotesi. Mathlib enuncia il suo teorema della funzione inversa per applicazioni con derivata stretta, che è un'ipotesi più debole della classe $C^1$.

::: check chk:bder-c1
1. Dimostra che $f(x) = x |x|$ è di classe $C^1$ su $\mathbb{R}$ e trova la sua derivata stretta in $0$.
2. Sia $F(f) = \int_0^1 f^2$ su $C[0, 1]$. Dimostra che $\lVert DF(f) - DF(g) \rVert = 2 \lVert f - g \rVert_1$.
3. Sia $f$ strettamente differenziabile in $a$ con $Df(a) = 0$. Dimostra che per ogni $\varepsilon > 0$ l'applicazione $f$ è lipschitziana con costante $\varepsilon$ su un intorno di $a$.
:::
