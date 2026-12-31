---
title: Esercizi
source: content/G5-algebraic-topology/11-poincare-duality/exercises.md
source_hash: "8044485c"
translator: agent
reviewed_by: ""
---

::: exercise exr:pdual-torus-form {level=1}
Siano $\alpha$, $\beta$ la base di $H^1(T)$ della @prop:cup-surfaces, per cui $Q_T$ ha matrice $\left( \begin{smallmatrix} 0 & 1 \\ -1 & 0 \end{smallmatrix} \right)$. Calcola $Q_T(2 \alpha + \beta, \alpha + \beta)$ e $Q_T(\alpha + \beta, \alpha + \beta)$. Trova la matrice di $Q_T$ nella base $\alpha + \beta$, $\beta$ e verifica che il suo determinante sia $1$.
:::

::: exercise exr:pdual-three-manifold {level=1}
Sia $M$ una $3$-varietà chiusa, connessa e orientabile. Supponi che $H_1(M) \cong \mathbb{Z}^2$. Trova $H_k(M)$ e $H^k(M)$ per ogni $k$. Poi ripeti lo stesso calcolo quando $H_1(M) \cong \mathbb{Z}^2 \oplus \mathbb{Z}/3$.
:::

::: exercise exr:pdual-cpn-betti {level=1}
Scrivi i numeri di Betti di $\mathbb{C}P^2$ e di $\mathbb{C}P^3$ a partire dalla @prop:cell-cpn e verifica la simmetria del @cor:pdual-betti-symmetry. Calcola $\chi(\mathbb{C}P^n)$ per ogni $n$.
:::

::: exercise exr:pdual-lean-det {level=1 lean=true}
Dimostra in Lean che la matrice della forma di intersezione del toro ha determinante $1$. Usa `Matrix.det_fin_two_of`.

```lean
import Mathlib.LinearAlgebra.Matrix.Determinant.Basic
import Mathlib.Tactic

example : Matrix.det !![(0 : ℤ), 1; -1, 0] = 1 := by
  sorry
```
:::

::: exercise exr:pdual-rp2 {level=2}
Usa $H_\bullet(\mathbb{R}P^2) = \mathbb{Z}, \mathbb{Z}/2, 0$ e la @prop:coh-rpn per dimostrare che $H^k(\mathbb{R}P^2) \not\cong H_{2-k}(\mathbb{R}P^2)$ per $k = 0$ e per $k = 2$. Poi calcola i gruppi con coefficienti in $\mathbb{Z}/2$ e verifica il @thm:pdual-closed in ogni grado.
:::

::: exercise exr:pdual-odd-euler {level=2}
Calcola $\chi$ per $\mathbb{R}P^3$, per lo spazio lenticolare $L(m, r)$ e per il $3$-toro $T^3$, che ha una struttura CW con $1$, $3$, $3$ e $1$ celle. Poi dai una $4$-varietà chiusa con $\chi \ne 0$ e una con $\chi = 0$. Perché la dimostrazione della @prop:pdual-odd-euler non funziona per $n = 4$?
:::

::: exercise exr:pdual-cp2-ring {level=2}
Dimostra direttamente, per $n = 2$, il risultato della @prop:pdual-cpn: dimostra che $x^2$ genera $H^4(\mathbb{C}P^2)$. Poi sia $f \colon \mathbb{C}P^2 \to \mathbb{C}P^2$ un'applicazione con $f^* x = d x$. Dimostra che $f^* (x^2) = d^2 x^2$ e che $f$ ha grado $d^2$. Concludi che nessuna applicazione $\mathbb{C}P^2 \to \mathbb{C}P^2$ ha grado $-1$.
:::

::: exercise exr:pdual-z2-class {level=2}
Prendi la triangolazione di $\mathbb{R}P^2$ con $6$ vertici della Sezione 11.1. Dimostra che la somma dei suoi $10$ triangoli è un ciclo con coefficienti in $\mathbb{Z}/2$ e che con nessuna scelta di segni è un ciclo su $\mathbb{Z}$. Spiega perché questa somma è la classe fondamentale del @thm:pdual-fundamental-class con coefficienti in $\mathbb{Z}/2$. Fai lo stesso per la bottiglia di Klein come complesso Delta con due triangoli.
:::

::: exercise exr:pdual-noncompact {level=2}
Sia $M$ una $n$-varietà connessa non compatta. Dimostra che $H_n(M; R) = 0$ per ogni anello $R$: con il @thm:pdual-duality quando $M$ è $R$-orientabile, e in generale con il @lem:pdual-compact. Poi usa il @thm:pdual-duality per trovare $H^k_c(M; \mathbb{Z})$ per $M = S^1 \times \mathbb{R}$ e $M = M_g \setminus \{ x \}$, e $H^k_c(M; \mathbb{Z}/2)$ per il nastro di Möbius aperto.
:::

::: exercise exr:pdual-pairing-compute {level=2 compute=true}
Usa le funzioni `DualComplex`, `FundamentalClass` e `Pairing` di `examples/G5/duality` per il toro con $7$ vertici e per le superfici di genere $2$ e $3$ che ottieni dal toro con `ConnectedSum`. Per ognuna, stampa il numero di celle del complesso duale e la matrice dell'accoppiamento su $H^1$ con il suo determinante. Verifica che ogni matrice è antisimmetrica con determinante $\pm 1$ e che la matrice modulo $2$ di $\mathbb{R}P^2$ è $(1)$. Prima della seconda somma, rinumera i vertici in modo che la superficie di genere $2$ abbia di nuovo il triangolo $\{ 0, 1, 3 \}$.
:::

