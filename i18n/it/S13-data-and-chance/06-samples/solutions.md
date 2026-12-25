---
title: Soluzioni
source: content/S13-data-and-chance/06-samples/solutions.md
source_hash: "c87c082f"
translator: agent
reviewed_by: ""
---

::: answer chk:smp-population
1. La popolazione è formata dalle 5000 lampadine prodotte quel giorno. Il campione è formato dalle 50 lampadine provate.
2. Una lampadina bruciata non si può vendere. Se la fabbrica provasse tutte le lampadine, non ne resterebbe nessuna da vendere.
3. La stima è $\dfrac{12}{50} \times 800 = 192$ alunni.
4. La scuola ha almeno 12 e al massimo $800 - 50 + 12 = 762$ alunni che portano gli occhiali.
:::

::: answer chk:smp-bias
1. Sì. Gli alunni alla fermata dell'autobus vengono tutti in autobus, quindi nel campione chi usa l'autobus è troppo numeroso.
2. Nel campione ci sono solo i lettori che scelgono di rispondere. Sono persone che visitano il sito e ci tengono, e a molte di loro piace. Quindi la risposta è probabilmente troppo alta.
3. La media è $(20 \times 8 + 30 \times 9) \div 50 = 430 \div 50 = 8.6$ ore.
4. Altri alunni della biblioteca sono altri alunni dello stesso tipo. Il metodo resta distorto, quindi la stima resta troppo alta.
:::

::: answer chk:smp-random
1. Scrivi i 30 nomi su 30 biglietti uguali, mettili in una scatola e mescolali bene. Estrai 5 biglietti senza guardare.
2. La terza riga dà 341, 776, 519, 602 e 088. Salta 776 e 602, che sono troppo grandi. Il campione è formato dagli alunni 341, 519 e 088.
3. La stima è $\dfrac{9}{50} \times 1200 = 216$ giocatori di scacchi.
4. No. Due alunni vicini nell'elenco distano 1 posto, mentre i nomi scelti da Leo distano 10 posti. Quindi alcuni gruppi di alunni non possono mai essere scelti insieme, e non è un campione casuale secondo la nostra definizione.
:::

::: answer chk:smp-vary
1. No. Campioni casuali diversi hanno membri diversi, quindi le loro medie sono diverse. Questa è la variabilità campionaria.
2. Le medie dei campioni di 4 variano di $145 - 30 = 115$ minuti, e quelle dei campioni di 16 di $85 - 50 = 35$ minuti.
3. La media più piccola è $(1 + 2) \div 2 = 1.5$, e la più grande è $(4 + 5) \div 2 = 4.5$.
4. No. Un campione formato da tutti i 600 alunni è un censimento, e per la parte 3 della @prop:smp-narrow la sua media è la media della popolazione.
:::

::: solution exr:smp-name
1. La popolazione è formata dai 500 pazienti della clinica, e il campione è formato dai 20 pazienti analizzati.
2. La popolazione è formata da tutti i clienti del negozio, e il campione è formato dai 100 clienti intervistati.
3. La popolazione è formata dai 32 racconti della classe, e il campione è formato dai 5 racconti letti.
:::

::: solution exr:smp-census
1. Un censimento. La classe è piccola, e misurare 28 alunni richiede solo qualche minuto.
2. Un campione. Per provare una batteria bisogna scaricarla, quindi un censimento non lascerebbe nulla da vendere.
3. Un campione. Chiedere a 90 milioni di persone richiede troppo tempo e costa troppo.
:::

::: solution exr:smp-scale
La stima è $\dfrac{14}{60} \times 900 = 210$ alunni.
:::

::: solution exr:smp-bounds
Per la @prop:smp-sure, la scuola ha almeno 14 e al massimo $900 - 60 + 14 = 854$ alunni con un gatto. La stima 210 è compresa tra questi limiti, come dice la @prop:smp-estimate.
:::

::: solution exr:smp-which-biased
1. Distorto. I membri del club di calcio indicheranno probabilmente il calcio.
2. Non distorto. Questo è un campione casuale.
3. Distorto. Gli alunni in piscina dopo la scuola indicheranno probabilmente il nuoto.
:::

