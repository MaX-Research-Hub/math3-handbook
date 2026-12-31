---
title: Esercizi
source: content/G5-algebraic-topology/01-homotopy/exercises.md
source_hash: "c4e9dacc"
translator: agent
reviewed_by: ""
---

::: exercise exr:htpy-letters-word {level=1}
Ordina le lettere della parola TOPOLOGY, nel maiuscolo sans serif della @fig:htpy-letters, per tipi omotopici. Trova due lettere della parola che hanno lo stesso tipo omotopico ma non sono omeomorfe, e dimostra che non lo sono.
:::

::: exercise exr:htpy-rn-contract {level=1}
Scrivi un'omotopia dall'identità di $\mathbb{R}^n$ all'applicazione costante in un punto $c$. Verifica che è continua e che mantiene $c$ fisso a ogni istante.
:::

::: exercise exr:htpy-retract-closed {level=1}
Dimostra la @prop:htpy-retract-closed: un retratto $A$ di uno spazio di Hausdorff $X$ è chiuso. (Mostra che $A = \{ x : r(x) = x \}$ e che il complementare è aperto.) Dai un esempio di un retratto non chiuso in uno spazio che non è di Hausdorff.
:::

::: exercise exr:htpy-mobius-minus-core {level=1}
Sia $M$ il nastro di Möbius dell'@ex:htpy-mobius e $C$ la sua circonferenza centrale. Mostra che $M \setminus C$ ha il tipo omotopico di $S^1$. Spingi ogni punto allontanandolo dal centro verso il bordo del nastro.
:::

::: exercise exr:htpy-lean-contractible {level=1 lean=true}
Dimostra in Lean che $\mathbb{R}^n$ è contraibile. In Mathlib, `EuclideanSpace ℝ (Fin n)` è $\mathbb{R}^n$, e `ContractibleSpace X` afferma che $X$ ha il tipo omotopico di un punto.

```lean
import Mathlib.Analysis.Convex.Contractible
import Mathlib.Analysis.InnerProductSpace.PiL2

example (n : ℕ) : ContractibleSpace (EuclideanSpace ℝ (Fin n)) := by
  sorry
```
:::

::: exercise exr:htpy-punctured-explicit {level=2}
Sia $p \in \mathbb{R}^n$ e $\rho > 0$. Scrivi una retrazione per deformazione esplicita di $\mathbb{R}^n \setminus \{ p \}$ sulla sfera $|x - p| = \rho$, e verifica le tre condizioni della @def:htpy-deformation-retraction.
:::

::: exercise exr:htpy-into-contractible {level=2}
Sia $Y$ contraibile. Mostra che ogni applicazione $f \colon X \to Y$ è nullomotopa e che due applicazioni qualsiasi $X \to Y$ sono omotope. Ogni applicazione da uno spazio contraibile è nullomotopa?
:::

::: exercise exr:htpy-contractible-id {level=2}
Mostra che uno spazio $X$ è contraibile esattamente quando $X$ non è vuoto e $\mathrm{id}_X$ è nullomotopa. Poi mostra che uno spazio contraibile è connesso per archi.
:::

::: exercise exr:htpy-solid-torus {level=2}
Mostra che il toro pieno $S^1 \times D^2$ ha una retrazione per deformazione sulla circonferenza $S^1 \times \{ 0 \}$. Poi mostra che il toro pieno in $\mathbb{R}^3$ ottenuto ruotando il disco $(x - 2)^2 + z^2 \le 1$, $y = 0$, attorno all'asse $z$ è omeomorfo a $S^1 \times D^2$.
:::

::: exercise exr:htpy-projective-minus-point {level=2}
Il piano proiettivo $\mathbb{R}P^2$ è il disco $D^2$ con $x$ e $-x$ incollati per ogni $x \in S^1$. Mostra che $\mathbb{R}P^2$ privato della classe del centro si retrae per deformazione sull'immagine di $S^1$, e che questa immagine è una circonferenza.
:::

