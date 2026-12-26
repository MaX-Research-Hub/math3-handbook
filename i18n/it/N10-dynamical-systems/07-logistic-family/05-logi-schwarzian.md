---
title: La derivata di Schwarz
source: content/N10-dynamical-systems/07-logistic-family/05-logi-schwarzian.md
source_hash: "895b89f9"
translator: agent
reviewed_by: ""
---

Il diagramma di biforcazione mostra al più un ciclo attrattivo per ogni $\mu$, e trova quel ciclo seguendo l'orbita di $\frac12$. Nessuna delle due proprietà vale per ogni applicazione liscia di un intervallo. Valgono tutte e due per l'applicazione logistica, perché una certa combinazione delle sue derivate è negativa. Singer trovò questa combinazione nel 1978 [@singer1978].

## La derivata di Schwarz

::: definition def:logi-schwarzian (Derivata di Schwarz)
Sia $f$ una funzione di classe $C^3$ su un intervallo. In un punto $x$ con $f'(x) \ne 0$, la **derivata di Schwarz** di $f$ è
$$ S f(x) = \frac{f'''(x)}{f'(x)} - \frac32 \left( \frac{f''(x)}{f'(x)} \right)^2 . $$ {#eq:logi-schwarzian}
:::

Per l'applicazione logistica, $f_\mu'(x) = \mu (1 - 2x)$, $f_\mu'' = -2\mu$ e $f_\mu''' = 0$, quindi
$$ S f_\mu(x) = -\frac32 \cdot \frac{4}{(1 - 2x)^2} = -\frac{6}{(1 - 2x)^2} < 0 $$
per $x \ne \frac12$, per ogni $\mu$. Ogni polinomio di grado almeno $2$ la cui derivata ha solo radici reali soddisfa $S f < 0$ (@exr:logi-schwarzian-examples). Un'applicazione di Möbius $(ax + b)/(cx + d)$ ha $S f = 0$, e $S f$ misura quanto $f$ si discosta da un'applicazione di questo tipo.

Con $N = f''/f' = (\log |f'|)'$ la definizione diventa
$$ S f = N' - \tfrac12 N^2 , $$ {#eq:logi-schwarzian-n}
dato che $N' = f'''/f' - (f''/f')^2$. Questa forma rende breve il calcolo seguente.

::: proposition prop:logi-schwarzian-composition (La derivata di Schwarz di una composizione)
Siano $f$ e $g$ di classe $C^3$, con $f'(x) \ne 0$ e $g'(f(x)) \ne 0$. Allora
$$ S(g \circ f)(x) = S g(f(x)) \, f'(x)^2 + S f(x) . $$ {#eq:logi-composition}
In particolare, se $S f < 0$ e $S g < 0$ ovunque siano definite, allora $S(g \circ f) < 0$, e $S(f^n) < 0$ per ogni $n \ge 1$ nei punti dove $(f^n)' \ne 0$.
:::

::: proof
Sia $h = g \circ f$. Per la regola della catena (@thm:chain-rule), $\log |h'| = \log |g' \circ f| + \log |f'|$, e la derivata è
$$ N_h = (N_g \circ f) \, f' + N_f . $$
Deriva ancora, con $(N_g \circ f)' = (N_g' \circ f) f'$ e $f'' = N_f f'$:
$$ N_h' = (N_g' \circ f) \, f'^2 + (N_g \circ f) \, N_f f' + N_f' . $$
Inoltre $\frac12 N_h^2 = \frac12 (N_g \circ f)^2 f'^2 + (N_g \circ f) N_f f' + \frac12 N_f^2$. Nella differenza i termini centrali si cancellano, e dall'@eq:logi-schwarzian-n segue l'@eq:logi-composition. Se $S g < 0$ e $S f < 0$, i due termini a destra sono negativi. L'affermazione per $f^n$ segue per induzione, poiché $(f^n)'(x) \ne 0$ significa che $f'$ non si annulla in $x, f(x), \ldots, f^{n-1}(x)$.
:::

