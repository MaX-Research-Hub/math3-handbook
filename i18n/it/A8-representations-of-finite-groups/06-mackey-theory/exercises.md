---
title: Esercizi
source: content/A8-representations-of-finite-groups/06-mackey-theory/exercises.md
source_hash: "f2afde1e"
translator: agent
reviewed_by: ""
---

::: exercise exr:mck-s3-double-cosets {level=1}
Sia $H = K = \{1, (1\ 2)\}$ in $S_3$. Elenca le classi laterali doppie $HgK$ e verifica le loro dimensioni con la @prop:mck-double-coset-size.
:::

::: exercise exr:mck-a4-inertia {level=1}
Sia $\mu$ un carattere lineare di $V_4 \le A_4$ diverso da $1$. Trova $I_{A_4}(\mu)$ e deduci che $\operatorname{Ind}_{V_4}^{A_4}\mu$ è irriducibile di grado $3$.
:::

::: exercise exr:mck-gl2-order {level=1}
Dimostra che $\mathrm{GL}_2$ sul campo con $3$ elementi ha ordine $48$. Trova $|B|$, il numero di rette e il numero di caratteri irriducibili di ciascun grado.
:::

::: exercise exr:mck-s4-s3 {level=1}
Sia $S_3 \le S_4$ il sottogruppo che fissa il punto $4$. Trova le classi laterali doppie $S_3 \backslash S_4 / S_3$ e usa il @thm:mck-formula per calcolare $\operatorname{Res}_{S_3}\operatorname{Ind}_{S_3}^{S_4}1$. Confronta con l'azione su $\{1, 2, 3, 4\}$.
:::

::: exercise exr:mck-size-fibers {level=2}
Dimostra la @prop:mck-double-coset-size in un altro modo. Dimostra che ogni fibra dell'applicazione $H \times K \to HgK$, $(h, k) \mapsto hgk$, ha $|H \cap gKg^{-1}|$ elementi.
:::

::: exercise exr:mck-normal-norm {level=2}
Dimostra la @prop:mck-normal-criterion senza il @thm:mck-criterion. Usa la reciprocità e $\operatorname{Res}_H\operatorname{Ind}_H\psi = \sum_{sH}{}^s\psi$ per mostrare che $\langle \operatorname{Ind}\psi, \operatorname{Ind}\psi \rangle = [I_G(\psi) : H]$ per $\psi$ irriducibile.
:::

::: exercise exr:mck-rank-pairs {level=2}
Dimostra che il rango di $G$ su $G/H$ è $|H \backslash G / H|$. Usa questo risultato per trovare il rango di $S_n$ sui sottoinsiemi a $2$ elementi di $\{1, \dots, n\}$ per $n \ge 4$.
:::

::: exercise exr:mck-affine-seven {level=2}
Scrivi la tabella dei caratteri di $\operatorname{Aff}(\mathbb{Z}/7)$. Dai le sue $7$ classi con le rispettive dimensioni e verifica l'ortogonalità delle righe.
:::

::: exercise exr:mck-steinberg-norm {level=2}
Dimostra direttamente che $\langle \mathrm{St}, \mathrm{St} \rangle = 1$ a partire dai valori nella @prop:mck-steinberg e dalle dimensioni delle classi nella Sezione 6.6.
:::

::: exercise exr:mck-index-two-induction {level=2}
Sia $N$ di indice $2$ in $G$, con $\varepsilon$ come nel @cor:mck-index-two, e sia $\psi \in \operatorname{Irr}(N)$ con ${}^s\psi = \psi$ per ogni $s$. Dimostra che $\operatorname{Ind}_N^G\psi = \chi + \chi\varepsilon$ con $\chi \ne \chi\varepsilon$ e $\operatorname{Res}_N\chi = \psi$.
:::

::: exercise exr:mck-compute {level=2 compute=true}
Esegui `mackey.Principal` per $q = 3, 5, 7$. Stampa i gradi e verifica che le somme dei loro quadrati siano $48$, $480$ e $2016$. Verifica il numero di caratteri cuspidali rispetto al @thm:mck-gl2-degrees.
:::

::: exercise exr:mck-lean-double-coset {level=2 lean=true}
Mathlib scrive la classe laterale doppia $HaK$ come `DoubleCoset.doubleCoset a H K`. Dimostra che $a$ appartiene alla propria classe laterale doppia.

```lean
import Mathlib.GroupTheory.DoubleCoset

example {G : Type*} [Group G] (H K : Subgroup G) (a : G) :
    a ∈ DoubleCoset.doubleCoset a (H : Set G) K := by
  sorry
```
:::

::: lean exr:mck-lean-double-coset
:::

::: exercise exr:mck-intertwining-direct {level=3}
Dimostra il @cor:mck-intertwining direttamente dalla @def:indr-induced-character, sommando su $G$ e poi sulle classi laterali doppie $KsH$. Deduci da ciò il @thm:mck-formula usando la reciprocità.
:::

::: exercise exr:mck-clifford-module {level=3}
Sia $V$ una rappresentazione irriducibile di $G$, $N$ normale e $W \subseteq V$ un $N$-sottomodulo irriducibile. Dimostra che $gW$ è stabile rispetto a $N$ ed isomorfo a ${}^gW$, che $V = \sum_g gW$ e che $G$ permuta transitivamente le parti isotipiche di $\operatorname{Res}_N V$.
:::

::: exercise exr:mck-little-group-count {level=3}
Nel @thm:mck-little-group, dimostra i punti 2 e 3 senza il teorema di Clifford. Calcola $\langle \theta_{i, \rho}, \theta_{j, \rho'} \rangle$ con la reciprocità e il @thm:mck-formula, e poi usa il conteggio dei gradi dopo la dimostrazione.
:::

::: exercise exr:mck-borel {level=3}
Usa il @thm:mck-little-group per trovare i caratteri irriducibili di $B = U \rtimes T$ in $\mathrm{GL}_2(F)$. Deduci che ogni carattere cuspidale di $\mathrm{GL}_2(F)$ si restringe in modo irriducibile a $B$.
:::

::: exercise exr:mck-cuspidal-values {level=4 source=fultonharris1991}
Sia $\varphi$ un carattere lineare di $E^{\times}$ con $\varphi^q \ne \varphi$. Sia $\chi_{\varphi}$ la funzione di classe che vale $(q - 1)\varphi(a)$ in $aI$, $-\varphi(a)$ in $J(a)$, $0$ nelle classi spezzate e $-(\varphi(\zeta) + \varphi(\zeta^q))$ nell'elemento ellittico $\zeta$. Dimostra che $\langle \chi_{\varphi}, \chi_{\varphi} \rangle = 1$, che $\chi_{\varphi}$ è ortogonale ai caratteri nell'elenco da 1 a 3 del @thm:mck-gl2-degrees e che $\chi_{\varphi} \perp \chi_{\varphi'}$ per $\varphi' \notin \{\varphi, \varphi^q\}$.
:::

::: exercise exr:mck-tensor {level=4 source=curtisreiner1962}
Dimostra il teorema del prodotto tensoriale di Mackey: $\operatorname{Ind}_H^G\psi \cdot \operatorname{Ind}_K^G\varphi = \sum_{s \in S}\operatorname{Ind}_{K_s}^G(\operatorname{Res}_{K_s}{}^s\psi \cdot \operatorname{Res}_{K_s}\varphi)$. Applicalo a $\psi = \varphi = 1$ e interpreta il risultato in termini dell'azione su $G/H \times G/K$.
:::
