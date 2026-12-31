---
title: Grafi di archi e curve
source: content/G17-geometric-group-theory/10-mapping-class-groups/08-mcgs-graphs.md
source_hash: "8ae6db92"
translator: agent
reviewed_by: ""
---

Il gruppo delle classi di applicazioni agisce sui grafi di curve e di archi. Dimostriamo che il grafo degli archi è iperbolico, con la stessa costante per tutte le superfici [@henselprzytyckiwebb2015].

Sia $S$ una superficie chiusa con un insieme finito non vuoto $P$ di punti marcati. Un *arco* ha gli estremi in $P$, forse tutti e due nello stesso punto, e il suo interno è incorporato in $S \setminus P$. È *essenziale* se non delimita un disco senza punti marcati all'interno. Sia $F$ la superficie $S$ con un piccolo buco in ogni punto marcato. In $F$ un arco ha i suoi estremi su $\partial F$, e le isotopie possono far scorrere gli estremi lungo le circonferenze.

::: definition def:mcgs-arc-graph (Grafo degli archi)
Il **grafo degli archi** $\mathcal{A}(S)$ ha come vertici le classi di isotopia di archi essenziali. Due classi diverse sono collegate da un lato di lunghezza $1$ se hanno rappresentanti disgiunti in $F$. Indichiamo con $d$ la distanza.
:::

La sfera con un punto marcato non ha archi essenziali, e con due punti marcati ne ha una sola classe. In tutti gli altri casi $\chi(F) < 0$. Allora il rivestimento universale $\tilde F$ è un disco chiuso privato di una parte del suo bordo, e il suo bordo è formato da rette.

Due archi trasversali con estremi diversi sono *stretti* se non formano un bigono né un *mezzo bigono*. Un mezzo bigono è un disco in $F$ delimitato da un pezzo di ogni arco e da un segmento di $\partial F$, dove i due pezzi si incontrano solo in un angolo.

::: lemma lem:mcgs-arcs-tight (Archi stretti) {lean="none: not in Mathlib"}
1. Un numero finito di archi essenziali si può rendere stretto a due a due con isotopie.
2. Siano $a, b$ archi essenziali stretti. Un sollevamento di $a$ e un sollevamento di $b$ si incontrano al più una volta. Se si incontrano, i loro quattro estremi stanno su quattro rette diverse di $\partial \tilde F$.
3. Archi stretti isotopi ad archi disgiunti sono disgiunti.
:::

::: proof
1. La dimostrazione del @lem:mcgs-tight-family funziona con bigoni e mezzo bigoni. Un terzo arco attraversa un mezzo bigono minimo dal lato su un arco al lato sull'altro. Altrimenti taglierebbe via un pezzo più piccolo, oppure non sarebbe essenziale.
2. Gli estremi di un sollevamento stanno su due rette diverse, perché l'arco è essenziale. Supponi che due sollevamenti si incontrino due volte, o che si incontrino e abbiano estremi su una stessa retta. Allora esiste un disco $D$ in $\tilde F$ delimitato da un pezzo $\alpha$ di un sollevamento di $a$, un pezzo $\beta$ di un sollevamento di $b$, e forse un segmento $\epsilon$ di $\partial \tilde F$. Scegliamone uno minimo. Come prima, nessun sollevamento incontra l'interno di $D$, e $D$ e $gD$ hanno interni disgiunti per una trasformazione di rivestimento $g \neq 1$. Nessun $g$ di questo tipo conserva un sollevamento di un arco, poiché un arco è compatto. Se $\epsilon$ e $g\epsilon$ si sovrappongono, un estremo di un arco sta all'interno di uno dei due segmenti, oppure un estremo di $a$ è un estremo di $b$, e tutti e due i casi sono esclusi. Quindi $D$ è incorporato in $F$ ed è un bigono o un mezzo bigono, una contraddizione.
3. Se archi stretti si incontrano, due loro sollevamenti si incontrano, e per la parte 2 ognuno separa gli estremi dell'altro. Un'isotopia si solleva e conserva le rette su cui stanno gli estremi. Quindi gli archi si incontrano dopo ogni isotopia.
:::

