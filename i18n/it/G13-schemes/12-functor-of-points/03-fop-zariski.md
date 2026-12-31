---
title: Fasci di Zariski
source: content/G13-schemes/12-functor-of-points/03-fop-zariski.md
source_hash: "3ade29c6"
translator: agent
reviewed_by: ""
---

## I punti si incollano

Sia $F$ un funtore contravariante dagli schemi su $S$ agli insiemi. Per un morfismo $g : T' \to T$ e $\xi \in F(T)$ scriviamo $g^\ast\xi \in F(T')$ per l'immagine di $\xi$, e $\xi|_{T'}$ se $g$ è l'inclusione di un sottoschema aperto. Quali funtori $F$ sono della forma $h_X$? Una condizione è facile da vedere. I morfismi si incollano, quindi anche gli elementi di $F(T)$ devono incollarsi (@fig:fop-sheaf).

::: definition def:fop-sheaf (Fascio di Zariski)
Il funtore $F$ è un **fascio di Zariski** se vale quanto segue per ogni schema $S$-esimile $T$ e ogni ricoprimento aperto $T = \bigcup_i T_i$. Per ogni famiglia $\xi_i \in F(T_i)$ con $\xi_i|_{T_i \cap T_j} = \xi_j|_{T_i \cap T_j}$ per tutti $i, j$ esiste esattamente un $\xi \in F(T)$ con $\xi|_{T_i} = \xi_i$ per ogni $i$.

Un funtore covariante $G$ sulle $k$-algebre è un *fascio di Zariski* se vale quanto segue per tutti gli $a_1, \dots, a_r$ che generano l'ideale unità di una $k$-algebra $A$. L'applicazione $G(A) \to \prod_i G(A_{a_i})$ è iniettiva. La sua immagine è l'insieme delle famiglie con $\xi_i = \xi_j$ in $G(A_{a_ia_j})$ per tutti $i, j$.
:::

::: lean def:fop-sheaf
:::

Quindi $F$ è un fascio su ogni schema $T$, e questi fasci sono compatibili. Per lo schema vuoto e il ricoprimento vuota la condizione dice che $F(\varnothing)$ ha un elemento. Per l'anello nullo prendiamo $r = 0$.

::: figure fig:fop-sheaf {fig=g13-fop-sheaf width=0.95}
Elementi di $F$ su tre aperti di $T$ che coincidono sulle intersezioni. I pezzi sono disegnati a diverse altezze per tenerli distinti. Se $F$ è un fascio di Zariski, allora sono le restrizioni di esattamente un elemento su $T$.
:::

::: proposition prop:fop-sheaf (Incolaggio dei punti)
1. Per un $S$-schema $X$ il funtore $h_X$ è un fascio di Zariski. Se $S = \operatorname{Spec} k$, allora $A \mapsto X(A)$ è un fascio di Zariski sulle $k$-algebre.
2. Sia $u : F \to G$ una trasformazione naturale di fasci di Zariski sugli $S$-spazi. Se $u$ è biiettiva su $T$ per tutti gli schemi affini $T$, allora è biiettiva per tutti gli $T$.
:::

::: proof
1. La prima affermazione è la @prop:lrs-glue-morphisms: i morfismi $T_i \to X$ si incollano in esattamente un morfismo $T \to X$, che rispetta i morfismi verso $S$. Per la seconda prendi $T = \operatorname{Spec} A$ e $T_i = D(a_i)$. Questi insiemi ricoprono $T$ esattamente quando gli $a_i$ generano l'ideale unità, e $D(a_i) \cap D(a_j) = D(a_ia_j)$.
2. *Iniettiva.* Siano $\xi, \xi' \in F(T)$ con la stessa immagine. Su ogni aperto affine di $T$ sono uguali, e questi aperti ricoprono $T$. Quindi $\xi = \xi'$. *Surgettiva.* Sia $\eta \in G(T)$. Per ogni aperto affine $V \subseteq T$ esiste esattamente un $\xi_V \in F(V)$ con $u(\xi_V) = \eta|_V$. Per l'unicità $\xi_V|_W = \xi_W$ per ogni affine $W \subseteq V$. Gli aperti affini $W \subseteq V \cap V'$ ricoprono $V \cap V'$, quindi $\xi_V$ e $\xi_{V'}$ coincidono lì. Quindi gli $\xi_V$ si incollano in un qualche $\xi \in F(T)$. Gli elementi $u(\xi)$ ed $\eta$ coincidono su ogni $V$, quindi sono uguali.
:::

