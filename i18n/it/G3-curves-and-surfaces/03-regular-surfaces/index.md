---
title: "Superfici regolari: carte, piani tangenti e orientazione"
source: content/G3-curves-and-surfaces/03-regular-surfaces/index.md
source_hash: "c72aab3e"
translator: agent
reviewed_by: ""
---

Una sfera e un toro sono superfici, ma nessuna delle due è l'immagine di una carta di N2 che sia iniettiva con inversa continua. Tutte e due sono compatte, mentre un insieme aperto del piano non lo è. Questo capitolo definisce una superficie regolare come un insieme coperto da carte di questo tipo, ognuna delle quali descrive l'insieme vicino a un punto. La @fig:rsf-opening mostra una di queste carte su un toro. Con questa definizione la sfera, ogni grafico e ogni insieme di livello di un valore regolare sono superfici regolari, mentre il cono non è regolare nel suo vertice.

::: figure fig:rsf-opening {fig=g3-rsf-opening width=1.0}
Una carta del toro. Il rettangolo $U$ dei parametri (a sinistra) ha come immagine un pezzo aperto $\mathbf{x}(U)$ del toro (a destra). Le linee della griglia di $U$ diventano curve coordinate.
:::

La definizione permette di fare analisi su una superficie. Due carte differiscono per un cambio liscio di parametri, quindi una funzione su una superficie è liscia quando è liscia in una carta attorno a ogni punto. Ogni punto ha un piano tangente, formato dalle velocità delle curve che lo attraversano, e un'applicazione liscia ha un differenziale tra piani tangenti. Un'orientazione è una scelta continua di normale unitaria, e la banda di Möbius non ne ha nessuna. Una galleria di superfici di rotazione, superfici rigate e tubi, e una sezione su normali e maglie al computer chiudono il capitolo. I capitoli successivi misurano lunghezze, aree e curvatura sulle superfici definite qui.

## Obiettivi

Dopo questo capitolo saprai:

- enunciare la definizione di superficie regolare e verificarla con le carte per la sfera, il toro e la banda di Möbius;
- dimostrare che i grafici di funzioni lisce e gli insiemi di livello di valori regolari sono superfici regolari, e che ogni superficie regolare è localmente un grafico;
- dimostrare che un cambio di parametri è un diffeomorfismo, e definire funzioni lisce e applicazioni lisce su superfici;
- descrivere il piano tangente in tre modi, calcolarlo per grafici, insiemi di livello e carte, e calcolare il differenziale di un'applicazione liscia;
- dimostrare che una superficie è orientabile esattamente quando ha un atlante con determinanti jacobiani positivi, e che gli insiemi di livello sono orientabili;
- scrivere superfici di rotazione, superfici rigate e tubi come superfici regolari, e individuare dove manca la regolarità;
- calcolare normali e maglie di una carta, controllare la regolarità su una griglia, stimare aree e dire che cosa questi test non dimostrano.

## Che cosa ti serve

Da N2 ti servono gli [[open-set|insiemi aperti]], gli [[compact-set|insiemi compatti]] e gli insiemi [[path-connected|connessi per archi]] (@prop:path-connected-ivt), la continuità delle applicazioni su sottoinsiemi di $\mathbb{R}^n$ (@def:continuous-rn) e la [[jacobian-matrix|matrice jacobiana]]. Ti servono il teorema della funzione inversa (@thm:inverse-function) e il [[implicit-function|teorema delle funzioni implicite]] (@thm:implicit-function), con i [[regular-value|valori regolari]] e gli [[tangent-space-level-set|spazi tangenti]] degli insiemi di livello. Ti servono anche i [[diffeomorphism|diffeomorfismi]], le [[regular-surface-patch|carte di superficie regolari]], il [[torus|toro]], le [[surface-of-revolution|superfici di rotazione]], la [[mobius-band|banda di Möbius]] e le [[surface-orientation|orientazioni]] delle superfici (@def:orientation-surface). Per i tubi ti servono il [[frenet-frame|triedro di Frenet]] di una curva e le sue equazioni (@eq:cur-frenet), da N2 e dal Capitolo 1. Da A1 ti servono il [[cross-product|prodotto vettoriale]] e i determinanti.
