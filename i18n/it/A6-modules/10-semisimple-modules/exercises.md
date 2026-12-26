---
title: Esercizi
source: content/A6-modules/10-semisimple-modules/exercises.md
source_hash: "e45111b7"
translator: agent
reviewed_by: ""
---

::: exercise exr:ssm-z12 {level=1}
1. Scrivi $\mathbb{Z}/12$ come somma di $\mathbb{Z}$-moduli indecomponibili. Dimostra che $\mathbb{Z}/4$ è indecomponibile.
2. $\mathbb{Z}/12$ è semisemplice? Trova il suo soccolo e dimostra che $(6)$ non ha complemento in $\mathbb{Z}/12$.
3. Trova i $\mathbb{Z}/12$-moduli semplici a meno di isomorfismo.
:::

::: exercise exr:ssm-char2 {level=1}
Sia $k$ un campo e $M = k[x]/(x^2 - 1)$ come $k[x]$-modulo. Dimostra che $M$ è semisemplice quando $\operatorname{char} k \neq 2$, e trova due addendi semplici. Dimostra che $M$ non è semisemplice quando $\operatorname{char} k = 2$.
:::

::: exercise exr:ssm-z36 {level=1}
Trova il soccolo di $\mathbb{Z}/36$ e di $\mathbb{Z}/6 \oplus \mathbb{Z}/36$. Scrivi ciascun soccolo come somma di componenti isotipiche.
:::

::: exercise exr:ssm-which-simple {level=1}
Stabilisci quali moduli sono semplici e trova l'anello degli endomorfismi di ciascuno di essi.

1. $\mathbb{Q}$ su $\mathbb{Z}$, e $\mathbb{Q}$ su $\mathbb{Q}$.
2. $k(t)$ sul campo $k(t)$, e $k(t)$ su $k[t]$.
3. $\mathbb{R}^2$ su $\mathbb{R}[x]$, con $x$ che agisce come rotazione di $\pi/3$.
:::

::: exercise exr:ssm-quaternion-matrix {level=2}
Sia $\mathbb{H}$ l'anello dei quaternioni reali e $R = M_2(\mathbb{H})$.

1. Dimostra che $\mathbb{H}^2$ è un $R$-modulo sinistro semplice. Qual è la sua dimensione reale?
2. Trova $\operatorname{End}_R(\mathbb{H}^2)$ e dimostra che è isomorfo a $\mathbb{H}$.
3. Trova la dimensione reale di $R$ e il numero di copie di $\mathbb{H}^2$ in ${}_R R$.
:::

::: exercise exr:ssm-q-c4 {level=2}
1. Scrivi $\mathbb{Q}[C_4]$ come prodotto di campi e trova le dimensioni dei suoi moduli semplici.
2. Ripeti per $\mathbb{F}_3[C_4]$ e $\mathbb{F}_5[C_4]$.
3. Dimostra che $\mathbb{F}_2[C_4] \cong \mathbb{F}_2[x]/((x+1)^4)$ e trova il suo soccolo.
:::

::: exercise exr:ssm-f2-dim3 {level=2}
Classifica a meno di isomorfismo i $\mathbb{F}_2[x]$-moduli semisemplici di dimensione $3$ su $\mathbb{F}_2$. Dimostra che esistono $8$ classi e trova una matrice per ciascuna.
:::

::: exercise exr:ssm-no-nilpotent-ideal {level=2}
Un ideale sinistro $I$ è nilpotente quando $I^n = 0$ per un certo $n$. Sia $R$ un anello semisemplice.

1. Sia $I$ un ideale sinistro di $R$. Dimostra che $I = Re$ per un elemento $e$ con $e^2 = e$. Usa un complemento $J$ e scrivi $1 = e + f$ con $e \in I$ e $f \in J$.
2. Deduci che $R$ non ha ideali sinistri nilpotenti diversi da $0$.
3. Trova un ideale sinistro nilpotente di $T_2(k)$ e di $\mathbb{Z}/8$.
:::

::: exercise exr:ssm-submodules-count {level=2}
1. Sia $p$ un primo. Dimostra che $(\mathbb{Z}/p)^2$ ha esattamente $p + 3$ sottomoduli.
2. Dimostra che $\mathbb{Q}[C_6]$ ha esattamente $16$ sottomoduli e che ciascuno di essi è un ideale.
:::

::: exercise exr:ssm-multiplicities {level=2}
Sia $M = \mathbb{Z}/6 \oplus \mathbb{Z}/10 \oplus \mathbb{Z}/15$. Scrivi $M$ come somma diretta di moduli semplici e trova le sue componenti isotipiche e le loro molteplicità. Verifica la @prop:ssm-multiplicity per $S = \mathbb{Z}/2$ contando gli elementi $v$ con $2v = 0$. Trova l'ordine di $\operatorname{End}_{\mathbb{Z}}(M)$.
:::

::: exercise exr:ssm-real-blocks {level=3}
Siano $S_1 = \mathbb{R}[x]/(x^2 + 1)$ e $S_2 = \mathbb{R}[x]/(x - 1)$, e $M = S_1^2 \oplus S_2$, di dimensione reale $5$.

