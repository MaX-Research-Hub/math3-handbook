---
title: Esercizi
source: content/A2-advanced-linear-algebra/02-quotients/exercises.md
source_hash: "e7829af2"
translator: agent
reviewed_by: ""
---

::: exercise exr:quo-cosets-r3 {level=1}
In $\mathbb{R}^3$ sia $W$ il sottospazio generato da $(1, 0, -1)$.

1. È vero che $(1, 2, 3) + W = (3, 2, 1) + W$?
2. È vero che $(1, 1, 1) + W = (0, 1, 0) + W$?
3. Descrivi la classe laterale $(0, 1, 0) + W$ come insieme di punti e stabilisci se è un sottospazio.
:::

::: exercise exr:quo-equal-cosets {level=1}
Sia $W$ un sottospazio di $V$ e siano $u$, $v$ vettori di $V$.

1. Dimostra che $u + W = v + W$ esattamente quando $u \in v + W$.
2. Dimostra che se le classi laterali $u + W$ e $v + W$ hanno un vettore in comune, allora sono uguali.
3. Dimostra che $v + W$ è un sottospazio di $V$ solo quando $v$ appartiene a $W$.
:::

::: exercise exr:quo-basis-r3 {level=1}
In $\mathbb{R}^3$ sia $W$ il sottospazio generato da $(1, 1, 0)$ e $(0, 1, 1)$.

1. Porta i due vettori in forma a scala ridotta e trova le colonne pivot.
2. Usa l'@alg:quo-normal-form per trovare la forma normale di $(1, 2, 3)$.
3. Dai una base di $\mathbb{R}^3/W$ e le coordinate di $(1, 2, 3) + W$ rispetto a tale base.
:::

::: exercise exr:quo-affine {level=1}
1. Dimostra che le soluzioni di $x + 2y + z = 4$ in $\mathbb{R}^3$ formano una classe laterale $v + W$. Dai $W$ e un $v$.
2. Sia $A$ una matrice $m \times n$ e $b$ un vettore tale che $Ax = b$ sia risolvibile. Dimostra che l'insieme delle soluzioni è una classe laterale di $\ker A$ e che due termini noti $b$ danno la stessa classe laterale solo quando sono uguali.
:::

::: exercise exr:quo-polynomials-mod-p {level=2}
1. In $\mathbb{Q}[x]/(x^3 - 2)$, scrivi $x^4 + x^3 + 1 + (x^3 - 2)$ nella base della @prop:quo-polys-mod-p.
2. Su $\mathbb{F}_5$ sia $p = x^2 + 2x + 3$. Trova il resto di $x^3$ modulo $p$.
3. Quanti elementi ha $\mathbb{F}_5[x]/(p)$?
:::

::: exercise exr:quo-induced-maps {level=2}
Sia $T \colon V \to V$ un'applicazione lineare e sia $W$ un sottospazio tale che $T(W) \subseteq W$.

1. Dimostra che $\bar{T}(v + W) = T(v) + W$ è un'applicazione lineare ben definita su $V/W$. (Applica il @thm:quo-universal a $q \circ T$.)
2. Sia $T(x, y, z) = (x + y, y, 2z)$ su $\mathbb{R}^3$ e sia $W$ il sottospazio generato da $e_1$. Verifica che $T(W) \subseteq W$ e trova la matrice di $\bar{T}$ nella base $e_2 + W$, $e_3 + W$.
3. Dimostra che la condizione $T(W) \subseteq W$ è necessaria, con $T(x, y) = (y, x)$ su $\mathbb{R}^2$ e $W$ il sottospazio generato da $e_1$.
:::

::: exercise exr:quo-hamming {level=2}
Sia $H$ la matrice $3 \times 7$ su $\mathbb{F}_2$ la cui colonna $j$ contiene le cifre binarie di $j$, e sia $C = \ker H$ il codice di Hamming.

1. Mostra che $H$ ha rango 3, e trova $\dim C$ e il numero di parole di codice.
2. Spiega con il @thm:quo-first-isomorphism perché due vettori appartengono alla stessa classe laterale di $C$ esattamente quando $H$ assegna loro lo stesso valore, la sindrome.
3. Mostra che ciascuna delle 8 classi laterali di $C$ contiene esattamente un vettore con al massimo una componente uguale a 1.
4. Una parola di codice viene trasmessa e una componente si inverte. Spiega come la sindrome individua la componente invertita.
:::

::: exercise exr:quo-second-iso-example {level=2}
In $\mathbb{R}^4$ sia $U$ il sottospazio generato da $e_1, e_2, e_3$ e $W$ il sottospazio generato da $e_3, e_4$.

1. Trova $U \cap W$ e $U + W$.
2. Dai basi di $U/(U \cap W)$ e $(U + W)/W$, e l'isomorfismo del @thm:quo-second-isomorphism su di esse.
:::

