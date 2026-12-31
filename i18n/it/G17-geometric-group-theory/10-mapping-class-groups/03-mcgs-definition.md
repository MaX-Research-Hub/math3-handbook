---
title: Il gruppo delle classi di applicazioni
source: content/G17-geometric-group-theory/10-mapping-class-groups/03-mcgs-definition.md
source_hash: "b55c299f"
translator: agent
reviewed_by: ""
---

::: definition def:mcgs-group (Gruppo delle classi di applicazioni)
Il **gruppo delle classi di applicazioni** $\operatorname{Mod}(S)$ è il gruppo delle classi di isotopia di omeomorfismi $f \colon S \to S$ che conservano l'orientamento, fissano ogni punto di $\partial S$ e mandano $P$ in $P$. Le isotopie passano per applicazioni di questo tipo. $\operatorname{PMod}(S)$ è il sottogruppo delle classi che fissano ogni punto marcato.
:::

Scrivi $f$ anche per la classe di $f$. Un'isotopia da $f$ a $f'$ porta $f(a)$ in $f'(a)$, quindi il gruppo agisce sulle classi di isotopia di curve, e $i(f(a), f(b)) = i(a, b)$.

::: lemma lem:mcgs-alexander (Trucco di Alexander) {lean="none: not in Mathlib"}
Sia $D$ il disco unitario nel piano, senza punti marcati oppure con il punto marcato $0$. Allora $\operatorname{Mod}(D) = 1$.
:::

::: proof
Sia $f$ un omeomorfismo che fissa il bordo e, nel secondo caso, anche $0$. Per $0 \leq s < 1$ poni $f_s(x) = (1 - s) f(\frac{x}{1 - s})$ se $|x| \leq 1 - s$, e $f_s(x) = x$ se $|x| \geq 1 - s$. Poni $f_1 = \mathrm{id}$. Ogni $f_s$ è un omeomorfismo dello stesso tipo. La famiglia è continua in $s = 1$, poiché $|f_s(x) - x| \leq 2(1 - s)$.
:::

Il trucco di Alexander [@alexander1923] comprime tutto il moto in un disco piccolo. Con questo trucco riconosciamo le classi su altre superfici con le immagini di archi.

::: lemma lem:mcgs-arcs (Gli archi decidono) {lean="none: not in Mathlib"}
Siano $e_1, \dots, e_k$ archi incorporati in $S \setminus P$ con gli estremi in $\partial S$. Possono avere in comune estremi, ma nient'altro. Supponi che taglino $S$ in dischi con al più un punto marcato ognuno. Sia $f$ un omeomorfismo come nella @def:mcgs-group. Se ogni $f(e_j)$ è omotopo a $e_j$ in $S \setminus P$ con estremi fissi, allora $f$ è isotopo all'identità.
:::

::: proof
Per il @thm:mcgs-homotopy-isotopy possiamo modificare $f$ con un'isotopia in modo che $f(e_1) = e_1$. Possiamo anche ottenere che $f$ fissi ogni punto di $e_1$. Taglia $S$ lungo $e_1$. Dimostriamo che $f(e_j)$ ed $e_j$, per $j \geq 2$, sono omotopi anche nella superficie tagliata. Nel rivestimento universale di $S \setminus P$ prendi i sollevamenti di $e_j$ e $f(e_j)$ con lo stesso primo punto. Hanno lo stesso ultimo punto e non attraversano i sollevamenti di $e_1$. Partono dallo stesso lato, perché $f$ fissa $e_1$ e conserva l'orientamento. Quindi stanno in un solo pezzo del rivestimento universale tagliato lungo questi sollevamenti. Questo pezzo è semplicemente connesso e ricopre un pezzo della superficie tagliata. Ora ripeti il ragionamento con $e_2$, e così via. Alla fine $f$ fissa tutti gli archi, e il @lem:mcgs-alexander si applica a ognuno dei dischi.
:::

