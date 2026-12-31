---
title: Sette regole
source: content/G7-algebraic-varieties/07-bezout-theorem/03-bzt-rules.md
source_hash: "e8c5c631"
translator: agent
reviewed_by: ""
---

## Le regole

Per trovare una base di monomi serve un po' di fortuna. Il teorema seguente mette delle regole al posto della fortuna: calcolano ogni numero di intersezione a partire dai coefficienti delle due equazioni.

::: theorem thm:bzt-rules (Regole per il numero di intersezione)
Siano $f$, $g$, $h$ polinomi non nulli in $k[x, y]$ e sia $p \in \mathbb{A}^2$.

1. Se $f$ e $g$ hanno un fattore comune che si annulla in $p$, allora $i_p(f, g) = \infty$. Altrimenti $i_p(f, g)$ è un intero $\ge 0$.
2. $i_p(f, g) = 0$ se e solo se $f(p) \ne 0$ oppure $g(p) \ne 0$.
3. Se $T$ è un cambio affine di coordinate di $\mathbb{A}^2$, allora $i_p(f \circ T, g \circ T) = i_{T(p)}(f, g)$.
4. $i_p(f, g) = i_p(g, f)$.
5. $i_{(0, 0)}(x, y) = 1$.
6. $i_p(f, gh) = i_p(f, g) + i_p(f, h)$, dove una somma con $\infty$ è $\infty$.
7. $i_p(f, g + af) = i_p(f, g)$ per ogni $a \in k[x, y]$ con $g + af \ne 0$.

Esiste un solo modo di assegnare un numero o $\infty$ a ogni $p$, $f$, $g$ tale che valgano le sette regole.
:::

::: proof
Prima verifichiamo le regole, poi le usiamo per calcolare.

*Le regole valgono.* Le regole 1 e 2 sono la @prop:bzt-finite. La regola 3 vale perché $T$ induce un isomorfismo degli anelli locali. Nelle regole 4 e 7 gli ideali nei due membri sono uguali. Nella regola 5 il quoziente è $\mathcal{O}/(x, y) = k$.

