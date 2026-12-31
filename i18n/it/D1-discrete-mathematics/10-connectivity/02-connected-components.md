---
title: Grafi connessi e componenti
source: content/D1-discrete-mathematics/10-connectivity/02-connected-components.md
source_hash: "eae66c47"
translator: agent
reviewed_by: ""
---

Una carta stradale può avere isole: città che nessuna strada collega al resto. Questa sezione rende esatta questa idea. Due vertici stanno nello stesso pezzo quando una passeggiata li collega, e questa relazione suddivide i vertici nei pezzi del grafo.

## Raggiungibilità

::: definition def:connected (Connesso)
Sia $G$ un grafo. Un vertice $v$ è [raggiungibile]{.idx} da un vertice $u$ quando $G$ ha una passeggiata da $u$ a $v$. Il grafo $G$ è **connesso** quando ha almeno un vertice e ogni vertice è raggiungibile da ogni altro vertice.
:::

::: lean def:connected
:::

Per la @prop:walk-contains-path, $v$ è raggiungibile da $u$ esattamente quando esiste un cammino da $u$ a $v$. I grafi $K_n$, $P_n$, $C_n$ e $K_{p,q}$ con $p, q \ge 1$ sono connessi. Il grafo vuoto su due o più vertici non lo è.

::: proposition prop:conn-reachability (La raggiungibilità è una relazione di equivalenza)
In ogni grafo $G = (V, E)$, la relazione «$v$ è raggiungibile da $u$» è una [[equivalence-relation|relazione di equivalenza]] su $V$.
:::

::: proof
È riflessiva: la passeggiata $(u)$ di lunghezza 0 va da $u$ a $u$. È simmetrica: se $(v_0, \dots, v_k)$ è una passeggiata da $u$ a $v$, allora $(v_k, \dots, v_0)$ è una passeggiata da $v$ a $u$, poiché ogni arco $v_{i-1} v_i$ è anche l'arco $v_i v_{i-1}$. È transitiva: una passeggiata $(u, \dots, v)$ e una passeggiata $(v, \dots, w)$ insieme danno la passeggiata $(u, \dots, v, \dots, w)$, con $v$ scritto una volta sola.
:::

::: lean prop:conn-reachability
:::

La dimostrazione della transitività è il motivo per cui lavoriamo con le passeggiate. Due cammini messi insieme non danno sempre un cammino, poiché possono condividere vertici, ma due passeggiate messe insieme sono sempre una passeggiata.

## Componenti

::: definition def:connected-component (Componente connessa)
Le [[equivalence-class|classi di equivalenza]] della raggiungibilità sono gli insiemi di vertici delle componenti di $G$. Una **componente connessa**, o **componente**, di $G$ è il sottografo indotto $G[S]$ per una di queste classi $S$.
:::

::: lean def:connected-component
:::

Ogni componente è connessa, e ogni arco di $G$ appartiene a una sola componente, poiché i suoi due estremi si raggiungono a vicenda. Quindi $G$ è l'unione delle sue componenti, senza archi tra due di esse. Un grafo è connesso esattamente quando ha una sola componente. La @fig:components mostra un grafo con tre componenti. Un vertice di grado 0 è un vertice [isolato]{.idx}, e forma una componente da solo.

::: figure fig:components {fig=d1-components width=0.8}
Un grafo con dieci vertici e tre componenti, ciascuna dentro un riquadro tratteggiato. Nessun arco va da un riquadro all'altro. Il vertice nell'ultimo riquadro è isolato.
:::

Una componente è un sottografo connesso massimale. Se un sottografo connesso $H$ di $G$ contiene un vertice della componente $G[S]$, allora tutti i vertici di $H$ stanno in $S$, e $H$ è un sottografo di $G[S]$. Il numero di componenti è un invariante: grafi isomorfi hanno lo stesso numero di componenti, poiché un isomorfismo manda passeggiate in passeggiate.

## Archi e componenti

Ogni nuovo arco unisce al massimo due componenti in una sola. Questo fatto dà una stima dal basso del numero di archi di un grafo connesso.

::: proposition prop:conn-edges-components (Archi e componenti)
Sia $G$ un grafo con $n$ vertici, $m$ archi e $c$ componenti. Allora $c \ge n - m$. In particolare, un grafo connesso con $n$ vertici ha almeno $n - 1$ archi.
:::

::: proof
Parti dal grafo su $V$ senza archi, che ha $n$ componenti, e aggiungi gli archi di $G$ uno alla volta. Supponi che un arco $uv$ venga aggiunto a un grafo $H$. Se $u$ e $v$ stanno nella stessa componente di $H$, le componenti restano invariate. In caso contrario, le componenti di $u$ e $v$ diventano un'unica componente di $H + uv$, e le altre restano invariate. Infatti una passeggiata in $H + uv$ che usa il nuovo arco passa dalla componente di $u$ a quella di $v$. Le passeggiate che non lo usano sono passeggiate di $H$. Quindi ogni arco diminuisce il numero di componenti al più di 1, e dopo $m$ archi restano almeno $n - m$ componenti. Per un grafo connesso, $1 \ge n - m$.
:::

::: lean prop:conn-edges-components
:::

Un grafo con $n - 1$ archi può essere connesso, come lo è $P_n$. Questi grafi sono gli alberi del Capitolo 11. Un grafo con molti archi è connesso per un motivo diverso: due vertici di grado grande devono avere un vicino comune.

::: example ex:conn-large-degree (Con gradi grandi il grafo è connesso)
Sia $G$ un grafo con $n$ vertici e $\delta(G) \ge (n - 1)/2$. Prendi due vertici $u$ e $v$ non adiacenti. Insieme hanno almeno $n - 1$ vicini, e questi stanno tutti tra gli altri $n - 2$ vertici. Per il [[pigeonhole-principle|principio dei cassetti]] qualche vertice è vicino di entrambi, e $(u, w, v)$ è un cammino. Quindi $G$ è connesso. La condizione non si può indebolire: due copie disgiunte di $K_k$ formano un grafo con $n = 2k$ e $\delta = k - 1 = n/2 - 1$ che non è connesso.
:::

::: check chk:conn-components
1. Un grafo ha i vertici $1, \dots, 8$ e gli archi $12$, $23$, $31$, $45$, $67$. Elenca le sue componenti. Quante sono?
2. Un grafo ha 20 vertici e 15 archi. Qual è il numero minimo di componenti che può avere?
3. Dimostra che il complementare di un grafo non connesso è connesso.
:::
