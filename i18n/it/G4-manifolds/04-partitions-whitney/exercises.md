---
title: Esercizi
source: content/G4-manifolds/04-partitions-whitney/exercises.md
source_hash: "a6fd9144"
translator: agent
reviewed_by: ""
---

::: exercise exr:pou-flat-bump {level=1}
Sia $g$ la funzione dell'@eq:pou-flat. Dimostra che $f(t) = g(t) \, g(1 - t)$ è liscia su $\mathbb{R}$ e positiva esattamente su $(0, 1)$. Scrivi $f(t)$ come un'unica esponenziale per $0 < t < 1$ e trova il valore massimo di $f$.
:::

::: exercise exr:pou-line-partition {level=1}
Copri $\mathbb{R}$ con gli intervalli $U_k = (k - 1, k + 1)$, $k \in \mathbb{Z}$. Sia $S(x) = h(2x + 1/2)$, con la funzione a gradino $h$ dell'@eq:pou-step. Dimostra che $\psi_k(x) = S(x - k + 1/2) - S(x - k - 1/2)$ è una partizione dell'unità liscia subordinata a questo ricoprimento. Dove $\psi_k$ è uguale a $1$?
:::

::: exercise exr:pou-cube-map {level=1}
Sia $F(z) = z^3$ sulla circonferenza unitaria $S^1 \subseteq \mathbb{C}$. Trova tutte le controimmagini di un valore $w$ e dimostra che ogni valore è regolare. Quanto valgono $\deg_2 F$ e il conteggio con segno della @sec:pou-degree-mod-2? Rispondi alle stesse domande per $G(z) = \bar{z}^3$.
:::

::: exercise exr:pou-height-squared {level=1}
Trova i punti critici e i valori critici di $f(x, y, z) = z^2$ su $S^2$. Descrivi gli insiemi di livello $f^{-1}(c)$ per $c < 0$, $c = 0$, $0 < c < 1$, $c = 1$ e $c > 1$. Quali di essi sono sottovarietà lisce?
:::

::: exercise exr:pou-graph-null {level=1}
Dimostra che il grafico di una funzione continua $f \colon [0, 1] \to \mathbb{R}$ ha misura nulla in $\mathbb{R}^2$. Deduci che il grafico di una funzione continua $\mathbb{R} \to \mathbb{R}$ ha misura nulla.
:::

::: exercise exr:pou-proper-maps {level=2}
Quali di queste applicazioni sono proprie: $x \mapsto x^2$ da $\mathbb{R}$ a $\mathbb{R}$; $x \mapsto e^x$ da $\mathbb{R}$ a $\mathbb{R}$; l'inclusione di $S^1$ in $\mathbb{R}^2$; la proiezione $(x, y) \mapsto x$ da $\mathbb{R}^2$ a $\mathbb{R}$? Quali delle applicazioni in $\mathbb{R}$ sono funzioni di esaustione?
:::

::: exercise exr:pou-homotopy-relation {level=2}
Dimostra che l'omotopia liscia è una relazione di equivalenza sulle applicazioni lisce $M \to N$. Per la transitività, componi un'omotopia liscia da $F$ a $G$ con una da $G$ a $K$, dopo averle rese stazionarie tutte e due vicino agli estremi come nella @sec:pou-transversality.
:::

::: exercise exr:pou-veronese {level=2}
Sia $V \colon S^2 \to \mathbb{R}^6$ definita da $V(x, y, z) = (x^2, y^2, z^2, xy, xz, yz)$.

1. Dimostra che $V(\mathbf{p}) = V(\mathbf{q})$ se e solo se $\mathbf{q} = \pm \mathbf{p}$.
2. Dimostra che $dV_{\mathbf{p}}$ è iniettiva. Suggerimento: $V(\mathbf{p})$ contiene gli elementi della matrice $\mathbf{p} \mathbf{p}^{\mathsf T}$, e $\mathbf{v} \mathbf{p}^{\mathsf T} + \mathbf{p} \mathbf{v}^{\mathsf T}$ manda $\mathbf{p}$ in $\mathbf{v}$ quando $\mathbf{v} \perp \mathbf{p}$.
3. Deduci che $V$ induce un embedding liscio di $\mathbb{R}P^2$ in $\mathbb{R}^6$, con immagine contenuta in un iperpiano.
:::

::: exercise exr:pou-degree-powers {level=2}
Per $k \in \mathbb{Z}$, sia $F_k(z) = z^k$ su $S^1$. Calcola $\deg_2 F_k$ per ogni $k$. Dimostra che $F_2$ non è omotopa in modo liscio all'identità e che $F_3$ non è omotopa in modo liscio a un'applicazione costante. Perché $\deg_2$ non dimostra che $F_3$ e l'identità non sono omotope?
:::

::: exercise exr:pou-torus-curves {level=2}
Sul toro $T^2 = S^1 \times S^1$ sia $Z = S^1 \times \{ 1 \}$ e per $k \in \mathbb{Z}$ sia $\gamma_k(t) = (e^{it}, e^{ikt})$, un'applicazione $S^1 \to T^2$ con parametro angolare $t$. Per quali $k$ si ha $\gamma_k \pitchfork Z$? Trova il numero di punti di $\gamma_k^{-1}(Z)$ in tal caso.
:::

::: exercise exr:pou-compute {level=2 compute=true}
Il pacchetto `examples/G4/whitney` contiene il trifoglio $\gamma(t) = (\sin t + 2 \sin 2t, \ \cos t - 2 \cos 2t, \ -\sin 3t)$, il suo versore tangente unitario, la funzione `NearTangentFraction` e la funzione `Crossings`.

