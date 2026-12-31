---
title: Invarianza per omotopia
source: content/G5-algebraic-topology/06-singular-homology/05-shom-invariance.md
source_hash: "de9b89a3"
translator: agent
reviewed_by: ""
---

Il gruppo fondamentale non cambia con un'equivalenza omotopica (@thm:fgrp-homotopy-invariance). L'omologia ha la stessa proprietà, ed è lo strumento principale per calcolare l'omologia singolare senza elencare i simplessi singolari. La dimostrazione taglia un prisma in simplessi e trasforma un'omotopia in un'omotopia di catene.

## Il prisma

Sia $F \colon X \times I \to Y$ un'omotopia da $f$ a $g$, cioè $F(x, 0) = f(x)$ e $F(x, 1) = g(x)$. Un simplesso singolare $\sigma \colon \Delta^n \to X$ dà l'applicazione $F \circ (\sigma \times \mathrm{id}) \colon \Delta^n \times I \to Y$. La sua base inferiore è $f \circ \sigma$ e la sua base superiore è $g \circ \sigma$. Il prisma $\Delta^n \times I$ non è un simplesso, ma è l'unione di $n + 1$ simplessi di dimensione $n + 1$ (@fig:shom-prism).

Poni $v_i = (e_i, 0)$ e $w_i = (e_i, 1)$ in $\mathbb{R}^{n+1} \times \mathbb{R}$, i vertici della base inferiore e di quella superiore. Per $0 \le i \le n$ l'applicazione affine $[v_0, \ldots, v_i, w_i, \ldots, w_n] \colon \Delta^{n+1} \to \Delta^n \times I$ sale dalla base inferiore a quella superiore lungo il lato verticale sopra $e_i$. La sua immagine sta nel prisma, poiché il prisma è convesso.

::: figure fig:shom-prism {fig=g5-shom-prism width=0.9}
I prismi $\Delta^1 \times I$ e $\Delta^2 \times I$ tagliati in simplessi. A sinistra i due triangoli $[v_0, w_0, w_1]$ e $[v_0, v_1, w_1]$. A destra i tre tetraedri $[v_0, w_0, w_1, w_2]$, $[v_0, v_1, w_1, w_2]$ e $[v_0, v_1, v_2, w_2]$, ognuno ombreggiato nella sua copia del prisma.
:::

