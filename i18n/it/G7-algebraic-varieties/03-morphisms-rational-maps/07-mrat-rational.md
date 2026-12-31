---
title: Applicazioni razionali
source: content/G7-algebraic-varieties/03-morphisms-rational-maps/07-mrat-rational.md
source_hash: "43879bd3"
translator: agent
reviewed_by: ""
---

## Applicazioni definite quasi ovunque

La proiezione $[x : y : z] \mapsto [x : y]$ non è definita in $[0 : 0 : 1]$, e nessun'altra formula lì aiuta. Vogliamo comunque lavorarci. Su una varietà irriducibile questo non crea problemi: due insiemi aperti non vuoti si incontrano sempre, e un morfismo è determinato dai suoi valori su un aperto non vuoto.

::: definition def:mrat-rational-map (Applicazione razionale) {lean="none: Mathlib has no rational maps of quasi-projective varieties as classes of morphisms on open sets"}
Sia $X$ irriducibile e $Y$ una qualsiasi varietà quasi-proiettiva. Consideriamo le coppie $(U, \varphi)$ formate da un aperto non vuoto $U \subseteq X$ e un morfismo $\varphi : U \to Y$. Due coppie $(U, \varphi)$ e $(V, \psi)$ sono equivalenti se $\varphi = \psi$ su $U \cap V$. Una **applicazione razionale** $X \dashrightarrow Y$ è una classe di equivalenza di queste coppie. Una *funzione razionale* su $X$ è un'applicazione razionale $X \dashrightarrow \mathbb{A}^1$.
:::

La relazione è transitiva. Se $\varphi = \psi$ su $U \cap V$ e $\psi = \chi$ su $V \cap W$, allora $\varphi = \chi$ su $U \cap V \cap W$. Questo insieme è denso in $U \cap W$, quindi $\varphi = \chi$ su $U \cap W$ per la @prop:mrat-graph.

::: definition def:mrat-domain (Dominio di definizione) {lean="none: Mathlib has no rational maps of quasi-projective varieties, so their domains of definition have no statement there"}
Il **dominio di definizione** di un'applicazione razionale $\varphi : X \dashrightarrow Y$ è l'unione degli aperti $U$ di *tutte* le coppie $(U, \varphi_U)$ della sua classe. Si scrive $\operatorname{dom} \varphi$.
:::

I morfismi $\varphi_U$ coincidono dove si sovrappongono, quindi formano insieme un unico morfismo $\operatorname{dom} \varphi \to Y$. È il rappresentante più grande. Per trovare il dominio, una sola formula non basta. Contano tutti i rappresentanti, come mostra l'applicazione della @sec:mrat-opening dalla circonferenza a $\mathbb{P}^1$. Il suo dominio è tutta la circonferenza.

::: example ex:mrat-domain (Il dominio di x/y sul cono xw = yz)
Sia $X = V(xw - yz) \subseteq \mathbb{A}^4$, che è irriducibile: il polinomio $xw - yz$ è lineare in $x$ con coefficienti primi tra loro $w$ e $-yz$, quindi è irriducibile. Sia $f$ la funzione razionale $x/y = z/w$ dell'@ex:mrat-two-formulas. Il suo dominio contiene $U = D(y) \cup D(w)$. Non contiene alcun altro punto. Consideriamo prima $p = (a, 0, b, 0)$ con $a \ne 0$ oppure $b \ne 0$. La funzione razionale $g = y/x = w/z$ è regolare vicino a $p$ con $g(p) = 0$. Se $f$ fosse regolare in $p$, allora $fg = 1$ vicino a $p$, ma $f(p)g(p) = 0$. I punti $p$ di questo tipo hanno l'origine nella loro chiusura, e il complementare del dominio è chiuso. Quindi nemmeno l'origine appartiene al dominio, e $\operatorname{dom} f = U$.
:::

## Il campo delle funzioni

::: definition def:mrat-function-field (Campo delle funzioni) {lean="none: Mathlib has no rational functions on a quasi-projective variety, so the function field as a set of classes of functions is not there"}
Sia $X$ una varietà quasi-proiettiva irriducibile. Il **campo delle funzioni di una varietà** $X$ è l'insieme $k(X)$ delle funzioni razionali su $X$, con la somma e il prodotto delle funzioni.
:::

È un campo: se $f \ne 0$, allora $1/f$ è regolare sull'aperto non vuoto dove $f$ è regolare e non è $0$. Per la parte 3 della proposizione successiva possiamo calcolare $k(X)$ su un aperto affine.

::: proposition prop:mrat-function-field (Calcolo del campo delle funzioni) {lean="none: Mathlib has no function field of a quasi-projective variety, so its identification with the field of fractions of k[X] has no statement there"}
1. Se $X$ è affine e irriducibile, allora $k(X)$ è il campo delle frazioni di $k[X]$.
2. Se $X \subseteq \mathbb{P}^n$ è irriducibile e proiettiva, allora $k(X)$ è l'insieme dei quozienti $G/H$ di forme dello stesso grado con $H \notin I(X)$, dove $G/H = G'/H'$ se $GH' - G'H \in I(X)$.
3. Se $X$ è irriducibile e quasi-proiettiva e $U \subseteq X$ è aperto e non vuoto, allora $k(U) = k(X)$.
:::

