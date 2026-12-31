---
title: Fasci su una base
source: content/G13-schemes/01-locally-ringed-spaces/02-lrs-basis.md
source_hash: "bc06a3cd"
translator: agent
reviewed_by: ""
---

## Fasci a valori in anelli

Un prefascio $\mathcal{F}$ su uno spazio topologico $X$ ha un insieme $\mathcal{F}(U)$ di *sezioni* per ogni aperto $U$ e applicazioni di restrizione $s \mapsto s|_V$ per $V \subseteq U$. È un fascio quando le sezioni sugli insiemi di un ricoprimento aperto che coincidono sulle intersezioni provengono da esattamente una sezione sull'unione (@def:shv-sheaf). Scrivi anche $\Gamma(U, \mathcal{F})$ per $\mathcal{F}(U)$.

In un *fascio di gruppi abeliani* ogni $\mathcal{F}(U)$ è un gruppo abeliano, in un *fascio di anelli* è un anello commutativo con $1$, e le applicazioni di restrizione e i morfismi sono omomorfismi. Un enunciato che non specifica i valori vale per tutti e tre i casi.

L'insieme vuoto ha il ricoprimento senza insiemi. Quindi la condizione di fascio dice che $\mathcal{F}(\varnothing)$ ha esattamente un elemento. Per un fascio di anelli è l'anello nullo, in cui $0 = 1$.

La spiga $\mathcal{F}_x$ è formata dai germi in $x$ (@def:shv-stalk), e scriviamo $s_x$ per il germe di una sezione $s$. Le spighe di un fascio di anelli sono anelli. Una sezione è $0$ quando tutti i suoi germi sono $0$ (@prop:shv-germs-equal), e un morfismo di fasci è un isomorfismo esattamente quando è biiettivo su ogni spiga (@thm:shv-stalks-iso).

## La definizione su una base

Nel Capitolo 2 conosceremo le funzioni su alcuni aperti dello spettro di un anello $A$: su $D(f)$ sono le frazioni $a/f^n$. Per altri aperti non esiste una formula del genere. Gli insiemi $D(f)$ formano una base, e $D(f) \cap D(g) = D(fg)$.

::: definition def:lrs-basis-sheaf (Fascio su una base) {lean="none: the definition uses sheaves on a basis together with their extension to all open sets, which this library has not stated yet"}
Sia $\mathcal{B}$ una [[topological-space|base]] della topologia di $X$ chiusa per intersezioni finite: se $U, V \in \mathcal{B}$, allora $U \cap V \in \mathcal{B}$. Un **fascio su una base** $\mathcal{B}$ assegna un insieme $\mathcal{F}(U)$ a ogni $U \in \mathcal{B}$ e un'applicazione di restrizione $\mathcal{F}(U) \to \mathcal{F}(V)$ a ogni inclusione $V \subseteq U$ di elementi di $\mathcal{B}$. La restrizione a $U$ stesso è l'identità, le restrizioni si compongono in modo coerente, e vale la condizione seguente.

Per ogni ricoprimento $U = \bigcup_i U_i$ con $U, U_i \in \mathcal{B}$ e ogni famiglia $s_i \in \mathcal{F}(U_i)$ con $s_i|_{U_i \cap U_j} = s_j|_{U_i \cap U_j}$ per tutti $i, j$, esiste esattamente un $s \in \mathcal{F}(U)$ con $s|_{U_i} = s_i$ per ogni $i$.

Se gli insiemi $\mathcal{F}(U)$ sono gruppi abeliani o anelli e le applicazioni di restrizione sono omomorfismi, parliamo di un fascio di gruppi abeliani o di anelli sulla base.
:::

Lo spazio $X$ stesso può non appartenere a $\mathcal{B}$. L'insieme vuoto appartiene a $\mathcal{B}$ appena due elementi sono disgiunti, e allora $\mathcal{F}(\varnothing)$ ha un elemento.

