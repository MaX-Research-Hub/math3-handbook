---
title: Rappresentazioni reali e quaternioniche
source: content/G12-lie-groups/06-representations-su2/08-sutw-types.md
source_hash: "492c3cc4"
translator: agent
reviewed_by: ""
---

Le rotazioni di $\mathbb{R}^3$ sono matrici reali. Possiamo scegliere una base di $\mathbb{C}^2$ in cui tutti gli elementi di $SU(2)$ siano anch'essi matrici reali? No: un gruppo compatto di matrici reali $2 \times 2$ è coniugato in $O(2)$, che ha dimensione $1$, mentre $SU(2)$ ha dimensione $3$. Per altre rappresentazioni usiamo forme bilineari.

::: definition def:sutw-type (Tipo)
Sia $V$ una rappresentazione complessa irriducibile di un gruppo $G$ di dimensione finita. Il **tipo di una rappresentazione auto-duale** $V$ è

- *reale*, se esiste una forma bilineare simmetrica invariante $b \ne 0$ su $V$;
- *quaternionica*, se esiste una forma bilineare alternante invariante $b \ne 0$ su $V$.

Se non esiste alcuna forma bilineare invariante $b \ne 0$, allora $V$ non è auto-duale e ha tipo *complesso*.
:::

::: lean def:sutw-type
:::

Qui $b$ è invariante se $b(gv, gw) = b(v, w)$. Una forma $b$ invariante equivale a un'applicazione $G$-equivariante $V \to V^*$, $v \mapsto b(v, \cdot)$. Anche il duale $V^*$ è irriducibile. Per la @prop:sutw-schur un'applicazione $b \ne 0$ è biiettiva, quindi $V \cong V^*$ è [auto-duale]{.idx} e $b$ è unica a meno di un fattore. La forma $b'(v, w) = b(w, v)$ è anch'essa invariante, quindi $b' = cb$ e $b'' = b$ dà $c = \pm1$. Quindi ogni $V$ ha esattamente un solo tipo.

::: proposition prop:sutw-structure (Che cosa significano i tipi) {lean="none: the proof is long and is left to a later pass"}
Sia $G$ un gruppo di Lie compatto e $V$ irriducibile.

1. $V$ ha tipo reale esattamente quando esiste una base di $V$ in cui tutte le $g$ sono matrici reali.
2. $V$ ha tipo quaternionico esattamente quando esiste un'applicazione antilineare $J \colon V \to V$ (quindi $J(cv) = \bar cJv$) che commuta con $G$ e soddisfa $J^2 = -1$. Allora $\dim V$ è pari.
:::