Per il ragionamento della parte 2, un isomorfismo di fasci di Zariski su schemi affini si estende a tutti gli schemi $S$-esimili. Quindi un tale fascio è determinato dai suoi valori sugli schemi affini, con le loro applicazioni. Possiamo definire un funtore su tutti gli schemi e calcolare con gli anelli.

::: example ex:fop-not-sheaf (I vettori a meno di unità non si incollano)
Per uno schema $T$ sia $P(T)$ l'insieme delle coppie $(a, b)$ in $\Gamma(T, \mathcal{O}_T)^2$ tali che in ogni punto di $T$ una tra $a, b$ sia un'unità, a meno di moltiplicazione per unità di $\Gamma(T, \mathcal{O}_T)$. Sembra la retta proiettiva. Sia $B = \mathbb{Z}[\sqrt{-5}]$, $w = 1 + \sqrt{-5}$ e $\bar{w} = 1 - \sqrt{-5}$. Per l'@exr:schm-class-group la classe di $(2, w)$ su $D(2)$ e la classe di $(\bar{w}, 3)$ su $D(3)$ coincidono su $D(6)$, e nessun elemento di $P(\operatorname{Spec} B)$ si restringe a entrambi. Quindi $P$ non è un fascio di Zariski e non è il funtore di uno schema.
:::

## Pezzi aperti

La seconda condizione dice che $F$ è ricoperto da funtori di schemi. Per questo servono i sottofuntori aperti, senza conoscere uno spazio.

