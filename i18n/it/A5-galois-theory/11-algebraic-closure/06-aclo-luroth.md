---
title: Estensioni puramente trascendenti e teorema di Lüroth
source: content/A5-galois-theory/11-algebraic-closure/06-aclo-luroth.md
source_hash: "5cdce9de"
translator: agent
reviewed_by: ""
---

Le estensioni più semplici di grado di trascendenza $n$ sono i campi delle funzioni razionali $K(t_1, \dots, t_n)$. Questa sezione si chiede quali sottocampi di $K(t)$ siano a loro volta isomorfi a $K(t)$. Il teorema di Lüroth afferma che lo sono tutti, tranne $K$ stesso.

## Estensioni puramente trascendenti

::: definition def:aclo-pure (Estensione puramente trascendente)
Un'estensione $L/K$ è un'**estensione puramente trascendente** quando $L = K(B)$ per un insieme $B$ algebricamente indipendente su $K$.
:::

::: lean def:aclo-pure
:::

Allora $B$ è una base di trascendenza e $L$ è isomorfo al campo delle funzioni razionali nelle variabili $x_b$, $b \in B$. Per il @thm:aclo-degree-invariant ogni estensione $L/K$ è un'estensione algebrica di un'estensione puramente trascendente, $K \subseteq K(B) \subseteq L$, come nella @fig:aclo-tower.

Il grado di $K(t)$ sul sottocampo generato da una funzione razionale è facile da calcolare.

::: lemma lem:aclo-rational-degree (Il grado di una funzione razionale)
Sia $t$ trascendente su $K$ e sia $u = f(t)/g(t)$ con $f, g \in K[t]$ coprimi e $u \notin K$. Allora $u$ è trascendente su $K$ e
$$ [K(t) : K(u)] = \max(\deg f, \deg g) . $$
Il polinomio minimo di $t$ su $K(u)$ è $f(X) - u\,g(X)$, diviso per il suo coefficiente direttore.
:::

::: proof
Sia $m = \max(\deg f, \deg g)$ e $F(X) = f(X) - u\,g(X)$. Allora $F(t) = 0$. Il coefficiente di $X^m$ in $F$ è $a - ub$, dove $a$ e $b$ sono i coefficienti di $X^m$ in $f$ e $g$, non entrambi nulli. Non è nullo, poiché $u \notin K$. Quindi $F$ ha grado $m \geq 1$ e $t$ è algebrico su $K(u)$. Se $u$ fosse algebrico su $K$, lo sarebbe anche $t$, per il @thm:fext-algebraic-tower. Quindi $u$ è trascendente e $K[u]$ è un anello dei polinomi.

Resta da dimostrare che $F$ è irriducibile su $K(u)$. Consideriamo $F$ come elemento di $K[u][X] = K[X][u]$. Come polinomio in $u$ a coefficienti in $K[X]$ è $f(X) - g(X)\,u$, di grado 1, e i suoi coefficienti $f$ e $g$ sono coprimi. Una scomposizione in $K[X][u]$ avrebbe un fattore di grado 0 in $u$, cioè un polinomio $h(X)$ che divide sia $f$ sia $g$. Dunque $h$ è una costante e $F$ è irriducibile in $K[u][X]$. È anche primitivo su $K[u]$, poiché un fattore comune dei suoi coefficienti sarebbe un fattore di grado 0 in $X$. Per la @prop:pring-irreducible-over-fraction-field, $F$ è irriducibile in $K(u)[X]$.
:::

::: lean lem:aclo-rational-degree
:::

Quindi $[\mathbb{Q}(t) : \mathbb{Q}(t^2)] = 2$, con polinomio minimo $X^2 - t^2$. In particolare $K(u) = K(t)$ esattamente quando $u = (at + b)/(ct + d)$ con $ad - bc \neq 0$.

## Teorema di Lüroth

Il risultato successivo è il **teorema di Lüroth**, dimostrato da Lüroth nel 1876 [@luroth1876]. Descrive ogni campo compreso tra $K$ e $K(t)$.

::: theorem thm:aclo-luroth (Teorema di Lüroth)
Sia $t$ trascendente su $K$ e sia $M$ un campo con $K \subsetneq M \subseteq K(t)$. Allora $M = K(u)$ per un opportuno $u \in M$. Quindi $M$ è puramente trascendente, di grado di trascendenza 1 su $K$.
:::

