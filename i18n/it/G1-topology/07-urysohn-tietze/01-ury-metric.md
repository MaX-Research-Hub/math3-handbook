---
title: Il caso metrico
source: content/G1-topology/07-urysohn-tietze/01-ury-metric.md
source_hash: "b5f1fd79"
translator: agent
reviewed_by: ""
---

Siano $A$ e $B$ due insiemi chiusi non vuoti e disgiunti di uno spazio metrico $X$. Per la @prop:mcont-urysohn la funzione
$$ g(x) = \frac{d(x, A)}{d(x, A) + d(x, B)} $$
è continua, con $g = 0$ su $A$ e $g = 1$ su $B$. In uno spazio normale non c'è una distanza, quindi ci serve un'altra strada per arrivare a una funzione così. La strada passa dagli insiemi in cui $g$ è piccola.

## Insiemi di livello

Per $0 < r \le 1$ poni $U_r = \{ x : g(x) < r \}$. Ogni $U_r$ è aperto, poiché $g$ è continua. Ognuno contiene $A$, e $U_1 = X \setminus B$. Per $r < s$ l'insieme chiuso $\{ x : g(x) \le r \}$ contiene $U_r$, quindi contiene $\overline{U_r}$, ed è contenuto in $U_s$. Dunque
$$ A \subseteq U_r, \qquad \overline{U_r} \subseteq U_s \quad \text{per } r < s, \qquad U_1 = X \setminus B . $$ {#eq:ury-nested}
La funzione $g$ si ricava da questi insiemi: $g(x)$ è l'estremo inferiore degli $r$ tali che $x \in U_r$. Il piano della dimostrazione generale è costruire insiemi aperti con le proprietà @eq:ury-nested usando solo la normalità, e poi definire la funzione con questo estremo inferiore. Il secondo passo richiede solo una quantità numerabile di insiemi e va bene in ogni spazio topologico.

## Una funzione da insiemi aperti incastriati

Un insieme $D \subseteq [0, 1]$ è denso in $[0, 1]$ quando ogni intervallo aperto di $\mathbb{R}$ che incontra $[0, 1]$ in più di un punto contiene un punto di $D$. I razionali diadici $k/2^n$ con $0 \le k \le 2^n$ formano un insieme così.

::: lemma lem:ury-family (Una funzione da insiemi aperti incastriati)
Sia $X$ uno spazio topologico, sia $D$ un sottoinsieme denso di $[0, 1]$ con $1 \in D$, e siano $(U_r)_{r \in D}$ insiemi aperti di $X$ tali che $\overline{U_r} \subseteq U_s$ ogni volta che $r < s$. Poni
$$ f(x) = \inf \big( \{ r \in D : x \in U_r \} \cup \{ 1 \} \big) . $$
Allora $f \colon X \to [0, 1]$ è continua. Poi $f \le r$ su $\overline{U_r}$, e $f \ge r$ fuori da $U_r$.
:::

::: proof
Cominciamo dalle due disuguaglianze. Sia $x \in \overline{U_r}$. Per ogni $s \in D$ con $s > r$ vale $x \in \overline{U_r} \subseteq U_s$, quindi $f(x) \le s$. Quando $r < 1$ questi $s$ si avvicinano a $r$ quanto si vuole, quindi $f(x) \le r$; quando $r = 1$ la maggiorazione è ovvia. Sia poi $x \notin U_r$. Per $s < r$ in $D$ vale $U_s \subseteq \overline{U_s} \subseteq U_r$, quindi $x \notin U_s$. Quindi ogni $s$ con $x \in U_s$ è maggiore di $r$, e $f(x) \ge r$.

Per il criterio della sottobase per la continuità (@prop:tmap-subbasis-test) basta mostrare che gli insiemi $f^{-1}([0, a))$ e $f^{-1}((b, 1])$ sono aperti, poiché gli insiemi $[0, a)$ e $(b, 1]$ formano una sottobase di $[0, 1]$. Prendi $0 < a \le 1$; per $a > 1$ il primo insieme è $X$. Se $f(x) < a$, allora $x \in U_r$ per qualche $r \in D$ con $r < a$, per la definizione di estremo inferiore. Viceversa, $x \in U_r$ con $r < a$ dà $f(x) \le r < a$. Dunque
$$ f^{-1}([0, a)) = \bigcup_{r \in D, \, r < a} U_r , $$
un'unione di insiemi aperti. Ora prendi $0 \le b < 1$. Se $f(x) > b$, scegli $r < s$ in $D$ con $b < r < s < f(x)$. Allora $x \notin U_s$, altrimenti $f(x) \le s$, e quindi $x \notin \overline{U_r}$. Viceversa, $x \notin \overline{U_r}$ con $r > b$ dà $x \notin U_r$ e quindi $f(x) \ge r > b$. Dunque
$$ f^{-1}((b, 1]) = \bigcup_{r \in D, \, r > b} \big( X \setminus \overline{U_r} \big) , $$
anche questa un'unione di insiemi aperti.
:::

Per gli insiemi di livello della funzione metrica $g$, con $D = (0, 1]$, il lemma ridà $f = g$. Nel caso generale prenderemo per $D$ i razionali diadici, perché così gli insiemi si possono scegliere uno alla volta. Il lemma non richiede che $A \subseteq U_r$ né che $U_1 = X \setminus B$. Queste condizioni fissano soltanto i valori di $f$: se $A \subseteq U_0$, allora $f = 0$ su $A$, e se $U_1 = X \setminus B$, allora $f = 1$ su $B$.

::: check chk:ury-metric
1. Sia $X = \mathbb{R}$, $A = \{ 0 \}$ e $B = \{ 1 \}$. Trova gli insiemi $U_r = \{ g < r \}$ per $0 < r \le 1$.
2. Nel @lem:ury-family prendi $X = \mathbb{R}$ e $U_r = (-\infty, r)$ per $r$ nei razionali diadici di $[0, 1]$. Quanto vale $f$?
3. Perché nella dimostrazione del @lem:ury-family si scelgono due punti $r < s$ tra $b$ e $f(x)$, e non uno solo?
:::
