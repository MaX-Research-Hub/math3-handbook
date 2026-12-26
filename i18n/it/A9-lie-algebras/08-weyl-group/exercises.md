---
title: Esercizi
source: content/A9-lie-algebras/08-weyl-group/exercises.md
source_hash: "89757bdc"
translator: agent
reviewed_by: ""
---

Se un esercizio non dice altro, $\Phi$ è un sistema di radici in $E$ con base $\alpha_1, \dots, \alpha_\ell$ e gruppo di Weyl $W$.

::: exercise exr:wgrp-a2-elements {level=1}
Per ciascuna delle sei permutazioni $w \in W(A_2)$ scrivi l'elenco $w(1)w(2)w(3)$, le radici $w\alpha_1$ e $w\alpha_2$, e la lunghezza $\ell(w)$ contando le inversioni. Confronta con la @fig:wgrp-cayley-a2.
:::

::: exercise exr:wgrp-b2-lengths {level=1}
Scrivi gli otto elementi di $W(B_2)$ come permutazioni segnate $(v_1, v_2) \mapsto \dots$ e come parole minime. Trova la lunghezza di ciascuno come numero delle radici $\varepsilon_1 - \varepsilon_2$, $\varepsilon_2$, $\varepsilon_1$, $\varepsilon_1 + \varepsilon_2$ che esso rende negative.
:::

::: exercise exr:wgrp-minus-one {level=1}
1. Dimostra con le coordinate che $s_1s_2s_1s_2 = -1$ in $W(B_2)$.
2. Dimostra con le permutazioni che $-1 \notin W(A_2)$.
3. Dimostra che $\ell(-w) = N - \ell(w)$ per ogni $w \in W$ se $-1 \in W$.
:::

::: exercise exr:wgrp-reading {level=1}
Sia $\Phi = A_2$. Quali specchi attraversa la galleria della parola $(1, 2)$, e in quale ordine? Quali specchi attraversa la galleria di $(2, 1)$? Trova la fine di entrambe le gallerie nella @fig:wgrp-opening.
:::

::: exercise exr:wgrp-finite {level=2}
Questa è una seconda dimostrazione della @prop:wgrp-finite. Sia $w \in W$.

1. Dimostra che la matrice di $w$ nella base $\Delta$ ha elementi interi, e che ogni colonna appartiene a una radice. Concludi che $\lvert W\rvert \leq \lvert\Phi\rvert^\ell$.
2. Dimostra il punto 3 senza la formula per $s_\alpha$: trova i vettori che $ws_\alpha w^{-1}$ fissa, e l'immagine di $w\alpha$.
:::

::: exercise exr:wgrp-simple-permutes {level=2}
Dimostra il @lem:wgrp-simple-permutes con le camere. Dimostra che esiste $\gamma \in C$ con $(\gamma, \beta) > \langle\gamma, \alpha_i\rangle\,\lvert(\alpha_i, \beta)\rvert$ per ogni radice positiva $\beta \neq \alpha_i$. Trova i segni di $(s_i\gamma, \beta)$ per $\beta \in \Phi^+$.
:::

::: exercise exr:wgrp-length-inversions {level=2}
Questa è una dimostrazione di $\ell(w) = n(w)$ senza il @lem:wgrp-deletion. Sia $(i_1, \dots, i_k)$ una parola minima di $w$, e $\gamma_a = s_{i_k}\cdots s_{i_{a+1}}(\alpha_{i_a})$.

1. Dimostra che $ws_{\gamma_a}$ è il prodotto della parola senza la sua lettera $i_a$.
2. Dimostra che $\gamma_a \neq \pm\gamma_b$ per $a \neq b$.
3. Sia $\beta \in \Phi^+$. Segui $\beta$ attraverso la parola. Dimostra che il segno cambia al passo $a$ esattamente quando $\beta = \pm\gamma_a$. Concludi che $n(w) = k$.
:::

::: exercise exr:wgrp-longest {level=2}
Dimostra la @prop:wgrp-longest senza il @thm:wgrp-regular. Parti da un elemento di lunghezza massima, e usa il punto 2 della @prop:wgrp-length-inversions.
:::

::: exercise exr:wgrp-dn {level=2}
Dimostra il punto 3 della @prop:wgrp-classical. Sia $H$ l'insieme delle permutazioni segnate di $\mathbb{R}^n$ con un numero pari di cambi di segno, $n \geq 2$.

1. Dimostra che $H$ è un sottogruppo di $W(B_n)$ con $2^{n-1}n!$ elementi.
2. Dimostra che $W(D_n) \subseteq H$.
3. Dimostra che $H \subseteq W(D_n)$.
:::

::: exercise exr:wgrp-b3-orbits {level=2}
Per $v = (1, 0, 0)$, $(1, 1, 0)$, $(1, 1, 1)$, $(2, 1, 0)$ e $(3, 2, 1)$ trova le riflessioni semplici di $B_3$ che fissano $v$, l'ordine dello stabilizzatore, e la dimensione dell'orbita. Descrivi le prime tre orbite con un cubo.
:::

::: exercise exr:wgrp-compute {level=2 compute=true}
1. Calcola l'ordine di $W(E_7)$ con l'@alg:wgrp-order.
2. Mostra con il programma che $W(E_8)$ ha un'orbita di $240$ punti sulle radici, e che una di queste radici è il vettore con $\langle v, \alpha_8\rangle = 1$ e $\langle v, \alpha_j\rangle = 0$ per $j < 8$.
3. Concludi che $\lvert W(E_8)\rvert = 240 \cdot 2903040$, e calcola questo numero.
:::

