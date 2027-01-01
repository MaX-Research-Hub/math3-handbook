---
title: Esercizi
source: content/C5-data-analysis/09-spectral-clustering/exercises.md
source_hash: "741d4f32"
translator: agent
reviewed_by: ""
---

::: exercise exr:spc-path-laplacian {level=1}
Sia $P_4$ il cammino con vertici 1, 2, 3, 4 e archi $\{1, 2\}$, $\{2, 3\}$, $\{3, 4\}$, tutti di peso 1. Scrivi $D$, $L$ e $L_{\mathrm{sym}}$. Dimostra che gli autovalori di $L_{\mathrm{sym}}$ sono $0$, $\frac12$, $\frac32$ e $2$, e trova un autovettore di $L_{\mathrm{rw}}$ per ciascuno.
:::

::: exercise exr:spc-conductance-hand {level=1}
Per il grafo della @fig:spc-cuts, i vertici da 0 a 4 formano il $K_5$ sinistro, i vertici da 5 a 9 quello destro, e il vertice 10 è la foglia. Trova la conduttanza della foglia $\{10\}$, del gruppo destro $\{5, \dots, 9\}$ e dell'insieme $\{0, 1, 2, 3, 4\}$. Dato $\lambda_2(L_{\mathrm{sym}}) = 0.1390$, verifica che ogni valore sta sopra $\lambda_2 / 2$.
:::

::: exercise exr:spc-star {level=1}
Sia $K_{1, m}$ la stella con un centro unito a $m \ge 2$ foglie. Dimostra che $L_{\mathrm{sym}}$ ha autovalori $0$, $1$ con molteplicità $m - 1$, e $2$. Trova la conduttanza della stella.
:::

::: exercise exr:spc-incidence {level=2}
Dai una seconda prova della @prop:spc-quadratic-forms. Orienta ogni arco $e = \{i, j\}$ e sia $B$ la matrice di incidenza della @def:lap-incidence, con righe indicizzate dagli archi. Sia $\Omega$ la matrice diagonale dei pesi degli archi. Dimostra che $L = B^{\mathsf T} \Omega B$, come nella @prop:lap-incidence, e ricava la forma quadratica.
:::

::: exercise exr:spc-gershgorin {level=2}
Fornisci una seconda dimostrazione della @prop:spc-spectrum-range. Dimostra che i dischi di Gershgorin di $L_{\mathrm{rw}}$ (@thm:man-gershgorin) hanno tutti centro 1 e raggio 1, e concludi che gli autovalori reali di $L_{\mathrm{rw}}$ appartengono a $[0, 2]$. Quali dischi ha $L$, e quale stima danno?
:::

::: exercise exr:spc-d-inner {level=2}
Sia $\langle x, y \rangle_D = x^{\mathsf T} D y$. Dimostra che $\langle L_{\mathrm{rw}} x, y \rangle_D = \langle x, L_{\mathrm{rw}} y \rangle_D$. Deduci in un altro modo la parte 2 del @thm:spc-laplacians: $L_{\mathrm{rw}}$ ha autovalori reali e una base di autovettori ortonormali rispetto a $\langle \cdot, \cdot \rangle_D$.
:::

::: exercise exr:spc-bipartite {level=2}
Dimostra che 2 è un autovalore di $L_{\mathrm{sym}}$ se e solo se una componente connessa del grafo è bipartita. Per il viceversa, usa il caso di uguaglianza in $(a - b)^2 \le 2 a^2 + 2 b^2$ nella prova della @prop:spc-spectrum-range.
:::

::: exercise exr:spc-kway-ratio {level=3}
Per una partizione $A_1, \dots, A_k$, sia $H$ la matrice della @sec:spc-cuts con $h_{ij} = 1 / \sqrt{\lvert A_j \rvert}$ per $i \in A_j$.

