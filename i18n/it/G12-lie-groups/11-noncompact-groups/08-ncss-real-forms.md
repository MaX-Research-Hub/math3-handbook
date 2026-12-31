---
title: Forme reali e rappresentazioni unitarie
source: content/G12-lie-groups/11-noncompact-groups/08-ncss-real-forms.md
source_hash: "e01cca88"
translator: agent
reviewed_by: ""
---

Un'algebra di Lie semplice complessa $\mathfrak{l}$ può avere diverse forme reali, cioè algebre reali $\mathfrak{g}$ tali che $\mathfrak{g}_{\mathbb{C}} \cong \mathfrak{l}$. Una di queste è compatta. Elenchiamo le altre per le algebre classiche. Le algebre complesse sono anche algebre reali, e completano l'elenco.

Sia $\mathbb{F}$ uguale a $\mathbb{R}$, $\mathbb{C}$ o $\mathbb{H}$, con $d = \dim_{\mathbb{R}}\mathbb{F}$. Le matrici su $\mathbb{F}$ agiscono a sinistra su colonne, e gli scalari agiscono a destra. Usiamo queste algebre di Lie reali.

- $\mathfrak{sl}(n, \mathbb{F})$: le matrici $X$ di ordine $n \times n$ con $\operatorname{Re}\operatorname{tr} X = 0$, e con $\operatorname{tr} X = 0$ per $\mathbb{F} = \mathbb{C}$.
- $\mathfrak{so}(p, q)$, $\mathfrak{su}(p, q)$, $\mathfrak{sp}(p, q)$: le $X$ su $\mathbb{R}$, $\mathbb{C}$, $\mathbb{H}$ con $X^*S + SX = 0$, dove $S = \operatorname{diag}(1, \dots, 1, -1, \dots, -1)$, con $p$ segni $+$ e $q$ segni $-$. Per $\mathbb{F} = \mathbb{C}$ anche $\operatorname{tr} X = 0$.
- $\mathfrak{sp}(2n, \mathbb{R})$: le $X$ con $X^TS + SX = 0$, dove $S = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$ a blocchi di ordine $n$.
- $\mathfrak{so}^*(2n)$: le matrici $X$ di ordine $n \times n$ su $\mathbb{H}$ con $X^*S + SX = 0$, dove $S = j \cdot 1$.

::: proposition prop:ncss-real-forms (Radici ristrette dei gruppi classici) {lean="none: the proof is long and is left to a later pass"}
Ogni algebra nella tabella è semisemplice, e $\theta X = -X^*$ è un'involuzione di Cartan. La tabella riporta $K$ per il gruppo connesso delle matrici, il rango reale e le radici ristrette. Qui $i < j$, compaiono tutti i segni, e la molteplicità è dopo i due punti. Una radice con molteplicità $0$ è assente.

| $\mathfrak{g}$ | $K$ | rango | radici ristrette |
| --- | --- | --- | --- |
| $\mathfrak{sl}(n, \mathbb{F})$, $n \ge 2$ | $SO(n)$, $SU(n)$, $Sp(n)$ | $n - 1$ | $\pm(t_i - t_j) : d$ |
| $\mathfrak{so}(p, q)$, $1 \le p \le q$, $p + q \ge 3$ | $SO(p) \times SO(q)$ | $p$ | $\pm t_i \pm t_j : 1$, $\pm t_i : q - p$ |
| $\mathfrak{su}(p, q)$, $1 \le p \le q$ | $S(U(p) \times U(q))$ | $p$ | $\pm t_i \pm t_j : 2$, $\pm t_i : 2(q - p)$, $\pm2t_i : 1$ |
| $\mathfrak{sp}(p, q)$, $1 \le p \le q$ | $Sp(p) \times Sp(q)$ | $p$ | $\pm t_i \pm t_j : 4$, $\pm t_i : 4(q - p)$, $\pm2t_i : 3$ |
| $\mathfrak{sp}(2n, \mathbb{R})$, $n \ge 1$ | $U(n)$ | $n$ | $\pm t_i \pm t_j : 1$, $\pm2t_i : 1$ |
| $\mathfrak{so}^*(2n)$, $n \ge 2$ | $U(n)$ | $r = \lfloor n/2 \rfloor$ | $\pm t_i \pm t_j : 4$, $\pm t_i : 4(n - 2r)$, $\pm2t_i : 1$ |

