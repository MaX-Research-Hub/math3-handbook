---
title: Spazi metrici
source: content/N3-real-analysis/01-metric-spaces/02-ms-metric-spaces.md
source_hash: "5d12ffbc"
translator: agent
reviewed_by: ""
---

La definizione prende le tre regole della @sec:ms-distances e non chiede altro. L'insieme può essere qualsiasi insieme, e i suoi punti possono essere numeri, punti di una sfera, successioni, funzioni o parole.

::: definition def:ms-metric-space (Spazio metrico)
Sia $X$ un insieme. Una **metrica** su $X$ è una funzione $d \colon X \times X \to \mathbb{R}$ con queste tre proprietà, per ogni $x$, $y$ e $z$ in $X$:

1. (positività) $d(x, y) \ge 0$, e $d(x, y) = 0$ esattamente quando $x = y$;
2. (simmetria) $d(x, y) = d(y, x)$;
3. (disuguaglianza triangolare) $d(x, z) \le d(x, y) + d(y, z)$.

Uno **spazio metrico** è una coppia $(X, d)$ formata da un insieme $X$ e una metrica $d$ su $X$. Il numero $d(x, y)$ è la distanza tra $x$ e $y$.
:::

::: lean def:ms-metric-space
:::

Una metrica è chiamata anche **funzione distanza**. Quando la metrica è chiara dal contesto, scriviamo $X$ per lo spazio metrico $(X, d)$. Un insieme può portare molte metriche, e allora bisogna nominare la metrica: il piano con $d_1$ e il piano con $d_2$ sono due spazi metrici diversi sullo stesso insieme.

La retta $\mathbb{R}$ con $d(x, y) = |x - y|$ è uno spazio metrico, e quando parliamo di $\mathbb{R}$ come spazio metrico intendiamo questa metrica. Lo spazio $\mathbb{R}^n$ con $d_1$, con $d_2$ o con $d_\infty$ è uno spazio metrico, per la @prop:ms-euclidean-triangle e il ragionamento che la precede. Quando parliamo di $\mathbb{R}^n$ come spazio metrico senza nominare una metrica, intendiamo $d_2$.

::: example ex:ms-metric-from-injection (Una metrica da una funzione iniettiva)
Sia $f \colon X \to \mathbb{R}$ una funzione iniettiva su un insieme $X$ (@def:injective), e poniamo $d_f(x, y) = |f(x) - f(y)|$. Questa è una metrica su $X$. La simmetria e la disuguaglianza triangolare derivano dalla retta. La positività richiede l'iniettività: $d_f(x, y) = 0$ significa $f(x) = f(y)$, e questo costringe $x = y$.

Ad esempio $d(x, y) = |\arctan x - \arctan y|$ è una metrica su $\mathbb{R}$. In questa metrica due numeri reali qualsiasi distano meno di $\pi$, e i numeri $n$ e $n + 1$ si avvicinano sempre di più al crescere di $n$. Quindi un insieme può avere due metriche con nozioni diverse di «lontano». Senza iniettività la prima regola non vale: $|x^2 - y^2|$ è 0 per $x = 1$ e $y = -1$.
:::

## La metrica discreta

Su ogni insieme esiste una metrica che ignora tutta la struttura.

::: example ex:ms-discrete-metric (La metrica discreta)
Sia $X$ un insieme qualsiasi, e poniamo $d(x, y) = 0$ per $x = y$ e $d(x, y) = 1$ per $x \ne y$. Questa è la **metrica discreta** su $X$. La positività e la simmetria valgono per definizione. Per la disuguaglianza triangolare, sia $x \ne z$, così il primo membro $d(x, z)$ è 1. Allora $y$ differisce da $x$ o da $z$, quindi almeno un termine a destra è 1.
:::

La metrica discreta è un utile banco di prova per gli enunciati su tutti gli spazi metrici. In essa due punti distinti qualsiasi sono a distanza 1, quindi nessuna successione di punti distinti può avvicinarsi a un punto.

## Sottospazi

::: definition def:ms-subspace-metric (Sottospazio)
Sia $(X, d)$ uno spazio metrico e $Y \subseteq X$. La restrizione di $d$ a $Y \times Y$ è una metrica su $Y$, la **metrica indotta**. L'insieme $Y$ con questa metrica è un **sottospazio metrico** di $X$, o semplicemente un **sottospazio**.
:::

::: lean def:ms-subspace-metric
:::

Le tre regole valgono per i punti di $Y$ poiché valgono per tutti i punti di $X$. Quindi i numeri razionali $\mathbb{Q}$, l'intervallo $[0, 1]$ e i numeri interi $\mathbb{Z}$ sono sottospazi di $\mathbb{R}$. La circonferenza unitaria $\{x \in \mathbb{R}^2 : x_1^2 + x_2^2 = 1\}$ è un sottospazio del piano. La sua metrica indotta misura la corda tra due punti della circonferenza, non l'arco. L'arco dà un'altra metrica, come mostra la sfera di seguito.

## La distanza geodetica

La sfera unitaria $S^2$ è l'insieme dei punti $u = (u_1, u_2, u_3)$ di $\mathbb{R}^3$ con $u_1^2 + u_2^2 + u_3^2 = 1$. Sulla superficie della Terra il percorso più breve tra due luoghi segue un cerchio massimo, cioè il cerchio ottenuto intersecando la sfera con un piano passante per il centro.

