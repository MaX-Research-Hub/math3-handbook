---
title: Fibrati in linea ampi
source: content/G13-schemes/09-line-bundles-and-divisors/08-lbd-ample.md
source_hash: "ec7a4c5b"
translator: agent
reviewed_by: ""
---

## Sezioni sufficienti dopo una potenza

Le sezioni di $\mathcal{O}(1)$ separano i punti di $\mathbb{P}^n$, e ogni fascio coerente ha sezioni sufficienti dopo un twist (@thm:qcoh-serre). Ognuna di queste due proprietà può servire da definizione per un arbitrario $\mathcal{L}$. Il teorema principale di questa sezione dice che coincidono a meno di una potenza di $\mathcal{L}$.

::: definition def:lbd-ample (Fascio in linea molto ampio e ampio) {lean="none: Mathlib has no ample sheaves"}
1. Sia $X$ uno schema su un anello $A$. Un fibrato in rette invertibile $\mathcal{L}$ su $X$ è un **fibrato in rette invertibile molto ampio** rispetto ad $A$ se esistono un $N \geq 0$ e un'immersione $i : X \to \mathbb{P}^N_A$ su $A$ tali che $\mathcal{L} \cong i^\ast\mathcal{O}(1)$.
2. Sia $X$ uno schema noetheriano. Un fibrato in rette invertibile $\mathcal{L}$ su $X$ è un **fibrato in rette invertibile ampio** se per ogni fascio coerente $\mathcal{F}$ su $X$ esiste un $n_0$ tale che $\mathcal{F} \otimes \mathcal{L}^n$ è globalmente generato per ogni $n \geq n_0$.
:::

Queste sono le definizioni di Hartshorne. Grothendieck permette all'immersione di avvenire nel fibrato $\mathbb{P}(\mathcal{E})$ di un fascio quasicoerente $\mathcal{E}$. Per uno $X$ quasicompatto e separato egli chiama $\mathcal{L}$ ampio se gli insiemi affini fra i $X_s$ con $s \in \Gamma(X, \mathcal{L}^n)$, $n \geq 1$, ricoprono $X$ [@grothendieck1961a]. Anche lo Stacks project adotta quest'ultima definizione, per uno $X$ quasicompatto. Su uno schema noetheriano questa forma di «ampio» è equivalente alla nostra, e il Passo 1 della dimostrazione qui sotto è una metà di ciò.

«Molto ampio» dipende da $A$, mentre «ampio» no. Per il fascio $\mathcal{O}$ su uno schema noetheriano affine ogni fascio coerente è globalmente generato, quindi $\mathcal{O}$ è ampio lì. Lo stesso vale su un sottoschema aperto $W$ di uno schema siffatto, per esempio sul piano privato dell'origine. Un fascio coerente su $W$ si estende a un fascio coerente per la @prop:qcoh-extend-coherent, e le sue sezioni si restringono.

::: lemma lem:lbd-ample-rules (Potenze e sottoschemi chiusi) {lean="none: the statement uses ample sheaves, which Mathlib does not have"}
Sia $X$ noetheriano e $\mathcal{L}$ invertibile su $X$.

1. Per $m \geq 1$ il fascio $\mathcal{L}$ è ampio se e solo se $\mathcal{L}^m$ è ampio.
2. Se $\mathcal{L}$ è ampio e $j : Z \to X$ è un sottoschema chiuso, allora $j^\ast\mathcal{L}$ è ampio.
:::

::: proof
1. Se $\mathcal{L}$ è ampio, allora $\mathcal{L}^m$ lo è per la definizione. Sia $\mathcal{L}^m$ ampio e $\mathcal{F}$ coerente. Applica la definizione a $\mathcal{L}^m$ agli $m$ fasci $\mathcal{F} \otimes \mathcal{L}^r$ con $0 \leq r < m$, e prendi il massimo degli $m$ limiti. Ogni $n$ è della forma $qm + r$.
2. Sia $\mathcal{G}$ coerente su $Z$. Allora $j_\ast\mathcal{G}$ è coerente. Se $j_\ast\mathcal{G} \otimes \mathcal{L}^n$ è globalmente generato, allora lo è anche il suo pullback $\mathcal{G} \otimes (j^\ast\mathcal{L})^n$, perché $j^\ast j_\ast\mathcal{G} = \mathcal{G}$.
:::

::: theorem thm:lbd-ample (Ampio significa che una potenza è molto ampia) {lean="none: the statement uses ample sheaves, which Mathlib does not have"}
Sia $A$ un anello noetheriano, $X$ uno schema di tipo finito su $A$ e $\mathcal{L}$ invertibile su $X$. Allora $\mathcal{L}$ è ampio se e solo se $\mathcal{L}^m$ è molto ampio rispetto ad $A$ per qualche $m \geq 1$.
:::

