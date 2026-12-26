---
title: Sistemi di radici irriducibili
source: content/A9-lie-algebras/07-root-systems/08-rsys-irreducible.md
source_hash: "57d6b5e3"
translator: agent
reviewed_by: ""
---

La figura di $A_1 \times A_1$ consiste di due rette che non sanno nulla l'una dell'altra. Le altre tre figure non si spezzano in questo modo.

## Parti ortogonali

::: definition def:rsys-irreducible (Sistema di radici irriducibile)
Un sistema di radici $\Phi$ è un **sistema di radici irriducibile** se non è l'unione di due sottoinsiemi non vuoti $\Phi_1$ e $\Phi_2$ con $(\alpha, \beta) = 0$ per ogni $\alpha \in \Phi_1$ e $\beta \in \Phi_2$. Altrimenti è riducibile.
:::

::: lean def:rsys-irreducible
:::

Due sottoinsiemi così non hanno un elemento comune $\alpha$, poiché $(\alpha, \alpha) \neq 0$. Sia $E_i$ il sottospazio generato da $\Phi_i$. Allora $E = E_1 \oplus E_2$, e i due spazi sono ortogonali. Abbiamo $\Phi \cap E_1 = \Phi_1$, poiché una radice in $\Phi_2 \cap E_1$ sarebbe ortogonale a sé stessa. Per $\alpha, \beta \in \Phi_1$ la radice $s_\alpha(\beta)$ sta in $E_1$, quindi sta in $\Phi_1$. Così $\Phi_1$ è un sistema di radici in $E_1$, e nello stesso modo $\Phi_2$ lo è in $E_2$. Chiamiamo $\Phi$ l'unione ortogonale di $\Phi_1$ e $\Phi_2$. Le stesse parole valgono per più di due parti.

Nel verso opposto, siano $\Phi_1$ e $\Phi_2$ sistemi di radici in $E_1$ ed $E_2$. Allora $\Phi_1 \cup \Phi_2$ è un sistema di radici nella somma ortogonale $E_1 \oplus E_2$. Una riflessione rispetto a una radice di una parte fissa l'altra parte, e i nuovi accoppiamenti sono $0$. Questo spiega il nome $A_1 \times A_1$.

::: proposition prop:rsys-decomposition (Decomposizione in parti irriducibili) {lean="none: Mathlib has no decomposition of a root system into irreducible parts"}
Ogni sistema di radici $\Phi$ è l'unione ortogonale di sistemi di radici irriducibili $\Phi_1, \dots, \Phi_m$. Questi sottoinsiemi di $\Phi$ sono unici a meno del loro ordine.
:::

::: proof
Per $\alpha, \beta \in \Phi$ scriviamo $\alpha \sim \beta$ se esiste una catena di radici $\alpha = \gamma_0, \gamma_1, \dots, \gamma_k = \beta$ con $k \geq 0$ e $(\gamma_{i-1}, \gamma_i) \neq 0$ per $1 \leq i \leq k$. Questa è una relazione di equivalenza. Siano $\Phi_1, \dots, \Phi_m$ le sue classi.

*Esistenza.* Radici in classi diverse sono ortogonali, altrimenti formerebbero una catena. Così $\Phi$ è l'unione ortogonale dei $\Phi_i$, e ogni $\Phi_i$ è un sistema di radici nel sottospazio che genera. Supponiamo che $\Phi_i = A \cup B$ con sottoinsiemi ortogonali non vuoti. Una catena porta da una radice in $A$ a una radice in $B$. Tutti i suoi elementi stanno nella classe $\Phi_i$, quindi da qualche parte ci sono due elementi consecutivi, il primo in $A$ e il secondo in $B$. Sono ortogonali, una contraddizione.

