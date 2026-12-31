---
title: Superfici e campi di funzioni
source: content/G6-riemann-surfaces/08-algebraic-curves/05-acrv-equivalence.md
source_hash: "fea8ffbc"
translator: agent
reviewed_by: ""
---

Un'applicazione olomorfa tra superfici riporta indietro le funzioni. Questo trasforma le domande sulle superfici in domande sui campi. In questa sezione gli omomorfismi tra campi di funzioni sono *sopra $\mathbb{C}$*: mandano ogni costante in se stessa. Sono iniettivi, come tutti gli omomorfismi di campi.

::: proposition prop:acrv-field-maps (Applicazioni di superfici e applicazioni di campi) {lean="none: the proof uses that the function field is a finite extension, which rests on the degree of a holomorphic map that Mathlib does not have"}
Siano $X$ e $Y$ superfici di Riemann compatte.

1. Un'applicazione olomorfa $F \colon X \to Y$ non costante induce un omomorfismo $F^* \colon \mathcal{M}(Y) \to \mathcal{M}(X)$, $F^* h = h \circ F$, sopra $\mathbb{C}$. Se $E \colon Y \to Z$ è un'altra applicazione di questo tipo, allora $(E \circ F)^* = F^* E^*$.
2. Il grado dell'estensione $\mathcal{M}(X)$ di $F^* \mathcal{M}(Y)$ è $\deg F$.
3. Ogni omomorfismo $\alpha \colon \mathcal{M}(Y) \to \mathcal{M}(X)$ sopra $\mathbb{C}$ è $F^*$ per esattamente un'applicazione olomorfa non costante $F$.
:::

::: proof
*Parte 1.* $F$ è suriettiva, quindi $h \circ F$ non è la costante $\infty$ ed è meromorfa. Le regole per somme, prodotti e composizioni sono chiare.

*Parte 2.* Sia $f \in \mathcal{M}(Y)$ di grado $m \geq 1$. Allora $F^* f = f \circ F$ ha grado $m \deg F$. Per il @thm:acrv-finite-extension $\mathcal{M}(X)$ ha grado $m \deg F$ su $\mathbb{C}(F^* f)$, e $F^* \mathcal{M}(Y)$ ha grado $m$ su questo campo. La legge della torre (@thm:fld-tower) dà il quoziente $\deg F$.

*Parte 3, esistenza.* Sia $g$ il genere di $Y$ e sia $D = (2g + 1) q$ per un punto $q \in Y$. Poiché $1 \in L(D)$, esiste una base $f_0 = 1, f_1, \dots, f_n$ di $L(D)$, con $n \geq 1$. Per il @thm:acrv-very-ample $\varphi_D = (1 : f_1 : \dots : f_n)$ è un embedding di $Y$ in $\mathbb{P}^n$ con immagine $C$. Sia $u_j = \alpha(f_j)$. Queste sono funzioni meromorfe su $X$, e $\psi = (1 : u_1 : \dots : u_n)$ si estende a un'applicazione olomorfa $X \to \mathbb{P}^n$, come nella parte 1 del @thm:divl-linear-system-map. Se un polinomio omogeneo $G$ si annulla su $C$, allora $G(1, f_1, \dots, f_n) = 0$ in $\mathcal{M}(Y)$. Applica $\alpha$: $G(1, u_1, \dots, u_n) = 0$ in $\mathcal{M}(X)$, quindi $G$ si annulla su $\psi(X)$. Per la parte 1 del @thm:acrv-algebraic, $\psi(X) \subseteq C$. Quindi $F = \varphi_D^{-1} \circ \psi$ è un'applicazione olomorfa $X \to Y$, con $f_j \circ F = u_j$ per ogni $j$. Qui $f_1$ non è costante, quindi $u_1$ non è costante, poiché $\alpha$ è iniettivo e fissa le costanti. Quindi $F$ non è costante. Per il @cor:acrv-rational-functions ogni $h \in \mathcal{M}(Y)$ è un'espressione razionale in $f_1, \dots, f_n$. Gli omomorfismi $F^*$ e $\alpha$ coincidono sulle $f_j$ e su $\mathbb{C}$, quindi sono uguali.

