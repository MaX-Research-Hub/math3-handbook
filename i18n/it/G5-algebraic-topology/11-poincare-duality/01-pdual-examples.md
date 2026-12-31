---
title: Celle duali
source: content/G5-algebraic-topology/11-poincare-duality/01-pdual-examples.md
source_hash: "074f8a28"
translator: agent
reviewed_by: ""
---

Questa sezione dimostra la dualità per le superfici triangolate con le celle duali di Poincaré. La dimostrazione è breve e mostra perché compaiono le matrici di bordo trasposte del Capitolo 9. Il suo limite in dimensioni superiori porta ai metodi singolari delle sezioni successive.

## Le celle duali di una superficie

Sia $\mathcal{K}$ un complesso simpliciale finito (@def:shom-simplicial-complex) il cui poliedro è una superficie chiusa $M$. Supponi che ogni lato stia esattamente in due triangoli e che i triangoli attorno a ogni vertice $v$ formino un unico ciclo, in cui due triangoli vicini hanno in comune un lato in $v$. Tutte le triangolazioni dei Capitoli 5 e 6 hanno queste due proprietà. Sia $b(s)$ il baricentro di un simplesso $s$. La suddivisione baricentrica di $\mathcal{K}$ (@def:exc-subdivision) ha i simplessi $[b(s_0), \ldots, b(s_m)]$ con $s_0 \subsetneq s_1 \subsetneq \cdots \subsetneq s_m$.

::: definition def:pdual-dual-cells (Celle duali) {lean="none: the definition uses the barycentric subdivision of a simplicial complex, which Mathlib does not have"}
La cella duale $s^\vee$ di un simplesso $s$ di $\mathcal{K}$ è l'unione dei simplessi $[b(s_0), \ldots, b(s_m)]$ della suddivisione baricentrica con $s_0 = s$. Le celle $s^\vee$ formano la **decomposizione cellulare duale** di $M$.
:::

Su una superficie ci sono tre casi.

