---
title: Superfici parallele
source: content/G3-curves-and-surfaces/06-gauss-curvature/06-gcv-parallel.md
source_hash: "38f8a2a7"
translator: agent
reviewed_by: ""
---

Muovi ogni punto di una superficie alla stessa distanza $t$ lungo la normale. I punti formano una nuova superficie, parallela alla prima, come la superficie di uno strato di vernice di spessore $t$. La sua area e il volume dello strato sono polinomi in $t$, e i loro coefficienti sono l'area, la curvatura media totale e la curvatura gaussiana totale. Così la curvatura media ha un suo significato.

## Le curvature di una superficie parallela

::: definition def:gcv-parallel-surface (Superficie parallela)
Sia $S$ una superficie orientata con la normale unitaria $\mathbf{N}$, e sia $t$ un numero. La **superficie parallela** di $S$ alla distanza $t$ è l'insieme $S^t$ dei punti $\mathbf{p} + t\,\mathbf{N}(\mathbf{p})$, $\mathbf{p} \in S$. Una carta $\mathbf{x}$ di $S$ dà l'applicazione $\mathbf{x}^t = \mathbf{x} + t\,\mathbf{N}$.
:::

::: lean def:gcv-parallel-surface
:::

::: proposition prop:gcv-parallel (Curvature di una superficie parallela)
In una carta con la normale della carta,
$$ \mathbf{x}^t_u \times \mathbf{x}^t_v = \big( 1 - 2Ht + Kt^2 \big)\, \mathbf{x}_u \times \mathbf{x}_v . $$ {#eq:gcv-parallel-area}
Dove $1 - 2Ht + Kt^2 > 0$, l'applicazione $\mathbf{x}^t$ è regolare, la sua normale della carta in $\mathbf{x}^t(u, v)$ è $\mathbf{N}(u, v)$, e le sue curvature principali sono $k_i/(1 - tk_i)$ nelle stesse direzioni principali. Quindi
$$ K^t = \frac{K}{1 - 2Ht + Kt^2} , \qquad H^t = \frac{H - Kt}{1 - 2Ht + Kt^2} . $$ {#eq:gcv-parallel}
:::

::: proof
Poiché $\mathbf{N}_u = -W\mathbf{x}_u$, vale $\mathbf{x}^t_u = (I - tW)\,\mathbf{x}_u$ e $\mathbf{x}^t_v = (I - tW)\,\mathbf{x}_v$, con $I$ l'identità di $T_{\mathbf{p}}S$. Come nella dimostrazione del @lem:gcv-normal-cross, il loro prodotto vettoriale è $\det(I - tW)\,\mathbf{x}_u \times \mathbf{x}_v$. In una base di direzioni principali $\det(I - tW) = (1 - tk_1)(1 - tk_2) = 1 - 2Ht + Kt^2$.

Dove questo fattore è positivo, $\mathbf{x}^t_u$ e $\mathbf{x}^t_v$ appartengono a $T_{\mathbf{p}}S$ e il loro prodotto vettoriale è un multiplo positivo di $\mathbf{N}$. Quindi la normale della carta di $\mathbf{x}^t$ è $\mathbf{N}$, e la sua derivata è $\mathbf{N}_u = -W\mathbf{x}_u = -W(I - tW)^{-1}\mathbf{x}^t_u$, e lo stesso per $v$. Quindi l'operatore di forma di $\mathbf{x}^t$ è $W(I - tW)^{-1}$. Una direzione principale $\mathbf{e}_i$ di $W$ è un autovettore di questo operatore con autovalore $k_i/(1 - tk_i)$. Allora $K^t = k_1k_2/((1 - tk_1)(1 - tk_2))$, e
$$ H^t = \frac{1}{2}\Big( \frac{k_1}{1 - tk_1} + \frac{k_2}{1 - tk_2} \Big) = \frac{k_1 + k_2 - 2tk_1k_2}{2(1 - tk_1)(1 - tk_2)} = \frac{H - Kt}{1 - 2Ht + Kt^2} . $$
:::

::: lean prop:gcv-parallel
:::

Per la sfera di raggio $r$ con la normale esterna, $k_i = -1/r$, e la superficie parallela ha $k_i/(1 - tk_i) = -1/(r + t)$. È la sfera di raggio $r + t$.

Il fattore $1 - tk_i$ si annulla per $t = 1/k_i$, nel centro $\mathbf{p} + \mathbf{N}/k_i$ della curvatura principale. Questi centri formano l'[insieme focale]{.idx} di $S$, e le superfici parallele hanno punti singolari dove lo incontrano. Lo stesso accade nel piano: una curva $\boldsymbol{\alpha}$ con la normale unitaria $\mathbf{n}$ e la curvatura orientata $\kappa$ soddisfa $(\boldsymbol{\alpha} + t\mathbf{n})' = (1 - t\kappa)\,\boldsymbol{\alpha}'$, e le sue curve parallele hanno cuspidi sulla sua evoluta, come mostra la @fig:gcv-parallel.

::: figure fig:gcv-parallel {fig=g3-gcv-parallel width=0.62}
Un'ellisse con i semiassi $2$ e $1.4$ (spessa), le sue curve parallele alle distanze $-0.5$, $0.5$ e $1.7$ lungo la normale interna (linea sottile), e la sua evoluta, il luogo dei suoi centri di curvatura (tratteggiata). La curva alla distanza $1.7$ ha quattro cuspidi sull'evoluta, dove $1 - t\kappa = 0$.
:::

## Formula di Steiner

Per una superficie compatta, le superfici parallele a distanze piccole sono regolari e non si incontrano.

::: lemma lem:gcv-tube (Superfici parallele piccole)
Sia $S$ una superficie compatta orientata. Esiste un $\varepsilon > 0$ tale che $1 - 2Hs + Ks^2 > 0$ su $S$ per $\lvert s \rvert < \varepsilon$, e l'applicazione $(\mathbf{p}, s) \mapsto \mathbf{p} + s\,\mathbf{N}(\mathbf{p})$ è iniettiva su $S \times (-\varepsilon, \varepsilon)$.
:::

::: proof
Le curvature principali sono continue per la @prop:gcv-principal-from-kh, quindi sono limitate su $S$ da un numero $k$. Per $\lvert s \rvert < 1/(2k)$ tutti e due i fattori $1 - sk_i$ sono positivi.

Supponiamo che nessun $\varepsilon$ renda l'applicazione iniettiva. Allora per ogni $n$ esistono coppie $(\mathbf{p}_n, s_n) \ne (\mathbf{q}_n, \sigma_n)$ con $\lvert s_n \rvert, \lvert \sigma_n \rvert < 1/n$ e con la stessa immagine. Per il @thm:bolzano-weierstrass-rn possiamo supporre che $\mathbf{p}_n \to \mathbf{p}$ e $\mathbf{q}_n \to \mathbf{q}$. Poiché $\lVert \mathbf{p}_n - \mathbf{q}_n \rVert \le \lvert s_n \rvert + \lvert \sigma_n \rvert$, vale $\mathbf{p} = \mathbf{q}$. Sia $\mathbf{x}$ una carta intorno a $\mathbf{p} = \mathbf{x}(u_0, v_0)$. L'applicazione $\mathbf{G}(u, v, s) = \mathbf{x}(u, v) + s\,\mathbf{N}(u, v)$ ha in $(u_0, v_0, 0)$ una matrice jacobiana con colonne $\mathbf{x}_u$, $\mathbf{x}_v$, $\mathbf{N}$, che sono indipendenti. Per il @thm:inverse-function, $\mathbf{G}$ è iniettiva in un intorno di $(u_0, v_0, 0)$. Per $n$ grande tutte e due le coppie stanno in questo intorno: contraddizione.
:::

::: theorem thm:gcv-steiner (Formula di Steiner)
Sia $S$ una superficie compatta orientata, e sia $\varepsilon$ come nel @lem:gcv-tube. Per $\lvert t \rvert < \varepsilon$ l'area di $S^t$ è
$$ A(S^t) = A(S) - 2t\iint_S H\,dA + t^2 \iint_S K\,dA , $$ {#eq:gcv-steiner-area}
e per $0 < t < \varepsilon$ il volume dello strato $\{ \mathbf{p} + s\,\mathbf{N}(\mathbf{p}) : \mathbf{p} \in S, \ 0 \le s \le t \}$ è
$$ V(t) = t\,A(S) - t^2\iint_S H\,dA + \frac{t^3}{3} \iint_S K\,dA . $$ {#eq:gcv-steiner-volume}
:::

::: proof
Dividiamo $S$ in pezzi $\mathbf{x}(Q)$ in carte. Su ogni pezzo, l'@eq:gcv-parallel-area con un fattore positivo dà
$$ A(\mathbf{x}^t(Q)) = \iint_Q \big( 1 - 2Ht + Kt^2 \big)\, \lVert \mathbf{x}_u \times \mathbf{x}_v \rVert \, du\,dv . $$
Sommiamo sui pezzi. Per il volume, l'applicazione $\mathbf{G}$ del lemma è iniettiva su $Q \times [0, t]$. Il determinante della sua matrice jacobiana è il prodotto misto $\langle \mathbf{x}^s_u \times \mathbf{x}^s_v, \mathbf{N} \rangle = (1 - 2Hs + Ks^2)\lVert \mathbf{x}_u \times \mathbf{x}_v \rVert > 0$. Per il @thm:change-of-variables il volume di $\mathbf{G}(Q \times [0, t])$ è l'integrale di questo su $Q \times [0, t]$. Integriamo prima in $s$ e poi sommiamo sui pezzi.
:::

Questi polinomi costituiscono la **formula di Steiner**. Per la sfera di raggio $r$ con la normale esterna, $\iint H\,dA = -4\pi r$ e $\iint K\,dA = 4\pi$, e l'@eq:gcv-steiner-area dà $4\pi r^2 + 8\pi rt + 4\pi t^2 = 4\pi(r + t)^2$. Per il toro dell'@eq:gmap-torus, $H\,dA = -\frac12(A + 2R\cos v)\,du\,dv$ per l'@eq:gcv-torus, quindi $\iint H\,dA = -2\pi^2 A$. Con $\iint K\,dA = 0$ questo dà $A(S^t) = 4\pi^2 A(R + t)$, l'area del toro con raggio del tubo $R + t$.

La derivata dell'@eq:gcv-steiner-area in $t = 0$ è $-2\iint H\,dA$. Quindi la curvatura media totale è, a parte il fattore $-2$, la velocità con cui varia l'area quando la superficie si muove lungo le sue normali. Il Capitolo 11 muove ogni punto di una distanza diversa e trova le superfici con un'area che non può diminuire al primo ordine: sono quelle con $H = 0$.

::: check chk:gcv-parallel
1. Calcola $K^t$ e $H^t$ per le superfici parallele del cilindro di raggio $r$ con la normale esterna, e descrivi le superfici.
2. Per quali $t$ l'@eq:gcv-steiner-volume dà il volume del guscio tra le sfere di raggio $r$ e $r + t$? Verifica.
:::
