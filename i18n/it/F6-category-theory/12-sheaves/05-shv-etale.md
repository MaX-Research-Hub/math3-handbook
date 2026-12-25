---
title: Lo spazio étalé
source: content/F6-category-theory/12-sheaves/05-shv-etale.md
source_hash: "ecc877e4"
translator: agent
reviewed_by: ""
---

Questa sezione incolla le spighe di un prefascio in un unico spazio su $X$. Le sue sezioni continue formano un fascio, e ogni fascio si ottiene così da uno spazio che attorno a ogni punto assomiglia alla base.

## I germi come punti

::: definition def:shv-etale (Spazio étalé)
Sia $F$ un prefascio su $X$. Il suo **spazio étalé** $\operatorname{Et}(F)$ è l'unione disgiunta delle spighe $F_x$ per $x \in X$, con l'applicazione $\pi \colon \operatorname{Et}(F) \to X$ che manda $F_x$ in $x$. La sua topologia ha come base gli insiemi $\{ [s]_x : x \in U \}$ per gli aperti $U$ e le sezioni $s \in F(U)$.
:::

::: lean def:shv-etale
:::

Questi insiemi formano una base. Se un germe $g$ sta negli insiemi di $s \in F(U)$ e di $t \in F(V)$, allora $g = [s]_x = [t]_x$, quindi $s$ e $t$ coincidono su un aperto $W$ intorno a $x$. L'insieme delle sezioni $s|_W$ contiene $g$ e sta in entrambi. Ogni sezione $s \in F(U)$ dà l'applicazione $\hat{s} \colon U \to \operatorname{Et}(F)$, $x \mapsto [s]_x$, con $\pi \circ \hat{s} = 1_U$. È continua, perché la controimmagine dell'insieme delle sezioni $t \in F(V)$ è l'insieme dei punti dove $s$ e $t$ hanno lo stesso germe, che è aperto per l'@eq:shv-germ.

L'applicazione $\pi$ è continua ed è un *omeomorfismo locale*: ogni germe ha un intorno aperto, l'insieme delle sezioni di qualche $s \in F(U)$, che $\pi$ manda biiettivamente sull'aperto $U$. Poiché $\pi$ manda gli insiemi aperti di base in insiemi aperti, questa biiezione è un [[homeomorphism|omeomorfismo]], con inversa $\hat{s}$.

## Fasci e omeomorfismi locali

Per un omeomorfismo locale $p \colon E \to X$, le sezioni $\Gamma(-, p)$ formano un fascio per la @prop:shv-continuous. Lo spazio étalé va nella direzione opposta, e le due costruzioni sono inverse l'una dell'altra sui fasci.

::: theorem thm:shv-etale-equivalence (I fasci sono omeomorfismi locali) {lean="none: Mathlib has the étalé space as a type but no topology on it, no proof that the projection is a local homeomorphism and no equivalence between sheaves and local homeomorphisms"}
Sia $X$ uno spazio.

1. Per un prefascio $F$ su $X$, le applicazioni $s \mapsto \hat{s}$ formano un morfismo $F \to \Gamma(-, \pi)$, ed è un isomorfismo esattamente quando $F$ è un fascio.
2. Per un omeomorfismo locale $p \colon E \to X$, l'applicazione che manda $e \in E$ nel germe in $p(e)$ di una sezione locale che passa per $e$ è un omeomorfismo $E \to \operatorname{Et}(\Gamma(-, p))$ su $X$.

Quindi $\mathsf{Sh}(X)$ è equivalente alla categoria degli omeomorfismi locali $E \to X$, con le applicazioni continue su $X$ come morfismi.
:::

::: proof
Per il punto 1, $\widehat{s|_V} = \hat{s}|_V$, quindi le applicazioni formano un morfismo in un fascio. Se è un isomorfismo, $F$ è un fascio. Sia $F$ un fascio. Le sezioni con gli stessi germi sono uguali per la @prop:shv-germs-equal, quindi $s \mapsto \hat{s}$ è iniettiva. Sia $\sigma \colon U \to \operatorname{Et}(F)$ una sezione continua e $x \in U$. Allora $\sigma(x) = [s]_x$ per un certo $s \in F(V)$, e $W_x = \sigma^{-1}(\text{insieme di } s) \cap V$ è un aperto attorno a $x$ su cui $\sigma = \hat{s}$. Queste sezioni locali coincidono sulle intersezioni per la @prop:shv-germs-equal, quindi si incollano in un $t \in F(U)$ con $\hat{t} = \sigma$.

Per il punto 2, ogni $e \in E$ ha un intorno aperto $V$ che $p$ manda omeomorficamente su un insieme aperto $U$, e $(p|_V)^{-1}$ è una sezione che passa per $e$. Due sezioni che passano per $e$ coincidono sull'aperto dei punti dove si incontrano, quindi il germe non dipende dalla scelta. Una sezione $s$ su $U$ con $s(x) = e$ manda un intorno aperto piccolo di $x$ in $V$, e lì coincide con $(p|_V)^{-1}$. Quindi ogni germe proviene da un unico punto di $E$. Gli insiemi aperti di base corrispondono agli insiemi $s(U)$, che sono aperti in $E$. Le due costruzioni sono funtoriali, e i punti 1 e 2 danno gli isomorfismi naturali dell'equivalenza.
:::