- La cella duale di un triangolo $t$ è il punto $b(t)$.
- La cella duale di un lato $e$ è il cammino da $b(t)$ attraverso $b(e)$ fino a $b(t')$, dove $t$ e $t'$ sono i due triangoli attorno a $e$. Attraversa $e$ una volta, nel suo punto medio.
- La cella duale di un vertice $v$ è l'unione dei piccoli triangoli $[b(v), b(e), b(t)]$ con $v \in e \subset t$. È un poligono attorno a $v$, con un vertice $b(t)$ per ogni triangolo in $v$ e un lato per ogni lato in $v$.

Quindi un vertice con $d$ lati dà un poligono con $d$ lati. Sul toro della @fig:pdual-opening ogni vertice ha $6$ lati, e le celle duali dei vertici sono esagoni.

::: proposition prop:pdual-dual-surface (Dualità per una superficie triangolata) {lean="none: the statement uses dual cells, which this library has not defined yet"}
Sia $\mathcal{K}$ una triangolazione di una superficie chiusa $M$ come sopra, con $V$ vertici, $E$ lati e $F$ triangoli.

1. Le celle duali sono le celle di una struttura CW su $M$ con $F$ celle di dimensione $0$, $E$ di dimensione $1$ e $V$ di dimensione $2$.
2. Con coefficienti in $\mathbb{Z}/2$, il complesso di catene cellulare della struttura duale è il complesso di cocatene simpliciale di $\mathcal{K}$ con i gradi invertiti: $s^\vee \mapsto s^*$ manda $C_{2-k}$ su $C^k$ e il bordo nel cobordo.
3. Supponi di poter orientare i triangoli in modo che i due triangoli attorno a ogni lato inducano sul lato orientamenti opposti. Allora vale lo stesso su $\mathbb{Z}$, con le matrici
$$ \partial^\vee_1 = \partial_2^T , \qquad \partial^\vee_2 = - \partial_1^T . $$ {#eq:pdual-dual-matrices}

Quindi $H_{2-k}(M; \mathbb{Z}/2) \cong H^k(M; \mathbb{Z}/2)$ per ogni $M$ di questo tipo, e $H_{2-k}(M) \cong H^k(M)$ nel caso 3.
:::

::: proof
1. L'interno di $s^\vee$ è $s^\vee$ privato delle celle dei lati e dei triangoli che contengono $s$. È un punto, un arco aperto o un disco aperto. Ogni simplesso $[b(s_0), \ldots, b(s_m)]$ sta in $s_0^\vee$, e i suoi punti interni stanno solo nell'interno di $s_0^\vee$. Quindi gli interni delle celle duali ricoprono $M$ senza sovrapposizioni. Il bordo di $e^\vee$ è $\{ b(t), b(t') \}$, e il bordo di $v^\vee$ è l'unione delle celle $e^\vee$ per i lati $e$ uscenti da $v$. Quindi le celle duali formano una struttura CW.
2. La $e^\vee$-cella termina nei punti $b(t)$ e $b(t')$ dei due triangoli attorno a $e$. Il poligono $v^\vee$ percorre una volta ogni lato $e^\vee$ con $v \in e$. Quindi il bordo cellulare ha un elemento $\pm 1$ in $(t^\vee, e^\vee)$ esattamente quando $e \subset t$, e in $(e^\vee, v^\vee)$ esattamente quando $v \in e$ (@def:cell-degree). Modulo $2$ questi sono gli elementi di $\partial_2^T$ e $\partial_1^T$, che sono le matrici dei cobordi per l'@eq:coh-coboundary e l'@alg:coh-coboundary.
3. Orienta $e^\vee$ dal triangolo che dà a $e$ il segno $-1$ verso quello che dà $+1$. Allora $\partial e^\vee = \sum_t [\partial t : e] \, t^\vee$, quindi $\partial^\vee_1 = \partial_2^T$. Orienta ogni poligono $v^\vee$ nel senso dei triangoli attorno a $v$. Disegna $v$ nell'origine, i triangoli attorno a $v$ in senso antiorario, e un lato $e$ da un punto $a$ dell'asse reale positivo a $v$. Il triangolo che dà a $e$ il segno $+1$ percorre $e$ da $a$ a $v$, quindi sta sotto l'asse. Allora $e^\vee$ attraversa l'asse verso il basso, che è il senso orario attorno a $v$. Quindi $e^\vee$ entra in $\partial v^\vee$ con il segno $- [\partial e : v]$, e $\partial^\vee_2 = - \partial_1^T$. Le applicazioni $v^\vee \mapsto - v^*$, $e^\vee \mapsto e^*$ e $t^\vee \mapsto t^*$ formano allora un isomorfismo di complessi di catene.

Tutte e due le strutture CW calcolano $H_\bullet(M)$ per il @thm:cell-cellular-singular, e le cocatene simpliciali calcolano $H^\bullet(M)$ per la @prop:coh-cellular. Questo dà l'affermazione finale.
:::

La condizione della parte 3 dice che $\sum_t t$ è un ciclo per una scelta di segni. La Sezione 11.3 mostra che è un orientamento di $M$ e che il ciclo è la classe fondamentale. Con il teorema dei coefficienti universali nella forma @eq:coh-uct-z, $H^k(M) \cong \mathbb{Z}^{b_k} \oplus T_{k-1}$. Quindi la parte 3 dà $b_0 = b_2$ e un gruppo libero $H_1(M)$, poiché $T_0 = 0$.

## Celle duali al calcolatore

Il pacchetto Go `duality` costruisce il complesso duale di un elenco di triangoli.

::: algorithm alg:pdual-dual-complex (Il complesso duale di una superficie)
1. In ingresso: i triangoli di $\mathcal{K}$, come terne di vertici numerati $0, \ldots, V - 1$
2. elenca i lati, e verifica che ogni lato stia esattamente in due triangoli e che i triangoli attorno a ogni vertice formino un unico ciclo
3. orienta un triangolo, e trasmetti l'orientamento a ogni vicino in modo che il lato comune riceva segni opposti; se c'è un conflitto, lavora modulo $2$
4. assegna a ogni lato $e$ il lato duale dal suo triangolo con segno $-1$ al suo triangolo con segno $+1$, in modo che $\partial^\vee_1 = \partial_2^T$
5. per ogni vertice $v$, percorri il ciclo dei suoi triangoli per avere i lati di $v^\vee$ in ordine, in modo che $\partial^\vee_2 = - \partial_1^T$
6. verifica $\partial^\vee_1 \partial^\vee_2 = 0$, e calcola l'omologia del complesso duale con la forma normale di Smith (@thm:shom-snf-homology)
7. restituisci il numero di celle, le due matrici e i poligoni
:::

Per il toro della @fig:pdual-opening il programma trova $14$, $21$ e $7$ celle duali, $7$ esagoni e l'omologia $\mathbb{Z}, \mathbb{Z}^2, \mathbb{Z}$. Per la superficie di genere $2$, somma connessa di due di questi tori con $11$ vertici, $39$ lati e $26$ triangoli, trova $26$, $39$ e $11$ celle e l'omologia $\mathbb{Z}, \mathbb{Z}^4, \mathbb{Z}$. Per $\mathbb{R}P^2$ con $6$ vertici, il passo 3 incontra un conflitto. Modulo $2$ il duale ha $10$ vertici, $15$ lati e $6$ pentagoni, e $H_1 \cong \mathbb{Z}/2$.

## La simmetria dei numeri di Betti

La parte 3 della @prop:pdual-dual-surface dà $b_k = b_{2-k}$ per il toro e per le superfici $M_g$. La stessa simmetria vale per altre varietà chiuse orientabili, come nella @fig:pdual-betti. Lo spazio proiettivo reale $\mathbb{R}P^3$ ha $H_\bullet = \mathbb{Z}, \mathbb{Z}/2, 0, \mathbb{Z}$ per la @prop:cell-rpn, quindi i suoi numeri di Betti sono $1, 0, 0, 1$. Lo spazio $\mathbb{C}P^2$ ha $1, 0, 1, 0, 1$ per la @prop:cell-cpn.

::: figure fig:pdual-betti {fig=g5-pdual-betti width=0.85}
I numeri di Betti $b_0, \ldots, b_n$ di alcune varietà chiuse come barre. Per $S^2$, il toro, $M_2$, $\mathbb{R}P^3$ e $\mathbb{C}P^2$ si leggono allo stesso modo nei due versi. Per $\mathbb{R}P^2$ i numeri di Betti interi $1, 0, 0$ non sono simmetrici, ma le dimensioni $1, 1, 1$ su $\mathbb{Z}/2$ lo sono.
:::

Il piano proiettivo non funziona, poiché non puoi orientare i suoi triangoli come nella parte 3. Su $\mathbb{Z}/2$ questa condizione non c'è, e $H_\bullet(\mathbb{R}P^2; \mathbb{Z}/2)$ ha le dimensioni $1, 1, 1$ (@prop:coh-rpn).

## L'idea di Poincaré e il suo limite

In dimensione $n$ la cella duale di un $k$-simplesso ha dimensione $n - k$. Quindi $C_{n-k}$ della struttura duale è $C^k(\mathcal{K})$, e Poincaré si aspettava che le matrici di bordo fossero quelle trasposte, a meno dei segni [@poincare1899b]. Questo dà $b_k = b_{n-k}$.

Il limite sta nella parte 1. La cella duale di $s$ è un cono su una suddivisione del link di $s$, l'unione dei simplessi che sono disgiunti da $s$ e insieme a $s$ generano un simplesso. È una cella quando il link è una sfera, come accade per una superficie. In dimensioni superiori il link di un simplesso ha l'omologia di una sfera, ma può non essere una sfera, e alcune varietà non hanno triangolazioni. Le sezioni successive evitano le triangolazioni e lavorano con l'omologia singolare.

::: check chk:pdual-examples
1. Il bordo di un tetraedro è una sfera con $4$ vertici, $6$ lati e $4$ triangoli. Descrivi le sue celle duali, e di' di quale solido formano la superficie.
2. Un vertice di una superficie triangolata sta su $5$ lati. Quanti lati ha la sua cella duale, e quanti triangoli lo toccano?
3. Perché la parte 2 della @prop:pdual-dual-surface non richiede un orientamento dei triangoli?
:::