::: solution exr:smp-digits-two
La seconda riga dà 004, 858, 127, 940, 573, 699 e 238. Salta 858, 940 e 699, che sono troppo grandi. Il campione è formato dagli alunni 004, 127, 573 e 238.
:::

::: solution exr:smp-mean-est
La somma è $12 + 5 + 20 + 8 + 15 + 10 + 25 + 9 = 104$, e la media del campione è $104 \div 8 = 13$ minuti. La stima del tempo medio della scuola è di circa 13 minuti.
:::

::: solution exr:smp-parts-mean
Per la @prop:smp-parts, la media è $(240 \times 145 + 160 \times 158) \div 400 = (34800 + 25280) \div 400 = 60080 \div 400 = 150.2$ cm. È compresa tra 145 e 158, ed è più vicina a 145, perché in prima e in seconda ci sono più alunni.
:::

::: solution exr:smp-direction
1. Troppo alta. Le persone in una palestra fanno più sport della maggior parte delle persone.
2. Troppo bassa. Molti adulti che lavorano non sono a casa alle 11 di un giorno feriale, quindi le persone che rispondono lavorano meno ore della maggior parte.
3. Troppo alta. A chi mangia in mensa ogni giorno probabilmente il pranzo piace.
:::

::: solution exr:smp-website
No. I lettori hanno scelto di votare, e sono lettori di questo sito web, non tutte le persone della città. Le persone che vogliono una piscina sono più propense a votare. Il campione è distorto, e il 90% è probabilmente troppo alto. I 1000 voti non aiutano, perché un campione distorto più grande resta distorto.
:::

::: solution exr:smp-plan
Passo 1. Prendi l'elenco dei 450 alunni e numerali da 001 a 450.

Passo 2. Inizia in un punto qualsiasi di una tabella di cifre casuali e leggila tre cifre alla volta.

Passo 3. Tieni un numero quando è compreso tra 001 e 450 e non è già comparso. Salta 000, i numeri maggiori di 450 e quelli ripetuti.

Passo 4. Smetti quando hai tenuto 30 numeri. Gli alunni con questi numeri formano il campione.
:::

::: solution exr:smp-two-estimates
Il primo campione dà $\dfrac{8}{50} \times 1000 = 160$, e il secondo dà $\dfrac{13}{50} \times 1000 = 260$. Nessun campione è sbagliato. Differiscono per la variabilità campionaria. Messi insieme, i due campioni hanno 21 mancini su 100, quindi una stima migliore è $\dfrac{21}{100} \times 1000 = 210$. Se un alunno è in entrambi i campioni, viene contato due volte, ma la stima resta ragionevole.
:::

::: solution exr:smp-narrow-small
I valori sono già in ordine, e la loro somma è 40.

| $n$ | $L_n$ | $H_n$ |
|---|---|---|
| 1 | 4 | 13 |
| 2 | $(4 + 6) \div 2 = 5$ | $(10 + 13) \div 2 = 11.5$ |
| 3 | $17 \div 3 \approx 5.67$ | $30 \div 3 = 10$ |
| 4 | $27 \div 4 = 6.75$ | $36 \div 4 = 9$ |
| 5 | 8 | 8 |

Ogni $L_n$ è minore o uguale al successivo, e ogni $H_n$ è maggiore o uguale al successivo. Quindi gli intervalli si restringono, e per $n = 5$ entrambi gli estremi sono uguali alla media della popolazione, 8.
:::

::: solution exr:smp-all-pairs
1. I campioni di 2 sono: 2, 4 con media 3; 2, 6 con media 4; 2, 8 con media 5; 4, 6 con media 5; 4, 8 con media 6; e 6, 8 con media 7. La media di queste 6 medie è $30 \div 6 = 5$, la media della popolazione.
2. I campioni di 3 sono: 2, 4, 6 con media 4; 2, 4, 8 con $14 \div 3 \approx 4.67$; 2, 6, 8 con $16 \div 3 \approx 5.33$; e 4, 6, 8 con media 6.
3. Le medie dei campioni di 2 vanno da 3 a 7, un campo di variazione di 4. Le medie dei campioni di 3 vanno da 4 a 6, un campo di variazione di 2. Le medie dei campioni di 3 variano meno.
:::

