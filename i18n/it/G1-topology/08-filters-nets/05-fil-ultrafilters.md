---
title: Ultrafiltri e compattezza
source: content/G1-topology/08-filters-nets/05-fil-ultrafilters.md
source_hash: "39a58dec"
translator: agent
reviewed_by: ""
---

In F3 un ultrafiltro su un insieme $X$ è un filtro $\mathcal{U}$ che contiene $A$ oppure $X \setminus A$ per ogni $A \subseteq X$ (@def:club-ultrafilter). È la stessa cosa di un filtro massimale, e quando contiene un'unione ne contiene una parte: $A \cup B \in \mathcal{U}$ dà $A \in \mathcal{U}$ oppure $B \in \mathcal{U}$ (@prop:club-ultrafilter-char). Per induzione, se $X = A_1 \cup \dots \cup A_k$, allora $\mathcal{U}$ contiene qualche $A_i$. Con l'assioma di scelta, ogni filtro è contenuto in un ultrafiltro, per il lemma di Zorn (@thm:club-ultrafilter-exists). L'ultrafiltro principale in un punto $a$ è la famiglia degli insiemi che contengono $a$. Converge ad $a$, poiché ogni intorno di $a$ contiene $a$. La @fig:fil-ultrafilter mostra le scelte che fa un ultrafiltro.

::: figure fig:fil-ultrafilter {fig=g1-fil-ultrafilter width=1.0}
Un ultrafiltro $\mathcal{U}$ sul quadrato sceglie una parte ogni volta che il quadrato si divide in due. (a) Sceglie la metà sinistra. (b) Sceglie l'esterno di un disco. (c) Sceglie la parte inferiore. (d) L'intersezione dei tre insiemi scelti è un elemento di $\mathcal{U}$, quindi non è vuota.
:::

## Gli ultrafiltri convergono ai loro punti di accumulazione

::: lemma lem:fil-ultra-cluster (Punti di accumulazione di un ultrafiltro)
Un ultrafiltro converge a ognuno dei suoi punti di accumulazione.
:::

::: proof
Sia $x$ un punto di accumulazione di $\mathcal{U}$ e sia $N$ un intorno di $x$. Se $N \notin \mathcal{U}$, allora $X \setminus N \in \mathcal{U}$ e $N$ non incontra questo elemento. Questo è impossibile, quindi $N \in \mathcal{U}$ e $\mathcal{U} \to x$.
:::

::: lean lem:fil-ultra-cluster
:::

::: proposition prop:fil-image-ultrafilter (Immagini di ultrafiltri)
Sia $f \colon X \to Y$ un'applicazione e $\mathcal{U}$ un ultrafiltro su $X$. Allora $f(\mathcal{U})$ è un ultrafiltro su $Y$.
:::

::: lean prop:fil-image-ultrafilter
:::

La dimostrazione è nell'@exr:fil-image-ultra. Il Capitolo 9 usa questo fatto con le proiezioni di un prodotto sui suoi fattori.

Le reti che corrispondono agli ultrafiltri hanno un nome.

::: definition def:fil-universal-net (Rete universale)
Una rete in $X$ è una **rete universale** quando per ogni $A \subseteq X$ è definitivamente in $A$ oppure definitivamente in $X \setminus A$.
:::

::: lean def:fil-universal-net
:::

Una rete è universale esattamente quando il suo filtro delle code è un ultrafiltro, poiché il filtro delle code contiene gli insiemi in cui la rete è definitivamente. Una rete che è costante da un certo indice in poi è universale. Una successione universale è costante da un certo indice in poi (@exr:fil-universal-sequence), quindi per le reti universali servono insiemi di indici più grandi. Per il @lem:fil-ultra-cluster e la parte 1 del @thm:fil-nets-filters, una rete universale converge a ognuno dei suoi punti di accumulazione. J. L. Kelley dimostrò nel 1950 che ogni rete ha una sottorete universale [@kelley1950conv]; l'@exr:fil-universal-subnet dà la dimostrazione, che usa un ultrafiltro che contiene il filtro delle code.

## Compattezza

La compattezza chiede che ogni ricoprimento aperto abbia un sottoricoprimento finito. Con i filtri diventa un enunciato sui limiti.

::: theorem thm:fil-compact-ultrafilters (Compattezza con i filtri)
Per uno spazio $X$ questi enunciati sono equivalenti.

1. $X$ è compatto.
2. Ogni filtro su $X$ ha un punto di accumulazione.
3. Ogni ultrafiltro su $X$ converge.
:::

::: proof
(1) implica (2). Sia $\mathcal{F}$ un filtro su $X$. Gli insiemi chiusi $\overline{A}$ con $A \in \mathcal{F}$ hanno la proprietà dell'intersezione finita, poiché $\overline{A_1} \cap \dots \cap \overline{A_k}$ contiene $A_1 \cap \dots \cap A_k$, che è un elemento di $\mathcal{F}$ e quindi non è vuoto. Per il @thm:tcpt-fip esiste un punto $x$ che appartiene a ogni $\overline{A}$, ed è un punto di accumulazione di $\mathcal{F}$.

(2) implica (3). Un ultrafiltro ha un punto di accumulazione e converge a questo punto per il @lem:fil-ultra-cluster.

(3) implica (1). Questo è l'@exr:fil-compact-proof. Parte da una famiglia di insiemi chiusi con la proprietà dell'intersezione finita, ed estende a un ultrafiltro il filtro generato.
:::

::: lean thm:fil-compact-ultrafilters
:::

Il passo da (3) a (1) usa l'esistenza degli ultrafiltri, e quindi l'assioma di scelta. Per il passo da (1) a (3) non serve.

