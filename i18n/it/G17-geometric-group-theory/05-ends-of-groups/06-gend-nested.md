---
title: "Tagli annidati"
source: content/G17-geometric-group-theory/05-ends-of-groups/06-gend-nested.md
source_hash: "c023f13a"
translator: agent
reviewed_by: ""
---

Due tagli stretti possono intersecarsi, come due rette su un foglio di carta. Vogliamo una famiglia di tagli che non si intersecano.

::: definition def:gend-nested (Tagli annidati)
Siano $A$ e $B$ dei tagli. I quattro insiemi $A \cap B$, $A \cap B^*$, $A^* \cap B$ e $A^* \cap B^*$ sono gli *angoli* di $A$ e $B$. Gli angoli $A \cap B$ e $A^* \cap B^*$ sono *opposti*, e lo sono anche gli altri due. $A$ e $B$ sono **tagli annidati** se almeno un angolo è vuoto. Altrimenti si *incontrano*.
:::

Quindi $A$ e $B$ sono annidati esattamente quando vale una tra $A \subseteq B$, $A \subseteq B^*$, $A^* \subseteq B$ e $A^* \subseteq B^*$. Un angolo finito non basta. I complementi hanno gli stessi quattro angoli. La @fig:gend-corners mostra i lati tra gli angoli.

::: figure fig:gend-corners {fig=g17-gend-corners width=0.95}
A sinistra: due tagli $A$ e $B$ e i lati tra i loro quattro angoli. I lati da $1$ a $4$ uniscono angoli vicini e contano una volta in ogni membro dell'@eq:gend-corners. Il lato $5$ tra gli angoli $A \cap B$ e $A^* \cap B^*$ conta due volte in ogni membro. Il lato $6$ tra gli altri due angoli conta solo a destra. A destra: i due angoli opposti $A \cap B$ e $A^* \cap B^*$ non si incontrano.
:::

