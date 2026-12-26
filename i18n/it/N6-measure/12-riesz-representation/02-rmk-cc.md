---
title: Le funzioni continue a supporto compatto
source: content/N6-measure/12-riesz-representation/02-rmk-cc.md
source_hash: "bf1a26a4"
translator: agent
reviewed_by: ""
---

Il [[function-support|supporto]] $\operatorname{supp} f$ di una funzione $f : X \to \mathbb{R}$ è la chiusura dell'insieme $\{f \ne 0\}$. Per esempio, la funzione a tenda $\max(0, 1 - |x|)$ su $\mathbb{R}$ ha supporto $[-1, 1]$.

::: definition def:rmk-cc (Funzioni continue a supporto compatto)
$C_c(X)$ è l'insieme delle funzioni continue $f : X \to \mathbb{R}$ il cui supporto è compatto. I suoi elementi sono le **funzioni continue a supporto compatto**.
:::

Poiché $\operatorname{supp}(f + g) \subseteq \operatorname{supp} f \cup \operatorname{supp} g$, e i sottoinsiemi chiusi di un compatto sono compatti, $C_c(X)$ è uno spazio vettoriale. Vale anche che $\max(f, g)$ e $\min(f, g)$ appartengono a $C_c(X)$ per $f, g \in C_c(X)$, e che $f g$ appartiene a $C_c(X)$ per ogni $g$ continua. Quindi la funzione a tenda sta in $C_c(\mathbb{R})$, mentre $e^{-x^2}$ no. Se $X$ è compatto, $C_c(X)$ è lo spazio di tutte le funzioni continue su $X$.

Per un compatto $K$, un aperto $U$ e una funzione $f$, scriviamo $K \prec f$ quando $f \in C_c(X)$, $0 \le f \le 1$ e $f = 1$ su $K$. Scriviamo $f \prec U$ quando $f \in C_c(X)$, $0 \le f \le 1$ e $\operatorname{supp} f \subseteq U$. In uno spazio metrico, per $K \subseteq V$ con $V \ne X$ aperto, la funzione
$$ f(x) = \frac{d(x, X \setminus V)}{d(x, X \setminus V) + d(x, K)} $$
vale $1$ su $K$ e $0$ fuori da $V$. Se la chiusura di $V$ è compatta e contenuta in $U$, allora $K \prec f \prec U$, come nella @fig:rmk-urysohn.

::: figure fig:rmk-urysohn {fig=n6-rmk-urysohn width=0.95}
Il compatto $K = [0, 1] \cup [2, 2.5]$ (tratto spesso), l'aperto $U = (-0.5, 1.4) \cup (1.7, 3.2)$ (colorato) e la funzione $f$ della formula precedente con $V = (-0.3, 1.25) \cup (1.85, 2.9)$. Il suo supporto $[-0.3, 1.25] \cup [1.85, 2.9]$ è compatto e sta in $U$, quindi $K \prec f \prec U$.
:::

In uno spazio di Hausdorff localmente compatto può non esserci una metrica, e usiamo al suo posto la compattificazione con un punto $X^*$.

::: theorem thm:rmk-urysohn-lch (Lemma di Urysohn per spazi localmente compatti)
Siano $K \subseteq U \subseteq X$ con $K$ compatto e $U$ aperto.

1. Esiste un aperto $V$ con chiusura $\overline{V}$ compatta tale che $K \subseteq V \subseteq \overline{V} \subseteq U$.
2. Esiste una funzione $f$ tale che $K \prec f \prec U$.
:::

