---
title: Esercizi
source: content/G6-riemann-surfaces/10-fuchsian-groups/exercises.md
source_hash: "96d794c2"
translator: agent
reviewed_by: ""
---

::: exercise exr:fuch-types-examples {level=1}
Trova il tipo e i punti fissi in $H \cup \mathbb{R} \cup \{ \infty \}$ delle applicazioni $z \mapsto 2z$, $z \mapsto z + 1$, $z \mapsto - \frac{1}{z}$ e $z \mapsto \frac{z}{3z + 1}$.
:::

::: exercise exr:fuch-area-examples {level=1}
Trova le aree del triangolo con angoli $\frac{\pi}{2}$, $\frac{\pi}{3}$, $\frac{\pi}{7}$, di un esagono con sei angoli retti e di un quadrilatero con tutti i vertici all'infinito.
:::

::: exercise exr:fuch-gamma-zero-two {level=1}
Trova l'indice di $\Gamma_0(2)$ in $\operatorname{PSL}(2, \mathbb{Z})$, i rappresentanti delle sue classi laterali, i numeri $\nu_2, \nu_3, \nu_\infty$ e il genere di $X_0(2)$.
:::

::: exercise exr:fuch-signature-examples {level=1}
1. La superficie $y^2 = x^5 - 1$ ha l'automorfismo $(x, y) \mapsto (\zeta x, - y)$ di ordine $10$, con $\zeta = e^{2 \pi i/5}$. Fissa solo il punto all'infinito. Dimostra che il quoziente ha segnatura $(0; 2, 5, 10)$ e confronta le aree.
2. La curva di Fermat di grado $d \geq 4$ ha un gruppo di $6d^2$ automorfismi con segnatura $(0; 2, 3, 2d)$. Verifica le aree.
:::

::: exercise exr:fuch-abelian {level=2}
Dimostra che ogni gruppo fuchsiano abeliano è ciclico. Deduci di nuovo che il toro non è iperbolico.
:::

::: exercise exr:fuch-reduce-hand {level=2}
1. Riduci $z = 0.3 + 0.1i$ a $F$ con $S$ e $T$, e trova una matrice $M$ tale che $Mz = i$.
2. Trova l'elemento di ordine $2$ in $\operatorname{PSL}(2, \mathbb{Z})$ che fissa $z$.
:::

::: exercise exr:fuch-regular-polygon {level=2}
1. Dimostra che un $n$-agono regolare con angolo $\alpha$ esiste in $\mathbb{D}$ esattamente per $0 < \alpha < \frac{(n - 2) \pi}{n}$.
2. Per $n = 4g$ e $\alpha = \frac{2 \pi}{n}$ trova i centri delle circonferenze come nell'@ex:fuch-octagon, e l'area.
:::

::: exercise exr:fuch-prime-level {level=2}
Sia $p \geq 5$ primo, $p = 12k + r$ con $r \in \{ 1, 5, 7, 11 \}$. Trova il genere di $X_0(p)$ e tutti i primi $p$ per cui è $0$. Calcolalo per $p = 11$.
:::

::: exercise exr:fuch-level-two {level=2}
Dimostra che $X(2)$ ha genere $0$ e tre cuspidi, e che $\Gamma(2)$ non ha elementi ellittici. Deduci che $H$ è il rivestimento universale di $\mathbb{C} \setminus \{ 0, 1 \}$, come nella dimostrazione del teorema di Picard.
:::

::: exercise exr:fuch-compact-quotient {level=2}
Sia $H/\Gamma$ compatto.

1. Dimostra che $\Gamma$ non ha elementi parabolici.
2. Sia $\Gamma$ privo di elementi ellittici. Dimostra che esiste $\delta > 0$ tale che $d(z, gz) \geq \delta$ per ogni $z \in H$ e $g \neq 1$ in $\Gamma$.
:::

::: exercise exr:fuch-prove-dirichlet {level=3}
Dimostra questa versione del @thm:fuch-dirichlet per un centro $p$ con stabilizzatore di ordine $m > 1$. L'insieme $D_p$ è chiuso e convesso, le sue immagini ricoprono $H$, e un punto interno di $D_p$ appartiene a $gD_p$ esattamente per $g \in \Gamma_p$. Come ottieni un dominio fondamentale da $D_p$?
:::

::: exercise exr:fuch-finite-index {level=3}
Sia $H/\Gamma$ compatto con segnatura $(h; m_1, \dots, m_r)$. Sia $\Gamma'$ un sottogruppo di indice $n$ in $\Gamma$ privo di elementi ellittici.

