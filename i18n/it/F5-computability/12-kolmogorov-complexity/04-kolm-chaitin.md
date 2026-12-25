---
title: Il teorema di incompletezza di Chaitin
source: content/F5-computability/12-kolmogorov-complexity/04-kolm-chaitin.md
source_hash: "c710ccc2"
translator: agent
reviewed_by: ""
---

La ricerca del @thm:kolm-uncomputable può esaminare le dimostrazioni invece dei valori di $g$. Allora mostra che una teoria può dimostrare $C(x) > L$ solo per $L$ piccolo.

## Complessità in aritmetica

L'insieme $\{ (n, L) : C(\mathrm{str}(n)) \le L \}$ è r.e. per la @prop:kolm-from-above. Per il @thm:ginc-ce-sigma-one una formula $\Sigma_1$ $\eta(u, v)$ di $\mathcal{L}_A$ lo definisce in $\mathfrak{N}$. Fissiamo $\eta$ e leggiamo l'enunciato $\neg \eta(\bar{n}, \bar{L})$ come «$C(x) > L$» per $x = \mathrm{str}(n)$. È vero esattamente quando $C(x) > L$.

::: theorem thm:kolm-chaitin (Teorema di incompletezza di Chaitin) {lean="none: Mathlib has no proof system for first order logic"}
Sia $T \supseteq \mathsf{Q}$ una teoria coerente in $\mathcal{L}_A$ con un insieme r.e. di assiomi. Esiste un numero $L_T$ tale che $T$ non dimostra nessun enunciato $\neg \eta(\bar{n}, \bar{L})$ con $L \ge L_T$. Eppure $C(x) > L_T$ per tutti gli $x$ tranne un numero finito di stringhe.
:::

::: proof
Per prima cosa, ogni teorema $\neg \eta(\bar{n}, \bar{L})$ di $T$ è vero. Se fosse falso, $\eta(\bar{n}, \bar{L})$ sarebbe un enunciato $\Sigma_1$ vero, quindi $\mathsf{Q}$ la dimostrerebbe (@thm:ginc-sigma-one-complete), e così anche $T$. Allora $T$ sarebbe incoerente.

I teoremi di $T$ formano un insieme r.e. (@thm:cenum-theories). Sia $M_T$ la macchina che su $p$ pone $L = \mathrm{num}(p)$, elenca i teoremi di $T$ e si ferma al primo teorema $\neg \eta(\bar{n}, \bar{m})$ con $m \ge L$. Stampa $\mathrm{str}(n)$. Sia $c_T = c_{M_T}$ la costante del @thm:kolm-invariance, e sia $L_T$ il più piccolo $L$ tale che $L \ge \log_2(L + 1) + c_T$.

Supponiamo che $T$ dimostri qualche $\neg \eta(\bar{n}, \bar{m})$ con $m \ge L_T$. Allora $M_T$ si ferma su $\mathrm{str}(L_T)$ e stampa una stringa $x$ per cui $T$ dimostra $C(x) > m'$ con $m' \ge L_T$. Per il primo capoverso $C(x) > m' \ge L_T$. Ma
$$ C(x) \le C_{M_T}(x) + c_T \le |\mathrm{str}(L_T)| + c_T \le \log_2(L_T + 1) + c_T \le L_T , $$
una contraddizione. Infine, al massimo $2^{L_T + 1} - 1$ stringhe hanno $C(x) \le L_T$, poiché ciascuna ha una descrizione di lunghezza al massimo $L_T$.
:::

La @fig:kolm-chaitin illustra il teorema. Per ogni lunghezza $n$ i valori $C(x)$ stanno sulla retta $n + c$ o al di sotto, e più della metà di essi vale almeno $n - 1$ (@thm:kolm-incompressible con $c = 1$). I teoremi di $T$ su $C$ stanno tutti sotto la retta $L_T$, mentre i valori di $C$ continuano a salire.

::: figure fig:kolm-chaitin {fig=f5-kolm-chaitin width=0.9}
I valori di $C(x)$ in funzione di $n = |x|$. Giacciono sulla retta $n + c$ o al di sotto, e più della metà delle stringhe di ogni lunghezza sta sulla retta $n - 1$ o sopra. Una teoria coerente r.e. $T \supseteq \mathsf{Q}$ dimostra «$C(x) > L$» solo sotto la retta $L_T$. Al di sopra di essa ogni enunciato vero «$C(x) > L_T$» è indimostrabile in $T$.
:::

## Due tipi di incompletezza

Il teorema di Kleene (@thm:ginc-undecidable) mostra che ogni tale $T$ lascia qualche enunciato indeciso. Il teorema di Chaitin dà un'intera famiglia [@chaitin1974]: gli enunciati $\Pi_1$ veri «$C(x) > L_T$», uno per ogni $x$ tranne un numero finito, sono tutti indimostrabili. Quindi $T$ non dimostra di nessuna stringa di lunghezza $L_T + 1$ o maggiore che è incomprimibile.

La dimostrazione di Kleene nel Capitolo 9 parte dagli insiemi ricorsivamente inseparabili del Capitolo 8 (@thm:cenum-inseparable), quella di Chaitin dal paradosso di Berry. Non si dovrebbe leggere $L_T$ come l'informazione esatta negli assiomi di $T$. Dipende da $U$, da $\eta$ e dal programma che elenca i teoremi.

::: check chk:kolm-chaitin
1. Dove la dimostrazione usa che $T$ contiene $\mathsf{Q}$?
2. Può $T$ dimostrare $C(x) > 3$ per un certo $x$, se $L_T > 3$?
3. $M_T$ cerca una stringa di cui $T$ dimostra che ha complessità superiore a $L_T$. Perché questo non rende $T$ incoerente?
:::
