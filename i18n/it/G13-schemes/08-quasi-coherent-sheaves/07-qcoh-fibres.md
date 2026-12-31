---
title: Fibrati e loro rango
source: content/G13-schemes/08-quasi-coherent-sheaves/07-qcoh-fibres.md
source_hash: "f02c7d19"
translator: agent
reviewed_by: ""
---

## Fibrato e supporto

::: definition def:qcoh-fibre (Fibrato e rango) {lean="none: the definition is left to a later pass, with the results that use it"}
Sia $\mathcal{F}$ un $\mathcal{O}_X$-modulo su uno schema $X$ e sia $x \in X$. Il **fibrato di un fascio di moduli** $\mathcal{F}$ in $x$ è lo spazio vettoriale
$$ \mathcal{F} \otimes \kappa(x) = \mathcal{F}_x \otimes_{\mathcal{O}_{X, x}} \kappa(x) = \mathcal{F}_x/\mathfrak{m}_x\mathcal{F}_x $$ {#eq:qcoh-fibre}
sopra il campo residuo $\kappa(x)$. La sua dimensione è il *rango* di $\mathcal{F}$ in $x$, scritto $\operatorname{rk}_x\mathcal{F}$.
:::

Il fibrato è il pullback di $\mathcal{F}$ lungo il morfismo $\operatorname{Spec}\kappa(x) \to X$, per l'@eq:qcoh-pullback-stalk. Per $\mathcal{F} = \widetilde{M}$ è $M \otimes_A \kappa(x)$. Una sezione $s$ vicino a $x$ ha un valore $s(x)$ nel fibrato. Per $\mathcal{F} = \mathcal{O}_X$ questo è il valore di una funzione.

::: definition def:qcoh-support (Supporto di un fascio)
Il **supporto di un fascio** di moduli $\mathcal{F}$ è l'insieme $\operatorname{Supp}\mathcal{F}$ dei punti $x$ con $\mathcal{F}_x \ne 0$.
:::

::: lean def:qcoh-support
:::

Per $\widetilde{M}$ è il supporto del modulo $M$ (@def:lclz-support).

## Generatori del fibrato

::: proposition prop:qcoh-nakayama (I generatori si estendono) {lean="none: the statement uses the fibre and the rank of a sheaf of modules, which this library has not stated yet"}
Sia $\mathcal{F}$ un fascio quasicoerente di tipo finito su uno schema $X$, sia $x \in X$ e siano $s_1, \dots, s_n$ sezioni di $\mathcal{F}$ sopra un intorno aperto di $x$. Se i valori $s_1(x), \dots, s_n(x)$ generano il fibrato $\mathcal{F} \otimes \kappa(x)$, allora $s_1, \dots, s_n$ generano $\mathcal{F}|_V$ per un intorno aperto $V$ di $x$.
:::

::: proof
Possiamo assumere $X = \operatorname{Spec} A$, $\mathcal{F} = \widetilde{M}$ con $M$ finitamente generato (@prop:qcoh-finite-type), e $s_i \in M$. Sia $\mathfrak{p}$ il primo corrispondente a $x$. Per la @prop:lclz-generators i $s_i$ generano $M_{\mathfrak{p}}$. Quindi il modulo finitamente generato $Q = M/(As_1 + \dots + As_n)$ soddisfa $Q_{\mathfrak{p}} = 0$. Il suo supporto è chiuso (@thm:lclz-support), quindi $Q_f = 0$ per qualche $f \notin \mathfrak{p}$. Allora i $s_i$ generano $\mathcal{F}$ su $V = D(f)$.
:::

In particolare, se il fibrato di un simile fascio $\mathcal{F}$ in $x$ è $0$, allora $\mathcal{F} = 0$ vicino a $x$.

::: theorem thm:qcoh-semicontinuous (Il rango salta su chiusi) {lean="none: the statement uses the fibre and the rank of a sheaf of modules, which this library has not stated yet"}
Sia $\mathcal{F}$ un fascio quasicoerente di tipo finito su uno schema $X$.

1. Per ogni $n$ l'insieme $\{x \in X : \operatorname{rk}_x\mathcal{F} \ge n\}$ è chiuso. In altre parole, il rango è semicontinuo superiormente.
2. Il supporto di $\mathcal{F}$ è l'insieme dei punti con $\operatorname{rk}_x\mathcal{F} \ge 1$, ed è chiuso.
:::

::: proof
1. Sia $\operatorname{rk}_x\mathcal{F} = r < n$. Scegli sezioni vicino a $x$ i cui valori formano una base del fibrato. Per la @prop:qcoh-nakayama queste $r$ sezioni generano $\mathcal{F}$ su un intorno aperto $V$ di $x$. Quindi $\operatorname{rk}_y\mathcal{F} \le r < n$ per ogni $y \in V$. L'insieme dei punti con $\operatorname{rk}_x\mathcal{F} < n$ è aperto.
2. La spiga $\mathcal{F}_x$ è finitamente generato. Per il lemma di Nakayama è $0$ esattamente quando il fibrato è $0$. Ora usa la parte 1 con $n = 1$.
:::

::: example ex:qcoh-not-finite-type (Senza tipo finito)
Tutti e tre gli enunciati falliscono per fasci quasicoerenti che non sono di tipo finito. Su $\operatorname{Spec}\mathbb{Z}$ il fibrato di $\widetilde{\mathbb{Q}}$ è $0$ in ogni primo $p$ e $\mathbb{Q}$ nel punto generico. Quindi la famiglia vuota genera il fibrato in $(2)$, ma il fascio non è $0$ vicino a $(2)$. L'insieme dei punti con rango almeno $1$ non è chiuso. Il supporto di $\bigoplus_p \mathbb{Z}/p$ è l'insieme di tutti i punti chiusi. È infinito e non contiene il punto generico, quindi non è chiuso.
:::

Il supporto è un chiuso. È un sottoschema chiuso? L'*annullatore* $\operatorname{Ann}(\mathcal{F})$ è il fascio di ideali delle funzioni $a \in \mathcal{O}_X(U)$ con $a\mathcal{F}|_U = 0$. Per un $A$-modulo finitamente generato $M$ e $f \in A$ si ha $\operatorname{Ann}(M_f) = \operatorname{Ann}(M)_f$: se $a$ annulla tutti i generatori in $M_f$, allora $f^n a$ li annulla in $M$ per qualche $n$. Quindi per $\mathcal{F}$ quasicoerente di tipo finito, $\operatorname{Ann}(\mathcal{F})$ è quasicoerente. Per il @thm:lclz-support il suo sottoschema chiuso ha come punti $\operatorname{Supp}\mathcal{F}$. In generale è più grande della struttura ridotta su questo insieme (@prop:fpr-reduced). Per $\mathbb{Z}/12$ l'annullatore è $(12)$ e dà $\operatorname{Spec}\mathbb{Z}/12$. La struttura ridotta su $\{(2), (3)\}$ è $\operatorname{Spec}\mathbb{Z}/6$.

## Rango costante

Un fascio localmente libero di rango $r$ ha rango $r$ in ogni punto. Quando vale il viceversa?

::: theorem thm:qcoh-constant-rank (Rango costante) {lean="none: the statement uses the fibre and the rank of a sheaf of modules, which this library has not stated yet"}
Sia $X$ uno schema ridotto e $\mathcal{F}$ un fascio quasicoerente di tipo finito su $X$ con $\operatorname{rk}_x\mathcal{F} = r$ per ogni $x \in X$. Allora $\mathcal{F}$ è localmente libero di rango $r$.
:::

::: proof
Sia $x \in X$. Scegli sezioni $s_1, \dots, s_r$ vicino a $x$ i cui valori formano una base del fibrato in $x$. Per la @prop:qcoh-nakayama esse generano $\mathcal{F}$ su un intorno aperto affine $V = \operatorname{Spec} A$ di $x$. Qui si usa che $\mathcal{F}$ è di tipo finito. Quindi con $M = \Gamma(V, \mathcal{F})$ l'applicazione $u : A^r \to M$, $(a_i) \mapsto \sum a_i s_i$, è suriettiva.

Sia $a = (a_1, \dots, a_r)$ nel nucleo di $u$ e sia $\mathfrak{q}$ un primo qualsiasi di $A$. L'applicazione $\kappa(\mathfrak{q})^r \to M \otimes \kappa(\mathfrak{q})$ è suriettiva ed entrambi gli spazi hanno dimensione $r$. Quindi è biiettiva. Il vettore dei valori dei $a_i$ in $\mathfrak{q}$ sta nel suo nucleo. Quindi $a_i \in \mathfrak{q}$ per ogni $i$. Così ogni $a_i$ appartiene a tutti i primi di $A$, quindi è nilpotente (@cor:prsp-radical-primes). Lo schema è ridotto, quindi $a_i = 0$. Quindi $u$ è un isomorfismo e $\mathcal{F}|_V \cong \mathcal{O}_V^r$.
:::

La dimostrazione non usa né un anello noetheriano né una presentazione finita. La @fig:qcoh-constant-rank mostra una famiglia con rango costante e una con un salto.

::: figure fig:qcoh-constant-rank {fig=g13-qcoh-constant-rank width=0.95}
Due famiglie su una retta. A sinistra: il fibrato è una retta in ogni punto e la famiglia è localmente libera. A destra: il fibrato è una retta in ogni punto tranne uno. Lì è un piano e la famiglia non è localmente libera.
:::

::: example ex:qcoh-constant-rank (Ogni ipotesi è necessaria)
1. *Ridotto.* Sia $X = \operatorname{Spec} k[\varepsilon]$ e $\mathcal{F}$ il fascio di $M = k[\varepsilon]/(\varepsilon) = k$. Lo schema ha un solo punto e il rango lì è $1$. Ma $M$ non è libero, poiché $\varepsilon M = 0$.
2. *Tipo finito.* Sia $A$ un anello di valutazione discreta con campo residuo $k$ e campo delle frazioni $K$, e sia $M = K \oplus k$. Nel punto generico il fibrato è $K$. Nel punto chiuso è $(K \otimes_A k) \oplus k = k$, perché l'uniformizzante agisce su $K$ come una biezione. Quindi il rango è $1$ ovunque. Ma $M$ non è libero, perché $k \subset M$ è annullato dall'uniformizzante.
:::

::: corollary cor:qcoh-generic-free (Libero su un aperto) {lean="none: the statement uses the fibre and the rank of a sheaf of modules, which this library has not stated yet"}
Sia $X$ uno schema integro con punto generico $\eta$ e $\mathcal{F}$ un fascio quasicoerente di tipo finito. Il rango in ogni punto è almeno $r = \operatorname{rk}_\eta\mathcal{F}$. I punti con rango $r$ formano un aperto non vuoto $U$, e $U$ è il più grande aperto su cui $\mathcal{F}$ è localmente libero.
:::

::: proof
L'insieme dei punti con rango almeno $r$ è chiuso e contiene $\eta$, quindi è $X$. Quindi $U$ è l'insieme dei punti con rango minore di $r + 1$, che è aperto e contiene $\eta$. Su $U$ si applica il @thm:qcoh-constant-rank. Su un aperto dove $\mathcal{F}$ è localmente libero, il rango è localmente costante e ogni aperto non vuoto contiene $\eta$. Quindi il rango è $r$ lì.
:::

Questa è la risposta alla domanda iniziale. L'ideale $(x, y)$ ha rango $1$ nel punto generico, quindi è localmente libero di rango $1$ esattamente sul piano privato dell'origine.

::: check chk:qcoh-fibres
1. Trova il rango del fascio di $\mathbb{Z}/4 \oplus \mathbb{Z}/6 \oplus \mathbb{Z}$ in tutti i punti di $\operatorname{Spec}\mathbb{Z}$ e l'insieme del @cor:qcoh-generic-free.
2. Sia $C$ il nodo $\operatorname{Spec} k[x, y]/(xy)$ e $\mathcal{F}$ il fascio di $k[x, y]/(x)$. Trova il rango in tutti i punti. Perché questo non è un controesempio al @thm:qcoh-constant-rank?
3. Sia $\mathcal{F}$ quasicoerente e di tipo finito su uno schema connesso ridotto con rango localmente costante. $\mathcal{F}$ è localmente libero di un solo rango?
4. Dai un fascio di tipo finito il cui annullatore definisce un sottoschema chiuso non ridotto e il cui supporto è un singolo punto del piano.
:::
