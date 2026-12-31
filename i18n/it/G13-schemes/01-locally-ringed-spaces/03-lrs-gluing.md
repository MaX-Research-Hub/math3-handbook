---
title: Incollamento di fasci
source: content/G13-schemes/01-locally-ringed-spaces/03-lrs-gluing.md
source_hash: "bc98dbbd"
translator: agent
reviewed_by: ""
---

## I morfismi si incollano

Per un aperto $U \subseteq X$ la restrizione $\mathcal{F}|_U$ è il fascio su $U$ con le stesse sezioni, $\mathcal{F}|_U(W) = \mathcal{F}(W)$ per $W \subseteq U$ (@ex:shv-images).

::: lemma lem:lrs-glue-maps (I morfismi di fasci si incollano) {lean="none: the proof is long and is left to a later pass"}
Sia $X = \bigcup_i U_i$ un ricoprimento aperto e siano $\mathcal{F}$ e $\mathcal{G}$ fasci su $X$. Siano $\varphi_i : \mathcal{F}|_{U_i} \to \mathcal{G}|_{U_i}$ morfismi che coincidono su tutte le intersezioni $U_i \cap U_j$. Esiste allora un unico morfismo $\varphi : \mathcal{F} \to \mathcal{G}$ tale che $\varphi|_{U_i} = \varphi_i$ per ogni $i$. Se tutti i $\varphi_i$ sono isomorfismi, lo è anche $\varphi$.
:::

::: proof
Sia $s \in \mathcal{F}(W)$. Le sezioni $\varphi_i(s|_{W \cap U_i})$ coincidono sulle intersezioni. Esiste quindi una sola sezione $\varphi_W(s) \in \mathcal{G}(W)$ che si restringe a tutte loro, e non è possibile altra scelta. Sezioni con restrizioni uguali su un ricoprimento sono uguali, quindi le applicazioni $\varphi_W$ commutano con le restrizioni e, per gruppi e anelli, sono omomorfismi. Se i $\varphi_i$ sono isomorfismi, i loro inversi si incollano in un inverso di $\varphi$.
:::

## Dati di incollamento

Sia $X = \bigcup_{i \in I} U_i$ un ricoprimento aperto. Poni $U_{ij} = U_i \cap U_j$ e $U_{ijl} = U_i \cap U_j \cap U_l$.

