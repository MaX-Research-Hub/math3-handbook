---
title: Spazi normali
source: content/G1-topology/06-countability-separation/03-sax-normal.md
source_hash: "3427a252"
translator: agent
reviewed_by: ""
---

Sugli spazi normali valgono i teoremi del Capitolo 7. Il lemma di Urysohn costruisce una funzione continua che vale $0$ su un insieme chiuso e $1$ su un altro, e il teorema di Tietze prolunga le funzioni continue definite sugli insiemi chiusi. Vogliamo quindi molti esempi di spazi normali. Questa sezione dà quattro classi ampie.

::: theorem thm:sax-compact-normal (Spazi di Hausdorff compatti)
Uno spazio di Hausdorff compatto è normale.
:::

::: proof
Uno spazio di Hausdorff è uno spazio $T_1$. Siano $F$ e $G$ insiemi chiusi disgiunti. Tutti e due sono compatti per il @thm:tcpt-closed-subset. Per ogni $y \in G$, il @thm:tcpt-compact-closed dà insiemi aperti disgiunti $U_y \supseteq F$ e $V_y \ni y$. Un numero finito di insiemi $V_{y_1}, \dots, V_{y_k}$ ricopre $G$. Poni $U = U_{y_1} \cap \dots \cap U_{y_k}$ e $V = V_{y_1} \cup \dots \cup V_{y_k}$. Allora $U \supseteq F$ e $V \supseteq G$ sono aperti e non si incontrano, poiché $V_{y_i}$ non incontra $U_{y_i}$.
:::

::: lean thm:sax-compact-normal
:::

la dimostrazione usa la compattezza due volte: una volta dentro il @thm:tcpt-compact-closed per i punti di $F$, e una volta qui per i punti di $G$. Uno spazio di Lindelöf dà ricoprimenti numerabili al posto di quelli finiti. Le unioni numerabili di insiemi aperti sono aperte, mentre le intersezioni numerabili possono non esserlo, quindi la dimostrazione richiede un passo nuovo.

::: theorem thm:sax-lindelof-normal (Spazi di Lindelöf regolari)
Uno spazio di Lindelöf regolare è normale.
:::

::: proof
Siano $F$ e $G$ insiemi chiusi disgiunti di $X$. Per ogni $x \in F$, la @prop:sax-regular-nbhd dà un aperto $U \ni x$ con $\overline{U}$ disgiunto da $G$. Questi insiemi insieme a $X \setminus F$ formano un ricoprimento aperto di $X$, quindi una quantità numerabile di questi, $U_1, U_2, \dots$, ricopre $F$. Allo stesso modo, insiemi aperti $V_1, V_2, \dots$ ricoprono $G$, e ogni $\overline{V_n}$ non incontra $F$. Poni
$$U_n' = U_n \setminus (\overline{V_1} \cup \dots \cup \overline{V_n}), \qquad V_n' = V_n \setminus (\overline{U_1} \cup \dots \cup \overline{U_n}).$$
Questi insiemi sono aperti. L'unione $U'$ degli insiemi $U_n'$ contiene $F$, poiché nessun $\overline{V_k}$ incontra $F$, e allo stesso modo l'unione $V'$ degli insiemi $V_m'$ contiene $G$. Supponi che un punto $z$ appartenga a $U_n'$ e a $V_m'$, per esempio con $n \le m$. Allora $z \in U_n \subseteq \overline{U_n}$, e $\overline{U_n}$ è stato tolto da $V_m'$: contraddizione. Il caso $m \le n$ è identico. Quindi $U'$ e $V'$ sono disgiunti.
:::

::: lean thm:sax-lindelof-normal
:::

Per la @prop:sax-sorgenfrey e il @thm:sax-second-countable, la retta di Sorgenfrey e ogni spazio regolare secondo numerabile sono spazi di Lindelöf. La retta di Sorgenfrey è regolare: un insieme della base $[a, b)$ è chiuso, poiché il suo complementare è l'unione degli aperti $(-\infty, a)$ e $[b, \infty)$, quindi la @prop:sax-regular-nbhd vale con $V = \overline{V} = [x, b)$. Quindi la retta di Sorgenfrey è normale.