1. Dimostra che $H^{\mathsf T} H = I_k$ e $\operatorname{RatioCut}(A_1, \dots, A_k) = \operatorname{tr}(H^{\mathsf T} L H)$.
2. Usa l'@eq:eym-trace-max per $-L$ per dimostrare che $\operatorname{tr}(H^{\mathsf T} L H) \ge \lambda_1 + \dots + \lambda_k$ di $L$ per ogni $H$ a colonne ortonormali, con uguaglianza per gli autovettori.
3. Concludi che ogni partizione in $k$ insiemi ha $\operatorname{RatioCut} \ge \lambda_2 + \dots + \lambda_k$ di $L$.
:::

::: exercise exr:spc-kway-ncut {level=3}
Ripeti l'@exr:spc-kway-ratio per il taglio normalizzato, con $h_{ij} = 1 / \sqrt{\operatorname{vol} A_j}$ e $T = D^{1/2} H$. Dimostra che $\operatorname{Ncut}(A_1, \dots, A_k) \ge \lambda_2 + \dots + \lambda_k$ di $L_{\mathrm{sym}}$, e che l'ottimo rilassato è la matrice $U$ dell'@alg:spc-njw.
:::

::: exercise exr:spc-perturbation-rows {level=3}
Siano $Z$ e $\hat U$ matrici $n \times k$ a colonne ortonormali, e sia $Z^{\mathsf T} \hat U = P \cos \Theta \, R^{\mathsf T}$ una SVD, come nella @def:ept-canonical-angles.

1. Con $Q = P R^{\mathsf T}$, dimostra che $\lVert \hat U - Z Q \rVert_F^2 = 2 \sum_i (1 - \cos \theta_i) \le 2 \sum_i \sin^2 \theta_i$.
2. Deduci, nel contesto del @thm:spc-perturbation, che $\lVert \hat U - Z Q \rVert_F \le \sqrt{2k} \, \lVert E \rVert / \delta$.
3. Dimostra che al più $2 k \lVert E \rVert^2 / (\delta^2 r^2)$ righe di $\hat U$ distano $r$ o più dalle righe corrispondenti di $Z Q$.
:::

::: exercise exr:spc-cheeger-tight {level=3}
1. Dimostra che l'ipercubo $Q_d$ ha $\lambda_2(L_{\mathrm{sym}}) = 2/d$ e che un insieme formato da metà dei vertici con una prima coordinata fissa ha conduttanza $1/d$. Deduci dal @thm:spc-cheeger che $\varphi(Q_d) = 1/d$, cosicché nella prima disuguaglianza del teorema vale l'uguaglianza.
2. Dimostra che il ciclo $C_n$ con $n$ pari ha $\lambda_2(L_{\mathrm{sym}}) = 1 - \cos(2 \pi / n)$ e $\varphi(C_n) = 2 / n$. Dimostra che $\varphi(C_n) / \sqrt{2 \lambda_2} \to 1 / \pi$ per $n \to \infty$.
:::

::: exercise exr:spc-ncut-assoc {level=4 source=shimalik2000}
Shi e Malik definiscono l'associazione normalizzata $\operatorname{Nassoc}(A, B) = w(A, A) / \operatorname{vol} A + w(B, B) / \operatorname{vol} B$ per una partizione $V = A \cup B$. Dimostra che $\operatorname{Ncut}(A, B) = 2 - \operatorname{Nassoc}(A, B)$. Quindi il taglio normalizzato rende i gruppi lontani tra loro e compatti al proprio interno in un colpo solo. Vale lo stesso per il taglio rapportato?
:::

::: exercise exr:spc-ncut-walk {level=4 source=vonluxburg2007}
Siano $X_0, X_1$ due passi della passeggiata aleatoria con matrice $P = D^{-1} W$, partendo da $\pi_i = d_i / \operatorname{vol} V$. Dimostra che $\pi$ è stazionaria, e che
$$ \operatorname{Ncut}(A, \bar A) = \Pr(X_1 \in \bar A \mid X_0 \in A) + \Pr(X_1 \in A \mid X_0 \in \bar A) . $$
Quindi una partizione con taglio normalizzato piccolo è una coppia di insiemi che la passeggiata lascia di rado. Esprimi $\varphi(A)$ nello stesso modo.
:::

