---
title: Esercizi
source: content/G1-topology/09-tychonoff/exercises.md
source_hash: "b692b7ff"
translator: agent
reviewed_by: ""
---

::: exercise exr:tych-basic-open {level=1}
In $[0, 1]^{\mathbb{N}}$ con la topologia prodotto, quali di questi insiemi sono aperti?

1. $\{ x : x_0 < \tfrac12 \text{ e } x_3 > \tfrac13 \}$.
2. $\{ x : x_n < \tfrac12 \text{ per ogni } n \}$.
3. $\{ x : x_n > 0 \text{ per qualche } n \}$.
:::

::: exercise exr:tych-no-subcover {level=1}
Trova un ricoprimento aperto di $\mathbb{R}^{\mathbb{N}}$ senza sottoricoprimento finito. Quale fattore è responsabile?
:::

::: exercise exr:tych-cantor-words {level=1}
In $\{ 0, 1 \}^{\mathbb{N}}$, quanti sono gli aperti della base che fissano le coordinate $a_0, a_1, a_2, a_3$ e nessun'altra? Dimostra che ognuno è anche chiuso. Trova l'immagine tramite l'applicazione $h$ del @thm:tych-cantor-cube dell'insieme con $a_0 = 0$, $a_1 = 1$, $a_2 = 1$ e $a_3 = 0$.
:::

::: exercise exr:tych-factors-compact {level=2}
Sia $\prod_i X_i$ un prodotto compatto di spazi non vuoti. Dimostra che ogni $X_i$ è compatto. Dove nella tua dimostrazione usi che il prodotto non è vuoto?
:::

::: exercise exr:tych-cantor-set {level=2}
Completa la dimostrazione del @thm:tych-cantor-cube. Dimostra che $h$ è continua e che è una biiezione sull'insieme di Cantor $C$.
:::

::: exercise exr:tych-decreasing {level=2}
Dimostra che l'insieme delle successioni decrescenti, $\{ x \in [0, 1]^{\mathbb{N}} : x_n \ge x_{n + 1} \text{ per ogni } n \}$, è compatto.
:::

::: exercise exr:tych-pointwise {level=2}
Una rete in un prodotto converge esattamente quando converge ogni rete delle coordinate, per la parte 1 del @thm:fil-nets-filters e il @lem:tych-projection. Quindi la convergenza in $[0, 1]^{[0, 1]}$ è la convergenza puntuale delle funzioni. Sia $f_n(x) = x^n$. Trova il limite di $(f_n)$ in $[0, 1]^{[0, 1]}$ e dimostra che lì l'insieme delle funzioni continue non è chiuso.
:::

::: exercise exr:tych-hausdorff-needed {level=2}
Trova due applicazioni continue da $[0, 1]$ allo spazio di Sierpiński $\{ 0, 1 \}$, con gli insiemi aperti $\varnothing$, $\{ 1 \}$ e $\{ 0, 1 \}$, che coincidono su un insieme denso ma non sono uguali. Quale passo della dimostrazione del @thm:tych-stone-cech richiede la proprietà di Hausdorff?
:::

::: exercise exr:tych-lean {level=2 lean=true}
In Lean con Mathlib, enuncia e dimostra il teorema di Tychonoff per un prodotto di sottoinsiemi compatti: se $s_i \subseteq X_i$ è compatto per ogni $i$, allora l'insieme $\prod_i s_i$ è compatto. Poi dimostra che il prodotto di spazi compatti è uno spazio compatto, e stampa gli assiomi che la dimostrazione usa.
:::

::: lean exr:tych-lean
:::

::: exercise exr:tych-alexander-proof {level=3}
Dimostra il @thm:tych-alexander. Supponi che $X$ non sia compatto.

1. Usa il lemma di Zorn per trovare un ricoprimento aperto massimale $\mathcal{C}$ senza sottoricoprimento finito.
2. Dimostra che $\mathcal{C} \cap \mathcal{S}$ non ricopre $X$. Se lo ricoprisse, avrebbe un sottoricoprimento finito.
3. Prendi $x$ fuori da tutti gli elementi di $\mathcal{C} \cap \mathcal{S}$, e $U \in \mathcal{C}$ con $x \in U$. Scegli $S_1, \dots, S_n \in \mathcal{S}$ con $x \in S_1 \cap \dots \cap S_n \subseteq U$. Usa la massimalità per arrivare a una contraddizione.
:::

::: exercise exr:tych-beta-n-extension {level=3}
Dimostra che l'applicazione $\bar{f}$ nella parte 3 del @thm:tych-beta-n è continua. Usa un intorno chiuso $W$ di $\bar{f}(\mathcal{U})$ dentro un dato insieme aperto (@prop:sax-regular-nbhd), e l'aperto della base $\hat{A}$ con $A = f^{-1}(W)$.
:::

::: exercise exr:tych-linear-extension {level=3}
Dimostra di nuovo il @thm:cho-szpilrajn usando la compattezza: ogni ordine parziale $\le$ su un insieme $P$ si estende a un ordine lineare. Lavora in $\{ 0, 1 \}^{P \times P}$ e usa il fatto che ogni ordine parziale su un insieme finito ha un'estensione lineare.
:::

::: exercise exr:tych-not-sequential {level=3}
Sia $X = \{ 0, 1 \}^{\mathcal{P}(\mathbb{N})}$, e sia $f_n \in X$ la funzione con $f_n(A) = 1$ quando $n \in A$ e $f_n(A) = 0$ altrimenti. Dimostra che nessuna sottosuccessione di $(f_n)$ converge. Quindi $X$ è compatto ma non sequenzialmente compatto.
:::

::: exercise exr:tych-bounded-sequences {level=3}
Dimostra che ogni funzione continua $\beta \mathbb{N} \to \mathbb{R}$ è limitata e che la sua restrizione a $\mathbb{N}$ è una successione limitata. Dimostra che questo dà una biiezione tra le funzioni continue $\beta \mathbb{N} \to \mathbb{R}$ e le successioni limitate di numeri reali.
:::

::: exercise exr:tych-tychonoff-papers {level=4 source=tychonoff1935}
Leggi l'articolo di Tychonoff del 1935. Trova il punto in cui enuncia il teorema per prodotti di spazi compatti qualsiasi e riformulalo con le parole di questo capitolo. Poi indica quale spazio di funzioni studia l'articolo e perché è compatto.
:::

::: exercise exr:tych-kelley-note {level=4 source=kelley1950}
Leggi la nota di Kelley. Confronta la sua topologia sugli insiemi $X_i \cup \{ \infty \}$ con quella nella dimostrazione del @thm:tych-kelley, e verifica che la sua dimostrazione vale con tutte e due.
:::

::: exercise exr:tych-cech {level=4 source=cech1937}
Čech costruisce $\beta X$ come chiusura in un cubo, come nella dimostrazione del @thm:tych-stone-cech. Leggi la prima parte del suo articolo. Poi dimostra che quando $X$ è localmente compatto e uno spazio di Hausdorff, l'immagine di $X$ è aperta in $\beta X$.
:::
