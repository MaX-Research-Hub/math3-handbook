---
title: Esercizi
source: content/G13-schemes/11-flat-morphisms/exercises.md
source_hash: "d00cdc6b"
translator: agent
reviewed_by: ""
---

::: exercise exr:flm-integers {level=1}
Quali degli anelli $\mathbb{Z}[x]/(2x)$, $\mathbb{Z}[x]/(2x - 1)$ e $\mathbb{Z}[x]/(x^2 - 2)$ sono piatti su $\mathbb{Z}$? Quali sono fedelmente piatti?
:::

::: exercise exr:flm-two-points {level=1}
Trova il limite piatto per $t \to 0$ dei punti $0$ e $t$ sulla retta affine su $k$, e degli $n$ punti $0, t, 2t, \dots, (n - 1)t$ per $k = \mathbb{Q}$.
:::

::: exercise exr:flm-fibre-dimensions {level=1}
Calcola le dimensioni delle fibre sopra i punti chiusi di $\mathbb{A}^2$ per i morfismi $(x, y) \mapsto (x, xy)$ e $(x, y) \mapsto (x^2, xy)$ da $\mathbb{A}^2$ a $\mathbb{A}^2$ su un campo algebricamente chiuso. Questi morfismi sono piatti?
:::

::: exercise exr:flm-nodal-polynomial {level=1}
Sia $F \in k[w, x, y]$ una forma di grado $d \ge 1$ con $F(1, 0, 0) = 0$, e sia $I = (z^2, xz, yz, F) \subseteq k[w, x, y, z]$. Calcola il polinomio di Hilbert di $I$ senza una famiglia piatta: conta prima i multipli di $z$. Confronta con l'@eq:flm-cubic-limit.
:::

::: exercise exr:flm-closed-open {level=2}
1. Sia $i : Z \to X$ un'immersione chiusa piatta e di presentazione finita. Dimostra che $i(Z)$ è aperto in $X$. Confronta $I$ e $I^2$ per l'ideale di un pezzo affine.
2. Mostra con l'anello $\prod_{n \ge 1}\mathbb{F}_2$ dell'@exr:flt-not-projective che un'immersione chiusa piatta può non essere aperta.
:::

::: exercise exr:flm-node {level=2}
Sia $k$ un campo qualsiasi e $A = k[x, y]/(y^2 - x^2(x + 1))$. Dimostra che $x \mapsto s^2 - 1$, $y \mapsto s^3 - s$ definisce un omomorfismo finito iniettivo $A \to k[s]$, e che non è piatto.
:::

::: exercise exr:flm-three-points {level=2}
Trova i limiti piatti per $t \to 0$ nel piano affine.

1. I tre punti $(0, 0)$, $(t, 0)$, $(0, t)$.
2. I tre punti $(0, 0)$, $(t, t^2)$, $(-t, t^2)$, per $\operatorname{char} k \neq 2$.

I due limiti sono isomorfi come schemi?
:::

::: exercise exr:flm-generic-fibre {level=2}
Sia $f : X \to S$ un morfismo piatto di tipo finito, con $X \neq \varnothing$ e $S$ irriducibile. Dimostra che $f(X)$ contiene il punto generico di $S$. Serve l'ipotesi «di tipo finito»? Trova un esempio che mostra che serve l'ipotesi «piatto».
:::

::: exercise exr:flm-squares {level=2}
Sia $f : \mathbb{A}^2_k \to \mathbb{A}^2_k$, $(x, y) \mapsto (x^2, y^2)$, su un campo qualsiasi $k$.

1. Dimostra che $f$ è piatto, e che $k[x, y]$ è libero di rango $4$ su $k[x^2, y^2]$.
2. Descrivi la fibra sopra l'origine. Dove è liscio $f$? Distingui il caso $\operatorname{char} k = 2$.
:::

::: exercise exr:flm-degree {level=3}
Sia $f : X \to S$ finito e piatto, e sia $S$ connesso e localmente noetheriano.

1. Dimostra che $f_\ast\mathcal{O}_X$ è localmente libero, e che $\deg f = \dim_{\kappa(s)}\Gamma(X_s, \mathcal{O}_{X_s})$ non dipende da $s$.
2. Dimostra che $f$ è suriettivo se $X \neq \varnothing$, e che $f$ è un isomorfismo se $\deg f = 1$.
:::

::: exercise exr:flm-sequence {level=3}
Siano $A$, $B$, $M$ e $\mathfrak{m}$ come nel @lem:flm-slicing, e $b_1, \dots, b_r \in \mathfrak{n}$. Una successione è *regolare* su un modulo $M'$ se la moltiplicazione per $b_{i + 1}$ è iniettiva su $M'/(b_1, \dots, b_i)M'$ per $0 \le i < r$.

1. Supponi che la successione sia regolare su $M/\mathfrak{m}M$. Dimostra che è regolare su $M$, e che $M/(b_1, \dots, b_r)M$ è piatto su $A$.
2. Viceversa, supponi che la successione sia regolare su $M$, e che $M/(b_1, \dots, b_i)M$ sia piatto su $A$ per ogni $i$. Dimostra che la successione è regolare su $M/\mathfrak{m}M$.
:::

::: exercise exr:flm-quotient {level=3}
Sia $\operatorname{char} k \neq 2$, e sia $R$ l'anello di tutti gli $F \in k[x, y]$ con $F(-x, -y) = F(x, y)$.

1. Dimostra che $R = k[x^2, xy, y^2]$, e che $\operatorname{Spec} k[x, y] \to \operatorname{Spec} R$ è finito e non piatto.
2. Dimostra che è piatto fuori da un punto.
:::