La @fig:logi-schwarzian mostra $S f_\mu$ e $S(f_\mu^2)$. La seconda ha tre avvallamenti, nei tre punti critici di $f_\mu^2$: il punto $\frac12$ e i due punti che $f_\mu$ manda in $\frac12$.

::: figure fig:logi-schwarzian {fig=n10-logi-schwarzian panels=2 width=1.0}
La derivata di Schwarz su scala logaritmica, da $-1$ fino a $-10^4$. (a) $S f_\mu(x) = -6/(1 - 2x)^2$, la stessa per ogni $\mu$: vale $-6$ agli estremi e tende a $-\infty$ in $\frac12$. (b) $S(f_\mu^2)$ per $\mu = 3.2$, calcolata con l'@eq:logi-composition. È negativa ovunque sia definita e tende a $-\infty$ nei tre punti critici di $f_\mu^2$.
:::

## Il principio di minimo

Una derivata di Schwarz negativa controlla la forma di $|f'|$.

::: lemma lem:logi-minimum (Principio di minimo)
Sia $f$ di classe $C^3$ su un intervallo $J$ con $f' \ne 0$ e $S f < 0$ su $J$. Allora $|f'|$ non ha un minimo locale nell'interno di $J$. In particolare, su un intervallo chiuso $[u, v] \subseteq J$, la funzione $|f'|$ assume il suo valore minimo solo in $u$ o in $v$.
:::

::: proof
Supponi che $f' > 0$ su $J$; altrimenti sostituisci $f$ con $-f$, che ha la stessa derivata di Schwarz. Sia $x$ un punto interno dove $f'$ ha un minimo locale. Allora $f''(x) = 0$, e $S f(x) = f'''(x)/f'(x) < 0$ dà $f'''(x) < 0$. Quindi $f'$ ha un massimo locale stretto in $x$ per il criterio della seconda derivata, e questo contraddice l'ipotesi di minimo locale.
:::

## Il teorema di Singer

Sia $\{ q_0, \ldots, q_{m-1} \}$ un ciclo attrattivo di un'applicazione continua $f$ di $[0, 1]$, dove ogni $q_j$ è un punto fisso attrattivo di $f^m$ (@def:orb-attracting-point). Il *bacino* di $q_j$ è l'insieme dei punti $x$ tali che $f^{mn}(x) \to q_j$ per $n \to \infty$. È aperto, essendo l'unione delle controimmagini con $f^{mn}$ di un intorno $U$ di $q_j$ come nella @def:orb-attracting-point. Il *bacino immediato* del ciclo è l'unione delle componenti di questi bacini che contengono i punti $q_j$.

::: theorem thm:logi-singer (Teorema di Singer)
Sia $f \colon [0, 1] \to [0, 1]$ di classe $C^3$ con un numero finito di punti critici e con $S f < 0$ in tutti gli altri punti. Allora il bacino immediato di ogni ciclo attrattivo di $f$ contiene un punto critico di $f$, o il punto $0$, o il punto $1$.
:::

::: proof
Sia $\{ q_0, \ldots, q_{m-1} \}$ un ciclo attrattivo, con $q_{j+1} = f(q_j)$, e sia $W_j$ la componente del bacino di $q_j$ che contiene $q_j$. Supponi che nessun $W_j$ contenga un punto critico di $f$, né $0$ né $1$. L'applicazione $f$ manda il bacino di $q_j$ nel bacino di $q_{j+1}$, e $f(W_j)$ è connesso e contiene $q_{j+1}$, quindi $f(W_j) \subseteq W_{j+1}$, con $W_m = W_0$. Sia $g = f^m$ e $W = W_0 = (a, b)$, un intervallo aperto poiché non contiene $0$ né $1$. Allora $g(W) \subseteq W$, e $g' \ne 0$ su $W$ per la regola della catena, poiché $W, f(W), \ldots, f^{m-1}(W)$ non contengono punti critici. Quindi $g$ è strettamente monotona su $W$, e lì $S g < 0$ per la @prop:logi-schwarzian-composition.

