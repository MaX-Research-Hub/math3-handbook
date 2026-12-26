---
title: Soluzioni
source: content/G1-topology/09-tychonoff/solutions.md
source_hash: "bf9094bb"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:tych-statement
1. Non con la topologia prodotto: ogni aperto della base che contiene un punto lascia libera qualche coordinata $n$, quindi contiene un punto con $x_n = 0$, che sta fuori da $\prod_n (0, 1)$. Con la topologia box sì, perché è una box.
2. Scrivere $[0, 1]^{\mathbb{N}} = [0, 1] \times Y$ richiede che $Y$ sia compatto, e $Y$ è a sua volta un prodotto di una quantità numerabile di intervalli. Quindi il passo usa l'enunciato che dovrebbe dimostrare.
3. No. Un aperto della base non vuoto fissa solo un numero finito di coordinate, quindi contiene infiniti punti, e nessun insieme fatto di un solo punto è aperto.
:::

::: answer chk:tych-proof
1. Nel viceversa: l'aperto della base $B$ è l'intersezione degli $n$ insiemi $p_{i_k}^{-1}(U_{i_k})$, e un filtro è chiuso per intersezioni finite. L'intersezione di infiniti elementi può non appartenere al filtro.
2. In uno spazio indiscreto ogni filtro converge a ogni punto. Quindi ogni punto di $X_i$ è un limite di $p_i(\mathcal{U})$, e la dimostrazione può scegliere qualsiasi punto $x$ del prodotto.
3. Un filtro su uno spazio di Hausdorff ha al più un limite, per la parte 3 del @thm:fil-closure-filters. Quindi ogni $x_i$ è unico, e lo è anche $x$.
:::

::: answer chk:tych-choice
1. La dimostrazione sceglie $x_i$ in $X_i \setminus \bigcup \mathcal{C}_i$ per tutti gli $i$ insieme. Questi insiemi non sono vuoti, ma nessuna regola sceglie un punto in ognuno, quindi la scelta è una funzione di scelta per una famiglia infinita.
2. Sono solo $n$. Le regole della logica scelgono un elemento da un insieme non vuoto, e l'induzione su $n$ dà un numero finito di scelte.
3. Gli insiemi chiusi sono i complementari degli insiemi aperti: il complementare di $\varnothing$ è $Y_i$, quello di $\{ \infty \}$ è $X_i$, e quelli degli insiemi con complementare finito sono gli insiemi finiti. Un insieme fatto di un solo punto è finito, quindi è chiuso.
:::

::: answer chk:tych-uses
1. Gli insiemi che contengono $0$ e non contengono $2$, per esempio $\{ 0 \}$ e $\{ 0, 1 \}$.
2. Per ipotesi il sottografo su $F$ ha una $k$-colorazione, e qualsiasi assegnazione di valori fuori da $F$ la estende a un punto di $C_F$.
3. L'insieme $C_F$ con $F$ formato dai tre vertici: due vertici ricevono lo stesso colore.
:::

::: answer chk:tych-stone-cech
1. Lo spazio $X$ stesso, con l'applicazione identità. È completamente regolare per il @thm:sax-compact-normal, e per $f \colon X \to K$ l'applicazione $\bar{f} = f$ ha la proprietà richiesta. Per la parte di unicità del @thm:tych-stone-cech, ogni compattificazione di Stone-Čech di $X$ è omeomorfa a $X$.
2. Sì. Un ultrafiltro che contiene $\{ 0 \} \cup \{ 1 \} \cup \{ 2 \}$ contiene una delle tre parti, quindi è principale. Quindi $\hat{A} = \{ \iota(0), \iota(1), \iota(2) \}$.
3. L'ultrafiltro immagine $x(\mathcal{U})$ contiene l'immagine dei numeri pari, l'insieme $\{ 1 \}$. Quindi è l'ultrafiltro principale in $1$, e $\bar{x}(\mathcal{U}) = 1$.
:::

## Esercizi

::: solution exr:tych-basic-open
1. Aperto: è l'aperto della base $p_0^{-1}([0, \tfrac12)) \cap p_3^{-1}((\tfrac13, 1])$.
2. Non aperto. Contiene il punto $0$, e ogni aperto della base che contiene $0$ lascia libera qualche coordinata $n$, quindi contiene un punto con $x_n = 1$.
3. Aperto: è l'unione degli insiemi $p_n^{-1}((0, 1])$.
:::

