---
title: Vincoli con disuguaglianze
source: content/N2-multivariable-calculus/09-lagrange/05-lag-inequality.md
source_hash: "8a03c1c0"
translator: agent
reviewed_by: ""
---

Molti problemi ammettono una regione, non solo il suo bordo: il reddito massimo con un budget di al più $c$, o la temperatura più alta su una piastra chiusa. Prendiamo una regione $D = \{\mathbf{x} \in U : g(\mathbf{x}) \le c\}$. Un punto di estremo di $f$ su $D$ è un punto interno con $g < c$, dove si applica il Capitolo 7 e $\nabla f = \mathbf{0}$, oppure un punto del bordo $g = c$, dove si applica il teorema di Lagrange. In un punto del bordo il moltiplicatore ha anche un segno.

::: proposition prop:lag-boundary-sign (Il segno del moltiplicatore)
Siano $f$ e $g$ di classe $C^1$ su un insieme aperto $U$ di $\mathbb{R}^n$, e sia $D = \{\mathbf{x} \in U : g(\mathbf{x}) \le c\}$. Supponiamo che $f$ abbia un massimo locale su $D$ in un punto $\mathbf{a}$ con $g(\mathbf{a}) = c$ e $\nabla g(\mathbf{a}) \ne \mathbf{0}$. Allora $\nabla f(\mathbf{a}) = \lambda \nabla g(\mathbf{a})$ con $\lambda \ge 0$. In un minimo locale su $D$ vale lo stesso con $\lambda \le 0$.
:::

::: proof
Un massimo locale su $D$ è un massimo locale nell'insieme più piccolo $\{g = c\}$, quindi il @thm:lagrange-one-constraint dà il numero $\lambda$. Supponiamo che $\lambda < 0$ e muoviamoci da $\mathbf{a}$ dentro la regione lungo $-\nabla g(\mathbf{a})$: poniamo $\mathbf{x}(t) = \mathbf{a} - t \nabla g(\mathbf{a})$, $\psi(t) = g(\mathbf{x}(t))$ e $\varphi(t) = f(\mathbf{x}(t))$. Per la regola della catena,
$$ \psi'(0) = -\lVert \nabla g(\mathbf{a}) \rVert^2 < 0 , \qquad \varphi'(0) = -\nabla f(\mathbf{a}) \cdot \nabla g(\mathbf{a}) = -\lambda \lVert \nabla g(\mathbf{a}) \rVert^2 > 0 . $$
Una funzione con derivata negativa in $0$ è minore del suo valore in $0$ per $t > 0$ piccolo, e con derivata positiva è maggiore. Quindi per $t > 0$ piccolo si ha $g(\mathbf{x}(t)) < c$, dunque $\mathbf{x}(t)$ appartiene a $D$, e $f(\mathbf{x}(t)) > f(\mathbf{a})$. Questo è falso in un massimo locale su $D$, quindi $\lambda \ge 0$. Per un minimo usiamo $-f$.
:::

::: lean prop:lag-boundary-sign
:::

Il segno ha un significato semplice. Il gradiente $\nabla g$ punta verso l'esterno della regione, poiché $g$ cresce nella sua direzione. In un massimo sul bordo, $f$ non può crescere entrando nella regione, quindi $\nabla f$ punta anch'esso verso l'esterno, oppure è nullo.

Per una regione compatta il metodo diventa:

1. Troviamo i punti critici di $f$ all'interno, dove $g < c$.
2. Troviamo i punti del bordo dove $\nabla g = \mathbf{0}$.
3. Risolviamo le equazioni di Lagrange sul bordo, e controlliamo il segno di $\lambda$ per ogni soluzione.
4. Confrontiamo i valori. Il segno di $\lambda$ verifica il risultato: un massimo sul bordo deve avere $\lambda \ge 0$, e un minimo sul bordo deve avere $\lambda \le 0$.

::: example ex:lag-disc (Una funzione sul disco)
Troviamo i valori estremi di $f(x, y) = x^2 + 2y^2 - x$ sul disco unitario chiuso $x^2 + y^2 \le 1$.

