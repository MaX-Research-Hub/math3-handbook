---
title: Cinque punti
source: content/G2-classical-geometry/06-conics-quadrics/06-cnq-five-points.md
source_hash: "4fdc5ecb"
translator: agent
reviewed_by: ""
---

Due punti fissano una retta. Quanti punti fissano una conica? Una conica $q = a_{11} x^2 + 2 a_{12} xy + a_{22} y^2 + 2 b_1 x + 2 b_2 y + c$ ha sei coefficienti, e contano solo i loro rapporti. Ciascun punto per cui la conica deve passare dà un'equazione lineare in essi. Ci aspettiamo quindi che per fissare una conica servano cinque punti. La @fig:cnq-five-points mostra cinque punti e la loro conica.

## Rette tangenti

Sia $P$ un punto di una conica $q$ e sia $v \ne 0$. Sulla retta $P + t v$,
$$ q(P + t v) = \alpha t^2 + 2 \beta t , \qquad \alpha = v^{\mathsf T} A v , \quad \beta = v^{\mathsf T} (A P + b) , $$ {#eq:cnq-restrict}
senza termine noto, poiché $q(P) = 0$.

::: definition def:cnq-tangent (Retta tangente)
La retta per $P$ di direzione $v$ è una retta tangente a $q$ in $P$ se $t = 0$ è una radice doppia dell'@eq:cnq-restrict, cioè se $\beta = 0$.
:::

::: lean def:cnq-tangent
:::

::: proposition prop:cnq-tangent (La retta tangente) {lean="none: this library has not stated it yet"}
Sia $P$ un punto della conica $q$. Se $A P + b \ne 0$, la conica ha esattamente una retta tangente in $P$: la retta
$$ \hat P^{\mathsf T} \hat A \hat x = 0 , \qquad \text{oppure} \qquad (A P + b) \cdot (x - P) = 0 . $$
Se $A P + b = 0$, allora $\hat A \hat P = 0$, ogni retta per $P$ è una retta tangente e $q$ è degenere.
:::

::: proof
La retta con direzione $v$ è una retta tangente esattamente quando $v \cdot (A P + b) = 0$. Se $A P + b \ne 0$, questi vettori $v$ formano una retta per $0$ e la retta tangente è $(A P + b) \cdot (x - P) = 0$. Sviluppiamo: $(A P + b) \cdot x - P^{\mathsf T} A P - b \cdot P = (A P + b) \cdot x + b \cdot P + c - q(P)$. Poiché $q(P) = 0$, questa è $\hat P^{\mathsf T} \hat A \hat x$. Se $A P + b = 0$, allora $0 = q(P) = P^{\mathsf T} (A P + b) + b \cdot P + c = b \cdot P + c$, che è l'ultimo elemento di $\hat A \hat P$. Quindi $\hat A \hat P = 0$ e $\det \hat A = 0$.
:::

Quindi $A P + b$, metà del gradiente di $q$ in $P$, è un vettore normale alla retta tangente. Un punto di una conica non degenere ha esattamente una retta tangente.

La formula $\hat X^{\mathsf T} \hat A \hat x = 0$ ha senso per ogni punto $X$. Se $X$ non sta sulla conica, essa dà la [[pole-and-polar>|polare]] di $X$, che il Capitolo 9 studia. Se la retta tangente in $T$ passa per $X$, allora $\hat X^{\mathsf T} \hat A \hat T = \hat T^{\mathsf T} \hat A \hat X = 0$, quindi $T$ sta sulla polare di $X$. Per esempio, la polare di $(2, 0)$ rispetto alla circonferenza $x^2 + y^2 - 1$ è $2x - 1 = 0$, e le rette tangenti condotte da $(2,  0)$ toccano la circonferenza in $(1/2, \pm \sqrt3/2)$.

## Rette contenute in una conica

Una retta incontra una conica al massimo in due punti, poiché l'@eq:cnq-restrict ha al massimo due radici, a meno che l'intera retta non stia nella conica. Il lemma seguente dice quando ciò accade. Scriviamo $\ell$ per un polinomio di grado $1$ e per la sua retta $Z(\ell)$.

::: lemma lem:cnq-line-in-conic (Una retta contenuta in una conica) {lean="none: this library has not stated it yet"}
Se una conica $q$ si annulla in tre punti di una retta $\ell$, allora $q = \ell m$ per un polinomio $m$ di grado al massimo $1$. In particolare $q$ si annulla su tutta $\ell$, e $q$ è degenere.
:::

::: proof
Scegliamo coordinate affini in cui $\ell = x_2$, grazie all'@eq:cnq-change. Allora $q(x_1, 0) = a_{11} x_1^2 + 2 b_1 x_1 + c$ ha tre radici, quindi $a_{11} = b_1 = c = 0$, e $q = x_2 (2 a_{12} x_1 + a_{22} x_2 + 2 b_2)$.
:::

Un polinomio di grado al massimo $1$ che si annulla in tre punti non allineati è nullo. Un polinomio che si annulla in due punti $P \ne Q$ è un multiplo del polinomio della retta $PQ$. Useremo questi due fatti più avanti.

## La conica per cinque punti

::: theorem thm:cnq-five-points (Cinque punti fissano una conica) {lean="none: the proof is long and is left to a later pass"}
Siano $P_1, \dots, P_5$ cinque punti distinti del piano.

1. Esiste una conica per i cinque punti.
2. Se non ce ne sono quattro allineati, questa conica è unica a meno di un fattore.
3. Se non ce ne sono tre allineati, questa conica non è degenere. Se tre di essi sono allineati, ogni conica per essi è degenere.
:::

::: proof
Per la parte 1, la condizione $q(P_i) = 0$ è un'equazione lineare nei sei coefficienti di $q$. Cinque equazioni in sei incognite ammettono una soluzione $q \ne 0$. Se la sua parte quadratica è $0$, allora $q$ è un polinomio di grado $1$, poiché una costante non nulla non ha zeri. Quindi i cinque punti stanno sulla retta $Z(q)$, e la retta doppia $q^2$ è una conica per essi.

Per la parte 2, siano $q_1$ e $q_2$ due coniche per i cinque punti che non sono multipli l'una dell'altra. Supponiamo dapprima che tre punti siano allineati, diciamo $P_1$, $P_2$, $P_3$ su $\ell$. Per il @lem:cnq-line-in-conic, $q_1 = \ell m_1$ e $q_2 = \ell m_2$. I punti $P_4$ e $P_5$ non stanno su $\ell$, poiché non ci sono quattro punti allineati. Quindi $m_1$ e $m_2$ si annullano in $P_4$ e $P_5$, ed entrambi sono multipli del polinomio della retta $P_4 P_5$. Allora $q_1$ e $q_2$ sono multipli l'uno dell'altro, il che è falso. Supponiamo ora che non ci siano tre punti allineati. Scegliamo un punto $X$ sulla retta $\ell = P_1 P_2$ diverso da $P_1$ e $P_2$. Un certo $q = s q_1 + t q_2$ con $(s, t) \ne (0, 0)$ si annulla in $X$, poiché questa condizione è un'equazione lineare in $s$ e $t$, e $q \ne 0$. Ora $q$ si annulla in $P_1$, $P_2$ e $X$ su $\ell$. Come nella dimostrazione del lemma, $q = \ell m$ con $m$ di grado al massimo $1$. I punti $P_3$, $P_4$, $P_5$ non stanno su $\ell$, quindi $m$ si annulla in questi tre punti, che non sono allineati. Quindi $m = 0$ e $q = 0$, il che è falso.

Per la parte 3, ricordiamo dalla @sec:cnq-matrices che i punti reali di una conica degenere stanno su al massimo due rette. Se la conica per i cinque punti fosse degenere, tre dei punti starebbero su una di queste rette. Viceversa, se tre dei punti sono allineati, ogni conica per essi contiene la retta per il @lem:cnq-line-in-conic.
:::

La condizione della parte 2 è necessaria: se $P_1, \dots, P_4$ stanno su una retta $\ell$, ogni prodotto $\ell m$ con una retta $m$ per $P_5$ è una conica per i cinque punti.

::: example ex:cnq-five-points (La conica per cinque punti)
Siano $P_1 = (0, 0)$, $P_2 = (3, 1)$, $P_3 = (1, 3)$, $P_4 = (-1, 2)$, $P_5 = (2, -1)$, e scriviamo $q = a x^2 + h xy + a' y^2 + d x + e y + c$. Il punto $P_1$ dà $c = 0$. Scambiando $x$ e $y$ si scambiano $P_2$ con $P_3$ e $P_4$ con $P_5$, quindi la conica è simmetrica, con $a' = a$ ed $e = d$. Gli altri punti danno
$$ 10 a + 3 h + 4 d = 0 , \qquad 5 a - 2 h + d = 0 . $$
Con $a = 11$ la soluzione è $h = 10$ e $d = -35$. Quindi la conica è $11 x^2 + 10 xy + 11 y^2 - 35 x - 35 y = 0$. La sua parte quadratica ha $\det A = 121 - 25 = 96 > 0$, e $\det \hat A = -3675$ ha segno opposto a $a_{11}$, quindi si tratta di un'ellisse per la @sec:cnq-affine. Non ci sono tre punti allineati, come richiede la parte 3 del teorema.
:::

::: figure fig:cnq-five-points {fig=g2-cnq-five-points width=0.5}
I cinque punti $P_1, \dots, P_5$ dell'@ex:cnq-five-points, a tre a tre non allineati, e l'ellisse $11 x^2 + 10 xy + 11 y^2 - 35 x - 35 y = 0$ per essi.
:::

## Fasci di coniche

Quattro punti, uno in meno di cinque, lasciano libero un rapporto. Quindi le coniche per quattro punti formano una famiglia con un parametro.

::: definition def:cnq-pencil (Fascio di coniche)
Siano $q_1$ e $q_2$ due coniche che non sono multipli l'una dell'altra. Il **fascio di coniche** generato da $q_1$ e $q_2$ è la famiglia dei polinomi $s q_1 + t q_2$, con $(s, t) \ne (0, 0)$ e a meno di un fattore.
:::

::: lean def:cnq-pencil
:::

Ciascun elemento del fascio passa per ogni punto comune a $q_1$ e $q_2$.

::: proposition prop:cnq-pencil (Il fascio per quattro punti) {lean="none: the proof is long and is left to a later pass"}
Siano $P_1, \dots, P_4$ quattro punti a tre a tre non allineati, e sia $\ell_{ij}$ il polinomio della retta $P_i P_j$. Le coniche per i quattro punti sono gli elementi del fascio generato da $\ell_{12} \ell_{34}$ e $\ell_{13} \ell_{24}$. Ciascun elemento è una conica, ed esattamente tre elementi sono degeneri: le coppie di rette $\ell_{12} \ell_{34}$, $\ell_{13} \ell_{24}$ e $\ell_{14} \ell_{23}$.
:::

::: proof
I polinomi di grado al massimo $2$ che si annullano nei quattro punti formano il nucleo di una matrice $4 \times 6$. Le sue righe sono indipendenti. Infatti $\ell_{23} \ell_{24}$ si annulla in $P_2$, $P_3$, $P_4$ ma non in $P_1$, poiché $P_1$ non sta su nessuna delle due rette, quindi la riga di $P_1$ non è una combinazione delle altre. Lo stesso vale per ogni punto. Quindi il nucleo ha dimensione $6 - 4 = 2$. Contiene $q_1 = \ell_{12} \ell_{34}$ e $q_2 = \ell_{13} \ell_{24}$. Non sono multipli l'uno dell'altro: $q_1$ si annulla sulla retta $\ell_{12}$, mentre su questa retta $q_2$ si annulla solo in $P_1$ e $P_2$. Quindi $q_1$ e $q_2$ generano il nucleo. Un elemento con parte quadratica $0$ sarebbe un polinomio di grado al massimo $1$ che si annulla in quattro punti non allineati, quindi sarebbe $0$. Quindi ogni elemento è una conica.

Sia $q$ un elemento degenere. Per la @sec:cnq-matrices i suoi punti reali stanno su al massimo due rette. Queste rette contengono i quattro punti, e tre punti non sono mai allineati, quindi ciascuna retta ne contiene esattamente due, diciamo $P_1$, $P_2$ sulla prima e $P_3$, $P_4$ sulla seconda. Per il @lem:cnq-line-in-conic, $q = \ell_{12} m$, e $m$ si annulla in $P_3$ e $P_4$. Quindi $q$ è un multiplo di $\ell_{12} \ell_{34}$. I tre modi di dividere i quattro punti in due coppie danno i tre elementi degeneri.
:::

In termini di matrici, gli elementi degeneri sono le radici $s : t$ di $\det(s \hat A_1 + t \hat A_2) = 0$, un'equazione omogenea di grado $3$.

::: example ex:cnq-pencil (Il fascio per i vertici di un quadrato)
Siano i quattro punti $(\pm 1, \pm 1)$. Le coppie di rette $x^2 - 1$ e $y^2 - 1$ passano per essi, quindi il fascio è $s (x^2 - 1) + t (y^2 - 1)$, con matrice $\operatorname{diag}(s, t, -s - t)$ e determinante $-s t (s + t)$. Le radici $t = 0$, $s = 0$ e $s = -t$ danno le due rette verticali, le due rette orizzontali e le due diagonali $x^2 - y^2$. Per $s t > 0$ l'elemento è un'ellisse, la circonferenza $x^2 + y^2 = 2$ quando $s = t$. Per $s t < 0$ e $s \ne -t$ è un'iperbole. La @fig:cnq-pencil mostra il fascio.
:::

::: figure fig:cnq-pencil {fig=g2-cnq-pencil width=0.9}
Il fascio di coniche per i quattro punti $(\pm 1, \pm 1)$. (a) I suoi tre elementi degeneri: due rette verticali, due rette orizzontali e le due diagonali. (b) Alcuni altri elementi: una circonferenza e due ellissi, a tratto continuo, e quattro iperboli, tratteggiate.
:::

::: check chk:cnq-five-points
1. Trova la retta tangente all'ellisse $x^2 + 4y^2 = 8$ nel punto $(2, 1)$.
2. Esiste una conica per $(0, 0)$, $(1, 0)$, $(2, 0)$, $(0, 1)$, $(1, 1)$? È unica?
3. Trova i tre elementi degeneri del fascio per $(0, 0)$, $(1, 0)$, $(0, 1)$, $(1, 1)$.
:::
