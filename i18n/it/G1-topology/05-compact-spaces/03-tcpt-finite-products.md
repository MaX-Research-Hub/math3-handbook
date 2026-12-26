---
title: Prodotti finiti
source: content/G1-topology/05-compact-spaces/03-tcpt-finite-products.md
source_hash: "4d9b0889"
translator: agent
reviewed_by: ""
---

N3 dimostra con le successioni che un prodotto di due spazi metrici compatti è compatto (@prop:cpt-product-two). In uno spazio topologico usiamo i ricoprimenti, e lo strumento è il lemma del tubo. In un prodotto $X \times Y$, un tubo attorno alla fetta $\{ x \} \times Y$ è un insieme $W \times Y$ con $W$ aperto in $X$ e $x \in W$.

::: theorem thm:tcpt-tube (Lemma del tubo)
Sia $X$ uno spazio topologico, sia $Y$ compatto e sia $x \in X$. Allora ogni insieme aperto $N$ di $X \times Y$ che contiene la fetta $\{ x \} \times Y$ contiene un tubo $W \times Y$ attorno alla fetta.
:::

::: lean thm:tcpt-tube
:::

L'idea della dimostrazione è nella @fig:tcpt-tube: ricopri la fetta con un numero finito di aperti della base contenuti in $N$, e prendi $W$ come intersezione delle loro prime componenti. L'@exr:tcpt-tube-proof chiede i dettagli.

::: figure fig:tcpt-tube {fig=g1-tcpt-tube width=0.85}
A sinistra: un insieme aperto $N$ di $X \times Y$ attorno alla fetta $\{ x \} \times Y$, con un numero finito di rettangoli $U_i \times V_i$ contenuti in $N$ che ricoprono la fetta. L'intersezione $W$ degli insiemi $U_i$ dà il tubo $W \times Y$. A destra: l'insieme aperto $\{ (x, y) : |x y| < 1 \}$ di $\mathbb{R} \times \mathbb{R}$ contiene la fetta $\{ 0 \} \times \mathbb{R}$ ma nessun tubo attorno a questa fetta.
:::

La parte destra della figura mostra che il lemma richiede $Y$ compatto. Ogni tubo $(-\varepsilon, \varepsilon) \times \mathbb{R}$ contiene il punto $(\varepsilon/2, 2/\varepsilon)$, dove $|x y| = 1$.

::: theorem thm:tcpt-finite-product (Prodotti finiti)
Un prodotto di un numero finito di spazi compatti è compatto.
:::

::: proof
Basta trattare due spazi $X$ e $Y$, per induzione. Sia $\mathcal{U}$ un ricoprimento aperto di $X \times Y$. Per ogni $x \in X$ la fetta $\{ x \} \times Y$ è omeomorfa a $Y$, quindi è compatta, e un numero finito di insiemi di $\mathcal{U}$ la ricopre. Sia $N_x$ la loro unione. Per il @thm:tcpt-tube, $N_x$ contiene un tubo $W_x \times Y$. Gli insiemi aperti $W_x$ ricoprono $X$, quindi un numero finito di questi, $W_{x_1}, \dots, W_{x_m}$, ricopre $X$. Allora i tubi $W_{x_j} \times Y$ ricoprono $X \times Y$. Un numero finito di insiemi di $\mathcal{U}$ ricopre ogni tubo, quindi un numero finito di insiemi di $\mathcal{U}$ ricopre $X \times Y$.
:::

::: lean thm:tcpt-finite-product
:::

Con questo teorema otteniamo di nuovo il teorema di Heine-Borel. Un rettangolo $[a_1, b_1] \times \dots \times [a_n, b_n]$ è compatto come prodotto di intervalli compatti. Un sottoinsieme chiuso e limitato di $\mathbb{R}^n$ è contenuto in un rettangolo di questo tipo, quindi è compatto per il @thm:tcpt-closed-subset. Viceversa, un sottoinsieme compatto di $\mathbb{R}^n$ è chiuso per il @thm:tcpt-compact-closed, ed è limitato, poiché le palle aperte di raggio $k$ centrate in $0$ lo ricoprono.

Vale anche il viceversa. Se $X \times Y$ è compatto e non vuoto, allora $X$ e $Y$ sono compatti, come immagini delle proiezioni (@thm:tcpt-image). Il Capitolo 9 dimostra che ogni prodotto di spazi compatti è compatto, con un numero qualsiasi di fattori. Il lemma del tubo non lo dà, poiché aggiunge un fattore alla volta.

::: check chk:tcpt-products
1. Dimostra che il toro $S^1 \times S^1$ e il cilindro $S^1 \times [0, 1]$ sono compatti.
2. Lo spazio $[0, 1] \times \mathbb{R}$ è compatto? E l'insieme $\{ (x, y) : x^2 + y^4 \le 1 \}$ del piano?
3. Sia $X$ compatto. Dimostra che la proiezione $X \times Y \to Y$ è un'applicazione chiusa. (Usa il lemma del tubo sul complementare di un insieme chiuso.)
:::