::: proposition prop:shom-prism (L'operatore prisma) {lean="none: Mathlib has the chain homotopy of a homotopy, but not its formula by the prism operator"}
Sia $F \colon X \times I \to Y$ un'omotopia da $f$ a $g$. Per un simplesso singolare $\sigma \colon \Delta^n \to X$ poni
$$ P \sigma = \sum_{i=0}^{n} (-1)^i \, F \circ (\sigma \times \mathrm{id}) \circ [v_0, \ldots, v_i, w_i, \ldots, w_n] , $$ {#eq:shom-prism}
ed estendi $P$ alle catene per linearità. Allora $P \colon C_n(X) \to C_{n+1}(Y)$ soddisfa
$$ \partial P + P \partial = g_\sharp - f_\sharp . $$
Quindi $P$ è un'omotopia di catene da $f_\sharp$ a $g_\sharp$.
:::

::: proof
Fissa $\sigma$, e scrivi $[u_0, \ldots, u_k]$ per il simplesso singolare $F \circ (\sigma \times \mathrm{id}) \circ [u_0, \ldots, u_k]$. Il simplesso $[v_0, \ldots, v_i, w_i, \ldots, w_n]$ ha $n + 2$ vertici. Se ometti $v_j$ con $j \le i$ ottieni la faccia numero $j$, e se ometti $w_j$ con $j \ge i$ ottieni la faccia numero $j + 1$. Quindi
$$ \partial P \sigma = \sum_{j \le i} (-1)^{i+j} [v_0, \ldots, \hat{v}_j, \ldots, v_i, w_i, \ldots, w_n] + \sum_{j \ge i} (-1)^{i+j+1} [v_0, \ldots, v_i, w_i, \ldots, \hat{w}_j, \ldots, w_n] . $$
Prendi prima i termini con $j = i$. La prima somma dà $[v_0, \ldots, v_{i-1}, w_i, \ldots, w_n]$ con segno $+1$, e la seconda dà $[v_0, \ldots, v_i, w_{i+1}, \ldots, w_n]$ con segno $-1$. Il termine della prima somma con indice $i \ge 1$ si cancella con il termine della seconda somma con indice $i - 1$. Restano due termini: $[w_0, \ldots, w_n] = g \circ \sigma$ per $i = 0$, e $-[v_0, \ldots, v_n] = -f \circ \sigma$ per $i = n$.

Ora calcola $P \partial \sigma = \sum_j (-1)^j P(\sigma \circ \delta_j)$. L'applicazione $\delta_j \times \mathrm{id}$ manda i vertici di $\Delta^{n-1} \times I$ in quelli di $\Delta^n \times I$ diversi da $v_j$ e $w_j$. Quindi $P(\sigma \circ \delta_j)$ è la somma su $k$ di $(-1)^k$ volte $[v_0, \ldots, v_k, w_k, \ldots, \hat{w}_j, \ldots, w_n]$ per $k < j$, e $[v_0, \ldots, \hat{v}_j, \ldots, v_{k+1}, w_{k+1}, \ldots, w_n]$ per $k \ge j$. Ponendo $i = k$ nel primo caso e $i = k + 1$ nel secondo,
$$ P \partial \sigma = \sum_{i < j} (-1)^{i+j} [v_0, \ldots, v_i, w_i, \ldots, \hat{w}_j, \ldots, w_n] + \sum_{j < i} (-1)^{i+j-1} [v_0, \ldots, \hat{v}_j, \ldots, v_i, w_i, \ldots, w_n] . $$
Questi sono i termini di $\partial P \sigma$ con $j \ne i$, ognuno con segno opposto. Quindi $\partial P \sigma = g \circ \sigma - f \circ \sigma - P \partial \sigma$.
:::

Nei gradi bassi la formula è visibile. Per un punto $x$, un $0$-simplesso singolare, $P x$ è il cammino $t \mapsto F(x, t)$ da $f(x)$ a $g(x)$, e $\partial P x = g(x) - f(x)$. Per un cammino $\sigma$, $P \sigma$ è il quadrato $F \circ (\sigma \times \mathrm{id})$ tagliato nei triangoli $[v_0, w_0, w_1]$ e $[v_0, v_1, w_1]$, con i segni $+1$ e $-1$. Il suo bordo è il lato superiore $g \circ \sigma$, meno il lato inferiore $f \circ \sigma$, più il lato sinistro $[v_0, w_0]$, meno il lato destro $[v_1, w_1]$. Le diagonali si cancellano. I due lati verticali danno $[v_0, w_0] - [v_1, w_1] = -P(\partial \sigma)$.

## Applicazioni omotope

::: theorem thm:shom-homotopy-invariance (Invarianza per omotopia)
Se $f, g \colon X \to Y$ sono omotope, allora $f_* = g_* \colon H_n(X) \to H_n(Y)$ per ogni $n$, e lo stesso vale per l'omologia ridotta. Se $f \colon X \to Y$ è un'equivalenza omotopica, allora $f_* \colon H_n(X) \to H_n(Y)$ è un isomorfismo per ogni $n$, e così pure $f_* \colon \tilde{H}_n(X) \to \tilde{H}_n(Y)$.
:::

::: proof
Per la @prop:shom-prism le applicazioni di catene $f_\sharp$ e $g_\sharp$ sono omotope come applicazioni di catene, quindi $f_* = g_*$ per la @prop:shom-chain-homotopy. Per l'omologia ridotta, usa $P$ nei gradi $n \ge 0$ e l'applicazione nulla $\tilde{C}_{-1}(X) \to C_0(Y)$ nel grado $-1$. Nel grado $-1$ sia $f_\sharp$ sia $g_\sharp$ sono l'identità di $\mathbb{Z}$, e tutti e due i membri dell'identità sono $0$. Nel grado $0$ l'identità è $\partial P x = g(x) - f(x)$, che vale.

Sia $g \colon Y \to X$ un'inversa omotopica di $f$ (@def:htpy-equivalence). Allora $g \circ f \simeq \mathrm{id}_X$ e $f \circ g \simeq \mathrm{id}_Y$. Per la prima parte e per il @lem:shom-functor, $g_* f_* = (g \circ f)_* = \mathrm{id}$ e $f_* g_* = \mathrm{id}$. Quindi $f_*$ è un isomorfismo con inversa $g_*$. Le applicazioni sull'omologia ridotta sono anch'esse funtoriali, poiché $(g \circ f)_\sharp = g_\sharp f_\sharp$ sui complessi aumentati. Quindi lo stesso argomento, con la prima parte per l'omologia ridotta, dà l'isomorfismo su $\tilde{H}_n$.
:::

::: corollary cor:shom-contractible (Spazi contraibili)
Se $X$ è contraibile, allora $\tilde{H}_n(X) = 0$ per ogni $n$. Quindi $H_0(X) \cong \mathbb{Z}$ e $H_n(X) = 0$ per $n \ge 1$.
:::

::: proof
Uno spazio contraibile è omotopicamente equivalente a un punto $P$ (@def:htpy-contractible). Per il @thm:shom-homotopy-invariance la sua omologia ridotta è quella di $P$, che è $0$ per il @thm:shom-point.
:::

## Esempi

Ogni sottoinsieme convesso non vuoto di $\mathbb{R}^n$ è contraibile per la @prop:htpy-convex. Quindi $\mathbb{R}^n$, il disco $D^n$ e il simplesso $\Delta^n$ hanno l'omologia di un punto. Lo stesso vale per ogni cono $C X$ (@prop:htpy-cone-contractible), e per la sfera infinita $S^\infty$ (@prop:cw-s-infinity), benché contenga tutte le sfere $S^n$.

Una retrazione per deformazione è un'equivalenza omotopica (@lem:htpy-deformation-equivalence). Lo spazio bucato $\mathbb{R}^n \setminus \{ 0 \}$ si retrae su $S^{n-1}$ (@prop:htpy-punctured-space), quindi $H_k(\mathbb{R}^n \setminus \{ 0 \}) \cong H_k(S^{n-1})$ per ogni $k$. il nastro di Möbius si retrae sulla sua circonferenza mediana (@ex:htpy-mobius), quindi ha l'omologia di $S^1$. Il grafo theta e la figura a otto hanno lo stesso tipo omotopico (@prop:htpy-theta), quindi hanno la stessa omologia, che la @sec:shom-examples ha calcolato per il grafo theta. Il cilindro di applicazione di un'applicazione $f \colon X \to Y$ si retrae su $Y$ (@thm:htpy-mapping-cylinder), quindi ha l'omologia di $Y$.

Il teorema dà un criterio per il tipo omotopico. Due spazi con gruppi di omologia diversi hanno tipi omotopici diversi, e in particolare non sono omeomorfi. Non conosciamo ancora l'omologia singolare di $S^1$ o $S^2$. La Sezione 6.6 dà $H_1(S^1) \cong \mathbb{Z}$ da $\pi_1$. Il Capitolo 7 calcola $H_n(S^k)$ per ogni $n$ e $k$ per escissione, e trova che $\tilde{H}_n(S^k)$ è $\mathbb{Z}$ per $n = k$ e $0$ altrimenti. Allora due sfere di dimensioni diverse non hanno mai lo stesso tipo omotopico, e nessuna sfera è contraibile.

::: check chk:shom-invariance
1. Per un punto $x$ e un'omotopia $F$, cos'è $P x$, e cos'è $\partial P x$?
2. Scrivi $P \sigma$ per un $1$-simplesso singolare $\sigma$ come somma di due $2$-simplessi singolari con segni.
3. Usa il @cor:shom-contractible per trovare l'omologia del cono sulla circonferenza.
:::
