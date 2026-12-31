---
title: La costruzione di Thom
source: content/G9-differential-topology/08-cobordism/05-cobd-thom.md
source_hash: "355fd8b0"
translator: agent
reviewed_by: ""
---

Una sottovarietà con framing dà un'applicazione verso una sfera. Senza un riferimento esiste comunque un fibrato normale, e serve un codominio che accolga ogni spazio normale, qualunque sia la sua direzione. Thom trovò questo codominio. Trasforma la classificazione di tutte le varietà chiuse a meno di cobordismo in un problema di omotopia.

## Spazi di Thom

::: definition def:cobd-thom-space (Spazio di Thom) {lean="none: Mathlib has the one-point compactification and vector bundles, but no Thom space"}
Sia $E \to B$ un fibrato vettoriale su uno spazio compatto, con una lunghezza $|v|$ sulle fibre. Siano $D(E)$ e $S(E)$ le parti con $|v| \leq 1$ e $|v| = 1$. Lo **spazio di Thom** di $E$ è $\mathrm{Th}(E) = D(E)/S(E)$. Il punto che deriva da $S(E)$ si scrive $\infty$. Se il rango è $0$, l'insieme $S(E)$ è vuoto e $\mathrm{Th}(E)$ è $B$ con un punto isolato $\infty$ in più.
:::

L'applicazione $v \mapsto v/(1 - |v|^2)$ è un omeomorfismo dal fibrato in dischi aperto su $E$. Quindi $\mathrm{Th}(E)$ è anche la [[one-point-compactification|compattificazione con un punto]] $E \cup \{\infty\}$, e la usiamo in questa forma. La sezione nulla $B \subset E$ sta in $\mathrm{Th}(E)$. Fuori da $\infty$, lo spazio di Thom di un fibrato liscio è una varietà.

Se $B$ è un punto, allora $\mathrm{Th}(\mathbb{R}^k) = S^k$. Più in generale $\mathrm{Th}(B \times \mathbb{R}^k)$ è $B \times S^k$ con $B \times \{\infty\}$ ridotto a un punto. Se $E$ è il [[tautological-bundle|fibrato tautologico]] $\gamma^1_n$ su $\mathbb{R}P^n$, allora $D(E)$ è un tubo di $\mathbb{R}P^n$ in $\mathbb{R}P^{n+1}$. Il complementare del tubo è una palla, quindi $\mathrm{Th}(\gamma^1_n) = \mathbb{R}P^{n+1}$.