## Archi unicorno

Siano $a$ e $b$ stretti, e scegli un estremo $\alpha$ di $a$ e un estremo $\beta$ di $b$. Indichiamo con $[x, y]_a$ il pezzo di $a$ compreso tra $x$ e $y$. Sia $\pi$ un'intersezione tale che $a' = [\alpha, \pi]_a$ e $b' = [\pi, \beta]_b$ si incontrino solo in $\pi$. Allora $a' \cup b'$ si chiama *arco unicorno* con l'angolo $\pi$. È incorporato, e per la parte 2 del lemma gli estremi di un sollevamento stanno su rette diverse. Quindi è essenziale.

Ordiniamo gli archi unicorno in base ai loro pezzi di $a$, partendo da quello più lungo. Se uno ha un pezzo di $a$ più lungo di un altro, il suo pezzo di $b$ è più corto. Il *cammino unicorno* $\mathcal{P}(a, b)$ è la successione $(c_0, c_1, \dots, c_n)$, dove $c_0 = a$, $c_n = b$ e $c_1, \dots, c_{n-1}$ sono gli archi unicorno in quest'ordine. Dipende dagli estremi $\alpha, \beta$, che non scriviamo, ma altrimenti solo dalle classi di isotopia. Infatti l'ordine in cui i sollevamenti di $b$ incontrano un sollevamento di $a$ non cambia durante un'isotopia. $\mathcal{P}(b, a)$ è il cammino invertito (@fig:mcgs-unicorn).

::: figure fig:mcgs-unicorn {fig=g17-mcgs-unicorn width=1.0}
Il cammino unicorno $(a, c_1, c_2, c_3, b)$ su una sfera con sei punti marcati. (a) Gli archi $a$ e $b$. (b), (c), (d) Gli archi unicorno con gli angoli $\pi_3$, $\pi_2$, $\pi_1$. Archi consecutivi si possono spingere via l'uno dall'altro.
:::

::: lemma lem:mcgs-unicorn (Cammini unicorno) {lean="none: not in Mathlib"}
Siano $a, b, d$ archi essenziali stretti a due a due con estremi scelti $\alpha, \beta, \delta$. Diciamo che due vertici sono *vicini* se sono uguali o adiacenti.

1. Archi consecutivi di $\mathcal{P}(a, b)$ sono vicini.
2. Per $c \in \mathcal{P}(a, b)$ esiste un vertice vicino in $\mathcal{P}(a, d)$ oppure in $\mathcal{P}(d, b)$.
3. Esistono $c_{ab} \in \mathcal{P}(a, b)$, $c_{bd} \in \mathcal{P}(b, d)$, $c_{ad} \in \mathcal{P}(a, d)$ che sono vicini a due a due.
4. Per $0 \leq i < j \leq n$ il cammino $\mathcal{P}(c_i, c_j)$, con gli estremi $\alpha$ di $c_i$ e $\beta$ di $c_j$, è $(c_i, c_{i+1}, \dots, c_j)$, oppure $j = i + 2$ e $c_i, c_j$ sono vicini.
:::

::: proof
1. Sia $c = a' \cup b'$ con l'angolo $\pi$, e segui $a$ da $\alpha$ oltre $\pi$. Se non incontri più $b'$, allora $c$ è $c_1$, e puoi spingerlo via da $a$. Altrimenti sia $\pi'$ il primo punto di $b'$. Allora $u = [\alpha, \pi']_a \cup [\pi', \beta]_b$ è un arco unicorno, ed è quello che precede $c$. Gli archi $c$ e $u$ hanno in comune un pezzo a ogni estremo, e tra $\pi$ e $\pi'$ sono disgiunti. Quindi puoi spingere $u$ via da $c$. Per simmetria $c_{n-1}$ e $b$ sono vicini.