::: definition def:lrs-gluing-data (Dati di incollamento per fasci) {lean="none: the definition is left to a later pass, with the results that use it"}
**Dati di incollamento per fasci** sul ricoprimento $(U_i)$ sono un fascio $\mathcal{F}_i$ su $U_i$ per ogni $i$ e un isomorfismo $\varphi_{ij} : \mathcal{F}_i|_{U_{ij}} \to \mathcal{F}_j|_{U_{ij}}$ per ogni coppia $(i, j)$, tali che
$$ \varphi_{il} = \varphi_{jl} \circ \varphi_{ij} \quad \text{su } U_{ijl} $$ {#eq:lrs-cocycle}
per ogni $i, j, l \in I$, anche quando alcuni indici coincidono. Questa è la *condizione di cociclo* (@fig:lrs-cocycle).
:::

Per $i = j = l$ la condizione si scrive $\varphi_{ii} = \varphi_{ii} \circ \varphi_{ii}$. Poiché $\varphi_{ii}$ è un isomorfismo, è l'identità. Per $l = i$ la condizione allora dice $\varphi_{ji} = \varphi_{ij}^{-1}$. Quindi per un ricoprimento formato da due insiemi i dati sono un solo isomorfismo $\varphi_{12}$, senza alcuna condizione. La condizione è vuota dove $U_{ijl}$ è vuoto.

::: figure fig:lrs-cocycle {fig=g13-lrs-cocycle width=0.95}
La condizione di cociclo. A sinistra: tre aperti con un'intersezione tripla $U_{123}$. A destra: su $U_{123}$ il cammino da $\mathcal{F}_1$ a $\mathcal{F}_3$ attraverso $\mathcal{F}_2$ deve dare lo stesso risultato del cammino diretto.
:::

::: theorem thm:lrs-glue-sheaves (Incollamento di fasci) {lean="none: the statement uses the gluing of sheaves, which this library has not stated yet"}
Siano $(\mathcal{F}_i, \varphi_{ij})$ dati di incollamento per fasci di insiemi, di gruppi abeliani o di anelli sul ricoprimento $X = \bigcup_i U_i$.

1. Esistono un fascio $\mathcal{F}$ su $X$ e isomorfismi $\psi_i : \mathcal{F}|_{U_i} \to \mathcal{F}_i$ con $\psi_j = \varphi_{ij} \circ \psi_i$ su $U_{ij}$ per ogni $i, j$.
2. Se $(\mathcal{F}', \psi_i')$ è un'altra coppia di questo tipo, esiste un unico isomorfismo $\theta : \mathcal{F} \to \mathcal{F}'$ tale che $\psi_i' \circ \theta = \psi_i$ su $U_i$ per ogni $i$.
:::

::: proof
*La costruzione.* Per un aperto $W$ poni
$$ \mathcal{F}(W) = \Bigl\{ (s_i) \in \prod_i \mathcal{F}_i(W \cap U_i) : \varphi_{ij}(s_i|_{W \cap U_{ij}}) = s_j|_{W \cap U_{ij}} \text{ per ogni } i, j \Bigr\} , $$ {#eq:lrs-glued}
con le restrizioni in ogni componente. Per gruppi o anelli questo è un sottogruppo o un sottoanello del prodotto.

*È un fascio.* Sia $W = \bigcup_a W_a$ e siano $s^a = (s^a_i)_i \in \mathcal{F}(W_a)$ che coincidono su tutte le intersezioni $W_a \cap W_b$. Per un $i$ fissato esiste un unico $s_i \in \mathcal{F}_i(W \cap U_i)$ che si restringe a tutte le $s^a_i$, poiché $\mathcal{F}_i$ è un fascio. Le due sezioni $\varphi_{ij}(s_i)$ e $s_j$ su $W \cap U_{ij}$ hanno le stesse restrizioni sugli insiemi $W_a \cap U_{ij}$, quindi coincidono. Perciò $(s_i)$ sta in $\mathcal{F}(W)$, ed è l'unico elemento con restrizioni $s^a$.

*Gli isomorfismi $\psi_i$.* Fissa $i$, sia $W \subseteq U_i$ e sia $\psi_i$ l'applicazione che manda $(s_j)_j$ in $s_i$. È iniettiva, poiché $W \cap U_j = W \cap U_{ij}$ e quindi $s_j = \varphi_{ij}(s_i|_{W \cap U_j})$ per ogni $j$. Per vedere che è suriettiva, prendi $t \in \mathcal{F}_i(W)$ e definisci $s_j = \varphi_{ij}(t|_{W \cap U_j})$ per ogni $j$. Allora $s_i = t$, poiché $\varphi_{ii}$ è l'identità. Su $W \cap U_{jl}$, che sta in $U_{ijl}$, abbiamo per l'@eq:lrs-cocycle
$$ \varphi_{jl}(s_j) = \varphi_{jl}(\varphi_{ij}(t)) = \varphi_{il}(t) = s_l . $$
Quindi $(s_j)$ sta in $\mathcal{F}(W)$ e $\psi_i$ è un isomorfismo. L'equazione $\psi_j = \varphi_{ij} \circ \psi_i$ è la condizione nell'@eq:lrs-glued.

*Unicità.* Su $U_i$ il morfismo $\theta$ deve essere $\theta_i = (\psi_i')^{-1} \circ \psi_i$. Su $U_{ij}$ si ha $\theta_j = (\varphi_{ij} \circ \psi_i')^{-1} \circ (\varphi_{ij} \circ \psi_i) = \theta_i$. Per il @lem:lrs-glue-maps i $\theta_i$ si incollano in un unico $\theta$, che è un isomorfismo.
:::

Senza la condizione di cociclo l'insieme nell'@eq:lrs-glued è comunque un fascio, ma le applicazioni $\psi_i$ possono non essere suriettive. Nel caso più semplice sia $X$ formato da un punto, con $U_1 = U_2 = U_3 = X$ e $\mathcal{F}_i = \mathbb{Z}$, con $\varphi_{12} = \varphi_{23} = 1$ e $\varphi_{13} = -1$. Una famiglia ha $s_1 = s_2 = s_3$ e $s_3 = -s_1$, quindi resta solo $0$.

## Due fasci su una circonferenza

::: example ex:lrs-twisted (Il fascio costante e la sua forma attorta)
Ricopri una circonferenza $X$ con due archi aperti $U_1$ e $U_2$. La loro intersezione ha due componenti $P$ e $Q$. Su ogni arco prendi il fascio costante $\underline{\mathbb{Z}}$. Un isomorfismo $\varphi_{12}$ su $P \cup Q$ è un segno su $P$ e un segno su $Q$, poiché $P$ e $Q$ sono connesse e $1$ e $-1$ sono gli automorfismi del gruppo $\mathbb{Z}$. I due casi sono nella @fig:lrs-twisted.

1. I segni $+1$ e $+1$ danno il fascio costante $\underline{\mathbb{Z}}$ sulla circonferenza. Una sezione globale è una coppia $(m, n)$ di interi, $m$ su $U_1$ e $n$ su $U_2$, con $n = m$. Quindi $\Gamma(X, \underline{\mathbb{Z}}) \cong \mathbb{Z}$.
2. I segni $+1$ su $P$ e $-1$ su $Q$ danno un fascio $\mathcal{T}$. Una sezione globale è una coppia $(m, n)$ con $n = m$ da $P$ e $n = -m$ da $Q$. Quindi $2m = 0$ e l'unica sezione globale di $\mathcal{T}$ è $0$.

I due fasci sono isomorfi su $U_1$ e su $U_2$, e tutte le loro spighe sono $\mathbb{Z}$. Però non sono isomorfi, poiché le loro sezioni globali sono diverse. Questo non contraddice il @thm:shv-stalks-iso: nessun morfismo $\underline{\mathbb{Z}} \to \mathcal{T}$ è biiettivo su tutte le spighe.
:::

::: figure fig:lrs-twisted {fig=g13-lrs-twisted width=0.95}
I fogli $-1$, $0$ e $1$ dei due fasci su una circonferenza. A sinistra: in $\underline{\mathbb{Z}}$ ogni foglio si chiude dopo un giro ed è una sezione globale. A destra: in $\mathcal{T}$ il foglio $1$ continua nel foglio $-1$, e i due si chiudono dopo due giri. Solo il foglio $0$ è una sezione globale. La curva verde non incontra mai il foglio $0$. Gli incroci dipendono dal disegno sul piano.
:::

## Il supporto di una sezione

::: definition def:lrs-support (Supporto di una sezione) {lean="none: the definition is left to a later pass, with the results that use it"}
Sia $\mathcal{F}$ un fascio di gruppi abeliani e $s \in \mathcal{F}(U)$. Il **supporto di una sezione** $s$ è l'insieme $\operatorname{supp} s = \{ x \in U : s_x \ne 0 \}$.
:::

::: proposition prop:lrs-support (Il supporto è chiuso) {lean="none: the proof is long and is left to a later pass"}
Sia $\mathcal{F}$ un fascio di gruppi abeliani su $X$ e $s \in \mathcal{F}(U)$. Allora $\operatorname{supp} s$ è chiuso in $U$, e $U \setminus \operatorname{supp} s$ è il più grande sottoinsieme aperto di $U$ su cui $s$ è $0$. In particolare $s = 0$ esattamente quando $\operatorname{supp} s = \varnothing$.
:::

::: proof
Se $s_x = 0$, allora $s|_W = 0$ per qualche aperto $W$ con $x \in W \subseteq U$, per la definizione di germe. Allora $s_y = 0$ per ogni $y \in W$, quindi $U \setminus \operatorname{supp} s$ è aperto. Tutti i germi di $s$ su di esso sono $0$, quindi $s$ è $0$ lì per la @prop:shv-germs-equal. Se $s$ è $0$ su un aperto $V \subseteq U$, allora i suoi germi nei punti di $V$ sono $0$, quindi $V$ non interseca il supporto.
:::

Il supporto non è l'insieme dei punti dove una funzione prende valori non nulli. La funzione $x$ su $\mathbb{R}$ è $0$ nell'origine, ma non è $0$ su nessun intorno di essa. Quindi $\operatorname{supp} x = \mathbb{R}$.

::: check chk:lrs-gluing
1. Ricopri la circonferenza con tre archi in modo che due qualsiasi si intersechino in un arco e nessun punto appartenga a tutti e tre. Quante condizioni dà l'@eq:lrs-cocycle per tre indici distinti? Quando una scelta di tre segni dà un fascio isomorfo a $\underline{\mathbb{Z}}$?
2. Nell'@ex:lrs-twisted sostituisci $\mathbb{Z}$ con un campo $k$ tale che $1 + 1 \ne 0$. Quali sono le sezioni globali del fascio attorto?
3. Sia $\mathcal{F}$ il fascio a grattacielo nello punto $0$ di $\mathbb{R}$ con valore $\mathbb{Z}$, e sia $s \in \mathcal{F}(\mathbb{R})$ dato da $1$. Che cos'è $\operatorname{supp} s$?
:::
