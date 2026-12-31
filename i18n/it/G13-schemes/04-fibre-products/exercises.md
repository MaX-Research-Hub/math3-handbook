---
title: Esercizi
source: content/G13-schemes/04-fibre-products/exercises.md
source_hash: "5d32b3ef"
translator: agent
reviewed_by: ""
---

::: exercise exr:fpr-quadratic-fibres {level=1}
Trova le fibre di $\operatorname{Spec}\mathbb{Z}[x]/(x^2 - 3)$ sopra $2$, $3$, $5$, $11$ e $13$. Dai i punti, i loro campi residui e le loro molteplicità.
:::

::: exercise exr:fpr-characteristics {level=1}
Dimostra che $\operatorname{Spec}\mathbb{Q} \times_{\mathbb{Z}} \operatorname{Spec}\mathbb{F}_p = \varnothing$, una volta con i punti e una volta con gli anelli.
:::

::: exercise exr:fpr-basic-intersection {level=1}
Sia $X = \operatorname{Spec} A$ e $f, g \in A$. Trova $D(f) \times_X D(g)$ dal prodotto tensoriale e confrontalo con $D(f) \cap D(g)$.
:::

::: exercise exr:fpr-gaussian-field {level=1}
Quanti punti ha $\operatorname{Spec}\mathbb{C} \times_{\mathbb{Q}} \operatorname{Spec}\mathbb{Q}(i)$? Trova i loro campi residui.
:::

::: exercise exr:fpr-sum-ideals {level=2}
1. Sia $Z = \operatorname{Spec} A/I$ e $Z' = \operatorname{Spec} A/J$ in $X = \operatorname{Spec} A$. Dimostra che $Z \times_X Z' = \operatorname{Spec} A/(I + J)$.
2. L'ideale $I \cap J$ definisce un sottoschema chiuso, l'*unione* di $Z$ e $Z'$. Dimostra che è l'immagine schematica dell'unione disgiunta $Z \sqcup Z' \to X$.
3. In $\mathbb{A}^2_k$ siano $L_1$, $L_2$ e $D$ le rette $x = 0$, $y = 0$ e $x = y$. Confronta l'intersezione di $D$ con l'unione di $L_1$ e $L_2$ con l'unione di $D \cap L_1$ e $D \cap L_2$.
:::

::: exercise exr:fpr-graph {level=2}
Siano $u, v : X \to Y$ due $S$-morfismi.

1. Dimostra che il grafico di $u$ è il cambio di base della diagonale $\Delta_Y : Y \to Y \times_S Y$ lungo $u \times \mathrm{id}_Y : X \times_S Y \to Y \times_S Y$.
2. Sia $E$ il cambio di base di $\Delta_Y$ lungo $(u, v) : X \to Y \times_S Y$. Dimostra che un morfismo $h : T \to X$ si fattorizza attraverso $E$ esattamente quando $u \circ h = v \circ h$.
3. Sia $Y$ affine e $S$ affine. Dimostra che $E$ è un sottoschema chiuso di $X$. Prendi per $Y$ la retta con due origini e trova un esempio in cui $E$ non è chiuso.
:::

::: exercise exr:fpr-pasting {level=2}
Usa la @prop:lim-pasting.