::: proof
Lo schema $X$ è noetheriano (@prop:mph-finite-type-permanence).

*Se $\mathcal{L}^m$ è molto ampio.* Per il lemma possiamo prendere $m = 1$. Quindi $\mathcal{L} = i^\ast\mathcal{O}(1)$ per un'immersione chiusa $i : X \to W$ in un sottoschema aperto $W$ di $P = \mathbb{P}^N_A$. Sia $\mathcal{F}$ coerente su $X$. Il fascio $i_\ast\mathcal{F}$ è coerente su $W$. Per la @prop:qcoh-extend-coherent esiste un fascio coerente $\mathcal{G}$ su $P$ con $\mathcal{G}|_W \cong i_\ast\mathcal{F}$. Per il @thm:qcoh-serre applicato a $P$ stesso, il fascio $\mathcal{G}(n)$ è globalmente generato per ogni $n$ sufficientemente grande. Lo è allora anche il suo pullback a $X$, che è $i^\ast i_\ast\mathcal{F} \otimes \mathcal{L}^n = \mathcal{F} \otimes \mathcal{L}^n$.

*Se $\mathcal{L}$ è ampio. Passo 1: ogni $x \in X$ ammette un $n \geq 1$ e uno $s \in \Gamma(X, \mathcal{L}^n)$ tali che $X_s$ è affine e contiene $x$.* Sia $U$ un intorno aperto affine di $x$ su cui $\mathcal{L}$ ha una base $e$. Sia $\mathcal{I}$ il fascio d'ideale di un sottoschema chiuso con punti $X \setminus U$. È coerente. Quindi $\mathcal{I} \otimes \mathcal{L}^n$ è globalmente generato per qualche $n \geq 1$. La sua spiga in $x$ è $\mathcal{L}^n_x$, quindi ha una sezione globale $s$ che genera $\mathcal{L}^n_x$. Come sezione di $\mathcal{L}^n$ essa soddisfa $x \in X_s$. In un punto $y \notin U$ si ha $\mathcal{I}_y \subseteq \mathfrak{m}_y$, quindi $s$ non genera $\mathcal{L}^n_y$. Perciò $X_s \subseteq U$. Con $s|_U = ae^n$ ottieni $X_s = D(a)$, un insieme affine.

*Passo 2: un'immersione.* Lo spazio $X$ è quasicompatto. Quindi un numero finito di insiemi di questo tipo $X_{s_1}, \dots, X_{s_r}$ lo ricopre. Sostituisci gli $s_i$ con loro potenze, il che non cambia gli insiemi $X_{s_i}$. Allora tutti gli $s_i$ sono sezioni di un unico $\mathcal{L}^n$. L'anello $B_i = \Gamma(X_{s_i}, \mathcal{O}_X)$ è generato su $A$ da un numero finito di elementi $b_{ij}$. Per il @lem:qcoh-extend esiste un $e \geq 1$ tale che ogni $b_{ij}s_i^e$ è la restrizione di una sezione $t_{ij} \in \Gamma(X, \mathcal{L}^{ne})$, con un unico $e$ per tutti gli $i$ e $j$, perché un $e$ più grande va bene altrettanto. Le sezioni $s_i^e$ generano $\mathcal{L}^{ne}$, quindi gli $s_i^e$ e i $t_{ij}$ insieme definiscono un morfismo $\varphi : X \to \mathbb{P}^N_A$ (@thm:lbd-maps). Sia $V_i \subseteq \mathbb{P}^N_A$ l'insieme affine standard della coordinata che corrisponde a $s_i^e$. Allora $\varphi^{-1}(V_i) = X_{s_i}$. L'omomorfismo di anelli $\mathcal{O}(V_i) \to B_i$ assume i valori $t_{ij}/s_i^e = b_{ij}$, quindi è suriettivo. Perciò $X_{s_i} \to V_i$ è un'immersione chiusa per ogni $i$, e $\varphi$ è un'immersione chiusa nell'aperto $V_1 \cup \dots \cup V_r$. Quindi $\varphi$ è un'immersione con $\varphi^\ast\mathcal{O}(1) \cong \mathcal{L}^{ne}$.
:::

Nel Passo 2 l'immagine può non contenere una parte di $\mathbb{P}^N_A$ esterna agli $V_i$. Quindi in generale l'immersione non è chiusa. Se $X$ è proprio su $A$ e ha un fascio ampio, allora $X$ è quasi-proiettivo e proprio. Quindi è proiettivo su $A$ (@prop:prj-quasi-proper).