Se $\mathfrak{g}$ è un'algebra complessa semisemplice con forma reale compatta $\mathfrak{u}$, e $\mathfrak{t}$ è abeliana massimale in $\mathfrak{u}$, allora $\mathfrak{k} = \mathfrak{u}$, $\mathfrak{p} = i\mathfrak{u}$ e $\mathfrak{a} = i\mathfrak{t}$. Le radici ristrette sono le radici di $\mathfrak{g}$ rispetto a $\mathfrak{t}_{\mathbb{C}}$, tutte con molteplicità $2$.
:::

*Traccia:* una sola dimostrazione basta per tutte le algebre di una forma $\langle v, w \rangle = v^*Sw$. Dare un elemento $X$ è come dare una forma $\langle v, Xw \rangle$ con una simmetria.

::: proof
*Semisemplicità.* Tutte le algebre contengono $X^*$ insieme a $X$. A meno di isomorfismo, le complessificazioni sono $\mathfrak{sl}_n$, $\mathfrak{sl}_n \oplus \mathfrak{sl}_n$, $\mathfrak{sl}_{2n}$ nella prima riga, e poi $\mathfrak{so}_{p + q}$, $\mathfrak{sl}_{p + q}$, $\mathfrak{sp}_{2(p + q)}$, $\mathfrak{sp}_{2n}$ e $\mathfrak{so}_{2n}$. Per $\mathbb{H}$ usa la @prop:gliea-quaternionic: $M(n, \mathbb{H})$ è la forma reale di $M(2n, \mathbb{C})$ che commuta con un'applicazione antilineare. La parte $j$ di $v^*Sw$ è una forma bilineare complessa su $\mathbb{C}^{2n}$. È alternante per $S = \operatorname{diag}(\pm1)$ e simmetrica per $S = j \cdot 1$, e $\mathfrak{g}$ è formata dalle matrici quaternioniche che la lasciano invariante. Queste algebre complesse sono semisemplici (@ex:kill-semisimple). Quindi il centro di $\mathfrak{g}$ è $0$, e puoi applicare la @prop:ncss-star.

*La prima riga.* La dimostrazione è quella dell'@ex:ncss-roots-sln, con $\mathfrak{g}_\alpha = \mathbb{F}E_{ij}$. Una matrice hermitiana che commuta con una matrice diagonale a elementi reali distinti è diagonale, e i suoi elementi sono reali.

*Vettori isotropi.* Nelle altre righe $S^* = \varepsilon S$ e $S^*S = 1$, con $\varepsilon = -1$ nelle ultime due righe e $\varepsilon = 1$ nelle altre. Troviamo vettori $v_i^+$, $v_i^-$ per $1 \le i \le r$ e un complemento $V_0$ con $\langle v_i^+, v_i^+ \rangle = \langle v_i^-, v_i^- \rangle = 0$ e $\langle v_i^+, v_i^- \rangle \ne 0$. Tutte queste rette sono ortogonali rispetto a $v^*w$, e le coppie distinte e $V_0$ anche rispetto alla forma. Per $S = \operatorname{diag}(\pm1)$ prendi $v_i^\pm = e_i \pm e_{p + i}$. Per $\mathfrak{sp}(2n, \mathbb{R})$ prendi $e_i$ e $e_{n + i}$. Per $\mathfrak{so}^*(2n)$ prendi $v_l^\pm = e_{2l - 1} \pm e_{2l}i$ per $1 \le l \le r$ con il quaternione $i$, dove $(e_1 + e_2i)^*S(e_1 + e_2i) = j - iji = 0$. Il complemento $V_0$ ha dimensione $q - p$, $0$ e $n - 2r \le 1$. Sia $Hv_i^\pm = \pm t_iv_i^\pm$ e $HV_0 = 0$. Queste $H$ sono hermitiane, stanno in $\mathfrak{g}$ e formano uno spazio abeliano $\mathfrak{a} \subseteq \mathfrak{p}$ di dimensione $r$.

*Massimalità.* Sia $X \in \mathfrak{p}$ che commuta con $\mathfrak{a}$. Lascia invarianti le rette e $V_0$. Su $v_i^\pm$ agisce come un numero reale $c_i^\pm$, poiché è hermitiana. Poiché $\langle v_i^+, v_i^- \rangle \ne 0$, si ha $c_i^- = -c_i^+$. Su $V_0$ la matrice $S$ è $\pm1$ oppure $j$. Se è $\pm1$, allora $X^* = -X$, quindi $X = 0$ lì. Se è $j$, allora $X$ è un numero reale $x$ con $2xj = 0$. Quindi $X \in \mathfrak{a}$.

