---
title: "L'albero strutturale"
source: content/G17-geometric-group-theory/05-ends-of-groups/07-gend-tree.md
source_hash: "1dc8a180"
translator: agent
reviewed_by: ""
---

Costruiamo ora un albero a partire da tagli annidati. Ogni taglio diventa un lato. La parte difficile è trovare i vertici.

Sia $\mathcal{E}$ un insieme non vuoto di tagli di un grafo $X$ con queste tre proprietà.

1. Se $C \in \mathcal{E}$, allora $C^* \in \mathcal{E}$.
2. Due qualsiasi tagli in $\mathcal{E}$ sono annidati.
3. Per $C, D \in \mathcal{E}$ ci sono solo un numero finito di $E \in \mathcal{E}$ con $C \subseteq E \subseteq D$.

Un insieme di tagli stretti di $X$ ha sempre la terza proprietà. Prendi un cammino da un vertice di $C$ a un vertice di $D^*$. Se $C \subseteq E \subseteq D$, allora il cammino contiene un lato di $\partial E$. Per il @lem:gend-finitely-many c'è un numero finito di $E$ così.

Pensiamo a $C$ come a una freccia che punta nella sponda $C$, e a $C^*$ come allo stesso lato con la freccia opposta. Quando due frecce $C$ e $D$ puntano allo stesso vertice? Allora ognuna punta verso l'altra, quindi $C^* \subseteq D$, e non c'è alcun lato tra loro (@fig:gend-tree).

::: figure fig:gend-tree {fig=g17-gend-tree width=0.95}
Dai tagli a un albero. A sinistra: tre tagli annidati $C, D, E$ le cui frecce puntano nella stessa regione. Gli insiemi $C^*$, $D^*$ ed $E^*$ sono disgiunti, e nessun altro taglio separa due di essi. A destra: i tre tagli sono tre lati con un vertice in comune.
:::

::: definition def:gend-structure-tree (Albero strutturale)
Per $C, D \in \mathcal{E}$ poni $C \approx D$ se $C = D$, oppure se $C^* \subsetneq D$ e non esiste $E \in \mathcal{E}$ con $C^* \subsetneq E \subsetneq D$. Per la prossima proposizione questa è una relazione di equivalenza. Sia $[C]$ la classe di $C$. L'**albero strutturale** $T(\mathcal{E})$ ha le classi come vertici. Ha un lato per ogni coppia $\{ C, C^* \}$, e questo lato unisce $[C^*]$ e $[C]$.
:::

