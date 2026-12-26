---
title: Esercizi
source: content/G1-topology/11-complete-baire/exercises.md
source_hash: "b1de3df1"
translator: agent
reviewed_by: ""
---

::: exercise exr:cplt-which-gdelta {level=1}
Quali di questi sottoinsiemi di $\mathbb{R}$ sono insiemi $G_\delta$? Quali sono completamente metrizzabili?

1. $[0, 1)$.
2. $\mathbb{Z}$.
3. $\{ 1/n : n \ge 1 \}$.
4. $\mathbb{Q} \cap [0, 1]$.
:::

::: exercise exr:cplt-sqrt2 {level=1}
Trova i primi tre quozienti parziali di $\sqrt{2} - 1$ e il punto $x \in \mathcal{N}$ tale che $\Phi(x) = \sqrt{2} - 1$ nel @thm:cplt-nn-irrationals.
:::

::: exercise exr:cplt-discrete-uniformity {level=1}
Sia $X$ un insieme con la struttura uniforme formata da tutti gli insiemi che contengono $\Delta_X$. Quali filtri su $X$ sono filtri di Cauchy? $X$ è completo?
:::

::: exercise exr:cplt-interval-metric {level=2}
Sia $U = (0, 1)$ in $\mathbb{R}$. Scrivi la metrica $\rho$ del @thm:cplt-open-subset e calcola $\rho(2^{-n}, 2^{-n - 1})$. Dimostra che la successione $2^{-n}$ non è una successione di Cauchy rispetto a $\rho$.
:::

::: exercise exr:cplt-closed-polish {level=2}
Dimostra che un insieme chiuso e un insieme aperto di uno spazio polacco sono polacchi. Dimostra che uno spazio polacco non vuoto senza punti isolati non è numerabile.
:::

::: exercise exr:cplt-product-polish {level=2}
Siano $X_1, X_2, \dots$ spazi polacchi. Dimostra che la metrica $D$ del @thm:metz-countable-product è completa quando ogni $d_n$ è completa, e che $\prod_n X_n$ è polacco.
:::

::: exercise exr:cplt-open-baire {level=2}
Dimostra che un sottospazio aperto di uno spazio di Baire è uno spazio di Baire. Un sottospazio chiuso di uno spazio di Baire è sempre uno spazio di Baire? Considera $\mathbb{Q} \times \{ 0 \}$ nello spazio $(\mathbb{Q} \times \{ 0 \}) \cup (\mathbb{R} \times (0, 1))$, sottospazio di $\mathbb{R}^2$.
:::

::: exercise exr:cplt-lean {level=2 lean=true}
In Lean con Mathlib, dimostra che in uno spazio di Baire un'intersezione numerabile di insiemi aperti densi è densa, e che un sottoinsieme $G_\delta$ di uno spazio polacco è polacco. Stampa gli assiomi usati dalle dimostrazioni.
:::

::: lean exr:cplt-lean
:::

::: exercise exr:cplt-uniform-topology {level=3}
Sia $X$ uno spazio uniforme. Chiama $N$ un intorno di $x$ quando $U[x] \subseteq N$ per un intorno uniforme $U$.

1. Dimostra che gli insiemi $O$ che sono intorni di ognuno dei loro punti formano una topologia.
2. Dimostra che per ogni intorno uniforme $U$ il punto $x$ appartiene all'interno di $U[x]$. (Prendi $V$ con $V \circ V \subseteq U$.)
3. Concludi che gli intorni di $x$ in questa topologia sono gli insiemi definiti all'inizio.
:::

::: exercise exr:cplt-nn-sigma-compact {level=3}
1. Dimostra che un insieme $K \subseteq \mathcal{N}$ è compatto se e solo se è chiuso ed esiste un $b \in \mathcal{N}$ tale che $x_n \le b_n$ per ogni $x \in K$ e ogni $n$.
2. Dimostra che $\mathcal{N}$ non è unione numerabile di insiemi compatti. (Dimostra che un insieme compatto ha interno vuoto, e usa il @cor:cplt-baire.)
:::

::: exercise exr:cplt-irrationals-nn {level=3}
Dimostra che $\mathbb{P}$ è omeomorfo a $\mathbb{Z} \times (\mathbb{P} \cap (0, 1))$ e a $\mathcal{N}$. Suggerimento: $x \mapsto (\lfloor x \rfloor, x - \lfloor x \rfloor)$.
:::

::: exercise exr:cplt-cantor-nn {level=3}
Sia $C = \{ 0, 1 \}^{\mathbb{N}}$ e sia $C_\infty$ il suo sottoinsieme delle successioni con infinite componenti uguali a $1$. Dimostra che $C_\infty$ è un insieme $G_\delta$ di $C$ e che l'applicazione che manda $x \in \mathcal{N}$ nella successione $0^{x_0} 1 \, 0^{x_1} 1 \, 0^{x_2} 1 \dots$ è un omeomorfismo da $\mathcal{N}$ su $C_\infty$. Qui $0^k$ indica un blocco di $k$ zeri.
:::

::: exercise exr:cplt-alexandroff-paper {level=4 source=alexandroff1924cr}
La nota di Aleksandrov del 1924 dimostra il @thm:cplt-alexandrov per gli spazi separabili, e l'articolo di Hausdorff dello stesso anno toglie questa condizione [@hausdorff1924]. Enuncia il risultato della nota con le parole di questo capitolo. La dimostrazione del @thm:cplt-alexandrov usa la separabilità? Dimostra che il risultato non vale per gli insiemi $F_\sigma$: trova un sottoinsieme $F_\sigma$ di uno spazio polacco che non è completamente metrizzabile.
:::

::: exercise exr:cplt-weil-paper {level=4 source=weil1937}
Il libro di Weil dimostra per gli spazi uniformi risultati che autori precedenti avevano dimostrato solo con una metrica. Dimostrane due. Un sottoinsieme chiuso di uno spazio uniforme completo è completo. Un sottoinsieme completo di uno spazio uniforme la cui topologia è di Hausdorff è chiuso.
:::

::: exercise exr:cplt-baire-thesis {level=4 source=baire1899}
La tesi di Baire mostra che un limite puntuale di funzioni continue su un intervallo è continuo nei punti di un insieme denso. Dimostra questa affermazione per uno spazio di Baire $X$. Siano $f_n \colon X \to \mathbb{R}$ continue con $f_n(x) \to f(x)$ per ogni $x$.

1. Per $\varepsilon > 0$ e $N$, dimostra che $F_N = \{ x : |f_m(x) - f_n(x)| \le \varepsilon \text{ per ogni } m, n \ge N \}$ è chiuso e che gli insiemi $F_N$ ricoprono $X$.
2. Dimostra che l'unione $O_\varepsilon$ delle parti interne degli insiemi $F_N$ è un aperto denso, e che ogni punto di $O_\varepsilon$ ha un intorno su cui $f$ varia al massimo di $3 \varepsilon$.
3. Concludi che $f$ è continua in ogni punto di $\bigcap_k O_{1/k}$.
:::
