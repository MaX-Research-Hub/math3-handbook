---
title: Esercizi
source: content/G9-differential-topology/06-morse-theory/exercises.md
source_hash: "0a34e8a4"
translator: agent
reviewed_by: ""
---

::: exercise exr:mrse-cosines {level=1}
Sia $f(x, y) = \cos x + \cos y$ sul toro $(\mathbb{R}/2\pi\mathbb{Z})^2$.

1. Trova i punti critici, i loro valori e i loro indici. Verifica l'@eq:mrse-euler.
2. Quali sono le varietà di sottolivello $M_{-1}$ e $M_1$? Quante celle aggiunge il @thm:mrse-cell al livello $0$?
:::

::: exercise exr:mrse-cusp {level=1}
Sia $f(x, y) = x^2 + y^3$ su $\mathbb{R}^2$.

1. Dimostra che $f$ non è una funzione di Morse.
2. Trova i punti critici di $f - \varepsilon y$ e i loro indici per $\varepsilon > 0$ e per $\varepsilon < 0$.
3. Qual è la somma di $(-1)^\lambda$ sui punti critici nei due casi?
:::

::: exercise exr:mrse-genus {level=1}
1. Di quanti punti critici deve avere almeno una funzione di Morse sulla superficie orientabile compatta $M_g$ di genere $g$?
2. Rispondi alla stessa domanda per la superficie $N_h$ con $h$ crosscap. Quale campo dà la miglior stima, $\mathbb{Q}$ o $\mathbb{Z}/2$?
:::

::: exercise exr:mrse-negative {level=1}
Sia $f$ una funzione di Morse su una varietà $M$ di dimensione $n$ senza bordo, e sia $p$ un punto critico di indice $\lambda$.

1. Qual è l'indice di $p$ per $-f$?
2. Sia $\varphi \colon \mathbb{R} \to \mathbb{R}$ una funzione liscia con $\varphi' > 0$. Confronta i punti critici di $f$ e di $\varphi \circ f$, e i loro indici.
3. Supponi che $f$ non abbia zeri. È $f^2$ una funzione di Morse, e quali indici ha? Che cosa succede in uno zero di $f$?
:::

::: exercise exr:mrse-one-variable {level=2}
Sia $f$ una funzione liscia su un intervallo aperto che contiene $0$, con $f(0) = f'(0) = 0$ e $f''(0) > 0$.

1. Dimostra che $f(x) = x^2 g(x)$ con $g(x) = \int_0^1 (1 - t) f''(tx) \, dt$, e che $y = x\sqrt{g(x)}$ è una coordinata vicino a $0$ con $f = y^2$.
2. Quali altre coordinate vicino a $0$ soddisfano $f = y^2$?
3. Trova $y$ per $f(x) = 1 - \cos x$ e per $f(x) = \cosh x - 1$ con una formula breve. Su quale intorno di $0$ è $y$ una coordinata?
:::

::: exercise exr:mrse-odd {level=2}
Sia $f$ una funzione di Morse su una varietà compatta $M$ di dimensione $n$.

1. Confronta il numero di punti critici di $f$ e di $-f$. Deduci $\chi(M) = 0$ per $n$ dispari senza usare la dualità di Poincaré.
2. Dimostra che per $n$ dispari il numero di punti critici è pari.
3. Per quali superfici compatte il numero di punti critici è dispari?
:::

::: exercise exr:mrse-product {level=2}
Siano $f$ e $g$ funzioni di Morse su varietà compatte $M$ e $N$, con i numeri $c_i(f)$ e $c_j(g)$ di punti critici. Sia $h(x, y) = f(x) + g(y)$ su $M \times N$.

1. Dimostra che $h$ è una funzione di Morse con $c_k(h) = \sum_{i + j = k} c_i(f) \, c_j(g)$. Deduci $\chi(M \times N) = \chi(M)\chi(N)$.
2. Siano $f$ e $g$ perfette su un campo $F$. Dimostra che $h$ è perfetta su $F$.
3. Di quanti punti critici ha almeno una funzione di Morse sul toro $T^n = (S^1)^n$?
:::

::: exercise exr:mrse-spheres {level=2}
Siano $p, q \geq 1$, e sia $f(x, y) = x_0 + 2y_0$ su $S^p \times S^q$, dove $x_0$ e $y_0$ sono le prime coordinate dei versori $x \in \mathbb{R}^{p+1}$ e $y \in \mathbb{R}^{q+1}$.