::: exercise exr:flm-isomorphism {level=3}
1. Sia $A \to B$ fedelmente piatto e $q : \operatorname{Spec} B \to \operatorname{Spec} A$. Sia $Z \subseteq \operatorname{Spec} A$ un insieme tale che $q^{-1}(Z) = V(J)$ è chiuso. Dimostra che $Z$ è chiuso. Usa i primi minimali sopra $I = J \cap A$, e la proprietà di going down.
2. Sia $K/k$ un'estensione qualsiasi e $f : X \to Y$ un morfismo di schemi su $k$ tale che $f_K : X_K \to Y_K$ è un isomorfismo. Dimostra che $f$ è un isomorfismo.
:::

::: exercise exr:flm-finite {level=3}
Sia $A \to A'$ fedelmente piatto.

1. Sia $B$ una $A$-algebra tale che $B \otimes_A A'$ sia una $A'$-algebra finita. Dimostra che $B$ è una $A$-algebra finita. Quindi «finito» discende per i morfismi di schemi affini.
2. Dimostra che «libero» non discende: trova $A \to A'$ e un $A$-modulo di tipo finito $M$ che non è libero, con $M \otimes_A A'$ libero.
:::

::: exercise exr:flm-real-forms {level=3}
Sia $Y$ una forma di $\mathbb{P}^1_{\mathbb{R}}$ su $\mathbb{C}$. Fissa un isomorfismo $Y_{\mathbb{C}} \cong \mathbb{P}^1_{\mathbb{C}}$.

1. Dimostra che la coniugazione di $Y_{\mathbb{C}}$ diventa $v \mapsto M\bar{v}$ su $\mathbb{P}^1_{\mathbb{C}}$ con $M \in \operatorname{GL}_2(\mathbb{C})$ e $M\overline{M} = \lambda \cdot 1$, e che $\lambda$ è reale. Dimostra che puoi prendere $\lambda = \pm 1$.
2. Dimostra che $Y \cong \mathbb{P}^1_{\mathbb{R}}$ per $\lambda = 1$.
3. Dimostra che $Y$ è isomorfa alla conica $Q$ dell'@ex:flm-conic per $\lambda = -1$. Quindi esistono esattamente due forme.
:::

::: exercise exr:flm-miracle {level=4 source=matsumura1986}
Un anello locale noetheriano $B$ si dice *Cohen-Macaulay* se qualche sistema di parametri di $B$ è una successione regolare su $B$. Puoi usare il fatto che in tal caso ogni sistema di parametri è una successione regolare. Sia $(A, \mathfrak{m}) \to (B, \mathfrak{n})$ un omomorfismo locale di anelli locali noetheriani, con $A$ regolare, $B$ Cohen-Macaulay e $\dim B = \dim A + \dim B/\mathfrak{m}B$.

1. Dimostra che un sistema minimale di generatori $x_1, \dots, x_d$ di $\mathfrak{m}$ viene mandato in una parte di un sistema di parametri di $B$.
2. Dimostra che $B$ è piatto su $A$. Usa l'induzione su $d$ e l'@exr:flt-local-criterion.
3. Siano $X$ e $S$ schemi lisci irriducibili su un campo $k$, di tipo finito, e sia $f : X \to S$ un morfismo tale che tutte le fibre non vuote abbiano dimensione $\dim X - \dim S$. Dimostra che $f$ è piatto.
:::

::: exercise exr:flm-random {level=2 compute=true}
1. Prendi due forme lineari in $w, x, y, z$ con coefficienti casuali in $\mathbb{Q}[t]$ di grado $1$. Calcola il limite piatto per $t = 0$ e la sua funzione di Hilbert. Quali polinomi di Hilbert ottieni? Fai lo stesso per una conica, data da una forma lineare e una quadratica.
2. Scegli forme tali che diventino dipendenti per $t = 0$. Porre $t = 0$ nelle equazioni dà una risposta sbagliata. Che cosa dà il programma?
:::

::: exercise exr:flm-lean {level=2 lean=true}
Dimostra in Lean che un modulo piatto resta piatto dopo un cambio di base, e usalo per due passi $A \to B \to C$.

```lean
import Mathlib

open TensorProduct

example (A B C M : Type*) [CommRing A] [CommRing B] [CommRing C] [Algebra A B] [Algebra B C]
    [AddCommGroup M] [Module A M] [Module.Flat A M] : Module.Flat C (C ⊗[B] (B ⊗[A] M)) := by
  sorry
```
:::

::: lean exr:flm-lean (Lean)
:::

## Approfondimento

1. «Una famiglia piatta è una famiglia senza sorprese.» Quali sorprese vieta la piattezza, e quali consente? Usa $xy = t$, $tx = 1$ e lo scoppiamento.
2. Il limite delle cubiche sghembe ha un punto che ricorda una direzione. Spiega a un amico perché il limite delle equazioni vede più del limite dei punti.
3. Un fascio si ottiene incollando pezzi, e uno spazio vettoriale reale si trova dentro uno complesso con un'applicazione semilineare. In che senso sono la stessa cosa?

Progetto: scegli due curve in $\mathbb{P}^3$ che si muovono e si incontrano per $t = 0$, per esempio una retta e una conica. Trova il limite piatto con il programma per diversi modi di incontrarsi. Dove sono i punti incorporati? Confronta il polinomio di Hilbert del limite con quello della curva ridotta, e spiega la differenza con il numero di punti in cui le curve si incontrano.