::: example ex:lrs-interval-basis (Costanti su intervalli)
Sia $\mathcal{B}$ formato dall'insieme vuoto e dagli intervalli aperti limitati di $X = \mathbb{R}$, e sia $A$ un insieme. Poni $\mathcal{F}(I) = A$ per ogni intervallo $I \ne \varnothing$, con le restrizioni uguali all'identità, e sia $\mathcal{F}(\varnothing)$ un punto. Questo è un fascio su $\mathcal{B}$. Infatti siano $I_i$ intervalli non vuoti che ricoprono $I$, con elementi $a_i \in A$ tali che $a_i = a_j$ se $I_i$ e $I_j$ si intersecano. Per un indice fissato $l$, l'unione degli $I_i$ con $a_i = a_l$ e l'unione degli altri sono aperti e disgiunti. Poiché $I$ è connesso, il secondo è vuoto.

Una sezione su $W = (0, 1) \cup (2, 3)$ dovrebbe essere un elemento per ogni intervallo, quindi lì vorremmo il valore $A \times A$. Il fascio su $X$ che ha questi valori è il fascio costante $\underline{A}$ (@def:shv-constant).
:::

## Estensione a tutti gli aperti

Una sezione su $W$ sarà una famiglia di sezioni su insiemi di base contenuti in $W$ che si incollano, come nella @fig:lrs-basis.

::: figure fig:lrs-basis {fig=g13-lrs-basis width=0.9}
Un aperto $W$ che è unione di tre insiemi di base. Una sezione su $W$ è una famiglia di sezioni $s_i$ sugli insiemi di base. Su ogni intersezione, che è di nuovo un insieme di base, le restrizioni coincidono.
:::

::: theorem thm:lrs-basis (Un fascio su una base si estende a un fascio) {lean="none: the statement uses sheaves on a basis, which this library has not stated yet"}
Sia $\mathcal{F}$ un fascio di insiemi, di gruppi abeliani o di anelli su una base $\mathcal{B}$ di $X$ chiusa per intersezioni finite.

1. Esistono un fascio $\mathcal{F}'$ su $X$ e isomorfismi $\iota_U : \mathcal{F}(U) \to \mathcal{F}'(U)$ per $U \in \mathcal{B}$ che commutano con le applicazioni di restrizione.
2. La spiga $\mathcal{F}'_x$ è il colimite dei $\mathcal{F}(U)$ per gli $U \in \mathcal{B}$ con $x \in U$.
3. Sia $\mathcal{G}$ un fascio su $X$ e siano $\alpha_U : \mathcal{F}(U) \to \mathcal{G}(U)$ per $U \in \mathcal{B}$ applicazioni (omomorfismi, per gruppi o anelli) che commutano con le applicazioni di restrizione. Esiste esattamente un morfismo $\varphi : \mathcal{F}' \to \mathcal{G}$ con $\varphi_U \circ \iota_U = \alpha_U$ per ogni $U \in \mathcal{B}$.
4. La coppia $(\mathcal{F}', \iota)$ è unica a meno di un isomorfismo unico.
:::

::: proof
*La costruzione.* Per un aperto $W$ sia $\mathcal{F}'(W)$ l'insieme di tutte le famiglie $(s_U)$, con un $s_U \in \mathcal{F}(U)$ per ogni $U \in \mathcal{B}$ con $U \subseteq W$, tali che $s_U|_V = s_V$ ogni volta che $V \subseteq U$. Per $W' \subseteq W$ l'applicazione di restrizione conserva le componenti con $U \subseteq W'$. Per gruppi abeliani o anelli, $\mathcal{F}'(W)$ è un sottogruppo o un sottoanello di un prodotto.

*I valori sulla base.* Sia $W \in \mathcal{B}$ e $\iota_W(s) = (s|_U)_{U \subseteq W}$. Una famiglia compatibile è determinata dalla sua componente in $U = W$, che può essere qualsiasi elemento di $\mathcal{F}(W)$. Quindi $\iota_W$ è biiettivo e commuta con le restrizioni.

*La condizione di fascio.* Sia $W = \bigcup_i W_i$ un ricoprimento aperto e siano $\sigma_i \in \mathcal{F}'(W_i)$ famiglie che coincidono su tutti i $W_i \cap W_j$. Chiamiamo $V \in \mathcal{B}$ *piccolo* se $V \subseteq W_i$ per qualche $i$. Per un $V$ piccolo sia $t_V$ la componente di $\sigma_i$ in $V$. Se anche $V \subseteq W_j$, allora $\sigma_j$ ha la stessa componente in $V$, poiché $V \subseteq W_i \cap W_j$. Quindi $t_V$ non dipende da $i$, e $t_V|_{V'} = t_{V'}$ per $V' \subseteq V$.

Sia $U \in \mathcal{B}$ con $U \subseteq W$. Ciascun $x \in U$ appartiene a un elemento di $\mathcal{B}$ contenuto in qualche aperto $U \cap W_i$. Quindi i sottoinsiemi piccoli $V \subseteq U$ ricoprono $U$. Per due di essi, $V \cap V'$ è un sottoinsieme piccolo di $\mathcal{B}$, e sia $t_V$ sia $t_{V'}$ si restringono a $t_{V \cap V'}$. Poiché $\mathcal{F}$ è un fascio su $\mathcal{B}$, esiste un unico $s_U \in \mathcal{F}(U)$ tale che $s_U|_V = t_V$ per ogni sottoinsieme piccolo $V \subseteq U$.

Per $U' \subseteq U$ in $\mathcal{B}$, la sezione $s_U|_{U'}$ si restringe a $t_V$ per ogni $V$ piccolo contenuto in $U'$, quindi è $s_{U'}$. Perciò $s = (s_U)$ sta in $\mathcal{F}'(W)$. Se $U \subseteq W_i$, allora $U$ è piccolo e $s_U = t_U$, quindi $s|_{W_i} = \sigma_i$. Qualsiasi altra sezione con queste restrizioni ha componenti che si restringono alle $t_V$, quindi è uguale a $s$. Questo ragionamento ricopre anche il caso $W = \varnothing$ con il ricoprimento vuoto, poiché $\mathcal{F}(\varnothing)$ ha un elemento se $\varnothing \in \mathcal{B}$.

