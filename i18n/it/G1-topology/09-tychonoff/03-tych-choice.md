---
title: Altre dimostrazioni e il prezzo della scelta
source: content/G1-topology/09-tychonoff/03-tych-choice.md
source_hash: "4aff6768"
translator: agent
reviewed_by: ""
---

Il teorema di Tychonoff ha diverse dimostrazioni, e ognuna usa l'assioma di scelta. Questa sezione dà una seconda dimostrazione, con le sottobasi, e poi mostra perché nessuna dimostrazione può fare a meno della scelta.

## Il lemma della sottobase di Alexander

Per definizione la compattezza riguarda tutti i ricoprimenti aperti. J. W. Alexander nel 1939 mostrò che bastano i ricoprimenti formati da insiemi di una sottobase [@alexander1939].

::: theorem thm:tych-alexander (Lemma della sottobase di Alexander)
Sia $\mathcal{S}$ una sottobase della topologia di $X$ (@def:tsp-subbasis). Se ogni ricoprimento di $X$ formato da elementi di $\mathcal{S}$ ha un sottoricoprimento finito, allora $X$ è compatto.
:::

La dimostrazione usa il lemma di Zorn (@thm:cho-zorn). Supponi che $X$ non sia compatto. Tra i ricoprimenti aperti di $X$ senza sottoricoprimento finito, il lemma di Zorn ne dà uno massimale, $\mathcal{C}$. Gli elementi di $\mathcal{C}$ che appartengono a $\mathcal{S}$ non possono ricoprire $X$, e un punto lasciato fuori porta a un sottoricoprimento finito di $\mathcal{C}$. L'@exr:tych-alexander-proof chiede i dettagli.

La topologia prodotto ha come sottobase gli insiemi $p_i^{-1}(U)$ con $U$ aperto in $X_i$. Con questa sottobase il lemma dà una seconda dimostrazione del @thm:tych-tychonoff.

::: proof (Seconda dimostrazione del @thm:tych-tychonoff)
Sia $\mathcal{C}$ un ricoprimento di $\prod_i X_i$ formato da insiemi della sottobase. Per ogni $i$, sia $\mathcal{C}_i$ la famiglia degli insiemi aperti $U \subseteq X_i$ tali che $p_i^{-1}(U) \in \mathcal{C}$. Supponi che nessun $\mathcal{C}_i$ ricopra $X_i$. Scegli allora, per ogni $i$, un punto $x_i \in X_i$ che non appartiene a nessun elemento di $\mathcal{C}_i$. Il punto $x = (x_i)$ non appartiene a nessun elemento di $\mathcal{C}$: contraddizione. Quindi qualche $\mathcal{C}_i$ ricopre $X_i$. Poiché $X_i$ è compatto, un numero finito di elementi $U_1, \dots, U_n$ di $\mathcal{C}_i$ ricoprono $X_i$, e allora $p_i^{-1}(U_1), \dots, p_i^{-1}(U_n)$ ricoprono il prodotto. Per il @thm:tych-alexander il prodotto è compatto.
:::

::: lean thm:tych-alexander
:::

Qui l'assioma di scelta entra di nuovo due volte: nel lemma di Zorn e nella scelta dei punti $x_i$.

Una terza dimostrazione usa le reti. Ogni rete ha una sottorete universale (@exr:fil-universal-subnet), e uno spazio è compatto se e solo se ogni sua rete universale converge. L'immagine di una rete universale tramite un'applicazione è universale, quindi la sua proiezione su ogni fattore compatto converge. Per il @lem:tych-projection e la parte 1 del @thm:fil-nets-filters, la rete universale converge nel prodotto. Questa è la dimostrazione con gli ultrafiltri, scritta nel linguaggio delle reti.

## Il teorema di Tychonoff implica l'assioma di scelta

Nel 1950 J. L. Kelley mostrò che il teorema non può essere dimostrato senza l'assioma di scelta [@kelley1950]. Lavoriamo in ZF, gli assiomi di F3 senza l'assioma di scelta.