*Il quadrato è compatto.* L'enunciato 3 dà una dimostrazione che $[0, 1]^2$ è compatto. Sia $\mathcal{U}$ un ultrafiltro sul quadrato. Dividi il quadrato in quattro quadrati di lato $\tfrac12$, ognuno con i suoi lati sinistro e inferiore e senza i suoi lati destro e superiore, eccetto sui lati esterni di $[0, 1]^2$. Le quattro parti sono disgiunte e ricoprono il quadrato, quindi una sola appartiene a $\mathcal{U}$. Dividi questa in quattro nello stesso modo, e continua. Le chiusure dei quadrati scelti stanno una dentro l'altra e hanno lati $2^{-k}$, quindi hanno in comune un solo punto $x$. Una palla $B(x, r)$ contiene ogni quadrato scelto con $\sqrt{2} \cdot 2^{-k} < r$, quindi è in $\mathcal{U}$, e $\mathcal{U} \to x$. La @fig:fil-compact mostra quattro passi.

::: figure fig:fil-compact {fig=g1-fil-compact width=0.6}
Un ultrafiltro $\mathcal{U}$ su $[0, 1]^2$ sceglie uno dei quattro quadrati a ogni passo. I quadrati scelti di lati $\tfrac12$, $\tfrac14$, $\tfrac18$ e $\tfrac1{16}$ sono disegnati in colori sempre più scuri. Si stringono sul punto $x$, e $\mathcal{U}$ converge a $x$.
:::

La dimostrazione usa due fatti: il quadrato si divide in un numero finito di pezzi piccoli, e quadrati chiusi uno dentro l'altro hanno un punto comune. Sono le due metà del teorema di N3: uno spazio metrico completo e totalmente limitato è compatto. Il Capitolo 9 dimostra con gli ultrafiltri che ogni prodotto di spazi compatti è compatto, e l'@exr:fil-product-convergence dà il primo passo.

::: theorem thm:fil-compact-nets (Compattezza con le reti)
Uno spazio $X$ è compatto se e solo se ogni rete in $X$ ha una sottorete convergente.
:::

::: proof
Sia $X$ compatto e sia $(x_d)$ una rete in $X$. Per il @thm:fil-compact-ultrafilters il suo filtro delle code ha un punto di accumulazione $x$. Per la parte 1 del @thm:fil-nets-filters, $x$ è un punto di accumulazione della rete, e il @thm:fil-cluster-subnet dà una sottorete che converge a $x$.

Viceversa, supponi che ogni rete abbia una sottorete convergente e sia $\mathcal{F}$ un filtro su $X$. La rete di $\mathcal{F}$ ha una sottorete convergente, quindi ha un punto di accumulazione $x$ per il @thm:fil-cluster-subnet. Per le parti 1 e 2 del @thm:fil-nets-filters, $x$ è un punto di accumulazione di $\mathcal{F}$. Quindi ogni filtro ha un punto di accumulazione, e $X$ è compatto per il @thm:fil-compact-ultrafilters.
:::

::: lean thm:fil-compact-nets
:::

Confronta con la @prop:tcpt-omega-one: lo spazio $[0, \omega_1)$ è sequenzialmente compatto ma non compatto. Ogni sua successione ha una sottosuccessione convergente, ma la rete $(\alpha)_{\alpha < \omega_1}$ non ha punti di accumulazione in $[0, \omega_1)$. Per ogni $\beta < \omega_1$ l'intorno $[0, \beta + 1)$ di $\beta$ non contiene nessun $x_\alpha$ con $\alpha > \beta$. Quindi la rete non ha sottoreti convergenti.

## Ultrafiltri di un'algebra di Boole {#sec:fil-link-f2 link=F2}

I sottoinsiemi di $X$ formano un'[[boolean-algebra|algebra di Boole]] $\mathcal{P}(X)$, con unione, intersezione e complementare. Un filtro su $X$ è un [[boolean-filter|filtro]] di questa algebra, e un ultrafiltro su $X$ è un suo [[ultrafilter|ultrafiltro]]. F2 dimostra il teorema di Stone: ogni algebra di Boole $B$ è isomorfa a un'algebra di sottoinsiemi dell'insieme dei suoi ultrafiltri. La [[stone-representation|rappresentazione di Stone]] manda $b$ nell'insieme degli ultrafiltri che contengono $b$. Questi insiemi formano una base di una topologia sull'insieme degli ultrafiltri. Con questa topologia l'insieme degli ultrafiltri è uno spazio di Hausdorff compatto, lo spazio di Stone di $B$. Qui gli insiemi $\{ \mathcal{U} : b \in \mathcal{U} \}$ sono sia aperti sia chiusi. Per $B = \mathcal{P}(\mathbb{N})$ lo spazio di Stone è lo spazio $\beta \mathbb{N}$ degli ultrafiltri su $\mathbb{N}$, che il Capitolo 9 costruisce come compattificazione di $\mathbb{N}$.

::: check chk:fil-ultrafilters
1. Sia $\mathcal{U}$ un ultrafiltro non principale su $\mathbb{N}$, e considera $\mathbb{N}$ come sottospazio di $\mathbb{R}$. $\mathcal{U}$ converge in $\mathbb{R}$? Quale enunciato del @thm:fil-compact-ultrafilters non vale per $\mathbb{R}$?
2. Su uno spazio con la topologia discreta, quali ultrafiltri convergono?
3. Nella dimostrazione che $[0, 1]^2$ è compatto, perché $B(x, r)$ contiene il quadrato scelto di lato $2^{-k}$ quando $\sqrt{2} \cdot 2^{-k} < r$?
:::
