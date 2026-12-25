---
title: La forma dei dati
source: content/S13-data-and-chance/02-dot-plots-histograms/02-dph-shape.md
source_hash: "f074b304"
translator: agent
reviewed_by: ""
---

Tre classi rispondono a tre domande diverse, e ogni classe disegna un diagramma a punti. I tre grafici della @fig:dph-shapes sono diversi. In (a) i punti salgono fino a un picco al centro e poi scendono, allo stesso modo da una parte e dall'altra. In (b) la maggior parte dei punti è a sinistra, e qualche punto è molto lontano, verso destra. In (c) ci sono due gruppi di punti con un vuoto tra loro. Ogni forma racconta qualcosa di diverso sul gruppo.

::: figure fig:dph-shapes {fig=s13-dph-shapes width=1}
Tre forme dei dati. (a) Dati simmetrici: la metà sinistra è l'immagine simmetrica della metà destra. (b) Dati asimmetrici a destra: una lunga coda di valori grandi. (c) Due gruppi con un vuoto da 5 a 6.
:::

## Parole per la forma

Quando descriviamo dei dati, prima diciamo dove si trovano e quanto sono sparsi. Poi usiamo queste parole.

- Un picco è un valore, o alcuni valori vicini tra loro, dove i punti si accumulano più che nelle zone intorno.
- Un gruppo è un insieme di punti vicini tra loro.
- Un vuoto è una parte della retta senza punti, in mezzo ai dati.
- La coda dei dati è la parte, a un estremo, dove le colonne diventano sempre più basse.

Queste sono parole di uso comune e non sono esatte: due persone possono non essere d'accordo sul fatto che due punti formino un gruppo. Due forme però hanno un nome.

::: definition def:dph-symmetric (Dati simmetrici e dati asimmetrici) {lean="none: the school names for data whose dot plot is its own mirror image about a vertical line, and for data with a long tail on one side"}
I dati sono **simmetrici** rispetto a un valore $c$ quando, per ogni numero $d$, il valore $c - d$ ha la stessa frequenza del valore $c + d$. I dati sono **asimmetrici** quando il diagramma a punti ha una lunga coda da un lato e non dall'altro. Sono asimmetrici a destra quando la coda lunga è dalla parte dei valori grandi, e asimmetrici a sinistra quando è dalla parte dei valori piccoli.
:::

I dati di (a) sono simmetrici rispetto a 5. Il valore 4 ha frequenza 4, e lo stesso vale per 6. I valori 3 e 7 hanno entrambi frequenza 3, e così via. Se pieghiamo il diagramma a punti lungo la retta verticale per 5, ogni colonna cade su una colonna della stessa altezza.

La parola «simmetrico» è esatta, ma i dati reali sono raramente esattamente simmetrici. Diciamo «circa simmetrici» quando i due lati sono quasi l'uno l'immagine dell'altro. La parola «asimmetrico» non è esatta: dice quello che vede l'occhio.

::: example ex:dph-describe (Descrivere una forma)
Descrivi i dati della @fig:dph-dot, i libri letti da 24 alunni.

Passo 1. Dove si trovano i dati? Da 0 a 6 libri.

Passo 2. Picco: 2 libri, con 7 alunni.

Passo 3. Coda: le colonne scendono lentamente verso destra, da 7 punti a 2 fino a 1 punto a 6. A sinistra ci sono solo due colonne, a 0 e 1.

Passo 4. Forma: i dati sono asimmetrici a destra. Non ci sono vuoti. La maggior parte degli alunni legge da 1 a 3 libri, e qualcuno molti di più.
:::

Molti dati sul tempo o sul denaro sono asimmetrici a destra. I tempi di attesa, i prezzi delle case e i minuti di lettura di una classe sono di questo tipo. Nessun valore può essere minore di 0, ma qualche valore può essere molto più alto degli altri. Le altezze e i voti di una verifica sono spesso circa simmetrici.

## Che cosa ci dice la forma

Due gruppi di punti spesso significano che i dati vengono da due insiemi diversi di persone o di cose. Se le altezze degli alunni e dei loro genitori sono nello stesso diagramma a punti, vediamo un gruppo di bambini e un gruppo di adulti. Un vuoto fa nascere una domanda: perché qui non cade nessun dato? Anche un valore lontano dagli altri fa nascere una domanda. Può essere un errore, come un'altezza di 15 cm scritta invece di 150 cm. Oppure può essere un caso reale ma insolito. Nel Capitolo 3 chiamiamo «anomalo» un valore così.

::: example ex:dph-not-symmetric (Un controesempio: un picco al centro)
I valori 1, 2, 2, 3, 3, 3, 4, 4 hanno le frequenze 1, 2, 3 e 2. Il diagramma a punti sale fino a un picco a 3. Ma non è simmetrico rispetto a 3: il valore 2 ha frequenza 2 e il valore 4 ha frequenza 2, ma 1 ha frequenza 1 e 5 ha frequenza 0. Un solo picco al centro non rende i dati simmetrici. Le frequenze di $c - d$ e $c + d$ devono essere uguali per ogni coppia.
:::

::: pitfall pit:dph-tail-side (La coda dà il nome al lato)
Minh guarda la @fig:dph-shapes (b) e dice: «I dati sono asimmetrici a sinistra, perché la maggior parte dei punti è a sinistra.» Ma il nome viene dalla coda, non dal mucchio. La lunga coda di (b) punta verso destra, verso i valori grandi, quindi i dati sono asimmetrici a destra.
:::

::: check chk:dph-shape
1. I dati 2, 3, 3, 4, 4, 4, 5, 5, 6 sono simmetrici? Rispetto a quale valore?
2. Descrivi la forma dei dati 1, 1, 1, 2, 2, 2, 2, 3, 3, 4, 6, 9.
3. Un diagramma a punti delle età delle persone a un concerto scolastico mostra due gruppi. Trova una spiegazione.
4. È più probabile che i prezzi delle case di una città siano asimmetrici a destra o a sinistra? Perché?
:::