::: definition def:fop-open-subfunctor (Sottofuntore aperto) {lean="none: the definition is left to a later pass, with the results that use it"}
Un *sottofuntore* $F' \subseteq F$ dà un sottoinsieme $F'(T) \subseteq F(T)$ per ogni $T$ tale che $g^\ast$ manda $F'(T)$ in $F'(T')$ per ogni $g : T' \to T$. È un **sottofuntore aperto** se per ogni $T$ e ogni $\xi \in F(T)$ esiste un aperto $T_\xi \subseteq T$ con la seguente proprietà: per ogni morfismo $S$-esimile $g : T' \to T$
$$ g^\ast\xi \in F'(T') \iff g(T') \subseteq T_\xi . $$ {#eq:fop-open-subfunctor}
I sottofuntori aperti $F_i$ *ricoprono* $F$ se per ogni $T$ e $\xi \in F(T)$ gli aperti che appartengono agli $F_i$ ricoprono $T$.
:::

Quindi $T_\xi$ è il più grande aperto su cui $\xi$ appartiene a $F'$, e testano anche tutti i morfismi in $T$. Per $F = h_X$ e un sottoschema aperto $U \subseteq X$ il funtore $h_U$ è un sottofuntore aperto. Qui $\xi$ è un morfismo $T \to X$, e $T_\xi = \xi^{-1}(U)$.

::: lemma lem:fop-field-test (I campi testano un ricoprimento) {lean="none: the proof is long and is left to a later pass"}
Siano gli $F_i$ sottofuntori aperti di $F$. Coprono $F$ se e solo se $F(K) = \bigcup_i F_i(K)$ per ogni campo $K$ con un morfismo $\operatorname{Spec} K \to S$.
:::

::: proof
Supponi che la condizione sui campi valga. Sia $\xi \in F(T)$ e $t \in T$. La controimmagine di $\xi$ lungo $\operatorname{Spec}\kappa(t) \to T$ (@prop:schm-points) appartiene a $F_i(\kappa(t))$ per qualche $i$. Per l'@eq:fop-open-subfunctor il punto $t$ appartiene all'aperto di $F_i$. Viceversa, se gli $F_i$ ricoprono $F$, prendi $T = \operatorname{Spec} K$. Ha un solo punto, quindi uno degli aperti è $T$.
:::

Questo non contraddice il @pit:fop-fields. Gli $F_i$ sono aperti, e solo allora i campi decidono.

## Il teorema

Come in F6 chiamiamo $F$ [[representable-functor|rappresentabile]] se è isomorfo a $h_X$ per uno schema $S$-esimile $X$. Equivalentemente esiste un elemento universale $\xi \in F(X)$: per ogni $T$ e $\eta \in F(T)$ esiste esattamente un $g : T \to X$ con $g^\ast\xi = \eta$ (@prop:yon-universal). La @fig:fop-open-cover mostra la dimostrazione del teorema seguente.

::: theorem thm:fop-representable (Funtori con un ricoprimento per schemi)
Sia $F$ un fascio di Zariski su schemi $S$-esimili, e siano gli $F_i$ ($i \in I$) sottofuntori aperti che ricoprono $F$. Se ogni $F_i$ è rappresentato da uno schema $S$-esimile $X_i$, allora $F$ è rappresentato da uno schema $S$-esimile $X$. Gli $X_i$ sono sottoschemi aperti di $X$ che ricoprono $X$, e $X_i \cap X_j$ rappresenta il sottofuntore $F_i \cap F_j$.
:::

::: figure fig:fop-open-cover {fig=g13-fop-open-cover width=0.95}
Le due metà della dimostrazione. A sinistra: i pezzi $X_i$ vengono incollati lungo gli aperti $U_{ij}$ che rappresentano $F_i \cap F_j$. A destra: un elemento $\eta$ su $T$ seziona $T$ in aperti $T_i$, e ciascuno di essi ha un morfismo verso $X_i$.
:::

::: proof
*I dati d'incollamento.* Sia $\xi_i \in F_i(X_i)$ universale e sia $U_{ij} \subseteq X_i$ l'aperto che appartiene a $\xi_i$ nel sottofuntore aperto $F_j$. I morfismi $g : T \to X_i$ corrispondono agli elementi $g^\ast\xi_i$ di $F_i(T)$ e, per l'@eq:fop-open-subfunctor, quelli con $g(T) \subseteq U_{ij}$ corrispondono a $F_i(T) \cap F_j(T)$. Quindi $U_{ij}$ con $\xi_i|_{U_{ij}}$ rappresenta $F_i \cap F_j$, e lo fa anche $U_{ji}$ con $\xi_j|_{U_{ji}}$. Per l'unicità (@thm:yon-unique) esiste esattamente un isomorfismo
$$ \varphi_{ij} : U_{ij} \to U_{ji} \quad\text{con}\quad \varphi_{ij}^\ast\xi_j = \xi_i|_{U_{ij}} . $$ {#eq:fop-transition}
Un morfismo $g : T \to U_{ij}$ cade in $U_{il}$ esattamente quando $g^\ast\xi_i = (\varphi_{ij} \circ g)^\ast\xi_j$ appartiene a $F_l(T)$, quindi esattamente quando $\varphi_{ij} \circ g$ cade in $U_{jl}$. Così $\varphi_{ij}$ manda $U_{ij} \cap U_{il}$ su $U_{ji} \cap U_{jl}$. Su questo insieme $\varphi_{jl} \circ \varphi_{ij}$ e $\varphi_{il}$ riportano entrambi $\xi_l$ a $\xi_i$, e un morfismo in $X_l$ è determinato da questo. Quindi sono uguali. Inoltre $\varphi_{ii}$ è l'identità di $U_{ii} = X_i$. Per il @thm:schm-glue gli $X_i$ si incollano in uno schema $X$, con $X_i \cap X_j = U_{ij}$ in $X$, e anche i morfismi $X_i \to S$ si incollano.

*Dagli elementi ai morfismi.* Sia $\eta \in F(T)$, e sia $T_i \subseteq T$ l'aperto che appartiene a $\eta$ e a $F_i$. Gli $T_i$ ricoprono $T$. Esiste esattamente un $g_i : T_i \to X_i$ con $g_i^\ast\xi_i = \eta|_{T_i}$. Su $T_i \cap T_j$ il morfismo $g_i$ cade in $U_{ij}$, e $\varphi_{ij} \circ g_i$ e $g_j$ entrambi tirano indietro $\xi_j$ a $\eta$. Quindi sono uguali, e $g_i$ e $g_j$ coincidono come morfismi verso $X$. Si incollano in un morfismo $\Psi(\eta) : T \to X$. Per $T' \to T$ le controimmagini dei $T_i$ sono gli aperti del controimmagine di $\eta$, quindi $\Psi$ è naturale in $T$.

*La controimmagine di $X_i$.* Sia $g = \Psi(\eta)$ e $t \in T$ con $g(t) \in X_i$, e sia $t \in T_j$. Allora $g_j(t) \in U_{ji}$, quindi la controimmagine di $\xi_j$ su $\operatorname{Spec}\kappa(t)$ appartiene a $F_i$. È anche la controimmagine di $\eta$. Quindi $t \in T_i$, e $g^{-1}(X_i) = T_i$.

*$\Psi$ è biiettiva.* Sia $g : T \to X$ un morfismo qualunque, sia $T_i = g^{-1}(X_i)$ e sia $g_i : T_i \to X_i$ la restrizione. Affermiamo che
$$ \Psi(\eta) = g \iff \eta|_{T_i} = g_i^\ast\xi_i \ \text{ per ogni } i . $$ {#eq:fop-glue-element}
Se $\Psi(\eta) = g$, allora gli aperti di $\eta$ sono i $T_i$ per l'ultimo passaggio, e il secondo membro è la definizione di $\Psi(\eta)$. Se vale il secondo membro, allora $\eta|_{T_i} \in F_i(T_i)$. Quindi $T_i$ è contenuto nell'aperto di $\eta$ e di $F_i$, e lì $\Psi(\eta)$ è il morfismo in $X_i$ che riporta $\xi_i$ a $\eta$ con pullback. Questo è $g_i$.

Gli elementi $g_i^\ast\xi_i$ coincidono sulle intersezioni. Lì $g_j = \varphi_{ij} \circ g_i$, quindi $g_j^\ast\xi_j = g_i^\ast\varphi_{ij}^\ast\xi_j = g_i^\ast\xi_i$ per l'@eq:fop-transition. Poiché $F$ è un fascio di Zariski, esiste esattamente un $\eta$ come nell'@eq:fop-glue-element. Quindi $\Psi : F \to h_X$ è un isomorfismo.
:::

La proprietà di fascio compare solo nelle ultime righe. Senza di essa si ottiene comunque uno schema $X$ e un'applicazione $\Psi$. Per il funtore $P$ dell'@ex:fop-not-sheaf le condizioni «$a$ è un'unità» e «$b$ è un'unità» danno due sottofuntori aperti che ricoprono $P$. Ciascuno è rappresentato da $\mathbb{A}^1$, con coordinata $b/a$ oppure $a/b$. Lo schema incollato è $\mathbb{P}^1$, ma $\Psi : P(\operatorname{Spec} B) \to \mathbb{P}^1(B)$ non è suriettiva.

::: corollary cor:fop-local-base (Rappresentabile sui pezzi della base) {lean="none: the proof is long and is left to a later pass"}
Sia $F$ un fascio di Zariski su schemi $S$-esimili e $S = \bigcup_i S_i$ un ricoprimento aperto. Se la restrizione di $F$ agli schemi $S_i$-esimili è rappresentabile per ogni $i$, allora $F$ è rappresentabile.
:::

::: proof
Sia $F_i(T) = F(T)$ se $T \to S$ cade in $S_i$, e $F_i(T) = \varnothing$ altrimenti. Per $\xi \in F(T)$ l'aperto di $F_i$ è la controimmagine di $S_i$ in $T$. Quindi gli $F_i$ sono sottofuntori aperti che ricoprono $F$. Uno schema $S_i$-esimile che rappresenta la restrizione di $F$ rappresenta $F_i$ come schema $S$-esimile. Ora usa il @thm:fop-representable.
:::

::: check chk:fop-zariski
1. Sia $F(T)$ l'insieme delle applicazioni costanti dallo spazio $T$ a $\{ 0, 1 \}$. Quale ricoprimento mostra che $F$ non è un fascio di Zariski?
2. Sia $F = \mathbb{A}^1$ e sia $F'(T)$ l'insieme delle unità in $\Gamma(T, \mathcal{O}_T)$. Cosa è $T_\xi$ per $\xi \in \Gamma(T, \mathcal{O}_T)$?
3. Sia $F'' \subseteq \mathbb{A}^1$ il sottofuntore con $F''(T) = \{ 0 \}$. Dimostra che $F'(K) \cup F''(K) = F(K)$ per ogni campo $K$. Perché $F'$ e $F''$ non ricoprono $F$?
:::