::: proof
1. Poiché $X$ è irriducibile, $k[X]$ è un dominio. Una frazione $g/h$ con $h \ne 0$ è una funzione regolare su $D(h) \ne \emptyset$. È $0$ come funzione razionale solo se $g = 0$, per il @lem:mrat-continuous. Ogni funzione razionale è un quoziente $g/h$ su qualche aperto non vuoto, per la @def:mrat-regular.
2. Per la @def:mrat-regular ogni funzione razionale è un quoziente di questo tipo su un aperto non vuoto. Due quozienti sono uguali su un insieme denso esattamente quando $GH' - G'H$ si annulla su un sottoinsieme denso di $X$, e allora si annulla su tutta $X$.
3. Per la @def:mrat-rational-map una funzione razionale non cambia quando la si restringe a un aperto non vuoto più piccolo. Un aperto non vuoto di $U$ è un aperto di $X$, quindi tutti e due i campi sono formati dalle stesse classi.
:::

Quindi $k(\mathbb{A}^n) = k(\mathbb{P}^n) = k(x_1, \dots, x_n)$, con $x_i/x_0$ al posto di $x_i$ per $\mathbb{P}^n$. In ogni caso $k(X)$ è un'estensione di $k$ finitamente generata. Gli anelli locali $\mathcal{O}_{X,p}$ sono sottoanelli di $k(X)$: contengono le funzioni il cui dominio contiene $p$.

## Applicazioni dominanti ed estensioni di campi

Le applicazioni razionali non sempre si possono comporre, perché l'immagine della prima potrebbe stare fuori dal dominio della seconda. Un'applicazione con immagine densa non ha questo problema.

::: definition def:mrat-dominant (Applicazione razionale dominante) {lean="none: Mathlib has no rational maps of quasi-projective varieties, so dominant rational maps have no statement there"}
Un'applicazione razionale $\varphi : X \dashrightarrow Y$ è una **applicazione razionale dominante** se l'immagine di $\operatorname{dom} \varphi$ è densa in $Y$.
:::

Se $X$ è irriducibile e $\varphi$ è dominante, allora $Y$ è irriducibile, come chiusura di un insieme irriducibile. Per un'applicazione razionale $\psi : Y \dashrightarrow Z$ l'immagine di $\varphi$ incontra $\operatorname{dom} \psi$. Quindi la composizione $\psi \circ \varphi$ è definita su un sottoinsieme aperto non vuoto di $X$. Se anche $\psi$ è dominante, lo è anche $\psi \circ \varphi$. Il motivo è che l'immagine di $\varphi$ incontra l'aperto $\operatorname{dom} \psi$ in un sottoinsieme denso, e l'applicazione continua $\psi$ lo manda in un sottoinsieme denso di $Z$. In particolare una funzione razionale $g$ su $Y$ ha un pullback $\varphi^*g = g \circ \varphi$ in $k(X)$. Così si ottiene un omomorfismo di $k$-algebre $\varphi^* : k(Y) \to k(X)$. È iniettivo, poiché $k(Y)$ è un campo.

::: theorem thm:mrat-function-fields (Applicazioni razionali e campi delle funzioni) {lean="none: Mathlib has no rational maps and no function fields of quasi-projective varieties, so the bijection with homomorphisms of fields has no statement there"}
Siano $X$ e $Y$ varietà quasi-proiettive irriducibili. L'applicazione $\varphi \mapsto \varphi^*$ è una biiezione dalle applicazioni razionali dominanti $X \dashrightarrow Y$ agli omomorfismi di $k$-algebre $k(Y) \to k(X)$. Soddisfa $(\psi \circ \varphi)^* = \varphi^* \circ \psi^*$.
:::

::: proof
L'ultima formula è $h \circ (\psi \circ \varphi) = (h \circ \psi) \circ \varphi$. Né i campi delle funzioni né le applicazioni razionali dominanti cambiano quando si sostituisce $Y$ con un sottoinsieme aperto non vuoto. Quindi possiamo supporre che $Y$ sia un sottoinsieme chiuso di un qualche $\mathbb{A}^m$ (@prop:mrat-affine-basis). Siano $y_1, \dots, y_m \in k[Y]$ le coordinate.

*Iniettività.* Le coordinate di $\varphi$ sul suo dominio sono le funzioni razionali $\varphi^*y_1, \dots, \varphi^*y_m$. Quindi $\varphi^*$ determina $\varphi$.

*Suriettività.* Sia $\alpha : k(Y) \to k(X)$ un omomorfismo di $k$-algebre. Ognuna delle funzioni razionali $\alpha(y_1), \dots, \alpha(y_m)$ è regolare su un sottoinsieme aperto non vuoto di $X$. Sia $U$ l'intersezione di questi insiemi. È non vuoto, perché $X$ è irriducibile. L'algebra $k[Y]$ è generata dalle $y_i$, quindi $\alpha$ la manda in $\mathcal{O}_X(U)$. Per la @prop:mrat-to-affine esiste un morfismo $\varphi : U \to Y$ con $\varphi^*g = \alpha(g)$ per ogni $g \in k[Y]$.

