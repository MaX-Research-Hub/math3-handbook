---
title: Esercizi
source: content/G5-algebraic-topology/12-lefschetz/exercises.md
source_hash: "ff2c938f"
translator: agent
reviewed_by: ""
---

::: exercise exr:lef-sphere-identity {level=1}
Sia $n \ge 1$.

1. Calcola $L(\mathrm{id})$ per $S^n$ e verifica che sia $\chi(S^n)$.
2. Calcola $L(\mathrm{id})$ per $\mathbb{R}P^n$ e per $\mathbb{C}P^n$.
3. Spiega perché l'identità di $S^n$ ha punti fissi anche quando $L(\mathrm{id}) = 0$.
:::

::: exercise exr:lef-antipodal {level=1}
Sia $a$ l'applicazione antipodale di $S^n$, con $n \ge 1$.

1. Calcola $L(a)$ con l'@eq:lef-sphere, per $n$ pari e per $n$ dispari.
2. Per $n$ dispari, dimostra direttamente che $a$ è omotopa all'identità e confronta con la parte 1.
3. Sia $r$ la riflessione in una coordinata. Calcola $L(r)$ e l'insieme dei punti fissi di $r$.
:::

::: exercise exr:lef-power-map {level=1}
Sia $f_d(z) = z^d$ su $S^1$.

1. Calcola $L(f_d)$ con la formula di traccia di Hopf, con una struttura cellulare rispetto alla quale $f_d$ è cellulare.
2. Trova una struttura cellulare con $|d - 1|$ vertici nei punti fissi per $d \ge 2$, e le matrici di $f_d$ per questa struttura.
3. Dimostra che ogni applicazione omotopa a $f_d$ con $d \neq 1$ ha un punto fisso.
:::

::: exercise exr:lef-stars {level=1}
Sia $\mathcal{K}$ il complesso del triangolo chiuso $\{ 0, 1, 2 \}$ con tutte le sue facce.

1. Descrivi $\operatorname{St} 0$ e dimostra che $\operatorname{St} 0 \cap \operatorname{St} 1 \cap \operatorname{St} 2$ è il triangolo aperto.
2. Dimostra che l'applicazione dei vertici $0 \mapsto 0$, $1 \mapsto 0$, $2 \mapsto 1$ è un'applicazione simpliciale $\mathcal{K} \to \mathcal{K}$ e descrivi la sua immagine.
3. Sia $f$ l'applicazione simpliciale $0 \mapsto 1 \mapsto 2 \mapsto 0$. Dimostra che $|f|$ ha esattamente un punto fisso.
:::

::: exercise exr:lef-rp2 {level=2}
Questo esercizio dimostra la proprietà del punto fisso di $\mathbb{R}P^2$ in un secondo modo.

1. Sia $f \colon \mathbb{R}P^2 \to \mathbb{R}P^2$. Usa il rivestimento $p \colon S^2 \to \mathbb{R}P^2$ e $\pi_1(\mathbb{R}P^2) \cong \mathbb{Z}/2$ per dimostrare che $f p$ si solleva a un'applicazione $\tilde{f} \colon S^2 \to S^2$.
2. Per la @prop:lef-sphere-degree, $\tilde{f}(x) = \pm x$ per un $x$. Deduci che $f$ ha un punto fisso.
3. Dimostra che ogni matrice reale $3 \times 3$ ha un autovettore reale e deduci il teorema per le applicazioni indotte da matrici invertibili.
:::

::: exercise exr:lef-torus-matrix {level=2}
Sia $A = \begin{pmatrix} 1 & 2 \\ 3 & 4 \end{pmatrix}$ su $T^2$.

1. Calcola $L(f_A)$ con il @thm:lef-torus.
2. Elenca i punti fissi di $f_A$.
3. Calcola $L(f_A^2)$ e il numero di punti fissi di $f_A^2$.
:::

