---
title: Esercizi
source: content/G4-manifolds/06-vector-bundles/exercises.md
source_hash: "79ab74f9"
translator: agent
reviewed_by: ""
---

::: exercise exr:vbd-ts1-angle {level=1}
Sia $\partial_\theta$ il campo $(-y, x)$ su $S^1$. Dimostra che $TS^1 \to S^1 \times \mathbb{R}$, $(p, c\,\partial_\theta|_p) \mapsto (p, c)$, è un isomorfismo di fibrati vettoriali. Scrivi la sua inversa come applicazione in $S^1 \times \mathbb{R}^2$, con $TS^1 \subseteq S^1 \times \mathbb{R}^2$.
:::

::: exercise exr:vbd-mobius-not-cylinder {level=1}
Rimuovi la sezione nulla dal cilindro $E_0$ e dal nastro di Möbius $E_1$.

1. Dimostra che ciò che resta di $E_0$ ha due componenti, i punti con $v > 0$ e i punti con $v < 0$.
2. Dimostra che ciò che resta di $E_1$ è connesso: unisci $[t, 1]$ a $[t, -1]$ con un cammino che evita la sezione nulla.
3. Deduci di nuovo che $E_0$ e $E_1$ non sono isomorfi.
:::

::: exercise exr:vbd-rank-sum {level=1}
Sia $M$ di dimensione $n$. Indica il rango di ogni fibrato e la dimensione del suo spazio totale: $TM \oplus T^*M$; $\mathrm{Hom}(TM, TM)$; $TM \otimes TM \otimes T^*M$; $\gamma^1_n$ su $\mathbb{R}P^n$; $\gamma^2(\mathbb{R}^5)$ su $\mathrm{Gr}(2, \mathbb{R}^5)$; il fibrato normale di una superficie in $\mathbb{R}^5$.
:::

::: exercise exr:vbd-frames {level=2}
Su $M = \mathbb{R}^2 \setminus \{ \mathbf{0} \}$ siano dati $X_1 = (x\,\partial/\partial x + y\,\partial/\partial y)/r$ e $X_2 = -y\,\partial/\partial x + x\,\partial/\partial y$, con $r = \sqrt{x^2 + y^2}$.

1. Dimostra che $X_1, X_2$ formano un riferimento globale di $TM$.
2. Sia $\Phi$ la banalizzazione del @thm:vbd-frame-trivial per questo riferimento, e $\Psi$ quella del riferimento $\partial/\partial x, \partial/\partial y$. Trova la matrice $g(p)$ tale che $\Psi \circ \Phi^{-1}(p, \mathbf{c}) = (p, g(p)\mathbf{c})$ e il suo determinante.
3. Qual è il numero di avvolgimento del laccio $\theta \mapsto g(\cos\theta, \sin\theta)$?
:::

::: exercise exr:vbd-tt2 {level=2}
Sia $T^2$ il toro di rotazione @eq:smf-torus con $0 < b < a$.

1. Dimostra che $\mathbf{x}_u$ e $\mathbf{x}_v$, letti come campi su $T^2$, sono ben definiti e lisci, benché gli angoli $u$ e $v$ siano definiti solo a meno di $2\pi$.
2. Dimostra che formano una base di ogni piano tangente, quindi $T^2$ è parallelizzabile.
3. Dimostra che il toro $T^n = S^1 \times \dots \times S^1$ è parallelizzabile.
:::

::: exercise exr:vbd-tm-cocycle {level=2}
Siano $(U_\alpha, \varphi_\alpha)$ le carte di un atlante di $M$, e $g_{\alpha\beta}(p)$ la matrice jacobiana di $\varphi_\alpha \circ \varphi_\beta^{-1}$ in $\varphi_\beta(p)$, come nell'@ex:vbd-tangent-transition.

1. Dimostra l'@eq:vbd-cocycle per queste matrici con la regola della catena, senza usare il @thm:vbd-cocycle.
2. Dimostra che $h_{\alpha\beta} = (g_{\alpha\beta}^{-1})^{\mathsf T}$ è anch'essa un cociclo.
3. Dimostra che $\det g_{\alpha\beta}$ è un cociclo di matrici $1 \times 1$. Calcolalo per le due carte stereografiche di $S^2$ e mostra che è negativo su tutta l'intersezione.
:::

::: exercise exr:vbd-tautological-rp1 {level=2}
Prendi $n = 1$ nell'@eq:vbd-tautological-transition.