1. Trova i punti critici di $f$, i loro valori e i loro indici.
2. Per quali $p$ e $q$ il @cor:mrse-lacunary determina l'omologia?
3. Trova $H_k(S^p \times S^q; \mathbb{Z})$ per tutti i $p, q \geq 1$. Le proiezioni sui fattori aiutano.
:::

::: exercise exr:mrse-three {level=2}
Sia $M$ una superficie compatta che ammette una funzione di Morse con esattamente tre punti critici.

1. Dimostra che $M$ è connessa.
2. Dimostra che gli indici sono $0$, $1$ e $2$.
3. Dimostra che $M$ è omeomorfa a $\mathbb{R}P^2$. Dai una funzione su $\mathbb{R}P^2$ con tre punti critici.
:::

::: exercise exr:mrse-focal {level=2}
Sia $M \subseteq \mathbb{R}^N$ una sottovarietà senza bordo, $\nu_M = \{ (x, v) : x \in M, v \perp T_xM \}$ il suo fibrato normale, ed $E \colon \nu_M \to \mathbb{R}^N$ l'applicazione $E(x, v) = x + v$. Sia $L_p(x) = |x - p|^2$.

1. Dimostra che $x$ è un punto critico di $L_p$ su $M$ esattamente quando $(x, p - x) \in \nu_M$.
2. Dimostra che questo punto critico è degenere esattamente quando $(x, p - x)$ è un punto critico di $E$. Deduci dal teorema di Sard che $L_p$ è una funzione di Morse per quasi ogni $p$.
3. Sia $M$ una curva nel piano, e sia $x(s)$ una parametrizzazione per lunghezza d'arco con $x''(s) = \kappa(s) n(s)$ per un versore normale $n(s)$ e $\kappa(s) \neq 0$. Per $p = x(s) + \rho n(s)$ trova l'indice di $L_p$ in $x(s)$. Per quali $\rho$ è degenere, e dove è l'indice $1$?
4. Sia $M$ la parabola $y = x^2$ e $p = (0, t)$. Trova i punti critici di $L_p$ e i loro indici per ogni $t$ per cui $L_p$ è una funzione di Morse.
:::

::: exercise exr:mrse-strong {level=3}
Siano $c_0, c_1, \dots$ e $b_0, b_1, \dots$ interi, con $c_k = b_k = 0$ per $k > n$.

1. Supponi che valgano le disuguaglianze forti @eq:mrse-strong per ogni $k \geq 0$. Deduci le disuguaglianze deboli $c_k \geq b_k$ e la formula $\sum (-1)^k c_k = \sum (-1)^k b_k$.
2. Dimostra che le disuguaglianze forti valgono per ogni $k$ esattamente quando esistono interi $r_k \geq 0$ tali che valga l'@eq:mrse-polynomial.
3. Sia $f$ una funzione di Morse come nel @thm:mrse-cw con $c_{k-1} = c_{k+1} = 0$. Dimostra che $c_k = b_k$.
4. Sia $f$ una funzione di Morse come nel @thm:mrse-cw su una varietà connessa. Dimostra che $c_1 \geq c_0 - 1$.
:::

::: exercise exr:mrse-grassmannian {level=3}
Sia $X$ l'insieme dei sottospazi complessi $S \subset \mathbb{C}^4$ di dimensione $2$. È una varietà compatta di dimensione reale $8$: le carte sono quelle della @def:smf-grassmannian con applicazioni lineari complesse $A$. Per $S \in X$ sia $P_S$ la matrice della proiezione ortogonale su $S$, e sia $f(S) = \operatorname{tr}(DP_S)$ con $D = \operatorname{diag}(1, 2, 3, 4)$.

1. Sia $Y$ una matrice antihermitiana, $Y^* = -Y$. Deriva $f(e^{tY}S)$ in $t = 0$. Dimostra che in un punto critico $P_S$ commuta con $D$, e trova i sei sottospazi per cui questo vale.
2. Sia $S_0$ lo spazio generato da $\mathbf{e}_i$ per $i \in I$, e sia $J$ il complementare di $I$ in $\{1, 2, 3, 4\}$. Dimostra che vicino a $S_0$, per il grafico $S$ di $A = (a_{ji})$ con $j \in J$ e $i \in I$,
$$ f(S) = f(S_0) + \sum_{i \in I, \, j \in J} (j - i) \, |a_{ji}|^2 + O(|A|^3) . $$
3. Trova gli indici, l'omologia di $X$ a coefficienti interi, e $\chi(X)$.
4. Sia $X'$ la grassmanniana reale $\mathrm{Gr}(2, \mathbb{R}^4)$. Che cosa danno gli stessi calcoli per $X'$?
:::