1. Scrivi la matrice $A$ di $x$ su $M$ in una base formata dalle basi $1, x$ degli addendi.
2. Usa il @thm:ssm-end-isotypic per dimostrare che $\operatorname{End}_{\mathbb{R}[x]}(M) \cong M_2(\mathbb{C}) \times \mathbb{R}$. Trova la dimensione reale dello spazio delle matrici reali che commutano con $A$.
3. Descrivi queste matrici come matrici a blocchi.
:::

::: exercise exr:ssm-c2xc2 {level=3}
Sia $G = C_2 \times C_2$ con generatori $a$ e $b$.

1. Dimostra che $\mathbb{F}_3[G] \cong \mathbb{F}_3^4$ come anelli. Usa gli elementi $(1 \pm a)(1 \pm b)/4$.
2. Dimostra che $\mathbb{F}_2[G]$ non è semisemplice e che il suo soccolo è la retta generata da $(1 + a)(1 + b)$.
:::

::: exercise exr:ssm-socle-essential {level=3}
Sia $M$ un modulo di lunghezza finita. Dimostra che ogni sottomodulo $N \neq 0$ di $M$ interseca $\operatorname{soc}(M)$ in un sottomodulo diverso da $0$. Deduci che un'applicazione $f : M \to M'$ è iniettiva quando la sua restrizione a $\operatorname{soc}(M)$ è iniettiva. Trova un $\mathbb{Z}$-modulo $M \neq 0$ con soccolo $0$.
:::

::: exercise exr:ssm-tensor-split {level=3}
Usa la @prop:tnsm-cc per dimostrare che $\mathbb{C} \otimes_{\mathbb{R}} \mathbb{C}$ è un anello semisemplice. Trova i suoi moduli semplici e confronta con l'$\mathbb{R}$-algebra $\mathbb{C} \otimes_{\mathbb{R}} \mathbb{R}[x]/(x^2)$.
:::

::: exercise exr:ssm-schur1905 {level=4 source=schur1905}
Schur fondò la teoria dei caratteri dei gruppi sul suo lemma [@schur1905]. Sia $G$ un gruppo finito, $k = \mathbb{C}$, e $\rho : G \to \operatorname{GL}_n(\mathbb{C})$ un omomorfismo per cui $\mathbb{C}^n$ è un $\mathbb{C}[G]$-modulo semplice.

1. Sia $X$ una qualsiasi matrice $n \times n$. Dimostra che $\bar X = \sum_{g \in G} \rho(g) X \rho(g)^{-1}$ commuta con ogni $\rho(h)$.
2. Usa la @prop:ssm-schur-closed per dimostrare che $\bar X = (|G| \operatorname{tr} X / n) I$.
3. Verifica il punto 2 per il gruppo $C_4$ che agisce su $\mathbb{C}^1$ con $g \mapsto i$.
:::

::: exercise exr:ssm-maschke1899 {level=4 source=maschke1899}
Maschke dimostrò che ogni rappresentazione di un gruppo finito in caratteristica $0$ è somma di rappresentazioni semplici [@maschke1899]. Sia $G$ finito, $k$ un campo con $|G| \neq 0$ in $k$, $V$ un $k[G]$-modulo e $W$ un sottomodulo.

1. Sia $\pi : V \to W$ una proiezione $k$-lineare su $W$. Dimostra che $\bar\pi = \frac{1}{|G|} \sum_{g \in G} g \pi g^{-1}$ è $k[G]$-lineare, suriettiva su $W$ e coincide con $\pi$ su $W$.
2. Deduci che $\ker \bar\pi$ è un complemento di $W$, quindi $V$ è semisemplice.
3. Per $G = C_2$, $k = \mathbb{F}_2$, $V = k[G]$ e $W$ la retta di $1 + g$, dimostra che la media non funziona, come afferma la @prop:ssm-f2-c2.
:::

::: exercise exr:ssm-compute {level=2 compute=true}
Usa `Dims` e `Test` in `examples/A6/semisimple`, oppure un programma tuo che segua l'@alg:ssm-cyclic e l'@alg:ssm-test.

1. Elenca le dimensioni degli addendi semplici di $\mathbb{Q}[C_n]$ per $n \leq 30$. Verifica che il loro numero sia pari al numero di divisori di $n$.
2. Elenca il numero di addendi semplici di $\mathbb{F}_2[C_n]$ per $n \leq 21$ dispari. Per quali $n$ vale $2$?
3. Stabilisci quali tra le matrici $2 \times 2$ a coefficienti in $\{0, 1\}$ danno un $V_A$ semisemplice su $\mathbb{Q}$.
:::

::: exercise exr:ssm-lean {level=2 lean=true}
In Mathlib, `IsSimpleModule R M` afferma che $M$ è un $R$-modulo semplice. Dimostra il lemma di Schur nella forma del @thm:ssm-schur: un'applicazione tra moduli semplici diversa da $0$ è biiettiva.

```lean
example {R M N : Type*} [Ring R] [AddCommGroup M] [Module R M] [AddCommGroup N] [Module R N]
    [IsSimpleModule R M] [IsSimpleModule R N] (f : M →ₗ[R] N) (h : f ≠ 0) :
    Function.Bijective f := by
  sorry
```
:::
