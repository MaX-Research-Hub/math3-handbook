---
title: Punti infinitamente vicini
source: content/G7-algebraic-varieties/09-blowing-up/05-blw-noether.md
source_hash: "e3399e58"
translator: agent
reviewed_by: ""
---

## Punti sopra un punto

::: definition def:blw-near (Punti infinitamente vicini) {lean="none: Mathlib has no scoppiamentis of surfaces at points with their exceptional curves, so infinitely near points have no statement there"}
Sia $p$ un punto liscio di una superficie $S$. Un **punto infinitamente vicino** di $p$ è un punto $q_n$, $n \ge 1$, alla fine di una catena $q_0 = p, q_1, \dots, q_n$. Qui $S_0 = S$, la superficie $S_{i + 1}$ è lo scoppiamento di $S_i$ in $q_i$, e $q_{i + 1}$ è un punto della curva eccezionale di questo scoppiamento.
:::

Sia $F$ una forma non nulla, anche con fattori ripetuti. Trasportiamo l'equazione di $F$ lungo la catena. In coordinate con $q_i$ come origine dividiamo per una potenza di $x$ o di $y$, come nell'@eq:blw-strict. La *molteplicità* $m_q(F)$ in un punto infinitamente vicino $q$ è la molteplicità che lì ha l'ultima trasformata stretta. Diciamo che $q$ *sta su* $F$ se $m_q(F) \ge 1$. Per la @prop:blw-strict, $m_{q_1}(F) \le m_p(F)$, quindi le molteplicità non crescono lungo una catena.

## Formula di Noether

Per la @prop:bzt-multiplicities, $i_p(F, G)$ è almeno $m_p(F)m_p(G)$. I punti infinitamente vicini danno la differenza esatta.

::: theorem thm:blw-noether (Formula di Noether) {lean="none: Mathlib has no infinitely near points and no Bezout's theorem, so Noether's formula has no statement there"}
Siano $F$ e $G$ forme non nulle in $k[x, y, z]$, e sia $p \in \mathbb{P}^2$ un punto per cui non passa nessuna componente comune. Allora
$$ i_p(F, G) = \sum_q m_q(F)\,m_q(G) , $$ {#eq:blw-noether}
dove $q$ varia tra $p$ e i suoi punti infinitamente vicini. Solo un numero finito di termini è diverso da $0$.
:::

::: proof
Sia $p$ l'origine di un piano affine, siano $f, g$ le equazioni e $m, m'$ le loro molteplicità in $p$. Se $m = 0$, allora $p$ e i suoi punti infinitamente vicini non stanno su $F$, e tutti e due i membri sono $0$. Lo stesso vale per $m' = 0$. Sia $m, m' \ge 1$. Possiamo supporre che $x = 0$ non sia una retta tangente a $f$, e usare il @lem:blw-ring, che ammette fattori ripetuti. Poiché $f$ e $g$ non hanno un fattore comune per $p$, la classe di $g$ non è un divisore di zero in $\mathcal{O} = R/(f)$. In $\mathcal{O}_1$ abbiamo $g = x^{m'}g_1$ per l'@eq:blw-strict. La moltiplicazione per $x$ è iniettiva su $\mathcal{O}_1$, quindi
$$ i_p(f, g) = \dim \mathcal{O}_1/g\mathcal{O}_1 = \dim \mathcal{O}_1/x^{m'}\mathcal{O}_1 + \dim \mathcal{O}_1/g_1\mathcal{O}_1 . $$
Il primo termine è $m'm$ per la parte 3 del lemma. Il secondo è la somma sui punti $q$ sopra $p$ dei numeri $\dim \mathcal{O}_q/g_1\mathcal{O}_q = i_q(f_1, g_1)$. Quindi
$$ i_p(f, g) = mm' + \sum_{q \in E}i_q(f_1, g_1) . $$ {#eq:blw-noether-step}
Poiché $mm' \ge 1$, tutti i numeri $i_q(f_1, g_1)$ sono minori di $i_p(f, g)$. Quindi $f_1$ e $g_1$ non hanno un fattore comune per $q$, solo un numero finito di questi numeri è diverso da $0$, e il teorema segue per induzione su $i_p(f, g)$.
:::

In particolare $i_p(F, G) = m_p(F)m_p(G)$ esattamente quando nessun punto di $E$ sta su tutte e due le trasformate strette. Per la @prop:blw-strict questo significa che $F$ e $G$ non hanno una retta tangente comune in $p$. Due curve lisce in $p$ hanno $n$ punti comuni in una catena, $p$ incluso, esattamente quando $i_p(F, G) = n$.

::: example ex:blw-two-cusps (Due cuspidi)
Sia $\operatorname{char} k \ne 2$. Le cuspidi $y^2 = x^3$ e $y^2 = 2x^3$ hanno numero di intersezione $6$ nell'origine, perché $(y^2 - x^3, y^2 - 2x^3) = (y^2, x^3)$. Le molteplicità mostrano da dove viene questo numero (@fig:blw-noether). Nell'origine abbiamo $2 \cdot 2$. Nella carta $y = xy_1$ le trasformate strette sono le parabole $x = y_1^2$ e $2x = y_1^2$. Toccano $E$ e l'una l'altra in un punto $q_1$, dove tutte e due hanno molteplicità $1$. Scoppiamo $q_1$ con $x = x_1y_1$ e otteniamo le rette $y_1 = x_1$ e $y_1 = 2x_1$. Si incontrano in un altro punto comune $q_2$, dove hanno direzioni diverse. Quindi $6 = 2 \cdot 2 + 1 \cdot 1 + 1 \cdot 1$.
:::

::: figure fig:blw-noether {fig=g7-blw-noether width=0.95}
Le due cuspidi dell'@ex:blw-two-cusps, le loro trasformate strette dopo uno scoppiamento, e dopo due. I numeri sono i prodotti delle molteplicità nei punti comuni $p$, $q_1$ e $q_2$. Le linee spesse sono curve eccezionali: una nella seconda figura, e i due assi nell'ultima.
:::

::: check chk:blw-noether
1. Trova i punti infinitamente vicini comuni della cuspide $y^2 = x^3$ e della retta $y = 0$, e verifica l'@eq:blw-noether.
2. Le curve $y = x^2$ e $y = x^2 + x^5$ si incontrano nell'origine. Quanti punti comuni hanno nel senso di questa sezione?
3. Siano $F$ e $G$ con punti multipli ordinari di ordine $m$ in $p$ con le stesse $m$ rette tangenti, e sia $i_p(F, G)$ finito. Dimostra che $i_p(F, G) \ge m^2 + m$.
:::