::: exercise exr:lef-free-z3 {level=2}
Sia $n \ge 1$.

1. Dimostra che $\mathbb{Z}/3$ non ha azioni libere su $S^{2n}$, con la @prop:lef-free-action.
2. Dimostra lo stesso con la parte 2 della @prop:lef-free-action, ammettendo che il quoziente sia un complesso CW finito.
3. Trova un'azione libera di $\mathbb{Z}/3$ su $S^1$ e su $S^3$, e calcola $L(g)$ per un generatore $g$.
:::

::: exercise exr:lef-contractible {level=2}
Sia $X$ un retratto connesso di un complesso simpliciale finito.

1. Dimostra che ogni applicazione $f \colon X \to X$ omotopa a un'applicazione costante ha un punto fisso.
2. Dimostra che ogni applicazione $f \colon X \to X$ che passa per uno spazio contraibile ha un punto fisso.
3. Sia $f \colon S^n \to S^n$ un'applicazione non suriettiva. Dimostra che $f$ ha un punto fisso.
:::

::: exercise exr:lef-klein {level=2}
Sia $K$ la bottiglia di Klein, il quadrato con la parola $a b a b^{-1}$, con un solo vertice.

1. Dimostra che $L(f) = 1 - t$ per un'applicazione $f$ che moltiplica $H_1(K; \mathbb{Q}) \cong \mathbb{Q}$ per $t$.
2. L'applicazione del quadrato $(x, y) \mapsto (x + \frac{1}{2}, y)$, con $x$ lungo $a$, induce un'applicazione di $K$. Dimostra che non ha punti fissi e trova $t$.
3. Dimostra che $L(f) = 0$ per ogni applicazione $f$ omotopa all'identità, e trova un'applicazione di questo tipo senza punti fissi.
:::

::: exercise exr:lef-surface-maps {level=2}
Sia $M_g$ la superficie orientabile chiusa di genere $g \ge 1$ (@prop:cell-surfaces), e sia $f \colon M_g \to M_g$ un'applicazione che moltiplica $H_2(M_g) \cong \mathbb{Z}$ per $d$ e agisce su $H_1(M_g) \cong \mathbb{Z}^{2g}$ con una matrice $B$.

1. Dimostra che $L(f) = 1 - \operatorname{tr} B + d$.
2. Metti $M_g$ in $\mathbb{R}^3$ in modo che sia simmetrica rispetto a una retta che la incontra in $2g + 2$ punti, e sia $f$ la rotazione di $\pi$ attorno a questa retta. Ammettendo che $f$ agisca come $-1$ su $H_1(M_g)$, calcola $L(f)$ e confrontalo con il numero di punti fissi.
3. Dimostra che ogni applicazione con $B = I$ e $d = 1$ ha un punto fisso quando $g \ge 2$.
:::

::: exercise exr:lef-degree-square {level=2}
Usa il triangolo $\mathcal{S}$ e la sua suddivisione della Sezione 12.3.

1. Dimostra che l'applicazione dei vertici $k \mapsto -k$ modulo $3$ di $\operatorname{Sd} \mathcal{S}$, con $k$ indice dell'angolo $\frac{k}{6}$, è un'approssimazione simpliciale di $z \mapsto z^{-2}$.
2. Calcola il grado con l'@eq:lef-degree-count.
3. Dimostra che $z \mapsto z^3$ ha un'approssimazione simpliciale $\operatorname{Sd}^r \mathcal{S} \to \mathcal{S}$ per $r = 3$, ma non per $r \le 2$.
:::

::: exercise exr:lef-hopf-trace-proof {level=3}
Questo esercizio dimostra il @lem:lef-chain-trace su un campo qualsiasi $F$ al posto di $\mathbb{Q}$, e lo applica modulo un primo.