::: proposition prop:mcgs-annulus (L'anello) {lean="none: not in Mathlib"}
$\operatorname{Mod}(A)$ è ciclico infinito, e il twist $T$ dell'@eq:mcgs-model-twist lo genera.
:::

::: proof
Sia $f$ un omeomorfismo che fissa $\partial A$. Ha un sollevamento $F$ alla striscia $\mathbb{R} \times [0, 1]$ con $F(x, 0) = (x, 0)$. Sulla retta superiore $F(x, 1) = (x + n, 1)$ con un intero $n = n(f)$, che non cambia per isotopie. Vale $n(fg) = n(f) + n(g)$ e $n(T) = 1$. Supponi $n(f) = 0$, e poni $e = \{ 0 \} \times [0, 1]$. Il sollevamento $F(e)$ ha gli stessi estremi di $e$. Nella striscia possiamo muovere ogni punto di $F(e)$ lungo un segmento rettilineo verso $e$, quindi $f(e)$ ed $e$ sono omotopi con estremi fissi. Questa è solo un'omotopia, ma $e$ taglia $A$ in un disco, e per il @lem:mcgs-arcs $f$ è isotopo all'identità. Quindi $n$ è un isomorfismo verso $\mathbb{Z}$.
:::

::: theorem thm:mcgs-torus (Il toro) {lean="none: not in Mathlib"}
L'azione su $H_1(\mathbb{T}) = \mathbb{Z}^2$ dà isomorfismi da $\operatorname{Mod}(\mathbb{T})$ e da $\operatorname{Mod}(\mathbb{T}, 0)$ verso $\mathrm{SL}(2, \mathbb{Z})$. Qui $(\mathbb{T}, 0)$ è il toro con il punto marcato $0$.
:::

::: proof
Un omeomorfismo che conserva l'orientamento conserva i numeri di intersezione algebrici. Per l'@eq:mcgs-algebraic questi sono determinanti a meno di segno, quindi la matrice $f_*$ ha determinante $1$. Viceversa ogni $M \in \mathrm{SL}(2, \mathbb{Z})$ è un'applicazione lineare di $\mathbb{R}^2$ con $M\mathbb{Z}^2 = \mathbb{Z}^2$. Dà un omeomorfismo di $\mathbb{T}$ che fissa $0$ e agisce come $M$ su $H_1$. Quindi tutte e due le applicazioni sono suriettive.

*Iniettività senza punto marcato.* Sia $f_* = 1$. Per la @prop:mcgs-torus-curves la curva $f(a)$ è isotopa a $a$, e le direzioni coincidono. Quindi possiamo supporre che $f$ fissi ogni punto di $a$. Conserva l'orientamento, quindi non scambia i lati di $a$, e dà un omeomorfismo dell'anello $\mathbb{T}$ tagliato lungo $a$ che fissa il bordo. Per la @prop:mcgs-annulus è isotopo a una potenza $T^n$. La curva $b$ attraversa l'anello una volta, quindi $f_*(b) = b \pm na$. Quindi $n = 0$.

*Iniettività con il punto marcato.* Sia $f(0) = 0$ e $f_* = 1$. Nel primo caso esiste un'isotopia $f_t$ di $\mathbb{T}$ da $f$ a $\mathrm{id}$, che può muovere $0$. Allora $g_t(x) = f_t(x) - f_t(0)$ è un'isotopia da $f$ a $\mathrm{id}$ con $g_t(0) = 0$.
:::

In generale, omeomorfismi omotopi di una superficie chiusa sono isotopi, per i teoremi di Baer ed Epstein [@epstein1966].

## Cambio di coordinate

Tutte le curve dello stesso tipo si somigliano, quindi spesso basta controllare un enunciato per una sola curva.

::: proposition prop:mcgs-change (Cambio di coordinate) {lean="none: not in Mathlib"}
1. Per due curve non separanti orientate qualsiasi $c, c'$ di $S$ esiste $f \in \operatorname{PMod}(S)$ con $f(c) = c'$.
2. Le curve $a, b$ si incontrino una volta, e così le curve $a', b'$. Allora esiste $f \in \operatorname{PMod}(S)$ con $f(a) = a'$ e $f(b) = b'$.
3. Siano $c, c'$ curve separanti tali che i pezzi di $S$ tagliata lungo $c$ e lungo $c'$ abbiano gli stessi generi e contengano le stesse circonferenze di bordo e punti marcati. Allora esiste $f \in \operatorname{PMod}(S)$ con $f(c) = c'$.
:::

::: proof
*Uno strumento.* Siano $X$ e $Y$ superfici compatte, connesse e orientate dello stesso genere. Allora ogni omeomorfismo $\partial X \to \partial Y$ compatibile con gli orientamenti, insieme a una biiezione dei punti marcati, si estende a un omeomorfismo $X \to Y$ che conserva l'orientamento. Per vederlo, chiudi tutte le circonferenze con dischi. Per il @cor:cw-distinct-surfaces le superfici chiuse sono omeomorfe, e poiché $S_g$ ammette una riflessione possiamo conservare l'orientamento. Porta i dischi e i punti immagine su quelli dati. In un collare di ogni circonferenza correggi l'applicazione sulla circonferenza, poiché due omeomorfismi di una circonferenza che conservano la sua direzione sono isotopi.

1. Sia $S$ di genere $g$ con $r$ circonferenze di bordo. Taglia lungo $c$. La superficie tagliata è connessa con $r + 2$ circonferenze, e la sua caratteristica di Eulero è ancora $2 - 2g - r$. Quindi il suo genere è $g - 1$, e lo stesso vale per $c'$. Usa lo strumento con un'applicazione delle nuove circonferenze compatibile con l'incollamento, che manda il lato sinistro di $c$ nel lato sinistro di $c'$.
2. Un intorno sottile di $a \cup b$ è un toro con un buco. La sua caratteristica di Eulero è $-1$, quindi il resto di $S$ ha genere $g - 1$ e una nuova circonferenza. Se tagliamo $S$ lungo $a \cup b$, la nuova circonferenza è un quadrato con lati $a, b, a^{-1}, b^{-1}$. Dai ad $a$ e $b$ direzioni con $b \cdot a = 1$, e lo stesso per $a', b'$. Ora usa lo strumento con l'applicazione dei due quadrati compatibile con i lati.
3. Usa lo strumento per tutti e due i pezzi.
:::

::: lemma lem:mcgs-partner (Curve che incontrano una curva data) {lean="none: not in Mathlib"}
1. Per una curva essenziale $a$ esiste una curva $b$ con $i(a, b) = 1$ se $a$ non separa, e con $i(a, b) = 2$ se $a$ separa.
2. Siano $a$ e $b$ curve essenziali disgiunte non isotope. Allora esiste una curva $c$ con $i(a, c) \geq 1$ e $i(b, c) = 0$.
:::

::: proof
1. Se $a$ non separa, esiste una curva $b$ che incontra $a$ una volta, e $a \cdot b = \pm 1$ mostra che nessuna isotopia elimina l'intersezione. Supponi che $a$ separi e sia $X$ uno dei pezzi. Ha genere positivo, oppure ha, oltre ad $a$, almeno due tra circonferenze di bordo e punti marcati, perché $a$ è essenziale. Quindi esiste un arco in $X$ con estremi su $a$ che non taglia via un disco senza punti marcati. Due archi di questo tipo, uno per parte rispetto ad $a$, formano una curva $b$ con due intersezioni e nessun bigono.
2. Taglia $S$ lungo $b$ e sia $X$ il pezzo che contiene $a$. In $X$ la curva $a$ non è banale e non è periferica, poiché non è periferica in $S$ né isotopa a $b$. Per la parte 1 esiste $c$ in $X$ stretta con $a$ e che la incontra. Come abbiamo visto dopo il @lem:mcgs-tight-family, $a$ e $c$ sono strette anche in $S$.
:::

::: check chk:mcgs-definition
1. Perché $-1 \in \mathrm{SL}(2, \mathbb{Z})$ non è la classe dell'identità, anche se $-1$ manda ogni curva del toro in una curva isotopa?
2. Quanti tipi di curve separanti essenziali ha $S_4$, a meno di omeomorfismi?
:::