::: solution exr:tych-no-subcover
Sia $U_k = p_0^{-1}((-k, k))$ per $k = 1, 2, \dots$. Questi insiemi aperti ricoprono $\mathbb{R}^{\mathbb{N}}$. In una famiglia finita di questi insiemi c'è un $k$ massimo, e lascia fuori il punto con $x_0 = k$ e tutte le altre coordinate uguali a $0$. Il responsabile è il fattore $\mathbb{R}$ nella coordinata $0$, che non è compatto. Con ogni altro fattore è lo stesso.
:::

::: solution exr:tych-cantor-words
Ci sono $2^4 = 16$ insiemi di questo tipo, uno per ogni parola di lunghezza 4. Ognuno è chiuso, perché il suo complementare è l'unione degli altri 15, che è aperto. Per la parola $0110$, $h(a) = \tfrac29 + \tfrac{2}{27} + \sum_{k \ge 4} 2 a_k 3^{-(k + 1)}$. La prima parte è $\tfrac{8}{27} = \tfrac{24}{81}$, e la somma assume i valori di una copia di $C$ rimpicciolita in $[0, 3^{-4}]$. Quindi l'immagine è $C \cap [\tfrac{24}{81}, \tfrac{25}{81}]$.
:::

::: solution exr:tych-factors-compact
La proiezione $p_i$ è continua. È suriettiva: dato $t \in X_i$, prendi un punto $y$ del prodotto e cambia la sua coordinata $i$ in $t$. Quindi $X_i = p_i(\prod_j X_j)$ è compatto per il @thm:tcpt-image. Il punto $y$ esiste perché il prodotto non è vuoto. Senza questa ipotesi il ragionamento non vale: se qualche altro fattore è vuoto, il prodotto è vuoto, e quindi è compatto per qualsiasi $X_i$.
:::

::: solution exr:tych-cantor-set
Le cifre di $h(a)$ in base 3 sono $2 a_0, 2 a_1, \dots$, tutte in $\{ 0, 2 \}$. Per la parte 2 della @prop:cpt-cantor-digits, i punti di $C$ sono esattamente le somme di questa forma, e le cifre sono uniche. Quindi $h$ è una biiezione su $C$. Se $a$ e $b$ coincidono nelle coordinate $0, \dots, n - 1$, allora $|h(a) - h(b)| \le \sum_{k \ge n} 2 \cdot 3^{-(k + 1)} = 3^{-n}$. Dato $\varepsilon > 0$, scegli $n$ tale che $3^{-n} < \varepsilon$. L'aperto della base dei punti che coincidono con $a$ nelle prime $n$ coordinate viene mandato in $(h(a) - \varepsilon, h(a) + \varepsilon)$, quindi $h$ è continua. Il cubo è compatto e $C$ è uno spazio di Hausdorff, quindi $h$ è un omeomorfismo per il @thm:tcpt-homeomorphism.
:::

::: solution exr:tych-decreasing
Per ogni $n$ l'applicazione $x \mapsto x_n - x_{n + 1}$ è continua, perché $p_n$ e $p_{n + 1}$ sono continue. Quindi $\{ x : x_n \ge x_{n + 1} \}$ è chiuso, come controimmagine di $[0, \infty)$. L'insieme delle successioni decrescenti è l'intersezione di questi insiemi chiusi, quindi è chiuso nel cubo. Il cubo è compatto per il @thm:tych-tychonoff, quindi l'insieme è compatto per il @thm:tcpt-closed-subset.
:::

::: solution exr:tych-pointwise
Per $x < 1$ vale $x^n \to 0$, e $1^n = 1$. Quindi $(f_n)$ converge puntualmente, e quindi in $[0, 1]^{[0, 1]}$, alla funzione $f$ con $f(x) = 0$ per $x < 1$ e $f(1) = 1$. Ogni $f_n$ è continua e $f$ no. Un limite di una successione di punti di un insieme appartiene alla sua chiusura (@thm:fil-closure-nets), quindi l'insieme delle funzioni continue non è chiuso.
:::

::: solution exr:tych-hausdorff-needed
Sia $g_1$ la funzione costante $1$, e sia $g_2(0) = 0$ e $g_2(x) = 1$ per $x > 0$. La controimmagine di $\{ 1 \}$ tramite $g_2$ è $(0, 1]$, che è aperto in $[0, 1]$, quindi $g_2$ è continua. Le due applicazioni coincidono sull'insieme denso $(0, 1]$ e differiscono in $0$. La dimostrazione del @thm:tych-stone-cech richiede la proprietà di Hausdorff nella sua prima osservazione, che rende chiuso l'insieme dove due applicazioni coincidono. Quell'osservazione dà l'unicità di $\bar{f}$ e l'unicità di $\beta X$.
:::

