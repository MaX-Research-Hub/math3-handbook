---
title: Esercizi
source: content/G5-algebraic-topology/05-cw-complexes-surfaces/exercises.md
source_hash: "7b786a49"
translator: agent
reviewed_by: ""
---

::: exercise exr:cw-product-cells {level=1}
Dai a una circonferenza la struttura con $m$ vertici e $m$ lati, e a una seconda circonferenza la struttura con $n$ vertici e $n$ lati. Quante celle di ogni dimensione ha la struttura prodotto su $S^1 \times S^1$? Verifica che il conteggio alternato sia $0$. Quali valori di $m$ e $n$ danno la struttura della @fig:cw-skeleta?
:::

::: exercise exr:cw-genus-two-word {level=1}
Scrivi una parola di un ottagono per la superficie $M_2$, per la @prop:cw-sum-words. Usa l'@alg:cw-word per verificare che tutti gli otto vertici stanno in una sola classe e che $\chi = -2$. Poi scrivi una presentazione di $\pi_1(M_2)$ per la @prop:cw-presentation.
:::

::: exercise exr:cw-rp2-cells {level=1}
Dai a $\mathbb{R}P^2$ la struttura della @prop:cw-projective. Descrivi le sue tre celle come insiemi di rette per l'origine di $\mathbb{R}^3$. Identifica $\mathbb{R}P^1$ con $S^1$ con $[\cos \theta, \sin \theta] \mapsto e^{2 i \theta}$, e scrivi l'applicazione di attaccamento della $2$-cella come applicazione $S^1 \to S^1$. Trova $\pi_1(\mathbb{R}P^2)$ dalla @prop:cw-presentation.
:::

::: exercise exr:cw-lean-closed-cell {level=1 lean=true}
Dimostra in Lean che ogni cella chiusa di un complesso CW è compatta. In Mathlib un complesso CW è un insieme `C` in uno spazio topologico con un'istanza `CWComplex C`. Il tipo `cell C n` indica le sue celle $n$-dimensionali, e `closedCell n i` è la cella chiusa della cella `i`.

```lean
import Mathlib.Topology.CWComplex.Classical.Basic

open Topology RelCWComplex

example {X : Type*} [TopologicalSpace X] (C : Set X) [CWComplex C] (n : ℕ) (i : cell C n) :
    IsCompact (closedCell n i) := by
  sorry
```
:::

::: exercise exr:cw-sphere-word {level=2}
Prendi il poligono della parola $a a^{-1}$ come disco chiuso $D^2$, con vertici $1$ e $-1$, in modo che l'incollaggio identifichi $z$ con $\bar{z}$ per $z \in S^1$. Per $(x, y) \in D^2$ sia $\rho = \sqrt{1 - x^2}$, e sia
$$ f(x, y) = \bigl( x, \ \rho \cos(\pi y / \rho), \ \rho \sin(\pi y / \rho) \bigr) \quad (\rho > 0) , \qquad f(\pm 1, 0) = (\pm 1, 0, 0) . $$
Dimostra che $f$ è un'applicazione continua suriettiva su $S^2$ che incolla esattamente i punti $z$ e $\bar{z}$ di $S^1$. Concludi che $X_{a a^{-1}} \cong S^2$.
:::

::: exercise exr:cw-cpn-cells {level=2}
Dimostra che l'applicazione $\mathbb{C}P^1 \to S^2 \subseteq \mathbb{C} \times \mathbb{R}$ data da
$$ [z_0, z_1] \mapsto \frac{\bigl( 2 z_0 \bar{z}_1, \ |z_0|^2 - |z_1|^2 \bigr)}{|z_0|^2 + |z_1|^2} $$
è ben definita ed è un omeomorfismo. Scrivi l'applicazione di attaccamento della $4$-cella di $\mathbb{C}P^2$ nella @prop:cw-projective come applicazione $S^3 \to S^2$, e verifica che è suriettiva.
:::

