---
title: Esercizi
source: content/A8-representations-of-finite-groups/11-modular-representations/exercises.md
source_hash: "ef807b55"
translator: agent
reviewed_by: ""
---

::: exercise exr:modr-s3-simples {level=1}
Dimostra che il modulo banale e $V_0$ sono gli unici $\mathbb{F}_2[S_3]$-moduli semplici. Usa $\dim J = 1$ dalla @sec:modr-indecomposable.
:::

::: exercise exr:modr-a4-regular {level=1}
Dimostra che $A_4$ ha $3$ classi di elementi $2$-regolari e $2$ classi di elementi $3$-regolari. Quanti sono gli $\overline{\mathbb{F}}_3[A_4]$-moduli semplici?
:::

::: exercise exr:modr-c3-radical {level=1}
Sia $G = \langle g \rangle \cong C_3$. Dimostra che $J(\mathbb{F}_3[G])$ ha per base $g - 1$, $(g - 1)^2$.
:::

::: exercise exr:modr-c7 {level=1}
Trova i caratteri di Brauer in $g$ dei tre $\mathbb{F}_2[C_7]$-moduli semplici, con $F$ come nella @sec:modr-brauer.
:::

::: exercise exr:modr-cyclic-snf {level=2}
Dimostra il punto 2 della @prop:modr-cyclic-p senza forma di Jordan. Usa il @thm:snf-elementary per il modulo su $k[x]$.
:::

::: exercise exr:modr-p-group-count {level=2}
Dimostra il punto 1 della @prop:modr-p-group contando. Sia $G$ un $p$-gruppo che agisce su uno spazio vettoriale finito $V \ne 0$ su $\mathbb{F}_p$. Dimostra che il numero dei vettori fissi è divisibile per $p$. Tratta poi un generico $k$ di caratteristica $p$.
:::

::: exercise exr:modr-s3-reduction {level=2}
Sia $\rho$ la rappresentazione di $S_3$ sul reticolo $L$ dei vettori con somma $0$ in $\mathbb{Z}^3$. Trova una serie di composizione di $L/3L$ su $\mathbb{F}_3$, e verifica così la riga di $\chi_2$ in $D_{S_3, 3}$. Fai lo stesso per $L/2L$ su $\mathbb{F}_2$.
:::

::: exercise exr:modr-coprime-brauer {level=2}
Sia $p \nmid |G|$. Usa il @cor:modr-coprime per dimostrare che ogni carattere di Brauer $\varphi_j$ è un carattere irriducibile, e che $\varphi_V$ determina il $k[G]$-modulo $V$ a meno di isomorfismo.
:::

::: exercise exr:modr-cyclic-cartan {level=2}
Sia $G = C_p \times C_m$ con $p \nmid m$, e sia $k \supseteq F$ algebricamente chiuso. Trova $l$, i moduli semplici, $D$ e $C$.
:::

::: exercise exr:modr-klein {level=2}
Sia $k = \mathbb{F}_2$, $G = \langle a, b \rangle \cong C_2 \times C_2$, e $n \ge 1$. Su $V = k^n \oplus k^n$, supponiamo che $a$ agisca tramite $(u, w) \mapsto (u, w + u)$ e $b$ tramite $(u, w) \mapsto (u, w + Nu)$, con $N = J_n(0)$. Dimostra che questo è un modulo, e che ogni endomorfismo ha la forma $(u, w) \mapsto (Tu, Tw + Su)$ con $T$ polinomio in $N$. Deduci che $V$ è indecomponibile.
:::

::: exercise exr:modr-abelian-count {level=3}
Dimostra il @thm:modr-number-simples per $G$ abeliano direttamente. Scrivi $G = P \times H$ con $P$ un $p$-gruppo e $p \nmid |H|$, e usa la @prop:modr-p-group.
:::

::: exercise exr:modr-defect-column {level=3}
Nel @thm:modr-defect-zero, sia $S = \bar\chi$. Dimostra che la colonna di $S$ in $D$ ha un solo elemento non nullo, un $1$ nella riga di $\chi$, e che $P_S = S$. Verifica che questo è coerente con il @thm:modr-cdc. Poi verifica che $\chi_2$ di $S_3$ si annulla sugli elementi di ordine pari.
:::

::: exercise exr:modr-a4-cartan {level=3}
Trova $D$ e $C$ per $A_4$ con $p = 2$, su $k \supseteq \mathbb{F}_4$. Trova i moduli indecomponibili principali.
:::

::: exercise exr:modr-cauchy-binet {level=3}
Usa la formula di Cauchy-Binet per scrivere $\det D^{\mathsf T}D$ come somma di quadrati di minori di $D$. Trova in questo modo $\det C = 8$ per $S_4$ con $p = 2$ e $\det C = 3$ per $S_3$ con $p = 3$.
:::

::: exercise exr:modr-reciprocity {level=4 source=serre1977}
Dimostra il @thm:modr-cdc in tre passi.

1. Dimostra che $\dim_k \operatorname{Hom}_{k[G]}(P_j, M)$ è il numero di volte in cui $S_j$ è un fattore di composizione di $M$.
2. Prendi come noto [@serre1977, Parte III] che $P_j$ si solleva a una rappresentazione con carattere $\Phi_j$ tale che $\langle \Phi_j, \chi \rangle = \dim_k \operatorname{Hom}_{k[G]}(P_j, \bar\chi)$ per ogni $\chi$. Dimostra che $\Phi_j = \sum_\chi d_{\chi j}\chi$.
3. Confronta i caratteri di Brauer sulle classi $p$-regolari.
:::

::: exercise exr:modr-brauer-nesbitt {level=4 source=brauernesbitt1941}
Dimostra il @thm:modr-brauer-nesbitt in tre passi.

1. Dimostra che $\operatorname{tr}_S(g) = \operatorname{tr}_S(g_{p'})$ per ogni $g$ e ogni modulo $S$.
2. Sia $c_j \in R$ con $\sum_j c_j\varphi_j = 0$. Dimostra che $\theta(c_j) = 0$ per ogni $j$.
3. Usa il fatto che ogni elemento non nullo di $R$ è della forma $u\pi^e$ con $u$ elemento invertibile e $\pi$ fissato, poiché $R$ è un anello di valutazione discreta [@serre1977, Parte III], per concludere.
:::

::: exercise exr:modr-specht {level=3 compute=true}
Con il pacchetto `examples/A8/modular`, riduci i moduli di Specht di $S_4$ e $S_5$ modulo $2$ e $3$. Il pacchetto li costruisce; il Capitolo 9 di questo volume li costruisce a mano. Trova i fattori di composizione, $D$, $C$ e $\det C$.
:::

::: exercise exr:modr-frobenius-lean {level=2 lean=true}
Mathlib dimostra $(x + y)^p = x^p + y^p$ in caratteristica $p$ come `add_pow_char`, e $p = 0$ in $\mathbb{Z}/p$ come `ZMod.natCast_self`. Completa le dimostrazioni.

```lean
import Mathlib.Algebra.CharP.Lemmas
import Mathlib.Data.ZMod.Basic

example {R : Type*} [CommRing R] (p : ℕ) [Fact p.Prime] [CharP R p] (x y : R) :
    (x + y) ^ p = x ^ p + y ^ p := by
  sorry

example (p : ℕ) [Fact p.Prime] (x y : ZMod p) : (x + y) ^ p = x ^ p + y ^ p := by
  sorry

example (p : ℕ) : (p : ZMod p) = 0 := by
  sorry
```
:::

::: lean exr:modr-frobenius-lean
:::
