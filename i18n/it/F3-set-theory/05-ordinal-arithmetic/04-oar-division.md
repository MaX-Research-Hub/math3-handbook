---
title: Sottrazione e divisione
source: content/F3-set-theory/05-ordinal-arithmetic/04-oar-division.md
source_hash: "dbbd884e"
translator: agent
reviewed_by: ""
---

L'addizione e la moltiplicazione non sono commutative, quindi la sottrazione e la divisione hanno due lati. A sinistra funzionano come per i numeri naturali. A destra non funzionano. Questa sezione dimostra le forme a sinistra, che la forma normale della sezione seguente richiede.

## Sottrazione e divisione a sinistra

::: theorem thm:oar-division (Sottrazione e divisione)
Siano $\alpha$ e $\gamma$ ordinali.

1. Se $\alpha \le \gamma$, esiste esattamente un ordinale $\beta$ tale che $\alpha + \beta = \gamma$.
2. Se $\beta > 0$, esistono un unico ordinale $q$ e un unico ordinale $r$ tali che

$$
\alpha = \beta \cdot q + r \quad \text{e} \quad r < \beta .
$$ {#eq:oar-division}
:::

::: proof
1. Sia $D = \{\xi : \alpha \le \xi < \gamma\}$ con l'ordine di $\gamma$, e sia $\beta = \operatorname{type}(D)$. L'insieme $\gamma$ è $\alpha$ seguito da $D$, quindi è isomorfo ad $\alpha \oplus D$, e $\gamma = \alpha + \beta$ per la @prop:oar-add-type. Se inoltre $\alpha + \beta' = \gamma$, allora $\beta' = \beta$ per la cancellazione a sinistra, il punto 4 della @prop:oar-add-laws.
2. Sia $S = \{\xi : \beta \cdot \xi \le \alpha\}$. Contiene $0$. Poiché $\beta \ge 1$, il punto 6 della @prop:oar-mul-laws dà $\xi = 1 \cdot \xi \le \beta \cdot \xi$, quindi ogni elemento di $S$ è al più $\alpha$, e $S$ è un insieme. Sia $q = \sup S$. Per il punto 8 della @prop:oar-mul-laws, $\beta \cdot q = \sup \{\beta \cdot \xi : \xi \in S\} \le \alpha$, quindi $q \in S$ e $q$ è l'elemento massimo di $S$. Per il punto 1 esiste un $r$ tale che $\beta \cdot q + r = \alpha$. Se $r \ge \beta$, allora $\alpha \ge \beta \cdot q + \beta = \beta \cdot (q + 1)$, e $q + 1 \in S$, il che è falso. Quindi $r < \beta$.

Per l'unicità, sia $\beta \cdot q + r = \beta \cdot q' + r'$ con $r, r' < \beta$, e supponiamo $q < q'$. Allora $q + 1 \le q'$, e

$$
\beta \cdot q' + r' \ge \beta \cdot (q + 1) = \beta \cdot q + \beta > \beta \cdot q + r ,
$$

per i punti 3 e 4 della @prop:oar-mul-laws e i punti 3 e 6 della @prop:oar-add-laws. Questa è una contraddizione. Quindi $q = q'$, e allora $r = r'$ per la cancellazione a sinistra.
:::

::: lean thm:oar-division
:::

Scriviamo $\gamma - \alpha$ per il $\beta$ del punto 1, e chiamiamo $q$ e $r$ il quoziente e il resto della divisione di $\alpha$ per $\beta$. Mathlib li scrive $\alpha / \beta$ e $\alpha \mathbin{\%} \beta$.

::: example ex:oar-division (Divisione)
1. Dividi $\alpha = \omega^2 + \omega \cdot 3 + 5$ per $\omega$. Per la distributività a sinistra $\omega \cdot (\omega + 3) = \omega^2 + \omega \cdot 3$, quindi $\alpha = \omega \cdot (\omega + 3) + 5$, con quoziente $\omega + 3$ e resto $5 < \omega$.
2. Dividi $\omega^2 + 5$ per $\omega \cdot 2$. Qui $\omega \cdot 2 \cdot \omega = \omega \cdot (2 \cdot \omega) = \omega^2$, quindi il quoziente è $\omega$ e il resto è $5$.
3. Sottrai a sinistra: $\omega \cdot 2 - \omega = \omega$, e $(\omega + 5) - 3 = \omega + 5$, poiché $3 + (\omega + 5) = \omega + 5$.
:::

## A destra non funziona

La sottrazione a destra richiede $\xi$ tale che $\xi + \alpha = \gamma$. Non ha soluzione per $\alpha = 1$ e $\gamma = \omega$: un ordinale $\xi + 1$ è un successore, e $\omega$ è un limite. La divisione a destra richiede $\xi$ tale che $\xi \cdot \beta = \alpha$. Per $\beta = 2$ e $\alpha = \omega$ non ce n'è alcuna: $\xi \cdot 2 = \xi + \xi$ è un numero naturale quando $\xi$ lo è, e almeno $\omega \cdot 2$ quando $\xi \ge \omega$. Il punto 3 dell'esempio mostra un'altra differenza dai numeri naturali: $(\omega + 5) - 3$ non è minore di $\omega + 5$.

::: check chk:oar-division
1. Trova il quoziente e il resto della divisione di $\omega \cdot 7 + 4$ per $\omega \cdot 2$, e di $\omega^3$ per $\omega + 1$.
2. Calcola $\omega^2 - \omega$ e $(\omega^2 + \omega) - \omega^2$.
3. Esiste un ordinale $\xi$ tale che $\xi + \omega = \omega^2$? Esiste uno tale che $\xi + 1 = \omega^2$?
:::