::: solution exr:smp-station
Le persone in una stazione ferroviaria prendono il treno più spesso degli altri lavoratori della città. Il campione è distorto, quindi la stima 15000 è probabilmente troppo alta. Inoltre, alcune delle persone alla stazione potrebbero non essere lavoratori della città.
:::

::: solution exr:smp-median
La somma è $0 + 20 + 30 + 45 + 60 + 60 + 90 + 120 + 240 = 665$, quindi la media è $665 \div 9 \approx 73.9$ minuti. La mediana è il quinto valore, 60 minuti. Se 240 fosse cambiato in 120, la media scenderebbe a $545 \div 9 \approx 60.6$, ma la mediana resterebbe 60. La mediana risente meno del valore 240.
:::

::: solution exr:smp-size
Dovrebbe chiederlo a 50 alunni. Le medie di campioni casuali più grandi variano meno, come nella @fig:smp-means, quindi la sua stima è probabilmente più vicina al vero. Il campione più grande le costa più tempo: cinque volte tante domande da fare e risposte da contare.
:::

::: hint exr:smp-three-parts
Trova la somma dei valori di ogni parte. Per il limite, sostituisci ciascuno tra $m_1$, $m_2$ e $m_3$ con il più piccolo di essi, e poi con il più grande, come nella dimostrazione della @prop:smp-parts.
:::

::: solution exr:smp-three-parts
Le somme delle tre parti sono $N_1 \times m_1$, $N_2 \times m_2$ e $N_3 \times m_3$, e la popolazione ha $N_1 + N_2 + N_3$ membri. Quindi la sua media è
$$
m = \frac{N_1 \times m_1 + N_2 \times m_2 + N_3 \times m_3}{N_1 + N_2 + N_3}.
$$
Sia $s$ il più piccolo e $l$ il più grande tra $m_1$, $m_2$ e $m_3$. Ogni $N_i \times m_i$ è almeno $N_i \times s$ e al massimo $N_i \times l$. Sommando, il numeratore della frazione è almeno $(N_1 + N_2 + N_3) \times s$ e al massimo $(N_1 + N_2 + N_3) \times l$. Dividendo per $N_1 + N_2 + N_3$ si ottiene $s \leq m \leq l$.
:::

::: hint exr:smp-estimate-edge
Osserva le differenze $\dfrac{a}{n} \times N - a$ e $(N - n + a) - \dfrac{a}{n} \times N$ dalla dimostrazione della @prop:smp-estimate. Quando un prodotto è uguale a 0?
:::

::: solution exr:smp-estimate-edge
Per il primo caso, $\dfrac{a}{n} \times N - a = \dfrac{a}{n} \times (N - n)$. Questo è 0 quando $a = 0$ oppure $N = n$, e solo allora. Quindi la stima è uguale ad $a$ quando nessun membro del campione ha la caratteristica, oppure quando il campione è l'intera popolazione.

Per il secondo caso, dalla dimostrazione della @prop:smp-estimate, $(N - n + a) - \dfrac{a}{n} \times N = (N - n) \times \left(1 - \dfrac{a}{n}\right)$. Questo è 0 quando $N = n$ oppure $a = n$, e solo allora. Quindi la stima è uguale a $N - n + a$ quando ogni membro del campione ha la caratteristica, oppure quando il campione è l'intera popolazione.
:::

::: hint exr:smp-pairs
Conta i campioni di 2 membri. Poi conta in quanti di essi appare ogni valore, e somma tutte le medie dei campioni.
:::

::: solution exr:smp-pairs
Siano i valori $x_1, \dots, x_N$ con $N \geq 2$. Un campione di 2 membri è una scelta di 2 tra gli $N$ membri, quindi ci sono $N \times (N - 1) \div 2$ campioni. Ogni membro è accoppiato con ciascuno degli altri $N - 1$ membri, quindi appare in $N - 1$ campioni. Il campione con $x_i$ e $x_j$ ha media $(x_i + x_j) \div 2$. Sommando le medie di tutti i campioni, ogni valore appare $N - 1$ volte, quindi la somma delle medie è $(N - 1) \times S \div 2$. Dividendo per il numero di campioni si ottiene
$$
\frac{(N - 1) \times S \div 2}{N \times (N - 1) \div 2} = \frac{S}{N}.
$$
:::
