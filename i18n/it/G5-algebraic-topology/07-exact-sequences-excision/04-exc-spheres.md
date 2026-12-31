---
title: Sfere
source: content/G5-algebraic-topology/07-exact-sequences-excision/04-exc-spheres.md
source_hash: "a0c44f30"
translator: agent
reviewed_by: ""
---

Il teorema di escissione determina l'omologia di tutte le sfere in una volta sola, con la sospensione. Così i risultati del Capitolo 2 sul disco e sul piano si estendono a tutte le dimensioni. Non esiste una retrazione di $D^n$ sul suo bordo, ogni applicazione di $D^n$ in sé ha un punto fisso, e $\mathbb{R}^m$ non è $\mathbb{R}^n$ per $m \ne n$.

## La sospensione

Ricorda il cono $C X = (X \times I) / (X \times \{ 1 \})$ e la sospensione $S X$ del Capitolo 1 (@prop:htpy-cone-contractible, @prop:htpy-suspension-sphere). Consideriamo $X$ come la base $X \times \{ 0 \}$ del cono.

::: proposition prop:exc-suspension (La sospensione sposta l'omologia) {lean="none: Mathlib has no suspension of a space"}
Per ogni spazio non vuoto $X$ e ogni $k$, $\tilde{H}_{k+1}(S X) \cong \tilde{H}_k(X)$.
:::

::: proof
La coppia $(C X, X)$ è una coppia buona. Sia $V$ l'immagine di $X \times [0, \frac{1}{2}]$ che si retrae per deformazione su $X$ con $((x, s), t) \mapsto (x, (1 - t) s)$. Contrarre $X \times \{ 1 \}$ e poi $X \times \{ 0 \}$ in $X \times I$ equivale a contrarli tutti e due in una volta, poiché la composizione di applicazioni quoziente è un'applicazione quoziente. Quindi $C X / X$ è omeomorfo a $S X$, con $[0, 1]$ al posto di $[-1, 1]$. Per la @prop:exc-good-pair-quotient, $H_{k+1}(C X, X) \cong \tilde{H}_{k+1}(S X)$. Il cono è contraibile, quindi $\tilde{H}_n(C X) = 0$ per ogni $n$ (@cor:shom-contractible). La successione ridotta della coppia (@prop:exc-pair-sequence) diventa allora
$$ 0 \to H_{k+1}(C X, X) \xrightarrow{\partial} \tilde{H}_k(X) \to 0 , $$
quindi $\partial$ è un isomorfismo.
:::

::: theorem thm:exc-spheres (L'omologia delle sfere) {lean="none: the proof needs excision, which Mathlib does not have"}
Per $n \ge 0$, $\tilde{H}_k(S^n) \cong \mathbb{Z}$ per $k = n$, e $\tilde{H}_k(S^n) = 0$ per $k \ne n$.
:::

::: proof
Per induzione su $n$. La sfera $S^0$ è formata da due punti, quindi $H_0(S^0) \cong \mathbb{Z}^2$ e gli altri gruppi sono $0$ (@thm:shom-h0, @thm:shom-point). Il gruppo ridotto $\tilde{H}_0(S^0)$ è il nucleo dell'aumentazione $\mathbb{Z}^2 \to \mathbb{Z}$, che è $\mathbb{Z}$. Per $n \ge 1$, $S^n \cong S(S^{n-1})$ per la @prop:htpy-suspension-sphere, quindi $\tilde{H}_k(S^n) \cong \tilde{H}_{k-1}(S^{n-1})$ per la @prop:exc-suspension.
:::

In termini non ridotti, $H_0(S^n) \cong H_n(S^n) \cong \mathbb{Z}$ per $n \ge 1$, e gli altri gruppi sono $0$. Quindi $S^m$ e $S^n$ non hanno lo stesso tipo omotopico per $m \ne n$ (@thm:shom-homotopy-invariance). La sfera $S^n$ è il quoziente $\Delta^n / \partial \Delta^n$. Sia $\Delta^n \to S^n$ l'applicazione che contrae $\partial \Delta^n$ in un punto $s_0$ ed è iniettiva sul resto. È un ciclo relativo di $(S^n, s_0)$ e, per il @lem:exc-simplex-pair e la @prop:exc-good-pair-quotient, la sua classe genera $H_n(S^n, s_0)$. Per $n \ge 1$ questo gruppo è $H_n(S^n)$. Il Capitolo 8 usa questo generatore per definire il grado di un'applicazione $S^n \to S^n$.

## Il teorema del punto fisso

::: corollary cor:exc-brouwer (Teorema del punto fisso di Brouwer) {lean="none: the proof needs the homology of spheres, which this library has not stated yet"}
Sia $n \ge 1$.

1. Non esiste una retrazione $r \colon D^n \to S^{n-1}$.
2. Ogni applicazione $f \colon D^n \to D^n$ ha un punto fisso.
:::

::: proof
1. Sia $i \colon S^{n-1} \to D^n$ l'inclusione e supponi che $r i = \mathrm{id}$. Allora l'identità di $\tilde{H}_{n-1}(S^{n-1})$ è $r_* i_*$, che si fattorizza attraverso $\tilde{H}_{n-1}(D^n) = 0$. Ma $\tilde{H}_{n-1}(S^{n-1}) \cong \mathbb{Z}$ per il @thm:exc-spheres, quindi questo non è possibile.
2. Supponi che $f(x) \ne x$ per ogni $x$. Sia $r(x)$ il punto in cui la semiretta da $f(x)$ che passa per $x$ esce dal disco. La formula per $r$ nella dimostrazione del @thm:fgrp-brouwer non dipende dalla dimensione. Mostra che $r \colon D^n \to S^{n-1}$ è continua e che $r(x) = x$ per $x \in S^{n-1}$. Questo contraddice la parte 1.
:::

Per $n = 1$ la parte 2 è il teorema dei valori intermedi, e per $n = 2$ è il @thm:fgrp-brouwer. Il teorema vale per ogni spazio omeomorfo a $D^n$, come un cubo o un convesso compatto con punti interni.

## Invarianza della dimensione

Il Capitolo 6 di N3 mostra che $\mathbb{R}$ e $\mathbb{R}^2$ non sono omeomorfi, poiché $\mathbb{R}$ meno un punto non è connesso. Lascia $\mathbb{R}^2$ e $\mathbb{R}^3$ alla topologia algebrica. L'omologia completa il ragionamento: vede la sfera $S^{n-1}$ che circonda un punto di $\mathbb{R}^n$.

::: corollary cor:exc-invariance-dimension (Invarianza della dimensione) {lean="none: the proof needs the homology of spheres, which this library has not stated yet"}
Siano $U \subseteq \mathbb{R}^m$ e $V \subseteq \mathbb{R}^n$ insiemi aperti non vuoti. Se $U$ e $V$ sono omeomorfi, allora $m = n$. In particolare $\mathbb{R}^m$ e $\mathbb{R}^n$ non sono omeomorfi per $m \ne n$.
:::

::: proof
Se $m = 0$, allora $U$ è un punto, e un punto è aperto in $\mathbb{R}^n$ solo per $n = 0$. Quindi sia $m, n \ge 1$ e sia $x \in U$. L'escissione dell'insieme chiuso $\mathbb{R}^m \setminus U$, contenuto nell'insieme aperto $\mathbb{R}^m \setminus \{ x \}$, dà $H_k(U, U \setminus x) \cong H_k(\mathbb{R}^m, \mathbb{R}^m \setminus x)$. Lo spazio $\mathbb{R}^m$ è contraibile, e $\mathbb{R}^m \setminus x$ ha il tipo omotopico di $S^{m-1}$ (@prop:htpy-punctured-space). Quindi la successione della coppia in omologia ridotta dà
$$ H_k(U, U \setminus x) \cong \tilde{H}_{k-1}(S^{m-1}) , $$ {#eq:exc-local-euclidean}
che è $\mathbb{Z}$ per $k = m$ e $0$ altrimenti, per il @thm:exc-spheres. Un omeomorfismo $h \colon U \to V$ è un omeomorfismo di coppie $(U, U \setminus x) \to (V, V \setminus h(x))$, quindi induce isomorfismi su tutti gli $H_k$. Il gruppo è $\mathbb{Z}$ in grado $m$ per $U$ e in grado $n$ per $V$, quindi $m = n$.
:::

Il gruppo nell'@eq:exc-local-euclidean è un invariante locale: dipende solo da un intorno di $x$. La Sezione 7.6 gli dà un nome e lo usa per le varietà.

::: check chk:exc-spheres
1. Calcola $H_k(S^1 \times \mathbb{R}^5)$ per ogni $k$.
2. Sia $X$ contraibile. Calcola $\tilde{H}_k(S X)$ per ogni $k$.
3. Ogni applicazione del disco aperto $\{ x \in \mathbb{R}^2 : |x| < 1 \}$ in sé ha un punto fisso?
:::
