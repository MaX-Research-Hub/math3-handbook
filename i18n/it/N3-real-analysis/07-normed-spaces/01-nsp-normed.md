---
title: Spazi normati
source: content/N3-real-analysis/07-normed-spaces/01-nsp-normed.md
source_hash: "1b19a6db"
translator: agent
reviewed_by: ""
---

La maggior parte delle metriche del Capitolo 1 ha una forma comune. Su $\mathbb{R}^n$, su $\ell^1$, $\ell^2$ e $\ell^\infty$ e su $B(X)$, la distanza da $x$ a $y$ è la lunghezza della differenza $x - y$. Per parlare di differenza servono un'addizione e una sottrazione di punti, e per parlare di lunghezza serve una regola che la assegni.

Uno [spazio vettoriale]{.idx} reale è un insieme $V$ con un'addizione $x + y$ e una moltiplicazione $cx$ per numeri reali $c$, che soddisfano le regole dei vettori di $\mathbb{R}^n$. L'addizione è associativa e commutativa, esiste un vettore nullo $0$ tale che $x + 0 = x$, e ogni $x$ ha un opposto $-x$ con $x + (-x) = 0$. La moltiplicazione soddisfa $c(x + y) = cx + cy$, $(c + c')x = cx + c'x$, $c(c'x) = (cc')x$ e $1x = x$. Le funzioni reali su un insieme $X$ formano uno spazio vettoriale, con la somma $(f + g)(x) = f(x) + g(x)$ e il multiplo $(cf)(x) = c f(x)$. Lo stesso vale per le successioni reali, che sono le funzioni su $\{ 1, 2, 3, \dots \}$. Un sottoinsieme di uno spazio vettoriale che contiene $0$ ed è chiuso rispetto a somme e multipli è uno spazio vettoriale con le stesse operazioni, un [sottospazio]{.idx}.

::: definition def:nsp-normed-space (Spazio normato)
Una [norma]{.idx} su uno spazio vettoriale reale $V$ è una funzione $x \mapsto \lVert x \rVert$ da $V$ a $\mathbb{R}$ con queste tre proprietà, per ogni $x, y \in V$ e $c \in \mathbb{R}$:

1. $\lVert x \rVert \ge 0$, e $\lVert x \rVert = 0$ solo per $x = 0$;
2. $\lVert c x \rVert = |c| \, \lVert x \rVert$;
3. $\lVert x + y \rVert \le \lVert x \rVert + \lVert y \rVert$.

Uno spazio vettoriale con una norma è uno **spazio normato**.
:::

::: lean def:nsp-normed-space
:::

La terza proprietà è la disuguaglianza triangolare. La seconda dà $\lVert 0 \rVert = 0$ e $\lVert -x \rVert = \lVert x \rVert$.

::: proposition prop:nsp-norm-metric (La metrica di una norma)
Sia $V$ uno spazio normato. Allora $d(x, y) = \lVert x - y \rVert$ è una metrica su $V$. Per ogni $x, y, z \in V$ e $c \in \mathbb{R}$,
$$ d(x + z, y + z) = d(x, y) , \qquad d(cx, cy) = |c| \, d(x, y) , \qquad \big| \lVert x \rVert - \lVert y \rVert \big| \le \lVert x - y \rVert . $$
:::

::: proof
La prima proprietà della norma dà $d(x, y) \ge 0$, con uguaglianza solo per $x = y$. Poiché $y - x = (-1)(x - y)$, la seconda proprietà dà la simmetria. Poiché $x - z = (x - y) + (y - z)$, la terza dà la disuguaglianza triangolare. Le due regole per $d$ seguono da $(x + z) - (y + z) = x - y$ e $cx - cy = c(x - y)$. Infine $\lVert x \rVert \le \lVert x - y \rVert + \lVert y \rVert$, e lo stesso con $x$ e $y$ scambiati.
:::

::: lean prop:nsp-norm-metric
:::

Quindi ogni spazio normato è uno spazio metrico, e tutte le nozioni dei Capitoli dal 2 al 6 si applicano anche qui: insiemi aperti, limiti, successioni di Cauchy, insiemi compatti. Una successione $x_n$ converge a $x$ esattamente quando $\lVert x_n - x \rVert \to 0$. L'ultima disuguaglianza della proposizione dice che la norma è una funzione lipschitziana con costante $1$.

::: example ex:nsp-normed-spaces (Spazi normati di successioni e funzioni)
1. Lo spazio $\mathbb{R}^n$ con $\lVert x \rVert_1 = \sum |x_k|$, con $\lVert x \rVert_2 = (\sum x_k^2)^{1/2}$ oppure con $\lVert x \rVert_\infty = \max |x_k|$.
2. Gli spazi $\ell^1$, $\ell^2$ e $\ell^\infty$ con le norme della @def:ms-sequence-spaces, e $\ell^p$ per $1 \le p \le \infty$ con la norma dell'@exr:ms-lp-spaces. La disuguaglianza triangolare per la norma mostra che una somma di due successioni di $\ell^p$ appartiene a $\ell^p$, quindi $\ell^p$ è un sottospazio dello spazio di tutte le successioni.
3. Lo spazio $B(X)$ delle funzioni limitate su un insieme $X$, con $\lVert f \rVert_\infty = \sup_X |f|$ (@thm:ms-uniform-distance).
4. Sia $K$ uno spazio metrico compatto. Ogni funzione continua $f \colon K \to \mathbb{R}$ è limitata, per il @thm:mcont-extreme-value, e somme e multipli di funzioni continue sono continui. Quindi le funzioni continue formano un sottospazio $C(K)$ di $B(K)$, con la norma $\lVert f \rVert_\infty = \max_K |f|$. Per $K = [a, b]$ si ottiene lo spazio $C[a, b]$.
5. Lo spazio $C[a, b]$ con la norma $\lVert f \rVert_1 = \int_a^b |f|$, la cui metrica è la distanza $L^1$ della @prop:ms-l1-distance.
6. Le successioni che tendono a $0$ formano un sottospazio $c_0$ di $\ell^\infty$. Le successioni con solo un numero finito di termini diversi da $0$ formano un sottospazio più piccolo $c_{00}$. Su entrambi si usa la norma $\lVert \cdot \rVert_\infty$.
7. Le funzioni su $[a, b]$ con derivata continua formano uno spazio vettoriale $C^1[a, b]$. Su questo spazio si può mettere la norma del sup, e anche la norma $\lVert f \rVert_{C^1} = \lVert f \rVert_\infty + \lVert f' \rVert_\infty$.
:::

Non ogni metrica su uno spazio vettoriale deriva da una norma. La metrica di una norma si moltiplica per $|c|$ quando si applica $x \mapsto cx$, per la @prop:nsp-norm-metric. La metrica discreta su $\mathbb{R}$ ha $d(2, 0) = 1 = d(1, 0)$, quindi non deriva da nessuna norma. Nemmeno la metrica limitata $|x - y|/(1 + |x - y|)$ dell'@exr:ms-truncated-metric, i cui valori restano minori di $1$, deriva da una norma.

Le operazioni di uno spazio normato sono applicazioni continue. Questo ci permette di passare al limite in somme e multipli.

::: proposition prop:nsp-operations (Le operazioni sono continue)
Sia $V$ uno spazio normato. Se $x_n \to x$ e $y_n \to y$ in $V$, e $c_n \to c$ in $\mathbb{R}$, allora $x_n + y_n \to x + y$ e $c_n x_n \to c x$. La chiusura di un sottospazio di $V$ è un sottospazio.
:::

::: proof
La disuguaglianza triangolare dà $\lVert (x_n + y_n) - (x + y) \rVert \le \lVert x_n - x \rVert + \lVert y_n - y \rVert \to 0$. Per i multipli,
$$ \lVert c_n x_n - c x \rVert \le |c_n| \, \lVert x_n - x \rVert + |c_n - c| \, \lVert x \rVert . $$
I numeri $|c_n|$ sono limitati, quindi il secondo membro tende a $0$. Sia $W$ un sottospazio e siano $x, y$ nella sua chiusura. Per il @thm:mtop-closure-limits esistono $x_n \to x$ e $y_n \to y$ con $x_n, y_n \in W$. Allora $x_n + y_n \in W$ e $c x_n \in W$ tendono a $x + y$ e $c x$, che quindi appartengono alla chiusura.
:::

::: lean prop:nsp-operations
:::

## Palle e norme equivalenti

In uno spazio normato ogni palla è una copia della palla unitaria. L'applicazione $y \mapsto x + r y$ manda $B(0, 1)$ su $B(x, r)$, per le due regole della @prop:nsp-norm-metric. La palla unitaria contiene anche il segmento tra due suoi punti qualsiasi: se $\lVert x \rVert, \lVert y \rVert < 1$ e $0 \le t \le 1$, allora
$$ \lVert t x + (1 - t) y \rVert \le t \lVert x \rVert + (1 - t) \lVert y \rVert < 1 . $$
Quindi la forma della palla unitaria contiene tutta l'informazione sulla norma. La @fig:nsp-unit-balls-sequences mostra i punti delle palle unitarie chiuse di $\ell^1$, $\ell^2$ e $\ell^\infty$ con solo due termini diversi da $0$.

::: figure fig:nsp-unit-balls-sequences {fig=n3-nsp-unit-balls-sequences width=0.45}
Le successioni $(x_1, x_2, 0, 0, \dots)$ nelle palle unitarie chiuse di $\ell^1$ (il rombo), $\ell^2$ (il disco) e $\ell^\infty$ (il quadrato). Le palle stanno una dentro l'altra, poiché $\lVert x \rVert_\infty \le \lVert x \rVert_2 \le \lVert x \rVert_1$.
:::

Due norme su uno stesso spazio possono dare le stesse successioni convergenti anche quando le loro palle sono diverse, come avviene per le tre norme di $\mathbb{R}^n$.

::: definition def:nsp-equivalent-norms (Norme equivalenti)
Due norme $\lVert \cdot \rVert$ e $\lVert \cdot \rVert'$ su uno spazio vettoriale $V$ sono [norme equivalenti]{.idx} quando esistono costanti $a, b > 0$ tali che
$$ a \lVert x \rVert \le \lVert x \rVert' \le b \lVert x \rVert \quad \text{per ogni } x \in V . $$
:::

::: lean def:nsp-equivalent-norms
:::

Per norme equivalenti, l'applicazione identità di $V$ è un'applicazione lipschitziana in entrambe le direzioni. Quindi le due norme danno gli stessi insiemi aperti, per la @prop:mtop-equivalent-same-open, e le stesse successioni convergenti e di Cauchy. In particolare $V$ è completo rispetto a una norma esattamente quando lo è rispetto all'altra. Su $\mathbb{R}^n$ le disuguaglianze $\lVert x \rVert_\infty \le \lVert x \rVert_2 \le \lVert x \rVert_1 \le n \lVert x \rVert_\infty$ mostrano che le tre norme sono equivalenti, e la @sec:nsp-finite-dim dimostra che tutte le norme su $\mathbb{R}^n$ sono equivalenti.

Negli spazi di funzioni questo non vale. Su $C[0, 1]$ si ha $\lVert f \rVert_1 \le \lVert f \rVert_\infty$, ma per $f_n(x) = x^n$,
$$ \lVert f_n \rVert_1 = \frac{1}{n + 1} \to 0 , \qquad \lVert f_n \rVert_\infty = 1 . $$
Quindi nessuna costante $b$ soddisfa $\lVert f \rVert_\infty \le b \lVert f \rVert_1$, e le due norme non sono equivalenti. La successione $f_n$ tende a $0$ per una norma e non per l'altra. Il Capitolo 3 ha trovato la stessa differenza in termini di completezza: $C[0, 1]$ è completo con $\lVert \cdot \rVert_\infty$ (@cor:cmpl-continuous-functions) e non con $\lVert \cdot \rVert_1$ (@prop:cmpl-l1-incomplete).

::: check chk:nsp-normed
1. Calcola $\lVert f \rVert_\infty$ e $\lVert f \rVert_1$ per $f(x) = x - x^2$ su $[0, 1]$.
2. La funzione $\lVert x \rVert = |x_1|$ è una norma su $\mathbb{R}^2$? E la funzione $\lVert x \rVert = |x_1| + 2|x_2|$?
3. Dimostra che $c_{00}$ non è un insieme chiuso di $\ell^\infty$. Usa le successioni $(1, \tfrac12, \dots, \tfrac1n, 0, 0, \dots)$.
:::
