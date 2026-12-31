---
title: Esercizi
source: content/G6-riemann-surfaces/01-riemann-surfaces/exercises.md
source_hash: "05f4bc08"
translator: agent
reviewed_by: ""
---

::: exercise exr:rsurf-sphere-transition {level=1}
Su $\mathbb{P}^1$ prendi le carte $\varphi_0(z) = z$ su $\mathbb{C}$ e $\varphi_1(z) = 1/z$ su $\mathbb{P}^1 \setminus \{ 0 \}$, con $\varphi_1(\infty) = 0$.

1. Trova le immagini di $\mathbb{C} \setminus \{ 0 \}$ secondo tutte e due le carte e l'applicazione di transizione $\varphi_1 \circ \varphi_0^{-1}$.
2. Dimostra che è olomorfa, con inversa olomorfa.
3. Dimostra che la carta $\bar{z}$ su $\mathbb{C}$ e la carta $1/z$ non sono compatibili.
:::

::: exercise exr:rsurf-liouville {level=1}
Sia $f$ una funzione olomorfa su $\mathbb{P}^1$.

1. Dimostra che $f$ è limitata su $\mathbb{C}$, per la compattezza di $\mathbb{P}^1$.
2. Deduci dal teorema di Liouville (@thm:cif-liouville) che $f$ è costante, senza usare il @thm:rsurf-compact-constant.
:::

::: exercise exr:rsurf-order-rational {level=1}
Sia $f(z) = (z^2 - 1)/z^3$ su $\mathbb{P}^1$.

1. Trova $\operatorname{ord}_p f$ in ogni punto $p \in \mathbb{C}$ dove non è $0$.
2. Trova $\operatorname{ord}_\infty f$ nella carta $w = 1/z$.
3. Verifica che gli ordini hanno somma $0$, come afferma l'@eq:rsurf-sphere-orders.
:::

::: exercise exr:rsurf-torus-orders {level=1}
Sia $\Lambda = \mathbb{Z} \omega_1 + \mathbb{Z} \omega_2$, e sia $\wp$ la funzione di Weierstrass (@def:ell-wp), una funzione meromorfa su $\mathbb{C}/\Lambda$.

1. Trova $\operatorname{ord}_{[0]} \wp$ e $\operatorname{ord}_{[0]} \wp'$.
2. Dimostra che $\wp'$ è dispari, e deduci che si annulla nei tre semiperiodi. Trova lì i loro ordini (@prop:ell-distinct-roots).
3. Verifica che gli ordini di $\wp'$ su $\mathbb{C}/\Lambda$ hanno somma $0$.
:::

::: exercise exr:rsurf-circle {level=2}
Sia $C = \{ x^2 + y^2 = 1 \} \subset \mathbb{C}^2$.

1. Dimostra che $C$ è una curva affine piana liscia.
2. Dimostra che $(x, y) \mapsto x + i y$ manda $C$ biiettivamente su $\mathbb{C} \setminus \{ 0 \}$, con inversa $t \mapsto ((t + t^{-1})/2, (t - t^{-1})/(2 i))$.
3. Deduci che $C$ è biolomorfa a $\mathbb{C} \setminus \{ 0 \}$.
:::

::: exercise exr:rsurf-fermat {level=2}
Sia $C$ la curva di Fermat $x^d + y^d = z^d$ con $d \ge 2$, e $\zeta = e^{2 \pi i/d}$.

1. Trova direttamente i suoi punti singolari, e i suoi $d$ punti all'infinito.
2. Dimostra che sopra ogni $x$ con $x^d \neq 1$ la curva affine ha $d$ punti, $(x, \zeta^k y)$.
3. Prolunga $y$ lungo un piccolo laccio attorno a $x = 1$, e mostra che ritorna come $\zeta y$. Deduci che $C$ è connessa.
:::

::: exercise exr:rsurf-infinity {level=2}
Sia $h$ un polinomio di grado $n \ge 1$ con radici distinte, e sia $C$ la curva affine $y^2 = h(x)$.

1. Per $n = 2m - 1$ e $n = 2m$, poni $u = 1/x$ e $v = y/x^m$. Trova la curva in $(u, v)$ che estende $C$ sopra $x = \infty$.
2. Dimostra che aggiunge un punto per $n$ dispari e due punti per $n$ pari.
3. Dimostra che lo spazio incollato è di Hausdorff. Separa i punti aggiunti tra loro e dai punti di $C$.
:::