::: lemma lem:gend-corners (Angoli)
1. Se $A$ e $B$ sono insieme di vertici con bordo finito, allora
$$ |\partial(A \cap B)| + |\partial(A \cup B)| \leq |\partial A| + |\partial B| , $$ {#eq:gend-corners}
e la differenza è il doppio del numero dei lati tra $A \cap B^*$ e $A^* \cap B$.
2. Se $A$ e $B$ sono tagli stretti, allora esiste una coppia di angoli opposti che sono tutti e due infiniti. I due angoli di ognuna di queste coppie sono tagli stretti.
:::

::: proof
*Parte 1.* L'insieme $A \cup B$ è il complementare di $A^* \cap B^*$. Quindi il primo membro conta i lati che lasciano l'angolo $A \cap B$ e i lati che lasciano $A^* \cap B^*$. Un lato interno a un angolo non conta in nessuno dei due membri. Un lato tra due angoli vicini, per esempio tra $A \cap B$ e $A \cap B^*$, appartiene esattamente a uno tra $\partial A$ e $\partial B$, e lascia esattamente uno tra $A \cap B$ e $A^* \cap B^*$. Quindi conta una volta in tutti e due i membri. Un lato tra $A \cap B$ e $A^* \cap B^*$ conta due volte a sinistra e due volte a destra. Un lato tra $A \cap B^*$ e $A^* \cap B$ non conta a sinistra e conta due volte a destra.

*Parte 2.* Se tutti e quattro gli angoli sono infiniti, allora ci sono due coppie di questo tipo. Supponi che un angolo sia finito. Possiamo sostituire $A$ o $B$ con il rispettivo complementare, quindi sia $A \cap B$ finito. Allora $A \cap B^*$ è infinito, poiché lo è $A$, e $A^* \cap B$ è infinito, poiché lo è $B$. Questi due sono opposti.

Ora siano $C$ e $D$ due angoli opposti infiniti. Dopo aver sostituito $B$ con $B^*$, se necessario, si ha $C = A \cap B$ e $D = A^* \cap B^*$. Il complementare di $C$ contiene $D$, quindi $C$ è un taglio, e allo stesso modo $D$ è un taglio. Quindi $|\partial C| \geq k$ e $|\partial D| \geq k$. Per la parte 1 si ha $|\partial C| + |\partial D| \leq 2k$. Quindi tutti e due sono uguali a $k$.
:::

Se due tagli stretti si incontrano, possiamo sostituirli con due angoli opposti, che sono disgiunti. Per vedere che così facciamo un passo avanti contiamo le intersezioni. Per un taglio stretto $A$ sia $m(A)$ il numero dei tagli stretti che incontrano $A$.

::: theorem thm:gend-nested (Tagli stretti con il minor numero di intersezioni)
Sia $X$ un grafo localmente finito con almeno due estremità.

1. Il numero $m(A)$ è finito per ogni taglio stretto $A$.
2. Sia $\mathcal{M}$ l'insieme dei tagli stretti $A$ per cui $m(A)$ è il più piccolo possibile. Due qualsiasi tagli in $\mathcal{M}$ sono annidati.
3. Se $A \in \mathcal{M}$, allora $A^* \in \mathcal{M}$, e $gA \in \mathcal{M}$ per ogni automorfismo $g$ di $X$.
:::

::: proof
*Parte 1.* Scegli un insieme finito $K$ di vertici che sia connesso e contenga gli estremi di tutti i lati di $\partial A$. Sia $B$ un taglio stretto che incontra $A$. Affermiamo che $\partial B$ contiene un lato tra due vertici di $K$. In caso contrario, $K$ è contenuto in $B$ o in $B^*$, poiché $K$ è connesso. Sia $K \subseteq B$. L'altro caso è analogo con $B$ e $B^*$ scambiati. Per la @prop:gend-connected-sides l'insieme $B^*$ è connesso e non contiene alcun estremo di un lato di $\partial A$. Quindi $B^*$ è contenuto in $A$ o in $A^*$. Allora un angolo è vuoto e $A$ e $B$ non si incontrano. Questo dimostra l'affermazione. Ci sono solo un numero finito di lati tra vertici di $K$, e per il @lem:gend-finitely-many ognuno di essi appartiene a $\partial B$ solo per un numero finito di tagli stretti $B$.

*Parte 2.* Supponi che $A, B \in \mathcal{M}$ si intersechino. Per il @lem:gend-corners esistono due angoli opposti che sono tagli stretti. Dopo aver sostituito $B$ con $B^*$, se necessario, questi sono $C = A \cap B$ e $D = A^* \cap B^*$. Confrontiamo le intersezioni per ogni taglio stretto $E$.

- *Se $E$ incontra $C$ o $D$, allora incontra $A$ o $B$.* Sia $E$ annidato con $A$ e con $B$. Se $E$ o $E^*$ è contenuto in $A^*$ o in $B^*$, allora è disgiunto da $C$, e $E$ e $C$ sono annidati. Altrimenti uno tra $E, E^*$ è contenuto in $A$, e uno di essi è contenuto in $B$. Se è lo stesso, allora è contenuto in $C$. Se sono diversi, diciamo $E \subseteq A$ e $E^* \subseteq B$, allora $A^* \subseteq E^* \subseteq B$. Quindi $D = \emptyset$, il che è falso. Quindi $E$ e $C$ sono annidati. Lo stesso ragionamento con $A^*, B^*$ al posto di $A, B$ mostra che $E$ e $D$ sono annidati.
- *Se $E$ incontra $C$ e $D$, allora incontra $A$ e $B$.* Sia $E$ annidato con $A$. Se $E$ o $E^*$ è contenuto in $A$, allora è disgiunto da $D$. Se $E$ o $E^*$ è contenuto in $A^*$, allora è disgiunto da $C$. Quindi $E$ non incontra tutti e due. Lo stesso vale per $B$.

Quindi ogni $E$ incontra al più tanti dei due tagli $C, D$ quanti ne incontra dei due tagli $A, B$. Il taglio $E = A$ incontra $B$, ed è annidato con $C \subseteq A$ e con $D \subseteq A^*$. Quindi per $E = A$ il numero è strettamente minore. Tutti questi numeri sono finiti per la parte 1, e quindi
$$ m(C) + m(D) < m(A) + m(B) . $$ {#eq:gend-crossings}
Uno tra $m(C), m(D)$ è minore del valore minimo $m(A) = m(B)$, una contraddizione.

*Parte 3.* I tagli $A$ e $A^*$ hanno gli stessi angoli con ogni $B$, quindi $m(A^*) = m(A)$. Un automorfismo manda tagli stretti in tagli stretti e intersezioni in intersezioni.
:::

Nei grafi dell'@ex:gend-narrow nessuna coppia di tagli stretti si incontra, quindi $\mathcal{M}$ è composto da tutti i tagli stretti. Nel prossimo esempio ci sono intersezioni.

::: example ex:gend-crossing (Tagli stretti che si incontrano)
Sostituisci ogni lato della retta $\mathbb{Z}$ con un quadrato: i vertici sono $v_n$, $a_n$ e $b_n$ per $n \in \mathbb{Z}$, e $v_n$ e $v_{n+1}$ sono uniti dai due cammini attraverso $a_n$ e attraverso $b_n$. Un taglio deve interrompere tutti e due i cammini di qualche quadrato, quindi $k = 2$. In ogni quadrato ci sono quattro modi di scegliere un lato da ogni cammino. Quindi il grafo ha quattro coppie $A, A^*$ di tagli stretti per ogni quadrato. Indica un taglio così con la posizione dei suoi due lati, per esempio $(1, 2)$ per il primo lato sul cammino attraverso $a_n$ e il secondo sul cammino attraverso $b_n$. Allora $(1, 2)$ e $(2, 1)$ si incontrano. I loro angoli danno $(1, 1)$ e $(2, 2)$, che sono annidati con tutti gli altri. Quindi $m = 2$ per $(1, 2)$ e $(2, 1)$, poiché sia il taglio sia il suo complementare contano, e $m = 0$ per $(1, 1)$ e $(2, 2)$. L'insieme $\mathcal{M}$ è composto dai tagli i cui due lati si incontrano in un vertice $v_n$.
:::

::: check chk:gend-nested
1. Dimostra che $\{ x \geq 0 \} \cup \{ -3 \}$ e $\{ x \geq -1 \}$ sono tagli di $\mathbb{Z}$ che si incontrano. Quali angoli sono finiti?
2. Siano $A \subseteq B$ dei tagli. Quale angolo è vuoto? L'@eq:gend-corners è un'uguaglianza?
3. Dove nella dimostrazione della parte 1 si usa che $B$ è un taglio stretto, e non solo un taglio?
:::
