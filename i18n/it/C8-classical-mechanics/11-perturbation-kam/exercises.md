---
title: Esercizi
source: content/C8-classical-mechanics/11-perturbation-kam/exercises.md
source_hash: "3253b8e3"
translator: agent
reviewed_by: ""
---

::: exercise exr:kam-mean-sin {level=1}
Calcola la media di $\sin^2t$ su un periodo. Fai la media dell'equazione $x' = -\varepsilon x\sin^2t$, $x(0) = 1$, e confronta la media con la soluzione esatta.
:::

::: exercise exr:kam-rotor-area {level=1}
Calcola il determinante jacobiano dell'applicazione dell'@eq:kam-rotor. Scrivi poi l'applicazione come composizione di due applicazioni di taglio e trova la sua inversa.
:::

::: exercise exr:kam-fixed-points {level=1}
Trova tutti i punti fissi dell'@eq:kam-rotor sul cilindro per $K > 0$. Trova gli autovalori della derivata e stabilisci dove un punto fisso è di sella e dove è ellittico.
:::

::: exercise exr:kam-accelerator {level=1}
Sia $K = 2\pi$. Segui l'orbita dell'@eq:kam-rotor da $(q, p) = (\pi/2, 0)$. Deduci che per $K = 2\pi$ nessuna circonferenza invariante avvolge il cilindro.
:::

::: exercise exr:kam-kapitza {level=2}
Dimostra la @prop:kam-kapitza.
:::

::: exercise exr:kam-section-area {level=2}
Dimostra la @prop:kam-section-area.
:::

::: exercise exr:kam-homological {level=2}
Sia $\nu = (1, \sqrt2)$. Risolvi l'@eq:kam-homological per $h = \cos\varphi_1\cos\varphi_2 + \sin(3\varphi_1 - 2\varphi_2)$. Quale termine della soluzione è il più grande e perché? Per quali $\nu$ non esiste soluzione per questa $h$?
:::

::: exercise exr:kam-golden {level=2}
Sia $\alpha = (\sqrt5 - 1)/2$. Dimostra che $\lvert z_1 + z_2\alpha\rvert \ge \gamma/\lvert z\rvert$ per ogni $z \in \mathbb{Z}^2$, $z \ne 0$, con $\gamma = (3 - \sqrt5)/2$. Suggerimento: moltiplica per $z_1 + z_2\alpha'$, dove $\alpha'$ è l'altra radice di $x^2 + x - 1$.
:::

::: exercise exr:kam-duffing {level=2}
Dimostra la @prop:kam-lindstedt-duffing. Per le due stime usa la sostituzione $x = A\sin u$ nell'integrale sul periodo.
:::

::: exercise exr:kam-rope {level=2}
Ricava le leggi dell'@eq:kam-rope-laws dall'azione di oscillazioni piccole. Come varia lo spostamento orizzontale $\ell q_{\max}$ al variare di $\ell$? Indica un intervallo di tempo per cui le leggi sono valide, se $g = 9.81$ m/s$^2$ e la corda si allunga da $1$ m a $2$ m.
:::

::: exercise exr:kam-averaging {level=3}
Dimostra il @thm:kam-averaging.
:::

::: exercise exr:kam-adiabatic {level=3}
Dimostra la @prop:kam-adiabatic.
:::

::: exercise exr:kam-diophantine-measure {level=3}
Dimostra la @prop:kam-diophantine-measure.
:::

::: exercise exr:kam-resonance-pendulum {level=3}
Dimostra la @prop:kam-resonance-pendulum.
:::

::: exercise exr:kam-kolmogorov {level=4 source=kolmogorov1954}
Questo è un passo dell'iterazione di Kolmogorov. Il vettore $\nu$ soddisfi l'@eq:kam-diophantine, e sia
$$ H = \langle\nu, I\rangle + \tfrac12\langle Q(\varphi)I, I\rangle + \varepsilon\bigl( A(\varphi) + \langle B(\varphi), I\rangle \bigr) , $$ {#eq:kam-exr-kolmogorov}
dove la matrice simmetrica $Q$, la funzione $A$ e il vettore $B$ sono lisci su $T^n$. Per semplicità $H$ non contiene termini del terzo ordine o superiori in $I$. La media $\bar Q$ di $Q$ sia invertibile. Cerca una funzione generatrice $\langle\varphi, I'\rangle + \varepsilon(X(\varphi) + \langle\xi, \varphi\rangle + \langle Y(\varphi), I'\rangle)$ con $\xi \in \mathbb{R}^n$. Dimostra che $X$, $\xi$ e $Y$ possono essere scelti in modo che nelle nuove variabili
$$ H = E' + \langle\nu, I'\rangle + \tfrac12\langle Q'(\varphi')I', I'\rangle + O(\varepsilon^2) $$ {#eq:kam-exr-step}
con una costante $E'$ e $Q' = Q + O(\varepsilon)$, per $I'$ limitati. Dove usi che $\bar Q$ è invertibile?
:::

::: exercise exr:kam-poincare {level=4 source=poincare1892}
Sia $n = 2$, sia $D$ aperto e connesso, e $H_0$ soddisfi l'@eq:kam-nondegenerate. Sia $F = F_0 + \varepsilon F_1 + \cdots$ con coefficienti lisci su $T^2 \times D$, e sia $\{F, H_0 + \varepsilon H_1\} = 0$ a ogni ordine in $\varepsilon$. (a) Dimostra che $F_0$ dipende solo da $I$. (b) Siano $f_z(I)$ e $h_z(I)$ i coefficienti di Fourier di $F_1$ e $H_1$. Dimostra che $\langle z, \nu\rangle f_z = \langle z, \partial F_0/\partial I\rangle h_z$. (c) Sia $h_z(I) \ne 0$ per ogni $z \ne 0$ e ogni $I$. Dimostra che $dF_0$ e $dH_0$ sono linearmente dipendenti in ogni punto. (d) Trova una $H_1$ analitica che soddisfa l'ipotesi del punto (c).
:::

::: exercise exr:kam-compute-rotor {level=2 compute=true}
Programma l'@alg:kam-rotor. Disegna $40$ orbite di $1000$ punti per $K = 0.5$ e per $K = 2$. Segui l'orbita da $(0.1, 0)$ per $100\,000$ colpi e riporta il valore massimo di $\lvert p\rvert$. Poi cambia la condizione iniziale di $10^{-9}$. Che cosa cambia per ogni $K$?
:::

::: exercise exr:kam-lean {level=2 lean=true}
Per $\nu = (1, x)$ la dimostrazione con il principio dei cassetti della @prop:kam-dirichlet può dare uno $z$ con $0 < z_2 \le N$. Dimostra questo in Lean. Cerca `Real.exists_int_int_abs_mul_sub_le` in Mathlib.

```lean
example (x : ℝ) (N : ℕ) (hN : 0 < N) :
    ∃ a b : ℤ, 0 < b ∧ b ≤ N ∧ |a + b * x| ≤ 1 / (N + 1) := by
  sorry
```
:::