2. Se $c \cap d = \emptyset$, prendi $d$. Altrimenti sia $\sigma$ il primo punto di $c$ su $d$, visto da $\delta$. Se $\sigma \in a$, allora $[\alpha, \sigma]_a \cup [\sigma, \delta]_d$ è un arco unicorno per $a$ e $d$. Lascia $c$ in $\sigma$ e non lo incontra più, quindi puoi spingerlo via da $c$. Se $\sigma \in b$, otteniamo un arco in $\mathcal{P}(d, b)$.

3. Se due archi sono disgiunti, diciamo $a$ e $b$, prendi $a, b, a$ per $c_{ab}, c_{bd}, c_{ad}$. Se qualche $c_i$ non incontra $d$, prendi $c_i, d, d$. Altrimenti sia $\sigma_i$ il primo punto di $c_i$ su $d$ da $\delta$, e scrivi $c_i = a_i \cup b_i$. Poiché $\sigma_0 \in a$ e $\sigma_n \in b$, esiste un $i$ tale che $\sigma_i \in a_i$ e $\sigma_{i+1} \in b_{i+1}$. Per simmetria tra $a$ e $b$, supponi che $\sigma_i$ venga prima di $\sigma_{i+1}$ sul percorso da $\delta$. Sia $s = [\delta, \sigma_{i+1}]_d$. Incontra $c_{i+1}$ solo in $\sigma_{i+1}$. Tra i punti di $a \cap s$ sia $\pi'$ quello più vicino ad $\alpha$ lungo $a$. Esiste e sta in $a_i$, perché $\sigma_i \in s$. Ora prendi $c_{ab} = c_{i+1}$, $c_{bd} = [\beta, \sigma_{i+1}]_b \cup s$ e $c_{ad} = [\alpha, \pi']_a \cup [\pi', \delta]_d$. Per la scelta fatta, questi sono vertici dei cammini, e $c_{ab}, c_{bd}$ sono vicini come nella parte 2. Per la parte 1 gli archi $a_i$ e $b_{i+1}$ si incontrano solo negli angoli di $c_i$ e $c_{i+1}$, e nessuno di questi angoli sta in $[\beta, \sigma_{i+1}]_b \cap [\alpha, \pi']_a$. Quindi $c_{ad}$ e $c_{bd}$ hanno in comune un pezzo di $d$ e dopo sono disgiunti. Inoltre $c_{ad}$ segue $a_{i+1}$, lascia $c_{i+1}$ nel suo angolo e non lo incontra più. Quindi tutti e tre sono vicini a due a due.

