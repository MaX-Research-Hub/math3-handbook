---
title: Gli ordinali come tipi d'ordine
source: content/F3-set-theory/03-well-orders-ordinals/05-wo-order-types.md
source_hash: "4dfdad41"
translator: agent
reviewed_by: ""
---

Gli ordinali formano una retta, e ogni ordinale è un buon ordinamento. Questa sezione mostra che la retta ha posto per ogni buon ordinamento: ogni insieme ben ordinato ha la forma di esattamente un ordinale. La dimostrazione è il primo punto del libro in cui l'assioma di rimpiazzamento lavora davvero.

## Ogni buon ordinamento ha un ordinale

::: theorem thm:wo-ordinal-type (Ogni buon ordinamento è isomorfo a un ordinale)
Ogni insieme ben ordinato $(W, <)$ è isomorfo a esattamente un ordinale. L'isomorfismo è unico e manda ogni $a \in W$ nell'ordinale isomorfo a $W_a$.
:::

::: proof
Unicità: se $W \cong \alpha$ e $W \cong \beta$, allora $\alpha \cong \beta$, quindi $\alpha = \beta$ per la @prop:wo-ordinal-elements. L'isomorfismo è unico per la @prop:wo-iso-unique.

Esistenza. Sia $D$ l'insieme degli $a \in W$ tali che $W_a$ è isomorfo a un ordinale. Per $a \in D$ quest'ordinale è unico; chiamiamolo $F(a)$. La formula «$\gamma$ è un ordinale e $W_a \cong \gamma$» definisce $F$ su $D$, quindi per rimpiazzamento (@def:zfc-replacement) l'immagine
$$ \alpha = \{F(a) : a \in D\} $$
è un insieme. Mostriamo che $D = W$, che $\alpha$ è un ordinale e che $F$ è un isomorfismo di $W$ su $\alpha$.

*$F$ è crescente e $D$ è un segmento iniziale.* Sia $a \in D$, con $g : W_a \to F(a)$ un isomorfismo, e sia $b < a$. Allora $g$ manda $W_b$, un segmento di $W_a$, sul segmento di $F(a)$ sotto $g(b)$, che è l'ordinale $g(b)$ per la @prop:wo-ordinal-elements. Quindi $b \in D$ e $F(b) = g(b) \in F(a)$.

*$\alpha$ è un ordinale.* I suoi elementi sono ordinali. È transitivo: se $\delta \in F(a)$, allora $\delta = g(b)$ per un certo $b < a$, con $g$ come sopra, e $g(b) = F(b) \in \alpha$. Per la @prop:wo-sup, $\alpha$ è un ordinale.

*$D = W$.* Ora $F$ è un'applicazione crescente di $D$ su $\alpha$, quindi un isomorfismo. Se $D \ne W$, allora $D = W_c$ per un certo $c \in W$ per la @prop:wo-segments-are-wa. Allora $W_c \cong \alpha$, quindi $c \in D = W_c$, il che è falso. Quindi $D = W$ e $W \cong \alpha$.
:::

::: lean thm:wo-ordinal-type
:::

La dimostrazione segue quella del @thm:wo-comparison, con la classe di tutti gli ordinali al posto di $B$. La classe non è un insieme, quindi l'accoppiamento non si può ricavare da un prodotto per separazione. Il rimpiazzamento fa il lavoro: raccoglie i valori $F(a)$, uno per ogni $a$, in un insieme.

Il rimpiazzamento non si può eliminare qui. Il Capitolo 10 costruisce un modello degli altri assiomi in cui esiste il buon ordinamento $\{0, 1\} \times \omega$ dell'@ex:wo-first-examples e nessun ordinale gli è isomorfo. Quel modello è lo stadio $V_{\omega + \omega}$ della gerarchia cumulativa.

## Il tipo d'ordine

