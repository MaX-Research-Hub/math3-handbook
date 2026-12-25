---
title: La forma normale di Cantor
source: content/F3-set-theory/05-ordinal-arithmetic/05-oar-cantor-normal-form.md
source_hash: "92f22db8"
translator: agent
reviewed_by: ""
---

Ogni numero naturale ha esattamente una notazione in base 10, e in ogni altra base $b \ge 2$. Lo stesso vale per gli ordinali, con una base qualsiasi $b \ge 2$. In base $\omega$ le cifre sono numeri naturali, e la notazione è la forma normale di Cantor.

## Forme normali

::: definition def:oar-normal-form (Forma normale)
Sia $b \ge 2$ un ordinale. Una *forma normale in base $b$* di un ordinale $\alpha$ è un'espressione

$$
\alpha = b^{\beta_1} \cdot \gamma_1 + b^{\beta_2} \cdot \gamma_2 + \dots + b^{\beta_k} \cdot \gamma_k
$$ {#eq:oar-normal-form}

con $k \ge 0$, esponenti $\beta_1 > \beta_2 > \dots > \beta_k$, e cifre $0 < \gamma_i < b$. Per $k = 0$ la somma è vuota e $\alpha = 0$. Per $b = \omega$ le cifre sono numeri naturali $c_i > 0$, e l'espressione è la **forma normale di Cantor** di $\alpha$:

$$
\alpha = \omega^{\beta_1} \cdot c_1 + \dots + \omega^{\beta_k} \cdot c_k .
$$
:::

::: lean def:oar-normal-form
:::

Per un numero naturale $b$ e un numero naturale $\alpha$, gli esponenti sono anch'essi numeri naturali, e la forma normale in base $b$ è la notazione abituale in base $b$, con le cifre $0$ omesse. Per esempio $35 = 2^5 + 2^1 + 2^0$ in base 2.

Il primo lemma limita una forma normale con il suo termine principale.

::: lemma lem:oar-normal-bound (Una forma normale è minore della potenza successiva)
Se $\beta_1 > \dots > \beta_k$ e $0 < \gamma_i < b$, con $k \ge 1$, allora

$$
b^{\beta_1} \le b^{\beta_1} \cdot \gamma_1 + \dots + b^{\beta_k} \cdot \gamma_k < b^{\beta_1} \cdot (\gamma_1 + 1) \le b^{\beta_1 + 1} .
$$
:::

::: proof
La prima disuguaglianza vale perché $\gamma_1 \ge 1$. L'ultima vale perché $\gamma_1 + 1 \le b$. Per quella centrale usiamo l'induzione su $k$. Per $k = 1$, il termine $b^{\beta_1} \cdot \gamma_1$ è minore di $b^{\beta_1} \cdot \gamma_1 + b^{\beta_1} = b^{\beta_1} \cdot (\gamma_1 + 1)$. Per $k > 1$, la coda $b^{\beta_2} \cdot \gamma_2 + \dots$ è minore di $b^{\beta_2 + 1} \le b^{\beta_1}$, per ipotesi. Aggiungi $b^{\beta_1} \cdot \gamma_1$ a sinistra, e usa il punto 3 della @prop:oar-add-laws.
:::

::: lean lem:oar-normal-bound
:::

## Esistenza e unicità

::: theorem thm:oar-cantor-normal-form (Forma normale di Cantor)
Sia $b \ge 2$. Ogni ordinale $\alpha$ ha esattamente una forma normale in base $b$. In particolare, ogni ordinale $\alpha > 0$ si può scrivere in un solo modo come

$$
\alpha = \omega^{\beta_1} \cdot c_1 + \dots + \omega^{\beta_k} \cdot c_k
$$

con $\beta_1 > \dots > \beta_k$ e numeri naturali $c_i > 0$.
:::

::: proof
*Esistenza.* Usiamo l'induzione su $\alpha$. Per $\alpha = 0$ prendi $k = 0$. Sia $\alpha > 0$, e sia $S = \{\beta : b^\beta \le \alpha\}$. Contiene $0$, e ogni suo elemento è al più $\alpha$, per il punto 6 della @prop:oar-exp-laws. Sia $\beta_1 = \sup S$. Per il punto 7 della @prop:oar-exp-laws, $b^{\beta_1} = \sup \{b^\beta : \beta \in S\} \le \alpha$, quindi $\beta_1$ è l'elemento massimo di $S$. Dividiamo con il @thm:oar-division:

$$
\alpha = b^{\beta_1} \cdot \gamma_1 + \rho , \qquad \rho < b^{\beta_1} .
$$

Qui $\gamma_1 > 0$, altrimenti $\alpha = \rho < b^{\beta_1}$. E $\gamma_1 < b$, altrimenti $\alpha \ge b^{\beta_1} \cdot b = b^{\beta_1 + 1}$, e $\beta_1 + 1 \in S$. Ora $\rho < b^{\beta_1} \le \alpha$, quindi $\rho$ ha una forma normale per ipotesi. Se $\rho > 0$, il suo esponente principale $\beta_2$ soddisfa $b^{\beta_2} \le \rho < b^{\beta_1}$, quindi $\beta_2 < \beta_1$ per il punto 4 della @prop:oar-exp-laws. Metti il termine $b^{\beta_1} \cdot \gamma_1$ davanti alla forma normale di $\rho$.

*Unicità.* Ancora per induzione su $\alpha$. Prendiamo una forma normale dell'@eq:oar-normal-form di $\alpha > 0$. Per il @lem:oar-normal-bound, $b^{\beta_1} \le \alpha < b^{\beta_1 + 1}$, quindi $\beta_1$ è il più grande $\beta$ tale che $b^\beta \le \alpha$. La coda $\rho = b^{\beta_2} \cdot \gamma_2 + \dots$ è minore di $b^{\beta_2 + 1} \le b^{\beta_1}$, quindi $\alpha = b^{\beta_1} \cdot \gamma_1 + \rho$ è una divisione di $\alpha$ per $b^{\beta_1}$, e $\gamma_1$ e $\rho$ sono il quoziente e il resto del @thm:oar-division. Quindi $\beta_1$, $\gamma_1$ e $\rho$ dipendono solo da $\alpha$. Poiché $\rho < \alpha$, l'ipotesi induttiva dice che $\rho$ ha una sola forma normale.
:::

::: lean thm:oar-cantor-normal-form
:::

La dimostrazione è un algoritmo, se sai calcolare con gli ordinali in gioco: prendi la più grande potenza $b^{\beta_1}$ che non supera $\alpha$, dividi, e ripeti con il resto. Per i numeri naturali in base 10, questo è il modo abituale di trovare le cifre.

::: example ex:oar-normal-forms (Forme normali)
1. $(\omega + 1) \cdot 2 = \omega \cdot 2 + 1 = \omega^1 \cdot 2 + \omega^0 \cdot 1$, per la @sec:oar-multiplication.
2. $\omega \cdot 3 + \omega^2 = \omega^2$: la potenza principale di $\alpha = \omega \cdot 3 + \omega^2$ è $\omega^2$, il quoziente per $\omega^2$ è $1$, e il resto è $0$. Il termine più piccolo a sinistra viene assorbito.
3. $2^{\omega + 1} = 2^\omega \cdot 2 = \omega \cdot 2$. In base 2 questo ordinale è il termine singolo $2^{\omega + 1}$, e in base $\omega$ è $\omega \cdot 2$.
4. L'ordinale $\omega^{\omega + 1} \cdot 2 + \omega^3 + 5$ è in forma normale di Cantor. I suoi esponenti $\omega + 1$, $3$ e $0$ hanno anch'essi una forma normale: $\omega + 1 = \omega^1 + \omega^0$, $3 = \omega^0 \cdot 3$, e l'esponente $1$ di $\omega^1$ è $\omega^0$.
:::

## Le forme normali come alberi

Il punto 4 dell'esempio scrive gli esponenti in forma normale, e poi i loro esponenti, e così via. Il risultato è un albero, disegnato nella @fig:oar-cnf-tree. Ogni nodo è un termine $\omega^\beta \cdot c$; contiene il coefficiente $c$, e i suoi figli sono i termini della forma normale di $\beta$. Le foglie sono i termini $\omega^0 \cdot c = c$.

::: figure fig:oar-cnf-tree {fig=f3-oar-cnf-tree width=0.85}
La forma normale di Cantor di $\omega^{\omega + 1} \cdot 2 + \omega^3 + 5$ come albero. La radice ha un figlio per ogni termine. Sotto un termine $\omega^\beta \cdot c$ pendono i termini della forma normale dell'esponente $\beta$. Un termine con esponente $0$ è una foglia.
:::

Gli esponenti non sono per forza minori di $\alpha$. Il punto 6 della @prop:oar-exp-laws dà $\beta_1 \le \omega^{\beta_1} \le \alpha$, ma l'uguaglianza può verificarsi: se $\omega^\varepsilon = \varepsilon$, allora la forma normale di $\varepsilon$ è $\omega^\varepsilon$, e il suo albero non è finito. La sezione successiva mostra che questo non accade sotto l'ordinale $\varepsilon_0$.

::: check chk:oar-cantor-normal-form
1. Scrivi $\omega \cdot 2 + 3 + \omega$ e $(\omega^2 + 1) \cdot \omega$ in forma normale di Cantor.
2. Scrivi il numero naturale $100$ in forma normale in base $3$.
3. Scrivi $\omega^\omega$ in forma normale in base $2$. (Usa $2^\omega = \omega$.)
:::
