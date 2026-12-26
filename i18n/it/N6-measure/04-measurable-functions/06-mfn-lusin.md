---
title: Il teorema di Lusin
source: content/N6-measure/04-measurable-functions/06-mfn-lusin.md
source_hash: "6c295d9b"
translator: agent
reviewed_by: ""
---

Una funzione misurabile può essere discontinua in ogni punto. Il teorema di Lusin dice che è comunque continua su un insieme chiuso il cui complementare ha misura piccola. Dopo il teorema di Egorov è il secondo risultato secondo cui le funzioni misurabili sono quasi buone.

## Un caso svolto

La funzione di Dirichlet $\mathbf{1}_{\mathbb{Q}}$ è discontinua in ogni punto di $\mathbb{R}$. Elenca i razionali come $q_1, q_2, \dots$, fissa $\varepsilon > 0$ e poni $U = \bigcup_k (q_k - \varepsilon 2^{-k-1}, q_k + \varepsilon 2^{-k-1})$. Questo insieme aperto contiene $\mathbb{Q}$, e $m(U) \le \sum_k \varepsilon 2^{-k} = \varepsilon$. L'insieme $F = \mathbb{R} \setminus U$ è chiuso e non contiene alcun razionale, quindi $\mathbf{1}_{\mathbb{Q}} = 0$ su $F$. La restrizione di $\mathbf{1}_{\mathbb{Q}}$ a $F$ è la costante $0$, una funzione continua su $F$.

La restrizione è continua come funzione su $F$. Questo non rende $\mathbf{1}_{\mathbb{Q}}$ continua nei punti di $F$, poiché in ogni intorno di un punto di $F$ ci sono razionali in $U$.

La @fig:mfn-lusin illustra il teorema per una funzione con due salti. Togli piccoli intervalli aperti attorno ai salti. Sull'insieme chiuso che resta, la funzione è continua, e una funzione continua su tutto $[0, 1]$ vi coincide con $f$.

::: figure fig:mfn-lusin {fig=n6-mfn-lusin width=0.8}
La funzione a gradini $f = \frac12 \mathbf{1}_{[1/3, 2/3)} + \mathbf{1}_{[2/3, 1]}$ su $[0, 1]$ con piccoli intervalli aperti di lunghezza $0.06$ attorno ai suoi salti (in ombra). Sull'insieme chiuso $F$ che resta, $f$ è continua (tratto spesso). La funzione tratteggiata $g$ è continua su $[0, 1]$, coincide con $f$ su $F$ ed è lineare nei due intervalli rimossi.
:::

## Il teorema

::: theorem thm:mfn-lusin (Lusin)
Sia $f : \mathbb{R} \to \mathbb{R}$ una funzione misurabile secondo Lebesgue e sia $\varepsilon > 0$. Esiste un insieme chiuso $F \subseteq \mathbb{R}$ con $m(\mathbb{R} \setminus F) < \varepsilon$ tale che la restrizione di $f$ a $F$ è continua. Esiste inoltre una funzione continua $g : \mathbb{R} \to \mathbb{R}$ con $g = f$ su $F$.
:::

::: proof
Passo 1: funzioni semplici. Sia $f = \sum_{i=1}^k a_i \mathbf{1}_{A_i}$ in forma standard. Per l'enunciato 4 del @thm:omeas-regularity esistono insiemi chiusi $F_i \subseteq A_i$ con $m(A_i \setminus F_i) < \varepsilon / k$. Poni $F = F_1 \cup \dots \cup F_k$, un insieme chiuso. Il suo complementare è l'unione degli insiemi $A_i \setminus F_i$, quindi $m(\mathbb{R} \setminus F) < \varepsilon$. Gli insiemi $F_i$ sono disgiunti e chiusi. Ciascun $F_i$ è quindi aperto in $F$, poiché il suo complementare in $F$ è l'insieme chiuso $\bigcup_{j \ne i} F_j$. La funzione $f$ è costante su ogni $F_i$, quindi $f$ è continua su $F$.

Passo 2: la restrizione. Poni $h = \arctan \circ f$, una funzione misurabile a valori in $(-\frac{\pi}{2}, \frac{\pi}{2})$. Applica il @thm:mfn-simple-approx a $h + \frac{\pi}{2}$, che è limitata da $\pi$. Si ottengono funzioni semplici $\psi_n$ con $\psi_n \to h$ uniformemente su $\mathbb{R}$. Per il passo 1 esistono insiemi chiusi $G_n$ con $m(\mathbb{R} \setminus G_n) < \varepsilon 2^{-n}$ su cui $\psi_n$ è continua. Poni $F = \bigcap_n G_n$, un insieme chiuso con $m(\mathbb{R} \setminus F) < \sum_n \varepsilon 2^{-n} = \varepsilon$. Su $F$ ogni $\psi_n$ è continua, e $\psi_n \to h$ uniformemente. Un limite uniforme di funzioni continue è continuo, quindi $h$ è continua su $F$, e quindi lo è anche $f = \tan \circ h$.

Passo 3: l'estensione. La retta reale è uno spazio metrico, quindi è normale, e $F$ è chiuso. Per il @thm:ury-tietze-unbounded la funzione continua $f|_F$ ammette un'estensione continua $g : \mathbb{R} \to \mathbb{R}$.
:::

Su $\mathbb{R}$ il passo 3 non richiede un teorema generale. Il complementare di $F$ è un'unione numerabile di intervalli aperti disgiunti, e si possono collegare i valori di $f$ agli estremi di ogni intervallo limitato con un segmento, come nella @fig:mfn-lusin. Su un intervallo non limitato si usa una costante. La stessa dimostrazione funziona su $\mathbb{R}^n$, poiché anche lì la misura di Lebesgue ha la proprietà di regolarità del @thm:omeas-regularity.

Il teorema di Lusin insieme al teorema di Egorov dà i tre principi enunciati da J. E. Littlewood: ogni insieme misurabile è quasi un'unione finita di intervalli (Capitolo 3), ogni funzione misurabile è quasi continua e ogni successione convergente di funzioni misurabili è quasi uniformemente convergente.

::: check chk:mfn-lusin
1. Poni $f = \mathbf{1}_{[0, 1]}$ su $\mathbb{R}$. Trova un insieme chiuso $F$ con $m(\mathbb{R} \setminus F) < 0.01$ su cui $f$ è continua, e una funzione continua $g$ con $g = f$ su $F$.
2. Nel teorema si può chiedere $m(\mathbb{R} \setminus F) = 0$? Considera $f = \mathbf{1}_{[0, \infty)}$.
:::
