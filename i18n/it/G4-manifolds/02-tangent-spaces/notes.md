---
title: Note
source: content/G4-manifolds/02-tangent-spaces/notes.md
source_hash: "454ccfd6"
translator: agent
reviewed_by: ""
---

## Storia

L'articolo di Whitney del 1936 definì una varietà differenziabile mediante carte, e con essa le applicazioni differenziabili tra varietà e il loro rango [@whitney1936]. I vettori tangenti lì sono ancora vettori di uno spazio ambiente $\mathbb{R}^N$, come in G3. Il libro di Chevalley del 1946 sui gruppi di Lie li sostituì con le derivazioni: un vettore tangente in $p$ è un'applicazione lineare sulle funzioni vicino a $p$ che soddisfa la regola di Leibniz [@chevalley1946]. Questa definizione non richiede uno spazio ambiente né una scelta di carta, ed è quella della @sec:tgt-derivations. Chevalley lavorava con funzioni analitiche; il caso differenziabile richiede le funzioni a gobba del @lem:tgt-bump e il lemma di Hadamard, che rendono le derivazioni locali.

La domanda che nasce dall'@ex:tgt-height e dalla @prop:tgt-cube-root, se un insieme possa avere strutture lisce non diffeomorfe tra loro, ha una risposta sorprendente in dimensioni superiori. Milnor trovò nel 1956 varietà lisce omeomorfe a $S^7$ ma non diffeomorfe ad essa [@milnor1956] (@exr:tgt-milnor). Kervaire costruì nel 1960 una varietà chiusa di dimensione $10$ priva di qualsiasi struttura liscia [@kervaire1960] (@exr:tgt-kervaire). Quindi la struttura liscia della @def:smf-smooth-manifold è un dato aggiuntivo su una varietà topologica, e non è sempre unica o presente.

## Dove porta

Il Capitolo 3 classifica le applicazioni lisce secondo il rango dei loro differenziali: immersioni, submersioni ed embedding. Dimostra il teorema del rango costante a partire dal teorema della funzione inversa della @sec:tgt-inverse, e individua le sottovarietà come insiemi di livello. Il Capitolo 4 dimostra il teorema di Sard: i valori critici di un'applicazione liscia hanno misura nulla. Il Capitolo 5 prende un vettore tangente in ogni punto, una sezione del fibrato tangente, e lo integra in un flusso. Il Capitolo 6 definisce i fibrati vettoriali in generale, con $TM$ e $T^*M$ come primi esempi. I Capitoli 7 e 8 costruiscono tensori e forme differenziali a partire dallo spazio cotangente, e il covettore $df$ diventa la prima forma differenziale. Il Capitolo 10 mostra che $d\theta$ sulla circonferenza non è $df$ per alcuna funzione liscia $f$.

## Altri libri

[@lee2013, Capitolo 2 e Capitolo 3] è la fonte più vicina a questo capitolo, con le derivazioni come vettori tangenti e il fibrato tangente con il lemma delle carte. [@lee2013, Capitolo 11] tratta i covettori e il fibrato cotangente. [@tu2011, Capitolo 3] sviluppa le stesse idee con più calcoli in carte, e parte dai germi di funzioni anziché dalle funzioni globali. La sua Sezione 17 tratta i covettori come forme differenziali di grado $1$.

Mathlib enuncia la liscezza di un'applicazione tra varietà con `ContMDiff I I' n f`, liscia in carte date dai modelli con angoli `I` e `I'`, e la sua forma puntuale `ContMDiffAt` [@mathlib2026]. Un diffeomorfismo è un `Diffeomorph I I' M M' n`. Lo spazio tangente `TangentSpace I x` è definito come lo spazio vettoriale modello stesso, e il differenziale è `mfderiv I I' f x`, un'applicazione lineare continua tra spazi tangenti. La regola della catena è `mfderiv_comp`, il fibrato tangente è `TangentBundle I M`, e il differenziale globale è `tangentMap I I' f`. Le derivazioni in un punto appaiono come `PointDerivation`, ma non sono la definizione principale dello spazio tangente. Un diffeomorfismo locale è `IsLocalDiffeomorph`.