*Le radici.* Per $X \in \mathfrak{g}$ sia $\beta_X(v, w) = \langle v, Xw \rangle$. Questo dà tutte le forme lineari in $w$, con $\beta(w, v) = -\varepsilon\overline{\beta(v, w)}$. Inoltre $\beta_{[H, X]}(v, w) = -\beta_X(Hv, w) - \beta_X(v, Hw)$. Quindi se $\beta_X$ è non nulla solo su una coppia di autospazi di $H$ con autovalori $\mu$ e $\nu$, allora $X$ ha peso $-(\mu + \nu)$. Per $i \ne j$ il valore su $v_i^\pm, v_j^\pm$ è un elemento qualsiasi di $\mathbb{F}$, e questo dà $\pm t_i \pm t_j$ con molteplicità $d$. I valori su $v_i^\pm$ e $V_0$ danno $\pm t_i$ con molteplicità $d \dim V_0$. Il valore $c$ su $v_i^\pm, v_i^\pm$ soddisfa $c = -\varepsilon\bar c$. Per $\varepsilon = 1$ è immaginario, con $d - 1$ dimensioni, e per $\varepsilon = -1$ è reale. Questo dà $\pm2t_i$. Per $\mathbb{F} = \mathbb{C}$ la condizione $\operatorname{tr} X = 0$ elimina solo una parte del peso $0$.

*Il gruppo $K$.* La sua algebra è formata dalle $X \in \mathfrak{g}$ con $X^* = -X$. Nella prima riga questa è l'algebra di $SO(n)$, $SU(n)$ o $Sp(n)$. Nelle altre righe la condizione significa $X^* = -X$ e $SX = XS$. Per $S = \operatorname{diag}(\pm1)$ sono coppie di blocchi. Nelle ultime due righe $X$ commuta con $S$, e $S$ insieme ai numeri reali genera una copia di $\mathbb{C}$, quindi ottieni $\mathfrak{u}(n)$.

*Algebre complesse.* Per la dimostrazione del @cor:ncss-compact-forms la coniugazione di $\mathfrak{u}$ è un'involuzione di Cartan. Il resto è la decomposizione in radici di $\mathfrak{g}$, i cui spazi hanno dimensione complessa $1$.
:::

Ogni riga supera una verifica: $\dim\mathfrak{p}$ è il rango più la somma delle molteplicità delle radici positive. Per $\mathfrak{su}(p, q)$ è $2pq$.

Alcune algebre di dimensione piccola escono dall'elenco o compaiono due volte. Le algebre $\mathfrak{so}(1, 1)$, $\mathfrak{so}^*(2)$ e $\mathfrak{so}(2, \mathbb{C})$ sono abeliane. Le algebre $\mathfrak{so}(2, 2) \cong \mathfrak{sl}(2, \mathbb{R}) \oplus \mathfrak{sl}(2, \mathbb{R})$, $\mathfrak{so}^*(4) \cong \mathfrak{su}(2) \oplus \mathfrak{sl}(2, \mathbb{R})$ e $\mathfrak{so}(4, \mathbb{C})$ non sono semplici. In dimensione $3$ si ha $\mathfrak{su}(1, 1) \cong \mathfrak{so}(1, 2) \cong \mathfrak{sp}(2, \mathbb{R}) = \mathfrak{sl}(2, \mathbb{R})$.

Enunciamo senza dimostrazione che l'elenco classico è completo [@cartan1914; @helgason2001]. Le cinque algebre complesse eccezionali hanno in totale $12$ forme reali non compatte: una per $G_2$, due per $F_4$, quattro per $E_6$, tre per $E_7$ e due per $E_8$. Le cinque algebre stesse, viste come algebre reali, non sono contate tra le $12$.

## Le classi di coniugio di $SL(2, \mathbb{R})$ {#sec:ncss-classes}

In $SL(2, \mathbb{R})$ nessun sottogruppo abeliano da solo incontra tutte le classi (@fig:ncss-classes). Sia $g \in SL(2, \mathbb{R})$ con traccia $s$, quindi i suoi autovalori sono gli zeri di $\lambda^2 - s\lambda + 1$.

