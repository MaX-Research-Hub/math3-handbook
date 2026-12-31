---
title: Esercizi
source: content/G4-manifolds/03-submersions-immersions/exercises.md
source_hash: "398b3a63"
translator: agent
reviewed_by: ""
---

::: exercise exr:sie-rank-square {level=1}
Considera $F \colon \mathbb{C} \to \mathbb{C}$, $F(z) = z^2$, come applicazione di $\mathbb{R}^2$. Trova la matrice jacobiana di $F$ in $z = x + iy$ e il rango di $F$ in ogni punto. Dimostra che $F$ è un diffeomorfismo locale su $\mathbb{C} \setminus \{0\}$ e che $0$ è il suo unico valore critico. Quanti punti ha ogni insieme di livello $F^{-1}(w)$?
:::

::: exercise exr:sie-torus-critical {level=1}
Sia $h$ l'altezza del toro in piedi dell'@ex:sie-torus-height. Dimostra che $h^{-1}(0)$ è l'unione di due circonferenze e che $h^{-1}(2)$ è una circonferenza, risolvendo $(2 + \cos v)\sin u = c$ nel quadrato degli angoli. Per quali valori di $c$ l'insieme di livello non è una sottovarietà regolare?
:::

::: exercise exr:sie-sl2 {level=1}
Scrivi una matrice $2 \times 2$ come $(a, b, c, d) \in \mathbb{R}^4$. Dimostra che $SL(2, \mathbb{R}) = \{ ad - bc = 1 \}$ è una sottovarietà regolare chiusa di $\mathbb{R}^4$ di dimensione $3$ calcolando il gradiente di $ad - bc$. Trova il suo spazio tangente in $I$ e in $\begin{pmatrix} 2 & 0 \\ 0 & 1/2 \end{pmatrix}$. $SL(2, \mathbb{R})$ è compatto?
:::

::: exercise exr:sie-curve-immersion {level=1}
Sia $c(t) = (t^3 - t, t^2)$. Stabilisci, con motivazioni, se $c$ è un'immersione, un'immersione iniettiva o un embedding liscio su ognuno degli intervalli $\mathbb{R}$, $(-1, \infty)$ e $(-1, 1)$. Ripeti per $t \mapsto (t^3, t^2)$ su $\mathbb{R}$.
:::

::: exercise exr:sie-eight-not-submanifold {level=2}
Dimostra che la figura a otto $E$ della @prop:sie-figure-eight non è una sottovarietà regolare di $\mathbb{R}^2$ di nessuna dimensione. Usa le curve $\beta$ e $\tilde\beta$ della @sec:sie-immersed e la @prop:sie-tangent-subspace, come nella dimostrazione per il cono nella @sec:sie-level-sets. Dimostra che $E \setminus \{(0, 0)\}$ è una sottovarietà regolare.
:::

::: exercise exr:sie-tangent-on {level=2}
Sia $A \in O(n)$. Dimostra che $T_A O(n) = \{ AB : B^{\mathsf{T}} = -B \}$ in due modi: dal nucleo di $dF_A$ nella @prop:sie-orthogonal-group, e dalle curve $t \mapsto A\,\gamma(t)$ per le curve $\gamma$ in $O(n)$ per $I$. Trova $T_A O(2)$ per la riflessione $A = \operatorname{diag}(1, -1)$.
:::

::: exercise exr:sie-graph-saddle {level=2}
Sia $S = \{ (x, y, z) : z = xy \}$. Dai una carta adattata per $S$ che copra tutto $S$. Dimostra inoltre che $S$ è un insieme di livello regolare di $F(x, y, z) = z - xy$. Trova $T_pS$ in $p = (1, 2, 2)$ con tutti e due i metodi, mediante la @prop:sie-tangent-subspace e mediante l'@eq:sie-kernel, e verifica che le risposte coincidano.
:::

::: exercise exr:sie-cone {level=2}
Sia $C = \{ x^2 + y^2 = z^2 \}$ e $C_+ = C \cap \{ z \ge 0 \}$.

