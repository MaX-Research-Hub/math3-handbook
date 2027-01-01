---
title: Quanti cluster e quanto sono buoni
source: content/C5-data-analysis/07-k-means/06-kmc-validity.md
source_hash: "fe6a3132"
translator: agent
reviewed_by: ""
---

Ogni metodo di questo capitolo restituisce cluster per qualsiasi $k$, anche per dati che non hanno affatto gruppi.

## Il gomito

La minima somma dei quadrati entro i cluster $W_k$ cala al crescere di $k$, fino a $W_n = 0$. Quindi il minimo $W_k$ non può scegliere $k$. Il metodo del gomito rappresenta $W_k$ in funzione di $k$ e cerca il gomito, il valore di $k$ dopo il quale un nuovo cluster apporta poco guadagno. Per i pinguini standardizzati, le esecuzioni della statistica gap qui sotto, ciascuna la migliore di 20 esecuzioni di k-means++, danno i valori nella tabella. Le silhouette provengono da altre esecuzioni, i cui $W_k$ differiscono leggermente per $k \ge 6$, con $W_6 = 203.96$.

| $k$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $W_k$ | 1364 | 564.05 | 378.28 | 299.52 | 231.92 | 203.80 | 186.49 | 170.98 |

Il secondo cluster toglie 800 dei 1364, il terzo 186 e il quarto 79. Il primo riquadro della @fig:kmc-elbow mostra un gomito a $k = 2$ oppure $k = 3$. Due lettori possono vedere il gomito in punti diversi, e spesso un gomito chiaro non c'è affatto.

## Le silhouette

Rousseeuw propose di chiedere a ogni punto quanto bene stia nel suo cluster [@rousseeuw1987]. Sia $e_{il}$ la distanza tra $x_i$ e $x_l$, come nella @def:kmc-linkage.