::: exercise exr:spc-karate-lanczos {level=2 compute=true}
Per il club di karate, calcola il vettore di Fiedler di $L_{\mathrm{sym}}$ con il metodo di Lanczos con riortogonalizzazione completa e con un risolutore denso di autovalori, e confrontali dopo una scelta di segno. Elenca i membri su ciascun lato della partizione per segno e per il insieme di scansione ottimale, e trova la conduttanza del insieme di scansione. Quanti passi di Lanczos servono per ottenere $\lambda_2$ con precisione $10^{-10}$?
:::

::: exercise exr:spc-moons-graph {level=2 compute=true}
Prendi i 200 punti simulati a luna della @sec:spc-algorithm (seme 20261901). Esegui l'@alg:spc-njw sul grafo dei $k$ primi vicini per $k = 3, \dots, 15$, sul grafo reciproco per gli stessi $k$, e sul grafo gaussiano per $\sigma = 0.05, 0.1, \dots, 0.4$. Traccia l'indice di Rand aggiustato rispetto al parametro, e spiega la forma in base al numero di componenti di ciascun grafo.
:::

::: exercise exr:spc-digits-variants {level=2 compute=true}
Sul grafo delle cifre della @sec:spc-graphs, confronta l'@alg:spc-njw con due varianti: le righe di $D^{-1/2} U$ senza normalizzazione (Shi e Malik) e gli autovettori di $L$. Poi varia il numero di vicini da 5 a 20. Riporta l'indice di Rand aggiustato di ciascuna e i cluster che contengono gli 1.
:::

::: exercise exr:spc-blobs-gap {level=2 compute=true}
Per i tre gruppi simulati della @fig:spc-spectrum, traccia $\lambda_4 - \lambda_3$ di $L_{\mathrm{sym}}$ al variare di $\sigma$ da 0.1 a 4. Per quali valori di $\sigma$ la regola del salto spettrale sceglie $k = 3$? Ripeti con la deviazione standard dei gruppi aumentata da 0.7 a 1.2.
:::

::: exercise exr:spc-lean-ones {level=2 lean=true}
In Lean con Mathlib, il laplaciano di un grafo semplice è `SimpleGraph.lapMatrix`, e `SimpleGraph.lapMatrix_mulVec_apply'` afferma che la riga $i$ di $L f$ è $\sum_{j \sim i} (f_i - f_j)$. Dimostra la parte 3 del @thm:spc-laplacians per questi grafi: $L \mathbf{1} = 0$. Mathlib contiene il risultato come `SimpleGraph.lapMatrix_mulVec_one_eq_zero`; dimostralo dalla formula sulle righe.

```lean
import Mathlib.Combinatorics.SimpleGraph.LapMatrix

open Matrix

theorem spc_lap_ones {V : Type*} [Fintype V] [DecidableEq V] (G : SimpleGraph V) [DecidableRel G.Adj] :
    G.lapMatrix ℝ *ᵥ (fun _ => (1 : ℝ)) = 0 := by
  sorry
```
:::

::: lean exr:spc-lean-ones
:::

## Approfondimenti

- I membri del club di karate tagliano 11 legami, mentre le partizioni spettrali ne tagliano 10. I membri hanno scelto male, oppure il grafo delle amicizie non coglie ciò che loro consideravano importante?
- Il clustering spettrale trova gli anelli perché il grafo unisce solo i punti vicini. Chi decide cosa significa «vicino», e quanto influisce quella scelta sul risultato?
- La regola del salto spettrale fallisce sulle cifre. Ti fideresti di un metodo che richiede il numero di gruppi in anticipo, e come lo sceglieresti per dati senza etichette?
