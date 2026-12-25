---
title: Spighe e germi
source: content/F6-category-theory/12-sheaves/04-shv-stalks.md
source_hash: "c46c6578"
translator: agent
reviewed_by: ""
---

Questa sezione prende il colimite filtrante di un prefascio sugli aperti attorno a un punto. Il risultato, la spiga, vede solo ciò che accade vicino al punto, e le spighe rilevano gli isomorfismi tra fasci.

## La spiga in un punto

Sia $x$ un punto di $X$. Gli aperti che contengono $x$, con le inclusioni invertite, formano una categoria filtrante (@def:lim-filtered). Due qualsiasi di essi, $U$ e $V$, contengono entrambi $U \cap V$, e tra due oggetti esiste al massimo un morfismo.

::: definition def:shv-stalk (Spiga e germe)
Sia $F$ un prefascio su $X$ e $x \in X$. La **spiga** di $F$ in $x$ è il colimite filtrante $F_x = \operatorname{colim}_{U \ni x} F(U)$ sugli aperti $U$ che contengono $x$. L'immagine di una sezione $s \in F(U)$ in $F_x$ è il **germe** $[s]_x$ di $s$ in $x$.
:::

::: lean def:shv-stalk
:::

Per la @prop:lim-filtered-set, la spiga è l'insieme delle sezioni sugli aperti intorno a $x$, identificate quando coincidono vicino a $x$:
$$ [s]_x = [t]_x \iff s|_W = t|_W \text{ per qualche aperto } W \text{ con } x \in W \subseteq U \cap V , \qquad s \in F(U), \ t \in F(V) . $$ {#eq:shv-germ}
Ogni elemento di $F_x$ è un germe, e $[s|_W]_x = [s]_x$ per $x \in W \subseteq U$. Un morfismo $\varphi \colon F \to G$ induce l'applicazione $\varphi_x \colon F_x \to G_x$ con $\varphi_x([s]_x) = [\varphi_U(s)]_x$, che è ben definita per naturalità. Quindi la spiga in $x$ è un funtore $\mathsf{PSh}(X) \to \mathsf{Set}$. Per un prefascio di gruppi abeliani, la spiga è un gruppo abeliano, poiché i colimiti filtranti di gruppi abeliani si calcolano sugli insiemi sottostanti.

::: example ex:shv-stalks (Tre tipi di spiga)
1. *Germi di funzioni.* Per il fascio $C$ su $\mathbb{R}$, due funzioni hanno lo stesso germe in $0$ quando coincidono su un intervallo aperto attorno a $0$. L'applicazione $[f]_0 \mapsto f(0)$ è un'applicazione ben definita $C_0 \to \mathbb{R}$. È suriettiva ma non iniettiva, come mostra la @fig:shv-stalk.
2. *Costanti.* Per il prefascio costante $P_A$, ogni aperto attorno a $x$ è non vuoto e tutte le applicazioni tra essi sono identità. Quindi $(P_A)_x = A$ per ogni $x$, su ogni spazio.
3. *Spazi finiti.* In uno spazio finito, l'aperto $U_x$ è contenuto in ogni aperto attorno a $x$, quindi è un oggetto terminale della categoria indice. Un colimite su una categoria con un oggetto terminale è il valore in quell'oggetto, quindi $F_x = F(U_x)$ e $[s]_x = s|_{U_x}$. Per il prefascio $O$ sullo spazio span, le spighe in $a$, $b$ e $c$ hanno rispettivamente $2$, $2$ e $5$ elementi.
:::

::: figure fig:shv-stalk {fig=f6-shv-stalk width=0.95}
Germi di applicazioni continue in $0$. A sinistra: le funzioni $|x|$ e $h(x) = \max(|x|, 2|x| - 1/2)$ coincidono sull'intervallo aperto $(-1/2, 1/2)$, quindi hanno lo stesso germe in $0$, benché differiscano all'esterno. A destra: le funzioni $|x|$ e $x^2$ assumono entrambe il valore $0$ in $0$, ma $|x| > x^2$ per $0 < |x| < 1$. Quindi non coincidono su alcun intervallo aperto attorno a $0$, e i loro germi in $0$ sono diversi.
:::

Su uno spazio finito il programma calcola spighe e germi tramite il terzo caso, con le funzioni `Stalk` e `Germ`.

::: algorithm alg:shv-stalks (Spighe e germi su uno spazio finito)
1. per un punto $x$, sia $U_x$ il più piccolo aperto che contiene $x$
2. restituisci la spiga $F_x = F(U_x)$
3. per una sezione $s \in F(U)$ con $x \in U$, restituisci il germe $[s]_x = s|_{U_x}$
:::

::: lean alg:shv-stalks
:::

## Le sezioni sono determinate dai germi

In un fascio, una sezione è determinata dai suoi germi. In un prefascio non è necessariamente così.

::: proposition prop:shv-germs-equal (I germi determinano le sezioni)
Sia $F$ un fascio su $X$, e siano $s, t \in F(U)$ con $[s]_x = [t]_x$ per ogni $x \in U$. Allora $s = t$.
:::

::: proof
Per ogni $x \in U$, l'@eq:shv-germ dà un aperto $W_x$ con $x \in W_x \subseteq U$ e $s|_{W_x} = t|_{W_x}$. Gli insiemi $W_x$ ricoprono $U$, quindi la località dà $s = t$.
:::

::: lean prop:shv-germs-equal
:::

Per il prefascio $F$ sullo spazio discreto $\{p, q\}$ nell'@ex:shv-non-sheaves, con $F(\{p, q\}) = \{0, 1\}$, le spighe sono punti. Quindi le due sezioni globali hanno gli stessi germi ovunque ma restano distinte.

::: theorem thm:shv-stalks-iso (Le spighe rilevano gli isomorfismi)
Sia $\varphi \colon F \to G$ un morfismo di fasci su $X$. Ogni $\varphi_U$ è iniettiva esattamente quando ogni $\varphi_x$ è iniettiva. Il morfismo $\varphi$ è un isomorfismo esattamente quando ogni $\varphi_x$ è una biiezione.
:::

::: proof
Supponiamo che ogni $\varphi_U$ sia iniettiva. Se $\varphi_x([s]_x) = \varphi_x([t]_x)$, allora $\varphi_W(s|_W) = \varphi_W(t|_W)$ per un aperto $W$ attorno a $x$, quindi $s|_W = t|_W$ e $[s]_x = [t]_x$. Viceversa, supponiamo che ogni $\varphi_x$ sia iniettiva, e sia $\varphi_U(s) = \varphi_U(t)$. Allora $\varphi_x([s]_x) = \varphi_x([t]_x)$, quindi $[s]_x = [t]_x$ per ogni $x \in U$, e $s = t$ per la @prop:shv-germs-equal.

Un isomorfismo induce biiezioni sulle spighe, poiché la spiga è un funtore. Viceversa, supponiamo che ogni $\varphi_x$ sia una biiezione. Allora ogni $\varphi_U$ è iniettiva, e mostriamo che è suriettiva. Sia $t \in G(U)$. Per ogni $x \in U$, $[t]_x = \varphi_x([s]_x)$ per qualche sezione $s$ vicina a $x$. Per l'@eq:shv-germ esistono un aperto $W_x$ attorno a $x$ e $s^x \in F(W_x)$ con $\varphi_{W_x}(s^x) = t|_{W_x}$. Su $W_x \cap W_y$ sia $s^x$ sia $s^y$ vanno nella restrizione di $t$, quindi lì coincidono per iniettività. L'incollamento in $F$ dà $s \in F(U)$ con $s|_{W_x} = s^x$. Allora $\varphi_U(s)$ e $t$ coincidono su ogni $W_x$, quindi sono uguali per località in $G$. Le applicazioni inverse formano una trasformazione naturale per il @thm:fnt-componentwise-iso.
:::

::: lean thm:shv-stalks-iso
:::

::: example ex:shv-stalks-iso (Verificare i morfismi sulle spighe)
1. L'inclusione $D \to C$ delle funzioni derivabili nelle applicazioni continue su $\mathbb{R}$ è iniettiva sulle spighe, e ogni $D(U) \to C(U)$ è iniettiva. Non è suriettiva sulla spiga in $0$, poiché il germe di $|x|$ non è il germe di alcuna funzione derivabile.
2. Nello spazio span, il prefascio costante $P$ con valore $\{0, 1\}$ ha un morfismo nel fascio $Q$ della @prop:shv-finite con $Q(U_x) = \{0, 1\}$ per ogni $x$. L'applicazione è l'identità su ogni $U_x$, quindi è una biiezione sulle spighe. Tuttavia $P(\{a, b\})$ ha $2$ elementi e $Q(\{a, b\})$ ne ha $4$, quindi nel teorema serve che $P$ sia un fascio.
3. Per il prefascio $F$ su $\{p, q\}$ sopra, il morfismo da $F$ al fascio con un punto su ogni aperto è una biiezione sulle spighe, ma non sulle sezioni globali.
:::

Un morfismo di fasci che è suriettivo sulle spighe non è necessariamente suriettivo sulle sezioni. La @prop:shv-exponential dà l'esempio standard, l'esponenziale delle funzioni complesse.

::: check chk:shv-stalks
1. Qual è la spiga in $0$ del prefascio $B$ delle applicazioni continue limitate su $\mathbb{R}$, confrontata con la spiga di $C$?
2. Nello spazio di Sierpiński, quali sono le spighe di un fascio $F$ in $0$ e in $1$?
3. Le funzioni $0$ e $x \mapsto \max(0, x)$ hanno lo stesso germe in $0$? In $-1$?
:::
