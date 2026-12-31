---
title: Esercizi
source: content/G6-riemann-surfaces/03-forms-on-surfaces/exercises.md
source_hash: "83a973d9"
translator: agent
reviewed_by: ""
---

::: exercise exr:sdf-dz-infinity {level=1}
Su $\mathbb{P}^1$ poni $w = 1/z$.

1. Trova l'ordine di $dz$ in $\infty$, e di $z^n \, dz$ in $0$ e in $\infty$ per ogni $n \in \mathbb{Z}$.
2. Sia $R = p/q$ con $p$ e $q$ polinomi privi di zeri comuni, $p \neq 0$. Dimostra che $\operatorname{ord}_\infty (R \, dz) = \deg q - \deg p - 2$.
3. Deduci che $\deg (R \, dz) = -2$, senza il @thm:sdf-degree.
:::

::: exercise exr:sdf-rational-residues {level=1}
Sia $\omega = dz/(z^2 + 1)$ su $\mathbb{P}^1$.

1. Trova i residui di $\omega$ in $i$ e $-i$, e il suo ordine e il suo residuo in $\infty$.
2. Fai lo stesso per $z \, \omega$, e verifica l'@eq:sdf-residue-theorem in tutti e due i casi.
:::

::: exercise exr:sdf-rotation-form {level=1}
Sia $\omega = x \, dy - y \, dx$ su $\mathbb{C}$.

1. Scrivi $\omega$ in termini di $dz$ e $d\bar{z}$, e trova le sue parti di tipo $(1, 0)$ e $(0, 1)$. $\omega$ ha un tipo ben definito?
2. Calcola $\partial \omega$, $\bar{\partial} \omega$ e $d \omega$, e verifica che $d\omega = 2 \, dx \wedge dy$.
3. Calcola $\star \omega$.
:::

::: exercise exr:sdf-cubic {level=1}
Sia $X$ la superficie compatta $y^2 = x^3 - x$ di genere $1$.

1. Dimostra con le carte che $dx/y$ non ha zeri né poli su $X$, nemmeno in $\infty$.
2. Trova gli zeri e i poli di $dx$ e di $dy$ su $X$, e i gradi di tutti e due.
:::

::: exercise exr:sdf-dbar-rules {level=2}
Siano $f$ e $g$ funzioni lisce su una superficie di Riemann $X$.

1. Dimostra senza calcoli in una carta che $\bar{\partial} f = 0$ se e solo se $df_p \colon T_p X \to \mathbb{C}$ è $\mathbb{C}$-lineare per ogni $p$.
2. Dimostra che $\bar{\partial} (f g) = f \, \bar{\partial} g + g \, \bar{\partial} f$.
:::

::: exercise exr:sdf-orders-infinity {level=2}
Sia $X$ la superficie $y^2 = x^5 - 1$. Per l'@exr:rsurf-pole-orders, $\operatorname{ord}_\infty x = -2$ e $\operatorname{ord}_\infty y = -5$.

1. Usa l'@eq:sdf-order-df per trovare $\operatorname{ord}_\infty (dx)$ e $\operatorname{ord}_\infty (dx/y)$, senza la carta $v$.
2. Trova $\operatorname{ord}_\infty (x^i y^j \, dx)$ per tutti gli interi $i$ e $j$.
3. Trova tutti gli $i \geq 0$ e $j \in \mathbb{Z}$ per cui $x^i y^j \, dx$ è olomorfa su $X$.
:::

::: exercise exr:sdf-residue-algebra {level=2}
Questa è una seconda dimostrazione della @prop:sdf-residue-chart per i poli, senza integrali. Siano $z$ e $w$ carte centrate in $p$, e sia $\omega = \sum_{n \geq -m} c_n w^n \, dw$ un differenziale meromorfo vicino a $p$.

1. Dimostra che una derivata $F'(z)$ di una funzione $F$ meromorfa in $0$ non ha termine in $z^{-1}$. Deduci che $w^n \, dw$ ha residuo $0$ nella carta $z$ per $n \neq -1$.
2. Scrivi $w = z \, h(z)$ con $h(0) \neq 0$, e dimostra che $dw/w$ ha residuo $1$ nella carta $z$.
3. Concludi.
:::

::: exercise exr:sdf-zeros-pencil {level=2}
Sia $X$ la superficie $y^2 = x^5 - 1$, e sia $\omega_a = (x - a) \, dx/y$ per $a \in \mathbb{C}$.

1. Trova gli zeri di $x \, dx/y$ e i loro ordini.
2. Trova gli zeri di $\omega_a$ per ogni $a$.
3. Dimostra che per ogni punto $p \in X$ esiste, a meno di un fattore, esattamente una combinazione di $dx/y$ e $x \, dx/y$, non banale, che si annulla in $p$.
:::

