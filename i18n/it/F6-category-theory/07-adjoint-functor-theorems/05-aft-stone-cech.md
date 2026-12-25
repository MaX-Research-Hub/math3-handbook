---
title: La compattificazione di Stone-Čech
source: content/F6-category-theory/07-adjoint-functor-theorems/05-aft-stone-cech.md
source_hash: "8d1c8988"
translator: agent
reviewed_by: ""
---

Il Capitolo 6 ha costruito la compattificazione di Stone-Čech $\beta X$ come chiusura di $X$ in un cubo $[0, 1]^J$ (@prop:adj-stone-cech). Questa sezione dimostra che esiste per il @thm:aft-general, senza cubi. I dati in ingresso sono il teorema di Tychonoff e un limite alla cardinalità di uno spazio di Hausdorff dotato di un sottoinsieme denso di cardinalità data.

## Gli spazi compatti di Hausdorff sono completi

Sia $\mathsf{CHaus}$ la sottocategoria piena di $\mathsf{Top}$ formata dagli spazi [[hausdorff-space|di Hausdorff]] compatti, con l'inclusione $I \colon \mathsf{CHaus} \to \mathsf{Top}$.

::: proposition prop:aft-compact-complete (Limiti di spazi compatti di Hausdorff)
La categoria $\mathsf{CHaus}$ è completa e $I$ conserva i limiti.
:::

::: proof
Sia $(K_i)_{i \in J}$ una famiglia di spazi compatti di Hausdorff. Il prodotto $\prod_i K_i$ è compatto per il teorema di Tychonoff (@thm:tych-tychonoff). È di Hausdorff. Due punti $y \ne z$ differiscono in qualche $i$. Se $U$ e $V$ sono intorni aperti disgiunti di $y_i$ e $z_i$ in $K_i$, allora $\pi_i^{-1}(U)$ e $\pi_i^{-1}(V)$ sono intorni aperti disgiunti di $y$ e $z$. È un prodotto in $\mathsf{Top}$ (@thm:lim-top), e quindi un prodotto nella sottocategoria piena $\mathsf{CHaus}$.

Siano $f, g \colon K \to L$ applicazioni continue tra spazi compatti di Hausdorff. Il loro equalizzatore in $\mathsf{Top}$ è $E = \{ x \in K : f(x) = g(x) \}$, con la topologia indotta. È la controimmagine della diagonale $\{ (y, y) : y \in L \}$ tramite l'applicazione continua $x \mapsto (f(x), g(x))$ in $L \times L$. La diagonale è chiusa poiché $L$ è di Hausdorff, dunque $E$ è chiuso in $K$. Allora $E$ è compatto per il @thm:tcpt-closed-subset, ed è di Hausdorff come sottospazio di $K$. Perciò $E$ è un equalizzatore in $\mathsf{CHaus}$.

Per il @thm:lim-products-equalizers, $\mathsf{CHaus}$ è completa, con ogni limite costruito tramite prodotti ed equalizzatori che coincidono con quelli di $\mathsf{Top}$. Quindi $I$ conserva i limiti.
:::

::: lean prop:aft-compact-complete
:::

La condizione di Hausdorff viene usata due volte: per la diagonale chiusa e più avanti per il limite alla cardinalità. Gli spazi compatti che non sono di Hausdorff hanno gli stessi prodotti, per il teorema di Tychonoff, ma l'equalizzatore di due applicazioni in uno spazio che non è di Hausdorff non è necessariamente chiuso.

## Un limite alla cardinalità

La @fig:aft-stone-cech mostra i due fatti che danno l'insieme delle soluzioni. Un'applicazione in uno spazio compatto di Hausdorff si fattorizza attraverso la chiusura della sua immagine. Uno spazio di Hausdorff dotato di un insieme denso $D$ non è molto più grande di $D$.

::: figure fig:aft-stone-cech {fig=f6-aft-stone-cech width=0.95}
Uno spazio con immagine densa in uno spazio compatto di Hausdorff, e il limite sulla sua cardinalità. A sinistra: un'applicazione continua $f \colon X \to K$ in uno spazio compatto di Hausdorff si fattorizza attraverso la chiusura $K'$ di $f(X)$, che è compatta e di Hausdorff, e in cui $f(X)$ è densa. A destra: perché $K'$ non è troppo grande. Due punti $y$ e $z$ di uno spazio di Hausdorff con un insieme denso $D$ hanno intorni aperti disgiunti $U$ e $V$, e le tracce $U \cap D$ e $V \cap D$ li distinguono. Quindi $y \mapsto \{U \cap D : U \text{ un aperto che contiene } y\}$ è iniettiva, e lo spazio ha al massimo $2^{2^{|D|}}$ punti. Il programma prende ogni topologia su al massimo $4$ punti e ogni insieme denso $D$. Verifica che l'applicazione sia iniettiva quando lo spazio è di Hausdorff, e trova lo spazio di Sierpiński e lo spazio indiscreto con $2$ punti tra gli spazi in cui non lo è.
:::

::: lemma lem:aft-dense-bound (Cardinalità di uno spazio di Hausdorff)
Sia $Y$ uno spazio di Hausdorff dotato di un [[dense-subset|sottoinsieme denso]] $D$. Allora $|Y| \le 2^{2^{|D|}}$.
:::

