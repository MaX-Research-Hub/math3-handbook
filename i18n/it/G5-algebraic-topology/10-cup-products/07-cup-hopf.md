---
title: L'invariante di Hopf
source: content/G5-algebraic-topology/10-cup-products/07-cup-hopf.md
source_hash: "9f4d3471"
translator: agent
reviewed_by: ""
---

L'omologia di $S^3$ e $S^2$ sta in gradi diversi, quindi non può dire se un'applicazione $S^3 \to S^2$ sia nullomotopa. Hopf trovò un'applicazione che non lo è, e un intero che lo rivela. Questa sezione definisce questo intero con un quadrato cup e lo calcola per l'applicazione $h$ di Hopf.

## La definizione

Sia $n \ge 2$ e sia $f \colon S^{2n-1} \to S^n$ un'applicazione. Attacca una $2n$-cella a $S^n$ con $f$, e poni $C_f = S^n \cup_f e^{2n}$. È un complesso CW con una cella in ognuna delle dimensioni $0$, $n$ e $2n$. I suoi bordi cellulari sono nulli, poiché $n \ge 2$, quindi $H^k(C_f) \cong \mathbb{Z}$ per $k = 0, n, 2n$ e $H^k(C_f) = 0$ negli altri casi. Sia $a$ un generatore di $H^n(C_f)$ e $b$ un generatore di $H^{2n}(C_f)$.