::: proof
Sia $\langle \, , \rangle$ un prodotto scalare invariante e $b \ne 0$ una forma bilineare invariante. Definisci $J$ ponendo $b(v, w) = \langle Jv, w \rangle$. Poiché il prodotto scalare è antilineare nella prima variabile, $J(cv) = \bar cJv$. Poiché tutte e due le forme sono invarianti, $J$ commuta con $G$. Quindi $J^2$ è un'applicazione lineare $G$-equivariante e $J^2 = c$ con $c \in \mathbb{C}$. Sia $b(w, v) = \varepsilon b(v, w)$ con $\varepsilon = \pm1$. Allora
$$ \bar c\,|v|^2 = \langle J(Jv), v \rangle = b(Jv, v) = \varepsilon\,b(v, Jv) = \varepsilon\,|Jv|^2 . $$ {#eq:sutw-structure}
Quindi $c$ è reale e ha il segno $\varepsilon$. Dividi $b$ per $\sqrt{|c|}$ e otteniamo $J^2 = \varepsilon$.

Se $\varepsilon = 1$, allora $V_{\mathbb{R}} = \{v : Jv = v\}$ è uno spazio reale invariante per $G$. Ogni $v$ si scrive come $\frac12(v + Jv) + i\,\frac{1}{2i}(v - Jv)$, con tutti e due i termini $v + Jv$ e $\frac1i(v - Jv)$ in $V_{\mathbb{R}}$, e $V_{\mathbb{R}} \cap iV_{\mathbb{R}} = 0$. Quindi una base di $V_{\mathbb{R}}$ è una base di $V$, e in essa le matrici sono reali. Viceversa, le matrici reali di un gruppo compatto conservano un prodotto scalare reale (@thm:lhaa-averaging), e la sua estensione bilineare complessa è simmetrica e invariante.

Se $\varepsilon = -1$, allora $J$ è l'applicazione della parte 2. Viceversa, da $J$ con $J^2 = -1$ si ottiene la forma invariante $b(v, w) = \langle Jv, w \rangle \ne 0$. È simmetrica o alternante, e l'@eq:sutw-structure dà $\varepsilon = -1$. Una forma alternante non degenere esiste solo in dimensione pari.
:::

Nella parte 2, $V$ è uno spazio vettoriale sui quaternioni, con $J$ come moltiplicazione per $j$.

::: proposition prop:sutw-types ($SU(2)$ e $SO(3)$) {lean="none: the statement uses the representations V_m of SU(2), which this library has not defined yet"}
$V_m$ ha tipo reale se $m$ è pari, e tipo quaternionico se $m$ è dispari. Quindi tutte le rappresentazioni irriducibili di $SO(3)$ hanno tipo reale.
:::

::: proof
Per il @thm:sutw-clebsch-gordan la forma $b(p, q) = \Omega^m\big( p(z)q(w) \big)$ su $V_m$ è invariante e non nulla. Lo scambio tra $z$ e $w$ cambia il segno di $\Omega$. Quindi $b(q, p) = (-1)^mb(p, q)$.
:::

Per $m = 2l$ lo spazio $V_{2l}$ è $\mathcal{H}_l$, e i polinomi armonici reali costituiscono la forma reale.

## L'indicatore

::: theorem thm:sutw-indicator (L'integrale di $\chi(g^2)$) {lean="none: the proof needs the orthogonality of characters for compact groups, which Mathlib does not have"}
Sia $G$ un gruppo di Lie compatto con misura $dg$ di massa totale $1$, e sia $V$ una rappresentazione complessa irriducibile di dimensione finita. Allora
$$ \int_G \chi_V(g^2) \, dg = \begin{cases} 1 & \text{per il tipo reale,} \\ 0 & \text{per il tipo complesso,} \\ -1 & \text{per il tipo quaternionico.} \end{cases} $$ {#eq:sutw-indicator}
:::

::: proof
Per l'@eq:sutw-squares si ha $\chi_V(g^2) = \chi_{\operatorname{Sym}^2 V}(g) - \chi_{\Lambda^2 V}(g)$. Per l'@eq:lhaa-trace l'integrale del carattere di una rappresentazione è la dimensione dello spazio dei suoi vettori invarianti. Quindi l'integrale è $s - a$ con $s = \dim(\operatorname{Sym}^2 V)^G$ e $a = \dim(\Lambda^2 V)^G$. Questo è un numero reale. Poiché $\chi_{V^*} = \overline{\chi_V}$, l'integrale per $V^*$ è lo stesso. Gli elementi di $\operatorname{Sym}^2 V^*$ e $\Lambda^2 V^*$ sono le forme bilineari simmetrica e alternante su $V$. Poiché $b$ è unica a meno di un fattore, la coppia $(s, a)$ per $V^*$ è $(1, 0)$, $(0, 0)$ oppure $(0, 1)$.
:::

Il teorema include i gruppi finiti, per i quali l'integrale è una media. Per $V_m$ si ha $\chi_m(d(t)^2) = \sum_j e^{2i(m-2j)t}$, e l'@eq:sutw-integration con $\sin^2 t = \frac12(1 - \cos 2t)$ dà $(-1)^m$, come deve essere.

::: example ex:sutw-types (Il valore $0$)
Tutti gli $V_m$ sono auto-duali, quindi per ottenere il valore $0$ serve un altro gruppo. Per $G = U(1)$ e $V = \mathbb{C}$ con l'azione di $e^{it}$ l'integrale è $\frac{1}{2\pi}\int_0^{2\pi} e^{2it}dt = 0$. Per $G = SU(3)$ e $V = \mathbb{C}^3$ lo scalare $\omega = e^{2\pi i/3}$ appartiene a $G$. Moltiplica ogni forma bilineare per $\omega^2 \ne 1$, quindi nessuna forma $b \ne 0$ è invariante. La @fig:sutw-types raccoglie i tre casi.
:::

::: figure fig:sutw-types {fig=g12-sutw-types width=1.0}
I tre tipi con la loro forma invariante, l'applicazione $J$, il valore dell'integrale ed esempi.
:::

::: check chk:sutw-types
1. Quale tipo ha la rappresentazione di $SU(2)$ di dimensione $4$, e quale quella di dimensione $5$?
2. Sia $V$ di tipo quaternionico. $V \oplus V$ ammette una base in cui tutte le $g$ sono matrici reali?
3. Determina il tipo della rappresentazione $e^{it} \mapsto e^{ikt}$ di $U(1)$ per ogni $k \in \mathbb{Z}$.
:::