## Quali fibrati in rette sono ampi

::: example ex:lbd-ample-pn (Spazio proiettivo e la quadrica)
Sia $k$ un campo e $n \geq 1$. Il fascio $\mathcal{O}(d)$ su $\mathbb{P}^n_k$ è ampio se e solo se $d > 0$. Per $d > 0$ questo segue dal teorema, poiché $\mathcal{O}(1)$ è molto ampio, e dal lemma. Per $d \leq 0$ nessun fascio $\mathcal{O}(-1) \otimes \mathcal{O}(d)^m$ con $m \geq 0$ è globalmente generato.

Su $\mathbb{P}^1_k \times_k \mathbb{P}^1_k$ con le proiezioni $p$ e $q$ sia $\mathcal{O}(a, b) = p^\ast\mathcal{O}(a) \otimes q^\ast\mathcal{O}(b)$. Il fascio $\mathcal{O}(1, 1)$ è il pullback di $\mathcal{O}(1)$ con l'embedding di Segre (@prop:prj-segre). Quindi è molto ampio. Il fascio $\mathcal{O}(1, 0) = p^\ast\mathcal{O}(1)$ è globalmente generato e dà il morfismo $p$. Non è ampio: la sua restrizione a una fibra $\{x\} \times \mathbb{P}^1_k$ di $p$ sopra un punto razionale è $\mathcal{O}$, che non è ampio su $\mathbb{P}^1_k$. Nell'@exr:lbd-ample-quadric trovi tutti gli $\mathcal{O}(a, b)$ ampi, come nella @fig:lbd-ample.
:::

::: figure fig:lbd-ample {fig=g13-lbd-ample width=0.8}
I fasci $\mathcal{O}(a, b)$ su $\mathbb{P}^1 \times \mathbb{P}^1$ come punti $(a, b)$ di una reticolare. Quelli ampi hanno $a, b > 0$ e formano il quadrante aperto. Gli altri globalmente generati stanno sul suo bordo. Gli altri non sono globalmente generati. I tre fasci contrassegnati sono quelli dell'esempio, dove $\mathcal{O}(1, 0)$ dà la proiezione $p$ e $\mathcal{O}(0, 1)$ dà $q$.
:::

::: example ex:lbd-ample-elliptic (Ampio, ma non molto ampio)
Sia $k$ un campo con $\operatorname{char} k \neq 2$, e sia $E \subset \mathbb{P}^2_k$ la cubica $y^2z = x^3 - xz^2$ con il punto $Q = (0 : 1 : 0)$. Il polinomio $x^3 - x$ non ha fattori multipli. Quindi la parte $z \neq 0$ di $E$ è integra e normale (@exr:mph-normal-double-cover). Intorno a $Q$ poni $y = 1$. Allora $z(1 + xz) = x^3$, quindi $x$ genera l'ideale massimale in $Q$ e $v_Q(z) = 3$. Perciò $E$ è integra e normale. La retta $z = 0$ incontra $E$ solo in $Q$. Quindi $\mathcal{O}(1)|_E \cong \mathcal{O}_E(3Q)$, e $\mathcal{O}_E(Q)$ è ampio.

Non è globalmente generato. Una sezione è una funzione $g$ regolare fuori da $Q$ con $v_Q(g) \geq -1$. Quindi $g = a(x) + b(x)y$ con polinomi $a$ e $b$, dove ora $x$ e $y$ sono le coordinate per $z = 1$. Hanno ordine $-2$ e $-3$ in $Q$. Gli ordini di $a(x)$ e $b(x)y$ sono pari e dispari, quindi non si cancellano. L'ordine $-1$ non compare. Perciò $g$ è costante, e $Q$ è un punto base di $\mathcal{O}_E(Q)$. In particolare $\mathcal{O}_E(Q)$ non è molto ampio.
:::

::: check chk:lbd-ample
1. Sia $X$ uno schema di tipo finito su un campo. Dimostra che $\mathcal{O}_X$ è ampio se $X$ è affine. Allora $\mathcal{O}_X$ è molto ampio rispetto a $k$?
2. Sia $\mathcal{L}$ ampio e $\mathcal{M}$ invertibile su uno schema noetheriano. Dimostra che $\mathcal{L}^n \otimes \mathcal{M}$ è globalmente generato per ogni $n$ sufficientemente grande, e concludi che $\mathcal{M}$ è un quoziente di due fibrati in rette invertibili globalmente generati.
3. Nella dimostrazione del teorema, dove si usa che $X$ è di tipo finito su $A$?
4. Per quali $d$ il fascio $\mathcal{O}(d)$ su $\mathbb{P}^0_k$ è ampio?
:::