::: exercise exr:mrse-orthogonal {level=3}
Sia $D$ una matrice reale $3 \times 3$ e sia $f(X) = \operatorname{tr}(DX)$ sul gruppo $O(3)$, che ha due componenti.

1. Per la decomposizione ai valori singolari $D = U\Sigma V$ con $U, V \in O(3)$ e $\Sigma = \operatorname{diag}(\sigma_1, \sigma_2, \sigma_3)$, $0 \leq \sigma_1 \leq \sigma_2 \leq \sigma_3$. Dimostra che basta studiare $D = \Sigma$.
2. Dimostra che $f$ è una funzione di Morse esattamente se i tre numeri $\sigma_i$ sono distinti.
3. In questo caso trova tutti i punti critici su $O(3)$ e i loro indici. Confronta le due componenti.
4. Enuncia il risultato per $O(n)$. Quanti punti critici di ogni indice ha la componente $SO(4)$?
:::

::: exercise exr:mrse-fundamental-group {level=3}
Sia $M$ una varietà compatta e connessa e sia $f$ una funzione di Morse su di essa con $c_k$ punti critici di indice $k$.

1. Dimostra che $\pi_1(M)$ ha una presentazione con $c_1 - c_0 + 1$ generatori e $c_2$ relazioni. In particolare $\pi_1(M)$ è finitamente presentata.
2. Dimostra che $M$ è semplicemente connessa se $f$ ha un solo minimo locale e nessun punto critico di indice $1$.
3. Sia $\dim M = 3$, e sia $f$ con un minimo locale e un massimo locale. Dimostra che $\pi_1(M)$ ha una presentazione con tante relazioni quanti generatori.
:::

::: exercise exr:mrse-hypersurface {level=3}
1. Sia $V \subset \mathbb{C}^3$ un'ipersuperficie affine non singolare. Dimostra che $H_3(V; \mathbb{Z}) = H_4(V; \mathbb{Z}) = 0$ e che $H_2(V; \mathbb{Z})$ è libera.
2. Sia $g$ un polinomio in $z_1$ e $z_2$ non costante, e sia $U = \{ (z_1, z_2) : g(z_1, z_2) \neq 0 \}$. Dimostra che $U$ è diffeomorfa all'ipersuperficie $w\,g(z_1, z_2) = 1$ in $\mathbb{C}^3$. Che cosa segue per l'omologia di $U$?
3. Dimostra con $g = z_1z_2$ che $H_2(U)$ può essere diverso da $0$. Dimostra che $\mathbb{C}^2 \setminus \{ \mathbf{0} \}$ non è della forma $U$ per alcun polinomio $g$.
4. L'ipersuperficie reale $x_1^2 + x_2^2 + x_3^2 = 1$ in $\mathbb{R}^3$ è un sottoinsieme compatto definito da un polinomio. Ha $H_2 \neq 0$, benché $n = 2$ sia la sua dimensione e non la sua metà. Quale passaggio della dimostrazione della @prop:mrse-half-index non ha una controparte reale?
:::

::: exercise exr:mrse-lefschetz {level=4 source=andreottifrankel1959}
Sia $W \subset \mathbb{C}P^N$ una sottovarietà compatta di dimensione reale $2n$, $P$ un iperpiano, per esempio $z_0 = 0$, e $A = W \cap P$. Supponi che $V = W \setminus P$ sia una varietà affine non singolare di dimensione $n$ in $\mathbb{C}P^N \setminus P = \mathbb{C}^N$, e che $A$ sia una sottovarietà di $W$. Dimostra il teorema della sezione iperpiana di Lefschetz: $H_k(W, A; \mathbb{Z}) = 0$ per $k < n$. Quindi $H_k(A) \to H_k(W)$ è un isomorfismo per $k < n - 1$, ed è suriettivo per $k = n - 1$.

