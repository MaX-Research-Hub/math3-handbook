---
title: "Associazione in un grafico a dispersione"
source: content/S22-statistics/06-correlation/01-crr-association.md
source_hash: "8f955224"
translator: agent
reviewed_by: ""
---

In S14 abbiamo disegnato [[scatter-plot|grafici a dispersione]] di coppie di valori e ci abbiamo tracciato sopra una [[trend-line|retta di tendenza]] a occhio. Qui descriviamo a parole ciò che mostra un grafico di questo tipo. La sezione successiva trasforma le parole in un numero.

## Coppie di valori

In questo capitolo, i dati sono $n$ coppie $(x_1, y_1), (x_2, y_2), \dots, (x_n, y_n)$. Ogni coppia appartiene a una persona, un giorno o un oggetto. Nella @fig:crr-opening, $x_i$ è la temperatura massima del giorno $i$ in gradi Celsius, e $y_i$ è il numero di bibite fredde vendute in quel giorno. La lista $x_1, \dots, x_n$ ha media $\bar{x}$ e deviazione standard $\sigma_x$. La lista $y_1, \dots, y_n$ ha media $\bar{y}$ e deviazione standard $\sigma_y$.

L'ordine delle coppie non conta, ma l'accoppiamento sì. Se scambiamo tra loro le vendite dei giorni, le due liste mantengono medie e deviazioni standard, ma il grafico cambia completamente. Una correlazione è una proprietà delle coppie, non delle due liste.

## Direzione

::: definition def:crr-direction (Associazione positiva e negativa)
Due variabili hanno un'**associazione positiva** quando i valori grandi di una vanno per lo più con i valori grandi dell'altra, e i valori piccoli con i valori piccoli. Hanno un'**associazione negativa** quando i valori grandi di una vanno per lo più con i valori piccoli dell'altra.
:::

In un grafico a dispersione, un'associazione positiva si presenta come una nuvola che sale da sinistra a destra, e un'associazione negativa come una nuvola che scende. La temperatura e le bibite nella @fig:crr-opening hanno un'associazione positiva. La temperatura esterna e il gas che una casa consuma in inverno per il riscaldamento hanno un'associazione negativa: nei giorni freddi la casa ne consuma di più.

La definizione parla di una tendenza, non di una regola per ogni coppia. Nella @fig:crr-opening, il giorno di 27 gradi è più caldo del giorno di 26 gradi, ma il negozio ha venduto meno bibite in quel giorno: 120 contro 130. L'associazione è comunque positiva, perché la maggior parte dei giorni più caldi ha vendite maggiori.

## Forma e intensità

La forma di un grafico è l'aspetto della nuvola. Molte nuvole seguono una retta. Altre seguono una curva, o si dividono in due gruppi, o non hanno nessuna forma. In questo capitolo esaminiamo nuvole che seguono una retta, e ci chiediamo quanto da vicino la seguono.

L'intensità di un'associazione lineare è la vicinanza dei punti a una retta. La @fig:crr-strength mostra quattro nuvole inventate di 30 punti ciascuna. Nel pannello (d) i punti si dispongono in una striscia stretta attorno a una retta crescente, e l'associazione è forte. Nel pannello (c) la striscia è larga, e l'associazione è più debole. Nel pannello (a) è abbastanza forte e negativa. Nel pannello (b) la nuvola non ha nessuna direzione.

::: figure fig:crr-strength {fig=s22-crr-strength width=1}
Quattro nuvole inventate di 30 punti. Il numero sotto ogni pannello è il coefficiente di correlazione della Sezione 2. Più è vicino a 1 o a $-1$, più i punti sono vicini a una retta.
:::

Un'associazione forte ci permette di fare previsioni. In un giorno di 30 gradi, il negozio della @fig:crr-opening può aspettarsi circa 150 bibite, e il numero reale non se ne allontanerà molto. Nel pannello (c) della @fig:crr-strength, una previsione a partire da $x$ è molto meno affidabile.

::: example ex:crr-describe (Tre descrizioni)
Descriviamo la direzione, la forma e l'intensità di ciascun grafico.

1. L'età di un'auto usata e il suo prezzo. Le auto più vecchie costano meno, e i punti scendono da sinistra a destra lungo una curva poco pronunciata. L'associazione è negativa e abbastanza forte.
2. L'altezza e la massa di 30 alunni di una classe. Gli alunni più alti tendono a pesare di più, ma due alunni della stessa altezza possono differire di 10 kg. L'associazione è positiva e lineare, di intensità media.
3. Il giorno del mese in cui un alunno è nato e il punteggio in un test di matematica. La nuvola non ha direzione. Non c'è associazione.
:::

::: pitfall pit:crr-scales (L'aspetto dipende dalle scale)
Gli stessi punti sembrano più vicini a una retta quando comprimiamo la scala di $y$ o allarghiamo l'intervallo sugli assi. Due grafici degli stessi dati possono dare due impressioni diverse dell'intensità. Questo è un motivo per misurare l'intensità con un numero che non dipende dal disegno.
:::

::: remark rem:crr-two-roles
In molti grafici, una variabile può aiutare a spiegare l'altra: la temperatura può aiutare a spiegare le vendite, ma non il contrario. Allora mettiamo la variabile che spiega in orizzontale. Per l'associazione in sé i ruoli non contano: i giorni caldi vanno con vendite elevate, e le vendite elevate vanno con i giorni caldi. Il coefficiente di correlazione della sezione successiva non cambierà quando scambiamo $x$ e $y$.
:::

::: check chk:crr-association
Di' se ti aspetti un'associazione positiva, negativa o nessuna. (a) La massa di un pacco e il prezzo della spedizione. (b) Il numero di scarpe di un adulto e il numero di lettere del nome proprio dell'adulto. (c) La velocità di un'auto su un percorso fissato e il tempo del viaggio.
:::