Mostriamo che $\varphi$ è dominante. Se una funzione $g \in k[Y]$ si annulla su $\varphi(U)$, allora $\alpha(g) = \varphi^*g = 0$. L'omomorfismo $\alpha$ è iniettivo, poiché $k(Y)$ è un campo. Quindi $g = 0$. Quindi nessun chiuso diverso da $Y$ contiene $\varphi(U)$. Infine $\varphi^*$ e $\alpha$ coincidono su $k[Y]$, e quindi anche sulle frazioni.
:::

Per esempio, l'applicazione $t \mapsto t^2$ di $\mathbb{A}^1$ in sé è dominante, e il suo pullback manda $k(t)$ su $k(t^2)$. Questo non è tutto $k(t)$, quindi l'applicazione non ha inversa razionale.

Le frecce cambiano direzione, come nel @thm:avar-pullback (@fig:mrat-triangle). Gli omomorfismi di anelli $k[Y] \to k[X]$ corrispondono alle applicazioni polinomiali, e gli omomorfismi di campi $k(Y) \to k(X)$ alle applicazioni razionali dominanti.

::: figure fig:mrat-triangle {fig=g7-mrat-triangle width=0.8}
Applicazioni razionali dominanti $X \dashrightarrow Y \dashrightarrow Z$ e gli omomorfismi dei campi delle funzioni. Le applicazioni sono in alto e i loro pullback in basso. Le frecce lunghe sono le composizioni.
:::

## Varietà birazionali

::: definition def:mrat-birational (Equivalenza birazionale) {lean="none: Mathlib has no rational maps of quasi-projective varieties and no composition of them, so birational equivalences have no statement there"}
Siano $X$ e $Y$ varietà quasi-proiettive irriducibili. Un'**equivalenza birazionale** è un'applicazione razionale dominante $\varphi : X \dashrightarrow Y$ che ammette un'applicazione razionale dominante $\psi : Y \dashrightarrow X$ con $\psi \circ \varphi = \mathrm{id}_X$ e $\varphi \circ \psi = \mathrm{id}_Y$ come applicazioni razionali. Se esiste un'equivalenza di questo tipo, $X$ e $Y$ sono *birazionali*.
:::

::: corollary cor:mrat-birational (Tre modi per essere birazionali) {lean="none: Mathlib has no rational maps and no function fields of quasi-projective varieties, so the three conditions have no statement there"}
Per varietà quasi-proiettive irriducibili $X$ e $Y$ le seguenti condizioni sono equivalenti.

1. $X$ e $Y$ sono birazionali.
2. I campi $k(X)$ e $k(Y)$ sono isomorfi come $k$-algebre.
3. Esistono aperti non vuoti $U \subseteq X$ e $V \subseteq Y$ isomorfi.
:::

::: proof
Per il @thm:mrat-function-fields, 1 e 2 sono equivalenti, e 3 implica 2 perché $k(U) = k(X)$ e $k(V) = k(Y)$ (@prop:mrat-function-field). Supponi 1, e siano $\varphi : X_1 \to Y$ e $\psi : Y_1 \to X$ le applicazioni sui loro domini. Poni
$$ U = \{ p \in X_1 : \varphi(p) \in Y_1 \} , \qquad V = \{ q \in Y_1 : \psi(q) \in X_1 \} . $$
Questi insiemi sono aperti e non vuoti. Su $U$ il morfismo $\psi \circ \varphi$ coincide con l'identità su un insieme denso, quindi $\psi(\varphi(p)) = p$ per ogni $p \in U$. Allora $\psi(\varphi(p)) \in X_1$, quindi $\varphi(p) \in V$. Quindi $\varphi(U) \subseteq V$, e nello stesso modo $\psi(V) \subseteq U$ e $\varphi \circ \psi = \mathrm{id}_V$. Quindi $\varphi : U \to V$ è un isomorfismo.
:::

::: pitfall pit:mrat-open-sets (Birazionale non è isomorfo)
Varietà birazionali possono avere punti e topologie diversi. Per esempio $\mathbb{A}^2$ e $\mathbb{P}^2$ sono birazionali, così come $\mathbb{A}^1$ e la cubica cuspidale. Un'equivalenza birazionale può anche mandare un'intera curva in un solo punto, come nella prossima sezione.
:::

::: check chk:mrat-rational
1. Qual è il dominio della funzione razionale $x/y$ su $\mathbb{A}^2$? Qual è il dominio di $[x : y] : \mathbb{A}^2 \dashrightarrow \mathbb{P}^1$?
2. Quale applicazione razionale dominante $\mathbb{A}^1 \dashrightarrow \mathbb{A}^1$ corrisponde all'omomorfismo $k(x) \to k(t)$ con $x \mapsto t + 1/t$?
3. L'inclusione $\mathbb{A}^1 \to \mathbb{A}^2$, $t \mapsto (t, 0)$, è un'applicazione razionale. Perché con questa applicazione la funzione $x/y$ non ha un pullback?
:::