1. Sia $|s| > 2$. Ci sono due autovalori reali. Puoi moltiplicare un autovettore per un numero, quindi $g$ è coniugata a $\operatorname{diag}(\lambda, 1/\lambda)$ in $SL(2, \mathbb{R})$. C'è una classe per ogni $s$. Incontra $A$ o $-A$.
2. Sia $|s| < 2$. Allora $g$ ha autovalori $e^{\pm i\varphi}$ con $0 < \varphi < \pi$. È coniugata a una rotazione di angolo $\varphi$ o di angolo $-\varphi$. Queste due sono coniugate in $GL(2, \mathbb{R})$ con $D = \operatorname{diag}(1, -1)$. Non sono coniugate in $SL(2, \mathbb{R})$: ogni matrice di $GL(2, \mathbb{R})$ che coniuga una nell'altra è $D$ moltiplicata per una matrice $x + yJ$ che commuta con le rotazioni, e $\det D(x + yJ) = -(x^2 + y^2) < 0$. Quindi ci sono due classi per ogni $s$, e tutte e due incontrano $K$.
3. Sia $s = 2$ e $g \ne 1$. Allora $g$ è coniugata a $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ oppure alla sua inversa. Le due sono coniugate con $D$, e le matrici che commutano con queste hanno determinante $x^2 > 0$. Quindi per $s = 2$ ci sono tre classi, inclusa la classe di $1$. Per $s = -2$ ce ne sono altre tre, le opposte di queste.

::: figure fig:ncss-classes {fig=g12-ncss-classes width=0.72}
Le classi di coniugio di $SL(2, \mathbb{R})$. Una matrice $g$ è rappresentata dal punto $(\frac12\operatorname{tr} g, \frac12(g_{12} - g_{21}))$, che sta fuori dal disco unitario aperto. Ogni retta verticale, o ogni semiretta che il disco incontra, è una classe. Sulle rette per i punti $1$ e $-1$ ci sono tre classi per retta.
:::

## Rappresentazioni unitarie {#sec:ncss-unitary}

Per il Capitolo 5 ogni rappresentazione di un gruppo compatto è unitaria rispetto a un opportuno prodotto scalare. Per un gruppo semplice non compatto vale il contrario.

::: proposition prop:ncss-no-unitary (Nessuna rappresentazione unitaria di dimensione finita) {lean="none: the proof needs the differential of a continuous homomorphism of Lie groups, which Mathlib does not have"}
Sia $G$ connesso, e sia $\mathfrak{g}$ semplice e non compatta. Allora ogni omomorfismo continuo $\pi \colon G \to U(n)$ è banale.
:::

::: proof
Per il @thm:gexp-continuous-smooth $\pi$ è liscio. Il nucleo di $d\pi$ è un ideale, quindi è $\mathfrak{g}$ oppure $0$. Supponi che sia $0$ e poni $b(X, Y) = -\operatorname{tr}(d\pi(X)d\pi(Y))$. Per $X \ne 0$ la matrice $d\pi(X)$ è antihermitiana e non è $0$, quindi $b(X, X)$ è la somma dei quadrati dei valori assoluti dei suoi elementi. Quindi $b$ è un prodotto scalare su $\mathfrak{g}$ e $b([X, Y], Z) = -b(Y, [X, Z])$. Quindi $\operatorname{ad} X$ è antisimmetrico rispetto a $b$ e $\kappa(X, X) = \operatorname{tr}((\operatorname{ad} X)^2) \le 0$ per ogni $X$. Ma $\mathfrak{p} \ne 0$ e lì $\kappa > 0$. Quindi $d\pi = 0$ e $\pi = 1$ sul gruppo generato da $\exp\mathfrak{g}$, che è $G$.
:::

Quindi la rappresentazione di $SL(2, \mathbb{R})$ su $\mathbb{C}^2$ non è unitaria rispetto a nessun prodotto scalare. Esistono rappresentazioni unitarie non banali di $G$, per esempio su $L^2(G)$, ma hanno dimensione infinita. Il Volume N26 le studia.

::: check chk:ncss-real-forms
1. Trova $K$, il rango reale e le radici ristrette di $\mathfrak{sp}(1, 1)$. Quale algebra $\mathfrak{so}(p, q)$ ha gli stessi numeri?
2. La matrice $\operatorname{diag}(2, \frac12)$ è coniugata alla sua inversa in $SL(2, \mathbb{R})$?
3. Quale ipotesi della @prop:ncss-no-unitary non vale per $SU(2) \times SL(2, \mathbb{R})$?
:::