1. In $C_k$ scegli una base di $B_k$, estendila a una base di $Z_k$, e aggiungi vettori il cui bordo sia la base scelta di $B_{k-1}$. Dimostra che questa è una base di $C_k$, che la matrice di $\varphi_k$ in questa base è triangolare superiore a blocchi, e trova i tre blocchi diagonali. Deduci l'@eq:lef-chain-trace su $F$.
2. Sia $f$ un'applicazione cellulare di un complesso CW finito, e $p$ un primo. Ammettendo che $H_k(X; \mathbb{Z}/p) \cong H_k(C^{\mathrm{CW}}(X) \otimes \mathbb{Z}/p)$, dimostra che $\sum_k (-1)^k \operatorname{tr} f_*|_{H_k(X; \mathbb{Z}/p)} \equiv L(f)$ modulo $p$.
3. Verifica la parte 2 per l'identità di $\mathbb{R}P^2$ e $p = 2$, dove tutti e tre i gruppi $H_k(\mathbb{R}P^2; \mathbb{Z}/2)$ con $k \le 2$ sono $\mathbb{Z}/2$.
:::

::: exercise exr:lef-approximation-proof {level=3}
Questo esercizio dimostra il @thm:lef-simplicial-approximation per passi. Sia $f \colon |\mathcal{K}| \to |\mathcal{L}|$ un'applicazione.

1. Dimostra che $x \mapsto x_v$ è continua su $|\mathcal{K}|$, quindi $\operatorname{St} v$ è aperto, e che la chiusura di $\operatorname{St} v$ è l'unione dei simplessi chiusi che contengono $v$.
2. Dimostra che gli insiemi $f^{-1}(\operatorname{St} w)$, al variare dei vertici $w$ di $\mathcal{L}$, formano un ricoprimento aperto di $|\mathcal{K}|$ con numero di Lebesgue $\delta > 0$. Dimostra che ogni sottoinsieme di $|\mathcal{K}|$ di diametro minore di $\delta$ è contenuto in uno degli insiemi del ricoprimento.
3. Usa il @lem:exc-diameter per trovare un $r$ tale che $\operatorname{mesh} \operatorname{Sd}^r \mathcal{K} < \delta$, e dimostra che ogni $r$ maggiore va bene lo stesso.
4. Per un $r$ di questo tipo, dimostra che ogni stella aperta $\operatorname{St} v$ di $\operatorname{Sd}^r \mathcal{K}$ è contenuta nella palla $B(v, \delta)$. Deduci che esiste un'applicazione dei vertici $g$ tale che $f(\operatorname{St} v) \subseteq \operatorname{St} g(v)$, e concludi la dimostrazione con il @lem:lef-approximation-close.
5. Dimostra che se $f$ è già l'applicazione $|g|$ di un'applicazione simpliciale $g$, allora $g$ è un'approssimazione simpliciale di $f$, con $r = 0$.
6. Sia $\mathcal{K}$ l'arco $\{ 0, 1 \}$, con $|\mathcal{K}|$ identificato con $[0, 1]$ con $x = x_1$, e sia $f(x) = 4 x (1 - x)$. Trova il minimo $r$ per cui esiste un'approssimazione simpliciale $\operatorname{Sd}^r \mathcal{K} \to \mathcal{K}$ di $f$, e trovane una.
:::

::: exercise exr:lef-torus-proof {level=3}
Questo esercizio verifica il @thm:lef-torus direttamente.

1. Per $n = 2$, dimostra che $\sum_S (-1)^{|S|} \det A_{S S} = 1 - \operatorname{tr} A + \det A = \det(I - A)$.
2. Per $n = 3$, scrivi esplicitamente la somma sugli $8$ insiemi $S$, e verificala rispetto a $\det(I - A)$ per $A = \begin{pmatrix} 0 & 0 & 1 \\ 1 & 0 & 0 \\ 0 & 1 & 1 \end{pmatrix}$.
3. Dimostra che se $\det(I - A) = 0$, allora $f_A$ ha infiniti punti fissi.
:::

