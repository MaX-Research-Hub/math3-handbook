---
title: Note
source: content/A2-advanced-linear-algebra/02-quotients/notes.md
source_hash: "1085400d"
translator: agent
reviewed_by: ""
---

## Storia

I quozienti arrivarono nell'algebra lineare dalla teoria dei gruppi. Otto Hölder costruì il quoziente di un gruppo per un sottogruppo normale nel 1889, per studiare la soluzione di equazioni per radicali. Emmy Noether diede ai teoremi di isomorfismo la loro forma generale nel 1927, per moduli su un anello [@noether1927]. Le sue dimostrazioni usano solo nuclei, immagini e la proprietà universale, quindi valgono per gli spazi vettoriali come caso particolare dell'@exr:quo-modules. Attraverso il manuale di van der Waerden del 1930 divennero il metodo standard per confrontare quozienti.

Le successioni esatte provengono dalla topologia. Witold Hurewicz le usò nel 1941 per l'omologia degli spazi, e John Kelley ed Everett Pitcher le chiamarono esatte nel 1947 [@kelley1947]. In dieci anni erano uno strumento di tutta l'algebra. Lo spezzamento della @prop:quo-split è il motivo per cui su un campo non contengono altro che le dimensioni; sugli interi contengono molto di più, come mostra il @pit:quo-groups-do-not-split. Il codice di Hamming dell'@exr:quo-hamming è del 1950 [@hamming1950], e la sua decodifica tramite sindromi è il primo teorema di isomorfismo travestito.

## Dove porta questo capitolo

Il Capitolo 3 usa i quozienti per la dualità: l'annullatore di $W$ è il duale di $V/W$, e un iperpiano è il nucleo di un funzionale. Il Capitolo 4 costruisce l'operatore che $T$ induce su $V/U$ per un sottospazio invariante $U$, l'applicazione dell'@exr:quo-induced-maps. Il Capitolo 5 usa $F[x]/(p)$, e il Capitolo 7 descrive un operatore attraverso i quozienti di moduli su $F[x]$. Nei volumi di algebra le stesse costruzioni danno gruppi quoziente, anelli quoziente e moduli quoziente, e i teoremi di isomorfismo valgono lì con le stesse dimostrazioni. Le successioni esatte e il loro non spezzamento per gruppi e moduli sono l'inizio dell'algebra omologica.

## Altri libri

[@roman2008, Capitolo 3] dimostra i teoremi di isomorfismo per spazi vettoriali in qualsiasi dimensione, con la codimensione e la forma cardinale dell'@exr:quo-cardinal-dimension. [@halmos1958, Capitolo 1] ha brevi sezioni sugli spazi quoziente e la loro dimensione. [@axler2024, Capitolo 3] tratta gli spazi quoziente nella sua Sezione 3E, con il primo teorema di isomorfismo e la formula di dimensione.
