---
title: Spazi completamente regolari
source: content/G1-topology/07-urysohn-tietze/05-ury-completely-regular.md
source_hash: "04841942"
translator: agent
reviewed_by: ""
---

Il lemma di Urysohn separa con una funzione due insiemi chiusi di uno spazio normale. La normalità è una condizione forte e non passa ai sottospazi e ai prodotti, come ha mostrato il Capitolo 6. Una condizione più debole richiede una funzione solo tra un punto e un insieme chiuso. Questa passa ai sottospazi e ai prodotti, ed è la condizione che usano i capitoli successivi.

::: definition def:ury-completely-regular (Spazio completamente regolare)
Uno spazio $X$ di tipo $T_1$ è **completamente regolare** quando per ogni insieme chiuso $F$ e ogni punto $x \notin F$ esiste una funzione continua $f \colon X \to [0, 1]$ tale che $f(x) = 0$ e $f = 1$ su $F$.
:::

::: lean def:ury-completely-regular
:::

Gli spazi completamente regolari si chiamano anche spazi di Tychonoff, dal nome di chi li studiò nel 1930 [@tychonoff1930], e spazi $T_{3\frac12}$, perché stanno tra gli spazi regolari e quelli normali.

::: proposition prop:ury-hierarchy (Spazi completamente regolari)
1. Uno spazio normale è completamente regolare.
2. Uno spazio completamente regolare è regolare.
3. Un sottospazio di uno spazio completamente regolare è completamente regolare, e un prodotto di spazi completamente regolari è completamente regolare.
:::

::: proof
1. In uno spazio $T_1$ l'insieme $\{ x \}$ è chiuso, quindi il @thm:ury-urysohn vale per $\{ x \}$ e $F$.

2. Questo è l'@exr:ury-cr-regular.

3. La proprietà $T_1$ passa ai sottospazi e ai prodotti per la @prop:sax-products. Sia $A$ un sottospazio di $X$, sia $F$ chiuso in $A$ e $x \in A \setminus F$. Allora $F = C \cap A$ con $C$ chiuso in $X$ e $x \notin C$. Una funzione per $x$ e $C$ su $X$, ristretta ad $A$, è una funzione per $x$ e $F$.

Per un prodotto $X = \prod_i X_i$, sia $F$ chiuso e $x \notin F$. L'insieme aperto $X \setminus F$ contiene un aperto della base $\prod_i U_i$ che contiene $x$, con $U_i = X_i$ per $i$ fuori da un insieme finito $K$. Se $K$ è vuoto, allora $F$ è vuoto e $f = 0$ va bene. Altrimenti, per ogni $k \in K$ scegli una funzione continua $f_k \colon X_k \to [0, 1]$ con $f_k(x_k) = 0$ e $f_k = 1$ su $X_k \setminus U_k$, e poni $f(y) = \max_{k \in K} f_k(y_k)$. È continua per l'@exr:tmap-subbasis-order, e $f(x) = 0$. Un punto $y \in F$ non appartiene a $\prod_i U_i$, quindi $y_k \notin U_k$ per qualche $k \in K$, e $f(y) = 1$.
:::

::: lean prop:ury-hierarchy
:::

Quindi un sottospazio di uno spazio normale è completamente regolare, anche quando non è normale. Tutte e quattro le inclusioni della @fig:ury-hierarchy sono strette.

- La retta di Sorgenfrey $\mathbb{R}_{\ell}$ è normale, quindi il suo quadrato $\mathbb{R}_{\ell}^2$ è completamente regolare per la parte 3. Non è normale per la @prop:sax-sorgenfrey-plane. L'@exr:ury-sorgenfrey-cr dà una dimostrazione diretta che $\mathbb{R}_{\ell}$ è completamente regolare.
- Il piano di Moore è completamente regolare, per l'@exr:ury-moore-cr, e non è normale per la @prop:sax-moore-plane.
- Esistono spazi regolari che non sono completamente regolari. Hewitt diede nel 1946 uno spazio regolare con più di un punto sul quale ogni funzione continua a valori in $\mathbb{R}$ è costante [@hewitt1946]. Uno spazio così ha troppo poche funzioni per separare i suoi punti dai suoi insiemi chiusi. La costruzione è lunga e non la riportiamo.

::: figure fig:ury-hierarchy {fig=g1-ury-hierarchy width=0.85}
Le classi di spazi come riquadri uno dentro l'altro, dagli spazi di Hausdorff all'esterno agli spazi metrizzabili all'interno. Ogni strato contiene esempi della classe esterna che non appartengono alla classe interna. Dall'esterno verso l'interno sono $\mathbb{R}$ con la topologia $K$ dell'@ex:sax-k-line, lo spazio di Hewitt, il piano di Sorgenfrey e il piano di Moore, lo spazio $[0, \omega_1)$ e la retta di Sorgenfrey, e la retta $\mathbb{R}$.
:::

Gli spazi completamente regolari hanno una descrizione che non parla di funzioni. Un cubo $[0, 1]^J$, il prodotto di copie di $[0, 1]$ indicizzate da un insieme $J$, è completamente regolare per la @prop:ury-hierarchy, e lo è anche ogni suo sottospazio. Vale anche il viceversa.

::: theorem thm:ury-cube-embedding (Immersione in un cubo)
Uno spazio $X$ è completamente regolare se e solo se è omeomorfo a un sottospazio di un cubo $[0, 1]^J$, per qualche insieme $J$.
:::

Per il verso più difficile, sia $J$ l'insieme di tutte le funzioni continue $f \colon X \to [0, 1]$ e manda $X$ in $[0, 1]^J$ con $e(x) = (f(x))_{f \in J}$. L'applicazione $e$ è continua per il @thm:spq-product-universal, poiché ogni coordinata è continua. La completa regolarità rende $e$ iniettiva, e anche un'immersione. L'@exr:ury-cube-proof chiede i dettagli.

Il Capitolo 9 dimostra che $[0, 1]^J$ è compatto. Allora il teorema dice che gli spazi completamente regolari sono i sottospazi degli spazi compatti di Hausdorff. Il Capitolo 10 usa la stessa applicazione con una famiglia numerabile di funzioni e il cubo $[0, 1]^{\mathbb{N}}$, il cubo di Hilbert, che è uno spazio metrico. Questa è l'idea del teorema di metrizzazione di Urysohn.

::: check chk:ury-completely-regular
1. Perché la parte 1 della @prop:ury-hierarchy richiede la proprietà $T_1$?
2. $\mathbb{R}$ con la topologia $K$ dell'@ex:sax-k-line è completamente regolare?
3. Nell'applicazione $e$ del @thm:ury-cube-embedding, quale coordinata di $e(x)$ differisce da quella di $e(y)$ quando $x \ne y$?
:::