::: exercise exr:lef-periodic-count {level=3}
Sia $A = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$, con autovalori $\lambda$ e $\lambda^{-1}$, e sia $N_n$ il numero di punti fissi di $f_A^n$.

1. Dimostra che $N_n = \lambda^n + \lambda^{-n} - 2$, e che $t_n = \operatorname{tr} A^n$ soddisfa $t_{n+1} = 3 t_n - t_{n-1}$ con $t_0 = 2$ e $t_1 = 3$.
2. Calcola $N_1, \ldots, N_6$.
3. Sia $P_n$ il numero di punti di periodo minimo $n$. Dimostra che $N_n = \sum_{d \mid n} P_d$, e calcola $P_1, \ldots, P_6$. Verifica che $n$ divide $P_n$.
:::

::: exercise exr:lef-lefschetz1926 {level=4 source=lefschetz1926}
Lefschetz dimostrò il suo teorema prima per le varietà, contando le intersezioni del grafico di $f$ con la diagonale in $M \times M$.

1. Per $f_d$ su $S^1$ con $d \neq 1$, dimostra che il grafico di $f_d$ e la diagonale in $T^2$ si incontrano in $|d - 1|$ punti.
2. In $H_1(T^2) \cong \mathbb{Z}^2$, il grafico di $f_d$ ha la classe $(1, d)$ e la diagonale la classe $(1, 1)$. Il loro numero di intersezione, il conteggio con segno degli incroci come nella @fig:pdual-intersection-torus, è $\det \begin{pmatrix} 1 & 1 \\ d & 1 \end{pmatrix}$. Dimostra che è $L(f_d)$.
3. Dimostra che ogni incrocio nella @fig:lef-opening ha lo stesso segno, e collega questo fatto alla parte 2.
:::

::: exercise exr:lef-hopf1929 {level=4 source=hopf1929}
Hopf estese il teorema a tutti i complessi finiti e dimostrò che un'applicazione con $L(f) = 0$ spesso si può deformare fino a non avere più punti fissi.

1. Sia $f \colon \mathcal{K} \to \mathcal{K}$ un'applicazione simpliciale. Dimostra che ogni punto fisso di $|f|$ sta in un simplesso chiuso $|s|$ con $f(s) = s$.
2. Per la riflessione $r$ di $S^2$ rispetto al piano dell'equatore, trova un'applicazione omotopa a $r$ senza punti fissi.
3. Dimostra che su $S^2$ ogni applicazione con $L(f) = 0$ è omotopa a un'applicazione senza punti fissi. Usa il teorema di Hopf secondo cui due applicazioni $S^n \to S^n$ dello stesso grado sono omotope.
:::

::: exercise exr:lef-compute {level=2 compute=true}
Usa le funzioni `Number`, `HomologyTraces`, `TorusCount` e `TorusFixed` di `examples/G5/lefschetz/lefschetz.go`.

1. Calcola $L$ dell'identità di $S^2$, di $T^2$ e di $\mathbb{R}P^2$ dai loro complessi cellulari, e confronta `Number` con `HomologyTraces`.
2. Calcola $|\det(I - A^n)|$ per l'applicazione del gatto e $n \le 20$, e confrontalo con il numero di punti elencati da `TorusFixed` per $n \le 8$.
3. Trova tutte le matrici $2 \times 2$ con elementi in $\{ -2, \ldots, 2 \}$ per cui $f_A$ ha esattamente un punto fisso.
:::

::: exercise exr:lef-lean-cat {level=2 lean=true}
Per l'applicazione del gatto, $\det(I - A) = -1$. Dimostra questo in Lean con `Matrix.det_fin_two` e `simp`.

```lean
import Mathlib.LinearAlgebra.Matrix.Determinant.Basic

example : Matrix.det ((1 : Matrix (Fin 2) (Fin 2) ℤ) - !![2, 1; 1, 1]) = -1 := by
  sorry
```
:::