::: theorem thm:sax-metric-normal (Spazi metrici)
Uno spazio metrico è normale.
:::

::: proof
Uno spazio metrico è uno spazio di Hausdorff, quindi è uno spazio $T_1$. Per la parte 3 del @cor:mcont-closed-sets, insiemi chiusi disgiunti stanno in aperti disgiunti.
:::

::: lean thm:sax-metric-normal
:::

la dimostrazione in N3 usa gli aperti $\{ x : d(x, F) < d(x, G) \}$ e $\{ x : d(x, G) < d(x, F) \}$. Nell'ultima classe non c'è una metrica. Un insieme ben ordinato ha la topologia d'ordine della @def:tsp-order-topology, come $[0, \omega_1)$.

::: proposition prop:sax-well-ordered-normal (Insiemi ben ordinati)
Un insieme ben ordinato con la sua topologia d'ordine è normale.
:::

::: proof
Per $a < b$ scriviamo $(a, b]$ per l'insieme dei punti $z$ con $a < z \le b$. È aperto: coincide con $(a, b^+)$, dove $b^+$ è il punto più piccolo maggiore di $b$, oppure è la semiretta aperta dei punti maggiori di $a$ quando $b$ è il punto massimo. Una topologia d'ordine è uno spazio di Hausdorff, quindi $X$ è uno spazio $T_1$.

Siano $F$ e $G$ insiemi chiusi disgiunti. Sia $a \in F$. Se $a$ è il punto minimo di $X$, poni $U_a = \{ a \}$, che è aperto. Altrimenti l'aperto $X \setminus G$ contiene $a$, quindi contiene un intervallo $(y_a, a]$ con $y_a < a$, e poni $U_a = (y_a, a]$. Allo stesso modo, per $b \in G$ poni $V_b = \{ b \}$ oppure $V_b = (z_b, b]$, un insieme che non incontra $F$. Sia $U$ l'unione degli insiemi $U_a$ e $V$ l'unione degli insiemi $V_b$.

Supponi che un punto $c$ appartenga a $U_a$ e a $V_b$. Allora $a \ne b$. Supponi $a < b$: allora $c \le a < b$, quindi $b$ non è il punto minimo, e $z_b < c$. Quindi $a \in (z_b, b]$, ma questo insieme non incontra $F$. Il caso $b < a$ è identico con $F$ e $G$ scambiati. Quindi $U$ e $V$ sono aperti disgiunti che contengono $F$ e $G$.
:::

::: lean prop:sax-well-ordered-normal
:::

Quindi $[0, \omega_1)$ e $[0, \omega_1]$ sono normali. Per $[0, \omega_1]$ questo segue anche dal @thm:sax-compact-normal, poiché è compatto. Lo spazio $[0, \omega_1)$ non è né compatto né di Lindelöf: gli insiemi $[0, \alpha)$ con $\alpha < \omega_1$ lo ricoprono, e per una famiglia numerabile di questi gli estremi $\alpha$ hanno un estremo superiore numerabile $\gamma$, quindi $\gamma$ resta fuori. Non è metrizzabile, poiché per la @prop:tcpt-omega-one è sequenzialmente compatto e non compatto.

::: check chk:sax-normal
1. Dimostra che un sottoinsieme chiuso di uno spazio di Lindelöf è uno spazio di Lindelöf.
2. Indica due insiemi chiusi disgiunti di $\mathbb{R}$ la cui distanza è $0$, e due aperti disgiunti che li contengono.
3. Nella dimostrazione del @thm:sax-lindelof-normal, perché si toglie $\overline{V_1} \cup \dots \cup \overline{V_n}$ da $U_n$, e non l'unione di tutti gli insiemi $\overline{V_k}$?
:::
