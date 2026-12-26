---
title: Prodotti tensoriali
source: content/A9-lie-algebras/02-sl2-representations/06-sltw-tensor.md
source_hash: "4c6789e0"
translator: agent
reviewed_by: ""
---

## I pesi di un prodotto tensoriale

Per la @prop:lalg-new-modules il [[tensor-product|prodotto tensoriale]] di due moduli è un modulo, con $z(v \otimes w) = zv \otimes w + v \otimes zw$ per $z \in \mathfrak{sl}_2$. Se $hv = \lambda v$ e $hw = \mu w$, allora
$$ h(v \otimes w) = (\lambda + \mu)\, v \otimes w . $$ {#eq:sltw-tensor-weight}
Quindi i pesi si sommano. In $V(m) \otimes V(n)$ siano $v_0, \dots, v_m$ e $w_0, \dots, w_n$ le basi standard. I vettori $v_i \otimes w_j$ formano una base di vettori di peso, e il peso di $v_i \otimes w_j$ è $m - 2i + n - 2j$. Su una griglia con $i$ in verticale e $j$ in orizzontale, il peso è costante lungo le linee dove $i + j$ è costante (@fig:sltw-tensor-grid).

::: figure fig:sltw-tensor-grid {fig=a9-sltw-tensor-grid width=0.85}
I pesi di $V(3) \otimes V(2)$. La casella nella riga $i$ e colonna $j$ contiene il peso $5 - 2(i + j)$ di $v_i \otimes w_j$. Le linee uniscono le caselle di peso uguale. I pesi $5, 3, 1, -1, -3, -5$ hanno le molteplicità $1, 2, 3, 3, 2, 1$, come mostrano i punti.
:::

Per la @prop:sltw-complete-reducibility, dimostrata nella Sezione 2.7 senza questa sezione, il modulo è una somma diretta di moduli irriducibili. Dalla figura e dall'@eq:sltw-multiplicity possiamo leggere $a_5 = 1$, $a_3 = 2 - 1 = 1$ e $a_1 = 3 - 2 = 1$. Quindi $V(3) \otimes V(2) = V(5) \oplus V(3) \oplus V(1)$, con le dimensioni $12 = 6 + 4 + 2$. Scriviamo $=$ per un isomorfismo di moduli qui, come è usuale in formule di questo tipo.

::: theorem thm:sltw-clebsch-gordan (Formula di Clebsch-Gordan) {lean="none: needs tensor products of the modules V(m) and complete reducibility, which Mathlib does not have for sl2"}
Siano $m \ge n \ge 0$ interi. Come moduli su $\mathfrak{sl}_2(\mathbb{C})$,
$$ V(m) \otimes V(n) \cong V(m + n) \oplus V(m + n - 2) \oplus \dots \oplus V(m - n) . $$ {#eq:sltw-clebsch-gordan}
Ci sono $n + 1$ addendi, un $V(k)$ per ogni $k = m + n - 2s$ con $0 \le s \le n$.
:::

Questa è la **formula di Clebsch-Gordan**. Poiché $V(m) \otimes V(n) \cong V(n) \otimes V(m)$ tramite $v \otimes w \mapsto w \otimes v$, per $m < n$ l'ultimo addendo è $V(n - m)$. Quindi in generale è $V(\lvert m - n \rvert)$.

::: proof
Per la @prop:sltw-complete-reducibility, che la Sezione 2.7 dimostra senza questa sezione, il modulo è una somma diretta di moduli irriducibili. Quindi basta trovare le sue molteplicità. Tutti i pesi hanno la forma $m + n - 2s$ con $0 \le s \le m + n$, e la molteplicità di questo peso è il numero di coppie $(i, j)$ con $i + j = s$, $0 \le i \le m$ e $0 \le j \le n$.

Sia $0 \le 2s \le m + n$. Se $s \le n$, allora anche $s \le m$, e $j$ può assumere ciascuno dei valori $0, \dots, s$. Questo dà $s + 1$ coppie. Se $n < s$, allora $s \le (m + n)/2 \le m$, e $j$ può assumere ciascuno dei valori $0, \dots, n$. Questo dà $n + 1$ coppie.

Poniamo $k = m + n - 2s \ge 0$. Per l'@eq:sltw-multiplicity il numero di addendi $V(k)$ è la molteplicità per $s$ meno la molteplicità per $s - 1$. È $(s + 1) - s = 1$ per $0 \le s \le n$, e $(n + 1) - (n + 1) = 0$ per $s > n$. I valori $s = 0, \dots, n$ danno $k = m + n, m + n - 2, \dots, m - n$.
:::

Gli uncini nella @fig:sltw-clebsch-gordan dimostrano di nuovo il conteggio con un'immagine: l'uncino esterno corre lungo la prima riga e giù per l'ultima colonna. Ha $m + n + 1$ caselle, e ciò che resta è la griglia per $V(m - 1) \otimes V(n - 1)$. Ma un uncino non deve per forza generare un sottomodulo. Per esempio $f(v_0 \otimes w_0) = v_1 \otimes w_0 + v_0 \otimes w_1$ non sta nel sottospazio generato dalla prima riga e dall'ultima colonna. L'@exr:sltw-clebsch-gordan-vectors trova vettori che generano gli addendi.

::: figure fig:sltw-clebsch-gordan {fig=a9-sltw-clebsch-gordan width=0.9}
La griglia della @fig:sltw-tensor-grid tagliata in uncini. L'uncino esterno passa per i pesi $5, 3, 1, -1, -3, -5$ di $V(5)$, il successivo per $3, 1, -1, -3$, e l'ultimo per $1, -1$. A destra ogni uncino è una stringa.
:::

::: example ex:sltw-small-tensors (Piccoli prodotti tensoriali)
La formula dà $V(1) \otimes V(1) = V(2) \oplus V(0)$, con le dimensioni $4 = 3 + 1$. Per l'@ex:sltw-primitive-adjoint i vettori primitivi sono $x \otimes x$ e $x \otimes y - y \otimes x$. L'addendo $V(2)$ ha la base $x \otimes x$, $x \otimes y + y \otimes x$, $y \otimes y$, i tensori simmetrici. L'addendo $V(0)$ è generato dal tensore antisimmetrico.

Per tre fattori applichiamo la formula due volte. Poiché $V(2) \otimes V(2) = V(4) \oplus V(2) \oplus V(0)$,
$$ \begin{aligned} V(2) \otimes V(2) \otimes V(1) &= (V(4) \otimes V(1)) \oplus (V(2) \otimes V(1)) \oplus (V(0) \otimes V(1)) \\ &= V(5) \oplus V(3) \oplus V(3) \oplus V(1) \oplus V(1) . \end{aligned} $$
La dimensione è $3 \cdot 3 \cdot 2 = 18 = 6 + 4 + 4 + 2 + 2$.
:::

## Potenze simmetriche

Sia $V$ un modulo su $\mathfrak{sl}_2$ e sia $k \ge 0$. Sulla [[symmetric-power|potenza simmetrica]] $S^kV$ della @def:wedge-symmetric-power poniamo
$$ z(u_1 u_2 \cdots u_k) = \sum_{i=1}^{k} u_1 \cdots (zu_i) \cdots u_k \qquad (z \in \mathfrak{sl}_2,\ u_i \in V) . $$ {#eq:sltw-symmetric-action}
Il secondo membro è lineare in ogni $u_i$ e non cambia quando si permutano gli $u_i$, quindi definisce un operatore lineare su $S^kV$. In $z(z'(u_1 \cdots u_k))$ i termini in cui $z$ e $z'$ agiscono su fattori diversi sono simmetrici in $z$ e $z'$, quindi si cancellano in $zz' - z'z$. I termini in cui entrambi agiscono su $u_i$ danno $[z, z']u_i$. Quindi $S^kV$ è un modulo. La stessa regola con $u_1 \wedge \dots \wedge u_k$ è $0$ quando due fattori sono uguali, poiché $zu \wedge u + u \wedge zu = 0$, e rende la [[exterior-power|potenza esterna]] $\Lambda^kV$ un modulo.

::: proposition prop:sltw-symmetric-powers (Potenze simmetriche di $V(1)$) {lean="none: needs symmetric powers as modules of sl2 and the classification of its modules; Mathlib has neither"}
Per ogni $k \ge 0$, $S^kV(1) \cong V(k)$ come moduli su $\mathfrak{sl}_2(\mathbb{C})$.
:::

::: proof
$V(1)$ ha la base $x, y$ con l'azione dell'@eq:sltw-on-xy. Per il @thm:wedge-symmetric-basis, $S^kV(1)$ è isomorfo allo spazio dei polinomi omogenei di grado $k$ in $x$ e $y$, dove il prodotto $u_1 \cdots u_k$ va nel prodotto dei polinomi. Con questo isomorfismo l'@eq:sltw-symmetric-action è la regola del prodotto. Quindi $e$, $h$ e $f$ agiscono come le derivazioni con i valori dell'@eq:sltw-on-xy su $x$ e $y$. Questi sono gli operatori dell'@eq:sltw-operators, e lo spazio con questi operatori è $V(k)$ per la @def:sltw-irreducible-module.
:::

Una potenza simmetrica di un altro modulo può non essere irriducibile: $S^2V(2) = V(4) \oplus V(0)$, per l'@exr:sltw-square-of-v2.

::: check chk:sltw-tensor
1. Scomponi $V(4) \otimes V(1)$ e verifica la dimensione.
2. Quanti addendi ha $V(7) \otimes V(3)$, e quale è il più piccolo?
3. Quali $V(k)$ compaiono in $V(1) \otimes V(1) \otimes V(1)$, e quante volte ciascuno?
:::