All'interno, $\nabla f = (2x - 1, 4y) = \mathbf{0}$ solo in $(\tfrac12, 0)$, con $f = -\tfrac14$. Il bordo è la circonferenza, dove $\nabla g = (2x, 2y) \ne \mathbf{0}$. Le equazioni sul bordo sono
$$ 2x - 1 = 2\lambda x , \qquad 4y = 2\lambda y , \qquad x^2 + y^2 = 1 . $$
La seconda dà $y = 0$ oppure $\lambda = 2$.

- Se $y = 0$, allora $x = \pm 1$. In $(1, 0)$ la prima equazione dà $\lambda = \tfrac12$, e $f = 0$. In $(-1, 0)$ dà $\lambda = \tfrac32$, e $f = 2$.
- Se $\lambda = 2$, allora $2x - 1 = 4x$, quindi $x = -\tfrac12$ e $y = \pm \sqrt3/2$, con $f = \tfrac14 + \tfrac32 + \tfrac12 = \tfrac94$.

Quindi il valore massimo è $\tfrac94$, in $(-\tfrac12, \pm\sqrt3/2)$, con $\lambda = 2 \ge 0$ come richiede la proposizione. Il valore minimo è $-\tfrac14$, nel punto interno $(\tfrac12, 0)$. Il punto del bordo $(1, 0)$ risolve le equazioni ma ha $\lambda = \tfrac12 > 0$, quindi non può essere un minimo sul disco: $f$ decresce quando da lì ci si muove verso l'interno del disco. La @fig:lag-disc mostra le curve di livello.
:::

::: figure fig:lag-disc {fig=n2-lagrange-disc width=0.5}
Curve di livello di $f(x, y) = x^2 + 2y^2 - x$ e la circonferenza unitaria. Il valore minimo $-\tfrac14$ sul disco è nel punto interno $(\tfrac12, 0)$. La curva di livello $f = \tfrac94$ tocca la circonferenza da fuori nei due punti in cui $f$ è massima. La curva di livello $f = 0$ la tocca da dentro in $(1, 0)$, dove il moltiplicatore è positivo.
:::

## Più disuguaglianze

I problemi di pianificazione e di economia hanno molti vincoli $g_1 \le c_1, \dots, g_m \le c_m$. In un dato punto $\mathbf{a}$ della regione, un vincolo è attivo se $g_i(\mathbf{a}) = c_i$, e inattivo se $g_i(\mathbf{a}) < c_i$. Intorno a $\mathbf{a}$ un vincolo inattivo non limita affatto i punti.

::: remark rem:lag-kkt (Le condizioni di Karush, Kuhn e Tucker)
Supponiamo che $f$ abbia un massimo locale in $\mathbf{a}$ nella regione dove $g_i \le c_i$ per $i = 1, \dots, m$, e che i gradienti dei vincoli attivi in $\mathbf{a}$ siano linearmente indipendenti. Allora esistono numeri $\lambda_1, \dots, \lambda_m$ tali che
$$ \nabla f(\mathbf{a}) = \sum_{i=1}^{m} \lambda_i \nabla g_i(\mathbf{a}) , \qquad \lambda_i \ge 0 , \qquad \lambda_i \big( g_i(\mathbf{a}) - c_i \big) = 0 . $$
L'ultima condizione dice che $\lambda_i = 0$ per ogni vincolo inattivo. Queste sono le **condizioni di Karush-Kuhn-Tucker**. William Karush le scrisse nella sua tesi di laurea magistrale del 1939 [@karush1939], e Harold Kuhn e Albert Tucker le ritrovarono nel 1951 [@kuhn1951]. Con la condizione di indipendenza, la dimostrazione combina il @thm:lagrange-several-constraints per i vincoli attivi con il ragionamento della @prop:lag-boundary-sign, usato per un vincolo attivo alla volta. Condizioni più deboli richiedono risultati sui sistemi di disuguaglianze lineari, che appartengono al volume C4, *Ottimizzazione*.
:::

::: check chk:lag-inequality
1. Trova i valori estremi di $f(x, y) = xy$ sul disco chiuso $x^2 + y^2 \le 2$. Quale punto interno è un candidato, e che tipo di punto è?
2. Nei punti di massimo del punto 1, controlla il segno del moltiplicatore.
:::