::: proposition prop:gend-structure-tree (L'albero strutturale è un albero)
La relazione $\approx$ è una relazione di equivalenza su $\mathcal{E}$, e $T(\mathcal{E})$ è un albero.
:::

::: proof
*Simmetria.* Se $C^* \subsetneq D$, allora $D^* \subsetneq C$, e $C^* \subsetneq E \subsetneq D$ equivale a $D^* \subsetneq E^* \subsetneq C$. Quindi $C \approx D$ implica $D \approx C$.

*Transitività.* Siano $C \approx D \approx E$ tre tagli distinti. Quindi $C^* \subsetneq D$ ed $E^* \subsetneq D$. Mostriamo prima che $C^* \subsetneq E$. Uno degli angoli di $C$ ed $E$ è vuoto.

- Se $C \cap E = \emptyset$, allora $C \subseteq E^* \subseteq D$. Con $C^* \subseteq D$ ottieni $D = V$, che è falso.
- Se $C^* \cap E = \emptyset$, allora $C^* \subseteq E^* \subsetneq D$. Non c'è nulla tra $C^*$ e $D$, quindi $E^* = C^*$ e $E = C$, che è falso. Il caso $C \cap E^* = \emptyset$ è analogo.
- Quindi $C^* \cap E^* = \emptyset$, cioè $C^* \subseteq E$. Se $C^* = E$, allora $C = E^* \subseteq D$, e di nuovo $D = V$.

Supponi ora che $F \in \mathcal{E}$ soddisfi $C^* \subsetneq F \subsetneq E$. Uno degli angoli di $F$ e $D$ è vuoto.

- Se $F \subseteq D$, allora $C^* \subsetneq F \subseteq D$ dà $F = D$. Quindi $D \subseteq E$, e $E^* \subseteq D \subseteq E$, che è falso. Se $D \subseteq F$, allora di nuovo $E^* \subseteq D \subseteq F \subseteq E$.
- Gli insiemi $F$ e $D$ contengono tutti e due $C^* \neq \emptyset$, quindi non sono disgiunti.
- Se $F^* \subseteq D$, allora $E^* \subsetneq F^* \subseteq D$. Non c'è nulla tra $E^*$ e $D$, quindi $F^* = D$. Ma $C^*$ appartiene a $F$ e a $D$, una contraddizione.

Quindi $C \approx E$.

*Nessun laccio.* Se $C^* \approx C$, allora $C^* = C$ oppure $C \subsetneq C$. Tutti e due sono falsi. Quindi ogni lato ha due estremi distinti.

*Connesso.* Ogni vertice è un estremo di un lato, quindi uniamo due lati. Possiamo scegliere i nomi $C, D$ dei due lati in modo che $C \subseteq D$, poiché i tagli sono annidati. Per la proprietà 3 esiste una catena $C = E_0 \subsetneq E_1 \subsetneq \cdots \subsetneq E_n = D$ in $\mathcal{E}$ che non può essere raffinata. Allora $E_i^* \approx E_{i+1}$ per ogni $i$. Quindi il lato di $E_i$ ha in comune con il lato di $E_{i+1}$ l'estremo $[E_i^*] = [E_{i+1}]$.

*Nessun cammino chiuso.* Un cammino percorra i lati $C_1, C_2, \dots, C_n$, ognuno come freccia nel verso del cammino, e non torni mai subito indietro, quindi $C_{i+1} \neq C_i^*$. La freccia $C_i$ termina dove comincia $C_{i+1}$, quindi $C_i \approx C_{i+1}^*$ e $C_i \neq C_{i+1}^*$. Per definizione $C_i^* \subsetneq C_{i+1}^*$, cioè $C_{i+1} \subsetneq C_i$. Quindi $C_1 \supsetneq C_2 \supsetneq \cdots \supsetneq C_n$. Se il cammino fosse un circuito, potremmo percorrerlo un'altra volta e ottenere $C_1 \supsetneq C_1$.
:::

Un automorfismo $g$ di $X$ con $g\mathcal{E} = \mathcal{E}$ agisce su $T(\mathcal{E})$ con $g[C] = [gC]$. L'automorfismo *inverte* un lato se scambia gli estremi del lato. Un gruppo agisce *senza inversioni* se nessun elemento inverte un lato.

::: theorem thm:gend-structure-tree (I gruppi con più di un'estremità agiscono su alberi)
Sia $G$ un gruppo finitamente generato con più di un'estremità. Allora $G$ agisce senza inversioni su un albero tale che tutti i lati formano un'orbita, lo stabilizzatore di ogni lato è finito, e nessun vertice è fissato da $G$.
:::

::: proof
Sia $X$ il grafo di Cayley semplice di $G$ rispetto a un insieme finito di generatori, e scegli un taglio $A \in \mathcal{M}$ per la @prop:gend-cuts-ends e il @thm:gend-nested. Sia
$$ \mathcal{E} = \{ gA : g \in G \} \cup \{ gA^* : g \in G \} . $$
Questo è un sottoinsieme di $\mathcal{M}$. Quindi i suoi tagli sono stretti e annidati, e $\mathcal{E}$ ha le tre proprietà. Il gruppo agisce sull'albero $T = T(\mathcal{E})$, e tutti i lati formano un'orbita.

*Stabilizzatori.* Se $g$ manda il lato $\{ A, A^* \}$ in se stesso, allora $g \, \partial A = \partial A$, e $g$ permuta l'insieme finito degli estremi dei lati di $\partial A$. Poiché $G$ agisce liberamente sui vertici di $X$, un punto $x$ e la sua immagine $gx$ determinano $g$. Quindi lo stabilizzatore è finito. Gli altri stabilizzatori sono i suoi coniugati.

*Ogni sponda contiene tagli più piccoli.* Affermiamo che per ogni $C \in \mathcal{E}$ esiste $D \in \mathcal{E}$ con $D \subsetneq C$. Basta dimostrarlo per $A$ e per $A^*$, poiché ogni $C$ è un traslato di uno di essi. Scegli un insieme finito connesso $K$ che contenga $1$ e gli estremi di tutti i lati di $\partial A$. L'insieme $A$ è infinito, quindi per il @lem:gend-translates esiste $g \in G$ con $gK \subseteq A$. Allora tutti i lati di $\partial(gA)$ sono lati tra vertici di $A$. L'insieme $A^*$ è connesso e non contiene nessuno di essi, quindi appartiene a $gA$ oppure a $gA^*$. Quindi uno dei tagli $gA^*, gA$ appartiene ad $A$. Chiamiamolo $D$. I suoi lati di bordo non escono da $A$, quindi $D \neq A$. Per $A^*$ usiamo $h$ con $hK \subseteq A^*$.

*Nessun vertice fisso di $T$.* Supponi che $G$ fissi il vertice $v$ di $T$. Qualche lato ha un estremo in $v$. Tutti i lati formano un'orbita e $v$ è fisso, quindi ogni lato ha un estremo in $v$. Scegli $C \in \mathcal{E}$ con $[C^*] = v$, e $D \in \mathcal{E}$ con $D \subsetneq C$. Per la proprietà 3 possiamo scegliere $D$ tale che nessun taglio di $\mathcal{E}$ stia strettamente tra $D$ e $C$. Allora $D^* \approx C$, quindi $[D^*] = [C] \neq v$. Anche il lato di $D$ ha un estremo in $v$, quindi $[D] = v$. I lati di $C$ e di $D$ uniscono gli stessi due vertici dell'albero $T$, quindi sono lo stesso lato, e $D = C$ oppure $D = C^*$. Questo contraddice $D \subsetneq C$.

*Inversioni.* Se un elemento $g$ inverte il lato di $hA$, allora $g(hA) = hA^*$, e $h^{-1}gh$ manda $A$ in $A^*$. Se non esiste alcun elemento che mandi $A$ in $A^*$, allora $G$ agisce su $T$ senza inversioni, e abbiamo finito.

Supponi che qualche elemento mandi $A$ in $A^*$. Allora $\mathcal{E} = \{ gA : g \in G \}$. Sia $T'$ l'albero che si ottiene da $T$ ponendo un nuovo vertice nel punto medio di ogni lato. I lati di $T'$ sono le metà dei lati di $T$. La metà che termina in $[C]$ appartiene al taglio $C$, quindi i lati di $T'$ corrispondono ai tagli in $\mathcal{E}$, e formano un'orbita. Un elemento che fissa una metà fissa anche il lato intero, quindi gli stabilizzatori sono finiti. Nessun elemento scambia un vertice vecchio con uno nuovo, quindi non ci sono inversioni. Un vertice vecchio non è fissato da $G$, come abbiamo visto. Se $G$ fissasse un vertice nuovo, allora fisserebbe un lato di $T$. Ma lo stabilizzatore di un lato è finito e $G$ è infinito.
:::

L'ultima affermazione è importante, poiché ogni gruppo agisce su una stella e fissa il suo centro. Il Capitolo 6 legge dall'azione in che modo $G$ si ottiene incollando gli stabilizzatori dei vertici lungo lo stabilizzatore finito di un lato. Questo è il teorema di Stallings. La @fig:gend-nested mostra un esempio.

::: figure fig:gend-nested {fig=g17-gend-nested width=0.95}
Il gruppo $\mathbb{Z}/2 * \mathbb{Z}/3$. A sinistra: il suo grafo di Cayley con i tagli stretti attraverso i lati $c$. A destra: l'albero $T'$. Ogni triangolo dà un vertice di valenza $3$, e ogni lato $c$ dà un nuovo vertice di valenza $2$.
:::

::: example ex:gend-trees (Tre alberi strutturali)
**$\mathbb{Z}/2 * \mathbb{Z}/3$.** I tagli stretti sono le sponde dei lati $c$, e formano un'orbita. Sia $C$ una freccia che punta dentro un triangolo. Allora $C \approx D$ esattamente quando $D$ punta dentro lo stesso triangolo. Quindi i vertici di $T$ sono i triangoli, ognuno di valenza $3$. L'elemento $c$ scambia gli estremi $1$ e $c$ di un lato, e quindi le due sponde. Serve $T'$, con valenze $2$ e $3$ (@fig:gend-nested). Gli stabilizzatori dei suoi vertici sono i coniugati di $\langle c \rangle$ e di $\langle u \rangle$, e i lati hanno stabilizzatori banali.

**La scala.** Per $\mathbb{Z} \times \mathbb{Z}/2$ i tagli $\{ x \geq n \}$ e i loro complementi danno una retta. Il gruppo agisce per traslazioni, e lo stabilizzatore di ogni lato e di ogni vertice è il fattore $\mathbb{Z}/2$.

**Il gruppo libero.** Tutti i tagli stretti di $F_2$ danno di nuovo $T_4$, ma ci sono due orbite di lati. La costruzione del teorema ne prende una, per esempio i tagli sui lati $a$. Una freccia $C$ da $g$ a $ga$ punta nell'insieme connesso di tutti i vertici raggiungibili da $ga$ lungo i lati $b$. Quindi i vertici di $T$ sono le rette $g\langle b \rangle$, e ogni retta è ridotta a un punto. In ogni punto della retta termina un lato $a$ e ne comincia uno, quindi $T$ ha valenza infinita. Lo stabilizzatore del vertice $\langle b \rangle$ è il sottogruppo $\langle b \rangle$, e i lati hanno stabilizzatori banali.
:::

Quindi l'albero può non essere localmente finito, benché il grafo di Cayley lo sia.

::: check chk:gend-tree
1. Sia $\mathcal{E}$ l'insieme dei tagli $\{ x \geq n \}$ di $\mathbb{Z}$ e dei loro complementi. Quali tagli appartengono alla classe di $\{ x \geq 0 \}$?
2. Il gruppo $D_\infty$ ha generatori $c, c'$ di ordine $2$. Il suo grafo di Cayley è una retta. Quale valenza ha l'albero $T'$, se $A$ è una sponda di un lato $c$?
3. Perché l'azione di un gruppo finito su un albero non è mai come nel @thm:gend-structure-tree?
:::