Per $u$ e $w$ in $S^2$, poniamo $u \cdot w = u_1 w_1 + u_2 w_2 + u_3 w_3$. Per il @lem:ms-cauchy-schwarz-sums, $|u \cdot w| \le 1$, quindi possiamo definire
$$ d(u, w) = \arccos (u \cdot w) \in [0, \pi] . $$ {#eq:ms-great-circle}
Questo numero è l'angolo tra i raggi verso $u$ e verso $w$. Sulla sfera unitaria un arco di cerchio massimo con angolo $\theta$ ha lunghezza $\theta$. Quindi $d(u, w)$ è la lunghezza dell'arco minore del cerchio massimo per $u$ e $w$ (@fig:ms-great-circle).

::: figure fig:ms-great-circle {fig=n3-ms-great-circle width=0.55}
Due punti $u$ e $w$ della sfera unitaria e il cerchio massimo che li contiene. L'arco spesso ha lunghezza $d(u, w)$, l'angolo tra i raggi $Ou$ e $Ow$. La corda tratteggiata ha lunghezza euclidea $\lVert u - w \rVert$, che è minore.
:::

::: proposition prop:ms-great-circle (La distanza geodetica)
La funzione $d$ dell'@eq:ms-great-circle è una metrica su $S^2$.
:::

::: proof
La simmetria vale poiché $u \cdot w = w \cdot u$. Per la positività, $d(u, w) \ge 0$, e $d(u, w) = 0$ significa $u \cdot w = 1$. Allora la somma dei quadrati delle coordinate di $u - w$ è $1 - 2\, u \cdot w + 1 = 0$, quindi $u = w$.

Per la disuguaglianza triangolare, prendiamo $u$, $v$ e $w$ in $S^2$, e poniamo $a = d(u, v)$ e $b = d(v, w)$. Dobbiamo mostrare $d(u, w) \le a + b$. Se $a + b \ge \pi$, la disuguaglianza vale poiché $d(u, w) \le \pi$. Se $a = 0$, allora $u = v$, e l'enunciato diventa $d(v, w) \le b$. Quindi sia $0 < a$ e $a + b < \pi$; allora $\sin a > 0$. Poniamo
$$ p = \frac{u - (\cos a)\, v}{\sin a} . $$
Poiché $u \cdot v = \cos a$ e $u \cdot u = v \cdot v = 1$, si ottiene $p \cdot v = 0$ e $p \cdot p = (1 - 2\cos^2 a + \cos^2 a)/\sin^2 a = 1$. Quindi $u = (\cos a)\, v + (\sin a)\, p$ con un versore $p$ ortogonale a $v$. Allo stesso modo $w = (\cos b)\, v + (\sin b)\, q$ con un versore $q$ ortogonale a $v$; per $b = 0$ prendiamo $q = p$. Moltiplicando,
$$ u \cdot w = \cos a \cos b + \sin a \sin b \, (p \cdot q) \ge \cos a \cos b - \sin a \sin b = \cos(a + b) , $$
poiché $p \cdot q \ge -1$ per il @lem:ms-cauchy-schwarz-sums e $\sin a \sin b \ge 0$. L'arcocoseno è decrescente su $[-1, 1]$, e $a + b$ appartiene a $[0, \pi]$. Quindi $d(u, w) = \arccos(u \cdot w) \le a + b$.
:::

La dimostrazione mostra quando vale l'uguaglianza: quando $p \cdot q = -1$, cioè quando $v$ sta sull'arco minore da $u$ a $w$. Questo è l'analogo della @fig:ms-triangle (b) sulla sfera. La distanza geodetica e la corda sono vicine tra loro, come mostra l'@exr:ms-chord-arc.

## Strade e reti

Una carta stradale dà una metrica di un altro tipo. Prendiamo un insieme finito $X$ di città, collegate da strade di lunghezza positiva in modo che ogni città sia raggiungibile da ogni altra. Sia $d(x, y)$ la lunghezza totale minima di un percorso da $x$ a $y$, con $d(x, x) = 0$. Un percorso fatto in senso inverso è il percorso di ritorno, quindi $d$ è simmetrica, e un percorso tra due città diverse ha lunghezza positiva. Un percorso minimo da $x$ a $y$ seguito da un percorso minimo da $y$ a $z$ è un percorso da $x$ a $z$, il che dà la disuguaglianza triangolare. Con tutte le strade di lunghezza 1, questa è la distanza in un grafo, che si studia in D1.

La disuguaglianza triangolare in uno spazio metrico dà anche una limitazione nel verso opposto.

::: proposition prop:ms-reverse-triangle (Disuguaglianza triangolare inversa)
In uno spazio metrico $(X, d)$, per ogni $x$, $y$ e $z$,
$$ |d(x, z) - d(y, z)| \le d(x, y) . $$
:::

::: proof
La disuguaglianza triangolare dà $d(x, z) \le d(x, y) + d(y, z)$, quindi $d(x, z) - d(y, z) \le d(x, y)$. Scambiando $x$ e $y$ e usando la simmetria si ottiene $d(y, z) - d(x, z) \le d(x, y)$. Le due disuguaglianze insieme danno l'enunciato.
:::

::: lean prop:ms-reverse-triangle
:::

La disuguaglianza triangolare inversa è il primo segno che la funzione $x \mapsto d(x, z)$ è continua, e la @sec:ms-balls dimostra lo stesso per la distanza da un insieme.

::: check chk:ms-metric-spaces
1. Stabilisci se $d(x, y) = (x - y)^2$ è una metrica su $\mathbb{R}$. Verifica la disuguaglianza triangolare con $x = 0$, $y = 1$ e $z = 2$.
2. Calcola la distanza geodetica tra il polo nord $(0, 0, 1)$ e il punto $(1, 0, 0)$ dell'equatore, e la lunghezza della corda tra essi.
3. Sia $d$ la metrica discreta su un insieme $X$ e sia $Y \subseteq X$. Descrivi la metrica indotta su $Y$.
:::