::: definition def:wo-order-type (Tipo d'ordine)
Il **tipo d'ordine** di un insieme ben ordinato $W$ è l'unico ordinale isomorfo a $W$. Lo scriviamo $\operatorname{type}(W)$.
:::

::: lean def:wo-order-type
:::

Il teorema dà subito due fatti. Primo, due buoni ordinamenti sono isomorfi esattamente quando hanno lo stesso tipo d'ordine. Quindi il tipo d'ordine fa per i buoni ordinamenti quello che fa il numero di elementi per gli insiemi finiti. Secondo, l'isomorfismo di $W$ sul suo tipo manda $a$ in $\operatorname{type}(W_a)$. Quindi per $a, b \in W$,
$$ a < b \iff \operatorname{type}(W_a) < \operatorname{type}(W_b) . $$ {#eq:wo-typein}
L'ordinale $\operatorname{type}(W_a)$ è la posizione di $a$ in $W$, contata da 0. Per un buon ordinamento finito questa è la posizione di $a$ nell'elenco dell'@alg:wo-check.

::: example ex:wo-order-types (Tipi d'ordine)
1. Un ordine lineare di $n$ elementi ha tipo $n$, per l'@ex:wo-isomorphisms.
2. $\operatorname{type}(\mathbb{N}) = \omega$, e $\operatorname{type}(\mathbb{N} \cup \{\infty\}) = \omega + 1 = \omega \cup \{\omega\}$.
3. Il tipo di $\{0, 1\} \times \mathbb{N}$ nell'ordine lessicografico è l'ordinale
$$ \omega \cdot 2 = \{0, 1, 2, \dots, \omega, \omega + 1, \omega + 2, \dots\} , $$
dove $\omega + n$ è l'$n$-esimo ordinale dopo $\omega$, e $\omega + 0 = \omega$. Il punto $(0, n)$ va in $n$ e il punto $(1, n)$ va in $\omega + n$.
4. Il tipo di $\mathbb{N} \times \mathbb{N}$ nell'ordine lessicografico si chiama $\omega^2$. Il punto $(m, n)$ va nell'ordinale $\omega \cdot m + n$, che ha $m$ copie di $\omega$ e poi $n$ punti sotto.
:::

I nomi $\omega + 1$, $\omega \cdot 2$ e $\omega^2$ suggeriscono un'aritmetica degli ordinali. Il Capitolo 5 la definisce, con somma, prodotto e potenza di due ordinali qualsiasi, e i nomi qui sopra diventano lì vere equazioni. In questo capitolo sono solo nomi per i tipi degli ordini della @fig:wo-opening.

::: pitfall
Il tipo d'ordine dipende dall'ordine, non solo dall'insieme. L'insieme $\mathbb{N}$ con l'ordine usuale ha tipo $\omega$. Con l'ordine $1 < 2 < 3 < \dots < 0$, che sposta 0 in fondo, ha tipo $\omega + 1$. Con l'ordine che mette prima i numeri pari e poi i numeri dispari, ha tipo $\omega \cdot 2$. Tutti e tre gli insiemi hanno lo stesso numero di elementi.
:::

## Confronto, ancora

Con i tipi d'ordine, il @thm:wo-comparison dice: per due buoni ordinamenti $A$ e $B$, $\operatorname{type}(A) < \operatorname{type}(B)$, oppure i tipi sono uguali, oppure $\operatorname{type}(A) > \operatorname{type}(B)$. Il primo caso è il caso $A \cong B_b$, e allora $b$ è l'elemento di $B$ la cui posizione è $\operatorname{type}(A)$. Gli ordinali sono le posizioni su una retta, e ogni buon ordinamento è un tratto iniziale di quella retta.

La libreria di Lean assume questo punto di vista fin dall'inizio. Definisce un ordinale come un buon ordinamento a meno di isomorfismo e dimostra il teorema di confronto nella forma «gli ordinali sono linearmente ordinati». La @sec:wo-lean riporta gli enunciati.

::: check chk:wo-order-types
1. Indica il tipo d'ordine di ciascun insieme, con l'ordine usuale di $\mathbb{Q}$: $\{0, 1, 2, 3\}$, $\{1 - 2^{-n} : n \in \mathbb{N}\} \cup \{1\}$, $\{-n : n \in \mathbb{N}\}$.
2. In $\{0, 1\} \times \mathbb{N}$, qual è il tipo d'ordine del segmento sotto $(1, 3)$?
3. Perché la dimostrazione del @thm:wo-ordinal-type ha bisogno del rimpiazzamento e non solo della separazione?
:::