::: exercise exr:cw-s-infinity {level=2}
Questo esercizio dà una seconda dimostrazione che $S^\infty$ è contraibile.

1. Usa il @thm:cw-compact-finite per dimostrare che ogni laccio in $S^\infty$ è contenuto in qualche $S^n$. Deduci che $S^\infty$ è semplicemente connesso.
2. Sia $O(x) = (0, x_1, 0, x_2, 0, x_3, \ldots)$. Dimostra che $(1 - t) x + t O(x) \neq 0$ per $x \in S^\infty$ e $t \in I$, e che $\cos(\pi t / 2) O(x) + \sin(\pi t / 2) e_1$ è un vettore unitario.
3. Usa queste due formule per costruire una contrazione di $S^\infty$, e verifica che è continua come nella dimostrazione della @prop:cw-s-infinity.
:::

::: exercise exr:cw-name-words {level=2}
Trova $V$, $\chi$ e il tipo delle parole $a b c d a^{-1} b^{-1} c^{-1} d^{-1}$, $a b c a^{-1} c b$ e $a b a c b c$ con l'@alg:cw-word, a mano. Dai il nome alle loro superfici con il @thm:cw-classification. Poi verifica le risposte con la funzione `Classify` di `examples/G5/surfaces/surfaces.go`.
:::

::: exercise exr:cw-rpn-subcomplexes {level=2}
Trova tutti i sottocomplessi di $\mathbb{R}P^n$ con la struttura della @prop:cw-projective. Poi trova tutti i sottocomplessi di $S^n$ con la struttura di due celle in ogni dimensione, e contali.
:::

::: exercise exr:cw-compute-words {level=2 compute=true}
Usa le funzioni `NormalForm` e `Words` di `examples/G5/surfaces/surfaces.go`.

1. Stampa i passaggi di `NormalForm` per le tre parole dell'@exr:cw-name-words e per la parola dell'@exr:cw-reduce-by-hand.
2. Per $n \le 4$, conta le parole con $n$ coppie le cui lettere compaiono per la prima volta in ordine alfabetico con esponente $+1$, ordinate per superficie.
3. I conteggi per la sfera sono $1, 2, 5, 14$. Dimostra che le parole di $S^2$ in questo elenco sono le parole orientabili in cui due coppie non si incrociano mai. Due coppie $a$ e $b$ si incrociano se la parola ha la forma $a \ldots b \ldots a^{-1} \ldots b^{-1}$.
:::

::: exercise exr:cw-earring {level=2}
Sia $C_n$ la circonferenza di raggio $1/n$ centrata nel punto $(1/n, 0)$ di $\mathbb{R}^2$, e sia $H = \bigcup_{n \ge 1} C_n$. Questo è l'orecchino delle Hawaii. Dimostra che $H \setminus \{ 0 \}$ ha infinite componenti. Dimostra che un complesso CW finito privato di un punto ha solo un numero finito di componenti. Deduci dal @thm:cw-compact-finite che $H$ non è omeomorfo a un complesso CW.
:::

::: exercise exr:cw-hep-deformation {level=3}
Sia $A$ un sottocomplesso di un complesso CW $X$, e sia $R = X \times \{ 0 \} \cup A \times I$. Dimostra che $R$ è un retratto per deformazione di $X \times I$. Prima dimostra che $D^n \times \{ 0 \} \cup S^{n-1} \times I$ è un retratto per deformazione di $D^n \times I$, con l'omotopia lineare alla retrazione $r$ del @thm:htpy-disc-hep. Poi fai la deformazione delle celle $n$-dimensionali nell'intervallo di tempo $[2^{-n-1}, 2^{-n}]$.
:::

::: exercise exr:cw-reduce-by-hand {level=3}
Sia $w = a b a^{-1} c b^{-1} c^{-1}$. Trova le classi dei suoi vertici. Riduci $w$ alla forma normale seguendo i passi della dimostrazione del @thm:cw-classification. Per ogni mossa, indica il passo e la parte del @lem:cw-moves che utilizza.
:::