*Unicità.* Sia $\Phi$ l'unione ortogonale di sistemi di radici irriducibili $\Psi_1, \dots, \Psi_p$. Due elementi consecutivi in una catena non sono ortogonali, quindi stanno nello stesso $\Psi_j$. Così l'intera catena sta in un solo $\Psi_j$, e ogni classe $\Phi_i$ è contenuta in un solo $\Psi_j$. Quindi ogni $\Psi_j$ è unione di classi, che sono ortogonali tra loro. Poiché $\Psi_j$ è irriducibile, è una singola classe. Così $\{\Psi_1, \dots, \Psi_p\} = \{\Phi_1, \dots, \Phi_m\}$.
:::

## La base decide

Per verificare un sistema di radici grande basta guardare $\ell$ vettori.

::: proposition prop:rsys-irreducible-base (Irriducibilità da una base) {lean="none: Mathlib does not state irreducibility of a root system in terms of a base"}
Sia $\Delta$ una base di $\Phi$. Allora $\Phi$ è riducibile esattamente quando $\Delta$ è l'unione di due sottoinsiemi non vuoti che sono ortogonali tra loro.
:::

::: proof
Supponiamo prima che $\Phi$ sia l'unione ortogonale di $\Phi_1$ e $\Phi_2$. Poniamo $\Delta_i = \Delta \cap \Phi_i$. Questi insiemi sono ortogonali e la loro unione è $\Delta$. Se $\Delta_1$ fosse vuoto, allora $\Delta \subseteq \Phi_2$, e una radice in $\Phi_1$ sarebbe ortogonale alla base $\Delta$ di $E$. Quindi sarebbe $0$, il che è impossibile. Così $\Delta_1$ non è vuoto, e nello stesso modo $\Delta_2$ non è vuoto.