::: lean thm:aclo-luroth
:::

La dimostrazione trova $u$ tra i coefficienti del polinomio minimo di $t$ su $M$. Si articola in cinque passi.

::: proof
**Passo 1: $K(t)/M$ è finita.** Prendiamo $v \in M \setminus K$. Per il @lem:aclo-rational-degree, $[K(t) : K(v)]$ è finito e $K(v) \subseteq M$. Quindi $n = [K(t) : M]$ è finito. Sia
$$ P(X) = X^n + a_{n-1}X^{n-1} + \dots + a_0 \in M[X] $$
il polinomio minimo di $t$ su $M$.

**Passo 2: la scelta di $u$.** Qualche $a_j$ non sta in $K$, altrimenti $t$ sarebbe algebrico su $K$. Sia $u = a_j$ e scriviamo $u = f(t)/g(t)$ con $f, g \in K[t]$ coprimi. Sia $m = \max(\deg f, \deg g)$. Allora $K(u) \subseteq M$, quindi per il @lem:aclo-rational-degree e la legge della torre, $m = [K(t) : K(u)] \geq [K(t) : M] = n$.

**Passo 3: via i denominatori.** Moltiplichiamo $P$ per un polinomio $c(t) \in K[t]$ in modo che $Q(t, X) = c(t)P(X)$ stia in $K[t][X]$ e vi sia primitivo. Il coefficiente di $X^n$ in $Q$ è $c(t)$ e quello di $X^j$ è $c(t)f(t)/g(t)$, entrambi polinomi in $t$. Poiché $f$ e $g$ sono coprimi, $g$ divide $c$. Quindi il grado di $Q$ in $t$ è almeno $\deg c \geq \deg g$ e almeno $\deg c - \deg g + \deg f \geq \deg f$. Cioè $\deg_t Q \geq m$.

**Passo 4: un polinomio in due variabili.** Sia
$$ G(t, X) = f(X)g(t) - f(t)g(X) = g(t)\big(f(X) - u\,g(X)\big) . $$
Il polinomio $f(X) - u\,g(X) \in M[X]$ ha $t$ come radice, quindi $P$ lo divide in $M[X]$. Dunque $Q$ divide $G = g(t)\bigl(f(X) - u\,g(X)\bigr)$ in $K(t)[X]$. Per il @lem:pring-divides-primitive sull'anello $K[t]$, $G = QR$ con $R \in K[t][X]$. Il grado di $G$ in $t$ è al più $m$ e $\deg_t Q \geq m$, quindi $R$ non dipende da $t$: $R \in K[X]$.

**Passo 5: confronto dei gradi in $X$.** Supponiamo che $R$ abbia una radice $\alpha$ in una chiusura algebrica $\overline{K}$. Allora $G(t, \alpha) = f(\alpha)g(t) - f(t)g(\alpha) = 0$. Se $g(\alpha) \neq 0$, allora $u = f(t)/g(t) = f(\alpha)/g(\alpha)$ è una costante, contro $u \notin K$. Se $g(\alpha) = 0$, allora anche $f(\alpha) = 0$, contro $\gcd(f, g) = 1$. Quindi $R$ è una costante non nulla e $G$ e $Q$ hanno lo stesso grado in $X$. Il grado di $G$ in $X$ è $m$, come si calcola nella dimostrazione del @lem:aclo-rational-degree, e il grado di $Q$ in $X$ è $n$. Quindi $m = n$ e $[K(t) : K(u)] = [K(t) : M]$. Poiché $K(u) \subseteq M$, la legge della torre dà $M = K(u)$.
:::

::: example ex:aclo-luroth (Generatori dei sottocampi di Q(t))
1. $M = \mathbb{Q}(t^2, t^3)$ contiene $t = t^3/t^2$, quindi $M = \mathbb{Q}(t)$.
2. $M = \mathbb{Q}(t^4, t^6)$ contiene $t^2 = t^6/t^4$, e $t^4$ e $t^6$ sono potenze di $t^2$. Quindi $M = \mathbb{Q}(t^2)$, e $\mathbb{Q}(t)$ ha grado 2 su $M$.
3. $M = \mathbb{Q}(t + 1/t, t^2 + 1/t^2)$ coincide con $\mathbb{Q}(t + 1/t)$, poiché $t^2 + 1/t^2 = (t + 1/t)^2 - 2$. La dimostrazione trova il generatore come coefficiente: il polinomio minimo di $t$ su $M$ è $X^2 - (t + 1/t)X + 1$.
4. Il campo $M$ delle funzioni razionali con $h(t) = h(-t)$ ha $[\mathbb{Q}(t) : M] = 2$, poiché $t \mapsto -t$ è un automorfismo di ordine 2 con campo fisso $M$ (@thm:ftgt-artin). Il polinomio minimo di $t$ su $M$ è $X^2 - t^2$, quindi $M = \mathbb{Q}(t^2)$.
:::