::: exercise exr:wgrp-lean {level=2 lean=true}
Dimostra in Lean che la riflessione in una radice appartiene al gruppo di Weyl di un accoppiamento di radici. Usa `RootPairing.reflection_mem_weylGroup`.

```lean
import Mathlib

example (ι R M N : Type*) [CommRing R] [AddCommGroup M] [Module R M]
    [AddCommGroup N] [Module R N] (P : RootPairing ι R M N) (i : ι) :
    RootPairing.Equiv.reflection P i ∈ P.weylGroup := by
  sorry
```
:::

::: exercise exr:wgrp-generated {level=3}
Questa è una dimostrazione del @thm:wgrp-generated senza la @prop:rsys-add-simple. Sia $W'$ il gruppo generato da $s_1, \dots, s_\ell$, e sia $\beta \in \Phi$.

1. Dimostra che per ogni $\gamma'$ regolare esiste $w \in W'$ con $w\gamma' \in C$.
2. Dimostra che esiste un $\gamma'$ regolare con $0 < (\gamma', \beta) < \lvert(\gamma', \delta)\rvert$ per ogni radice $\delta \neq \pm\beta$.
3. Prendi $w \in W'$ con $w\gamma' \in C$ e dimostra che $w\beta \in \Delta$. Concludi che $W' = W$.
:::

::: exercise exr:wgrp-regular {level=3}
Questa è una seconda dimostrazione del @thm:wgrp-regular.

1. Sia $\gamma \in C$, e sia $C'$ una camera. Dimostra che esiste $\gamma' \in C'$ tale che nessun punto del segmento da $\gamma$ a $\gamma'$ giaccia su due specchi diversi.
2. Segui il segmento e dimostra che $C' = wC$ per un prodotto $w$ di riflessioni.
3. Dimostra che $wC = C$ solo per $w = e$ con la proprietà di scambio, e senza i numeri $n(w)$.
:::

::: exercise exr:wgrp-presentation {level=3}
Questa è una seconda dimostrazione del passo 1 del @thm:wgrp-presentation. Siano $a$ e $b$ parole minime di $w$ con ultime lettere $i \neq j$. Sia $m = m_{ij}$, sia $W_{ij}$ il sottogruppo generato da $s_i$ e $s_j$, e sia $u$ un elemento di lunghezza minima in $wW_{ij}$, con $w = uv$.

1. Dimostra che $u$ manda ogni radice positiva nel sottospazio generato da $\alpha_i$ e $\alpha_j$ in una radice positiva. Dimostra che $v$ manda tutte queste radici in radici negative.
2. Dimostra che $\ell(w) = \ell(u) + m$, e trova due parole minime di $w$ che terminano con $i$ e con $j$ e hanno lo stesso $X$.
3. Completa il passo 1 per induzione su $\ell(w)$.
:::

::: exercise exr:wgrp-a3-counts {level=3}
Dimostra che $\sum_{w \in W(A_n)} t^{\ell(w)} = \prod_{k=1}^n (1 + t + \dots + t^k)$. Per $n = 3$ trova i coefficienti. Costruisci un elenco di $n + 1$ numeri a partire da un elenco di $n$ numeri inserendo il più grande.
:::

::: exercise exr:wgrp-reflection-groups {level=4 source=coxeter1934}
Sia $G \neq \{e\}$ un gruppo finito di applicazioni ortogonali di $E$ generato da riflessioni in iperpiani per $0$. Siano $u_1, \dots, u_\ell$ una base di $E$, e supponi che $G$ mandi $L = \mathbb{Z}u_1 + \dots + \mathbb{Z}u_\ell$ in sé.

1. Per ogni riflessione $s \in G$ dimostra che $L$ contiene un vettore non nullo ortogonale allo specchio di $s$. Siano $\pm\alpha_s$ i più corti.
2. Dimostra che i vettori $\pm\alpha_s$ formano un sistema di radici nel sottospazio che generano, e che $G$ è il suo gruppo di Weyl, esteso con l'identità sui vettori ortogonali a questo sottospazio. Mostra inoltre che ogni gruppo di Weyl manda in sé un insieme $L$ di questo tipo.
3. Il gruppo di simmetria dell'icosaedro regolare è finito ed è generato da riflessioni, e contiene una rotazione di $72^\circ$. Dimostra che non è il gruppo di Weyl di un sistema di radici in $\mathbb{R}^3$.
:::

::: exercise exr:wgrp-e8-eigenvalues {level=4 source=humphreys1990}
Numera le radici semplici di $E_8$ come nella Sezione 8.8. Allora $(\alpha_i, \alpha_i) = 2$, e $(\alpha_i, \alpha_j) = -1$ per le coppie $13$, $34$, $45$, $56$, $67$, $78$ e $24$, e $0$ per le altre coppie. Sia $c = s_1s_2\cdots s_8$.

1. Sia $U$ la matrice triangolare superiore con $1$ sulla diagonale e $(\alpha_i, \alpha_j)$ nella posizione $(i, j)$ per $i < j$. Dimostra che la matrice di $c$ nella base $\Delta$ è $-U^{-1}U^{\mathsf{T}}$. Quindi il suo polinomio caratteristico è $p(x) = \det(xU + U^{\mathsf{T}})$.
2. Dimostra che $p(x) = x^8 + x^7 - x^5 - x^4 - x^3 + x + 1$.
3. Dimostra che $p(x)(x^5 + 1)(x^3 + 1) = (x^{15} + 1)(x + 1)$. Trova gli autovalori di $c$ e il suo ordine.
:::