*Le spighe.* Ogni intorno aperto di $x$ contiene qualche $U \in \mathcal{B}$ intorno di $x$. Quindi ogni germe in $x$ proviene da una sezione su ogni $U$ di questo tipo. Se due sezioni su $U$ e $V$ in $\mathcal{B}$ hanno lo stesso germe, coincidono su un elemento di $\mathcal{B}$ intorno di $x$ contenuto in $U \cap V$. Questa è la descrizione del colimite nella @prop:lim-filtered-set.

*I morfismi.* Sia $s \in \mathcal{F}'(W)$ con le componenti $s_U$. Le sezioni $\alpha_U(s_U) \in \mathcal{G}(U)$ per $U \in \mathcal{B}$, $U \subseteq W$, coincidono sulle intersezioni, poiché queste sono in $\mathcal{B}$. Gli insiemi $U$ ricoprono $W$. Quindi esiste esattamente un $\varphi_W(s) \in \mathcal{G}(W)$ che si restringe a esse, e un morfismo con la proprietà richiesta deve avere questo valore. Per $W \in \mathcal{B}$ la sezione $\alpha_W(s_W)$ ha queste restrizioni, quindi $\varphi_W \circ \iota_W = \alpha_W$. Le sezioni di $\mathcal{G}$ con le stesse restrizioni agli insiemi di base sono uguali. Quindi le applicazioni $\varphi_W$ commutano con le restrizioni, e sono omomorfismi quando gli $\alpha_U$ lo sono.

*Unicità.* Sia $(\mathcal{F}'', \iota'')$ un'altra coppia come nella parte 1. L'ultimo paragrafo usa solo il fatto che $\mathcal{F}'$ è un fascio con i valori $\mathcal{F}(U)$ sulla base. Quindi la parte 3 fornisce morfismi $\mathcal{F}' \to \mathcal{F}''$ e $\mathcal{F}'' \to \mathcal{F}'$ che rispettano gli isomorfismi $\iota$. Le due composizioni li rispettano anch'esse, quindi sono le identità per l'unicità nella parte 3.
:::

D'ora in poi scriviamo $\mathcal{F}$ anche per il fascio esteso. L'@exr:lrs-basis-morphisms tratta una base che può non essere chiusa per intersezioni, e l'@exr:lrs-basis-stalks confronta l'estensione con la fascificazione.