L'estremo $a$ non appartiene al bacino di $q_0$, e per continuità $g(a) \in [a, b]$. Se $g(a)$ fosse in $W$, per continuità un intorno di $a$ sarebbe mandato in $W$ e apparterrebbe al bacino, e la componente $W$ sarebbe più grande. Quindi $g(a) \in \{ a, b \}$, e analogamente $g(b) \in \{ a, b \}$. Poiché $g$ è strettamente monotona su $[a, b]$, manda $\{ a, b \}$ in se stesso. Sia $h = g^2$. Cresce su $[a, b]$, fissa $a$, $q_0$ e $b$, e $S h < 0$ su $W$. Su $(a, q_0)$ vale $h(x) > x$: altrimenti, per il @lem:logi-monotone, l'orbita di $x$ rispetto a $h$ decrescerebbe verso un punto fisso in $[a, x]$, mentre tende a $q_0$. Allo stesso modo $h(x) < x$ su $(q_0, b)$. Per il teorema di Lagrange esistono $u \in (a, q_0)$ con $h'(u) = 1$ e $v \in (q_0, b)$ con $h'(v) = 1$.

Poiché $q_0$ è attrattivo per $h$, vale $h'(q_0) \le 1$, per la @prop:orb-repelling. Se $h'(q_0) < 1$, allora $h'$ assume il suo valore minimo su $[u, v]$ in un punto interno. Se $h'(q_0) = 1$, allora o il valore minimo è minore di $1$ e viene assunto in un punto interno, oppure è $1$ e viene assunto in $q_0$. Nei due casi c'è una contraddizione con il @lem:logi-minimum.
:::

Per l'applicazione logistica il teorema ha due conseguenze, che giustificano l'@alg:logi-diagram.

::: corollary cor:logi-one-cycle (Un ciclo attrattivo)
Sia $1 < \mu \le 4$. Allora $f_\mu$ ha al più un ciclo attrattivo, e se ne ha uno, il suo bacino immediato contiene $\frac12$, quindi l'orbita di $\frac12$ tende al ciclo.
:::

::: proof
Il punto fisso $0$ è repulsivo, poiché $f_\mu'(0) = \mu > 1$. Il bacino immediato di un ciclo attrattivo non può contenere $0$, perché allora $0$ sarebbe attratto verso il ciclo, e $0$ è un punto fisso repulsivo. Non può contenere nemmeno $1$, perché allora $f_\mu(1) = 0$ starebbe nel bacino immediato. Quindi, per il @thm:logi-singer, contiene l'unico punto critico $\frac12$. I bacini immediati di due cicli attrattivi distinti sono disgiunti, quindi esiste al più un ciclo attrattivo.
:::

Per $\mu = 4$ l'orbita di $\frac12$ è $\frac12, 1, 0, 0, \ldots$, che termina nel punto fisso repulsivo. Quindi $f_4$ non ha nessun ciclo attrattivo. L'ipotesi $S f < 0$ è essenziale. Una funzione crescente può incontrare la diagonale tre volte, con pendenze minori di $1$, maggiori di $1$ e minori di $1$. Prendi un'applicazione di $[0, 1]$ con $f(0) = f(1) = 0$, $f'(0) > 1$, un punto critico e un ramo crescente di questo tipo. Il suo punto fisso attrattivo più basso sta tra due punti fissi repulsivi, quindi il suo bacino immediato non contiene né il punto critico né un estremo di $[0, 1]$. Per il @thm:logi-singer la sua derivata di Schwarz è positiva da qualche parte. L'@exr:logi-convex mostra che $S f < 0$ equivale a dire che $1/\sqrt{|f'|}$ è convessa.

::: check chk:logi-schwarzian
1. Calcola $S f$ per $f(x) = e^x$ e per $f(x) = x^3$, $x > 0$.
2. Sia $f$ tale che $S f < 0$. Qual è il segno di $S(f^3)$ in un punto $x$ dove $(f^3)'(x) \ne 0$?
3. Per $\mu = 3.2$, quale punto di $[0, 1]$ appartiene al bacino immediato del $2$-ciclo per il @cor:logi-one-cycle?
:::