1. Dimostra che $C \setminus \{\mathbf{0}\}$ è una sottovarietà regolare di $\mathbb{R}^3$ di dimensione $2$.
2. Dimostra che la proiezione $(x, y, z) \mapsto (x, y)$ è un omeomorfismo di $C_+$ su $\mathbb{R}^2$, quindi $C_+$ è una varietà topologica.
3. Dimostra che $C_+$ non è una sottovarietà regolare. Supponi che lo sia, prendi il suo piano tangente $P$ in $\mathbf{0}$ e proietta $C_+$ su un piano coordinato sul quale la proiezione di $P$ è iniettiva.
:::

::: exercise exr:sie-hopf-fibre {level=2}
Dimostra che $H(1/\sqrt{2}, 1/\sqrt{2}) = (1, 0, 0)$. Trova la fibra dell'applicazione di Hopf sopra $(1, 0, 0)$ e la sua immagine mediante la proiezione stereografica $(x_1, x_2, x_3, x_4) \mapsto (x_1, x_2, x_3)/(1 - x_4)$. Dimostra che questa immagine sta nel piano $x_1 = x_3$ e non incontra mai l'asse $x_3$.
:::

::: exercise exr:sie-rank-normal-form {level=3}
Sia $F(x, y) = \big( x + y, (x + y)^2 \big)$ su $\mathbb{R}^2$. Dimostra che $F$ ha rango costante $1$. Segui la dimostrazione del @thm:sie-rank-theorem per trovare carte esplicite $\varphi$ e $\psi$ di $\mathbb{R}^2$, ognuna definita su tutto $\mathbb{R}^2$, tali che $\psi \circ F \circ \varphi^{-1}(u, v) = (u, 0)$. Descrivi l'immagine di $F$ e i suoi insiemi di livello.
:::

::: exercise exr:sie-level-set-chart {level=3}
Sia $f(x, y, z) = x^2 + y^2 + z^2$. Dimostra che $\varphi(x, y, z) = (x, y, f(x, y, z) - 1)$ è un diffeomorfismo del semispazio $\{ z > 0 \}$ su un insieme aperto di $\mathbb{R}^3$, e che è una carta adattata per $S^2$ dopo aver riordinato le coordinate. Trova $\varphi^{-1}$. Quale carta di $S^2$ fornisce, e come si confronta con la carta grafico della @prop:sie-graph?
:::

::: exercise exr:sie-dense-not-embedded {level=3}
Sia $L = \gamma(\mathbb{R})$ la retta densa della @prop:sie-dense-line. Dimostra che $L$ non è una sottovarietà regolare di $T^2$ di nessuna dimensione. Prima dimostra che una sottovarietà regolare è localmente chiusa: ogni punto ha un intorno $U$ in cui $U \cap S$ è chiuso in $U$. Poi dimostra che un insieme localmente chiuso e denso è aperto, e che $T^2 \setminus L$ è denso.
:::

::: exercise exr:sie-hopf-cpn {level=3}
Lo spazio proiettivo complesso $\mathbb{C}P^n$ è l'insieme delle rette complesse per $0$ in $\mathbb{C}^{n+1}$, con le carte $[z] \mapsto (z_0/z_j, \dots, \widehat{z_j/z_j}, \dots, z_n/z_j)$ su $\{ z_j \ne 0 \}$, nello stesso modo di $\mathbb{R}P^n$ nel Capitolo 1. Dimostra che $\pi \colon S^{2n+1} \to \mathbb{C}P^n$, $\pi(z) = [z]$, è una submersione suriettiva le cui fibre sono le circonferenze $\{ \lambda z : |\lambda| = 1 \}$. Per $n = 1$, metti in relazione $\pi$ con l'applicazione di Hopf con l'@eq:sie-hopf-chart.
:::

::: exercise exr:sie-compact-no-submersion {level=3}
Sia $M$ compatta e non vuota e $N$ connessa, con $\dim M = \dim N$, e sia $F \colon M \to N$ un'immersione. Dimostra che $F$ è suriettiva, che $N$ è compatta e che ogni fibra $F^{-1}(q)$ è finita. Concludi che non esiste un'immersione di $S^2$ in $\mathbb{R}^2$, né un'immersione di $T^2$ in $S^1 \times \mathbb{R}$.
:::