::: exercise exr:htpy-cone-cylinder {level=2}
Mostra che il cilindro di applicazione dell'applicazione da $X$ a un punto è omeomorfo al cono $C X$, e che il cilindro di applicazione di $\mathrm{id}_X$ è omeomorfo a $X \times I$. Usa la proprietà universale del quoziente in tutte e due le direzioni.
:::

::: exercise exr:htpy-core-compute {level=2 compute=true}
Usa la funzione `Core` del pacchetto Go `finitespace` sugli spazi di facce di dieci complessi. I primi cinque sono un punto, un lato, un cammino di tre vertici, il bordo di un triangolo e il triangolo. I tre successivi sono il bordo di un quadrato, due triangoli con un lato in comune, e due bordi di triangolo con un vertice in comune. Gli ultimi due sono il grafo theta con ogni lato spezzato in due e il bordo di un tetraedro. Elenca il numero di punti di ogni spazio di facce e del suo nucleo. Quali nuclei sono formati da un punto, e perché quelli sono i complessi contraibili?
:::

::: exercise exr:htpy-mapping-cylinder-proof {level=3}
Dimostra il @thm:htpy-mapping-cylinder. Mostra che la formula per $H$ rispetta l'incollaggio $[x, 1] = f(x)$, e che $H$ è continua su $M_f \times I$ per il @lem:htpy-quotient-product. Verifica che $H$ è una retrazione per deformazione su $Y$.
:::

::: exercise exr:htpy-disc-hep-proof {level=3}
Completa la dimostrazione del @thm:htpy-disc-hep. Mostra che le due formule per $r$ coincidono dove $|x| = 1 - t/2$, che $r$ manda $D^n \times I$ in $D^n \times \{ 0 \} \cup S^{n-1} \times I$, e che $r$ fissa i punti di questo insieme. Mostra inoltre che $r(x, t)$ sta sulla retta per $(0, 2)$ e $(x, t)$.
:::

::: exercise exr:htpy-comb {level=3}
Sia $P$ lo spazio pettine. Mostra che $P$ ha una retrazione per deformazione su ogni punto $(x, 0)$ della sua base. Poi mostra che per $0 < y \le 1$ non ha alcuna retrazione per deformazione sul punto $(0, y)$, come nella @prop:htpy-comb-no-retraction.
:::

::: exercise exr:htpy-triangle-boundary-core {level=3}
Sia $X$ lo spazio di facce del bordo del triangolo con vertici $0$, $1$ e $2$. Disegna il suo diagramma di Hasse. Mostra che $X$ non ha punti di battuta, quindi è il proprio nucleo e ha $6$ punti. Mostra che $X$ non è omeomorfo alla circonferenza a quattro punti, e concludi che i due spazi hanno tipi omotopici diversi. Poi trova uno spazio finito di $8$ punti che sia uno spazio finito minimale e sia un modello del bordo di un quadrato.
:::

::: exercise exr:htpy-stong {level=4 source=stong1966}
Mostra che uno spazio finito minimale connesso con più di un punto ha almeno quattro punti. Poi mostra che uno spazio finito minimale connesso con esattamente quattro punti è omeomorfo alla circonferenza a quattro punti. (Parti da un punto minimale $x$, e considera gli elementi minimali di $\hat{F}_x$.)
:::

::: exercise exr:htpy-mccord {level=4 source=mccord1966}
Sia $S$ la circonferenza a quattro punti, con $a, b < c, d$. Le sue catene $\{ a, c \}$, $\{ a, d \}$, $\{ b, c \}$ e $\{ b, d \}$ sono i lati di un quadrato $Q$ con vertici $a$, $c$, $b$ e $d$, in questo ordine. Definisci $\mu \colon Q \to S$ ponendo $\mu(v) = v$ in un vertice, e $\mu(z)$ uguale all'estremo minore del lato per un punto $z$ interno a un lato. Mostra che $\mu$ è continua e che $\mu^{-1}(U_v)$ è contraibile per ogni punto $v$ di $S$. McCord dimostrò che un'applicazione con questa proprietà induce isomorfismi su tutti i gruppi di omotopia, e che la stessa costruzione funziona per ogni spazio $T_0$ finito.
:::