4. Per ripetizione e per simmetria basta il caso $i = 0$ e $j = n - 1 \geq 2$. Sia $c = c_{n-1} = a' \cup b'$ con l'angolo $\pi$. Poiché $c$ è l'ultimo arco unicorno, $a'$ incontra $b$ solo in $\pi$. Sia $\tilde c$ l'arco $c$ con $a'$ spinto via da $a$ verso la parte da cui esce $b'$. Allora $\tilde c \cap a = (b' \cap a) \setminus \{ \pi \}$. Se $\tilde c$ e $a$ sono stretti, gli archi unicorno per $a$ e $\tilde c$ hanno gli stessi angoli di $c_1, \dots, c_{n-2}$, e abbiamo finito.

Altrimenti esiste un bigono o mezzo bigono minimo $D$ di $\tilde c$ e $a$. Il suo lato su $\tilde c$ contiene la copia spinta di $a'$, poiché $a$ e $b$ sono stretti. Questa copia non incontra $a$. Quindi $D$ è un mezzo bigono il cui lato su $\tilde c$ segue la copia di $a'$ fino a $\pi$ e poi $b$ fino al punto successivo $\pi'$ di $a$. Sia $a''$ il suo lato su $a$. Un tratto di $b$ che entra in $D$ attraverso $a''$ potrebbe uscire solo attraverso $a''$ o $\partial F$, ma $a$ e $b$ sono stretti. Quindi $a''$ incontra $b$ solo in $\pi'$, e $\pi \notin a''$. Quindi $a''$ porta da $\pi'$ all'altro estremo di $a$, non a $\alpha$. Spingi $\tilde c$ attraverso $D$ e ottieni un arco $\bar c$. È $a'' \cup [\pi', \beta]_b$ spinto via da $a''$. Supponi che $\bar c$ e $a$ non siano stretti. Lo stesso ragionamento con $a''$ al posto di $a'$ dà un punto di $b$ su $a$, diverso da $\pi$, tale che il pezzo da lì a $\alpha$ incontra $b$ solo in questo punto. Questo è impossibile, poiché $a'$ termina in $\pi$. Quindi $\bar c$ e $a$ sono stretti, con le intersezioni di $b'$ e $a$ esclusi $\pi$ e $\pi'$.

Se $\pi'$ non è l'angolo di un arco unicorno per $a$ e $b$, abbiamo finito come prima. Se lo è, questo arco unicorno $u$ ha il pezzo più lungo di $a$, perché nessun punto di $b$ sta oltre $\pi'$. Quindi $u = c_1$. Il pezzo di $a$ tra $\pi$ e $\pi'$ non incontra $b'$ all'interno. Quindi $u$ è l'arco che precede $c$ nel cammino, per la parte 1. Quindi $j = 2$. Inoltre $\bar c \cap a = \emptyset$, quindi $a$ e $c$ sono vicini.
:::

## Il grafo degli archi è iperbolico

::: theorem thm:mcgs-arc-graph (Hensel, Przytycki, Webb) {lean="none: not in Mathlib"}
Sia $S$ una superficie chiusa con $n \geq 1$ punti marcati, e non la sfera con un punto marcato. Allora $\mathcal{A}(S)$ è connesso. Per ogni triangolo con lati geodetici e con angoli nei vertici esiste un vertice la cui distanza da ogni lato è al più $7$. Il grafo è $100$-iperbolico nel senso della @def:hypg-hyperbolic.
:::

::: proof
La sfera con due punti marcati dà un vertice. In tutti gli altri casi i cammini unicorno collegano due vertici qualsiasi.

*Passo 1.* Siano $x_0, \dots, x_m$ archi stretti a due a due con $m \leq 2^r$ e con $x_i, x_{i+1}$ vicini per ogni $i$. Allora per ogni $c \in \mathcal{P}(x_0, x_m)$ qualche $x_i$ soddisfa $d(c, x_i) \leq r$. Questo segue applicando $r$ volte la parte 2 del @lem:mcgs-unicorn, dove $d$ è un arco intermedio.

*Passo 2: ogni $c \in \mathcal{P}(a, b)$ ha distanza al più $6$ da ogni geodetica $\mathcal{G}$ da $a$ a $b$.* Sia $c$ quello con la distanza massima $k$, e sia $k \geq 1$. Segui il cammino da $c$ verso $a$, e sia $a'$ il primo vertice con $d(a', c) = 2k$, oppure $a' = a$ se non c'è. Definisci $b'$ allo stesso modo verso $b$. Il cammino $\mathcal{P}(a', b')$ contiene $c$. Altrimenti, per la parte 4 del lemma, $a', c, b'$ sono consecutivi e $a', b'$ sono vicini. Allora tutti e due hanno distanza al più $1 < 2k$ da $c$, quindi $a' = a$ e $b' = b$. Ma il cammino di due archi vicini non ha un terzo vertice.

Siano $a'', b'' \in \mathcal{G}$ i più vicini ad $a'$ e $b'$, quindi $d(a', a'') \leq k$ e $d(b', b'') \leq k$. Allora $d(a'', b'') \leq 6k$. Andiamo da $a'$ ad $a''$, lungo $\mathcal{G}$ fino a $b''$, e fino a $b'$, sempre su geodetiche. Questo cammino ha al più $8k$ lati. Per il passo 1 uno dei suoi vertici $x$ soddisfa $d(c, x) \leq \lceil \log_2 8k \rceil$. Se $x \in \mathcal{G}$, allora $d(c, x) \geq k$ per la scelta di $k$. Se $x$ sta tra $a'$ e $a'' \neq a'$, allora $a' \neq a$, e $d(c, x) \geq 2k - k = k$. Lo stesso vale per $b'$. Quindi $k \leq 3 + \lceil \log_2 k \rceil$, da cui $k \leq 6$.

*Passo 3.* Siano $a, b, d$ gli angoli di un triangolo. Rendili stretti e scegli gli estremi. Prendi $c_{ab}, c_{bd}, c_{ad}$ dalla parte 3 del lemma. Per il passo 2 ognuno ha distanza al più $6$ dal proprio lato. Quindi $c_{ab}$ ha distanza al più $7$ da ogni lato.

*Passo 4.* Sia $x$ un vertice sul lato $\mathcal{G}$ da $a$ a $b$. Per ogni vertice di $\mathcal{P}(a, b)$ segna un punto di $\mathcal{G}$ a distanza al più $6$. I punti segnati per vertici vicini distano al più $13$, quindi $x$ ha distanza al più $6$ da qualche punto segnato, e al più $12$ da un vertice $c$ del cammino. Per la parte 2 del lemma e il passo 2, $c$ ha distanza al più $7$ dall'unione degli altri due lati, e $x$ al più $19$. Per punti interni ai lati otteniamo $20$. Se gli angoli di un triangolo stanno all'interno di lati del grafo, togli alle estremità dei suoi lati i pezzi più corti di $1$. Il resto e tre lati corti formano un esagono con angoli nei vertici. Quattro triangoli lo riempiono, quindi ogni lato sta a distanza al più $80$ dagli altri. Per il triangolo questo dà meno di $100$.
:::

::: definition def:mcgs-curve-graph (Grafo delle curve)
Sia $S_g$ la superficie chiusa di genere $g \geq 2$. Il **grafo delle curve** $\mathcal{C}(S_g)$ ha come vertici le classi di isotopia di curve essenziali. Un lato unisce due classi diverse con rappresentanti disgiunti.
:::

Harvey lo ha introdotto [@harvey1981]. È connesso: due curve che si incontrano una volta stanno in un toro con un buco, il cui bordo non incontra nessuna delle due, quindi il @lem:mcgs-connected dà cammini. Per ogni curva separante c'è una curva che non separa e non la incontra. Masur e Minsky hanno dimostrato che $\mathcal{C}(S_g)$ è iperbolico [@masurminsky1999]. Più precisamente, per ogni $g \geq 2$ e per ogni triangolo geodetico qualche vertice del grafo ha distanza al più $17$ da tutti e tre i lati [@henselprzytyckiwebb2015]. Omettiamo la dimostrazione.

::: proposition prop:mcgs-not-hyperbolic (Il gruppo non è iperbolico) {lean="none: not in Mathlib"}
Per $g \geq 2$ il gruppo $\operatorname{Mod}(S_g)$ non è iperbolico.
:::

::: proof
Il gruppo è finitamente generato per il @thm:mcgs-dehn-lickorish. Prendi due curve essenziali disgiunte $a, b$ non isotope. Allora $T_a$ e $T_b$ commutano. Sia $T_a^mT_b^n = 1$. Per il @lem:mcgs-partner esiste $c$ con $i(a, c) \geq 1$ e $i(b, c) = 0$. Quindi $c = T_a^mT_b^n(c) = T_a^m(c)$, e l'@eq:mcgs-twist-formula dà $m = 0$. Allo stesso modo $n = 0$. Quindi $\langle T_a, T_b \rangle \cong \mathbb{Z}^2$, e si applica il @cor:hypg-no-plane.
:::

::: check chk:mcgs-graphs
1. Quanti vertici ha il grafo degli archi della sfera con tre punti marcati?
2. Siano $a$ e $b$ stretti con una sola intersezione. Quali cammini unicorno danno le quattro scelte degli estremi?
:::