::: exercise exr:sdf-pullback {level=2}
Sia $F \colon X \to Y$ un'applicazione olomorfa non costante, con molteplicità $e_p$ in $p$, e sia $\omega \neq 0$ un differenziale meromorfo su $Y$.

1. Dimostra che $F^* \omega$ è un differenziale meromorfo su $X$, con $\operatorname{ord}_p (F^* \omega) = e_p ( \operatorname{ord}_{F(p)} \omega + 1 ) - 1$.
2. Dimostra che $\operatorname{Res}_p (F^* \omega) = e_p \operatorname{Res}_{F(p)} \omega$.
3. Verifica la parte 1 per $\omega = dz$ su $\mathbb{P}^1$ e $F(z) = z^n$ con $n \geq 1$, in $0$ e in $\infty$.
:::

::: exercise exr:sdf-imaginary-period {level=2}
Siano $e_1 > e_2 > e_3$ reali, e $h(x) = (x - e_1)(x - e_2)(x - e_3)$.

1. Dimostra con $x = - t$ e l'@eq:sdf-agm-period che $\int_{-\infty}^{e_3} dx/\sqrt{- h(x)} = \pi/M(\sqrt{e_1 - e_3}, \sqrt{e_2 - e_3})$.
2. Sia $T(x) = e_2 + (e_1 - e_2)(e_3 - e_2)/(x - e_2)$. Dimostra che $T$ è un'applicazione crescente da $(-\infty, e_3)$ su $(e_2, e_1)$, e che $h(T(x)) = c^2 \, h(x)/(x - e_2)^4$ con $c = (e_1 - e_2)(e_2 - e_3)$. Deduci che $\int_{e_2}^{e_1} dx/\sqrt{- h(x)}$ ha lo stesso valore.
3. Dimostra che il sollevamento del segmento $[e_2, e_1]$, percorso avanti e indietro sui due fogli, è un laccio chiuso con periodo $\pm 2 \pi i/M(\sqrt{e_1 - e_3}, \sqrt{e_2 - e_3})$ di $dx/y$.
:::

::: exercise exr:sdf-hurwitz-from-degree {level=3}
La dimostrazione del @thm:sdf-degree usa la formula di Riemann-Hurwitz solo per applicazioni verso $\mathbb{P}^1$. Sia $F \colon X \to Y$ un'applicazione olomorfa di grado $n$ tra superfici di Riemann compatte di genere $g$ e $h$, e supponi che $Y$ ammetta una funzione meromorfa non costante.

1. Sia $\omega \neq 0$ un differenziale meromorfo su $Y$. Dimostra con l'@exr:sdf-pullback che $\deg (F^* \omega) = n \deg \omega + \sum_{p \in X} (e_p - 1)$.
2. Dimostra che anche $X$ ammette una funzione meromorfa non costante, e deduci $2g - 2 = n(2h - 2) + \sum_p (e_p - 1)$.
:::

::: exercise exr:sdf-fermat-forms {level=3}
Sia $C$ la curva di Fermat $x^d + y^d = 1$ in $\mathbb{P}^2$ con $d \geq 3$, e sia $\omega_{a,b} = x^a y^b \, dx/y^{d - 1}$ con $a, b \geq 0$ e $a + b \leq d - 3$.

1. Dimostra che $\omega_{a,b}$ ha ordine $a$ in ognuno dei $d$ punti con $x = 0$ e ordine $b$ in ognuno dei $d$ punti con $y = 0$. Dimostra che ha ordine $d - 3 - a - b$ in ognuno dei $d$ punti all'infinito. Dimostra che non ha altri zeri.
2. Verifica che il grado è $2g - 2$.
3. Sia $\zeta = e^{2 \pi i/d}$. Usa gli automorfismi $(x, y) \mapsto (\zeta x, y)$ e $(x, y) \mapsto (x, \zeta y)$ per dimostrare che gli $\omega_{a,b}$ sono ortogonali tra loro.
:::

::: exercise exr:sdf-single-pole {level=3}
Sia $X$ una superficie di Riemann compatta.

1. Sia $p \in X$, e sia $\omega$ un differenziale olomorfo su $X$ con $\operatorname{ord}_p \omega = 0$. Dimostra con i residui che nessuna funzione meromorfa su $X$ ha un solo polo, semplice, in $p$.
2. Sia $X$ la superficie $y^2 = h(x)$ della @prop:sdf-hyperelliptic-differentials con $g \geq 1$. Trova un $\omega$ di questo tipo per ogni punto $p$.
3. Per una superficie $X$ qualsiasi di genere $g \geq 1$, l'esistenza di un $\omega$ di questo tipo richiede il Capitolo 6. Dimostra l'enunciato per queste $X$ usando invece il @cor:brc-simple-pole.
:::

::: exercise exr:sdf-upper-bound {level=3}
Sia $X$ una superficie di Riemann compatta di genere $g$, quindi $H_1(X, \mathbb{Z}) \cong \mathbb{Z}^{2g}$.