Supponiamo ora che $\Delta = \Delta_1 \cup \Delta_2$ con sottoinsiemi non vuoti ortogonali, e sia $E_i$ il sottospazio generato da $\Delta_i$. Affermiamo che ogni radice sta in $E_1$ oppure in $E_2$. Basta mostrare questo per le radici positive $\beta$, e usiamo l'induzione su $\operatorname{ht}(\beta)$. Per altezza $1$ la radice è semplice. Sia l'altezza maggiore. Per la @prop:rsys-add-simple, $\beta = \beta' + \alpha$ con $\beta' \in \Phi^+$ e $\alpha \in \Delta$. Per induzione $\beta'$ sta in $E_1$ o in $E_2$, e possiamo supporre $\beta' \in E_1$. Se $\alpha \in \Delta_1$, allora $\beta \in E_1$. Se $\alpha \in \Delta_2$, allora $(\beta', \alpha) = 0$, e
$$ s_\alpha(\beta) = s_\alpha(\beta') + s_\alpha(\alpha) = \beta' - \alpha $$
è una radice. Il suo coefficiente in $\alpha$ è $-1$, e ha un coefficiente positivo in qualche elemento di $\Delta_1$. Questo contraddice (B2), quindi questo caso non si verifica. Ciò dimostra l'affermazione. Così $\Phi$ è l'unione di $\Phi \cap E_1$ e $\Phi \cap E_2$. Questi insiemi sono ortogonali, e contengono $\Delta_1$ e $\Delta_2$, quindi non sono vuoti.
:::

Così $A_2$, $B_2$ e $G_2$ sono irriducibili, poiché le loro due radici semplici non sono ortogonali.

## Algebre semplici

Che cosa significano le parti di $\Phi$ per l'algebra di Lie?

::: theorem thm:rsys-simple-irreducible (Algebre semplici e sistemi di radici irriducibili)
Sia $L$ un'algebra di Lie semisemplice su $\mathbb{C}$ con una sottoalgebra torale massimale $H$ e sistema di radici $\Phi$. Allora $L$ è semplice se e solo se $\Phi$ è irriducibile.
:::

::: proof
Mostriamo che $L$ non è semplice esattamente quando $\Phi$ è riducibile. Per (R1) ci sono radici, e $[L_\alpha, L_{-\alpha}] \neq 0$. Quindi $L$ non è abeliana, e «non semplice» significa che esiste un ideale diverso da $0$ e da $L$.

*Una scomposizione di $\Phi$ dà un ideale.* Sia $\Phi$ l'unione ortogonale di $\Phi_1$ e $\Phi_2$, entrambi non vuoti. Sia $H_1$ il sottospazio generato dagli elementi $t_\alpha$ con $\alpha \in \Phi_1$ (@cor:rtsp-form-on-h), e poniamo
$$ I = H_1 \oplus \bigoplus_{\alpha \in \Phi_1} L_\alpha . $$ {#eq:rsys-ideal}
Mostriamo che $I$ è un ideale. Poiché $L = H \oplus \bigoplus_{\beta \in \Phi} L_\beta$, basta calcolare i commutatori di $I$ con $H$ e con ogni $L_\beta$. Abbiamo $[H, H_1] = 0$ e $[H, L_\alpha] \subseteq L_\alpha$. Per $\beta \in \Phi$, $\alpha \in \Phi_1$ e $x \in L_\beta$ si ha $[x, t_\alpha] = -\beta(t_\alpha)x = -(\beta, \alpha)x$. Questo sta in $I$ se $\beta \in \Phi_1$, ed è $0$ se $\beta \in \Phi_2$. Restano i commutatori $[L_\beta, L_\alpha] \subseteq L_{\alpha + \beta}$.

- Se $\beta \in \Phi_2$, allora $(\alpha + \beta, \alpha) = (\alpha, \alpha) \neq 0$ e $(\alpha + \beta, \beta) = (\beta, \beta) \neq 0$. Quindi $\alpha + \beta$ non è $0$, ed è ortogonale sia a $\Phi_1$ sia a $\Phi_2$. Quindi non è una radice, e il commutatore è $0$.
- Se $\beta \in \Phi_1$ e $\alpha + \beta$ è una radice, allora sta nel sottospazio generato da $\Phi_1$. Quindi sta in $\Phi_1$, e il commutatore sta in $I$.
- Se $\beta = -\alpha$, allora il commutatore sta in $\mathbb{C}t_\alpha \subseteq H_1$ per il @lem:rtsp-root-facts.
- Se $\beta \in \Phi_1$ e $\alpha + \beta$ non è una radice e non è $0$, allora il commutatore è $0$.

Quindi $I$ è un ideale. Non è $0$, poiché $\Phi_1$ non è vuoto. Non è $L$, poiché non contiene alcun $L_\beta$ con $\beta \in \Phi_2$. Quindi $L$ non è semplice.

*Un ideale dà una scomposizione di $\Phi$.* Sia $I$ un ideale di $L$ con $I \neq 0$ e $I \neq L$, e poniamo $J = I^{\perp}$, lo spazio ortogonale rispetto alla forma di Killing. Per il @lem:kill-split, $J$ è un ideale, $L = I \oplus J$ e $[I, J] = 0$. Quindi anche $J \neq 0$ e $J \neq L$. Entrambi gli ideali sono conservati da $\operatorname{ad} h$ per $h \in H$. Per il punto 2 della @prop:rtsp-weight-decomposition, $I$ è la somma diretta di $I \cap H$ e degli spazi $I \cap L_\alpha$, e lo stesso vale per $J$. Confrontiamo le parti di peso $\alpha$ in $L = I \oplus J$ e otteniamo $L_\alpha = (I \cap L_\alpha) \oplus (J \cap L_\alpha)$. Poiché $\dim L_\alpha = 1$, la retta $L_\alpha$ sta in $I$ oppure in $J$, non in entrambi. Siano $\Phi_I$ e $\Phi_J$ i due insiemi di radici. Allora $\Phi$ è la loro unione disgiunta.

*I due insiemi sono ortogonali.* Sia $\alpha \in \Phi_I$ e $\beta \in \Phi_J$. La coradice $h_\alpha$ sta in $[L_\alpha, L_{-\alpha}] \subseteq I$, poiché $L_\alpha \subseteq I$ e $I$ è un ideale. Quindi $[h_\alpha, L_\beta] \subseteq [I, J] = 0$. Ma $h_\alpha$ agisce su $L_\beta$ come $\beta(h_\alpha) = \langle\beta, \alpha\rangle$. Quindi $(\beta, \alpha) = 0$.

*I due insiemi non sono vuoti.* Supponiamo che $\Phi_I$ sia vuoto. Allora $I \subseteq H$, e ogni $L_\beta$ sta in $J$. Per $x \in I$ si ha $\beta(x)L_\beta = [x, L_\beta] \subseteq [I, J] = 0$ per ogni $\beta \in \Phi$. Le radici generano $H^*$, quindi $x = 0$ e $I = 0$, una contraddizione. Nello stesso modo $\Phi_J$ non è vuoto. Quindi $\Phi$ è riducibile.
:::

::: lean thm:rsys-simple-irreducible
:::

L'ideale dell'@eq:rsys-ideal contiene con $L_\alpha$ anche $L_{-\alpha}$ e $h_\alpha$, quindi contiene tutta l'algebra $S_\alpha \cong \mathfrak{sl}_2$ del @thm:rtsp-sl2-of-root. In generale, gli ideali semplici di $L$ corrispondono alle parti irriducibili di $\Phi$ (@exr:rsys-simple-irreducible).

::: example ex:rsys-so4-reducible ($\mathfrak{so}_4$ e $\mathfrak{sl}_3$)
Le quattro radici di $\mathfrak{so}_4$ formano $A_1 \times A_1$, che è riducibile. Le due parti danno i due ideali isomorfi a $\mathfrak{sl}_2$ dell'@ex:rtsp-so4. Seguiamo la dimostrazione. Siano $\Phi_1 = \{\pm(\varepsilon_1 - \varepsilon_2)\}$ e $\Phi_2 = \{\pm(\varepsilon_1 + \varepsilon_2)\}$ e poniamo $a_1 = E_{11} - E_{33}$ e $a_2 = E_{22} - E_{44}$. Per l'@eq:rtsp-classical-coroots lo spazio $H_1$ è generato da $a_1 - a_2$. Con i vettori radice della @prop:rtsp-classical-roots, l'@eq:rsys-ideal dà per $\Phi_1$ e per $\Phi_2$
$$ \begin{aligned} I &= \mathbb{C}(a_1 - a_2) \oplus \mathbb{C}(E_{12} - E_{43}) \oplus \mathbb{C}(E_{21} - E_{34}), \\ J &= \mathbb{C}(a_1 + a_2) \oplus \mathbb{C}(E_{14} - E_{23}) \oplus \mathbb{C}(E_{41} - E_{32}) . \end{aligned} $$
I vettori $\pm2\varepsilon_1$ e $\pm2\varepsilon_2$ non sono radici, quindi i vettori radice di $I$ commutano con quelli di $J$. Inoltre $\varepsilon_1 + \varepsilon_2$ è $0$ su $a_1 - a_2$, e $\varepsilon_1 - \varepsilon_2$ è $0$ su $a_1 + a_2$. Perciò $[I, J] = 0$. La forma di Killing è un multiplo di $\operatorname{tr}(xy)$, e questa è $0$ per $x \in I$ e $y \in J$. Poiché $L = I \oplus J$, si ha $J = I^{\perp}$. Da $I$, la seconda metà della dimostrazione restituisce $\Phi_I = \Phi_1$ e $\Phi_J = \Phi_2$.

Il sistema di radici $A_2$ è irriducibile, quindi $\mathfrak{sl}_3$ è semplice.
:::

::: pitfall pit:rsys-orthogonal-roots
Due radici ortogonali non rendono un sistema di radici riducibile. In $B_2$ la radice semplice $\alpha_1$ è ortogonale ad $\alpha_1 + 2\alpha_2$. La catena $\alpha_1$, $\alpha_2$, $\alpha_1 + 2\alpha_2$ le collega.
:::

::: check chk:rsys-irreducible
1. Un sistema di radici è l'unione ortogonale di $A_2$ e $B_2$. Trova il suo rango, il numero delle sue radici e il numero delle sue camere.
2. Esiste un sistema di radici con $10$ radici e rango $2$? Esiste uno con $10$ radici e rango $3$?
3. Sia $L$ semisemplice con $\dim H = 1$. Dimostra che $L$ è semplice.
:::