::: solution exr:tych-lean
```lean
import Mathlib

theorem tychonoff_univ {ι : Type*} {X : ι → Type*} [∀ i, TopologicalSpace (X i)]
    {s : ∀ i, Set (X i)} (h : ∀ i, IsCompact (s i)) : IsCompact (Set.pi Set.univ s) :=
  isCompact_univ_pi h

example {ι : Type*} {X : ι → Type*} [∀ i, TopologicalSpace (X i)] [∀ i, CompactSpace (X i)] :
    CompactSpace (∀ i, X i) := inferInstance

#print axioms tychonoff_univ
```

L'ultima riga stampa:

```text
'tychonoff_univ' depends on axioms: [propext, Classical.choice, Quot.sound]
```

La dimostrazione usa `Classical.choice`. Per il @thm:tych-kelley, nessuna dimostrazione dell'enunciato generale può fare a meno dell'assioma di scelta.
:::

::: solution exr:tych-alexander-proof
1. Sia $\mathcal{P}$ l'insieme dei ricoprimenti aperti di $X$ senza sottoricoprimento finito, ordinato per inclusione. Non è vuoto, perché $X$ non è compatto. L'unione di una catena in $\mathcal{P}$ è un ricoprimento aperto. Se avesse un sottoricoprimento finito, allora i suoi elementi, in numero finito, apparterrebbero tutti a un solo ricoprimento della catena, che non ha sottoricoprimento finito. Quindi l'unione sta in $\mathcal{P}$, e per il lemma di Zorn esiste un $\mathcal{C} \in \mathcal{P}$ massimale.
2. Se $\mathcal{C} \cap \mathcal{S}$ ricoprisse $X$, sarebbe un ricoprimento con elementi di $\mathcal{S}$. Per ipotesi avrebbe un sottoricoprimento finito, che sarebbe anche un sottoricoprimento finito di $\mathcal{C}$.
3. Gli insiemi di $\mathcal{S}$ che contengono $x$ non stanno in $\mathcal{C}$, quindi nessun $S_k$ sta in $\mathcal{C}$. Per la massimalità $\mathcal{C} \cup \{ S_k \}$ ha un sottoricoprimento finito, quindi $X = S_k \cup A_k$ con $A_k$ unione finita di elementi di $\mathcal{C}$. Allora $X = (S_1 \cap \dots \cap S_n) \cup A_1 \cup \dots \cup A_n \subseteq U \cup A_1 \cup \dots \cup A_n$. Questo è un sottoricoprimento finito di $\mathcal{C}$: contraddizione. Quindi $X$ è compatto.
:::

::: solution exr:tych-beta-n-extension
Sia $\mathcal{U} \in \beta \mathbb{N}$, poni $y = \bar{f}(\mathcal{U})$, e sia $V$ un intorno aperto di $y$. Lo spazio $K$ è normale per il @thm:sax-compact-normal, quindi è regolare, e la @prop:sax-regular-nbhd dà un intorno chiuso $W$ di $y$ con $W \subseteq V$. Poiché $f(\mathcal{U}) \to y$, vale $W \in f(\mathcal{U})$, quindi $A = f^{-1}(W) \in \mathcal{U}$ e $\mathcal{U} \in \hat{A}$. Sia $\mathcal{V} \in \hat{A}$, con limite $z = \bar{f}(\mathcal{V})$. Allora $W \in f(\mathcal{V})$. Se $z \notin W$, allora $K \setminus W$ è un intorno di $z$, quindi sta in $f(\mathcal{V})$, ed è disgiunto da $W$: contraddizione. Quindi $\bar{f}(\hat{A}) \subseteq W \subseteq V$, e $\bar{f}$ è continua in $\mathcal{U}$.
:::

