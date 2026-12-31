---
title: Quando i due tipi coincidono
source: content/G13-schemes/09-line-bundles-and-divisors/06-lbd-factorial.md
source_hash: "91b9fa24"
translator: agent
reviewed_by: ""
---

## Dale equazioni ai divisori

In questa sezione $X$ è uno schema normale integro noetheriano. Su di esso hanno senso tutti e due i tipi di divisori. Sia $D$ un divisore di Cartier con equazioni locali $f_i$ su $U_i$. Per un divisore primo $Y$ scegli un $i$ tale che $Y \cap U_i \neq \varnothing$ e poni $v_Y(D) = v_Y(f_i)$. Un'altra scelta cambia $f_i$ per un'unità di $\mathcal{O}_{X, y}$, dove $y$ è il punto generico di $Y$. Quindi
$$ [D] = \sum_Y v_Y(D)\,Y $$ {#eq:lbd-associated-weil}
è definito. La somma è finita per il @lem:lbd-finite, perché un numero finito degli $U_i$ ricopre $X$. L'applicazione $D \mapsto [D]$ è un omomorfismo e manda il divisore principale di $f$ in $\operatorname{div} f$. Quindi induce un omomorfismo $\operatorname{Pic}(X) \to \operatorname{Cl}(X)$.

::: definition def:lbd-factorial (Localmente fattoriale)
Uno **schema localmente fattoriale** è uno schema i cui anelli locali $\mathcal{O}_{X, x}$ sono tutti domini a fattorizzazione unica.
:::

::: lean def:lbd-factorial
:::

::: theorem thm:lbd-factorial (Divisori di Weil e divisori di Cartier) {lean="none: the statement uses Cartier divisors, which Mathlib does not have"}
Sia $X$ uno schema normale integro noetheriano.

1. L'applicazione $D \mapsto [D]$ dai divisori di Cartier ai divisori di Weil è iniettiva, e lo stesso vale per $\operatorname{Pic}(X) \to \operatorname{Cl}(X)$. Il divisore $D$ è effettivo esattamente quando lo è $[D]$.
2. L'applicazione $D \mapsto [D]$ è biiettiva esattamente quando $X$ è localmente fattoriale. Lo stesso vale per $\operatorname{Pic}(X) \to \operatorname{Cl}(X)$.
:::

::: proof
1. Se $[D] \geq 0$, allora ogni $f_i$ è regolare nei punti di codimensione uno di $U_i$. Quindi $f_i \in \mathcal{O}_X(U_i)$ per il @cor:lbd-codim-one, e $D$ è effettivo. Il viceversa segue dalla definizione. Se $[D] = 0$, allora gli $f_i$ sono unità per lo stesso corollario, e $D = 0$. Se $[D] = \operatorname{div} f$, allora $D$ è il divisore di Cartier principale di $f$, poiché i due hanno la stessa immagine.

2. Supponi prima che $X$ sia localmente fattoriale e sia $Y$ un divisore primo. Basta trovare un divisore di Cartier $D$ con $[D] = Y$. Sia $x \in X$. Se $x \in Y$, allora $Y$ è dato in $\mathcal{O}_{X, x}$ da un primo di altezza $1$, e questo primo ha un generatore $f_x \in \mathcal{O}_{X, x}$. Se $x \notin Y$, poni $f_x = 1$. I divisori primi per $x$ corrispondono ai primi di altezza $1$ di $\mathcal{O}_{X, x}$. Nessun divisore primo per $x$ compare in $\operatorname{div} f_x - Y$. Togli da $X$ quelli che compaiono, che sono in numero finito. Sull'aperto $U_x$ rimanente, $\operatorname{div} f_x$ e $Y$ coincidono. Su $U_x \cap U_{x'}$ tutti gli ordini di $f_x/f_{x'}$ sono $0$, quindi lì è un'unità per il @cor:lbd-codim-one. Quindi gli $f_x$ sono le equazioni locali di un divisore di Cartier $D$ e $[D] = Y$.

Viceversa, supponi che ogni divisore primo sia $[D]$ per un divisore di Cartier $D$. Sia $x \in X$ e sia $\mathfrak{p}$ un primo di altezza $1$ di $B = \mathcal{O}_{X, x}$. Esso corrisponde a un divisore primo $Y$ per $x$. Sia $Y = [D]$ e sia $f$ un'equazione locale di $D$ vicino a $x$. Allora $\operatorname{div} f = V(\mathfrak{p})$ su $\operatorname{Spec} B$. Per la dimostrazione della @prop:lbd-factorial-ring, $\mathfrak{p} = (f)$. Quindi $B$ è un dominio a fattorizzazione unica per la @prop:kpit-ufd.

Se $\operatorname{Pic}(X) \to \operatorname{Cl}(X)$ è suriettiva, allora ogni divisore di Weil è $[D] + \operatorname{div} f = [D + \operatorname{div} f]$. Quindi le due affermazioni della parte 2 sono equivalenti.
:::

Ogni [[regular-local-ring|anello locale regolare]] è un dominio a fattorizzazione unica. Questo è un teorema di Auslander e Buchsbaum [@auslanderbuchsbaum1959], che non dimostriamo qui. Quindi i divisori di Weil e i divisori di Cartier coincidono su ogni schema integro noetheriano i cui anelli locali siano regolari. Per $\mathbb{P}^n$ su un campo serve meno, poiché gli $A_i$ sono anelli di polinomi e una localizzazione di un dominio a fattorizzazione unica lo è ancora.

::: corollary cor:lbd-pic-pn (Fibrati in rette sullo spazio proiettivo) {lean="none: the statement uses the Picard group of a scheme, which Mathlib does not have"}
Sia $k$ un campo e $n \geq 1$. Allora $\operatorname{Pic}(\mathbb{P}^n_k) \cong \mathbb{Z}$, ed è generato da $\mathcal{O}(1)$.
:::

::: proof
Per il @thm:lbd-factorial e il @thm:lbd-class-pn il gruppo è $\mathbb{Z}$ con generatore $\mathcal{O}(H)$ con $H = V_+(x_0)$. Per l'@ex:lbd-hyperplane esso è isomorfo a $\mathcal{O}(1)$.
:::

## Il cono

Il cono quadrico è il più piccolo esempio in cui i due gruppi differiscono (@fig:lbd-cone).

::: proposition prop:lbd-cone (Il cono quadrico) {lean="none: the statement uses the class group of a scheme, which this library has not stated yet"}
Sia $k$ un campo di qualsiasi caratteristica, $A = k[u, v, w]/(uv - w^2)$ e $X = \operatorname{Spec} A$. Allora $X$ è normale. La retta $L = V(u, w)$ è un divisore primo con $\operatorname{div} u = 2L$. La sua classe genera $\operatorname{Cl}(X) \cong \mathbb{Z}/2$. Ma $\operatorname{Pic}(X) = 0$.
:::

::: proof
*Normale.* Ogni elemento di $A$ ha un'unica forma $a(u, v) + w\,b(u, v)$. L'applicazione $u \mapsto s^2$, $v \mapsto t^2$, $w \mapsto st$ in $k[s, t]$ manda i monomi $u^iv^j$ e $wu^iv^j$ in monomi distinti. Quindi $A$ è isomorfo a $k[s^2, t^2, st]$, l'anello dei polinomi senza parti di grado dispari. Questo anello è integralmente chiuso per la dimostrazione dell'@ex:vspc-cone-normal, che vale su ogni campo.

*La classe di $L$ genera.* Abbiamo $A/(u, w) = k[v]$. Quindi $\mathfrak{p} = (u, w)$ è primo ed è minimale su $(u)$, poiché $w^2 = uv$. La sua altezza è $1$. In $A_{\mathfrak{p}}$ l'elemento $v$ è un'unità e $u = w^2/v$. Quindi $w$ genera l'ideale massimale, $v_L(w) = 1$ e $v_L(u) = 2$. Nessun altro primo di altezza $1$ contiene $u$. Quindi $\operatorname{div} u = 2L$. Il complementare di $L$ è lo spettro di $A_u = k[u, u^{-1}, w]$, un dominio a fattorizzazione unica. Per la @prop:lbd-open la classe $[L]$ genera $\operatorname{Cl}(X)$ e $2[L] = 0$.

*La classe non è nulla, anche vicino al vertice.* Sia $\mathfrak{m} = (u, v, w)$ e $B = A_{\mathfrak{m}}$. Supponi che $\mathfrak{p}B = fB$. Lo spazio $\mathfrak{m}/\mathfrak{m}^2$ ha base $u, v, w$, poiché $uv - w^2$ non ha termini di grado inferiore a $2$. I multipli di $f$ vi hanno immagine di dimensione al più $1$. Ma $u$ e $w$ sono linearmente indipendenti. Questa è una contraddizione. Quindi $\mathfrak{p}B$ non è principale, e lo stesso vale per $\mathfrak{p}$. Per la @prop:lbd-factorial-ring, o per la sua dimostrazione, $L$ non è principale su $X$, né su $\operatorname{Spec} B$.

*Fibrati in rette.* Per il @thm:lbd-factorial il gruppo $\operatorname{Pic}(X)$ è un sottogruppo di $\operatorname{Cl}(X) = \{0, [L]\}$. Se contiene $[L]$, allora $L = [D]$ per un divisore di Cartier $D$. Un'equazione locale di $D$ nel vertice renderebbe $L$ principale su $\operatorname{Spec} B$. Quindi $\operatorname{Pic}(X) = 0$.
:::

::: figure fig:lbd-cone {fig=g13-lbd-cone width=0.85}
Il cono $uv = w^2$ e il piano $u = 0$. Il piano tocca il cono lungo la retta $L$, quindi $u$ ha ordine $2$ lungo $L$. Esiste una superficie che taglia $L$ con ordine $1$ vicino a ogni punto di $L$ tranne il vertice.
:::

::: example ex:lbd-projective-cone (Il cono proiettivo)
Sia $Q = V_+(uv - w^2)$ in $\mathbb{P}^3_k$ con coordinate $u, v, w, z$, e $L = V_+(u, w)$. Per $u \neq 0$ puoi risolvere rispetto a $v$, quindi $Q \setminus L \cong \mathbb{A}^2_k$. Lo stesso vale per $v \ne 0$, e $D_+(z) \cap Q$ è il cono affine. Questi tre insiemi sono spettri di domini normali, due qualsiasi di essi si intersecano e ricoprono $Q$. Quindi $Q$ è integro e normale. Per la @prop:lbd-open la classe di $L$ genera $\operatorname{Cl}(Q)$. Se $mL = \operatorname{div} f$, allora $f$ è un'unità su $\mathbb{A}^2_k$, quindi è costante e $m = 0$. Quindi $\operatorname{Cl}(Q) = \mathbb{Z}[L]$.

Per la sezione piana $H = V_+(z)$ abbiamo $\operatorname{div}(u/z) = 2L - H$. Quindi $\mathcal{O}_Q(1) \cong \mathcal{O}_Q(H)$ ha classe $2$. Un multiplo dispari di $L$ non è un divisore di Cartier, poiché $L$ non lo è nel vertice mentre $2L$ lo è. Quindi $\operatorname{Pic}(Q) = 2\mathbb{Z}$.
:::

::: check chk:lbd-factorial
1. Trova i divisori di $v$ e $w$ sul cono della @prop:lbd-cone, e verifica che $\operatorname{div} u + \operatorname{div} v = 2\operatorname{div} w$.
2. Il fascio $\mathcal{I}_L$ della retta sul cono ha una fibra di dimensione $2$ in un punto. Quale? $\mathcal{I}_L \otimes \mathcal{I}_L$ è invertibile in questo punto?
3. Dimostra che $\operatorname{Pic}(\mathbb{A}^n_k) = 0$, e che $\operatorname{Pic}(X \setminus \{\text{vertex}\}) = \mathbb{Z}/2$ per il cono $X$. Usa il fatto che il cono ha un solo punto in cui l'anello locale non è regolare.
4. Sia $A = k[t^2, t^3]$. Dimostra che l'anello locale nella cuspide non è un anello di valutazione discreta. Dimostra che $t^2$ e $t^3$ definiscono divisori di Cartier effettivi su $\operatorname{Spec} A$, e trova le dimensioni dei loro anelli su $k$.
:::