::: proof
Per $y \in Y$, sia $\tau(y) = \{ U \cap D : U \text{ aperto}, \ y \in U \}$, un insieme di parti di $D$. Quindi $\tau$ è un'applicazione $Y \to \mathcal{P}(\mathcal{P}(D))$, e basta mostrare che $\tau$ è iniettiva.

Siano $y \ne z$, e siano $U \ni y$ e $V \ni z$ insiemi aperti disgiunti. Allora $U \cap D \in \tau(y)$. Supponiamo che $U \cap D \in \tau(z)$, dunque $U \cap D = W \cap D$ per un aperto $W \ni z$. L'aperto $W \cap V$ contiene $z$, quindi incontra l'insieme denso $D$ in qualche punto $d$. Allora $d \in W \cap D = U \cap D$, dunque $d \in U \cap V$, che è vuoto. Perciò $U \cap D \notin \tau(z)$, e $\tau(y) \ne \tau(z)$.
:::

::: lean lem:aft-dense-bound
:::

La condizione di Hausdorff è necessaria. Uno spazio indiscreto $Y$ di qualsiasi cardinalità ha come sottoinsieme denso l'insieme $\{y\}$ per ogni $y \in Y$, e $\tau$ è costante. Il programma dietro la @fig:aft-stone-cech trova i controesempi più piccoli: lo spazio indiscreto con $2$ punti, e lo spazio di Sierpiński $\{0, 1\}$ con gli aperti $\varnothing$, $\{1\}$, $\{0, 1\}$ e $D = \{1\}$.

## La compattificazione

::: proposition prop:aft-stone-cech (Compattificazione di Stone-Čech tramite il teorema generale)
L'inclusione $I \colon \mathsf{CHaus} \to \mathsf{Top}$ ha un aggiunto sinistro $\beta$.
:::

::: proof
Per la @prop:aft-compact-complete, $\mathsf{CHaus}$ è completa e $I$ conserva i limiti. Sia $X$ uno spazio, sia $\kappa = 2^{2^{|X|}}$, e sia $M$ un insieme con $|M| = \kappa$. Sia $\Sigma$ l'insieme delle coppie $(K, f)$ formate da uno spazio compatto di Hausdorff $K$ il cui insieme sottostante è un sottoinsieme di $M$ e da un'applicazione continua $f \colon X \to K$. Una topologia su $A \subseteq M$ è un sottoinsieme di $\mathcal{P}(A)$, dunque $\Sigma$ è un insieme.

Sia $g \colon X \to L$ un'applicazione continua in uno spazio compatto di Hausdorff. Sia $L'$ la chiusura di $g(X)$ in $L$. È compatto per il @thm:tcpt-closed-subset e di Hausdorff come sottospazio, e $g(X)$ è denso in $L'$. Per il @lem:aft-dense-bound, $|L'| \le 2^{2^{|g(X)|}} \le \kappa$. Trasporta la topologia di $L'$ su un sottoinsieme di $M$ tramite una biiezione $\beta'$, e sia $K$ il risultato e $f = \beta' \circ g$. Allora $(K, f) \in \Sigma$, e $g$ è $f$ seguita dall'omeomorfismo $K \to L'$ e dall'inclusione $L' \to L$. Quindi $\Sigma$ è un insieme delle soluzioni in $X$, e il @thm:aft-general fornisce un aggiunto sinistro.
:::

::: lean prop:aft-stone-cech
:::

Per il @thm:adj-unique, questo $\beta X$ è lo spazio della @prop:adj-stone-cech, a meno di un unico omeomorfismo che rispetta le applicazioni da $X$. Le due dimostrazioni usano strumenti diversi. La dimostrazione del Capitolo 6 ha bisogno dell'intervallo $[0, 1]$ e delle applicazioni in esso, e fornisce un modello concreto. La dimostrazione qui ha bisogno solo del teorema di Tychonoff e del @lem:aft-dense-bound, e l'intervallo non compare. La @sec:aft-special fornisce una terza dimostrazione, tramite il teorema speciale del funtore aggiunto, in cui l'intervallo riappare come coseparatore.

Tre casi mostrano cosa fa l'unità $\eta_X \colon X \to \beta X$.

1. Se $X$ è compatto di Hausdorff, allora l'identità di $X$ è una freccia universale da $X$ a $I$, poiché $I$ è piena. Quindi $\eta_X$ è un omeomorfismo, per il @thm:adj-unique.
2. Se $X$ è [[completely-regular-space|completamente regolare]], per esempio uno spazio metrico, allora $\eta_X$ è un'immersione su un sottospazio denso. Questa è la compattificazione di G1, Capitolo 9.
3. Se $X$ è uno spazio indiscreto con due punti, allora ogni applicazione continua da $X$ a uno spazio di Hausdorff è costante. Quindi $\beta X$ è un singolo punto.

::: check chk:aft-stone-cech
1. Dai uno spazio compatto che non è di Hausdorff, e due applicazioni continue in esso il cui equalizzatore non è chiuso.
2. Sia $X = \mathbb{N}$ con la topologia discreta. Quale limite dà il @lem:aft-dense-bound per $|\beta \mathbb{N}|$?
3. Sia $X$ lo spazio di Sierpiński. Descrivi $\beta X$.
:::
