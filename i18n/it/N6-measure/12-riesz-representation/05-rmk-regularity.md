---
title: La regolarità e l'approssimazione
source: content/N6-measure/12-riesz-representation/05-rmk-regularity.md
source_hash: "ce7dc456"
translator: agent
reviewed_by: ""
---

Su $\mathbb{R}^n$ non è necessario verificare la regolarità di una misura. Un insieme è σ-compatto se è un'unione numerabile di insiemi compatti.

::: theorem thm:rmk-regular (Misure finite sui compatti)
Supponiamo che ogni insieme aperto di $X$ sia σ-compatto e sia $\mu$ una misura di Borel su $X$ con $\mu(K) < \infty$ per ogni compatto $K$. Allora $\mu$ è una misura di Radon ed è internamente regolare su ogni insieme di Borel.
:::

::: proof
Per il punto 4 dell'@ex:rmk-functionals, $\Lambda f = \int f \, d\mu$ è un funzionale positivo su $C_c(X)$. Sia $\nu$ la sua misura di Radon data dal @thm:rmk-riesz.

Per prima cosa, $\mu(U) = \nu(U)$ per ogni aperto $U$. Scriviamo $U$ come unione di compatti $K_1 \subseteq K_2 \subseteq \dots$; l'unione di un numero finito di insiemi compatti è compatta. Per il @thm:rmk-urysohn-lch esistono $f_n$ tali che $K_n \cup \operatorname{supp} f_{n-1} \prec f_n \prec U$, con $\operatorname{supp} f_0 = \varnothing$. Allora $f_n \le f_{n+1}$ e $f_n \to \mathbf{1}_U$ puntualmente, come nella @fig:rmk-regular. Per il teorema della convergenza monotona (@thm:mct-monotone) rispetto a $\mu$ e a $\nu$,
$$ \mu(U) = \lim_n \int f_n \, d\mu = \lim_n \Lambda f_n = \lim_n \int f_n \, d\nu = \nu(U) . $$

Sia ora $E$ un insieme di Borel e $\varepsilon > 0$. Troviamo un aperto $U \supseteq E$ e un chiuso $F \subseteq E$ con $\nu(U \setminus F) < \varepsilon$. Scriviamo $X = \bigcup_j K_j$ con $K_j$ compatti. Poiché $\nu(E \cap K_j) < \infty$, la regolarità esterna dà aperti $U_j \supseteq E \cap K_j$ con $\nu(U_j \setminus (E \cap K_j)) < \varepsilon 2^{-j-1}$. Allora $U = \bigcup_j U_j$ è aperto, $U \supseteq E$ e $\nu(U \setminus E) < \varepsilon/2$. Lo stesso ragionamento applicato a $X \setminus E$ dà un aperto $W \supseteq X \setminus E$ con $\nu(W \cap E) < \varepsilon/2$. Sia $F = X \setminus W$.

Ora $U \setminus F$ è aperto, quindi $\mu(U \setminus F) = \nu(U \setminus F) < \varepsilon$. Questo dà $\mu(U) < \mu(E) + \varepsilon$ e $\mu(F) > \mu(E) - \varepsilon$ quando $\mu(E) < \infty$, e $\mu(F) = \infty$ quando $\mu(E) = \infty$. L'insieme chiuso $F$ è l'unione degli insiemi compatti $F \cap (K_1 \cup \dots \cup K_j)$, quindi le loro misure tendono a $\mu(F)$ per il @thm:salg-continuity. Dunque $\mu$ è esternamente e internamente regolare su $E$.
:::

::: figure fig:rmk-regular {fig=n6-rmk-regular width=0.95}
Funzioni che crescono verso l'indicatrice di $U = (0, 4)$ (colorato). Gli insiemi compatti $L_n = [2^{-n}, 4 - 2^{-n}]$ crescono verso $U$. La funzione $f_n$ vale $1$ su $L_n$ e $0$ fuori da $L_{n+1}$, quindi $L_n \prec f_n \prec U$, e $f_{n+1} = 1$ sul supporto di $f_n$. Sono disegnate per $n = 1, \dots, 4$, con $\int f_n \, dx = 4 - 3 \cdot 2^{-n-1}$.
:::

In $\mathbb{R}^n$ ogni insieme aperto $U \ne \mathbb{R}^n$ è l'unione dei compatti formati dai punti $x \in U$ con $|x| \le k$ e $d(x, \mathbb{R}^n \setminus U) \ge 1/k$. Quindi ogni misura di Borel su $\mathbb{R}^n$ che è finita sugli insiemi compatti è una misura di Radon. Questo vale per la misura di Lebesgue, per le misure di Lebesgue-Stieltjes della @def:omeas-stieltjes e per $\mu(E) = \int_E g \, dm_n$ con $g \ge 0$ integrabile su ogni insieme limitato. Vale anche su ogni sottoinsieme aperto o chiuso di $\mathbb{R}^n$.

## Approssimazione con funzioni continue

::: theorem thm:rmk-cc-dense (Densità delle funzioni continue)
Sia $\mu$ una misura di Radon su $X$ e $1 \le p < \infty$. Allora $C_c(X)$ è denso in $L^p(\mu)$.
:::

::: proof
Una funzione $f \in C_c(X)$ soddisfa $|f|^p \le \lVert f \rVert_X^p \mathbf{1}_{\operatorname{supp} f}$, quindi $f \in L^p(\mu)$. Per la parte 1 del @thm:lsp-dense e la disuguaglianza di Minkowski, basta approssimare $\mathbf{1}_E$ per un insieme di Borel $E$ con $\mu(E) < \infty$. Sia $\varepsilon > 0$. La @prop:rmk-inner-finite dà un compatto $K \subseteq E$ con $\mu(E \setminus K) < \varepsilon$, e la regolarità esterna dà un aperto $U \supseteq E$ con $\mu(U \setminus E) < \varepsilon$. Prendi $g$ con $K \prec g \prec U$. Allora $|g - \mathbf{1}_E| \le \mathbf{1}_{U \setminus K}$, quindi $\lVert g - \mathbf{1}_E \rVert_p^p \le \mu(U \setminus K) < 2 \varepsilon$.
:::

Per $p = \infty$ il teorema non vale (@exr:rmk-cc-not-dense-linf). Una funzione in $L^p$ è vicina, in norma, a una funzione continua. Il teorema di Lusin afferma di più: una funzione misurabile è continua se si elimina un insieme di misura piccola.

::: proposition prop:rmk-lusin (Teorema di Lusin)
Sia $\mu$ una misura di Radon su $X$ e sia $f : X \to \mathbb{R}$ misurabile secondo Borel con $f = 0$ fuori da un insieme di misura finita. Per ogni $\varepsilon > 0$ esiste $g \in C_c(X)$ con $\mu(\{f \ne g\}) < \varepsilon$.
:::

La dimostrazione è nell'@exr:rmk-lusin. Su $[0, 1]$ con la misura di Lebesgue, l'indicatrice dei razionali coincide con $g = 0$ fuori da un insieme di misura nulla, ma non è continua in nessun punto.

::: check chk:rmk-regularity
1. Scrivi $U = (0, 1)$ come unione di insiemi compatti crescenti.
2. Ogni insieme aperto di $\mathbb{R}$ è σ-compatto. Perché $\mu = \sum_{k \ge 1} \delta_{1/k}$ non è una misura di Radon su $\mathbb{R}$?
3. In quale punto cade la dimostrazione del @thm:rmk-cc-dense per $p = \infty$?
:::