::: definition def:cup-hopf-invariant (Invariante di Hopf) {lean="none: the definition uses singular cohomology, which Mathlib does not have"}
L'**invariante di Hopf** di $f$ è l'intero $H(f)$ tale che
$$ a \smile a = H(f) \, b . $$ {#eq:cup-hopf}
:::

Il cambio di segno di $b$ trasforma $H(f)$ in $- H(f)$, quindi $H(f)$ è definito a meno del segno. Se $f$ e $f'$ sono omotope, allora $C_f$ e $C_{f'}$ sono omotopicamente equivalenti con un'applicazione che è l'identità su $S^n$ [@hatcher2002, Proposizione 0.18], quindi $| H(f) | = | H(f') |$.

::: proposition prop:cup-hopf-basic (Prime proprietà) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
Sia $n \ge 2$ e $f \colon S^{2n-1} \to S^n$.

1. Se $n$ è dispari, allora $H(f) = 0$.
2. Se $f$ è nullomotopa, allora $H(f) = 0$.
:::

::: proof
1. Per il @thm:cup-commutative, $a \smile a = (-1)^{n^2} a \smile a = - a \smile a$. Quindi $2 H(f) b = 0$, e $H^{2n}(C_f) \cong \mathbb{Z}$ non ha elementi di ordine $2$.
2. Per la @prop:htpy-nullhomotopic-extends, $f$ si estende a un'applicazione $F \colon D^{2n} \to S^n$. L'identità su $S^n$ e $F$ sulla cella danno un'applicazione $r \colon C_f \to S^n$, continua per il @lem:cw-topology, con $r i = 1$ per l'inclusione $i \colon S^n \to C_f$. Per la successione della coppia $(C_f, S^n)$, $i^*$ è un isomorfismo in grado $n$, quindi $a = \pm r^* u$ per un generatore $u$ di $H^n(S^n)$. Allora $a \smile a = r^*(u \smile u) = 0$, poiché $H^{2n}(S^n) = 0$.
:::

Quindi un'applicazione con $H(f) \ne 0$ non è nullomotopa. Per $n$ dispari l'invariante non dà informazioni.

## L'applicazione di Hopf

Sia $S^3 = \{ (z_1, z_2) \in \mathbb{C}^2 : |z_1|^2 + |z_2|^2 = 1 \}$ e identifica $\mathbb{C}P^1$ con $S^2$ (la @prop:cw-projective). L'applicazione di Hopf è
$$ h \colon S^3 \to \mathbb{C}P^1 , \qquad h(z_1, z_2) = [z_1 : z_2] . $$ {#eq:cup-hopf-map}
La fibra di $h$ sopra un punto è la circonferenza $\{ (\lambda z_1, \lambda z_2) : |\lambda| = 1 \}$. Due fibre qualsiasi sono circonferenze concatenate in $S^3$, come mostra la @fig:cup-hopf-linking dopo una proiezione stereografica su $\mathbb{R}^3$.

::: figure fig:cup-hopf-linking {fig=g5-cup-hopf-linking width=0.85}
Fibre di $h \colon S^3 \to S^2$, disegnate in $\mathbb{R}^3$ con la proiezione stereografica da un punto di $S^3$. Ogni fibra è una circonferenza, una, quella per il punto all'infinito, è l'asse verticale, e due fibre qualsiasi sono concatenate una volta.
:::

::: theorem thm:cup-hopf-map (L'applicazione di Hopf) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
Lo spazio $C_h$ è $\mathbb{C}P^2$, e $H(h) = \pm 1$. Quindi $h$ non è nullomotopa.
:::

::: proof
Per la parte 2 della @prop:cw-projective, $\mathbb{C}P^2$ è $\mathbb{C}P^1$ con una $4$-cella attaccata con l'applicazione quoziente $S^3 \to \mathbb{C}P^1$, che è $h$. La sua applicazione caratteristica manda $w \in D^4 \subseteq \mathbb{C}^2$ in $[w_1 : w_2 : \sqrt{1 - |w|^2}]$. Quindi $C_h = \mathbb{C}P^2$. Per il @thm:cup-projective, $\alpha \smile \alpha$ genera $H^4(\mathbb{C}P^2)$ per il generatore $\alpha$ di $H^2$. Quindi $H(h) = \pm 1$, e $h$ non è nullomotopa per la @prop:cup-hopf-basic.
:::

Ogni applicazione $S^3 \to S^2$ induce $0$ su tutti i gruppi $\tilde{H}_k$, quindi l'omologia non può distinguere $h$ da un'applicazione costante. L'invariante definito da Hopf era il numero di allacciamento delle controimmagini di due punti, che è $1$ per $h$ (@exr:cup-hopf1931).

## Il teorema di Adams

La stessa costruzione con i quaternioni dà un'applicazione $S^7 \to S^4$ il cui spazio $C_f$ è il piano proiettivo quaternionico, e con gli ottonioni dà un'applicazione $S^{15} \to S^8$. Tutte e due hanno invariante di Hopf $\pm 1$. Per ogni $n$ pari esiste un'applicazione con invariante di Hopf $2$ [@hatcher2002, Sezione 4.B]. L'invariante $1$ è raro: Adams dimostrò che se $f \colon S^{2n-1} \to S^n$ ha $H(f) = \pm 1$, allora $n = 2$, $4$ oppure $8$ [@adams1960]. La sua dimostrazione usa operazioni sulla coomologia più fini del prodotto cup. Un prodotto $\mathbb{R}^m \times \mathbb{R}^m \to \mathbb{R}^m$ bilineare senza divisori di zero dà, per $m \ge 2$, un'applicazione $S^{2m-1} \to S^m$ di invariante di Hopf $\pm 1$, con una costruzione di Hopf. Quindi il teorema di Adams implica che questi prodotti esistono solo per $m = 1, 2, 4, 8$, come per $\mathbb{R}$, $\mathbb{C}$, $\mathbb{H}$ e $\mathbb{O}$.

::: check chk:cup-hopf
1. Perché la @def:cup-hopf-invariant richiede $n \ge 2$? Descrivi $C_f$ per un'applicazione $f \colon S^1 \to S^1$ di grado $d$.
2. Dimostra che la fibra di $h$ per $(1, 0)$ è la circonferenza $\{ (\lambda, 0) : |\lambda| = 1 \}$, e trova la fibra per $(0, 1)$.
3. Usa la @prop:cup-hopf-basic per dimostrare che ogni applicazione $S^5 \to S^3$ ha invariante di Hopf $0$.
:::