::: exercise exr:cw-step-four {level=3}
Questo esercizio completa il passo 4 della dimostrazione del @thm:cw-classification. Sia $w$ una parola con $V = 1$ in cui ogni coppia attorta è un blocco $x x$. Sia $a$ una coppia dritta che non fa parte di un blocco $c d c^{-1} d^{-1}$, e scrivi $w = a P a^{-1} Q$.

1. Dimostra che ogni blocco di $w$ è contenuto in $P$ o in $Q$.
2. Supponi che nessuna coppia abbia un lato in $P$ e l'altro in $Q$. Dimostra che i vertici dalla fine di $a$ all'inizio di $a^{-1}$ formano un'unione di classi che non contiene l'inizio di $a$. Deduci che esiste una coppia $b$ come nel passo 4.
3. Dimostra che la mossa del manico mantiene $V = 1$ e tutti i blocchi, e che il passo 4 termina dopo al più $E / 2$ mosse del manico.
4. Applica i passi 4 e 5 alla parola $x x a b c d a^{-1} b^{-1} c^{-1} d^{-1}$, e verifica il risultato con $\chi$.
:::

::: exercise exr:cw-klein-diagonal {level=3}
Taglia il quadrato $a b a b^{-1}$ di $K$ lungo la diagonale $c$ dall'inizio del primo $a$ alla fine di $b$. Capovolgi uno dei due triangoli e incollali lungo $a$, con il @lem:cw-cut-paste. Dimostra che il risultato è una parola della forma $x x y y$. Deduci la @prop:cw-klein-rp2 dalla @prop:cw-sum-words.
:::

::: exercise exr:cw-handle-crosscap {level=3}
1. Usa la @prop:cw-three-crosscaps e la @prop:cw-sum-words per dimostrare che $M_g \# \mathbb{R}P^2 \cong N_{2g+1}$ per $g \ge 1$.
2. Deduci che $M_g \# N_h \cong N_{2g+h}$ per $g, h \ge 1$.
3. Verifica la risposta della parte 2 con $\chi$ e il @thm:cw-classification.
:::

::: exercise exr:cw-dehn1907 {level=4 source=dehn1907}
Dehn e Heegaard [@dehn1907] ridussero il poligono di una superficie a una forma normale con tagli e incollaggi. Una forma normale che conserva i manici di una superficie non orientabile usa uno o due blocchi attorti. Sia $H_g$ la parola $c_1 d_1 c_1^{-1} d_1^{-1} \cdots c_g d_g c_g^{-1} d_g^{-1}$.

1. Dimostra che ogni $N_h$ è omeomorfo a esattamente una delle superfici $X_{x x H_g}$ e $X_{x x y y H_g}$ con $g \ge 0$.
2. Trova $\pi_1$ di queste superfici dalle parole, e dimostra che l'abelianizzazione è visibile dalla relazione.
3. Dimostra che $X_{x x y y H_g} \cong K \# M_g$ per $g \ge 1$.
:::

::: exercise exr:cw-brahana1921 {level=4 source=brahana1921}
Brahana [@brahana1921] diede la prima dimostrazione completa che ogni parola di un poligono si riduce a una forma normale. Partì da una superficie tagliata in triangoli. Sia $W$ una famiglia di $F$ parole di lunghezza $3$ la cui superficie è connessa.

1. Dimostra che puoi ordinare i triangoli in modo che ogni triangolo dopo il primo abbia un lato incollato a un lato di un triangolo precedente.
2. Incollali in questo ordine. Dimostra che il risultato è una parola di lunghezza $F + 2$.
3. Dimostra che questa parola ha lo stesso numero $V$ di classi di vertici di $W$, e verifica che il suo $\chi$ è uguale a $\chi(W)$.
4. Per la triangolazione della @fig:cw-triangulation, quanto è lunga la parola, e che superficie ottieni?
:::