::: solution exr:tych-linear-extension
Un punto $R$ di $X = \{ 0, 1 \}^{P \times P}$ è una relazione su $P$, con $p \mathrel{R} q$ quando $R(p, q) = 1$. Lo spazio è compatto per il @thm:tych-cantor-cube. Per un insieme finito $F \subseteq P$, sia $C_F$ l'insieme delle relazioni la cui restrizione a $F$ è un ordine lineare che contiene $\le$ su $F$. La condizione usa solo le coordinate in $F \times F$, quindi $C_F$ è chiuso. Non è vuoto: un ordine parziale su un insieme finito ha un'estensione lineare, costruita prendendo ripetutamente un elemento minimale, e qualsiasi assegnazione di valori fuori da $F \times F$ la completa. Poiché $C_{F_1 \cup \dots \cup F_n} \subseteq C_{F_1} \cap \dots \cap C_{F_n}$, gli insiemi hanno la proprietà dell'intersezione finita. Per il @thm:tcpt-fip esiste un $R$ che appartiene a tutti. Per ogni $p, q, r \in P$, $R \in C_{\{ p, q, r \}}$ dà le proprietà di un ordine lineare su questi tre punti, e $p \le q$ dà $p \mathrel{R} q$. Quindi $R$ è un ordine lineare che estende $\le$.
:::

::: solution exr:tych-not-sequential
Sia $n_0 < n_1 < \dots$ e sia $A = \{ n_k : k \text{ pari} \}$. Allora $f_{n_k}(A) = 1$ per $k$ pari e $0$ per $k$ dispari. La proiezione sulla coordinata $A$ è continua, quindi se $(f_{n_k})$ convergesse, convergerebbe anche $(f_{n_k}(A))$ nello spazio discreto $\{ 0, 1 \}$. Non è così, poiché la successione assume infinite volte tutti e due i valori. Lo spazio $X$ è compatto per il @thm:tych-cantor-cube.
:::

::: solution exr:tych-bounded-sequences
Sia $g \colon \beta \mathbb{N} \to \mathbb{R}$ continua. La sua immagine è compatta per il @thm:tcpt-image, quindi è limitata, e lo è anche $g \circ \iota$. Due funzioni continue che coincidono sull'insieme denso $\iota(\mathbb{N})$ sono uguali, per l'osservazione nella dimostrazione del @thm:tych-stone-cech, quindi l'applicazione $g \mapsto g \circ \iota$ è iniettiva. Per una successione limitata con $|x_n| \le M$, l'applicazione $n \mapsto x_n$ ha valori nello spazio compatto di Hausdorff $[-M, M]$. La parte 3 del @thm:tych-beta-n la prolunga a una funzione continua $\bar{x} \colon \beta \mathbb{N} \to [-M, M]$, quindi l'applicazione è suriettiva.
:::

::: solution exr:tych-tychonoff-papers
Guida. L'articolo usa «bicompact» per compatto, e dà a uno spazio di funzioni una topologia che è la topologia prodotto. Nelle parole di questo capitolo, l'enunciato sui prodotti è il @thm:tych-tychonoff. Lo spazio di tutte le funzioni da un insieme $J$ a uno spazio compatto $K$, con questa topologia, è il prodotto $K^J$, quindi è compatto per il teorema. La dimostrazione di Tychonoff lavora direttamente con i punti del prodotto. Confrontala con la dimostrazione della Sezione 2, che usa gli ultrafiltri.
:::

::: solution exr:tych-kelley-note
Guida. Scrivi gli insiemi aperti e quelli chiusi degli spazi di Kelley. La dimostrazione del @thm:tych-kelley usa tre fatti: ogni spazio $Y_i$ è compatto, l'insieme $X_i$ è chiuso in $Y_i$, e il prodotto degli spazi $Y_i$ contiene un punto senza bisogno di scelta. Verifica i tre fatti per tutte e due le topologie. Poi il resto della dimostrazione è lo stesso.
:::

::: solution exr:tych-cech
Guida. Sia $x \in X$. Poiché $X$ è localmente compatto, esistono un aperto $U$ e un compatto $K$ con $x \in U \subseteq K$. L'insieme $\iota(K)$ è compatto, quindi è chiuso in $\beta X$. Poiché $\iota$ è un'immersione, $\iota(U) = V \cap \iota(X)$ per un aperto $V$ di $\beta X$. Poiché $\iota(X)$ è denso, ogni punto di $V$ sta nella chiusura di $V \cap \iota(X) \subseteq \iota(K)$, quindi $V \subseteq \iota(K) \subseteq \iota(X)$. Quindi $V$ è un aperto di $\beta X$ che contiene $\iota(x)$ e sta in $\iota(X)$, e $\iota(X)$ è aperto.
:::
