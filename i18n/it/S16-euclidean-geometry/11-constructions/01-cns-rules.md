---
title: Le regole e l'assioma della circonferenza
source: content/S16-euclidean-geometry/11-constructions/01-cns-rules.md
source_hash: "fea88fa6"
translator: agent
reviewed_by: ""
---

## Cosa possono fare gli strumenti

La Sezione 12 del Capitolo 3 ha definito una costruzione con riga e compasso. Ripetiamo qui le regole, perché in questo capitolo sono rigorose. All'inizio alcuni punti sono dati. Poi ogni passo fa una di queste cose:

1. traccia la retta per due punti che abbiamo già (il righello non ha tacche, quindi serve solo a tracciare rette);
2. traccia la circonferenza con un centro che abbiamo già e un raggio uguale alla distanza tra due punti che abbiamo già;
3. segna un punto dove due tra le rette e le circonferenze tracciate finora si incontrano.

Solo i punti del passo 3 sono punti nuovi che possiamo usare in seguito. Possiamo anche scegliere un punto «a caso» su una retta o una circonferenza, o nel piano, quando il risultato non dipende dalla scelta. Una costruzione termina dopo un numero finito di passi. Costruire una figura significa dare tali passi e poi dimostrare che il risultato ha la proprietà richiesta.

La seconda regola permette al compasso di trasportare una lunghezza da un posto all'altro. Il terzo postolato di Euclide traccia solo una circonferenza con un centro dato per un punto dato. I lettori spesso dicono che il suo compasso «collassa» quando lo si solleva dal foglio [@joyce1996i2]. La sua seconda proposizione mostra che un compasso che collassa può comunque trasportare una lunghezza, quindi i due sistemi di regole costruiscono gli stessi punti. Noi usiamo la regola moderna.

Il passo 3 cela una domanda: quando due circonferenze si incontrano? Per una retta e una circonferenza, il Capitolo 8 ha dato la risposta con il teorema di Pitagora. Una retta alla distanza $d$ dal centro di una circonferenza di raggio $r$ la incontra in due punti quando $d < r$ (@prop:cir-line-distance). In particolare una retta per un punto interno a una circonferenza incontra la circonferenza in due punti. Per due circonferenze prendiamo la risposta come assioma.

## L'assioma della circonferenza

::: definition def:cns-axiom-circles (Assioma 8: due circonferenze)
Siano due circonferenze con centri $A$ e $B$ e raggi $r$ e $s$, e sia $d = AB$. Se
$$ |r - s| < d < r + s , $$
allora le due circonferenze hanno un punto in comune su ciascun lato della retta $AB$.
:::

La condizione dice che i tre numeri $d$, $r$ e $s$ soddisfano la disuguaglianza triangolare: ciascuno è minore della somma degli altri due. Infatti, $|r - s| < d$ significa che $r < s + d$ e $s < r + d$. La @fig:cns-two-circles mostra l'assioma e i due modi in cui può non valere.

::: figure fig:cns-two-circles {fig=s16-cns-two-circles width=0.95}
Due circonferenze con centri $A$ e $B$, raggi $r$ e $s$, e $d = AB$. (a) Le circonferenze sono troppo distanti: $d > r + s$. (b) Qui $|r - s| < d < r + s$, e l'assioma dà i punti comuni $P$ e $Q$, uno su ciascun lato di $AB$. (c) Una circonferenza è dentro l'altra: $d < |r - s|$.
:::

::: proposition prop:cns-two-circles (Quando due circonferenze si incontrano)
Siano due circonferenze con centri $A \ne B$, raggi $r$ e $s$, e sia $d = AB$.

(a) Se $|r - s| < d < r + s$, le circonferenze hanno esattamente due punti comuni, uno su ciascun lato della retta $AB$.

(b) Se $d > r + s$ oppure $d < |r - s|$, le circonferenze non hanno punti comuni.
:::

::: proof
(a) Per l'assioma c'è almeno un punto comune su ciascun lato di $AB$. Supponiamo che $P$ e $Q$ siano punti comuni dalla stessa parte. I triangoli $ABP$ e $ABQ$ hanno $AP = AQ = r$, $BP = BQ = s$ e il lato comune $AB$, quindi per il criterio LLL (@thm:cgr-sss), $\angle BAP = \angle BAQ$. Le semirette $AP$ e $AQ$ stanno dalla stessa parte della retta $AB$, quindi per l'assioma del goniometro sono la stessa semiretta. Su questa semiretta c'è un solo punto alla distanza $r$ da $A$, per l'assioma del righello. Quindi $P = Q$. Neppure un punto comune $X$ sulla retta $AB$ è possibile. Appoggia il righello su questa retta con $A$ a 0 e $B$ a $d$. Allora $X$ ha un numero $x$ con $|x| = r$ e $|x - d| = s$, e quindi $d = r + s$ oppure $d = |r - s|$.

(b) Sia $X$ un punto comune, quindi $XA = r$ e $XB = s$. Se $X$ non sta sulla retta $AB$, la disuguaglianza triangolare e il @cor:iso-difference nel triangolo $ABX$ danno $|r - s| < d < r + s$. Se $X$ sta sulla retta $AB$, il righello dà $d = r + s$ oppure $d = |r - s|$, come in (a). In entrambi i casi $|r - s| \le d \le r + s$, in contraddizione con l'ipotesi di (b). Quindi non c'è alcun punto comune.
:::

Nei casi $d = r + s$ e $d = |r - s|$, che la proposizione non copre, le circonferenze si toccano in un punto della retta $AB$ (@exr:cns-touching).