::: exercise exr:sie-hopf {level=4 source=hopf1931}
Hopf dimostrò che due fibre qualsiasi di $H$ sono allacciate. Lavora nella rappresentazione stereografica della @fig:sie-hopf. Sia $D$ il disco aperto unitario del piano $x_3 = 0$, delimitato dalla fibra sopra $N$.

1. Dimostra che la fibra sopra il polo sud incontra $D$ una volta, nell'origine.
2. Sia $q$ né $N$ né il polo sud, e sia $\varphi_N(q) = a$. La fibra sopra $q$ è $t \mapsto e^{it}(a, 1)/\sqrt{1 + |a|^2}$. Dimostra che incontra il piano $x_3 = 0$ in $t = \pm\pi/2$, e che esattamente uno di questi due punti appartiene a $D$.
3. Il numero di allacciamento di due circonferenze disgiunte in $\mathbb{R}^3$ conta, con i segni, i punti in cui una di esse attraversa una superficie delimitata dall'altra. Dimostra che l'attraversamento nella parte 2 è trasversale e concludi che la fibra sopra $q$ e la fibra sopra $N$ hanno numero di allacciamento $\pm 1$.
:::

::: exercise exr:sie-whitney {level=4 source=whitney1944b}
L'ombrello di Whitney è $W(x, y) = (x^2, xy, y)$ da $\mathbb{R}^2$ a $\mathbb{R}^3$.

1. Dimostra che $W$ è un'immersione in ogni punto tranne l'origine.
2. Dimostra che l'immagine di $W$ è l'insieme $\{ (X, Y, Z) : Y^2 = XZ^2, X \ge 0 \}$.
3. Dimostra che $W(p) = W(p')$ con $p \ne p'$ solo per $p = (x, 0)$ e $p' = (-x, 0)$, quindi l'immagine incontra se stessa lungo il semiasse $X > 0$.
4. Whitney dimostrò che un'applicazione di una superficie in $\mathbb{R}^3$ può essere modificata di poco in modo che, vicino a ogni punto in cui non è un'immersione, assuma questa forma in carte opportune. Perché nessuna piccola modifica può eliminare un punto di questo tipo? Considera il numero di punti doppi vicino ad esso.
:::

::: exercise exr:sie-compute {level=2 compute=true}
Usa il pacchetto `examples/G4/rank`.

1. Usa `RankAt` sulla parametrizzazione $X$ dell'@eq:sie-upright-torus in $1000$ punti casuali del quadrato degli angoli, con $h = 10^{-5}$ e $\tau = 10^{-6}$. Mostra a mano che i valori singolari di $dX$ sono $2 + \cos v$ e $1$, e confronta con `SingularValues`.
2. Esegui `Critical` su `TorusHeight` con griglie di $n = 20$, $50$ e $200$ punti per lato. L'elenco dei punti critici dipende da $n$?
3. Aggiungi il termine $0.3\cos u$ all'altezza, $\hat{h}(u, v) = (2 + \cos v)\sin u + 0.3\cos u$. Quanti punti critici trova `Critical`, e quali sono i valori critici?
:::

::: exercise exr:sie-lean {level=2 lean=true}
Mathlib dimostra che la sfera unitaria di uno spazio con prodotto scalare reale $E$ di dimensione $n + 1$ è una varietà liscia di dimensione $n$, con le carte stereografiche. Dimostra che l'inclusione della sfera in $E$ è liscia.

```lean
open Metric Module in
open scoped Manifold ContDiff in
example {E : Type*} [NormedAddCommGroup E] [InnerProductSpace ℝ E] {n : ℕ}
    [Fact (finrank ℝ E = n + 1)] :
    ContMDiff (𝓡 n) 𝓘(ℝ, E) ∞ ((↑) : sphere (0 : E) 1 → E) := by
  sorry
```
:::

::: lean exr:sie-lean
:::