1. Siano $\omega, \eta \in \Omega(X)$ e $\omega + \bar{\eta} = dF$ con $F$ funzione liscia. Dimostra che $\omega \wedge \bar{\omega} = d(F \bar{\omega})$, e deduci dal @thm:sdf-positivity che $\omega = 0$. Dimostra che anche $\eta = 0$.
2. Deduci che $\omega + \bar{\eta} \mapsto \operatorname{per}_{\omega + \bar{\eta}}$ è un'applicazione lineare iniettiva da $\Omega(X) \oplus \overline{\Omega(X)}$ a $\operatorname{Hom}(H_1(X, \mathbb{Z}), \mathbb{C})$, e che $\dim \Omega(X) \leq g$.
:::

::: exercise exr:sdf-three-kinds {level=4 source=riemann1857}
Un integrale abeliano è un integrale $\int_{p_0}^p \omega$ di un differenziale meromorfo $\omega$ su una superficie compatta $X$. È del primo tipo se $\omega$ è olomorfo, del secondo tipo se $\omega$ ha poli e tutti i residui sono $0$, e del terzo tipo altrimenti.

1. Sia $P$ l'insieme dei poli, e siano $p_0, p \notin P$. Dimostra che il valore in $p$ è determinato da $\omega$, $p_0$ e $p$ a meno dei periodi di $\omega$ su $X \setminus P$. Dimostra che questi periodi contengono $2 \pi i \operatorname{Res}_q \omega$ per ogni $q \in P$.
2. Su $y^2 = x^3 - x$, determina il tipo di $dx/y$, $x \, dx/y$ e $dx/((x - 2) y)$, con tutti i poli e i residui.
3. Sia $\omega$ del secondo tipo. Dimostra che vicino a ogni polo $\int \omega$ è una funzione meromorfa a un sol valore.
4. Leggi come Riemann fissa un integrale sulla sua superficie con le sue singolarità e le parti reali dei suoi periodi, e confronta con il vincolo sui poli @eq:sdf-pole-constraint.
:::

::: exercise exr:sdf-fermat-periods {level=4 source=rohrlich1978}
Sia $C$ la curva di Fermat $x^d + y^d = 1$ con $d \geq 3$, e $\zeta = e^{2 \pi i/d}$. Per $r, s \geq 1$ con $r + s \leq d - 1$ sia $\omega_{r,s} = x^{r - 1} y^{s - d} \, dx$, un differenziale olomorfo.

1. Sia $\gamma$ il cammino dei punti reali con $x$ da $0$ a $1$ e $y \geq 0$. Dimostra che $\int_\gamma \omega_{r,s} = \frac{1}{d} B(\frac{r}{d}, \frac{s}{d})$, con la [[beta-function|funzione beta]] $B$ della @def:gz-beta.
2. Siano $A(x, y) = (\zeta x, y)$ e $B(x, y) = (x, \zeta y)$ su $C$. Dimostra che la catena $\kappa = \gamma - A \gamma - B \gamma + A B \gamma$ è un ciclo.
3. Dimostra che $\int_\kappa \omega_{r,s} = \frac{1}{d} (1 - \zeta^r)(1 - \zeta^s) B(\frac{r}{d}, \frac{s}{d})$, e trova gli integrali lungo $A^j B^k \kappa$.
4. Rohrlich dimostra che i cicli $A^j B^k \kappa$ generano $H_1(C, \mathbb{Z})$. Deduci il reticolo dei periodi per $d = 3$.
:::

::: exercise exr:sdf-compute {level=2 compute=true}
Calcola $I = \int_1^\infty dx/\sqrt{x^3 - x}$ in due modi, con il pacchetto Go `periods` o un programma tuo.

1. Usa $I = \pi/M(\sqrt{2}, 1)$. Quanti passi della media servono per ottenere $10$ decimali esatti?
2. Dimostra che $x = 1 + \tan^2 s$ trasforma $I$ in $\int_0^{\pi/2} 2 \, ds/\sqrt{1 + \cos^2 s}$, e usa la formula dei trapezi con $4$, $8$ e $16$ passi uguali. Perché converge così rapidamente?
3. Usa `Loop` sul quadrato di centro $-1/2$ e lato $3/4$, che circonda $-1$ e $0$. Confronta l'integrale di $dx/y$ lungo il suo sollevamento con $2I$.
:::

::: exercise exr:sdf-lean {level=2 lean=true}
Il periodo di $dz/z$ lungo la circonferenza unitaria è $2 \pi i$. Dimostra in Lean con `circleIntegral.integral_sub_inv_of_mem_ball`.

```lean
import Mathlib.MeasureTheory.Integral.CircleIntegral

open Complex

example : (∮ z in C(0, 1), z⁻¹) = 2 * Real.pi * I := by
  sorry
```
:::
