---
title: Pesi e sottoschemi chiusi
source: content/G13-schemes/07-proj/03-prj-examples.md
source_hash: "8cd1216a"
translator: agent
reviewed_by: ""
---

## Sottoschemi chiusi da ideali omogenei

Sia $I$ un ideale omogeneo di $S_\bullet$ e sia $f$ omogeneo di grado $d \ge 1$. Il quoziente $S_\bullet/I$ è graduato. La localizzazione conserva le successioni esatte, e lo fa anche il passaggio alla parte di grado $0$. Quindi
$$ (S_\bullet/I)_{(f)} = S_{(f)}/I_{(f)} , \qquad I_{(f)} = \{ a/f^m : m \ge 0, \ a \in I \cap S_{md} \} . $$ {#eq:prj-ideal-pieces}
Questi isomorfismi sono compatibili con le frazioni. Otteniamo così un morfismo $\operatorname{Proj} S_\bullet/I \to \operatorname{Proj} S_\bullet$ che è $\operatorname{Spec} S_{(f)}/I_{(f)} \to \operatorname{Spec} S_{(f)}$ su $D_+(f)$. È un'immersione chiusa con immagine $V_+(I)$. Diciamo che $I$ *definisce* questo sottoschema chiuso.

::: example ex:prj-two-ideals (Due ideali, un sottoschema)
In $S_\bullet = k[x, y]$ siano $I = (x)$ e $J = (x^2, xy)$. Allora $J \subsetneq I$, perché $x \notin J$. Su $D_+(x)$ entrambi contengono $x^2/x^2 = 1$, quindi lì tutti e due i sottoschemi sono vuoti. Su $D_+(y)$ sia $u = x/y$. Allora $I_{(y)} = (u)$ e $J_{(y)} = (u^2, u) = (u)$. Quindi $I$ e $J$ definiscono lo stesso sottoschema di $\mathbb{P}^1_k$, il punto ridotto $(0 : 1)$. Nel piano $\operatorname{Spec} k[x, y]$ gli ideali definiscono sottoschemi diversi. Il secondo ha una direzione tangente in più nell'origine (@fig:prj-saturation), e l'origine è proprio ciò che $\operatorname{Proj}$ omette.
:::

::: figure fig:prj-saturation {fig=g13-prj-saturation width=0.95}
Gli ideali $(x)$ e $(x^2, xy)$. A sinistra e al centro: i sottoschemi del piano differiscono solo nell'origine, dove il secondo ha una funzione nilpotente $x$. A destra: in $\mathbb{P}^1$ entrambi danno lo stesso punto ridotto.
:::

## Coordinate con pesi

Sia $A$ un anello e siano $a_0, \dots, a_n \ge 1$ interi. Lo **spazio proiettivo pesato** $\mathbb{P}_A(a_0, \dots, a_n)$ è $\operatorname{Proj} A[x_0, \dots, x_n]$ con $\deg x_i = a_i$ e gli elementi di $A$ in grado $0$. Gli insiemi $D_+(x_i)$ lo ricoprono. Su un campo algebricamente chiuso $k$ i suoi punti a valori in $k$ sono i vettori non nulli, dove $(x_0, \dots, x_n)$ e $(\lambda^{a_0}x_0, \dots, \lambda^{a_n}x_n)$ con $\lambda \in k^\times$ sono lo stesso punto. Omettiamo la dimostrazione e non la usiamo.

Per confrontare questi spazi cambiamo la graduazione. Per $d \ge 1$ sia $S_\bullet^{(d)}$ l'anello graduato con $S_{nd}$ in grado $n$. Come anello è la parte di $S_\bullet$ nei gradi che sono multipli di $d$.

::: proposition prop:prj-veronese (Multipli di un grado) {lean="none: the proof is long and is left to a later pass"}
Per ogni anello graduato $S_\bullet$ e ogni $d \ge 1$ l'applicazione $\mathfrak{p} \mapsto \mathfrak{p} \cap S_\bullet^{(d)}$ è un isomorfismo $\operatorname{Proj} S_\bullet \cong \operatorname{Proj} S_\bullet^{(d)}$ di schemi su $S_0$. Manda $D_+(f)$ in $D_+(f^d)$.
:::

::: proof
Sia $f \in S_\bullet$ omogeneo di grado $e \ge 1$. Allora $D_+(f) = D_+(f^d)$ e $S_f = S_{f^d}$, quindi $S_{(f)} = S_{(f^d)}$. Un elemento di $S_{(f^d)}$ è della forma $a/f^{dm}$ con $a \in S_{dem}$, e $a$ e $f^d$ stanno in $S_\bullet^{(d)}$. Quindi $S_{(f^d)}$ è anche l'anello di $D_+(f^d) \subseteq \operatorname{Proj} S_\bullet^{(d)}$. Per $\mathfrak{p} \in D_+(f)$ la frazione $a/f^{dm}$ appartiene a $\mathfrak{p}S_f$ esattamente quando $a \in \mathfrak{p} \cap S_\bullet^{(d)}$, e quindi sui punti l'isomorfismo è $\mathfrak{p} \mapsto \mathfrak{p} \cap S_\bullet^{(d)}$. Queste identità rispettano le frazioni, e $f^dg^d = (fg)^d$, quindi si incollano in un isomorfismo sull'unione degli insiemi $D_+(f^d)$. Questa unione è tutto $\operatorname{Proj} S_\bullet^{(d)}$, perché $D_+(g) = D_+(g^d)$ per ogni $g \in S_\bullet^{(d)}$ omogeneo.
:::

::: proposition prop:prj-weighted (Un piano con pesi è un cono) {lean="none: the proof is long and is left to a later pass"}
Sia $A$ un anello. Lo spazio proiettivo pesato $\mathbb{P}_A(1, 1, 2)$ è isomorfo su $A$ al sottoschema chiuso di $\mathbb{P}^3_A$ definito da $xz - y^2$, dove $x, y, z, w$ sono le coordinate.
:::

::: proof
Sia $S_\bullet = A[u, v, w]$ con gradi $1, 1, 2$. I monomi $u^iv^jw^l$ con $i + j$ pari sono una base di $S_\bullet^{(2)}$ su $A$. Ogni monomio di questo tipo è un prodotto degli elementi $u^2, uv, v^2, w$, che hanno grado $1$ in $S_\bullet^{(2)}$. Quindi l'omomorfismo di $A$-algebre graduate
$$ \Phi : A[x, y, z, w] \to S_\bullet^{(2)} , \qquad x \mapsto u^2 , \quad y \mapsto uv , \quad z \mapsto v^2 , \quad w \mapsto w $$ {#eq:prj-weighted}
è suriettivo, e $xz - y^2$ sta nel suo nucleo. Modulo $xz - y^2$ ogni polinomio è una combinazione dei monomi $x^az^bw^l$ e $x^ayz^bw^l$. Le loro immagini sono $u^{2a}v^{2b}w^l$ e $u^{2a + 1}v^{2b + 1}w^l$, che sono monomi distinti. Quindi la combinazione va in $0$ solo se è $0$, e il nucleo è $(xz - y^2)$. L'affermazione segue dalla @prop:prj-veronese e dall'@eq:prj-ideal-pieces.
:::

La dimostrazione non richiede ipotesi su $A$. Senza $w$ mostra che $\mathbb{P}^1_A$ è isomorfo alla conica $xz = y^2$ in $\mathbb{P}^2_A$. Con $w$ si ottiene il cono su questa conica (@fig:prj-weighted). Il suo vertice $u = v = 0$ è una copia di $\operatorname{Spec} A$, e su un campo è un punto. Gli altri pezzi sono piani: $D_+(u) = \operatorname{Spec} A[v/u, w/u^2]$, e $D_+(v)$ è analogo. Il pezzo intorno al vertice è $\operatorname{Spec} A[u^2/w, uv/w, v^2/w]$.

::: figure fig:prj-weighted {fig=g13-prj-weighted width=0.95}
Il piano $\mathbb{P}(1, 1, 2)$ come cono $xz = y^2$. A sinistra: le curve $v = cu$ del piano con pesi passano tutte per il punto $u = v = 0$. A destra: sono le rette del cono per il suo vertice.
:::

## Quali ideali definiscono lo stesso sottoschema

D'ora in poi sia $S_\bullet$ generato su $S_0$ da un numero finito di elementi $x_0, \dots, x_n$ di grado $1$. L'anello $S_0$ è arbitrario. Gli insiemi $D_+(x_i)$ ricoprono $\operatorname{Proj} S_\bullet$, e scriviamo $S_{(i)}$ e $I_{(i)}$ per $S_{(x_i)}$ e $I_{(x_i)}$.

::: definition def:prj-saturation (Saturazione)
La **saturazione di un ideale omogeneo** $I$ di $S_\bullet$ è
$$ I^{\mathrm{sat}} = \{ a \in S_\bullet : S_+^N a \subseteq I \text{ per qualche } N \ge 0 \} . $$ {#eq:prj-saturation}
L'ideale $I$ è *saturato* se $I = I^{\mathrm{sat}}$.
:::

::: lean def:prj-saturation
:::

È un ideale con $I \subseteq I^{\mathrm{sat}}$. È omogeneo, perché $S_+^N$ è generato da elementi omogenei $b$, e $ba \in I$ implica $ba_m \in I$ per ogni componente $a_m$ di $a$. Gli elementi di grado $0$ sono ammessi: in $\mathbb{Z}[x_0, \dots, x_n]$ l'ideale $(2x_0, \dots, 2x_n)$ ha saturazione $(2)$. Abbiamo
$$ a \in I^{\mathrm{sat}} \iff \text{per ogni } i \text{ esiste un } N \text{ con } x_i^Na \in I . $$ {#eq:prj-saturation-charts}
Da sinistra a destra questo vale per definizione. Viceversa si prende un unico $N$ per tutti gli $n + 1$ indici. L'ideale $S_+^{(n + 1)N}$ è generato dai monomi di grado $(n + 1)N$ negli $x_i$, e ciascuno di essi è divisibile per qualche $x_i^N$.

::: theorem thm:prj-saturation (Sottoschemi chiusi e ideali saturati) {lean="none: the proof is long and is left to a later pass"}
Sia $S_\bullet$ generato su $S_0$ da un numero finito di elementi $x_0, \dots, x_n$ di grado $1$.

1. Ogni sottoschema chiuso di $\operatorname{Proj} S_\bullet$ è definito da un ideale omogeneo.
2. Due ideali omogenei $I$ e $J$ definiscono lo stesso sottoschema chiuso esattamente quando $I^{\mathrm{sat}} = J^{\mathrm{sat}}$. Quindi i sottoschemi chiusi di $\operatorname{Proj} S_\bullet$ corrispondono agli ideali omogenei saturati.
3. Se $I \cap S_m = J \cap S_m$ per ogni $m$ sufficientemente grande, allora $I$ e $J$ definiscono lo stesso sottoschema. Il viceversa vale se $S_0$ è noetheriano.
:::

::: proof
*Frazioni.* Sia $a \in S_m$. Mostriamo
$$ a/x_i^m \in I_{(i)} \iff x_i^Na \in I \text{ per qualche } N . $$ {#eq:prj-chart-test}
Se $a/x_i^m = b/x_i^l$ con $b \in I \cap S_l$, allora $x_i^r(x_i^la - x_i^mb) = 0$ per qualche $r$, quindi $x_i^{r + l}a \in I$. Viceversa, $a/x_i^m = x_i^Na/x_i^{m + N}$. Dall'@eq:prj-saturation-charts ricaviamo, per ogni ideale omogeneo $I$ e ogni $a \in S_m$,
$$ a \in I^{\mathrm{sat}} \iff a/x_i^m \in I_{(i)} \text{ per } i = 0, \dots, n . $$ {#eq:prj-sat-test}

*Parte 2.* Il sottoschema determina gli ideali $I_{(i)}$ (@thm:fpr-closed-affine) e per l'@eq:prj-sat-test essi determinano $I^{\mathrm{sat}}$. Viceversa, $I$ e $I^{\mathrm{sat}}$ definiscono lo stesso sottoschema. Abbiamo $I_{(i)} \subseteq (I^{\mathrm{sat}})_{(i)}$ e l'@eq:prj-sat-test dà l'inclusione opposta. In particolare $(I^{\mathrm{sat}})^{\mathrm{sat}} = I^{\mathrm{sat}}$.

*Parte 1.* Sia $Z$ un sottoschema chiuso e sia $\mathfrak{a}_i \subseteq S_{(i)}$ l'ideale di $Z \cap D_+(x_i)$. Sia $I$ la somma diretta dei gruppi
$$ I_m = \{ a \in S_m : a/x_i^m \in \mathfrak{a}_i \text{ per } i = 0, \dots, n \} . $$ {#eq:prj-ideal-of-z}
Per $b \in S_l$ si ha $ba/x_i^{l + m} = (b/x_i^l)(a/x_i^m)$, quindi $I$ è un ideale omogeneo. Per costruzione $I_{(i)} \subseteq \mathfrak{a}_i$. Mostriamo l'uguaglianza. Sia $a/x_i^m \in \mathfrak{a}_i$ e sia $j$ un indice qualsiasi. Su $D_+(x_ix_j)$ gli ideali $\mathfrak{a}_i$ e $\mathfrak{a}_j$ generano lo stesso ideale, l'ideale di $Z$. Contiene $a/x_j^m = (a/x_i^m)(x_i/x_j)^m$. L'anello di $D_+(x_ix_j)$ è $S_{(j)}$ con $x_i/x_j$ invertito (per il @thm:prj-proj, parte 2). Quindi esiste un $N_j$ tale che
$$ (x_i/x_j)^{N_j} \cdot a/x_j^m \in \mathfrak{a}_j . $$ {#eq:prj-extend}
Sia $N$ il massimo degli $n + 1$ numeri $N_j$. Allora $x_i^Na/x_j^{m + N} \in \mathfrak{a}_j$ per ogni $j$, quindi $x_i^Na \in I$ e $a/x_i^m \in I_{(i)}$.

*Parte 3.* Supponi che $I$ e $J$ coincidano in tutti i gradi $m \ge N$. Allora $S_+^NI \subseteq J$, perché un elemento della parte sinistra ha solo componenti di grado almeno $N$, e queste stanno in $I$. Quindi $I \subseteq J^{\mathrm{sat}}$, e per simmetria $I^{\mathrm{sat}} = J^{\mathrm{sat}}$. Per il viceversa confrontiamo $I$ con $I^{\mathrm{sat}}$. Se $S_0$ è noetheriano, allora lo è anche $S_\bullet$, e $I^{\mathrm{sat}}$ ha un numero finito di generatori omogenei, di grado al più $r$. Esiste un $N$ con $S_+^NI^{\mathrm{sat}} \subseteq I$. Per $m \ge r + N$ un elemento di $I^{\mathrm{sat}}$ di grado $m$ è una somma di prodotti di un generatore e di un elemento di $S_+^N$. Quindi sta in $I$.
:::

I pezzi in numero finito danno un solo esponente $N$, ed è qui che si usa la finitezza. Anche il grado $1$ conta. In $k[x, y]$ con $\deg x = 1$ e $\deg y = 2$ prendi gli ideali $(x)$ e $(x^2)$. Su $D_+(x)$ entrambi contengono $1$. L'anello di $D_+(y)$ è $k[x^2/y]$, ed entrambi gli ideali vi danno $(x^2/y)$. Quindi definiscono lo stesso sottoschema. Ma sono tutti e due saturati, perché $y^Na \in (x^i)$ implica $a \in (x^i)$. L'elemento $x$ ha grado dispari, e nessuna frazione con una potenza di $y$ come denominatore può vederlo.

::: check chk:prj-examples
1. Trova la saturazione di $(x^2, xy)$ in $k[x, y, z]$, con tutte le variabili di grado $1$. Confronta con l'@ex:prj-two-ideals.
2. Quali ideali omogenei di $A[x_0, \dots, x_n]$ definiscono il sottoschema vuoto di $\mathbb{P}^n_A$?
3. Siano $\ell_1, \ell_2 \in k[x, y]$ forme lineari non multiple l'una dell'altra. Quale ideale saturato definisce il sottoschema ridotto di $\mathbb{P}^1_k$ formato dai loro due zeri?
4. Descrivi $\mathbb{P}_A(d, d, \dots, d)$ per $d \ge 1$.
:::