1. Descrivi le due carte $U_1$ e $U_2$ di $\mathbb{R}P^1$ e mostra che $U_1 \cap U_2$ ha due componenti.
2. Mostra che $g_{12} = x^1/x^2$ è positivo su una componente e negativo sull'altra.
3. Confronta con l'@eq:vbd-mobius-cocycle, con il diffeomorfismo $h$ della @prop:vbd-tautological-mobius. Quale componente corrisponde ad $A$ e quale a $B$?
:::

::: exercise exr:vbd-pullback-double {level=2}
Sia $f \colon S^1 \to S^1$ definita da $f(z) = z^2$. Scrivi $q = (\cos s, \sin s)$.

1. Mostra che $\sigma(q) = (q, [2s, 1])$ è una sezione ben definita di $f^*E_1$, usando l'@eq:vbd-mobius-operations.
2. Deduci che $f^*E_1$ è banale.
3. Per $f(z) = z^3$, $f^*E_1$ è banale? Usa il prodotto dei segni del @thm:vbd-line-bundles-circle oppure una sezione.
:::

::: exercise exr:vbd-normal-level-set {level=2}
Sia $F \colon \mathbb{R}^n \to \mathbb{R}^{n - m}$ liscia con valore regolare $c$, e $M = F^{-1}(c)$.

1. Mostra che i gradienti $\nabla F^1, \dots, \nabla F^{n - m}$ formano un riferimento globale di $NM$, quindi $NM$ è banale.
2. Dai il riferimento per $S^{n-1} \subseteq \mathbb{R}^n$, e per il toro $(\sqrt{x^2 + y^2} - 2)^2 + z^2 = 1$.
3. Sia $\mathbf{N}(t)$ la normale unitaria $\mathbf{x}_t \times \mathbf{x}_s / \lvert \mathbf{x}_t \times \mathbf{x}_s \rvert$ della superficie di Möbius @eq:vbd-mobius-surface in $(t, 0)$. Mostra che $\mathbf{N}(t + 2\pi) = -\mathbf{N}(t)$ e deduci che questa superficie non è un insieme di livello regolare di una funzione $\mathbb{R}^3 \to \mathbb{R}$.
:::

::: exercise exr:vbd-tsn-sum {level=2}
Mostra che $TS^n \oplus \varepsilon^1 \to S^n \times \mathbb{R}^{n+1}$, $(p, v, c) \mapsto (p, v + cp)$, è un isomorfismo. Deduci che $TS^n \oplus NS^n$ è banale, e che $TS^n$ è stabilmente banale per ogni $n$. Per quali $n$ sai che $TS^n$ stesso è banale?
:::

::: exercise exr:vbd-ts3-quaternion {level=3}
Siano $Y_1(q) = qi$, $Y_2(q) = qj$, $Y_3(q) = qk$ su $S^3$, con moltiplicazione a destra.

1. Scrivi $Y_1, Y_2, Y_3$ in coordinate e mostra che formano un riferimento globale di $TS^3$.
2. Mostra che $Y_m(q) = \sum_l A_{lm}(q) X_l(q)$, dove $X_l$ sono i campi dell'@eq:vbd-s3-frame e $A(q)$ è la matrice dell'applicazione $v \mapsto qv\bar{q}$ sui quaternioni immaginari, nella base $i, j, k$.
3. Calcola $A(q)$ per $q = \cos\alpha + i\sin\alpha$ e mostra che è una rotazione. Intorno a quale asse e di quale angolo?
:::

::: exercise exr:vbd-tube-curve {level=3}
Sia $\mathbf{c} \colon \mathbb{R} \to \mathbb{R}^3$ una curva liscia di velocità unitaria e periodo $L$, la cui immagine $C$ è l'immagine di un embedding della circonferenza. Sia $T = \mathbf{c}'$.

1. Sia $U$ la soluzione di $U' = -(U \cdot T')\,T$ con $U(0) \perp T(0)$ e $\lvert U(0) \rvert = 1$. Mostra che $U(t) \perp T(t)$ e $\lvert U(t) \rvert = 1$ per ogni $t$, e che $W = T \times U$ soddisfa $W' = -(W \cdot T')\,T$.
2. Mostra che $U(L) = \cos\alpha \, U(0) + \sin\alpha \, W(0)$ per un opportuno angolo $\alpha$.
3. Sia $V(t) = \cos(\alpha t/L)\,U(t) - \sin(\alpha t/L)\,W(t)$. Mostra che $V(L) = V(0)$ e deduci che $V$ e $T \times V$ formano un riferimento globale di $NC$.
4. Deduci dal @thm:vbd-tubular che un tubo sottile attorno a $C$ è diffeomorfo a $S^1 \times D^2$.
:::