::: example ex:lrs-two-point (Lo spazio con due punti e un punto aperto)
Sia $X = \{s, \eta\}$ con gli aperti $\varnothing$, $\{\eta\}$ e $X$. Il punto $\eta$ è aperto. Il punto $s$ è chiuso, e il suo unico intorno aperto è $X$. Gli insiemi $X$ e $\{\eta\}$ formano una base chiusa per intersezioni. Ogni ricoprimento di uno di essi per elementi della base contiene l'insieme stesso, quindi la condizione della @def:lrs-basis-sheaf è sempre soddisfatta. Perciò un fascio di anelli su $X$ è la stessa cosa di un omomorfismo di anelli
$$ \mathcal{F}(X) = R \longrightarrow K = \mathcal{F}(\{\eta\}) . $$
Le spighe sono $\mathcal{F}_s = R$ e $\mathcal{F}_\eta = K$. (F6 fa questo per gli insiemi nella @prop:shv-sierpinski.)

Prendi un [[discrete-valuation-ring|anello di valutazione discreta]] $R$ con campo delle frazioni $K$, per esempio $\mathbb{Z}_{(p)}$ in $\mathbb{Q}$, o l'anello di tutte le frazioni $g/h$ in $K = k(t)$ con $h(0) \ne 0$. Nel secondo caso pensa a $s$ come al punto $0$ e a $\eta$ come a un piccolo intorno di $0$ senza $0$. Una funzione razionale è una sezione su $\{\eta\}$, e si estende su $s$ quando non ha un polo in $0$.
:::

## Ricoprimenti con un numero finito di insiemi

Nel Capitolo 2 ogni ricoprimento di un insieme di base $D(f)$ ha un sottoricoprimento finito (@exr:prsp-basic-open).

::: proposition prop:lrs-finite-covers (I ricoprimenti finiti bastano) {lean="none: the proof is long and is left to a later pass"}
Sia $\mathcal{B}$ una base chiusa per intersezioni finite. Supponi che ogni ricoprimento di un elemento di $\mathcal{B}$ per elementi di $\mathcal{B}$ abbia un sottoricoprimento finito. Se una regola $\mathcal{F}$ con applicazioni di restrizione soddisfa la condizione della @def:lrs-basis-sheaf per tutti i ricoprimenti finiti, allora è un fascio su $\mathcal{B}$.
:::

::: proof
Sia $U = \bigcup_{i \in I} U_i$ un ricoprimento in $\mathcal{B}$, con sezioni $s_i$ che coincidono sulle intersezioni. Scegli un insieme finito $J \subseteq I$ tale che gli $U_j$ con $j \in J$ ricoprano $U$. Esiste esattamente un $s \in \mathcal{F}(U)$ con $s|_{U_j} = s_j$ per ogni $j \in J$. Dobbiamo mostrare che $s|_{U_i} = s_i$ per ogni $i \in I$. Gli insiemi $U_i \cap U_j$ con $j \in J$ formano un ricoprimento finito di $U_i$ in $\mathcal{B}$, e su di essi $s$ si restringe a $s_j|_{U_i \cap U_j} = s_i|_{U_i \cap U_j}$. Quindi $s|_{U_i}$ e $s_i$ hanno le stesse restrizioni a un ricoprimento finito, e sono uguali.
:::

::: check chk:lrs-basis
1. Nella dimostrazione del @thm:lrs-basis, individua due punti in cui si usa che $\mathcal{B}$ è chiusa per intersezioni.
2. Sia $\mathcal{F}$ il fascio dell'@ex:lrs-interval-basis con $A = \mathbb{Z}$, e sia $W$ l'insieme dei numeri reali che non sono interi. Quanto vale $\mathcal{F}(W)$?
3. Nello spazio dell'@ex:lrs-two-point, per quali omomorfismi di anelli $R \to K$ il fascio è un fascio costante $\underline{A}$?
4. Può l'anello $\mathcal{F}(X)$ di un fascio di anelli essere l'anello nullo quando $X \ne \varnothing$? Quali sono allora le spighe?
:::