1. Sia $S' \to S$ un morfismo che manda $s'$ in $s$, e sia $X$ un $S$-schema. Dimostra che $(X_{S'})_{s'} = X_s \times_{\kappa(s)} \operatorname{Spec}\kappa(s')$.
2. Descrivi la fibra di $X \times_S Y \to Y$ sopra $y \in Y$.
3. Una proprietà dei morfismi si conserva per cambio di base e per composizione. Dimostra che per $S$-morfismi $u : X \to X'$ e $v : Y \to Y'$ con questa proprietà, anche $u \times v$ la ha.
:::

::: exercise exr:fpr-chart-of-blowup {level=2}
Sia $k$ un campo e $f : \mathbb{A}^2_k \to \mathbb{A}^2_k$ il morfismo $(x, y) \mapsto (x, xy)$. Sia $P$ un punto del codominio, chiuso o no, con coordinate $a, b \in \kappa(P)$. Trova la fibra sopra $P$. Qual è l'immagine di $f$? È aperta, chiusa o nessuna delle due?
:::

::: exercise exr:fpr-surjective {level=2}
1. Dimostra che un cambio di base di un morfismo suriettivo è suriettivo.
2. Sia $S' \to S$ suriettivo, e sia $X_{S'} \to S'$ suriettivo. Dimostra che $X \to S$ è suriettivo.
3. Trova un morfismo che è biiettivo sui punti e tale che un suo cambio di base sia uno schema non vuoto le cui fibre hanno tutte due punti.
:::

::: exercise exr:fpr-universally-injective {level=3}
Un morfismo $f : X \to S$ è *universalmente iniettivo* se ogni cambio di base di $f$ è iniettivo.

1. Dimostra che $\operatorname{Spec}\mathbb{C} \to \operatorname{Spec}\mathbb{R}$ è iniettivo ma non universalmente iniettivo.
2. Dimostra che queste condizioni sono equivalenti. (a) $f$ è universalmente iniettivo. (b) Per ogni campo $K$ l'applicazione $X(K) \to S(K)$ è iniettiva. (c) $f$ è iniettiva, e per ogni $x \in X$ e $a \in \kappa(x)$ esiste $n \ge 0$ con $a^{q^n} \in \kappa(f(x))$. Qui $q$ è la caratteristica di $\kappa(x)$ se questa è positiva, e $q = 1$ altrimenti.
:::

::: exercise exr:fpr-dvr-ideal {level=3}
Sia $R$ un anello di valutazione discreta con campo delle frazioni $K$. Sia $X = \operatorname{Spec} R$, con il punto generico $\eta$ e il punto chiuso $x$.

1. Dimostra che $\mathcal{I}(X) = 0$, $\mathcal{I}(\{\eta\}) = K$ e $\mathcal{I}(\varnothing) = 0$ definiscono un fascio di ideali in $\mathcal{O}_X$.
2. Trova le spighe di $\mathcal{O}_X/\mathcal{I}$ e l'insieme $Z$ dei punti dove non sono $0$. Dimostra che $Z$ con la restrizione di questo fascio non è uno schema.
3. Trova tutti i fasci di ideali su $X$ che sono nucleo di $\mathcal{O}_X \to i_*\mathcal{O}_Z$ per un'immersione chiusa $i : Z \to X$.
:::

::: exercise exr:fpr-separable {level=3}
Sia $K$ un'estensione di $k$ di grado finito. Dimostra che $K \otimes_k \overline{k}$ è ridotto esattamente quando $K$ è separabile su $k$. Dimostra che il numero di punti di $\operatorname{Spec}(K \otimes_k \overline{k})$ è il grado separabile $[K : k]_s$. Qual è l'anello per $k = \mathbb{F}_p(t)$ e $K = k(t^{1/p})$?
:::

::: exercise exr:fpr-rational-connected {level=3}
Sia $X$ uno schema connesso su un campo $k$ con un punto $k$-razionale $x_0$. Dimostra che $X$ è geometricamente connesso. Dimostra prima che $X_K \to X$ è un'applicazione aperta per ogni estensione $K$ di $k$, e un'applicazione chiusa se $K$ è algebrica su $k$.
:::

::: exercise exr:fpr-circle-line {level=3}
Sia $C$ la circonferenza $x^2 + y^2 = 1$ su $\mathbb{Q}$.

1. Usa l'@eq:fpr-circle-lines per dimostrare che $C$ è isomorfo a $\mathbb{P}^1_{\mathbb{Q}}$ privato di un punto chiuso il cui campo residuo è $\mathbb{Q}(i)$.
2. Dimostra che $C$ non è isomorfo a un sottoschema aperto di $\mathbb{A}^1_{\mathbb{Q}}$, ma che $C_{\mathbb{Q}(i)}$ è isomorfo a un sottoschema aperto di $\mathbb{A}^1_{\mathbb{Q}(i)}$.
:::

::: exercise exr:fpr-thickenings {level=3}
Sia $k$ un campo, $T = \bigsqcup_{n \ge 1}\operatorname{Spec} k[x]/(x^n)$, e $g : T \to \mathbb{A}^1_k$ il morfismo che è un'immersione chiusa su ogni componente. Dimostra che $\mathbb{A}^1_k$ è l'unico sottoschema chiuso di $\mathbb{A}^1_k$ attraverso cui $g$ si fattorizza. Qual è la chiusura di $g(T)$? Dove non funziona la dimostrazione della @prop:fpr-image?
:::

::: exercise exr:fpr-field-dimension {level=4 source=sharp1977}
Siano $K$ e $L$ estensioni di $k$ con gradi di trascendenza $m$ e $n$, finiti o infiniti. Dimostra che $\dim(K \otimes_k L) = \min(m, n)$, dove la dimensione è $\infty$ se $m$ e $n$ sono infiniti. Confronta con la dimensione di $\mathbb{A}^1_k \times_k \mathbb{A}^1_k$ e con i suoi punti sopra la coppia di punti generici.
:::

::: exercise exr:fpr-frequencies {level=2 compute=true}
Usa l'@alg:fpr-fibre per $f = x^3 - x - 1$ e tutti i numeri primi $p < 1000$ diversi da $23$. Con quale frequenza appare ciascuna delle tre forme della fibra? Confronta le frequenze con i numeri dei tre tipi di ciclo nel gruppo $S_3$.
:::

::: exercise exr:fpr-lean {level=2 lean=true}
Enuncia e dimostra il @lem:fpr-affine in Lean. Mathlib sa che il prodotto tensoriale è un pushout di anelli commutativi.
:::

::: lean exr:fpr-lean
:::

## Discutiamone

1. Spiega a un amico perché il prodotto di due rette ha punti che non sono coppie. Usa una coppia di numeri trascendenti.
2. «Il numero di soluzioni modulo $4$» e «la fibra sopra $2$» vengono entrambi dalla circonferenza $C$. Che cosa sa ciascuno di essi che l'altro non sa?
3. Due circonferenze con centri diversi nel piano su $\mathbb{R}$ possono incontrarsi in due punti, toccarsi o non incontrarsi. In che cosa le intersezioni come schemi differiscono, e che cosa hanno in comune?

Progetto: disegna le fibre di $\operatorname{Spec}\mathbb{Z}[x]/(f)$ per tre polinomi di grado $4$ sopra i primi minori di $100$. Trova i primi con una fibra non ridotta e confrontali con il discriminante.
