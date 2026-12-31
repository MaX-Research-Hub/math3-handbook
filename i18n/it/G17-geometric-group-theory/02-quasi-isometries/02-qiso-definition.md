---
title: Quasi-isometrie
source: content/G17-geometric-group-theory/02-quasi-isometries/02-qiso-definition.md
source_hash: "85b738ca"
translator: agent
reviewed_by: ""
---

::: definition def:qiso-embedding (Embedding quasi-isometrico)
Sia $L \geq 1$ e $C \geq 0$. Un'applicazione $f \colon X \to Y$ tra spazi metrici è un **embedding quasi-isometrico** con le costanti $(L, C)$ se per ogni $x, x' \in X$
$$ \frac1L d(x, x') - C \leq d(f(x), f(x')) \leq L \, d(x, x') + C . $$ {#eq:qiso-embedding}
:::

::: definition def:qiso-quasi-isometry (Quasi-isometria)
Una **quasi-isometria** con le costanti $(L, C)$ è un embedding quasi-isometrico $f \colon X \to Y$ con queste costanti per cui ogni punto di $Y$ dista al più $C$ da un punto di $f(X)$. Due spazi metrici sono quasi-isometrici se esiste una quasi-isometria da uno all'altro.
:::

::: example ex:qiso-rounding (Arrotondamento per difetto)
L'applicazione $f \colon \mathbb{R} \to \mathbb{Z}$, $f(x) = \lfloor x \rfloor$, soddisfa $|x - y| - 1 < |f(x) - f(y)| < |x - y| + 1$ ed è suriettiva. È una quasi-isometria con $L = 1$ e $C = 1$. L'inclusione $\mathbb{Z} \to \mathbb{R}$ ha le costanti $L = 1$ e $C = \frac12$. Allo stesso modo, l'inclusione di $G$ in $\mathrm{Cay}(G, S)$ ha le costanti $(1, \frac12)$. Possiamo quindi sostituire un gruppo con il suo grafo di Cayley.
:::

::: example ex:qiso-plane (Il gruppo e il piano)
Supponi che $\mathbb{Z}^2$ abbia la metrica delle parole rispetto a $(1, 0)$ e $(0, 1)$. Per la disuguaglianza di Cauchy e Schwarz,
$$ \frac{1}{\sqrt2} \big( |x| + |y| \big) \leq \sqrt{x^2 + y^2} \leq |x| + |y| . $$
Quindi l'inclusione $\mathbb{Z}^2 \to \mathbb{R}^2$ soddisfa l'@eq:qiso-embedding con $L = \sqrt2$ e $C = 0$, e i punti $(n, n)$ mostrano che $L$ non può essere più piccolo. Ogni punto del piano dista al più $\frac{\sqrt2}{2}$ da $\mathbb{Z}^2$, quindi l'inclusione è una quasi-isometria con le costanti $(\sqrt2, \frac{\sqrt2}{2})$.
:::

## Il ritorno

Una quasi-isometria in generale non ha inversa, ma ha un'applicazione di ritorno che ne è quasi l'inversa.

::: proposition prop:qiso-inverse (Quasi-inversa)
Sia $f \colon X \to Y$ una quasi-isometria con le costanti $(L, C)$. Esiste allora un'applicazione $g \colon Y \to X$ tale che $d(f(g(y)), y) \leq C$ per ogni $y \in Y$. Ogni $g$ di questo tipo è una quasi-isometria con le costanti $(L, 3LC)$, e $d(g(f(x)), x) \leq 2LC$ per ogni $x \in X$.
:::

::: proof
Per $y \in Y$ sia $g(y)$ un punto $x$ tale che $d(f(x), y) \leq C$. Siano $y, y' \in Y$. Per la disuguaglianza triangolare, $d(f(g(y)), f(g(y')))$ differisce da $d(y, y')$ al più di $2C$. La disuguaglianza inferiore nell'@eq:qiso-embedding dà
$$ d(g(y), g(y')) \leq L \big( d(y, y') + 2C + C \big) = L \, d(y, y') + 3LC . $$
La disuguaglianza superiore dà $d(y, y') \leq L \, d(g(y), g(y')) + C + 2C$, quindi $d(g(y), g(y')) \geq \frac1L d(y, y') - 3C$. Per $x \in X$, i punti $f(g(f(x)))$ e $f(x)$ distano al più $C$, quindi $d(g(f(x)), x) \leq L(C + C) = 2LC$. Così ogni punto di $X$ dista al più $2LC$ da $g(Y)$.
:::

Un'applicazione $g \colon Y \to X$ è una **quasi-inversa** di $f$ se esiste una costante $K$ tale che $d(g(f(x)), x) \leq K$ e $d(f(g(y)), y) \leq K$ per ogni $x$ e $y$.

Se $f_1$ e $f_2$ sono embedding quasi-isometrici con le costanti $(L_1, C_1)$ e $(L_2, C_2)$, allora $f_2 \circ f_1$ lo è con le costanti
$$ (L_1 L_2, \; L_2 C_1 + C_2) . $$ {#eq:qiso-composite}
Se tutte e due sono quasi-isometrie, lo è anche $f_2 \circ f_1$. È l'@exr:qiso-composite. Con la @prop:qiso-inverse segue che essere quasi-isometrici è una relazione di equivalenza.

## Gruppi

::: proposition prop:qiso-first (Generatori, indice finito, nuclei finiti)
Sia $G$ un gruppo finitamente generato.

1. Se $S$ e $S'$ sono insiemi finiti di generatori di $G$, allora l'identità da $G$ con la metrica di $S$ a $G$ con la metrica di $S'$ è una quasi-isometria.
2. Se $H$ è un sottogruppo di indice finito, allora $H$ è finitamente generato e l'inclusione $H \to G$ è una quasi-isometria.
3. Se $N$ è un sottogruppo normale finito, allora la proiezione $p \colon G \to G/N$ è una quasi-isometria.
:::

::: proof
1. È la @prop:wmet-change-generators, con $C = 0$.

2. Scegli dei rappresentanti $t_1, \dots, t_k$ delle classi laterali $Ht$, e sia $D$ il più grande dei $|t_i|$. Se $g = h t_i$, allora $d(g, h) = |t_i^{-1}| \leq D$, quindi ogni punto di $G$ è entro distanza $D$ da $H$. Sia $S_H$ l'insieme finito di tutti gli $h \neq 1$ in $H$ con $|h| \leq 2D + 1$. Sia $h \in H$ con $n = |h|$, e siano $1 = g_0, g_1, \dots, g_n = h$ i vertici di un cammino minimo. Scegli $h_i \in H$ con $d(g_i, h_i) \leq D$, dove $h_0 = 1$ e $h_n = h$. Allora $|h_{i-1}^{-1} h_i| = d(h_{i-1}, h_i) \leq 2D + 1$. Quindi $h$ è un prodotto di $n$ elementi di $S_H \cup \{ 1 \}$. Quindi $S_H$ genera $H$, e $|h|_{S_H} \leq |h| \leq (2D + 1) |h|_{S_H}$. L'inclusione ha costanti $(2D + 1, D)$. Per la parte 1 la scelta dell'insieme di generatori di $H$ non conta.

3. Sia $S$ un insieme di generatori di $G$, e dai a $G/N$ l'insieme di generatori $p(S)$. Sia $M$ il più grande dei $|n|$ per $n \in N$. Allora $|p(g)| \leq |g|$. Una parola di lunghezza $|p(g)|$ per $p(g)$ è l'immagine di una parola in $S$ per un certo $g' = gn$ con $n \in N$, quindi $|g| \leq |g'| + |n^{-1}| \leq |p(g)| + M$. Poiché $p$ è suriettiva, è una quasi-isometria con le costanti $(1, M)$.
:::

Per la parte 2, gruppi commensurabili sono quasi-isometrici (@def:wmet-commensurable). Un gruppo finito è quasi-isometrico a un punto.

## Alberi con valenze diverse

Un accoppiamento perfetto di un grafo è un insieme di lati tale che ogni vertice è un estremo di esattamente uno di essi (@fig:qiso-trees).

::: figure fig:qiso-trees {fig=g17-qiso-trees width=1.0}
(a) L'albero $T_3$ a distanza $5$ dal centro del lato centrale, con un accoppiamento perfetto a tratto spesso. (b) Ogni lato spesso è diventato un punto. Il risultato è una parte di $T_4$. I due vertici grandi di (a) vanno nel vertice grande di (b).
:::

::: proposition prop:qiso-trees (Gli alberi di valenza 3 e 4)
$T_3$ ha un accoppiamento perfetto. Se ogni lato dell'accoppiamento si riduce a un punto, allora $T_3$ diventa $T_4$. Sui vertici, questa applicazione è una quasi-isometria con le costanti $L = 2$ e $C = 1$.
:::

::: proof
Fissa un vertice $o$. Scegli lati nei passi $n = 0, 1, 2, \dots$ in modo che i lati scelti non abbiano estremi in comune. Dopo il passo $n$, ogni vertice a distanza al più $n$ da $o$ è un estremo di un lato scelto, e ogni lato scelto ha un estremo di questo tipo. Nel passo $0$ scegli un lato uscente da $o$. Nel passo $n \geq 1$ prendi ogni vertice $v$ a distanza $n$ che non ha ancora un lato scelto, e scegli da $v$ un lato verso uno dei suoi due vicini a distanza $n + 1$. Vertici $v$ distinti hanno vicini distinti lì. Tutti i lati scelti formano un accoppiamento perfetto.

Sia $Q$ il grafo che resta quando i lati dell'accoppiamento si riducono a punti. I suoi vertici sono i lati dell'accoppiamento, e i suoi lati sono gli altri lati di $T_3$. Ogni estremo di un lato dell'accoppiamento ha altri due lati, quindi la valenza in $Q$ è $3 + 3 - 2 = 4$. Poiché $T_3$ è connesso, $Q$ è connesso.

Un cammino in $Q$ senza ritorni viene da un cammino in $T_3$: inserisci un lato dell'accoppiamento tra due passi se i due passi toccano i suoi due estremi. Supponi che un cammino chiuso in $Q$ di lunghezza almeno $1$ non abbia ritorni. Il suo cammino in $T_3$ inizierebbe e terminerebbe nello stesso lato dell'accoppiamento. In un albero, un cammino senza ritorni tra i suoi estremi è l'unico, quindi sarebbe un punto o quel lato dell'accoppiamento. Ma contiene altri lati. Quindi $Q$ è un albero, e $Q = T_4$.

Il cammino tra due vertici $u, v$ di $T_3$ abbia lunghezza $n$ e contenga $m$ lati dell'accoppiamento. Nessuno di essi è vicino a un altro nel cammino, quindi $m \leq \frac{n+1}{2}$. L'immagine non ha ritorni e ha lunghezza $n - m$. Quindi le immagini $\bar{u}, \bar{v}$ soddisfano $\frac{n}{2} - \frac12 \leq d(\bar{u}, \bar{v}) \leq n$, e ogni vertice di $T_4$ è un'immagine.
:::

::: example ex:qiso-free-product (Una seconda dimostrazione con i gruppi)
Sia $G = \langle a, b, c \mid a^2, b^2, c^2 \rangle$, il prodotto libero di tre gruppi di ordine $2$. Ogni elemento è esattamente una parola in cui nessuna lettera sta accanto a se stessa. Con un lato per ogni generatore $s = s^{-1}$ tra $g$ e $gs$, il grafo di Cayley è $T_3$. Le parole di lunghezza pari formano un sottogruppo $K$ di indice $2$. È generato da $x = ab$ e $y = ac$, poiché $bc = x^{-1}y$.

$K$ è libero su $x$ e $y$. In una parola ridotta in $x = ab$, $y = ac$, $x^{-1} = ba$ e $y^{-1} = ca$ solo le coppie $aa$ possono cancellarsi, e le lettere accanto a una coppia così sono $b$ e $c$. Quindi tutte le lettere $b$ e $c$ restano, e la parola non è $1$. Il grafo di Cayley di $K$ rispetto a $x, y$ è $T_4$. Per la parte 2 della @prop:qiso-first, $T_3$ e $T_4$ sono quasi-isometrici. I lati con la lettera $a$ formano un accoppiamento perfetto.
:::

Un sottogruppo di indice $k$ in $F_2$ è libero di rango $k + 1$ (@prop:pres-schreier-index). Quindi tutti i gruppi liberi di rango finito almeno $2$ sono quasi-isometrici.

::: pitfall
Le costanti $L$ e $C$ devono valere insieme per tutte le coppie di punti. L'applicazione $f(x) = x^2$ su $\mathbb{R}$ ha una costante $L$ su ogni intervallo limitato, ma non su tutto $\mathbb{R}$ (@exr:qiso-square).
:::

::: check chk:qiso-definition
1. Trova una quasi-inversa dell'inclusione $\mathbb{Z}^2 \to \mathbb{R}^2$. Di quanto sposta al più un punto di $\mathbb{R}^2$?
2. Quali $L$ e $C$ dà la dimostrazione della @prop:qiso-first per $H = 2\mathbb{Z}$ in $G = \mathbb{Z}$ con il generatore $1$? Quale $L$ è il migliore con $C = 0$, se $H$ ha il generatore $2$?
3. Nella @prop:qiso-trees, per quali cammini di lunghezza $5$ l'immagine ha la lunghezza minima?
:::
