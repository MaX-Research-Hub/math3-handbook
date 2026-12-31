---
title: Esercizi
source: content/G7-algebraic-varieties/07-bezout-theorem/exercises.md
source_hash: "be8e8feb"
translator: agent
reviewed_by: ""
---

Come sempre in questo libro, $k$ è un campo algebricamente chiuso.

::: exercise exr:bzt-parabola-circle {level=1}
Trova tutti i punti comuni delle coniche $yz = x^2$ e $x^2 + y^2 = z^2$ con i loro numeri di intersezione, in ogni caratteristica.
:::

::: exercise exr:bzt-contact {level=1}
Sia $1 \le m < n$. Calcola $i_0(y, y - x^n)$ e $i_0(y - x^m, y - x^n)$.
:::

::: exercise exr:bzt-quartics {level=1}
Due quartiche non hanno componenti comuni. Quanti punti comuni distinti possono avere al minimo e al massimo? Dai un esempio con esattamente $4$ punti comuni.
:::

::: exercise exr:bzt-veronese {level=1}
Sia $V \subset \mathbb{P}^5$ la superficie di Veronese, immagine di $\mathbb{P}^2$ con i monomi di grado $2$. Dimostra che $P_V(m) = (2m + 1)(m + 1)$ e trova $\deg V$.
:::

::: exercise exr:bzt-two-cusps {level=2}
Calcola $i_0(y^2 - x^3, y^3 - x^2)$. Poi trova tutti gli altri punti comuni delle due cubiche proiettive, con i loro numeri, in ogni caratteristica.
:::

::: exercise exr:bzt-one-double-point {level=2}
Sia $\operatorname{char} k \ne 2$ e sia $F$ una curva di grado $d \ge 3$ con un solo punto singolare $p$.

1. Dimostra che $F$ è irriducibile se $p$ è un nodo o una cuspide.
2. Mostra con esempi che questo non è vero per $d = 2$ e per un tacnodo con $d = 3$.
:::

::: exercise exr:bzt-quartic-three {level=2}
1. Mostra senza usare la @prop:bzt-singular-bound che una quartica irriducibile ha al massimo tre punti singolari. Usa una conica per cinque punti.
2. Sia $\operatorname{char} k \ne 2$. Mostra che $x^2y^2 + y^2z^2 + z^2x^2$ è irriducibile e trova i suoi punti singolari.
:::

::: exercise exr:bzt-tangent-conic {level=2}
1. Sia $\operatorname{char} k \ne 2, 3$. Mostra che la conica $yz = x^2$ e la cubica $y^3 + z^3 = 2x^3$ si incontrano in tre punti, ognuno con numero $2$.
2. Sia $F$ una cubica liscia in qualsiasi caratteristica e sia $Q$ una conica che incontra $F$ in tre punti distinti $p_1, p_2, p_3$, ognuno con numero $2$. La retta tangente a $F$ in $p_i$ incontra $F$ in $p_i$ e in un ulteriore punto $r_i$, con $r_i = p_i$ se si tratta di un flesso. Dimostra che esiste una retta che incontra $F$ esattamente in $r_1, r_2, r_3$, contati con la loro molteplicità.
:::

::: exercise exr:bzt-reducible-bound {level=2}
Sia $F$ una curva di grado $d$ senza fattori ripetuti e sia $c$ il numero delle sue componenti. Dimostra
$$ \sum_{p} \tfrac{1}{2}m_p(m_p - 1) \le \tfrac{1}{2}(d - 1)(d - 2) + c - 1 , \qquad m_p = m_p(F) . $$
Per quali curve il primo membro è uguale a $\frac{1}{2}d(d - 1)$?
:::

::: exercise exr:bzt-multiplicities {level=3}
Questo esercizio dimostra la @prop:bzt-multiplicities. Siano $f, g \in P = k[x, y]$ con molteplicità $m, n \ge 1$ nell'origine, con parti iniziali $f_m$ e $g_n$. Sia $M = (x, y) \subset P$ e $I = (f, g)$.

1. Mostra che questa successione è esatta e che l'ultimo spazio ha dimensione almeno $mn$:
$$ P/M^n \times P/M^m \xrightarrow{\ (a, b) \,\mapsto\, af + bg\ } P/M^{m + n} \longrightarrow P/(I + M^{m + n}) \longrightarrow 0 . $$
2. Mostra che la prima applicazione è iniettiva se e solo se $f_m$ e $g_n$ non hanno fattori comuni. Deduci che $i_0(f, g) > mn$ se esiste una tangente comune.
3. Supponi che non esista una tangente comune. Mostra che ogni forma di grado $t \ge m + n - 1$ è della forma $af_m + bg_n$ con forme $a, b$ oppure $0$. Deduci che $M^{m + n - 1}\mathcal{O} \subseteq I\mathcal{O}$ nell'anello locale $\mathcal{O}$ nell'origine, e che $i_0(f, g) = mn$.
:::

::: exercise exr:bzt-residual {level=3}
Due curve $F$ e $G$ di grado $n$ si incontrano in $n^2$ punti distinti. Esattamente $mn$ di questi stanno su una curva irriducibile $E$ di grado $m$, dove $1 \le m < n$. Dimostra che gli altri $n(n - m)$ punti stanno su una curva di grado $n - m$.
:::