::: exercise exr:quo-universal-unique {level=3}
Sia $W$ un sottospazio di $V$. Sia $Q$ uno spazio con un'applicazione lineare $p \colon V \to Q$ che è nulla su $W$. Supponiamo che ogni applicazione lineare $T$ nulla su $W$ sia della forma $S \circ p$ per un'unica $S$ lineare su $Q$. Dimostra che esiste un unico isomorfismo $\varphi \colon V/W \to Q$ tale che $\varphi \circ q = p$. Quindi la proprietà universale determina $V/W$ a meno di isomorfismo.
:::

::: exercise exr:quo-alternating-proof {level=3}
Sia $0 \to V_1 \xrightarrow{f_1} V_2 \xrightarrow{f_2} \cdots \xrightarrow{f_{n-1}} V_n \to 0$ una successione esatta, con tutti i $V_i$ a dimensione finita. Dimostra che $\sum_{i=1}^n (-1)^i \dim V_i = 0$. (Spezza la successione in successioni esatte brevi $0 \to \ker f_i \to V_i \to \operatorname{im} f_i \to 0$.)
:::

::: exercise exr:quo-continuous-mod-zero {level=3}
Sia $V$ lo spazio delle funzioni reali continue su $[0, 1]$.

1. Sia $W_1$ l'insieme delle $f$ con $f(0) = f(1) = 0$. Trova $\operatorname{codim} W_1$.
2. Sia $W_2$ l'insieme delle $f$ nulle su $[0, \tfrac12]$. Dimostra che $V/W_2$ è isomorfo allo spazio delle funzioni continue su $[0, \tfrac12]$ e quindi è a dimensione infinita.
:::

::: exercise exr:quo-sequences-mod-finite {level=3}
Sia $V = F^{\mathbb{N}}$ lo spazio di tutte le successioni su $F$ e sia $W$ il sottospazio delle successioni con solo un numero finito di termini non nulli. Per ogni primo $\ell$, sia $a_\ell$ la successione con $1$ nelle posizioni che sono multipli di $\ell$ e $0$ altrove. Dimostra che le classi laterali $a_\ell + W$ sono linearmente indipendenti in $V/W$, e quindi che $V/W$ è a dimensione infinita.
:::

::: exercise exr:quo-correspondence-count {level=3}
Sia $U$ un sottospazio di dimensione $k$ di $\mathbb{F}_q^n$. Usa il @thm:quo-correspondence per dimostrare che il numero di sottospazi di dimensione $m$ che contengono $U$ è pari al numero di sottospazi di dimensione $m - k$ in $\mathbb{F}_q^{n-k}$. Trova il numero per $q = 2$, $n = 4$, $k = 1$ e $m = 2$, con la @prop:fld-count-subspaces.
:::

::: exercise exr:quo-cardinal-dimension {level=4 source=roman2008}
Sia $W$ un sottospazio di uno spazio vettoriale qualsiasi $V$.

1. Dimostra che $\dim V = \dim W + \dim V/W$ come cardinali.
2. Deduci che un sottospazio di codimensione finita in uno spazio a dimensione infinita ha la stessa dimensione dello spazio.
3. Dai un sottospazio $W$ di $\mathbb{R}[x]$ tale che $\dim W = \dim V/W$.
:::

::: exercise exr:quo-modules {level=4 source=noether1927}
Un modulo su un anello commutativo $R$ soddisfa le regole di uno spazio vettoriale, con scalari in $R$, che può non avere elementi invertibili. Un esempio è un gruppo abeliano, con $R = \mathbb{Z}$. Riprendi le dimostrazioni di questo capitolo per i moduli. Dimostra che le classi laterali, il quoziente, il @thm:quo-universal e i tre teoremi di isomorfismo valgono anche per i moduli. Dimostra che il @thm:quo-dimension e la @prop:quo-split non valgono, con il modulo $\mathbb{Z}$ e il suo sottomodulo $2\mathbb{Z}$.
:::

::: exercise exr:quo-normal-form-compute {level=2 compute=true}
In $\mathbb{F}_5^4$ sia $W$ il sottospazio generato da $(1, 2, 3, 4)$ e $(0, 1, 1, 1)$. Usa `examples/A2/quotient` o un tuo programma per ordinare i 625 vettori di $\mathbb{F}_5^4$ secondo le loro forme normali. Conta le classi laterali e quanti vettori contiene ciascuna, e verifica che il conteggio sia coerente con il @thm:quo-dimension.
:::

::: exercise exr:quo-lean-first-iso {level=2 lean=true}
In Lean con Mathlib, `f.quotKerEquivRange` è l'isomorfismo del @thm:quo-first-isomorphism per un'applicazione lineare `f`, e `Submodule.finrank_quotient_add_finrank` è la formula @eq:quo-dimension. Usa questi fatti per enunciare e dimostrare quanto segue, per un campo `K` e spazi `V`, `W` su di esso.

1. `V ⧸ LinearMap.ker f` è isomorfo a `LinearMap.range f`.
2. L'isomorfismo manda la classe di `v` in `f v`.
3. Se `V` è a dimensione finita e `U` è un sottospazio, allora `finrank K (V ⧸ U) + finrank K U = finrank K V`.
:::

::: lean exr:quo-lean-first-iso
:::