*Parte 3, unicità.* Sia $F^* = E^*$ e supponi che $F(p) \neq E(p)$ per qualche $p \in X$. Per il @lem:acrv-values esiste un $h \in \mathcal{M}(Y)$ con valori finiti distinti in questi due punti. Allora $h \circ F \neq h \circ E$: contraddizione.
:::

::: example ex:acrv-subfield (Un'applicazione di grado 2)
Sia $X$: $y^2 = x^6 - 1$, di genere $2$, e $Y$: $v^2 = u^3 - 1$, di genere $1$. Prendi $\alpha(u) = x^2$ e $\alpha(v) = y$. L'equazione di $Y$ si trasforma nell'equazione di $X$, quindi $\alpha$ è un omomorfismo dei campi. Corrisponde all'applicazione $F(x, y) = (x^2, y)$. Gli elementi $1, x$ formano una base di $\mathcal{M}(X)$ su $\mathbb{C}(x^2, y)$, quindi $\deg F = 2$. Per la formula di Riemann-Hurwitz (@eq:brc-riemann-hurwitz) $F$ ha $2$ punti di ramificazione, poiché $2 = 2 \cdot 0 + 2$. Sono i punti $(0, \pm i)$.
:::

::: theorem thm:acrv-equivalence (Superfici e i loro campi) {lean="none: the proof uses the maps of surfaces and of fields and the construction of a surface from a field of transcendence degree 1, which Mathlib does not have"}
1. Due superfici di Riemann compatte $X$ e $Y$ sono biolomorfe se e solo se $\mathcal{M}(X)$ e $\mathcal{M}(Y)$ sono isomorfi sopra $\mathbb{C}$. L'applicazione $F \mapsto F^*$ è una biiezione dalle applicazioni biolomorfe $X \to Y$ agli isomorfismi $\mathcal{M}(Y) \to \mathcal{M}(X)$ sopra $\mathbb{C}$.
2. Sia $P \in \mathbb{C}[x, y]$ irriducibile di grado $n \geq 1$ in $y$, e sia $X_P$ la sua superficie del @thm:brc-algebraic-function. Allora $\mathcal{M}(X_P) \cong \mathbb{C}(x)[y]/(P)$.
3. Ogni superficie di Riemann compatta è biolomorfa a una superficie $X_P$.
:::

::: proof
*Parte 1.* Se $F$ è biolomorfa con inversa $E$, allora $F^* E^* = (E \circ F)^*$ e $E^* F^*$ sono applicazioni identità. Viceversa, sia $\alpha \colon \mathcal{M}(Y) \to \mathcal{M}(X)$ un isomorfismo. Per la @prop:acrv-field-maps, $\alpha = F^*$ e $\alpha^{-1} = E^*$. Allora $(E \circ F)^* = F^* E^*$ è l'identità, e lo è anche $(F \circ E)^*$. Per l'unicità $E \circ F$ e $F \circ E$ sono le applicazioni identità. Quindi $F$ è biolomorfa, ed è l'unica applicazione tale che $F^* = \alpha$.

*Parte 2.* Su $X_P$ la funzione $x$ ha grado $n$. Per tutti tranne un numero finito di $t$, la sua fibra sopra $t$ è formata dai punti $(t, y_i)$ per le $n$ radici distinte $y_i$ di $P(t, y)$. Quindi $y$ assume $n$ valori distinti lì, e il @thm:acrv-primitive si applica con $f = x$ e $w = y$. Il polinomio irriducibile che si annulla in $(x, y)$ è $P$ a meno di un fattore costante, e l'@eq:acrv-field-quotient è l'enunciato.

*Parte 3.* Prendi $f$, $w$ e $P$ come nel @thm:acrv-primitive per $X$. Una funzione non costante esiste per il @thm:hodg-functions-exist. Allora $\mathcal{M}(X) \cong \mathbb{C}(x)[y]/(P) \cong \mathcal{M}(X_P)$. Usa la parte 1.
:::

Questa è la forma algebrica del teorema di esistenza che la Sezione 2.6 ha lasciato aperto: ogni superficie di Riemann compatta è la superficie di una funzione algebrica. La corrispondenza inverte la direzione delle applicazioni (@fig:acrv-dictionary). Per esempio, siano $x, y$ le coordinate affini sulla quartica di Klein con $z = 1$ e $\zeta = e^{2 \pi i/7}$. L'automorfismo $\alpha$ della @prop:brc-klein-automorphisms induce l'automorfismo $\alpha^*$ del campo di funzioni, con $x \mapsto \zeta^{-1} x$ e $y \mapsto \zeta^2 y$.

::: figure fig:acrv-dictionary {fig=g6-acrv-dictionary width=0.95}
Superfici a sinistra e i loro campi di funzioni a destra. Un'applicazione $F$ di grado $n$ da $X$ a $Y$ corrisponde a un omomorfismo $F^*$ nella direzione opposta, e $\mathcal{M}(X)$ è un'estensione della sua immagine di grado $n$. Una funzione di grado $n$ su $X$ è un'applicazione in $\mathbb{P}^1$, e corrisponde all'inclusione del campo $\mathbb{C}(f)$.
:::

Il Capitolo 2 prometteva anche che ogni superficie iperellittica ha un'equazione della forma nota.

::: proposition prop:acrv-hyperelliptic-equation (Superfici con una funzione di grado 2) {lean="none: the proof uses the function field of a compact surface and the genus, which Mathlib does not have"}
Sia $X$ una superficie di Riemann compatta di genere $g$ con una funzione $f$ di grado $2$. Allora $X$ è biolomorfa alla superficie $y^2 = h(x)$ della @prop:brc-hyperelliptic-genus per un polinomio $h$ con radici distinte, di grado $2g + 1$ o $2g + 2$. L'applicazione biolomorfa manda $f$ in $x$.
:::

::: proof
Per il @thm:acrv-finite-extension, $1, w$ è una base di $\mathcal{M}(X)$ su $\mathbb{C}(f)$ per qualche $w$, e $w^2 + b(f) w + c(f) = 0$. Sostituisci $w$ con $w + \frac{1}{2} b(f)$. Allora $w^2 = r(f)$ con $r \in \mathbb{C}(t)$. Moltiplica $w$ per una funzione razionale di $f$: il denominatore di $r$ e tutti i quadrati di fattori lineari si possono eliminare. Quindi $w^2 = h(f)$, dove $h$ è un polinomio con radici distinte. Non è costante, poiché $w \notin \mathbb{C}(f)$. Il polinomio $y^2 - h(x)$ è irriducibile, poiché $h$ non è un quadrato in $\mathbb{C}(x)$. Quindi $\mathcal{M}(X) \cong \mathbb{C}(x)[y]/(y^2 - h(x))$. Sulla superficie $X_h$ di $y^2 = h(x)$, $x$ ha grado $2$ e $y$ assume due valori $\pm \sqrt{h(t)}$ su una fibra generica, quindi $\mathcal{M}(X_h)$ è lo stesso campo. L'isomorfismo manda $f$ in $x$, ed è indotto da un'applicazione biolomorfa $X_h \to X$. Per la @prop:brc-hyperelliptic-genus il genere di $X_h$ è $\lceil \deg h/2 \rceil - 1$, ed è $g$.
:::

::: check chk:acrv-equivalence
1. Quale applicazione olomorfa $\mathbb{P}^1 \to \mathbb{P}^1$ corrisponde all'omomorfismo $\mathbb{C}(z) \to \mathbb{C}(z)$ sopra $\mathbb{C}$ con $z \mapsto z^3 + 1$, e qual è il suo grado?
2. Sia $Y$ compatta e sia $\mathcal{M}(Y) \cong \mathbb{C}(z)$ sopra $\mathbb{C}$. Che cos'è $Y$?
3. La coniugazione complessa dei coefficienti è un omomorfismo $\mathbb{C}(z) \to \mathbb{C}(z)$. Perché non viene da un'applicazione olomorfa?
:::