Sia $\mathrm{Gr} = \mathrm{Gr}(k, \mathbb{R}^N)$ la [[grassmannian|grassmanniana]] e sia $\gamma$ il suo fibrato tautologico. Un punto di $\gamma$ è una coppia $(P, v)$ formata da un $k$-piano $P \subseteq \mathbb{R}^N$ e un vettore $v \in P$. Scrivi
$$ T_{k,N} = \mathrm{Th}(\gamma) = \gamma \cup \{\infty\} . $$ {#eq:cobd-universal}

*Da una varietà a un'applicazione.* Sia $M \subset \mathbb{R}^{n+k} \subset S^{n+k}$ una $n$-varietà chiusa e sia $N \geq n + k$. In ogni $x \in M$ lo spazio normale $\nu_x$ è un $k$-piano in $\mathbb{R}^{n+k} \subseteq \mathbb{R}^N$. Sia $e$ un tubo di $M$, riscalato in modo che sia un diffeomorfismo dai vettori con $|v| < 1$ su un intorno, e da quelli con $|v| \leq 1$ su un insieme compatto. Sia
$$ c_M \colon S^{n+k} \to T_{k,N} , \qquad c_M(e(x, v)) = \Bigl( \nu_x , \ \frac{v}{1 - |v|^2} \Bigr) , \qquad c_M = \infty \ \text{ fuori dal tubo} . $$ {#eq:cobd-thom-map}
Questa applicazione è la **costruzione di Pontryagin-Thom** di $M$. È continua e $M$ è la controimmagine della sezione nulla. Il punto base $\nu_x$ del valore dice come sta $M$ in $x$, vedi la @fig:cobd-collapse. Se il fibrato normale ha un riferimento, possiamo mandare $\nu_x$ in $\mathbb{R}^k$ con il riferimento. Questo riporta all'@eq:cobd-collapse-map, con codominio $S^k = \mathrm{Th}(\mathbb{R}^k)$.

::: figure fig:cobd-collapse {fig=g9-cobd-collapse width=0.95}
La costruzione per una circonferenza $M$ nella sfera $S^2$. Il tubo di $M$ va nello spazio di Thom, ogni segmento normale a una retta $\nu_x$. Tutti i punti fuori dal tubo vanno a $\infty$. A destra vediamo le rette solo sull'immagine di $M$, e il punto $\infty$ è disegnato due volte. La varietà riappare come controimmagine della sezione nulla $\mathrm{Gr}$.
:::

## Il teorema

Chiamiamo *buona* un'applicazione $F \colon X \to T_{k,N}$ da una varietà compatta se è liscia vicino a $F^{-1}(\mathrm{Gr})$ e lì $F$ e $\partial F$ sono trasversali alla sezione nulla $\mathrm{Gr}$. Allora $F^{-1}(\mathrm{Gr})$ è una sottovarietà compatta $W$ di codimensione $k$ con $\partial W = W \cap \partial X$. Il punto $\infty$ ha un intorno che non è una varietà. Il lemma successivo dice che questo non dà fastidio.

::: lemma lem:cobd-good (Applicazioni buone) {lean="none: Mathlib has no Thom space and no transversality"}
Sia $X$ una varietà compatta, sia $C \subseteq X$ chiuso e sia $F \colon X \to T_{k,N}$ continua e buona su un intorno di $C$. Allora $F$ è omotopa a un'applicazione buona con un'omotopia costante vicino a $C$.
:::

::: proof
Sia $C'$ un intorno chiuso di $C$ su cui $F$ è buona. Poiché $C'$ è compatta, esiste un numero $r > 0$ tale che $F$ è liscia e trasversale a $\mathrm{Gr}$ nei punti di $C'$ con $|F| < r$. L'insieme $X' = \{ |F| < r \}$ è aperto in $X$ e $F$ lo manda nella varietà $\gamma$. Per il @thm:trnv-whitney-approximation e il @thm:trnv-extension esiste un'omotopia $H_t \colon X' \to \gamma$, $0 \leq t \leq 1$, che parte da $F$, è costante vicino a $C \cap X'$, resta quanto si vuole vicina a $F$ e termina con un'applicazione liscia trasversale a $\mathrm{Gr}$. Prendila abbastanza vicina da avere $|H_t(x)| \geq r/8$ dove $r/4 \leq |F(x)| \leq r/2$. Sia $\mu \colon X \to [0, 1]$ continua, con $\mu = 1$ dove $|F| \leq r/4$ e $\mu = 0$ dove $|F| \geq r/2$. L'omotopia $(x, s) \mapsto H_{s\mu(x)}(x)$ su $X'$, prolungata con $F(x)$ sul resto, è continua. Per $s = 1$ il risultato è $H_1$ dove $|F| \leq r/4$. Altrove essa ha lunghezza almeno $r/8$, quindi non sta su $\mathrm{Gr}$. Così è buona.
:::

::: theorem thm:cobd-thom (Teorema di Thom) {lean="none: Mathlib has no cobordism groups and no Thom space"}
Siano $n \geq 0$, $k \geq n + 2$ e $N \geq n + k + 1$. Per un'applicazione continua $S^{n+k} \to T_{k,N}$ scegli un'applicazione buona $f$ nella sua classe di omotopia. La classe $[f^{-1}(\mathrm{Gr})] \in \mathfrak{N}_n$ non dipende dalla scelta, e ciò dà una biiezione tra le classi di omotopia di applicazioni $S^{n+k} \to T_{k,N}$ e $\mathfrak{N}_n$.
:::

La dimostrazione ha i tre passi del @thm:cobd-pontryagin. Le condizioni su $k$ e $N$ sono conti di dimensione: $k \geq n + 2$ dà spazio per un embedding di $W$, e $N \geq n + k + 1$ dà spazio per i suoi spazi normali.

::: proof (Passi 1 e 2. Ben definita e suriettiva)
Siano $f_0$ e $f_1$ buone e omotope. Prendi un'omotopia che è costante in $t$ vicino a $t = 0$ e vicino a $t = 1$. È buona lì. Per il @lem:cobd-good possiamo renderla un'applicazione buona $F$ su $[0, 1] \times S^{n+k}$ senza modifiche vicino agli estremi. Allora $F^{-1}(\mathrm{Gr})$ è una varietà compatta con bordo $f_0^{-1}(\mathrm{Gr}) \sqcup f_1^{-1}(\mathrm{Gr})$, quindi le due classi sono uguali.

Sia $M$ una $n$-varietà chiusa. Poiché $n + k \geq 2n + 2$, per il @thm:msrd-whitney esiste un suo embedding in $\mathbb{R}^{n+k}$. L'applicazione $c_M$ è buona e dà la classe $[M]$.
:::

::: lemma lem:cobd-same-normal (La fibra e la sua applicazione normale determinano l'applicazione) {lean="none: Mathlib has no Thom space"}
Siano $f, g \colon X \to T_{k,N}$ applicazioni buone su una varietà chiusa con $f^{-1}(\mathrm{Gr}) = g^{-1}(\mathrm{Gr}) = M$. Supponi che $f = g$ su $M$ e che $df$ e $dg$ inducano lo stesso isomorfismo dallo spazio normale $T_xX/T_xM$ al piano $P_x = f(x)$ per ogni $x \in M$. Allora $f$ e $g$ sono omotope.
:::

::: proof
Per $s > 0$ sia $\theta_s \colon T_{k,N} \to T_{k,N}$ la moltiplicazione di tutti i vettori per $s$, con $\theta_s(\infty) = \infty$. Chiama $\ell_x \colon \nu_x \to P_x$ l'isomorfismo comune e sia $e$ un tubo di $M$. Come nell'@eq:cobd-blow-up, per $v \in \nu_x$ con $|v| \leq \varepsilon$ i punti
$$ f_t(e(v)) = \theta_{1/t} \, f(e(tv)) \quad (0 < t \leq 1) , \qquad f_0(e(v)) = (P_x, \ell_x(v)) $$
dipendono continuamente da $t$ e $v$, e stanno su $\mathrm{Gr}$ solo per $v = 0$. Come nella dimostrazione del @lem:cobd-same-frame cambiamo $f$ dentro il tubo con un'omotopia in un'applicazione $f'$ che è $(P_x, \ell_x(v))$ per $|v| \leq \varepsilon/2$, con $f'^{-1}(\mathrm{Gr}) = M$. Facciamo lo stesso con $g$. Ora $f' = g'$ per $|v| \leq \varepsilon/2$.

Fuori da $\mathrm{Gr}$ tutti i vettori possono essere dilatati a $\infty$. Per $z \in T_{k,N} \setminus \mathrm{Gr}$ sia $\kappa_r(z) = \theta_{1/(1-r)}(z)$ per $0 \leq r < 1$ e $\kappa_1(z) = \infty$. Questo è continuo in $(r, z)$. Sia $\mu \colon X \to [0, 1]$ continua, $0$ vicino a $M$ e $1$ fuori dal tubo $|v| < \varepsilon/2$. Le applicazioni $x \mapsto \kappa_{r\mu(x)}(f'(x))$, $0 \leq r \leq 1$, con valore $f'(x)$ vicino a $M$, formano un'omotopia che parte da $f'$. Per $r = 1$ il risultato è $\infty$ dove $\mu = 1$, e dipende solo da $f' = g'$ nel resto. Quindi $f'$ e $g'$ sono omotope alla stessa applicazione.
:::

::: proof (Passo 3. Iniettiva)
Siano $f_0$ e $f_1$ buone e sia $W$ un cobordismo da $M_0 = f_0^{-1}(\mathrm{Gr})$ a $M_1 = f_1^{-1}(\mathrm{Gr})$. Cerchiamo un'omotopia da $f_0$ a $f_1$.

*Colloca $W$.* Esiste un'applicazione $W \to [0, 1] \times S^{n+k}$ che è $(t, x)$ sui collari $[0, \varepsilon) \times M_0$ e $(1 - \varepsilon, 1] \times M_1$. Infatti $M_0 \cup M_1$ non contiene un certo punto della sfera e un'applicazione a $\mathbb{R}^{n+k}$ si prolunga. La funzione a $[0, 1]$ può avere valori in $(0, 1)$ lontano da $\partial W$. La dimensione è $n + k + 1 \geq 2(n + 1) + 1$. Quindi per la @prop:trnv-discs, la cui dimostrazione vale per una varietà compatta di qualsiasi dimensione sotto questa condizione, possiamo prendere l'applicazione come un embedding, senza modifiche vicino agli estremi. Come nella dimostrazione del @lem:cobd-one-circle la usiamo per $W$ privato di due collari sottili, che va nella varietà $(0, 1) \times S^{n+k}$ senza bordo.

*Colloca i suoi spazi normali.* Sia $\nu$ il fibrato normale di $W$, con fibre di dimensione $k$. Sopra i due collari $df_0$ e $df_1$ danno applicazioni lineari $\nu_x \to P_x \subset \mathbb{R}^N$, e sono iniettive. Abbiamo bisogno di applicazioni lineari $L_x \colon \nu_x \to \mathbb{R}^N$ per ogni $x \in W$ che siano iniettive, dipendano in modo liscio da $x$ e coincidano con quelle date vicino agli estremi. Con una partizione dell'unità otteniamo applicazioni $L_x$ che forse non sono iniettive nel mezzo. Sia $\iota_x \colon \nu_x \to \mathbb{R}^q$ lineare, iniettiva e liscia in $x$, e sia $\beta \colon W \to [0, 1]$ liscia, $0$ vicino agli estremi e positiva dove $L_x$ non è iniettiva. Per una matrice $A$ di dimensione $N \times q$ considera
$$ (x, u) \mapsto L_x(u) + \beta(x) A \iota_x(u) \in \mathbb{R}^N , \qquad |u| = 1 , \ \beta(x) > 0 . $$ {#eq:cobd-general-planes}
La derivata rispetto ad $A$ è suriettiva, poiché $\iota_x(u) \neq 0$. Per il @thm:trnv-parametric per quasi ogni $A$ l'applicazione è trasversale a $0$. Le coppie $(x, u)$ formano una varietà di dimensione $(n + 1) + (k - 1) = n + k < N$. Quindi l'applicazione non ha zeri. Per una $A$ di questo tipo le applicazioni $L_x + \beta(x) A \iota_x$ sono iniettive per ogni $x$. Le chiamiamo di nuovo $L_x$.

*Comprimi.* Aggiungi i prodotti per tutti e due gli estremi a $W$, come nel Passo 3 della dimostrazione del @thm:cobd-pontryagin, e lascia $L_x$ costante in $t$ lì. Il risultato $W^+ \subset \mathbb{R} \times S^{n+k}$ è un sottoinsieme chiuso senza bordo. Sia $e$ un tubo di $W^+$ con le due proprietà del @thm:tubn-tubular. Per la proprietà 2 esso manda $\{ |v| \leq 1 \}$ su un insieme chiuso. Quindi l'applicazione $G$ su $\mathbb{R} \times S^{n+k}$ con $G(e(x, v)) = \bigl( L_x(\nu_x), \ L_x(v)/(1 - |v|^2) \bigr)$ per $|v| < 1$, e $G = \infty$ altrove, è continua. Per $0 \leq t \leq 1$ essa è un'omotopia da $G_0$ a $G_1$. Per la proprietà 1 l'applicazione normale di $G_0$ in $x \in M_0$ è $L_x$. Quindi $f_0$ e $G_0$ hanno la stessa controimmagine $M_0$ di $\mathrm{Gr}$ con la stessa applicazione normale. Per il @lem:cobd-same-normal $f_0 \simeq G_0$. Allo stesso modo $f_1 \simeq G_1$, quindi $f_0 \simeq f_1$.
:::

La biiezione rispetta le somme. Due varietà in palle disgiunte di $S^{n+k}$ danno la somma $[M] + [M']$, e in G10 un'unione di questo tipo è la somma nel gruppo di omotopia $\pi_{n+k}(T_{k,N})$. Il punto base non vi ha alcun ruolo, poiché $T_{k,N}$ è semplicemente connesso. Infatti un laccio buono, così come un punto buono, non incontra $\mathrm{Gr}$, che ha codimensione $k \geq 2$, e le applicazioni $\kappa_r$ lo mandano a $\infty$. Con $k$-piani orientati al posto di $k$-piani, la stessa dimostrazione descrive $\Omega_n$. Se il codominio è $\mathrm{Th}(\mathbb{R}^k) = S^k$, torniamo al teorema di Pontryagin per la sfera.

## Ciò che Thom trovò

Per il teorema $\mathfrak{N}_n$ e $\Omega_n$ sono gruppi di omotopia di spazi espliciti. I gruppi di omotopia sono difficili da calcolare e per le sfere nessuno li conosce tutti. Per questi spazi di Thom il calcolo riesce, ma richiede la coomologia delle grassmanniane con le operazioni di Steenrod. Enunciamo il risultato senza dimostrarlo.

::: theorem thm:cobd-ring (Anelli di cobordismo: Thom, enunciato senza dimostrazione) {lean="none: Mathlib has no cobordism ring"}
1. $\mathfrak{N}_*$ è un anello polinomiale $\mathbb{F}_2[x_2, x_4, x_5, x_6, x_8, \dots]$ con un generatore $x_i \in \mathfrak{N}_i$ per ogni $i \geq 1$ che non è della forma $2^j - 1$. Per $i$ pari possiamo prendere $x_i = [\mathbb{R}P^i]$.
2. I gruppi $\Omega_n$ sono finitamente generati, e finiti se $4$ non divide $n$. L'anello $\Omega_* \otimes \mathbb{Q}$ è l'anello polinomiale su $\mathbb{Q}$ nelle classi di $\mathbb{C}P^2, \mathbb{C}P^4, \mathbb{C}P^6, \dots$
3. $\Omega_3 = 0$ e $\Omega_4 \cong \mathbb{Z}$ con generatore $[\mathbb{C}P^2]$.
:::

Tutte e tre le parti sono in [@thom1954]. L'equazione $\Omega_3 = 0$ è più antica e proviene da Rokhlin [@rohlin1951], e [@milnorstasheff1974, Sezioni 17 e 18] contiene una dimostrazione della parte 2. Quindi ogni 3-varietà chiusa è bordo, con un'orientazione se ne ha una. Per una 3-varietà orientata e connessa questa 4-varietà può anche essere una palla con manici di indice $2$, per il @thm:hndl-lickorish-wallace. Il primo $n$ dispari con $\mathfrak{N}_n \neq 0$ è $5$. Dold diede una varietà per $x_i$ per ogni $i$ dispari nell'elenco [@dold1956].

::: example ex:cobd-dim-four (Dimensione 4)
Per la parte 1 $\mathfrak{N}_4$ ha base $x_4 = [\mathbb{R}P^4]$ e $x_2^2 = [\mathbb{R}P^2 \times \mathbb{R}P^2]$. Quindi ha quattro elementi. Per la parte 3 ogni 4-varietà chiusa orientata è cobordante con orientazione a un'unione disgiunta di copie di $\mathbb{C}P^2$ o di $-\mathbb{C}P^2$. Quante? La sezione successiva trova il numero: è la segnatura.
:::

::: check chk:cobd-thom
1. Qual è lo spazio di Thom del fibrato in rette banale su una circonferenza e del fibrato di Möbius?
2. Nell'@eq:cobd-thom-map la varietà è una sfera $S^n \subset \mathbb{R}^{n+1} \subset \mathbb{R}^{n+k}$. L'applicazione $c_M$ è omotopa a un'applicazione costante se $k \geq n + 2$?
3. Dove la dimostrazione del @thm:cobd-thom usa $k \geq n + 2$ e dove $N \geq n + k + 1$?
:::
