---
title: Rette nello spazio
source: content/S23-vectors-and-complex-numbers/05-space/03-lines-in-space.md
source_hash: "9961f38b"
translator: agent
reviewed_by: ""
---

Un aereo decolla e sale secondo una traiettoria rettilinea. Un controllore di volo conosce la sua posizione attuale e la sua velocità, e vuole sapere dove si troverà tra cinque minuti. È il problema della nave del Capitolo 4, con la quota in più. L'equazione vettoriale di una retta risponde anche a questa domanda nello spazio. Ma nello spazio due rette possono disporsi in più modi, e una rotta aerea può passare sopra una strada senza incontrarla.

## L'equazione vettoriale nello spazio

L'equazione vettoriale del Capitolo 4 non parla mai del piano. Quindi vale nello spazio senza modifiche: la retta per $A$ con direzione $\mathbf{d}$, un vettore non nullo, è l'insieme dei punti con
$$ \mathbf{r} = \mathbf{a} + t\mathbf{d}, \qquad t \text{ un numero reale}, $$
ora con vettori di tre componenti. In componenti si hanno tre equazioni parametriche:
$$ x = a_1 + t d_1, \qquad y = a_2 + t d_2, \qquad z = a_3 + t d_3. $$ {#eq:space-line}
I risultati della Sezione 1 del Capitolo 4 valgono con le stesse dimostrazioni. La retta per $A$ e $B$ è $\mathbf{r} = \mathbf{a} + t(\mathbf{b} - \mathbf{a})$, e due equazioni descrivono la stessa retta esattamente come nella @prop:line-same-line. Anche la @prop:line-foot, sul punto più vicino di una retta, vale nello spazio: la sua dimostrazione usa solo il prodotto scalare e il teorema di Pitagora.

::: example ex:space-line-two-points
La retta per $A = (3, 0, 1)$ e $B = (1, 4, 3)$ ha direzione $\mathbf{d} = \mathbf{b} - \mathbf{a} = (-2, 4, 2)$, quindi
$$ \mathbf{r} = (3, 0, 1) + t(-2, 4, 2). $$
Il valore $t = \tfrac{1}{2}$ dà il punto medio $M = (2, 2, 2)$. Il punto $(5, -4, 0)$ appartiene alla retta? Da $x = 5$ si ottiene $t = -1$, e allora $y = -4$ e $z = -1$. Il terzo numero non è $0$, quindi il punto non appartiene alla retta. Nello spazio, un'equazione determina $t$, e le altre due devono essere entrambe soddisfatte.
:::

La @fig:space-line mostra la retta con la sua ombra sul pavimento. L'ombra aiuta l'occhio: un punto della retta si trova direttamente sopra la sua ombra, all'altezza $z$.

::: figure fig:space-line {fig=s23-space-line width=0.55}
La retta per $A = (3, 0, 1)$ e $B = (1, 4, 3)$, con il punto medio $M = (2, 2, 2)$. La sua ombra sul pavimento e i segmenti verticali tratteggiati mostrano l'altezza di ciascun punto.
:::

Una retta nello spazio non ha equazione della forma $n_1 x + n_2 y + n_3 z = c$. Un'equazione di questo tipo descrive un piano, come mostra la @sec:planes, e una retta ne richiede due.

## Due rette nello spazio

In un'aula, lo spigolo tra la parete davanti e il soffitto non incontra lo spigolo verticale in un angolo in fondo, che va dal pavimento al soffitto. Le due rette non sono nemmeno parallele: una è orizzontale e l'altra è verticale. Nel piano rette così non esistono.

::: definition def:skew-lines (Rette sghembe)
Due rette nello spazio sono **rette sghembe** quando non sono parallele e non hanno punti in comune.
:::

::: lean def:skew-lines
:::

::: theorem thm:space-two-lines (Due rette nello spazio)
Sia $\ell$ la retta $\mathbf{r} = \mathbf{a} + t\mathbf{d}$ e $m$ la retta $\mathbf{r} = \mathbf{b} + s\mathbf{e}$ nello spazio. Vale esattamente una delle seguenti condizioni.

(a) Le rette si incontrano in un punto solo; allora $\mathbf{d}$ ed $\mathbf{e}$ non sono paralleli.

(b) Le rette sono parallele: $\mathbf{d}$ ed $\mathbf{e}$ sono paralleli, e le rette coincidono oppure non hanno punti in comune.

(c) Le rette sono sghembe.
:::

::: proof
Se $\mathbf{d}$ ed $\mathbf{e}$ sono paralleli, la dimostrazione della parte (b) del @thm:lines-meet-plane vale parola per parola, poiché non usa le componenti. Questo è il caso (b).

Ora siano $\mathbf{d}$ ed $\mathbf{e}$ non paralleli. Se le rette avessero due punti comuni distinti $P$ e $Q$, allora $\overrightarrow{PQ}$ sarebbe un multiplo di $\mathbf{d}$, poiché $P$ e $Q$ stanno su $\ell$, e un multiplo di $\mathbf{e}$, poiché stanno su $m$. Ma se un multiplo non nullo di $\mathbf{d}$ è uguale a un multiplo di $\mathbf{e}$, allora $\mathbf{d}$ ed $\mathbf{e}$ sono paralleli, contro l'ipotesi. Quindi le rette hanno al massimo un punto in comune. Se ne hanno uno, siamo nel caso (a); se non ne hanno nessuno, le rette sono sghembe, caso (c). I tre casi si escludono a vicenda per definizione.
:::

::: lean thm:space-two-lines
:::

Il riquadro qui sopra mostra il teorema così come lo enuncia Lean, l'assistente alle dimostrazioni.

La @fig:space-skew mostra i tre casi con gli spigoli di un cubo. Le rette sghembe sono la situazione normale nello spazio. Se scegli due rette a caso, sono quasi sempre sghembe.

::: figure fig:space-skew {fig=s23-space-skew width=0.95}
La retta $\ell$ lungo uno spigolo di un cubo, e una seconda retta $m$ lungo un altro spigolo. (a) $m$ incontra $\ell$ in un vertice. (b) $m$ è parallela a $\ell$. (c) $m$ non è parallela a $\ell$ e non la incontra: le rette sono sghembe.
:::

Per decidere quale caso vale, confronta prima le direzioni. Se non sono parallele, risolvi $\mathbf{a} + t\mathbf{d} = \mathbf{b} + s\mathbf{e}$. Si ottengono tre equazioni in due incognite $t$ e $s$. Risolvi due di esse e controlla la terza.

::: example ex:space-meet-or-skew
Sia $\ell$ la retta $\mathbf{r} = (1, 2, 0) + t(1, -1, 2)$ e $m$ la retta $\mathbf{r} = (2, 0, 1) + s(0, 1, 1)$. Le direzioni non sono parallele. Le equazioni sono
$$ 1 + t = 2, \qquad 2 - t = s, \qquad 2t = 1 + s. $$
Le prime due danno $t = 1$ e $s = 1$. La terza equazione è soddisfatta: $2 = 2$. Quindi le rette si incontrano in $(2, 1, 2)$.

Ora sposta $m$ verso il basso di un'unità: $\mathbf{r} = (2, 0, 0) + s(0, 1, 1)$. Le prime due equazioni danno di nuovo $t = 1$ e $s = 1$, ma la terza diventa $2 = 1$. Quindi le rette non hanno punti in comune e sono sghembe.
:::

::: pitfall pit:space-not-parallel (Due rette che non si incontrano non sono necessariamente parallele)
Nel piano, due rette senza punti in comune sono parallele. Nello spazio questo è falso, come mostra la @fig:space-skew (c). Per dimostrare che due rette nello spazio sono parallele, mostra che i loro vettori direzione sono paralleli. Per dimostrare che si incontrano, trova il punto comune e verificalo in tutte e tre le equazioni.
:::

::: check chk:lines-in-space
1. Scrivi un'equazione vettoriale della retta per $(1, 0, 2)$ e $(3, 1, -1)$. Il punto $(7, 3, -7)$ appartiene alla retta?
2. Le rette $\mathbf{r} = t(1, 2, 3)$ e $\mathbf{r} = (1, 0, 0) + s(-2, -4, -6)$ coincidono, sono parallele, si incontrano o sono sghembe?
3. Indica due spigoli del cubo unità, mediante i loro estremi, che stanno su rette sghembe.
:::
