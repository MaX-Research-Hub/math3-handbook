---
title: Il trucco di Weyl
source: content/G12-lie-groups/04-lie-correspondence/08-lcor-unitary-trick.md
source_hash: "23604005"
translator: agent
reviewed_by: ""
---

Il passo da $\mathfrak{sl}(2, \mathbb{R})$ a $\mathfrak{sl}(2, \mathbb{C})$ nell'ultima dimostrazione funziona anche per altre forme reali. Per la forma compatta $\mathfrak{su}(n)$ mette in relazione le rappresentazioni di un gruppo compatto con quelle di uno complesso. Weyl lo ha usato nel 1925.

Una rappresentazione $\Phi \colon SL(n, \mathbb{C}) \to GL(V)$ su uno spazio complesso di dimensione finita è olomorfa se gli elementi di $\Phi(g)$ sono funzioni olomorfe degli elementi di $g$, nel senso della @def:gliea-complex-lie-group. Questo vale esattamente quando $d\Phi_I$ è lineare complessa: il differenziale in $g$ è $gZ \mapsto \Phi(g) \, d\Phi_I(Z)$.

::: proposition prop:lcor-unitary-trick (Rappresentazioni di $SU(n)$ e di $SL(n, \mathbb{C})$) {lean="none: the proof needs the integration of homomorphisms of Lie algebras, which this library has not stated yet"}
Sia $n \ge 2$ e sia $V$ uno spazio vettoriale complesso di dimensione finita. La restrizione e il differenziale danno biiezioni fra:

- le rappresentazioni olomorfe di $SL(n, \mathbb{C})$ su $V$;
- le rappresentazioni continue di $SU(n)$ su $V$;
- le rappresentazioni lineari complesse di $\mathfrak{sl}(n, \mathbb{C})$ su $V$;
- le rappresentazioni lineari reali di $\mathfrak{su}(n)$ su $V$.

Quattro rappresentazioni che corrispondono fra loro hanno gli stessi sottospazi invarianti. Ogni rappresentazione di questi quattro tipi è somma diretta di irriducibili.
:::