::: exercise exr:pdual-top-homology-proof {level=3}
La Sezione 11.3 dimostra il @thm:pdual-top-homology dal @lem:pdual-compact e tratta la parte 3 in due righe. Dimostra la parte 3 in dettaglio. Dimostra prima che $H_k(M \mid x; \mathbb{Z}/2) \cong \mathbb{Z}/2$ per $k = n$ e $0$ altrimenti, e che ogni varietà ha esattamente un $\mathbb{Z}/2$-orientamento. Poi ripercorri la dimostrazione del @lem:pdual-compact con $\mathbb{Z}/2$ al posto di $\mathbb{Z}$, e indica a quale passo si usa l'orientamento.
:::

::: exercise exr:pdual-cap-cup-proof {level=3}
Dimostra la @prop:pdual-cap-cup a livello di cocatene. Dimostra che $f_\# (f^\# \varphi \frown \sigma) = \varphi \frown f_\# \sigma$, che $\psi(\varphi \frown \sigma) = (\varphi \smile \psi)(\sigma)$ e che $(\varphi \smile \psi) \frown \sigma = \psi \frown (\varphi \frown \sigma)$, per ogni simplesso singolare $\sigma$ della dimensione giusta.
:::

::: exercise exr:pdual-duality-rn {level=3}
Dimostra il @thm:pdual-duality direttamente per $M = \mathbb{R}^n$ e per ogni insieme aperto convesso $U \subseteq \mathbb{R}^n$. Usa la famiglia cofinale delle palle chiuse o degli insiemi convessi compatti, il @lem:pdual-convex e l'@eq:pdual-cap-top. Quale unità di $R$ compare quando si inverte l'orientamento di $U$?
:::

::: exercise exr:pdual-cp2-sum {level=3}
Per $4$-varietà chiuse, connesse e orientate $M$ e $N$, dimostra che $H^2(M \# N) \cong H^2(M) \oplus H^2(N)$ e che $Q_{M \# N}$ è la somma ortogonale di $Q_M$ e $Q_N$. Usa l'applicazione $M \# N \to M \vee N$ che contrae la sfera lungo la quale i due pezzi sono incollati, e la @prop:cup-wedge. Poi usa il @thm:cup-kunneth per dimostrare che $Q_{S^2 \times S^2}$ ha matrice $\left( \begin{smallmatrix} 0 & 1 \\ 1 & 0 \end{smallmatrix} \right)$. Dimostra che $\mathbb{C}P^2 \# \mathbb{C}P^2$ e $S^2 \times S^2$ non hanno lo stesso tipo omotopico. Fai lo stesso per $S^2 \times S^2$ e $\mathbb{C}P^2 \# \overline{\mathbb{C}P^2}$, dove la barra inverte l'orientamento, che hanno la stessa segnatura.
:::

::: exercise exr:pdual-degree-one {level=3}
Sia $f \colon M \to N$ un'applicazione tra $n$-varietà chiuse, connesse e orientate con $f_* [M] = [N]$. Dimostra che $f_*(f^* a \frown [M]) = a \frown [N]$ per ogni $a \in H^k(N)$. Deduci che $f_* \colon H_k(M) \to H_k(N)$ è suriettiva e $f^* \colon H^k(N) \to H^k(M)$ è iniettiva per ogni $k$. Dimostra che non esiste un'applicazione $S^2 \to T$ con $f_* [S^2] = [T]$.
:::

::: exercise exr:pdual-hc-mv {level=3}
Calcola $H^k_c(S^1 \times \mathbb{R}; \mathbb{Z})$ dalla @def:pdual-compact-supports, usando la famiglia cofinale $S^1 \times [-r, r]$. Confronta il risultato con l'@exr:pdual-noncompact. Poi dimostra che $H^k_c$ non è invariante per equivalenza omotopica e che un'applicazione propria, cioè con controimmagini compatte di insiemi compatti, induce applicazioni su $H^k_c$.
:::

::: exercise exr:pdual-poincare1899b {level=4 source=poincare1899b}
Nel suo primo complemento, Poincaré rispose all'obiezione di Heegaard alla dualità del 1895 con le celle duali. Sia $\mathcal{K}$ una triangolazione di una $n$-varietà chiusa orientabile in cui la cella duale di ogni $k$-simplesso è una cella di dimensione $n - k$. Dimostra che il complesso di catene cellulari delle celle duali è isomorfo al complesso delle cocatene simpliciali di $\mathcal{K}$, con il grado $k$ che va in $n - k$ e con segni opportuni, come mostra la @prop:pdual-dual-surface per $n = 2$. Deduci $H_{n-k}(M) \cong H^k(M)$ e la simmetria dei numeri di Betti e della torsione. Quale ipotesi non vale per $\mathbb{R}P^2$, e cosa resta con $\mathbb{Z}/2$?
:::

::: exercise exr:pdual-lefschetz1926 {level=4 source=lefschetz1926}
Lefschetz definì il numero di intersezione di due cicli di dimensioni complementari in posizione generale come una somma di segni sui punti in cui si incontrano. Sul toro $\mathbb{R}^2 / \mathbb{Z}^2$, siano $c_1$ e $c_2$ le immagini delle rette per $0$ nelle direzioni $(p, q)$ e $(r, s)$, con $\gcd(p, q) = \gcd(r, s) = 1$ e $p s - q r \ne 0$. Dimostra che si incontrano in esattamente $|p s - q r|$ punti, tutti con lo stesso segno. Siano $a_1$ e $a_2$ le classi di $H^1(T)$ con $a_i \frown [T] = [c_i]$. Dimostra che $Q_T(a_1, a_2) = \pm (p s - q r)$, quindi il numero di intersezione è la forma di intersezione a meno di un segno fissato dalle convenzioni.
:::
