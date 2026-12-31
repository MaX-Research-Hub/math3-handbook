---
title: Omologia singolare
source: content/G5-algebraic-topology/06-singular-homology/04-shom-singular.md
source_hash: "2856893a"
translator: agent
reviewed_by: ""
---

L'omologia simpliciale richiede una suddivisione dello spazio in simplessi, e non è chiaro che due suddivisioni diano gli stessi gruppi. L'omologia singolare prende in una volta tutte le applicazioni di simplessi nello spazio. Non richiede alcuna scelta, quindi è fin da subito un invariante dello spazio, e le applicazioni continue agiscono su di essa. Il prezzo è la dimensione: i gruppi di catene sono liberi su insiemi non numerabili, e non possiamo usarli per calcolare direttamente.

## Catene singolari

::: definition def:shom-singular (Omologia singolare)
Sia $X$ uno spazio. Un **simplesso singolare** di dimensione $n$ in $X$ è un'applicazione $\sigma \colon \Delta^n \to X$. Il gruppo abeliano libero $C_n(X)$ con i simplessi singolari di grado $n$ come base è il gruppo delle **catene singolari** di grado $n$. Il bordo di un simplesso singolare è
$$ \partial \sigma = \sum_{i=0}^{n} (-1)^i \, \sigma \circ \delta_i , $$ {#eq:shom-singular-boundary}
esteso alle catene per linearità, e $C_n(X) = 0$ per $n < 0$. L'**omologia singolare** di $X$ è $H_n(X) = H_n(C(X))$.
:::

Qui un'applicazione è una funzione continua, come nel Capitolo 1. Il simplesso singolare non deve essere iniettivo: un'applicazione costante $\Delta^n \to X$ è un simplesso singolare. Gli insiemi $X_n$ di simplessi singolari di grado $n$, con $d_i \sigma = \sigma \circ \delta_i$, soddisfano @eq:shom-delta-identity. Infatti per $i < j$, @eq:shom-face-identity dà
$$ d_i d_j \sigma = \sigma \circ \delta_j \circ \delta_i = \sigma \circ \delta_i \circ \delta_{j-1} = d_{j-1} d_i \sigma . $$
Quindi la @prop:shom-dd dà $\partial \partial = 0$, e $C(X)$ è un complesso di catene.

Un simplesso singolare di grado $1$ è un cammino. Identifichiamo $\Delta^1$ con $I = [0, 1]$ con $(1 - s, s) \leftrightarrow s$. Allora $\delta_0$ manda il punto $\Delta^0$ in $e_1 = 1$ e $\delta_1$ lo manda in $e_0 = 0$. Quindi un cammino $f$ da $x$ a $y$ ha bordo $\partial f = y - x$, dove scriviamo un punto per il simplesso singolare di grado $0$ con quel valore. Un laccio è un $1$-ciclo. Un simplesso singolare di grado $2$ $\tau$ ha tre lati $\tau \circ \delta_0$, $\tau \circ \delta_1$ e $\tau \circ \delta_2$, che sono cammini da $\tau(e_1)$ a $\tau(e_2)$, da $\tau(e_0)$ a $\tau(e_2)$ e da $\tau(e_0)$ a $\tau(e_1)$.

## Applicazioni indotte

Sia $f \colon X \to Y$ un'applicazione. Manda ogni simplesso singolare $\sigma$ in $X$ nel simplesso singolare $f \circ \sigma$ in $Y$. Estendi questa applicazione per linearità a $f_\sharp \colon C_n(X) \to C_n(Y)$.

::: lemma lem:shom-functor (Le applicazioni agiscono sull'omologia)
L'applicazione $f_\sharp$ è un'applicazione di catene. Quindi $f$ induce omomorfismi $f_* \colon H_n(X) \to H_n(Y)$. Per le applicazioni $f \colon X \to Y$ e $g \colon Y \to Z$ vale $(g \circ f)_* = g_* \circ f_*$, e $(\mathrm{id}_X)_* = \mathrm{id}$.
:::

::: proof
Per un simplesso singolare $\sigma$,
$$ \partial f_\sharp \sigma = \sum_i (-1)^i f \circ \sigma \circ \delta_i = f_\sharp \partial \sigma . $$
Quindi $f_\sharp$ è un'applicazione di catene, e la @prop:shom-chain-map-homology dà $f_*$. Inoltre $(g \circ f)_\sharp = g_\sharp \circ f_\sharp$ e $(\mathrm{id}_X)_\sharp = \mathrm{id}$ valgono su ogni simplesso, quindi sulle catene, e passano all'omologia per la @prop:shom-chain-map-homology.
:::

Quindi spazi omeomorfi hanno gruppi di omologia isomorfi: se $f$ ha l'inversa $g$, allora $g_* f_* = \mathrm{id}$ e $f_* g_* = \mathrm{id}$. Nel linguaggio delle categorie, $H_n$ è un funtore dagli spazi topologici ai gruppi abeliani, come $\pi_1$ è un funtore dagli spazi puntati ai gruppi (@def:fgrp-induced).

## Componenti per archi

L'immagine di un simplesso singolare è connessa per archi, poiché $\Delta^n$ è convesso. Quindi sta in una componente per archi di $X$ (@def:tcon-path-component). Questo scinde il complesso di catene.

::: lemma lem:shom-components (L'omologia si spezza sulle componenti per archi) {lean="none: this library has not stated it yet"}
Siano $X_\alpha$ le componenti per archi di $X$, e $i_\alpha \colon X_\alpha \to X$ le inclusioni. Allora le applicazioni $(i_\alpha)_*$ danno un isomorfismo
$$ \bigoplus_\alpha H_n(X_\alpha) \cong H_n(X) . $$
:::

::: proof
Ogni simplesso singolare in $X$ sta in esattamente un $X_\alpha$, quindi $C_n(X) = \bigoplus_\alpha C_n(X_\alpha)$. Il bordo di un simplesso in $X_\alpha$ è una catena in $X_\alpha$, quindi $\partial$ rispetta la scomposizione. I cicli e i bordi si spezzano nello stesso modo, e così anche il loro quoziente.
:::

::: theorem thm:shom-h0 (Omologia in grado zero)
Per ogni spazio $X$, $H_0(X)$ è il gruppo abeliano libero con un elemento di base per ogni componente per archi di $X$. Due punti hanno la stessa classe in $H_0(X)$ esattamente quando stanno nella stessa componente per archi.
:::

::: proof
Per il @lem:shom-components possiamo supporre che $X$ sia connesso per archi e non vuoto. Ogni catena di grado $0$ è un ciclo, poiché $C_{-1}(X) = 0$. Definisci $\varepsilon \colon C_0(X) \to \mathbb{Z}$ ponendo $\varepsilon(\sum_x m_x x) = \sum_x m_x$. È suriettiva. Per un cammino $f$ ottieni $\varepsilon(\partial f) = \varepsilon(y - x) = 0$, quindi $B_0(X) \subseteq \ker \varepsilon$.

Fissa un punto $x_0$. Per ogni punto $x$ scegli un cammino $\gamma_x$ da $x_0$ a $x$. Una catena $c = \sum_x m_x x$ in $\ker \varepsilon$ è
$$ c = \sum_x m_x x - \Big( \sum_x m_x \Big) x_0 = \sum_x m_x (x - x_0) = \partial \Big( \sum_x m_x \gamma_x \Big) . $$
Quindi $\ker \varepsilon = B_0(X)$, e $\varepsilon$ induce un isomorfismo $H_0(X) \cong \mathbb{Z}$, che manda la classe di ogni punto in $1$.
:::

Per esempio, un insieme di tre punti con la topologia discreta ha tre componenti per archi, quindi $H_0 \cong \mathbb{Z}^3$. La curva sinusoidale del topologo di G1 è connessa ma ha due componenti per archi, quindi $H_0 \cong \mathbb{Z}^2$. L'omologia vede le componenti per archi, non le componenti.

## L'omologia di un punto

::: theorem thm:shom-point (L'omologia di un punto)
Per uno spazio con un punto $P$, $H_0(P) \cong \mathbb{Z}$ e $H_n(P) = 0$ per $n \ne 0$.
:::

::: proof
In ogni grado $n \ge 0$ esiste esattamente un simplesso singolare, l'applicazione costante $\sigma_n$. Quindi $C_n(P) = \mathbb{Z} \sigma_n$. Ogni faccia di $\sigma_n$ è $\sigma_{n-1}$, quindi
$$ \partial \sigma_n = \sum_{i=0}^{n} (-1)^i \sigma_{n-1} = \begin{cases} \sigma_{n-1} & n \ge 2 \text{ pari} , \\ 0 & n \text{ dispari} . \end{cases} $$
Il complesso è
$$ \cdots \xrightarrow{\ 1\ } \mathbb{Z} \xrightarrow{\ 0\ } \mathbb{Z} \xrightarrow{\ 1\ } \mathbb{Z} \xrightarrow{\ 0\ } \mathbb{Z} \to 0 , $$
con $\partial_1 = 0$, $\partial_2 = 1$, $\partial_3 = 0$, e così via. Per $n$ dispari ottieni $\ker \partial_n = \mathbb{Z}$ e $\operatorname{im} \partial_{n+1} = \mathbb{Z}$, quindi $H_n = 0$. Per $n$ pari con $n \ge 2$ ottieni $\ker \partial_n = 0$. In grado $0$, $\ker \partial_0 = \mathbb{Z}$ e $\operatorname{im} \partial_1 = 0$, quindi $H_0 = \mathbb{Z}$.
:::

## Omologia ridotta

Il gruppo $\mathbb{Z}$ in grado $0$ di un punto è un fastidio: uno spazio ha omologia niente in tutti i gradi solo se è vuoto. L'omologia ridotta elimina questo fastidio.

::: definition def:shom-reduced (Omologia ridotta) {lean="none: Mathlib has singular homology, but not reduced homology"}
Sia $X$ uno spazio non vuoto. Il complesso di catene aumentato $\tilde{C}(X)$ coincide con $C(X)$ in ogni grado $n \ne -1$, e ha $\tilde{C}_{-1}(X) = \mathbb{Z}$, con l'aumentazione $\varepsilon \colon C_0(X) \to \mathbb{Z}$, $\varepsilon(\sum m_x x) = \sum m_x$, come $\partial_0$. La sua omologia è l'**omologia ridotta** $\tilde{H}_n(X)$ di $X$.
:::

Il complesso è un complesso di catene, poiché $\varepsilon \partial_1 = 0$ per la dimostrazione del @thm:shom-h0. Differisce da $C(X)$ solo nei gradi $0$ e $-1$. Quindi $\tilde{H}_n(X) = H_n(X)$ per $n \ge 1$, e $\tilde{H}_0(X) = \ker \varepsilon / B_0(X)$. L'applicazione $\varepsilon$ è suriettiva, quindi $\tilde{H}_{-1}(X) = 0$. La successione $0 \to \tilde{H}_0(X) \to H_0(X) \to \mathbb{Z} \to 0$ è esatta, e si spezza poiché $\mathbb{Z}$ è libero: la classe di un punto va in $1$. Quindi
$$ H_0(X) \cong \tilde{H}_0(X) \oplus \mathbb{Z} . $$
Per il @thm:shom-h0, $\tilde{H}_0(X)$ è libero di rango pari al numero delle componenti per archi meno uno. Per il @thm:shom-point, $\tilde{H}_n(P) = 0$ per ogni $n$. Un'applicazione $f \colon X \to Y$ soddisfa $\varepsilon \circ f_\sharp = \varepsilon$, quindi induce anche applicazioni sull'omologia ridotta.

## Il simplesso singolare

Gli insiemi $X_n$ di simplessi singolari con le applicazioni faccia $d_i$ formano un complesso Delta $S(X)$. Hanno una struttura più ricca. L'applicazione $s_i \colon \Delta^{n+1} \to \Delta^n$ che somma le coordinate nei posti $i$ e $i + 1$ dà le degenerazioni $\sigma \mapsto \sigma \circ s_i$ da $X_n$ a $X_{n+1}$. Gli insiemi con facce e degenerazioni che soddisfano le identità proprie di queste applicazioni formano un insieme simpliciale, e $S(X)$ è l'insieme simpliciale singolare di $X$. F6 studia gli insiemi simpliciali come funtori su una categoria di insiemi finiti ordinati.

Lo spazio $|S(X)|$ del complesso Delta $S(X)$ ha un $n$-simplesso per ogni applicazione $\Delta^n \to X$. Le applicazioni $\sigma$ definiscono un'applicazione $|S(X)| \to X$, $[\sigma, t] \mapsto \sigma(t)$. Si può dimostrare che questa applicazione induce isomorfismi su tutti i gruppi di omotopia, cosicché ogni spazio topologico è, a meno di queste applicazioni, lo spazio di un complesso Delta.

Un secondo ponte tra spazi topologici e complessi è il nervo di un ricoprimento aperto. Sia $\mathcal{U}$ un ricoprimento aperto di $X$. Il suo nervo è il complesso simpliciale sull'insieme $\mathcal{U}$ i cui simplessi sono le famiglie finite non vuote con un punto comune. Per esempio, ricopri $S^1$ con tre archi aperti, in modo che ognuno incontri gli altri due ma nessun punto sia comune a tutti e tre. Il nervo è il bordo di un triangolo, cioè una circonferenza. Supponi che il ricoprimento sia finito, e che $X$ sia paracompatto, per esempio uno spazio metrico. Quando tutte le intersezioni finite non vuote degli insiemi del ricoprimento sono contraibili, lo spazio del nervo ha lo stesso tipo omotopico di $X$. Questo è il teorema del nervo, che citiamo [@hatcher2002, Corollario 4G.3]. F6 torna ai nervi delle categorie.

::: check chk:shom-singular
1. Sia $\sigma \colon \Delta^2 \to X$ costante con valore $x$. Calcola $\partial \sigma$.
2. Quanto vale $H_0$ del sottospazio $\{ 0 \} \cup [1, 2] \cup \{ 1/n : n \ge 2 \}$ di $\mathbb{R}$? Dai il suo rango come cardinalità.
3. Sia $X$ l'unione di due circonferenze disgiunte. Quanto vale $\tilde{H}_0(X)$?
:::