::: proof
*Le algebre.* Per l'@eq:gliea-skew-hermitian ogni $Z \in \mathfrak{sl}(n, \mathbb{C})$ è della forma $X + iY$ con $X, Y \in \mathfrak{su}(n)$ unici. Quindi una rappresentazione lineare reale $\varphi$ di $\mathfrak{su}(n)$ ha una sola estensione lineare complessa $\varphi_{\mathbb{C}}(X + iY) = \varphi(X) + i\varphi(Y)$. Conserva le parentesi, poiché tutti e due i membri di $\varphi_{\mathbb{C}}([Z, Z']) = [\varphi_{\mathbb{C}}(Z), \varphi_{\mathbb{C}}(Z')]$ sono bilineari complessi e coincidono per $Z, Z' \in \mathfrak{su}(n)$. Quindi è una rappresentazione di $\mathfrak{sl}(n, \mathbb{C})$.

*I gruppi.* Il gruppo $SU(n)$ è semplicemente connesso (@thm:gsub-pi1-classical). Quindi il differenziale è una biiezione dalle rappresentazioni lisce di $SU(n)$ a quelle di $\mathfrak{su}(n)$ (@thm:lcor-integrate), e ogni rappresentazione continua è liscia (@thm:gexp-continuous-smooth). Per il @thm:gsub-polar, $SL(n, \mathbb{C})$ è diffeomorfo al prodotto di $SU(n)$ con uno spazio vettoriale reale. Quindi è anch'esso semplicemente connesso. Quindi ogni $\varphi_{\mathbb{C}}$ si integra in una rappresentazione $\Phi$ di $SL(n, \mathbb{C})$, che è olomorfa poiché $\varphi_{\mathbb{C}}$ è lineare complessa. La restrizione di $\Phi$ a $SU(n)$ ha differenziale $\varphi$. Così i quattro insiemi sono in biiezione.

*Sottospazi invarianti.* Sia $W \subseteq V$ un sottospazio. Se un gruppo connesso lascia invariante $W$, allora la sua algebra lo lascia invariante, per la derivata di $t \mapsto F(\exp tX)w$. Se l'algebra lascia invariante $W$, allora anche gli esponenziali lo lasciano invariante, e generano il gruppo. Inoltre $\varphi$ lascia invariante $W$ esattamente quando lo lascia $\varphi_{\mathbb{C}}$, poiché $W$ è un sottospazio complesso. L'algebra $\mathfrak{sl}(n, \mathbb{C})$ è semisemplice (@ex:kill-semisimple), quindi per il @thm:ssla-weyl le sue rappresentazioni sono somme di irriducibili. Per la prima parte di questo passo lo stesso vale per gli altri tre tipi.
:::

Weyl procede nella direzione opposta. Per un gruppo compatto si ottiene un prodotto scalare invariante con una media sul gruppo, e questo dà i complementari dei sottospazi invarianti. La proposizione li trasporta a $\mathfrak{sl}(n, \mathbb{C})$. Il nome «trucco unitario» indica proprio questo passo.

::: example ex:lcor-su2-reps (Le rappresentazioni di $SU(2)$ e $SO(3)$)
Sia $V_m$ lo spazio dei polinomi omogenei di grado $m$ in due variabili $z_1, z_2$, di dimensione $m + 1$. Il gruppo $SL(2, \mathbb{C})$ agisce con $(gf)(z) = f(g^{-1}z)$, e questa azione è olomorfa. Per la @prop:lcor-unitary-trick lo spazio $V_m$ è irriducibile rispetto a $SU(2)$ esattamente quando lo è rispetto a $\mathfrak{sl}(2, \mathbb{C})$.

Lo è. Le matrici diagonali $\operatorname{diag}(a, a^{-1})$ agiscono su $z_1^jz_2^{m - j}$ moltiplicando per $a^{m - 2j}$, e questi numeri sono distinti per un opportuno $a$. Quindi un sottospazio invariante non banale $W$ contiene un monomio. L'elemento $\begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$ dell'algebra agisce come $-z_2\partial/\partial z_1$, e la sua trasposta come $-z_1\partial/\partial z_2$. Insieme portano da un monomio a tutti gli altri. Quindi $W = V_m$. Per il @thm:sltw-classification queste sono tutte le rappresentazioni irriducibili di $\mathfrak{sl}(2, \mathbb{C})$, e quindi di $SU(2)$.

L'elemento $-1 \in SU(2)$ agisce su $V_m$ come $(-1)^m$. Per il @cor:lcor-descend la rappresentazione $V_m$ scende a $SO(3)$ esattamente quando $m$ è pari. Quindi le rappresentazioni complesse irriducibili di $SO(3)$ hanno dimensioni $1, 3, 5, \dots$, una per ogni dimensione dispari.
:::

::: pitfall pit:lcor-holomorphic (Solo quelle olomorfe)
Il gruppo $SL(2, \mathbb{C})$ ha più rappresentazioni se non si richiede che siano olomorfe. L'applicazione $g \mapsto \bar g$ è una rappresentazione su $\mathbb{C}^2$. Su $SU(2)$ è isomorfa a $g \mapsto g$, ma su $SL(2, \mathbb{C})$ non lo è, perché le tracce $\overline{\operatorname{tr} g}$ e $\operatorname{tr} g$ sono funzioni diverse.
:::

::: check chk:lcor-unitary-trick
1. Quali passi della dimostrazione richiedono che $SU(n)$ e $SL(n, \mathbb{C})$ siano semplicemente connessi?
2. La proposizione è vera per $U(1)$ e $\mathbb{C}^\times$ al posto di $SU(n)$ e $SL(n, \mathbb{C})$, per quanto riguarda i due gruppi?
3. Quali $V_m$ sono rappresentazioni di $SO(3)$ di dimensione inferiore a $6$?
:::
