---
title: La compattizzazione di Stone-Čech
source: content/G1-topology/09-tychonoff/05-tych-stone-cech.md
source_hash: "4bef34d5"
translator: agent
reviewed_by: ""
---

La compattificazione a un punto della @def:tcpt-one-point aggiunge a uno spazio di Hausdorff localmente compatto il minor numero possibile di punti. Questa sezione ne aggiunge il maggior numero possibile. Per il @thm:ury-cube-embedding, uno spazio completamente regolare $X$ si immerge in un cubo $[0, 1]^J$. Il cubo è compatto per il @thm:tych-tychonoff, quindi la chiusura di $X$ nel cubo è uno spazio di Hausdorff compatto che contiene $X$ come sottospazio denso. Questa chiusura ha una proprietà universale.

::: definition def:tych-stone-cech (Compattificazione di Stone-Čech)
Sia $X$ uno spazio completamente regolare. Una **compattificazione di Stone-Čech** di $X$ è uno spazio di Hausdorff compatto $\beta X$ con un'immersione $\iota \colon X \to \beta X$ la cui immagine è densa, e con questa proprietà di prolungamento: per ogni applicazione continua $f \colon X \to K$ in uno spazio di Hausdorff compatto $K$ esiste un'unica applicazione continua $\bar{f} \colon \beta X \to K$ con $\bar{f} \circ \iota = f$.
:::

::: lean def:tych-stone-cech
:::

::: theorem thm:tych-stone-cech (Esistenza e unicità)
Ogni spazio completamente regolare $X$ ha una compattificazione di Stone-Čech. Se $(\beta X, \iota)$ e $(\beta' X, \iota')$ sono due compattificazioni così, esiste un omeomorfismo $h \colon \beta X \to \beta' X$ con $h \circ \iota = \iota'$.
:::

::: proof
Prima un'osservazione sull'unicità delle applicazioni. Siano $g_1, g_2 \colon Z \to K$ continue, con $K$ spazio di Hausdorff. Se $g_1(z) \ne g_2(z)$, allora gli insiemi aperti disgiunti intorno a $g_1(z)$ e $g_2(z)$ danno un intorno aperto di $z$ su cui $g_1 \ne g_2$. Quindi l'insieme dei punti dove $g_1 = g_2$ è chiuso. Se è denso, allora $g_1 = g_2$.

Esistenza. Sia $J$ l'insieme delle applicazioni continue $X \to [0, 1]$ e sia $e \colon X \to [0, 1]^J$ l'immersione $e(x) = (u(x))_{u \in J}$ del @thm:ury-cube-embedding. Sia $\beta X$ la chiusura di $e(X)$ e sia $\iota = e$. Il cubo è compatto per il @thm:tych-tychonoff ed è uno spazio di Hausdorff per la @prop:tych-hausdorff-product. Quindi $\beta X$ è uno spazio di Hausdorff compatto per il @thm:tcpt-closed-subset, e $e(X)$ è denso in $\beta X$.

Sia $f \colon X \to K$ continua, con $K$ compatto di Hausdorff. Lo spazio $K$ è normale per il @thm:sax-compact-normal, quindi è completamente regolare. Sia $I$ l'insieme delle applicazioni continue $K \to [0, 1]$ e sia $e_K \colon K \to [0, 1]^I$ la sua immersione. Per $g \in I$ l'applicazione $g \circ f$ sta in $J$. Definisci $\varphi \colon [0, 1]^J \to [0, 1]^I$ ponendo $\varphi(t)_g = t_{g \circ f}$. Ogni coordinata di $\varphi$ è una proiezione, quindi $\varphi$ è continua per il @thm:spq-product-universal. Per $x \in X$ vale $\varphi(e(x)) = (g(f(x)))_{g \in I} = e_K(f(x))$.

L'insieme $e_K(K)$ è compatto per il @thm:tcpt-image, quindi è chiuso nel cubo per il @thm:tcpt-compact-closed. Contiene $\varphi(e(X))$ e $\varphi$ è continua, quindi contiene $\varphi(\beta X)$. Poni $\bar{f} = e_K^{-1} \circ \varphi$ su $\beta X$. È continua, poiché $e_K$ è un'immersione, e $\bar{f}(e(x)) = f(x)$. Per l'osservazione, $\bar{f}$ è unica.