::: definition def:kmc-silhouette (Silhouette)
Sia $\mathcal{C}$ una partizione con almeno due cluster non vuoti, e sia $x_i$ nel cluster $C$. Se $|C| = 1$, allora $s(i) = 0$. Altrimenti sia
$$ a(i) = \frac{1}{|C| - 1} \sum_{l \in C, \, l \ne i} e_{il} , \qquad b(i) = \min_{C' \ne C} \frac{1}{|C'|} \sum_{l \in C'} e_{il} , $$
con il minimo sugli altri cluster non vuoti, e
$$ s(i) = \frac{b(i) - a(i)}{\max(a(i), b(i))} . $$
Il numero $s(i)$ è la silhouette di $x_i$. La media delle silhouette di tutti i punti è il **coefficiente di silhouette** di $\mathcal{C}$.
:::

::: lean def:kmc-silhouette
:::

Quindi $a(i)$ è la distanza media di $x_i$ dal resto del suo cluster, e $b(i)$ la distanza media dal cluster più vicino tra gli altri. Si ha sempre $-1 \le s(i) \le 1$. Una silhouette vicina a 1 significa che il punto si colloca bene dentro il suo cluster. Un valore vicino a 0 significa che si trova tra due cluster, e un valore negativo significa che in media è più vicino a un altro cluster che al proprio. La silhouette richiede tutte le distanze, quindi costa $O(n^2 p)$ operazioni.

::: algorithm alg:kmc-silhouette (Silhouette)
1. per $i = 1, \dots, n$:
2. | per ogni cluster $C$: $\sigma_C \leftarrow \sum_{l \in C} e_{il}$
3. | sia $C$ il cluster di $x_i$; se $|C| = 1$: $s(i) \leftarrow 0$, e passa al successivo $i$
4. | $a \leftarrow \sigma_C / (|C| - 1)$ e $b \leftarrow \min \{ \sigma_{C'} / |C'| : C' \ne C \text{ non vuoto} \}$
5. | $s(i) \leftarrow (b - a) / \max(a, b)$
6. restituisci $s(1), \dots, s(n)$
:::

La funzione `Silhouette` del pacchetto `cluster` segue queste righe. Alla riga 2 la somma $\sigma_C$ include $e_{ii} = 0$, quindi alla riga 4 si divide per $|C| - 1$.

Una regola sceglie il $k$ con il coefficiente di silhouette più grande. Per i pinguini i coefficienti delle partizioni k-means per $k = 2, \dots, 8$ sono 0.5315, 0.4472, 0.3996, 0.3789, 0.3693, 0.3309 e 0.2855. Quindi la regola sceglie $k = 2$, con gli uccelli Gentoo in un cluster e il resto nell'altro. Per $k = 3$, cinque uccelli hanno una silhouette negativa.

## La statistica gap

Tibshirani, Walther e Hastie confrontano $\log W_k$ con il suo valore su dati senza cluster [@tibshirani2001]. Costruiscono $B$ insiemi di riferimento di $n$ punti ciascuno, uniformi nel parallelepipedo determinato dai valori minimi e massimi di ogni variabile. Sia $W^{*b}_k$ la minima somma dei quadrati entro i cluster dell'insieme di riferimento $b$. La **statistica gap** è
$$ \operatorname{Gap}(k) = \frac{1}{B} \sum_{b=1}^{B} \log W^{*b}_k - \log W_k . $$ {#eq:kmc-gap}
Sia $\mathrm{sd}_k$ la deviazione standard dei $B$ valori $\log W^{*b}_k$, con divisore $B$, e sia $s_k = \mathrm{sd}_k \sqrt{1 + 1/B}$. La regola sceglie il più piccolo $k$ tale che $\operatorname{Gap}(k) \ge \operatorname{Gap}(k + 1) - s_{k+1}$.

Per i pinguini, con $B = 20$, la statistica gap sale da 0.52 a $k = 1$ a 1.36 a $k = 3$ e 1.58 a $k = 5$, poi resta piatto. La regola sceglie $k = 5$. La scelta è fragile. I valori per $k = 5, \dots, 8$ distano tra loro meno di 0.02, circa un errore standard. Con 10 esecuzioni di k-means per ogni adattamento al posto di 20, la regola sceglie 6.

::: figure fig:kmc-elbow {fig=c5-kmc-elbow width=0.95}
Tre modi di scegliere $k$ per i 342 pinguini standardizzati. Nel primo riquadro: la minima somma dei quadrati entro i cluster $W_k$. Nel secondo riquadro: il coefficiente di silhouette, massimo a $k = 2$ (in colore). Nel terzo riquadro: la statistica gap con barre di un errore standard $s_k$, per $B = 20$ insiemi di riferimento uniformi. La regola di Tibshirani, Walther e Hastie sceglie $k = 5$ (in colore).
:::

Quindi le tre regole dicono 2 o 3, 2 e 5 per i pinguini, e le specie dicono 3. Ogni regola misura una proprietà diversa dei cluster.

## Confrontare due partizioni

Quando i punti hanno classi note, possiamo confrontare una partizione con esse. Le etichette sono definite solo a meno di una permutazione, quindi confrontiamo coppie di punti. Due partizioni concordano su una coppia se entrambe la pongono in un unico cluster, oppure entrambe la pongono in due cluster. L'indice di Rand è la frazione delle $\binom{n}{2}$ coppie su cui concordano. È vicino a 1 anche per partizioni casuali in molti cluster, poiché la maggior parte delle coppie è separata in entrambe. Hubert e Arabie lo corressero per tenere conto del caso [@hubert1985].

::: definition def:kmc-ari (Indice di Rand aggiustato)
Siano $\mathcal{U} = \{U_1, \dots, U_r\}$ e $\mathcal{V} = \{V_1, \dots, V_s\}$ partizioni degli stessi $n$ punti, e sia $n_{ab} = |U_a \cap V_b|$, $u_a = |U_a|$ e $v_b = |V_b|$. Sia
$$ I = \sum_{a, b} \binom{n_{ab}}{2} , \qquad R = \sum_{a} \binom{u_a}{2} , \qquad K = \sum_{b} \binom{v_b}{2} , \qquad E = \frac{R K}{\binom{n}{2}} . $$
L'**indice di Rand aggiustato** è
$$ \operatorname{ARI}(\mathcal{U}, \mathcal{V}) = \frac{I - E}{\frac12 (R + K) - E} , $$ {#eq:kmc-ari}
con $\operatorname{ARI} = 1$ quando il denominatore è 0.
:::

::: lean def:kmc-ari
:::

Qui $I$ conta le coppie che stanno insieme in entrambe le partizioni, e $R$ e $K$ contano le coppie che stanno insieme in ciascuna. Permutiamo a caso in modo uniforme i punti di $\mathcal{V}$, mantenendo le dimensioni dei cluster. Una coppia che sta insieme in $\mathcal{U}$ allora sta insieme in $\mathcal{V}$ con probabilità $K / \binom{n}{2}$. Quindi $E$ è il valore atteso di $I$, e il [[expected-value|valore atteso]] dell'indice di Rand aggiustato è 0. Poiché $I \le \min(R, K) \le \frac12 (R + K)$, l'indice è al più 1. È 1 per due partizioni uguali (@exr:kmc-ari-self), e può essere negativo.

::: algorithm alg:kmc-ari (Indice di Rand aggiustato)
1. $n_{ab} \leftarrow |U_a \cap V_b|$ per tutti $a$ e $b$, con un passaggio sui punti
2. $I \leftarrow \sum_{a, b} \binom{n_{ab}}{2}$, $R \leftarrow \sum_a \binom{u_a}{2}$ e $K \leftarrow \sum_b \binom{v_b}{2}$, con $u_a = \sum_b n_{ab}$ e $v_b = \sum_a n_{ab}$
3. $E \leftarrow R K / \binom{n}{2}$
4. se $\frac12 (R + K) = E$: restituisci 1
5. restituisci $(I - E) / \bigl( \frac12 (R + K) - E \bigr)$
:::

La funzione `ARI` del pacchetto `cluster` segue queste righe in $O(n + rs)$ operazioni, con la tabella degli $n_{ab}$ alla riga 1.

## Le specie ritrovate

Con $k = 3$, k-means trova le tre specie di pinguini con al massimo 29 uccelli collocati male, con $\operatorname{ARI} = 0.7928$. Con $k = 2$, l'indice è 0.6551, poiché gli uccelli Adelie e Chinstrap condividono un cluster. Per i fiori di iris, le partizioni in tre cluster hanno indici 0.5638 per collegamento singolo e 0.6423 per collegamento completo. Collegamento medio dà 0.7592, collegamento di Ward 0.7312 e k-means 0.7302.

L'indice misura l'accordo con un dato insieme di classi. Un clustering con un indice basso può comunque trovare una struttura reale che le classi non registrano, come il sesso degli uccelli.

::: check chk:kmc-validity
1. Un punto ha distanza media 2 dagli altri punti del suo cluster e 3 dal cluster più vicino tra gli altri. Trova la sua silhouette.
2. Due partizioni di quattro punti sono $\{1, 2\}, \{3, 4\}$ e $\{1, 3\}, \{2, 4\}$. Trova $I$, $R$, $K$, $E$ e l'indice di Rand aggiustato.
3. Perché la statistica gap costruisce insiemi di riferimento, invece di confrontare $W_k$ con una formula fissa?
:::