::: exercise exr:bzt-segre {level=3}
Sia $\Sigma_{a, b} \subset \mathbb{P}^{(a + 1)(b + 1) - 1}$ la varietà di Segre, immagine di $\mathbb{P}^a \times \mathbb{P}^b$. Trova il suo polinomio di Hilbert e mostra che $\deg \Sigma_{1, n} = n + 1$. Quanto vale $\deg \Sigma_{a, b}$?
:::

::: exercise exr:bzt-flex-line {level=3}
Siano $p$ e $q$ due flessi distinti di una cubica liscia $F$, in qualsiasi caratteristica. Dimostra che la retta per $p$ e $q$ incontra $F$ in un terzo punto, diverso da $p$ e $q$, e che anche questo è un flesso.
:::

::: exercise exr:bzt-dual-degree {level=3}
Sia $\operatorname{char} k = 0$ e sia $F$ una curva liscia di grado $d \ge 2$. Dimostra che la sua curva duale ha grado $d(d - 1)$. *Suggerimento:* per $a \in \mathbb{P}^2$ le rette tangenti per $a$ appartengono agli zeri di $F_a = a_0F_x + a_1F_y + a_2F_z$. Usa l'@exr:tspc-biduality per escludere le rette tangenti in due punti.
:::

::: exercise exr:bzt-plucker {level=4 source=brieskornknorrer1986}
Sia $\operatorname{char} k = 0$ e sia $F$ una curva irriducibile di grado $d \ge 2$. I suoi punti singolari sono $\delta$ nodi e $\kappa$ cuspidi. Queste sono le formule di Plücker.

1. Dimostra che la curva duale ha grado $d(d - 1) - 2\delta - 3\kappa$.
2. Supponi che ogni retta tangente in un nodo $p$ abbia numero $3$ con $F$ in $p$. Dimostra che i flessi, contati come nel @cor:bzt-flexes, sono in numero $3d(d - 2) - 6\delta - 8\kappa$.
3. Sia $C$ una quartica liscia tale che nessuna retta abbia un contatto di ordine $4$. Puoi usare il fatto che i punti singolari di $C^*$ sono un nodo per ogni retta tangente in due punti e una cuspide per la retta tangente in ogni flesso. Dimostra che esistono esattamente $28$ rette tangenti in due punti.
:::

::: exercise exr:bzt-cayley-bacharach {level=4 source=eisenbudgreenharris1996}
Siano $F$ e $G$ curve di gradi $d, e$ che si incontrano in un insieme $\Gamma$ di esattamente $de$ punti distinti, e sia $s = d + e - 3 \ge 0$.

1. Dimostra che ogni forma di grado $s$ che si annulla in tutti i punti di $\Gamma$ tranne uno si annulla anche nell'ultimo.
2. Sia $\Gamma = \Gamma' \cup \Gamma''$ con insiemi disgiunti e $0 \le h \le s$. Dimostra che due numeri sono uguali. Il primo è la dimensione dello spazio delle forme di grado $h$ che si annullano su $\Gamma'$, modulo quelle che si annullano su $\Gamma$. Il secondo è $|\Gamma''|$ meno il numero di condizioni indipendenti che $\Gamma''$ impone alle forme di grado $s - h$.
3. Deduci il @thm:bzt-cayley-bacharach.
:::

::: exercise exr:bzt-compute {level=2 compute=true}
Prendi molte coppie casuali di cubiche $y^2z + c(x, y)$ su $\mathbb{F}_{101}$, dove $c$ è una forma di grado $3$ con coefficiente non nullo di $x^3$. Tutte queste curve hanno una cuspide in $[0 : 0 : 1]$ con tangente $y = 0$. Calcola lì i numeri di intersezione usando l'@alg:bzt-number. Quali valori si presentano e qual è il più frequente? Dimostra ciò che osservi.
:::

::: exercise exr:bzt-lean {level=2 lean=true}
Dimostra in Lean che il risultante di due polinomi su un campo è $0$ esattamente quando hanno un fattore comune di grado positivo. Uno dei due deve essere diverso da $0$.

```lean
import Mathlib.RingTheory.Polynomial.Resultant.Basic

open Polynomial

example {k : Type*} [Field k] {f g : k[X]} (hf : f ≠ 0) :
    f.resultant g = 0 ↔ ∃ h : k[X], 0 < h.degree ∧ h ∣ f ∧ h ∣ g := by
  sorry
```
:::

## Approfondimenti

- Spiega a un amico perché due circonferenze non si incontrano mai in quattro punti reali, e dove sono gli altri due punti.
- Discuti con il tuo gruppo: a quale delle quattro correzioni della @sec:bzt-opening rinunceresti per prima, e che cosa direbbe allora il teorema?
- Spiega l'idea principale con parole tue: come fa un anello graduato a conoscere la somma di tutti i numeri di intersezione?
- Progetto: scrivi un programma che disegna due cubiche casuali e una terza cubica per otto dei loro punti comuni. Osserva il nono punto.