Unicità. Usa la proprietà di $\beta X$ per $\iota'$ e la proprietà di $\beta' X$ per $\iota$. Danno applicazioni continue $h \colon \beta X \to \beta' X$ e $k \colon \beta' X \to \beta X$ con $h \circ \iota = \iota'$ e $k \circ \iota' = \iota$. Allora $k \circ h$ e l'identità coincidono sull'insieme denso $\iota(X)$, quindi $k \circ h$ è l'identità per l'osservazione. Allo stesso modo $h \circ k$ è l'identità, e $h$ è un omeomorfismo.
:::

::: lean thm:tych-stone-cech
:::

E. Čech costruì $\beta X$ nel 1937 in questo modo, come chiusura in un cubo [@cech1937]. Nello stesso anno M. H. Stone la trovò con un metodo diverso, che lavora con gli insiemi chiusi e le algebre di Boole [@stone1937].

## Lo spazio degli ultrafiltri sui naturali

Per uno spazio discreto la compattificazione di Stone-Čech ha una forma concreta. La scriviamo per $\mathbb{N}$. Sia $\beta \mathbb{N}$ l'insieme di tutti gli ultrafiltri su $\mathbb{N}$. Per $A \subseteq \mathbb{N}$ poni $\hat{A} = \{ \mathcal{U} \in \beta \mathbb{N} : A \in \mathcal{U} \}$. Per $n \in \mathbb{N}$, sia $\iota(n)$ l'ultrafiltro principale degli insiemi che contengono $n$.

::: theorem thm:tych-beta-n (Ultrafiltri sui naturali)
1. Gli insiemi $\hat{A}$ formano una base di una topologia su $\beta \mathbb{N}$, e ogni $\hat{A}$ è aperto e chiuso.
2. Con questa topologia, $\beta \mathbb{N}$ è uno spazio di Hausdorff compatto, e $\iota$ è un'immersione dello spazio discreto $\mathbb{N}$ con immagine densa.
3. Sia $f \colon \mathbb{N} \to K$ un'applicazione in uno spazio di Hausdorff compatto $K$. Per $\mathcal{U} \in \beta \mathbb{N}$, poni $\bar{f}(\mathcal{U})$ il limite dell'ultrafiltro immagine $f(\mathcal{U})$. Allora $\bar{f}$ è continua e $\bar{f} \circ \iota = f$.

Quindi $(\beta \mathbb{N}, \iota)$ è la compattificazione di Stone-Čech di $\mathbb{N}$.
:::

::: proof
1. Un ultrafiltro contiene $A \cap B$ esattamente quando contiene $A$ e $B$, quindi $\hat{A} \cap \hat{B} = \widehat{A \cap B}$. Poi $\hat{\mathbb{N}} = \beta \mathbb{N}$. Quindi gli insiemi $\hat{A}$ formano una base. Ogni ultrafiltro contiene esattamente uno tra $A$ e $\mathbb{N} \setminus A$, quindi il complementare di $\hat{A}$ è l'insieme aperto $\widehat{\mathbb{N} \setminus A}$.

2. Se $\mathcal{U} \ne \mathcal{V}$, allora qualche $A$ sta in $\mathcal{U}$ e non in $\mathcal{V}$, quindi $\mathbb{N} \setminus A \in \mathcal{V}$. Gli insiemi aperti disgiunti $\hat{A}$ e $\widehat{\mathbb{N} \setminus A}$ separano $\mathcal{U}$ e $\mathcal{V}$. Per la compattezza, manda ogni $\mathcal{U}$ nella sua funzione indicatrice $\chi_{\mathcal{U}}$, un punto del cubo di Cantor $\{ 0, 1 \}^{\mathcal{P}(\mathbb{N})}$. Questa applicazione è iniettiva. Una funzione $\chi$ su $\mathcal{P}(\mathbb{N})$ è la funzione indicatrice di un ultrafiltro esattamente quando $\chi(\varnothing) = 0$ e, per ogni $A$ e $B$, $\chi(A \cap B) = \min(\chi(A), \chi(B))$ e $\chi(A) + \chi(\mathbb{N} \setminus A) = 1$. Ogni condizione coinvolge solo un numero finito di coordinate, quindi vale su un insieme chiuso. Quindi l'immagine di $\beta \mathbb{N}$ è chiusa, ed è compatta per il @thm:tych-cantor-cube e il @thm:tcpt-closed-subset. Gli aperti della sottobase del cubo, $\chi(A) = 1$ e $\chi(A) = 0$, incontrano l'immagine nelle immagini di $\hat{A}$ e $\widehat{\mathbb{N} \setminus A}$. Quindi l'applicazione è un omeomorfismo sulla sua immagine, e $\beta \mathbb{N}$ è compatto. Poi $\widehat{\{ n \}} = \{ \iota(n) \}$, quindi i punti $\iota(n)$ sono isolati e $\iota$ è un'immersione dello spazio discreto $\mathbb{N}$. Un $\hat{A}$ non vuoto ha $A \ne \varnothing$, e contiene $\iota(a)$ per ogni $a \in A$. Quindi $\iota(\mathbb{N})$ è denso.