::: remark rem:cns-axiom-provable (Perché un assioma?)
Euclide usava l'incontro delle circonferenze senza dir nulla. Gli assiomi di Hilbert del 1899 [@hilbert1902] non lo forniscono senza un ulteriore assioma di continuità [@greenberg2010]. Il nostro sistema è più forte, perché l'assioma del righello introduce tutti i numeri reali. Infatti, con l'assioma del righello, le perpendicolari e il teorema di Pitagora, l'Assioma 8 si può dimostrare, nel modo in cui si è dimostrata la @prop:cir-line-distance per una retta: l'@exr:cns-prove-axiom mostra come. Lo elenchiamo comunque come assioma, così che questo capitolo parta dalle stesse regole delle costruzioni di Euclide, e le dimostrazioni delle costruzioni non dipendano da quel lungo calcolo.
:::

## La prima proposizione di Euclide

La prima proposizione degli *Elementi* di Euclide costruisce un triangolo equilatero su un segmento dato, come nella @fig:cns-triangles (a).

::: proposition prop:cns-equilateral (Un triangolo equilatero su un segmento)
Sia $AB$ un segmento. Traccia la circonferenza con centro $A$ passante per $B$ e la circonferenza con centro $B$ passante per $A$, e sia $C$ un punto comune delle due circonferenze. Allora $ABC$ è un triangolo equilatero.
:::

::: figure fig:cns-triangles {fig=s16-cns-triangles width=0.85}
(a) La prima costruzione di Euclide: le due circonferenze di raggio $AB$ si incontrano in $C$. (b) Un triangolo da tre lunghezze. La circonferenza con centro $B$ e raggio $c$ incontra la circonferenza con centro $C$ e raggio $b$ in $A$, e in un secondo punto $A'$ dall'altra parte di $BC$.
:::

::: proof
Sia $d = AB$. Entrambe le circonferenze hanno raggio $d$, e $|d - d| = 0 < d < 2d$. Quindi per l'Assioma 8 esse hanno un punto comune $C$, su un lato qualsiasi di $AB$, e $C$ non sta sulla retta $AB$ (@fig:cns-triangles (a)). Poiché $C$ sta sulla prima circonferenza, $AC = AB$. Poiché sta sulla seconda, $BC = BA$. Quindi $AB = BC = CA$.
:::

::: pitfall pit:cns-euclid-gap (La prima lacuna di Euclide)
La dimostrazione di Euclide è quella qui sopra senza la seconda frase. Egli prende il punto $C$ dalla figura. Una figura non può dimostrare che due circonferenze si incontrano. Ecco un «piano» in cui non lo fanno: prendi solo i punti $(x, y)$ le cui coordinate sono entrambe numeri razionali, con la distanza abituale. Le circonferenze di raggio 1 con centro $(0, 0)$ e $(1, 0)$ si incontrerebbero in $(\frac12, \frac{\sqrt3}{2})$, ma questo punto non appartiene al piano, perché $\frac{\sqrt3}{2}$ non è un numero razionale. Molti fatti sulle rette valgono comunque in questo piano di numeri razionali. Quindi una dimostrazione che due circonferenze si incontrano deve usare qualcosa in più, e per noi è l'Assioma 8. Non leggere un punto d'intersezione dalla figura: di' quale assioma o teorema lo fornisce.
:::

La stessa idea costruisce un triangolo da tre lunghezze date. Il Capitolo 4 ha dimostrato che i lati di un triangolo soddisfano la disuguaglianza triangolare, e aveva promesso che l'inverso richiede l'assioma della circonferenza. Eccolo.

::: proposition prop:cns-sss-exists (Un triangolo da tre lati)
Siano $a$, $b$ e $c$ numeri positivi, ciascuno minore della somma degli altri due. Sia $BC$ un segmento di lunghezza $a$. Traccia la circonferenza con centro $B$ e raggio $c$, e la circonferenza con centro $C$ e raggio $b$. Si incontrano in un punto $A$, e $ABC$ è un triangolo con $BC = a$, $CA = b$ e $AB = c$. Ogni triangolo con questi lati è congruente ad $ABC$.
:::

::: proof
La condizione $b < a + c$ e $c < a + b$ dà $|b - c| < a$, e $a < b + c$ è dato. Quindi con $d = BC = a$ e i raggi $c$ e $b$, l'Assioma 8 dà un punto comune $A$ che non sta sulla retta $BC$ (@fig:cns-triangles (b)). Allora $AB = c$ e $AC = b$, e $A$, $B$, $C$ non sono allineati, quindi $ABC$ è un triangolo con i lati richiesti. Ogni altro triangolo con lati $a$, $b$ e $c$ gli è congruente per il criterio LLL.
:::

Se uno dei tre numeri è almeno la somma degli altri due, nessun triangolo ha questi lati, per la disuguaglianza triangolare. Quindi il criterio del Capitolo 4 è ora completo: tre lunghezze formano un triangolo esattamente quando la più lunga è minore della somma delle altre due. La costruzione dà due punti, $A$ e $A'$, uno su ciascun lato di $BC$. I triangoli $ABC$ e $A'BC$ sono congruenti, quindi i due punti danno «lo stesso» triangolo in due posizioni.

::: check chk:cns-rules
1. Due circonferenze hanno raggi 7 e 4. Quanti punti comuni hanno quando la distanza dei loro centri è 2, 12, 5?
2. Nella @prop:cns-two-circles, perché due punti comuni distinti non possono stare dalla stessa parte di $AB$?
3. Le lunghezze 3, 4 e 8 formano un triangolo? E 5, 5 e 9?
:::