::: exercise exr:rsurf-compact-onto {level=2}
Sia $F \colon X \to Y$ un'applicazione olomorfa, con $X$ compatta.

1. Usando il @thm:rsurf-local-normal-form, senza il @thm:rsurf-open-mapping, mostra che $F(X)$ è aperto in $Y$ quando $F$ non è costante.
2. Deduci che $F$ è suriettiva o costante, e che $Y$ è allora compatta.
3. Dimostra che una funzione meromorfa su una superficie di Riemann compatta non costante ha uno zero e un polo.
:::

::: exercise exr:rsurf-klein-points {level=2}
Sia $C$ la quartica di Klein $x^3 y + y^3 z + z^3 x = 0$.

1. Trova i suoi punti sulla retta all'infinito $z = 0$ e sulle rette $x = 0$ e $y = 0$.
2. Conta a mano i suoi punti sopra $\mathbb{F}_2$ e $\mathbb{F}_3$, e confronta con l'@alg:rsurf-singular.
3. Dimostra che $(x : y : z) \mapsto (y : z : x)$ manda $C$ su se stessa.
:::

::: exercise exr:rsurf-pole-orders {level=2}
Sia $X$ la superficie compatta $y^2 = x^5 - 1$ della Sezione 1.7, con il punto $\infty$ sopra $x = \infty$.

1. Nel punto $(1, 0)$, usa l'@eq:rsurf-branch-chart per trovare $\operatorname{ord}_{(1, 0)} (x - 1)$ e $\operatorname{ord}_{(1, 0)} y$.
2. In $\infty$, usa la carta $v$ dell'@eq:rsurf-second-chart per mostrare che $\operatorname{ord}_\infty x = -2$ e $\operatorname{ord}_\infty y = -5$.
3. Quali ordini di polo in $\infty$ si ottengono con le funzioni $x^i y^j$ con $j \le 1$?
:::

::: exercise exr:rsurf-irreducible {level=3}
Questo esercizio completa il @thm:rsurf-projective-curve. Sia $C$ una curva proiettiva piana liscia data da $F$.

1. Dimostra che l'applicazione di transizione dalla carta $x/z$ di $C \cap U_z$ alla carta $z/x$ di $C \cap U_x$ è $t \mapsto 1/t$ dove tutte e due sono carte.
2. Sia $F = G H$ con $G$ e $H$ omogenei di grado positivo. Dimostra che $F$ e le sue derivate parziali si annullano in ogni zero comune di $G$ e $H$.
3. Dimostra che due polinomi omogenei di grado positivo in $x, y, z$ hanno uno zero comune in $\mathbb{P}^2$, usando il risultante in $z$ dopo un cambio lineare di coordinate. Deduci che $F$ è irriducibile.
:::

::: exercise exr:rsurf-klein-mod-p {level=3}
Sia $F = x^3 y + y^3 z + z^3 x$, e sia $p$ un primo.

1. Ripeti la dimostrazione della @prop:rsurf-fermat-klein-smooth su un campo algebricamente chiuso di caratteristica $p$, e mostra che $F_x$, $F_y$ e $F_z$ non hanno uno zero comune diverso da $0$ quando $p \neq 2, 7$.
2. Verifica che $(1 : 2 : 4)$ è uno zero comune di $F$ e delle sue derivate parziali modulo $7$.
3. Dimostra che $(x : y : z) \mapsto (y : z : x)$ fissa $(1 : 2 : 4)$ modulo $7$.
:::

::: exercise exr:rsurf-aut-c {level=3}
Questo esercizio trova $\operatorname{Aut}(\mathbb{C})$ in un altro modo. Sia $F$ un automorfismo di $\mathbb{C}$.

1. Dimostra che $|F(z)| \to \infty$ per $|z| \to \infty$. Usa la compattezza della controimmagine $F^{-1}$ di un disco chiuso.
2. Deduci con il @thm:laur-riemann-removable, applicato a $1/F(1/w)$, che $F$ si estende a un'applicazione olomorfa $\mathbb{P}^1 \to \mathbb{P}^1$ con $F(\infty) = \infty$.
3. Dimostra che $F$ è un polinomio, per la @prop:rsurf-meromorphic-maps e la @prop:rsurf-sphere-functions. Concludi con il @thm:rsurf-local-normal-form che $F(z) = a z + b$ con $a \neq 0$.
:::