1. Sia $L_p$ una funzione di Morse propria su $V$, e sia $W_a = A \cup \{ x \in V : L_p(x) \geq a \}$. Dimostra che $W_a$ è un sottoinsieme chiuso di $W$ e un intorno di $A$, e che ogni intorno di $A$ contiene $W_a$ per $a$ abbastanza grande.
2. Quali indici possono avere i punti critici di $-L_p$? Deduci con il @thm:mrse-cell e l'escissione che $H_k(W, W_a) = 0$ per $k < n$, se $a$ è maggiore di tutti i valori critici.
3. Sia $T$ un tubo chiuso intorno ad $A$ (@thm:tubn-tubular). Trova $a < a'$ con $W_{a'} \subseteq T \subseteq W_a$. Dimostra che le inclusioni $A \to T$ e $W_{a'} \to W_a$ sono equivalenze omotopiche, e deduci che $H_k(A) \to H_k(W_a)$ è un isomorfismo per ogni $k$.
4. Completa la dimostrazione. Verifica il teorema per un sottospazio lineare $W = \mathbb{C}P^n$ che non è contenuto in $P$. Che cosa dice per la superficie $z_0z_3 = z_1z_2$ in $\mathbb{C}P^3$, che è diffeomorfa a $\mathbb{C}P^1 \times \mathbb{C}P^1$, e per una conica $A$ al suo interno?
:::

::: exercise exr:mrse-random {level=2 compute=true}
Prendi polinomi trigonometrici casuali sul toro: somme di $a_{jk}\cos(jx + ky + \varphi_{jk})$ sulle coppie $(j, k) \neq (0, 0)$ con $|j|, |k| \leq 2$, con un termine per ogni coppia di opposti. Le ampiezze $a_{jk}$ sono distribuite normalmente, e le fasi $\varphi_{jk}$ sono uniformi.

1. Trova tutti i punti critici di $200$ funzioni di questo tipo con l'@alg:mrse-critical-points, e verifica le disuguaglianze di Morse.
2. Quanti punti critici compaiono, e con quale frequenza? Perché il numero è sempre pari?
3. Confronta i numeri medi di minimi, punti di sella e massimi. Spiega ciò che osservi.
:::

::: exercise exr:mrse-lean {level=3 lean=true}
Dimostra il lemma di Morse in una variabile in Lean: una funzione liscia $f$ con $f(0) = f'(0) = 0$ e $f''(0) > 0$ è il quadrato di una funzione liscia $y$ vicino a $0$ con $y(0) = 0$ e $y'(0) > 0$. Per il teorema della funzione inversa, $y$ è allora una coordinata locale.

```lean
import Mathlib.Analysis.Calculus.ContDiff.Deriv
import Mathlib.Analysis.Calculus.ParametricIntervalIntegral
import Mathlib.Analysis.SpecialFunctions.Sqrt
import Mathlib.MeasureTheory.Integral.IntervalIntegral.FundThmCalculus

open scoped ContDiff Topology

example (f : ℝ → ℝ) (hf : ContDiff ℝ ∞ f) (h0 : f 0 = 0) (h1 : deriv f 0 = 0)
    (h2 : 0 < deriv (deriv f) 0) :
    ∃ y : ℝ → ℝ, ContDiffAt ℝ ∞ y 0 ∧ y 0 = 0 ∧ 0 < deriv y 0 ∧
      ∀ᶠ x in 𝓝 0, f x = y x ^ 2 := by
  sorry
```
:::

## Approfondimenti

- Prendi in mano una tazza con manico e girala. L'altezza è una funzione sulla superficie della tazza, che è un toro. In quali posizioni essa ha molti punti critici, e qual è il numero minimo possibile? Riesci a trovare una posizione in cui l'altezza non è una funzione di Morse?
- Sulla mappa di un'isola un amico conta i picchi, i passi e i punti più bassi dei bacini. Trova tanti passi quanti picchi, e nessun bacino. La costa è una curva chiusa su cui l'altezza è $0$ e non ha punti critici. Che cosa non va nel conteggio, o quale ipotesi non è soddisfatta?
- Due persone hanno funzioni di Morse diverse sulla stessa varietà. Una funzione ha $4$ punti critici e l'altra ne ha $30$. Che cosa sanno tutte e due sulla varietà, e che cosa sa solo la prima?

*Progetto.* Prendi una griglia di altezze di una regione reale della Terra, per esempio una parte di un modello digitale di elevazione libero. Unisci il bordo a un nuovo vertice che sia più basso di tutti gli altri, in modo che la superficie diventi una sfera. Calcola un gradiente discreto con l'@alg:mrse-discrete-gradient, e conta i vertici, gli spigoli e i quadrati critici. Quanti di essi corrispondono a picchi e passi reali, e quanti derivano dal rumore dei dati? Leviga le altezze e conta di nuovo.