::: exercise exr:vbd-line-bundles {level=3}
1. Sia $L$ un fibrato in rette su una varietà $M$ con banalizzazioni locali le cui funzioni di transizione sono tutte positive. Mostra che $L$ è banale, con una partizione dell'unità come nella dimostrazione del @thm:vbd-line-bundles-circle.
2. Deduci che $L \otimes L$ è banale per ogni fibrato in rette $L$ su ogni varietà.
3. Mostra che $s_1[t] = [t, (\cos\tfrac{t}{2}, \sin\tfrac{t}{2})]$ e $s_2[t] = [t, (-\sin\tfrac{t}{2}, \cos\tfrac{t}{2})]$ sono sezioni ben definite di $E_1 \oplus E_1$, dove $[t, (v, w)] = [t + 2\pi, (-v, -w)]$. Deduci che $E_1 \oplus E_1$ è banale, benché $E_1$ non lo sia.
:::

::: exercise exr:vbd-clutching-ts2 {level=3}
Sostituisci la carta $\varphi_S$ di $S^2$ con $\bar\varphi_S = \rho \circ \varphi_S$, dove $\rho(u^1, u^2) = (u^1, -u^2)$.

1. Mostra che la funzione di incollamento di $TS^2$ per le carte $\varphi_N$ e $\bar\varphi_S$ è $\rho \, c_{TS^2}(\theta)$, e che questa è la rotazione di angolo $\pi - 2\theta$.
2. Deduci che il suo numero di avvolgimento è $-2$, con determinante $1$.
3. Spiega il cambio di segno. Mostra che $w(BA) = -w(A)$ e $w(AB) = w(A)$ per una riflessione costante $B$.
4. In notazione complessa, $\bar\varphi_S \circ \varphi_N^{-1}(u) = 1/u$. Leggi la funzione di incollamento come moltiplicazione per la derivata complessa di $1/u$ sulla circonferenza $\lvert u \rvert = 1$.
:::

::: exercise exr:vbd-steenrod {level=4 source=steenrod1951}
Leggi le prime sezioni della Parte I di *The Topology of Fibre Bundles* di Steenrod [@steenrod1951], sui fibrati con coordinate, e la sezione della Parte II sui fibrati sulle sfere. Come scrive Steenrod le trasformazioni di coordinate $g_{ji}$, e quali condizioni pone? Confrontale con l'@eq:vbd-cocycle. Come costruisce un fibrato a partire da trasformazioni di coordinate date? Qual è la sua applicazione caratteristica di un fibrato su $S^n$, e come è legata alla funzione di incollamento della @def:vbd-clutching?
:::

::: exercise exr:vbd-milnorstasheff {level=4 source=milnorstasheff1974}
Leggi le Sezioni 2 e 3 di *Characteristic Classes* di Milnor e Stasheff [@milnorstasheff1974]. Quali esempi di fibrati vettoriali danno per primi? Come dimostrano che il fibrato in rette canonico su $\mathbb{R}P^n$ non è banale, e come si confronta la dimostrazione con la @prop:vbd-tautological-nontrivial? Come definiscono la somma di Whitney con il prodotto cartesiano e un pullback, e perché questo coincide con la @def:vbd-whitney-sum?
:::

::: exercise exr:vbd-compute {level=2 compute=true}
Il pacchetto `examples/G4/bundle` contiene `Transition`, `CocycleDefect`, `Mul`, `Winding`, `TS2Clutching` e `Rotation`.

1. Esegui `Winding(TS2Clutching(1), n)` per $n = 3, 4, 5, 8$ e $100$. Spiega ogni risultato in base al passo effettivo $4\pi/n$ dell'angolo. Perché $n = 4$ è un caso limite?
2. Calcola il numero di avvolgimento della funzione di incollamento dell'@exr:vbd-clutching-ts2 con `Winding`, usando `Mul`.
3. Scrivi il laccio $\theta \mapsto R_1(\theta) \, \operatorname{diag}(1, -1) \, R_1(\theta)^{-1}$. Cosa restituisce `Winding` e perché?
:::

::: exercise exr:vbd-lean {level=2 lean=true}
In Mathlib, `Bundle.Trivial B F` è il fibrato prodotto $B \times F$, visto come fibrato su $B$ con fibra $F$. La classe `VectorBundle ℝ F E` afferma che un fibrato `E` con fibre nello spazio normato $F$ è un fibrato vettoriale topologico. Mostra che il fibrato prodotto è un fibrato vettoriale.

```lean
example (B F : Type*) [TopologicalSpace B] [NormedAddCommGroup F] [NormedSpace ℝ F] :
    VectorBundle ℝ F (Bundle.Trivial B F) := by
  sorry
```
:::

::: lean exr:vbd-lean
:::