::: proof
1. Ogni $x \in K$ sta in un aperto $W_x$ contenuto in un compatto $C_x$. Un numero finito di $W_x$ ricopre $K$. Sia $W$ la loro unione e $C$ l'unione dei corrispondenti $C_x$, un compatto con $K \subseteq W \subseteq C$. Per il @thm:tcpt-one-point, $X^*$ è uno spazio di Hausdorff compatto, quindi è normale per il @thm:sax-compact-normal. In $X^*$ l'insieme $K$ è chiuso per il @thm:tcpt-compact-closed, e $X^* \setminus (W \cap U)$ è chiuso, poiché $W \cap U$ è aperto in $X$ e quindi in $X^*$. Questi insiemi chiusi sono disgiunti, quindi esistono due aperti disgiunti $V \supseteq K$ e $H \supseteq X^* \setminus (W \cap U)$. La chiusura di $V$ in $X^*$ sta nell'insieme chiuso $X^* \setminus H$, che sta in $W \cap U \subseteq C$. Questa chiusura è quindi chiusa nel compatto $C$, dunque è compatta, e sta in $U$.
2. Gli insiemi $K$ e $X^* \setminus V$ sono disgiunti e chiusi in $X^*$. Per il @thm:ury-urysohn esiste una funzione continua $F : X^* \to [0, 1]$ con $F = 1$ su $K$ e $F = 0$ fuori da $V$. Sia $f$ la restrizione di $F$ a $X$. Allora $\{f \ne 0\} \subseteq V$, quindi $\operatorname{supp} f \subseteq \overline{V} \subseteq U$, e $\operatorname{supp} f$ è compatto.
:::

Lo stesso strumento spezza una funzione in pezzi con supporti piccoli.

::: proposition prop:rmk-partition-unity (Somme di unità su compatti)
Sia $K$ compatto e siano $U_1, \dots, U_n$ insiemi aperti che ricoprono $K$. Allora esistono funzioni $h_i \prec U_i$ tali che $h_1 + \dots + h_n = 1$ su $K$.
:::

::: proof
Ogni $x \in K$ sta in qualche $U_i$. La parte 1 del @thm:rmk-urysohn-lch, applicata a $\{x\} \subseteq U_i$, dà un aperto $W_x \ni x$ la cui chiusura è compatta e sta in $U_i$. Un numero finito dei $W_x$ ricopre $K$. Sia $F_i$ l'unione delle chiusure di quelli scelti per $U_i$. È un sottoinsieme compatto di $U_i$, e $K \subseteq F_1 \cup \dots \cup F_n$. Per il @thm:rmk-urysohn-lch esistono le $g_i$ con $F_i \prec g_i \prec U_i$. Sia
$$ h_1 = g_1, \quad h_2 = (1 - g_1) g_2, \quad \dots, \quad h_n = (1 - g_1) \cdots (1 - g_{n-1}) g_n . $$
Allora $0 \le h_i \le g_i$, quindi $h_i \prec U_i$. Per induzione su $n$, $h_1 + \dots + h_n = 1 - (1 - g_1) \cdots (1 - g_n)$. Ogni punto di $K$ sta in qualche $F_i$, dove $g_i = 1$, quindi la somma vale $1$ su $K$.
:::

La @fig:rmk-partition mostra le funzioni $h_i$ per un ricoprimento di $[0, 3]$. Il @thm:ury-partition dà una somma di unità su tutto uno spazio normale. Qui viene ricoperto solo $K$, e le funzioni hanno supporto compatto.

::: figure fig:rmk-partition {fig=n6-rmk-partition width=0.95}
La dimostrazione della @prop:rmk-partition-unity per $K = [0, 3]$ e $U_1 = (-0.5, 1.3)$, $U_2 = (0.7, 2.3)$, $U_3 = (1.7, 3.5)$ (barre). Qui $g_i$ vale $1$ su $F_i = [i - 1, i]$, $0$ fuori da $(i - 1.25, i + 0.25)$ ed è lineare nel resto. Le funzioni $h_1, h_2, h_3$ hanno supporto in $U_1, U_2, U_3$, e la loro somma (tratteggiata) vale $1$ su $K$.
:::

::: check chk:rmk-cc
1. La funzione $f(x) = 1/(1 + x^2)$ sta in $C_c(\mathbb{R})$?
2. Dai una formula per una funzione $f$ su $\mathbb{R}$ tale che $[0, 1] \prec f \prec (-1, 2)$.
3. Siano $K \prec f$ e $f \prec U$. Dimostra che $\operatorname{supp} f$ sta tra $K$ e $U$.
:::
