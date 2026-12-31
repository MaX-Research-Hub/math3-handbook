---
title: Sottovarietà regolari
source: content/G4-manifolds/03-submersions-immersions/04-sie-submanifolds.md
source_hash: "b26fde05"
translator: agent
reviewed_by: ""
---

Un sottoinsieme di una varietà può essere a sua volta una varietà in due modi. Può portare una struttura liscia per cui l'inclusione è un embedding, oppure può avere, in carte opportune della varietà grande, l'aspetto di un pezzo piatto $\mathbb{R}^k \times 0$ di $\mathbb{R}^m$. Il teorema principale di questa sezione dice che i due punti di vista coincidono e che la struttura liscia è unica.

## Carte adattate

Sia $M$ una varietà di dimensione $m$ e sia $0 \le k \le m$. Indichiamo con $\pi \colon \mathbb{R}^m \to \mathbb{R}^k$ la proiezione sulle prime $k$ coordinate e con $\mathbb{R}^k \times 0$ l'insieme dei punti le cui ultime $m - k$ coordinate sono $0$.

::: definition def:sie-slice-chart (Carta adattata)
Sia $S \subseteq M$. Una **carta adattata** per $S$, di dimensione $k$, è una carta $(U, \varphi)$ di $M$ tale che
$$ \varphi(U \cap S) = \varphi(U) \cap (\mathbb{R}^k \times 0) . $$ {#eq:sie-slice}
:::

::: lean def:sie-slice-chart
:::

In una carta adattata, $S$ è l'insieme dei punti in cui le ultime $m - k$ coordinate si annullano. La circonferenza unitaria $S^1 \subseteq \mathbb{R}^2$ ha la carta adattata $\varphi(x, y) = (\theta, r - 1)$ sul piano privato della semiretta $\{(x, 0) : x \le 0\}$, dove $(r, \theta)$ sono le coordinate polari con $-\pi < \theta < \pi$. La circonferenza è l'insieme $r - 1 = 0$. La @fig:sie-slice la rappresenta.

::: figure fig:sie-slice {fig=g4-sie-slice width=1.0}
Una carta adattata per la circonferenza. (a) La griglia polare su una corona circolare attorno a $S^1$, con la circonferenza più spessa. (b) La carta $\varphi = (\theta, r - 1)$ la manda in un rettangolo e la circonferenza nel segmento sull'asse $r - 1 = 0$.
:::

::: definition def:sie-embedded-submanifold (Sottovarietà regolare)
Una **sottovarietà regolare** di $M$ di dimensione $k$ è un sottoinsieme $S \subseteq M$, munito della topologia di sottospazio e di una struttura liscia di dimensione $k$, tale che l'inclusione $\iota \colon S \to M$ sia un embedding liscio. La sua codimensione è $m - k$.
:::

::: lean def:sie-embedded-submanifold
:::

In inglese si chiamano «embedded submanifolds», e altri libri le chiamano semplicemente sottovarietà. La topologia di sottospazio fa parte della definizione, quindi l'inclusione è automaticamente un omeomorfismo sulla sua immagine, e la condizione è che $\iota$ sia un'immersione.

## Teorema della carta adattata

::: theorem thm:sie-slice-chart (Carte adattate) {lean="none: the proof needs the inverse function theorem for manifolds, which Mathlib does not have"}
Sia $M$ una varietà di dimensione $m$, sia $S \subseteq M$ e sia $0 \le k \le m$.

1. Se $S$ è una sottovarietà regolare di dimensione $k$, ogni punto di $S$ appartiene al dominio di una carta adattata per $S$ di dimensione $k$.
2. Supponi che ogni punto di $S$ appartenga al dominio di una carta adattata di dimensione $k$. Allora $S$, con la topologia di sottospazio, ha esattamente una struttura liscia che la rende una sottovarietà regolare di dimensione $k$. Le sue carte includono le applicazioni $\pi \circ \varphi|_{U \cap S}$ per le carte adattate $(U, \varphi)$.
:::

::: proof
*Parte 1.* Sia $p \in S$. L'inclusione $\iota$ è un'immersione, quindi per il @cor:sie-local-forms esistono una carta $(U_0, \varphi_0)$ di $S$ in $p$ e una carta $(V, \psi)$ di $M$ in $p$ con $U_0 \subseteq V$ e $\psi \circ \varphi_0^{-1}(\mathbf{x}) = (\mathbf{x}, \mathbf{0})$ per $\mathbf{x} \in A = \varphi_0(U_0)$. Poiché $S$ ha la topologia di sottospazio, $U_0 = W \cap S$ per un insieme aperto $W$ di $M$. Sia $V' = V \cap W \cap \psi^{-1}(A \times \mathbb{R}^{m-k})$. Un punto $q \in V' \cap S$ appartiene a $W \cap S = U_0$, quindi $\psi(q) = (\varphi_0(q), \mathbf{0}) \in \mathbb{R}^k \times 0$. Viceversa, se $(\mathbf{x}, \mathbf{0}) \in \psi(V')$, allora $\mathbf{x} \in A$ e $\psi^{-1}(\mathbf{x}, \mathbf{0}) = \varphi_0^{-1}(\mathbf{x}) \in S$. Quindi $(V', \psi|_{V'})$ è una carta adattata.

*Parte 2, esistenza.* Dai a $S$ la topologia di sottospazio. È di Hausdorff e a base numerabile, perché lo è $M$. Per una carta adattata $(U, \varphi)$, l'applicazione $\hat\varphi = \pi \circ \varphi|_{U \cap S}$ è una biiezione dell'insieme aperto $U \cap S$ di $S$ sull'insieme $\hat{A} = \{ \mathbf{x} : (\mathbf{x}, \mathbf{0}) \in \varphi(U) \}$, che è aperto in $\mathbb{R}^k$. È continua, e la sua inversa $\mathbf{x} \mapsto \varphi^{-1}(\mathbf{x}, \mathbf{0})$ è continua, quindi è un omeomorfismo. Per due carte adattate, l'applicazione di transizione è
$$ \hat\psi \circ \hat\varphi^{-1}(\mathbf{x}) = \pi \circ \psi \circ \varphi^{-1}(\mathbf{x}, \mathbf{0}) , $$
una composizione di applicazioni lisce. Quindi le applicazioni $\hat\varphi$ formano un atlante liscio, che sta in un atlante massimale per il @thm:smf-maximal-atlas. Nelle carte $\hat\varphi$ e $\varphi$, l'inclusione ha rappresentante locale $\mathbf{x} \mapsto (\mathbf{x}, \mathbf{0})$, di rango $k$. Quindi $\iota$ è un'immersione e un omeomorfismo sulla sua immagine, quindi un embedding liscio.

*Parte 2, unicità.* Sia $\mathcal{A}$ una struttura liscia su $S$, con la topologia di sottospazio, che rende $\iota$ un embedding di dimensione $k$. Sia $(U, \varphi)$ una carta adattata. L'applicazione $\hat\varphi = \pi \circ \varphi \circ \iota$ su $U \cap S$ è liscia rispetto a $\mathcal{A}$, come composizione di applicazioni lisce. Il suo differenziale in un punto $q$ è $d\pi \circ d\varphi_q \circ d\iota_q$. Qui $d\iota_q$ è iniettiva, e così pure $d\varphi_q$. L'immagine di $d(\varphi \circ \iota)_q$ sta in $\mathbb{R}^k \times 0$, perché $\varphi \circ \iota$ ha valori in $\mathbb{R}^k \times 0$, dove $\pi$ è iniettiva. Quindi $d\hat\varphi_q$ è un isomorfismo tra spazi di dimensione $k$. Per il teorema della funzione inversa (@thm:tgt-inverse-function), $\hat\varphi$ è un diffeomorfismo locale. È anche un omeomorfismo su $\hat{A}$, quindi la sua inversa è liscia e $\hat\varphi$ è una carta di $\mathcal{A}$. Quindi $\mathcal{A}$ contiene l'atlante della parte di esistenza, e i due atlanti massimali sono uguali.
:::

Quindi «sottovarietà regolare» è una proprietà del sottoinsieme, non un dato aggiuntivo: esiste al più una struttura. Diciamo che un sottoinsieme $S$ è una sottovarietà regolare quando ammette carte adattate, e usiamo l'unica struttura. In questa struttura, un'applicazione $G \colon P \to S$ è liscia esattamente quando $\iota \circ G$ è liscia in $M$, per il @thm:sie-immersed-smooth qui sotto. Le carte adattate mostrano inoltre che $S$ è localmente chiusa: nel dominio $U$ di una carta adattata $(U, \varphi)$, è l'insieme $\varphi^{-1}(\mathbb{R}^k \times 0)$, che è chiuso in $U$.

## Esempi

Le immagini degli embedding sono gli esempi base. Sia $F \colon P \to M$ un embedding liscio. Allora $F(P)$ è una sottovarietà regolare di $M$, con la stessa dimensione di $P$, e $F$ è un diffeomorfismo di $P$ su $F(P)$. Per vederlo, trasferisci la struttura di $P$ a $F(P)$ con l'omeomorfismo $F$. In questa struttura $F \colon P \to F(P)$ è un diffeomorfismo, e l'inclusione di $F(P)$ è $F$ composta con l'inverso del diffeomorfismo, quindi è un'immersione e un omeomorfismo sulla sua immagine. Per il @thm:sie-proper-embedding, il toro $X(S^1 \times S^1) \subseteq \mathbb{R}^3$ della @sec:sie-embeddings è una sottovarietà regolare.

::: proposition prop:sie-graph (I grafici sono sottovarietà regolari) {lean="none: this library has not stated it yet"}
Sia $U \subseteq \mathbb{R}^m$ aperto e $f \colon U \to \mathbb{R}^n$ liscia. Il grafico $\Gamma(f) = \{ (\mathbf{x}, f(\mathbf{x})) : \mathbf{x} \in U \}$ è una sottovarietà regolare di $\mathbb{R}^{m+n}$ di dimensione $m$.
:::

::: proof
L'applicazione $\varphi(\mathbf{x}, \mathbf{y}) = (\mathbf{x}, \mathbf{y} - f(\mathbf{x}))$ è un diffeomorfismo di $U \times \mathbb{R}^n$ su se stesso, con inversa $(\mathbf{x}, \mathbf{z}) \mapsto (\mathbf{x}, \mathbf{z} + f(\mathbf{x}))$. Manda $\Gamma(f)$ su $U \times \{\mathbf{0}\}$. Quindi è una carta adattata che copre tutto $\Gamma(f)$, e il @thm:sie-slice-chart si applica.
:::

La carta $\hat\varphi$ del grafico è la proiezione $(\mathbf{x}, f(\mathbf{x})) \mapsto \mathbf{x}$, la carta della @prop:smf-graph-charts. Quindi la struttura del Capitolo 1 è l'unica struttura di sottovarietà regolare. Lo stesso vale per la sfera. L'emisfero superiore $\{ z > 0 \}$ di $S^2$ è il grafico di $\sqrt{1 - x^2 - y^2}$ sul disco aperto, quindi ogni punto di $S^2$ ha una carta adattata, e la struttura del @thm:smf-sphere è quella di sottovarietà regolare.

Gli insiemi aperti sono sottovarietà regolari di codimensione $0$, con tutte le loro carte come carte adattate. Un singolo punto è una sottovarietà regolare di dimensione $0$, con una carta centrata in esso. La figura a otto $E$ della @prop:sie-figure-eight non è una sottovarietà regolare di dimensione $1$, in nessuna struttura. L'@exr:sie-eight-not-submanifold chiede la dimostrazione.

## Spazi tangenti delle sottovarietà

Sia $S \subseteq M$ una sottovarietà regolare e $p \in S$. Il differenziale $d\iota_p \colon T_pS \to T_pM$ è iniettivo, e identifichiamo $T_pS$ con la sua immagine, un sottospazio di dimensione $k$ di $T_pM$.

::: proposition prop:sie-tangent-subspace (Lo spazio tangente di una sottovarietà) {lean="none: this library has not stated it yet"}
Sia $S \subseteq M$ una sottovarietà regolare di dimensione $k$ e $p \in S$.

1. In una carta adattata $(U, \varphi) = (U, x^1, \dots, x^m)$ in $p$, il sottospazio $T_pS$ è generato da $\partial/\partial x^1|_p, \dots, \partial/\partial x^k|_p$.
2. Un vettore $v \in T_pM$ appartiene a $T_pS$ esattamente quando $v = \gamma'(0)$ per una curva liscia $\gamma \colon (-\varepsilon, \varepsilon) \to M$ con $\gamma(0) = p$ e $\gamma(t) \in S$ per ogni $t$.
:::

::: proof
*Parte 1.* Nelle carte $\hat\varphi$ e $\varphi$, l'inclusione è $\mathbf{x} \mapsto (\mathbf{x}, \mathbf{0})$. Per la @prop:tgt-jacobian, $d\iota_p$ manda il vettore coordinato $\partial/\partial \hat{x}^i|_p$ di $\hat\varphi$ in $\partial/\partial x^i|_p$ per $i \le k$.

*Parte 2.* Se $\gamma$ è una curva liscia in $M$ con valori in $S$, allora per $t$ piccolo il punto $\gamma(t)$ sta in $U \cap S$, quindi le ultime $m - k$ componenti di $\varphi \circ \gamma$ si annullano. Per la @def:tgt-velocity, $\gamma'(0) = \sum_i (x^i \circ \gamma)'(0) \, \partial/\partial x^i|_p$, e i termini con $i > k$ si annullano, quindi $\gamma'(0) \in T_pS$ per la parte 1. Viceversa, per $v = \sum_{i \le k} a^i \, \partial/\partial x^i|_p$, la curva $\gamma(t) = \varphi^{-1}\big( \varphi(p) + t(a^1, \dots, a^k, 0, \dots, 0) \big)$ ha valori in $S$ per l'@eq:sie-slice, per $t$ piccolo, e $\gamma'(0) = v$.
:::

Per $S^2 \subseteq \mathbb{R}^3$, la seconda parte ritrova il piano tangente dell'@ex:tgt-sphere-velocities: le velocità delle curve sulla sfera in $p$ sono i vettori ortogonali a $p$. La @sec:sie-level-sets dà una terza descrizione, come nucleo.

::: check chk:sie-submanifolds
1. Dai una carta adattata per l'asse $x$ in $\mathbb{R}^2$ in ogni punto. Quali sono le carte $\hat\varphi$?
2. La semiretta chiusa $\{ (x, 0) : x \ge 0 \}$ è una sottovarietà regolare di $\mathbb{R}^2$?
3. Sia $S$ la parabola $y = x^2$. Quali vettori in $(1, 1)$ appartengono a $T_{(1,1)}S$?
:::