::: exercise exr:rsurf-triangulable {level=3}
Sia $X$ una superficie di Riemann compatta.

1. Dimostra che l'atlante di $X$ è un atlante liscio, e che l'inversa di una carta olomorfa è una parametrizzazione liscia.
2. Usa il @thm:pou-triangulation per dare a $X$ una triangolazione con un numero finito di triangoli.
3. Dimostra che ogni triangolo può essere orientato mediante l'orientazione della @prop:rsurf-orientable, in modo coerente con i suoi vicini. Deduci che la parola di $X$ data dal @lem:cw-one-polygon è orientabile.
:::

::: exercise exr:rsurf-rado {level=4 source=rado1925}
Questo esercizio abbozza il teorema di Radó: ogni superficie di Riemann $X$ ha una base numerabile.

1. Sia $Y$ uno spazio di Hausdorff connesso localmente omeomorfo a $\mathbb{R}^2$, e $f \colon Y \to \mathbb{C}$ un'applicazione continua le cui fibre sono discrete. Dimostra che $Y$ ha una base numerabile. Prendi la famiglia di quelle componenti delle controimmagini di dischi razionali che hanno una base numerabile, e mostra che è numerabile.
2. Sia $D \subset X$ un disco di carta chiuso. Ammetti l'esistenza di una funzione armonica $u$ su $X \setminus D$ non costante, dal metodo di Perron del Capitolo 9.
3. La forma $\partial u$ è un differenziale olomorfo. Integrala sul rivestimento universale di $X \setminus D$ per ottenere una funzione olomorfa, e applica la parte 1. Deduci che $X$ ha una base numerabile.
:::

::: exercise exr:rsurf-polynomial-inverse {level=4 source=forster1981}
Sia $P$ un polinomio di grado $n \ge 2$, e sia $X$ la curva $P(w) = z$ in $\mathbb{C}^2$.

1. Dimostra che $X$ è liscia e che $(z, w) \mapsto w$ è un'applicazione olomorfa biettiva $X \to \mathbb{C}$. Su $X$, l'inversa di $P$ è la funzione $w$.
2. Dimostra che l'applicazione $(z, w) \mapsto z$ ha $n$ controimmagini sopra ogni $z$ che non è un valore critico $P(w_0)$ con $P'(w_0) = 0$.
3. Sia $P'$ con uno zero di ordine $k - 1$ in $w_0$. Dimostra che $w - w_0$ è una serie di potenze in $(z - P(w_0))^{1/k}$ vicino a $(P(w_0), w_0)$.
4. Per $P(w) = w^3 - 3 w$, trova i valori critici, e mostra che un laccio attorno a uno di essi scambia due dei tre valori di $w$.
:::

::: exercise exr:rsurf-compute {level=2 compute=true}
Usa il pacchetto Go `continuation`, o un tuo programma basato sull'@alg:rsurf-continue, su $F = y^2 - x^5 + 1$.

1. Parti da $x = 1/2$ con $y_0 = i \sqrt{31/32}$. Segui $y$ una volta attorno alla circonferenza $|x - 1| = 1/2$, e di' se ritorna a $y_0$ o a $- y_0$.
2. Parti da $x = 2$ con $y_0 = \sqrt{31}$, e segui $y$ una volta attorno alla circonferenza $|x| = 2$, che circonda tutte e cinque le radici.
3. Spiega tutte e due le risposte mediante i punti di diramazione della Sezione 1.6 e il punto all'infinito della Sezione 1.7.
:::

::: exercise exr:rsurf-lean {level=2 lean=true}
Una funzione olomorfa su una varietà complessa compatta e connessa di dimensione $1$ è costante, come afferma il @thm:rsurf-compact-constant. Dimostralo in Lean con `MDifferentiable.exists_eq_const_of_compactSpace`.

```lean
import Mathlib.Geometry.Manifold.Complex

open scoped Manifold

example {M : Type*} [TopologicalSpace M] [ChartedSpace ℂ M] [IsManifold 𝓘(ℂ) 1 M]
    [CompactSpace M] [ConnectedSpace M] (f : M → ℂ) (hf : MDifferentiable 𝓘(ℂ) 𝓘(ℂ) f) :
    ∃ c : ℂ, ∀ x, f x = c := by
  sorry
```
:::
