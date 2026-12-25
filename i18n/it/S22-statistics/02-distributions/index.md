---
title: "Descrivere una distribuzione"
source: content/S22-statistics/02-distributions/index.md
source_hash: "1efa035d"
translator: agent
reviewed_by: ""
---

Old Faithful è un geyser nel Parco nazionale di Yellowstone, negli Stati Uniti. Lancia acqua calda in alto nell'aria, più volte, e molti visitatori attendono di vederlo. Dal 1º al 15 agosto 1985 scienziati registrarono l'intervallo tra ogni eruzione e la successiva, 299 intervalli in tutto [@azzalini1990]. La media dei 299 tempi di attesa è 72.3 minuti. Quindi un visitatore dovrebbe aspettarsi di attendere circa 72 minuti?

::: figure fig:dst-opening {fig=s22-dst-opening width=1}
I tempi di attesa prima di 299 eruzioni dell'Old Faithful nell'agosto 1985, in minuti [@azzalini1990]. L'area di ogni barra è la percentuale delle attese nella sua classe. La linea tratteggiata è la media.
:::

La @fig:dst-opening dice di no. Le attese formano due gruppi: attese brevi intorno a 50-55 minuti e attese lunghe intorno a 75-90 minuti. La media si trova tra i due gruppi, dove le attese sono meno concentrate. Un singolo numero non può descrivere questi dati. Dobbiamo prima osservare l'intera distribuzione: quali valori si presentano e con quale frequenza. In questo capitolo impariamo a rappresentare una distribuzione in modo che le aree indichino le percentuali, a descriverne la forma e a scegliere per il centro un numero adatto a quella forma.

::: note {for=teachers}
Buona parte di questo capitolo è già nota da S13, a parole e con i grafici. Le parti nuove sono la scala di densità, il simbolo di sommatoria per la media e le dimostrazioni. La media è il punto di equilibrio perché gli scarti hanno somma 0, e la mediana rende minima la somma delle distanze. Tutti i dati nelle figure sono reali, tranne nella @fig:dst-shapes, e i programmi delle figure calcolano ogni numero. Una buona abitudine: prima di ogni calcolo, chiedi agli studenti di disegnare l'istogramma e di dire a parole ciò che vedono.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. determinare la distribuzione di una variabile a partire da una tabella di frequenze e calcolare la frequenza relativa di ogni classe;
2. disegnare un istogramma su scala di densità, anche con classi di ampiezza diversa, e leggere le percentuali come aree;
3. descrivere la forma di una distribuzione: i suoi picchi, la sua simmetria o asimmetria e i suoi valori anomali;
4. scrivere la media con il simbolo $\Sigma$, dimostrare che gli scarti dalla media hanno somma 0 e calcolare una media ponderata;
5. scegliere tra media e mediana e dimostrare che la mediana rende minima la somma delle distanze dai dati.

## Che cosa ti serve

Da S13 servono i dati [[categorical-data|qualitativi]] e [[numerical-data|numerici]], le [[relative-frequency|frequenze relative]], l'[[histogram|istogramma]] (@def:dph-histogram), i dati [[symmetric-data|simmetrici]] e [[skewed-data|asimmetrici]] (@def:dph-symmetric), la [[data-median|mediana]] (@def:mid-median) e il [[outlier|valore anomalo]]. Da S20 serve la [[sigma-notation|notazione sigma]] (@def:sig-sigma) e le sue regole. Il Capitolo 1 spiega da dove provengono i buoni dati.
