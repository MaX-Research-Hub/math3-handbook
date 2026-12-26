---
title: Il metodo di Perron
source: content/N9-partial-differential-equations/04-green-poisson/06-pgn-perron.md
source_hash: "d579b83b"
translator: agent
reviewed_by: ""
---

## La più grande funzione subarmonica

Sia $U$ un aperto limitato e sia $g$ continua su $\partial U$. Siano $m$ e $M$ il minimo e il massimo di $g$. Considera la famiglia
$$ S_g = \{ v \text{ continua su } \bar U , \text{ subarmonica su } U , \ v \le g \text{ su } \partial U \} . $$ {#eq:pgn-family}
Non è vuota, poiché la costante $m$ le appartiene. Se il problema di Dirichlet con dato $g$ ha una soluzione $h$, allora $v \le h$ per ogni $v \in S_g$, per la proprietà di confronto della @prop:plp-subharmonic-rules. Inoltre $h$ appartiene a $S_g$. Quindi $h$ è l'elemento più grande di $S_g$.

::: definition def:pgn-perron (Soluzione di Perron)
La **soluzione di Perron** per il dato $g$ è la funzione
$$ u_g(x) = \sup \{ v(x) : v \in S_g \} , \qquad x \in U . $$ {#eq:pgn-perron}
La costruzione di una funzione armonica come estremo superiore di questo tipo è il **metodo di Perron**.
:::

::: lean def:pgn-perron
:::

Per il confronto con la costante $M$, ogni $v \in S_g$ soddisfa $v \le M$. Quindi l'estremo superiore è finito, e $m \le u_g \le M$.

Tre proprietà della famiglia rendono possibile la dimostrazione. Se $v_1, v_2 \in S_g$, allora $\max(v_1, v_2) \in S_g$. Se $v \in S_g$ e $\bar B \subset U$ è una palla chiusa, allora il sollevamento $V$ di $v$ su $B$ appartiene a $S_g$ e $v \le V$. Il sollevamento esiste per il @thm:pgn-dirichlet-ball e non modifica $v$ su $\partial U$. Infine, una successione crescente di funzioni armoniche con un maggiorante ha un limite armonico (@cor:plp-harnack-principle).

::: theorem thm:pgn-perron (La soluzione di Perron è armonica) {lean="none: needs the Harnack principle and the harmonic lift on balls of R^n, which Mathlib does not have"}
Sia $U$ un aperto limitato e sia $g$ continua su $\partial U$. Allora $u_g$ è armonica su $U$. Se il problema di Dirichlet per $U$ e $g$ ha una soluzione, allora $u_g$ è questa soluzione su $U$.
:::

::: proof
L'ultima affermazione è stata dimostrata sopra, poiché $h \in S_g$ e $v \le h$ per ogni $v \in S_g$. Scrivi $u = u_g$. Sia $B$ una palla con $\bar B \subset U$ e sia $x_0 \in B$. È sufficiente mostrare che $u$ è armonica su $B$. Costruiamo una funzione armonica $V$ su $B$ che coincide con $u$ in $x_0$, e poi mostriamo che $V = u$ su tutta $B$.

*Passo 1.* Scegli $w_k \in S_g$ con $w_k(x_0) \to u(x_0)$, e poni $v_k = \max(m, w_1, \dots, w_k)$. Allora $v_k \in S_g$, $v_1 \le v_2 \le \dots$, e $v_k(x_0) \to u(x_0)$. Sia $V_k$ il sollevamento di $v_k$ su $B$. Per la @prop:plp-lift, $V_k \in S_g$, $v_k \le V_k$ e $V_1 \le V_2 \le \dots$. Quindi $v_k(x_0) \le V_k(x_0) \le u(x_0)$, e $V_k(x_0) \to u(x_0)$. Su $B$ le $V_k$ sono armoniche, crescenti e maggiorate da $M$. Per il principio di Harnack convergono su $B$ a una funzione armonica $V$. Vale $V \le u$ su $B$ e $V(x_0) = u(x_0)$.

*Passo 2.* Supponi che $V(x_1) < u(x_1)$ per qualche $x_1 \in B$. Per la definizione di $u$ esiste $w \in S_g$ con $V(x_1) < w(x_1)$. Poni $w_k' = \max(V_k, w) \in S_g$, e sia $W_k$ il suo sollevamento su $B$. Le $w_k'$ crescono, quindi crescono anche le $W_k$. Come nel passo 1 convergono su $B$ a una funzione armonica $W \le u$. Poiché $V_k \le w_k' \le W_k$, ottieni $V \le W$ su $B$.

*Passo 3.* In $x_0$ vale $u(x_0) = V(x_0) \le W(x_0) \le u(x_0)$. Quindi la funzione armonica $W - V \ge 0$ ha il minimo $0$ nel punto $x_0$ di $B$. Una palla è connessa, e per il principio del massimo forte $W = V$ su $B$. Ma $W(x_1) \ge w(x_1) > V(x_1)$. Questa contraddizione mostra che $V = u$ su $B$.
:::

::: example ex:pgn-perron-disc (Funzioni che crescono fino alla soluzione)
Sia $U$ il disco unitario e $g(y) = y_1^2$ sulla circonferenza. La soluzione è $u = \frac12 (1 + x_1^2 - x_2^2)$. La funzione $v = x_1^2$ appartiene a $S_g$, con $v = g$ sulla circonferenza. Il suo sollevamento sul disco di raggio $\rho < 1$ centrato in $0$ è $\frac12 (\rho^2 + x_1^2 - x_2^2)$ lì. Per $\rho \to 1$ i sollevamenti crescono fino a $u$ (@fig:pgn-perron). Elementi più piccoli di $S_g$ sono la costante $0$ e $2|x_1| s - s^2$ per $0 < s < 1$, poiché $(|y_1| - s)^2 \ge 0$.
:::

::: figure fig:pgn-perron {fig=n9-pgn-perron width=0.75}
Elementi di $S_g$ per il disco unitario e $g = y_1^2$, sulla retta $x_2 = 0$: la funzione $\max(0, |x_1| - \frac14)$, la funzione $x_1^2$, e i sollevamenti di $x_1^2$ sui dischi di raggio $0.5$ e $0.8$. La curva spessa è la soluzione $\frac12(1 + x_1^2)$.
:::

## Quali valori al bordo si raggiungono

I limiti di $u_g$ al bordo possono non essere quelli attesi, come mostra la sezione seguente.

::: definition def:pgn-regular (Punto di bordo regolare)
Sia $U$ un aperto limitato. Un punto $x_0 \in \partial U$ è un **punto di bordo regolare** se $u_g(x) \to g(x_0)$ per $x \to x_0$, $x \in U$, per ogni $g$ continua su $\partial U$.
:::

::: lean def:pgn-regular
:::

Un criterio di regolarità usa una funzione di confronto. Una *barriera* in $x_0$ è una funzione $\beta$ continua su $\bar U$ e superarmonica su $U$, con $\beta(x_0) = 0$ e $\beta > 0$ su $\bar U \setminus \{x_0\}$.

::: lemma lem:pgn-barrier (Barriere) {lean="none: needs the Perron method and the maximum principle for subharmonic functions on R^n, which Mathlib does not have"}
Sia $U$ un aperto limitato e $x_0 \in \partial U$.

1. Se esiste una barriera in $x_0$, allora $x_0$ è regolare.
2. È sufficiente avere una barriera vicino a $x_0$: un numero $\rho > 0$ e una funzione $\beta$ continua su $\bar U \cap \bar B(x_0, \rho)$, superarmonica su $U \cap B(x_0, \rho)$, uguale a $0$ in $x_0$ e positiva altrove.
:::

::: proof
*Parte 1.* Sia $\varepsilon > 0$. Scegli $\delta > 0$ con $|g(y) - g(x_0)| \le \varepsilon$ per $y \in \partial U$, $|y - x_0| < \delta$. Sull'insieme compatto $\bar U \setminus B(x_0, \delta)$ la barriera ha un minimo positivo. Quindi esiste $c > 0$ tale che $c\beta \ge 2 \max |g|$ lì. Allora per ogni $y \in \partial U$
$$ g(x_0) - \varepsilon - c\beta(y) \le g(y) \le g(x_0) + \varepsilon + c\beta(y) . $$ {#eq:pgn-barrier-bounds}
Il primo membro, come funzione su $\bar U$, è continuo e subarmonico. Quindi appartiene a $S_g$, ed è al più $u_g$. Per ogni $v \in S_g$ la funzione $v - c\beta$ è subarmonica, e per la disuguaglianza destra è al più $g(x_0) + \varepsilon$ su $\partial U$. Per il confronto è al più $g(x_0) + \varepsilon$ su $U$. Prendi l'estremo superiore rispetto a $v$. In tutto, $|u_g(x) - g(x_0)| \le \varepsilon + c\beta(x)$ su $U$. Per $x \to x_0$, $\beta(x) \to 0$, e il primo membro è al più $2\varepsilon$ vicino a $x_0$.

*Parte 2.* Sia $E$ l'insieme dei punti di $\bar U$ con $\frac{\rho}{2} \le |x - x_0| \le \rho$. È compatto. Sia $s > 0$ il minimo di $\beta$ su $E$, oppure poni $s = 1$ se $E$ è vuoto. Poni $\beta' = \min(\beta, s)$ per $|x - x_0| \le \frac\rho2$ e $\beta' = s$ per gli altri $x \in \bar U$. Su $E$ vale $\min(\beta, s) = s$, quindi $\beta'$ è continua. Ogni punto di $U$ ha un intorno su cui $\beta'$ è $\min(\beta, s)$ oppure la costante $s$. Entrambe sono superarmoniche, per la parte 1 della @prop:plp-subharmonic-rules applicata a $-\beta$ e $-s$. Quindi $\beta'$ è una barriera.
:::

L'insieme $U$ ha una palla esterna in $x_0 \in \partial U$ se esiste una palla aperta $B(a, R)$ con $B(a, R) \cap U = \emptyset$ e $|x_0 - a| = R$ (@fig:pgn-exterior-ball).

::: figure fig:pgn-exterior-ball {fig=n9-pgn-exterior-ball width=0.95}
(a) Una regione con una palla esterna in $x_0$. La palla più piccola incontra la chiusura della regione solo in $x_0$. (b) La barriera $\beta(x) = \frac{1}{R} - \frac{1}{|x - a|}$ in $\mathbb{R}^3$ sulla retta da $a$ per $x_0$, con $R = 1$.
:::

::: theorem thm:pgn-regular (Il problema di Dirichlet su un insieme limitato) {lean="none: needs the Perron method with barriers, which Mathlib does not have"}
Sia $U$ un aperto limitato in $\mathbb{R}^n$, $n \ge 2$.

1. Se $U$ ha una palla esterna in $x_0 \in \partial U$, allora $x_0$ è un punto di bordo regolare.
2. Il problema di Dirichlet
$$ \Delta u = 0 \ \text{ su } U , \qquad u = g \ \text{ su } \partial U , \qquad u \text{ continua su } \bar U , $$ {#eq:pgn-dirichlet}
ha una soluzione per ogni $g$ continua su $\partial U$ se e solo se ogni punto di bordo è regolare. La soluzione è allora unica e coincide con $u_g$ su $U$.

In particolare, l'@eq:pgn-dirichlet ha una e una sola soluzione per ogni $g$ continua se $U$ ha una palla esterna in ogni punto di bordo.
:::

::: proof
*Parte 1.* Sia $B(a, R)$ la palla esterna. Sostituiscila con la palla $B(a', R')$ con $R' = \frac R2$ e $a' = \frac12(a + x_0)$. La sua chiusura è contenuta in $B(a, R) \cup \{x_0\}$. La palla aperta $B(a, R)$ non incontra $U$, quindi non incontra $\bar U$. Quindi $\bar B(a', R') \cap \bar U = \{x_0\}$. Ora sia
$$ \beta(x) = \Phi(x_0 - a') - \Phi(x - a') . $$ {#eq:pgn-ball-barrier}
È armonica su $\mathbb{R}^n \setminus \{a'\}$ e vale $0$ per $|x - a'| = R'$. Poiché $\Phi(z)$ decresce strettamente al crescere di $|z|$, è positiva per $|x - a'| > R'$, e quindi su $\bar U \setminus \{x_0\}$. Così $\beta$ è una barriera e si può applicare il @lem:pgn-barrier.

*Parte 2.* Supponi che tutti i punti di bordo siano regolari. Poni $u = u_g$ su $U$ e $u = g$ su $\partial U$. Per il @thm:pgn-perron è armonica su $U$. Sia $x_0 \in \partial U$. Per $x \in U$, $u(x) \to g(x_0)$ per $x \to x_0$ per la regolarità, e per $x \in \partial U$ per la continuità di $g$. Quindi $u$ è continua su $\bar U$, ed è una soluzione. È l'unica, per il @cor:plp-uniqueness.

Viceversa, supponi che esista una soluzione per ogni $g$. Per il @thm:pgn-perron coincide con $u_g$ su $U$, e poiché è continua su $\bar U$, $u_g(x) \to g(x_0)$ per ogni $x_0 \in \partial U$. Quindi ogni punto di bordo è regolare. L'ultima affermazione segue da entrambe le parti.
:::

Un insieme convesso ha una palla esterna di ogni raggio in ogni punto di bordo, dall'altra parte di un piano di supporto. Quindi il problema di Dirichlet è risolvibile sui cubi, sui poliedri convessi e su tutti gli altri aperti convessi limitati. Supponi che il bordo sia localmente il grafico di una funzione di classe $C^2$, con $U$ da un solo lato. Allora $U$ ha una palla esterna in ogni punto, poiché le derivate seconde limitano la curvatura. Un vertice che punta verso l'interno della regione non ha una palla esterna. Per $n = 2$, l'@exr:pgn-exterior-cone mostra che basta un cono esterno.

::: corollary cor:pgn-green-exists (Esistenza della funzione di Green) {lean="none: needs the solution of the Dirichlet problem on a bounded open set, which Mathlib does not have"}
Sia $U$ un aperto limitato i cui punti di bordo sono tutti regolari. Allora $U$ ha una funzione di Green. Se $f$ è di classe $C^1$ su $\mathbb{R}^n$ e nulla all'esterno di una palla, allora $-\Delta u = f$ su $U$ con $u = g$ su $\partial U$ ha una e una sola soluzione continua su $\bar U$, per ogni $g$ continua.
:::

::: proof
Per $x \in U$ la funzione $y \mapsto \Phi(y - x)$ è continua su $\partial U$, quindi esiste la funzione $h_x$ della @def:pgn-green. Per la seconda affermazione sia $N$ il potenziale newtoniano di $f$. Per il @thm:pgn-newtonian, $u$ è una soluzione se e solo se $u - N$ è armonica su $U$ con valori al bordo $g - N$. Di funzioni di questo tipo ce n'è una e una sola.
:::

::: check chk:pgn-perron
1. In quale punto della dimostrazione del @thm:pgn-perron si usa il massimo di due elementi di $S_g$?
2. Sia $U = (0, 1)$ e $n = 1$. Quali funzioni sono subarmoniche, e quanto vale $u_g$?
3. Sia $U$ il guscio $1 < |x| < 2$. Quale punto $a$ e quale raggio $R$ danno una palla esterna in un punto $x_0$ con $|x_0| = 1$?
:::