1. Esegui `NearTangentFraction` con le tolleranze $0.1$, $0.05$ e $0.025$. Le direzioni entro un angolo $\varepsilon$ da una retta tangente formano una striscia di larghezza circa $2\varepsilon$ attorno alle due curve $\pm \gamma'/\lVert \gamma' \rVert$ della @fig:pou-whitney-projection. Usa questo per stimare la lunghezza $L$ di ogni curva.
2. Conta gli incroci delle proiezioni lungo $200$ direzioni casuali. Qual è il conteggio più piccolo che ottieni? Perché nessuna direzione può dare $0$?
3. Usa `Count` sull'applicazione `Folded` della @fig:pou-degree per trovare valori con $1$ e con $3$ controimmagini.
:::

::: exercise exr:pou-lean {level=2 lean=true}
In Mathlib, il lemma di Urysohn liscio della @prop:pou-cutoff è `exists_contMDiffMap_zero_one_of_isClosed`. Usalo per dimostrare che per insiemi chiusi disgiunti $s$ e $t$ di $\mathbb{R}$ esiste una funzione liscia che vale $0$ su $s$, $1$ su $t$ e assume valori in $[0, 1]$.

```lean
open Manifold Set ContDiff in
example {s t : Set ℝ} (hs : IsClosed s) (ht : IsClosed t) (hd : Disjoint s t) :
    ∃ f : C^∞⟮𝓘(ℝ, ℝ), ℝ; 𝓘(ℝ, ℝ), ℝ⟯, EqOn f 0 s ∧ EqOn f 1 t ∧ ∀ x, f x ∈ Icc 0 1 := by
  sorry
```
:::

::: lean exr:pou-lean
:::

::: exercise exr:pou-sard-line {level=3}
Dimostra il teorema di Sard per una funzione di classe $C^1$ $f \colon \mathbb{R} \to \mathbb{R}$ direttamente. Sia $C$ l'insieme dei punti critici in $[0, 1]$. Dato $\varepsilon > 0$, usa la continuità uniforme di $f'$ su $[0, 1]$ per coprire $f(C)$ con intervalli di lunghezza totale al più $\varepsilon$.
:::

::: exercise exr:pou-algebra {level=3}
Sia $p$ un polinomio a coefficienti complessi di grado $d \ge 1$. Per mezzo delle carte stereografiche di $S^2$, $p$ induce un'applicazione liscia $F \colon S^2 \to S^2$ con $F(\infty) = \infty$.

1. Dimostra che $F$ ha solo un numero finito di punti critici.
2. Dimostra che l'insieme dei valori regolari di $F$ è connesso e che il numero di punti di $F^{-1}(y)$ è localmente costante su di esso.
3. Deduci che $F$ è suriettiva, e quindi che $p$ ha una radice.
:::

::: exercise exr:pou-perron {level=3}
Sia $K \subseteq \mathbb{R}^k$ un compatto convesso con punto interno.

1. Dimostra che $K$ è omeomorfo a $\bar{B}^k$ mediante un'applicazione radiale rispetto a un punto interno. Deduci che ogni applicazione continua $K \to K$ ha un punto fisso.
2. Sia $A$ una matrice $n \times n$ a elementi positivi e sia $\Delta = \{ \mathbf{x} \in \mathbb{R}^n : x_i \ge 0, \ \sum_i x_i = 1 \}$. Applica la parte 1 all'applicazione $\mathbf{x} \mapsto A\mathbf{x} / \sum_i (A\mathbf{x})_i$ su $\Delta$ e deduci che $A$ ammette un autovettore a componenti positive relativo a un autovalore positivo.
:::

::: exercise exr:pou-intersection-mod-2 {level=3}
Sia $M$ compatta, $Z \subseteq N$ una sottovarietà regolare chiusa e sia $\dim M + \dim Z = \dim N$. Per un'applicazione liscia $F \colon M \to N$ con $F \pitchfork Z$, sia $I_2(F, Z)$ il numero di punti di $F^{-1}(Z)$ modulo $2$.

1. Dimostra che $F^{-1}(Z)$ è finito.
2. Segui la dimostrazione del @thm:pou-mod2-degree per mostrare che $I_2(F, Z) = I_2(G, Z)$ quando $F$ e $G$ sono omotope in modo liscio e tutte e due trasversali a $Z$.
3. Usa le curve dell'@exr:pou-torus-curves per dimostrare che $\gamma_1$ non è omotopa in modo liscio a un'applicazione costante $S^1 \to T^2$.
:::

::: exercise exr:pou-sard-paper {level=4 source=sard1942}
Leggi l'articolo di Sard del 1942 [@sard1942]. Quale classe di applicazioni tratta e quale grado di liscezza assume per un'applicazione $\mathbb{R}^m \to \mathbb{R}^n$? Enuncia il suo teorema principale con parole tue. Che cosa dice a proposito delle applicazioni di classe $C^r$ con $r$ troppo piccola, e quale esempio cita a questo proposito?
:::

::: exercise exr:pou-brouwer-paper {level=4 source=brouwer1911}
Leggi l'articolo di Brouwer del 1911 sulle applicazioni tra varietà [@brouwer1911]. Come definisce il grado di un'applicazione e per quali applicazioni? Quale forma del teorema del punto fisso dimostra e come usa il grado per dimostrarlo? Confronta la sua approssimazione di un'applicazione continua con quella nella dimostrazione del @thm:pou-brouwer.
:::