## Parametrizzare la circonferenza

Una curva data da un'equazione polinomiale $h(x, y) = 0$ ha un campo delle funzioni, il campo delle frazioni di $K[x, y]/(h)$ quando $h$ è irriducibile. Per la circonferenza $x^2 + y^2 = 1$ è $K(x, y)$ con $x$ trascendente e $y^2 = 1 - x^2$, di grado di trascendenza 1.

::: proposition prop:aclo-circle (La circonferenza è razionale)
Sia $K$ un campo di caratteristica diversa da 2 e sia $K(x, y)$ il campo delle funzioni della circonferenza $x^2 + y^2 = 1$. Sia $t = y/(1 + x)$. Allora $K(x, y) = K(t)$, $t$ è trascendente su $K$ e
$$ x = \frac{1 - t^2}{1 + t^2} , \qquad y = \frac{2t}{1 + t^2} . $$
:::

::: proof
L'elemento $t$ appartiene a $K(x, y)$: infatti $1 + x \neq 0$, poiché $x$ è trascendente. Da $y = t(1 + x)$ e $y^2 = 1 - x^2 = (1 - x)(1 + x)$ si ottiene $t^2(1 + x)^2 = (1 - x)(1 + x)$, e dividendo per $1 + x$ si ha $t^2(1 + x) = 1 - x$. Quindi $x(1 + t^2) = 1 - t^2$. Se $1 + t^2$ fosse 0, il membro sinistro sarebbe 0 e quello destro sarebbe $1 - t^2 = 2 \neq 0$. Quindi $1 + t^2 \neq 0$, $x = (1 - t^2)/(1 + t^2)$ e $y = t(1 + x) = 2t/(1 + t^2)$. Quindi $x, y \in K(t)$, e $K(x, y) = K(t)$. Il campo ha grado di trascendenza 1, quindi $t$ è trascendente.
:::

::: lean prop:aclo-circle
:::

La @fig:aclo-circle mostra tre rette per $(-1, 0)$ e i punti razionali che determinano.

::: figure fig:aclo-circle {fig=a5-aclo-circle width=0.8}
La retta per $(-1, 0)$ con pendenza $t$ incontra la circonferenza $x^2 + y^2 = 1$ in un altro punto, $((1 - t^2)/(1 + t^2), 2t/(1 + t^2))$. Le rette con $t = 1/2$, $2/3$ e $3/4$ danno i punti razionali $(3/5, 4/5)$, $(5/13, 12/13)$ e $(7/25, 24/25)$.
:::

Geometricamente, $t$ è la pendenza della retta per $(-1, 0)$ e $(x, y)$, come nella @fig:aclo-circle. Una pendenza razionale dà un punto razionale, e un punto razionale diverso da $(-1, 0)$ dà una pendenza razionale. Eliminando i denominatori, $t = q/p$ dà la terna pitagorica $(p^2 - q^2, 2pq, p^2 + q^2)$.

Il cono $x^2 + y^2 = z^2$ è razionale nello stesso modo, con grado di trascendenza 2 (@exr:aclo-cone). La curva $y^2 = x^3 - x$ non lo è: il suo campo delle funzioni ha grado di trascendenza 1 ma non è puramente trascendente. Curve come questa sono le curve ellittiche di T4.

::: check chk:aclo-luroth
1. Calcola $[\mathbb{Q}(t) : \mathbb{Q}(u)]$ per $u = t^3/(t + 1)$ e per $u = (2t + 1)/(t - 3)$.
2. Trova $u$ tale che $\mathbb{Q}(t^6, t^4 + t^2) = \mathbb{Q}(u)$.
3. Trova il punto della circonferenza per $t = 1/3$ e la terna pitagorica che ne viene.
:::