::: theorem thm:tych-kelley (Teorema di Kelley)
Supponi che ogni prodotto di spazi compatti sia compatto. Allora ogni famiglia $(X_i)_{i \in I}$ di insiemi non vuoti ha una funzione di scelta.
:::

::: proof
Fissa un punto $\infty$ che non appartiene a nessun $X_i$. Sia $Y_i = X_i \cup \{ \infty \}$, e prendi come aperti di $Y_i$ gli insiemi $\emptyset$, $\{ \infty \}$ e quelli con complementare finito. Questi insiemi formano una topologia. Lo spazio $Y_i$ è compatto: in un ricoprimento aperto, un elemento che contiene un punto di $X_i$ ha complementare finito, e un numero finito di altri elementi lo ricopre. L'insieme $X_i$ è chiuso, poiché il suo complementare $\{ \infty \}$ è aperto.

Il prodotto $Y = \prod_i Y_i$ non è vuoto, e per saperlo non servono scelte, poiché contiene il punto con tutte le coordinate uguali a $\infty$. Per ipotesi $Y$ è compatto. Gli insiemi $F_i = p_i^{-1}(X_i)$ sono chiusi in $Y$. Hanno la proprietà dell'intersezione finita: per indici $i_1, \dots, i_n$, scegli $x_k \in X_{i_k}$ per $k = 1, \dots, n$, e per questo basta un numero finito di scelte. Il punto con le coordinate $x_k$ in posizione $i_k$ e $\infty$ altrove appartiene a $F_{i_1} \cap \dots \cap F_{i_n}$. Per il @thm:tcpt-fip l'intersezione di tutti gli $F_i$ non è vuota. Un suo punto $y$ ha $y_i \in X_i$ per ogni $i$, quindi $i \mapsto y_i$ è una funzione di scelta.
:::

La @fig:tych-kelley disegna gli spazi della dimostrazione. Ogni insieme chiuso $F_i$ contiene i punti la cui coordinata $i$ è una scelta effettiva, e la loro intersezione contiene le funzioni di scelta.

::: figure fig:tych-kelley {fig=g1-tych-kelley width=0.85}
Gli spazi di Kelley $Y_i = X_i \cup \{ \infty \}$ per quattro indici, ogni insieme $X_i$ nella propria riga. Il cammino tratteggiato prende punti di $X_1$ e $X_2$ e il punto $\infty$ nelle altre righe: appartiene a $F_1 \cap F_2$. Il cammino pieno prende un punto di ogni $X_i$: appartiene a tutti gli insiemi $F_i$ ed è una funzione di scelta.
:::

Quando $X_i$ è infinito lo spazio $Y_i$ non è di Hausdorff, poiché due aperti che contengono punti di $X_i$ si incontrano sempre. Non è una coincidenza. Il teorema di Tychonoff per i soli spazi compatti di Hausdorff è equivalente, in ZF, al lemma sugli ultrafiltri, e il lemma sugli ultrafiltri non implica l'assioma di scelta. Enunciamo questi due fatti senza dimostrazione. La tabella dà il prezzo di ogni enunciato di questo capitolo.

| Enunciato | Principio necessario, in ZF |
| --- | --- |
| I prodotti finiti di spazi compatti sono compatti | nessuno |
| I prodotti di spazi compatti di Hausdorff sono compatti | il lemma sugli ultrafiltri, a cui è equivalente |
| I prodotti di spazi compatti sono compatti | l'assioma di scelta, a cui è equivalente |
| I prodotti di spazi discreti finiti, come $\{ 0, 1 \}^J$, sono compatti | il lemma sugli ultrafiltri |

::: check chk:tych-choice
1. Nella seconda dimostrazione, dove vengono scelti i punti $x_i$, e perché è necessaria una scelta?
2. Nella dimostrazione di Kelley, perché le scelte dei punti $x_k$ non richiedono l'assioma di scelta?
3. Dimostra che gli insiemi chiusi dello spazio di Kelley $Y_i$ sono $\emptyset$, $Y_i$, $X_i$ e gli insiemi finiti, quindi ogni punto di $Y_i$ è chiuso.
:::