Il senso del teorema è che un fascio è uno spazio $\operatorname{Et}(F)$ su $X$ con la stessa forma locale di $X$. Le sue sezioni su $U$ sono le sezioni continue di $\pi$ su $U$.

## Fasci costanti e localmente costanti

Per un insieme $A$, le spighe del prefascio costante $P_A$ sono tutte $A$, e il germe di $a \in P_A(U)$ in ogni $x \in U$ è $a$. Quindi $\operatorname{Et}(P_A) = X \times A$, con gli aperti di base $U \times \{a\}$, la topologia prodotto con la topologia discreta su $A$.

::: definition def:shv-constant (Fasci costanti e localmente costanti)
Sia $A$ un insieme. Il **fascio costante** $\underline{A}$ su $X$ ha come sezioni su $U$ le funzioni localmente costanti $U \to A$, cioè le applicazioni continue con la topologia discreta su $A$. Un fascio $F$ è un **fascio localmente costante** quando ogni punto ha un intorno aperto $U$ tale che la restrizione di $F$ agli aperti di $U$ è isomorfa a un fascio costante.
:::

::: lean def:shv-constant
:::

Con $A$ discreto, $\underline{A} = C(-, A)$, quindi è un fascio per la @prop:shv-continuous. Quando $U$ ha le [[top-component|componenti]] $U_1, \dots, U_n$, tutte aperte, una funzione localmente costante è la scelta di un valore su ogni componente, e $\underline{A}(U) \cong A^n$. La @fig:shv-etale disegna lo spazio étalé di $\underline{\{0, 1\}}$ su $\mathbb{R}$.

::: figure fig:shv-etale {fig=f6-shv-etale width=0.95}
Lo spazio étalé del fascio costante con valore $\{0, 1\}$ su $\mathbb{R}$. A sinistra: lo spazio étalé è dato da due copie di $\mathbb{R}$, i fogli alle quote $0$ e $1$, con la proiezione su $\mathbb{R}$. Una sezione su $U = (0, 1) \cup (2, 3)$ sceglie un foglio su ciascuno dei due intervalli, quindi ci sono $2^2 = 4$ sezioni, e la figura ne disegna una. A destra: sull'insieme connesso $U = (0, 3)$ una sezione non può saltare da un foglio all'altro, perché il salto non è continuo. Quindi ci sono $2$ sezioni, i due fogli.
:::

::: example ex:shv-etale (Tre spazi étalé)
1. *Un rivestimento.* Per $p \colon \mathbb{R} \to S^1$, $p(t) = (\cos 2 \pi t, \sin 2 \pi t)$, ogni arco aperto $A \ne S^1$ ha come controimmagine un'unione disgiunta di intervalli aperti, ciascuno mandato omeomorficamente su $A$. Quindi $p$ è un omeomorfismo locale e, per il @thm:shv-etale-equivalence, il suo spazio étalé è di nuovo $\mathbb{R}$. Il suo fascio $F$ di sezioni ha $F(A) \cong \mathbb{Z}$ per ogni arco aperto $A \ne S^1$ e $F(S^1) = \varnothing$, come mostra la @fig:shv-covering. Quindi $F$ è localmente costante, ma non è costante, poiché $\underline{\mathbb{Z}}(S^1) = \mathbb{Z}$.
2. *Funzioni continue.* Lo spazio étalé del fascio $C$ su $\mathbb{R}$ non è [[hausdorff-space|di Hausdorff]]. I germi di $0$ e di $\max(0, x)$ in $0$ sono distinti, ma due aperti di base qualsiasi che li contengono si incontrano sopra i punti $x < 0$ vicini a $0$.
3. *Lo spazio span.* Nello spazio span, $\operatorname{Et}(P)$ per il prefascio costante $P$ con valore $\{0, 1\}$ ha $6$ punti, due sopra ciascun punto. Le sue sezioni continue su $\{a, b\}$ sono le $4$ coppie, come nella @fig:shv-equalizer.
:::

::: figure fig:shv-covering {fig=f6-shv-covering width=0.95}
Il fascio delle sezioni dell'elica $p \colon \mathbb{R} \to S^1$, $t \mapsto (\cos 2 \pi t, \sin 2 \pi t)$. A sinistra: l'elica sopra la circonferenza, e un arco $A$ della circonferenza con tre dei sollevamenti di $A$. A destra: la circonferenza tagliata nel punto $(1, 0)$, come gli angoli $\theta$ in $[0, 2 \pi)$. Su un arco che non contiene $(1, 0)$, le sezioni sono le funzioni $s_n(\theta) = \theta / (2 \pi) + n$ con $n \in \mathbb{Z}$. Quindi $F(A) \cong \mathbb{Z}$ per ogni arco aperto $A \ne S^1$. Seguire una sezione per un giro completo della circonferenza aggiunge $1$ a $n$, quindi $F(S^1) = \varnothing$.
:::

::: check chk:shv-etale
1. Quante sezioni ha $\underline{\{0, 1\}}$ su $(0, 1) \cup (1, 2) \cup (3, 4)$?
2. L'applicazione $\mathbb{R} \to \mathbb{R}$, $t \mapsto t^2$, è un omeomorfismo locale? E $\mathbb{R} \setminus \{0\} \to \mathbb{R}$, $t \mapsto t^2$?
3. Perché $\pi \colon \operatorname{Et}(F) \to X$ è un'applicazione aperta per ogni prefascio $F$?
:::