3. L'immagine $f(\mathcal{U})$ è un ultrafiltro su $K$ per la @prop:fil-image-ultrafilter. Converge per il @thm:fil-compact-ultrafilters, e il suo limite è unico poiché $K$ è uno spazio di Hausdorff. Quindi $\bar{f}$ è ben definita. L'immagine di $\iota(n)$ è l'ultrafiltro principale in $f(n)$, che converge a $f(n)$. La continuità di $\bar{f}$ è l'@exr:tych-beta-n-extension.

Ogni applicazione dallo spazio discreto $\mathbb{N}$ è continua, quindi le parti 2 e 3 danno la proprietà della @def:tych-stone-cech. L'unicità di $\bar{f}$ segue dall'osservazione nella dimostrazione del @thm:tych-stone-cech.
:::

La @fig:tych-beta-n mostra l'aperto della base $\hat{A}$ per i numeri pari. Gli ultrafiltri principali sono pochi: una quantità numerabile. Ogni altro punto di $\beta \mathbb{N}$ è un ultrafiltro libero, la cui esistenza richiede il lemma sugli ultrafiltri (@thm:club-ultrafilter-exists). Di questi ce ne sono moltissimi.

::: proposition prop:tych-beta-n-size (La cardinalità di $\beta \mathbb{N}$)
Lo spazio $\beta \mathbb{N}$ ha $2^{\mathfrak{c}}$ punti, dove $\mathfrak{c}$ è la cardinalità di $\mathbb{R}$.
:::

La maggiorazione è facile, poiché un ultrafiltro è un sottoinsieme di $\mathcal{P}(\mathbb{N})$ e $\mathcal{P}(\mathcal{P}(\mathbb{N}))$ ha $2^{\mathfrak{c}}$ elementi. Non dimostriamo la minorazione: la trovi nel libro di Engelking [@engelking1989].

::: figure fig:tych-beta-n {fig=g1-tych-beta-n width=0.9}
Lo spazio $\beta \mathbb{N}$. I punti $\iota(0), \iota(1), \dots$ stanno su una retta e sono isolati; gli ultrafiltri liberi formano l'insieme chiuso a destra. L'insieme $\hat{A}$ per i numeri pari $A$ è colorato. Contiene i punti $\iota(n)$ con $n$ pari e gli ultrafiltri liberi che contengono $A$. Il suo complementare, l'insieme per i numeri dispari, è aperto anche lui.
:::

Una successione limitata $(x_n)$ di numeri reali è un'applicazione da $\mathbb{N}$ a un intervallo compatto. Per la parte 3 si prolunga a $\beta \mathbb{N}$. Il valore del prolungamento in un ultrafiltro libero $\mathcal{U}$ è un limite di $(x_n)$ lungo $\mathcal{U}$, ed esiste per ogni successione limitata. Limiti di questo tipo danno un modo di assegnare un limite a ogni successione limitata, in accordo con il limite usuale sulle successioni convergenti.

::: check chk:tych-stone-cech
1. Qual è la compattificazione di Stone-Čech di uno spazio di Hausdorff compatto $X$?
2. L'insieme $\hat{A}$ per l'insieme finito $A = \{ 0, 1, 2 \}$ è finito?
3. Sia $x_n = (-1)^n$ e sia $\mathcal{U}$ un ultrafiltro libero che contiene i numeri pari. Quanto vale $\bar{x}(\mathcal{U})$?
:::