1. Trova il genere di $H/\Gamma'$ dalle aree.
2. Dimostra che ogni $m_i$ divide $n$. Trova di nuovo il genere dall'applicazione $H/\Gamma' \to H/\Gamma$. Quale formula del Capitolo 2 ottieni per un sottogruppo normale $\Gamma'$?
:::

::: exercise exr:fuch-prime-principal {level=3}
Sia $p \geq 5$ primo. Dimostra che $\Gamma(p)$ non ha elementi ellittici e che $X(p)$ ha genere $1 + \frac{(p^2 - 1)(p - 6)}{24}$. Calcolalo per $p = 5, 7, 11$.
:::

::: exercise exr:fuch-second-area {level=3}
1. Dimostra che $\frac{\pi}{21}$ e $\frac{\pi}{12}$ sono le due aree più piccole dei gruppi fuchsiani con quoziente compatto. Quali segnature le hanno?
2. Supponi che una superficie compatta di genere $g \geq 2$ abbia più di $48(g - 1)$ automorfismi. Dimostra che ne ha $84(g - 1)$.
:::

::: exercise exr:fuch-klein-modular {level=4 source=elkies1999}
Dimostra che $X(7)$ è la quartica di Klein. Puoi usare il fatto che $G = \operatorname{PSL}(2, \mathbb{F}_7)$ è semplice. Ti serve anche il Capitolo 8.

1. Dimostra che $G$ agisce su $X(7)$ e che $X(7)$ non è iperellittica. Quindi, per la @prop:acrv-genus-three, è una quartica piana liscia $F = 0$, e $G$ agisce per applicazioni lineari delle tre coordinate.
2. Siano $A$ e $B$ le applicazioni degli elementi $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ e $\begin{pmatrix} 3 & 0 \\ 0 & 5 \end{pmatrix}$. Dimostra che $BAB^{-1} = A^2$. Trova coordinate $x, y, z$ con $B \colon x \mapsto y \mapsto z \mapsto x$ in cui $A$ è diagonale.
3. Trova tutte le $F$ possibili.
:::

::: exercise exr:fuch-pants {level=4 source=teichmuller1940}
Costruiamo le superfici della @fig:fuch-pants.

1. Siano $a, b, c > 0$. Prendi un segmento di lunghezza $t$ su una geodetica. Lungo le perpendicolari ai suoi estremi misura le distanze $a$ e $b$ dallo stesso lato e traccia lì le perpendicolari $L$ e $M$ a queste. Dimostra che per ogni $t$ abbastanza grande le geodetiche $L$ e $M$ hanno una perpendicolare comune, e che questa ha lunghezza $c$ per un certo $t$. Esiste quindi un esagono con sei angoli retti e tre lati alterni di lunghezza $a, b, c$.
2. Incolla due esagoni di questo tipo per ottenere un paio di pantaloni, e due paia di pantaloni per ottenere una superficie di genere $2$. Perché è una superficie di Riemann con una metrica iperbolica?
3. Dimostra che esistono infinite superfici di genere $2$ a due a due non biolomorfe.
:::

::: exercise exr:fuch-compute {level=2 compute=true}
Usa la funzione `Genus` del pacchetto `fuchsian`.

1. Elenca i valori di $N \leq 50$ per cui $X_0(N)$ ha genere $0$, $1$, $2$, $3$, $4$ e $5$.
2. Scrivi una funzione che calcoli $\mu$, $\nu_2$, $\nu_3$ e $\nu_\infty$ a partire dai fattori primi di $N$, con $\mu = N \prod (1 + \frac{1}{p})$, il numero di soluzioni di $x^2 + 1 = 0$ e di $x^2 - x + 1 = 0$ in $\mathbb{Z}/N$, e $\nu_\infty = \sum_{d \mid N} \varphi(\gcd(d, N/d))$. Confrontala con `Genus`.
:::

::: exercise exr:fuch-lean {level=2 lean=true}
Dimostra in Lean che ogni punto di $H$ ha un'immagine nel dominio modulare e che tutti i punti di questo dominio hanno parte immaginaria almeno $\frac{\sqrt{3}}{2}$. Il primo enunciato è in Mathlib.

```lean
import Mathlib.NumberTheory.Modular

open scoped MatrixGroups
open UpperHalfPlane

example (z : ℍ) : ∃ g : SL(2, ℤ), g • z ∈ ModularGroup.fd := by
  sorry

example (z : ℍ) (hz : z ∈ ModularGroup.fd) : 3 / 4 ≤ z.im ^ 2 := by
  sorry
```
:::
