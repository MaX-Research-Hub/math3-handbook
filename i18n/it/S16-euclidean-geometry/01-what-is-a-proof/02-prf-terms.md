---
title: Termini primitivi, definizioni e il primo assioma
source: content/S16-euclidean-geometry/01-what-is-a-proof/02-prf-terms.md
source_hash: "a354fe61"
translator: agent
reviewed_by: ""
---

Una definizione spiega una parola nuova con parole più vecchie. Il punto medio di un segmento è un punto del segmento equidistante dai suoi due estremi: si usano le parole punto, segmento e distanza. Se definiamo anche queste parole, servono parole ancora più vecchie, e così via. Un dizionario ha lo stesso problema: definisce ogni parola con altre parole e alla fine gira in tondo.

La geometria ferma la catena all'inizio. Alcune parole non si definiscono affatto. Le chiamiamo **termini primitivi**. I termini primitivi di questo libro sono *punto*, *retta*, *distanza* e *misura di un angolo*. Non diciamo cos'è un punto o una retta. Sono gli assiomi a dire come si comportano punti e rette, e ogni fatto che usiamo su di essi deve derivare da un assioma o da un teorema. Disegnare un punto come un puntino e una retta come un tratto sottile aiuta gli occhi, ma non è una definizione.

## Buone definizioni

Tutte le altre parole sono definite, e una buona definizione ha tre proprietà.

1. Usa solo termini primitivi e parole già definite prima di essa.
2. È esatta: per ogni oggetto si può decidere se la parola si applica.
3. Non è né troppo ampia né troppo stretta: comprende gli oggetti che intendiamo, e solo quelli.

::: example ex:prf-bad-definitions (Mettere alla prova le definizioni)
«Un quadrato è un quadrilatero con quattro lati uguali.» Questa definizione è troppo ampia. Un rombo con un angolo di $60^\circ$ ha quattro lati uguali ma non è un quadrato. Una definizione migliore: un quadrato è un quadrilatero con quattro lati uguali e quattro angoli retti.

«Una circonferenza è una figura tonda.» Questa non è esatta: la parola «tonda» non è definita, e anche un'ellisse è tonda. Una buona definizione: la circonferenza di centro $O$ e raggio $r > 0$ è l'insieme di tutti i punti $P$ tali che $OP = r$.

«Un angolo retto è un angolo di $90^\circ$.» Questa è una buona definizione, purché la misura degli angoli sia tra gli assiomi (Assioma 4 nella @sec:prf-angles).
:::

Una definizione vale nei due versi. La definizione di circonferenza afferma due cose: ogni punto della circonferenza soddisfa $OP = r$, e ogni punto con $OP = r$ sta sulla circonferenza. In una dimostrazione puoi usare una definizione in entrambi i versi. La @sec:prf-converse tornerà su questo.

## Il primo assioma

Il nostro primo assioma riguarda punti e rette. Dice ciò che dice il primo postolato di Euclide: tra due punti si può tracciare una retta.

::: definition def:prf-axiom-incidence (Assioma 1: punti e rette)
(a) Per due punti distinti qualsiasi passa esattamente una retta.

(b) Ogni retta contiene almeno due punti.

(c) Esistono tre punti che non stanno su un'unica retta.
:::

Scriviamo $AB$ per la retta per i punti $A$ e $B$ quando è chiaro che intendiamo la retta, e il testo dice «la retta $AB$». La parte (a) afferma che la retta $AB$ esiste ed è unica.

::: definition def:prf-collinear (Punti allineati)
Alcuni punti sono **allineati** se esiste una retta che li contiene tutti.
:::

Due punti distinti sono sempre allineati, per la parte (a) dell'Assioma 1. Tre punti possono non esserlo: la parte (c) afferma che esistono tre punti non allineati.

::: example ex:prf-four-points (Rette per quattro punti)
Siano $A$, $B$, $C$ e $D$ quattro punti, a tre a tre non allineati. Quante rette contengono due di questi punti? Per l'Assioma 1, ogni coppia di punti determina esattamente una retta. Le coppie sono 6: $AB$, $AC$, $AD$, $BC$, $BD$ e $CD$. Due coppie possono dare la stessa retta? Se le rette $AB$ e $AC$ fossero la stessa, allora $A$, $B$ e $C$ starebbero su un'unica retta, il che non è ammesso. Allo stesso modo, nessuna delle 6 rette coincide con un'altra, quindi le rette sono esattamente 6.
:::

L'Assioma 1 è debole. Lo soddisfa anche un mondo strano: 3 punti $A$, $B$, $C$ e 3 rette, le coppie $\{A, B\}$, $\{B, C\}$, $\{C, A\}$. Due punti qualsiasi stanno su esattamente una retta, ogni retta ha due punti, e i tre punti non stanno su un'unica retta. Quindi dall'Assioma 1 non possiamo nemmeno dimostrare che una retta abbia un terzo punto. Gli assiomi successivi escludono mondi come questo: il righello dell'Assioma 2 mette infiniti punti su ogni retta.

::: check chk:prf-terms
1. Scrivi i quattro termini primitivi di questo libro.
2. «Un rettangolo è un quadrilatero con due angoli retti.» Questa definizione è troppo ampia o troppo stretta? Fai un disegno.
3. Sono dati cinque punti, a tre a tre non allineati. Quante rette contengono due di essi?
:::