*Regola 6.* Indichiamo con $\mathcal{O}$ l'anello locale in $p$. Un polinomio irriducibile divide $gh$ esattamente quando divide $g$ oppure $h$. Quindi per la regola 1 il primo membro è infinito esattamente quando lo è il secondo. Ora supponi che $f$ e $gh$ non abbiano nessun fattore comune che si annulli in $p$. Mostriamo che la successione
$$ 0 \longrightarrow \mathcal{O}/(f, h) \xrightarrow{\ g\ } \mathcal{O}/(f, gh) \longrightarrow \mathcal{O}/(f, g) \longrightarrow 0 $$ {#eq:bzt-additive}
è esatta. Allora le dimensioni si sommano. La seconda applicazione è suriettiva e il suo nucleo è generato dalla classe di $g$, che è l'immagine della prima applicazione. Dobbiamo mostrare che la prima applicazione è iniettiva. Sia $gu = af + bgh$ con $u, a, b \in \mathcal{O}$. Moltiplicando per un denominatore comune, cioè per un'unità di $\mathcal{O}$, questi diventano polinomi. Sia $c$ un massimo comune divisore di $f$ e $g$, e sia $f = cf_1$, $g = cg_1$. Allora $g_1(u - bh) = af_1$, quindi $f_1$ divide $u - bh$. Perciò $u \in (f_1, h)\mathcal{O}$. Qui $c(p) \ne 0$, quindi $c$ è un'unità e $(f_1, h)\mathcal{O} = (f, h)\mathcal{O}$.

*Le regole danno il numero.* Mostriamo che le regole determinano $i_p(f, g)$ senza ricorrere alla definizione. Se $f$ e $g$ hanno un fattore comune per $p$, si applica la regola 1. Altrimenti il numero $n = i_p(f, g)$ è finito e procediamo per induzione su $n$. Per la regola 3 possiamo supporre che $p$ sia l'origine. Se $n = 0$, decide la regola 2. Sia $n \ge 1$. Allora $f$ e $g$ si annullano nell'origine.

*Passo 1.* Supponi che $f(x, 0)$ e $g(x, 0)$ siano tutti e due non nulli, di gradi rispettivamente $r$ e $s$. Per la regola 4 possiamo supporre $r \le s$. Sottraiamo da $g$ un multiplo $cx^{s - r}f$ con $c \in k$, così che i termini dominanti di $f(x, 0)$ e $g(x, 0)$ si cancellino. Il nuovo polinomio non è $0$, poiché $f$ non divide $g$. Per la regola 7 il numero non cambia. La somma dei gradi diminuisce, oppure la nuova restrizione a $y = 0$ è $0$. Così dopo un numero finito di passi una restrizione è $0$.

*Passo 2.* Per la regola 4 possiamo supporre $f(x, 0) = 0$, quindi $f = yf_1$. Allora $g(x, 0) \ne 0$, perché $y$ non è un fattore comune. Per le regole 4 e 6
$$ i_p(f, g) = i_p(y, g) + i_p(f_1, g) . $$
Sia $g(x, 0) = x^mq(x)$ con $q(0) \ne 0$. Qui $m \ge 1$, poiché $g$ si annulla nell'origine. La differenza $g - g(x, 0)$ è un multiplo di $y$. Quindi per le regole 7, 6, 4, 5 e 2
$$ i_p(y, g) = i_p(y, x^mq) = m\,i_p(y, x) + i_p(y, q) = m . $$
Il numero $i_p(f_1, g) = n - m$ è più piccolo di $n$ e per induzione le regole lo determinano.
:::

::: lean thm:bzt-rules
:::

La dimostrazione è un algoritmo, e la @sec:bzt-computing la trasforma in un programma. Nell'@ex:bzt-cusp-node la regola 7 dà $i_0(f, x^2)$ e la regola 6 dà $2\,i_0(y^2 - x^3, x) = 2\,i_0(y^2, x) = 4$. Per la scala a gradini a destra della @fig:bzt-stairs otteniamo
$$ i_0(y^2 - x^3, x^2y) = 4 + i_0(x^3, y) = 4 + 3 = 7 . $$

## Punti lisci e molteplicità

In un punto liscio di $F$ il numero è un ordine che conosciamo.

::: proposition prop:bzt-order (Il numero in un punto liscio) {lean="none: Mathlib has no local ring of a plane curve at a smooth point as a discrete valuation ring, so the comparison of i_p(F, G) with the order of G has no statement there"}
Siano $F$ e $G$ forme non nulle, sia $p$ un punto liscio della curva $F$ e sia $F_1$ la componente di $F$ per $p$.

1. Se $F_1$ non divide $G$, allora $i_p(F, G) = \operatorname{ord}_p(G)$, l'ordine della forma $G$ in $p$ su $V(F_1)$.
2. Se $F_1$ divide $G$, allora $i_p(F, G) = \infty$.
:::

La curva $F$ può avere altre componenti, anche ripetute, che non contengono $p$. Se $F$ non ha fattori ripetuti, l'ordine nella parte 1 è l'ordine in $p$ su $V(F)$ della @def:pcrv-order.

::: proof
La parte 2 è contenuta nella @prop:bzt-finite. Per la parte 1 passiamo a un pezzo affine e siano $f_1$ e $g$ le equazioni di $F_1$ e $G$. Gli altri fattori irriducibili di $F$ non si annullano in $p$, e $F_1$ non è ripetuta (@prop:pcrv-simple). Quindi $(F, G)_p = (f_1, g)\mathcal{O}_p$. L'anello $V = \mathcal{O}_p/(f_1)$ è l'anello locale di $V(F_1)$ in $p$ (@prop:pcrv-local-ring) ed è un anello di valutazione discreta (@thm:pcrv-dvr). Sia $t$ un uniformizzante e sia $n = \operatorname{ord}_p(G)$. Allora $g = ut^n$ con $u$ unità. Quindi $\mathcal{O}_p/(f_1, g) = V/(t^n)$. Questo ha dimensione $n$, poiché ogni $t^iV/t^{i + 1}V$ è isomorfo al campo residuo $k$.
:::

Se $p$ è singolare su tutte e due le curve, le molteplicità danno un limite inferiore.

::: proposition prop:bzt-multiplicities (Molteplicità e numero di intersezione) {lean="none: Mathlib has no multiplicities of plane curves together with intersection numbers in the local ring, so this inequality and its case of equality have no statement there"}
Siano $F$ e $G$ forme non nulle e sia $p \in \mathbb{P}^2$. Allora
$$ i_p(F, G) \ge m_p(F)\,m_p(G) . $$
L'uguaglianza vale se e solo se $F$ e $G$ non hanno una tangente comune in $p$.
:::

I fattori ripetuti sono ammessi, e tutti e due i membri valgono $0$ se $p$ non appartiene a tutte e due le curve. L'@exr:bzt-multiplicities conduce alla dimostrazione. Confronta $\mathcal{O}_p/(F, G)_p$ con i polinomi di grado minore di $m_p(F) + m_p(G)$. In particolare $i_p(F, G) = 1$ significa che $p$ è liscio su tutte e due le curve, e che lì le due tangenti sono distinte.

::: example ex:bzt-fourteen (Un punto triplo e un punto di molteplicità quattro)
Sia $\operatorname{char} k \ne 2, 5$ e prendi nell'origine
$$ f = (x^2 + y^2)^2 + 3x^2y - y^3 , \qquad g = (x^2 + y^2)^3 - 4x^2y^2 . $$
Le molteplicità sono $3$ e $4$, e $y = 0$ è una tangente a tutte e due. Quindi il numero è maggiore di $12$. La regola 7 dà $g - (x^2 + y^2)f = yh$ con
$$ h = y^4 - 2x^2y^2 - 3x^4 - 4x^2y , \qquad h + 3f = yq , \quad q = 5x^2 - 3y^2 + 4x^2y + 4y^3 . $$
Poiché $f(x, 0) = x^4$, si ha $i_0(f, y) = 4$. Quindi
$$ i_0(f, g) = i_0(f, y) + i_0(f, y) + i_0(f, q) = 4 + 4 + i_0(f, q) . $$
Le parti di grado più basso di $f$ e $q$ sono $y(3x^2 - y^2)$ e $5x^2 - 3y^2$. Non hanno uno zero comune in $\mathbb{P}^1$: per $y = 0$ la seconda vale $5x^2$, e per $y^2 = 3x^2$ vale $-4x^2$. Quindi $i_0(f, q) = 3 \cdot 2 = 6$ e $i_0(f, g) = 14$. Fulton tratta questo esempio nel Capitolo 3 del suo libro [@fulton1969].
:::

::: check chk:bzt-rules
1. Calcola $i_0(y^2 - x^3, y - x)$ con le regole e confronta con la @prop:bzt-multiplicities.
2. Mostra con le regole che $i_0(f, g) = 1$ per $f = x + y^2$ e $g = y + x^3$.
3. Sia $p$ un punto liscio di $F$ e di $G$. Quando si ha $i_p(F, G) \ge 2$?
4. L'ideale $(x^2, xy, y^2)$ dà un quoziente di dimensione $3$ nell'origine. Perché questo non è il numero di intersezione di due curve $f$ e $g$ con $m_0(f) = m_0(g) = 2$?
:::
