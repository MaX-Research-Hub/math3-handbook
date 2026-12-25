---
title: Esercizi
source: content/S13-data-and-chance/06-samples/exercises.md
source_hash: "b776601a"
translator: agent
reviewed_by: ""
---

::: exercise exr:smp-name {level=1}
Indica la popolazione e il campione.

1. Un medico analizza il sangue di 20 dei 500 pazienti di una clinica.
2. Un negozio chiede a 100 dei suoi clienti un parere sugli orari di apertura.
3. Un'insegnante legge 5 dei 32 racconti di una classe per giudicare come scrivono gli alunni.
:::

::: exercise exr:smp-census {level=1}
Useresti un censimento o un campione? Spiega perché.

1. Le altezze dei 28 alunni della tua classe.
2. Quanto durano le batterie prodotte da una fabbrica.
3. Il cibo preferito delle persone di un paese con 90 milioni di abitanti.
:::

::: exercise exr:smp-scale {level=1}
In un campione casuale di 60 tra i 900 alunni di una scuola, 14 hanno un gatto. Stima il numero di alunni della scuola che hanno un gatto.
:::

::: exercise exr:smp-bounds {level=1}
Per la scuola dell'@exr:smp-scale, che cosa puoi dire con certezza sul numero di alunni che hanno un gatto?
:::

::: exercise exr:smp-which-biased {level=1}
Una scuola vuole conoscere lo sport preferito dai suoi alunni. Quali modi di scegliere danno un campione distorto?

1. Chiedi ai membri del club di calcio.
2. Estrai 20 numeri da una scatola con una carta per ogni alunno.
3. Chiedi agli alunni in piscina dopo la scuola.
:::

::: exercise exr:smp-digits-two {level=1}
Usa la @fig:smp-digits, dall'inizio della seconda riga, per scegliere 4 tra i 600 alunni.
:::

::: exercise exr:smp-mean-est {level=1}
Gli 8 alunni di un campione casuale impiegano 12, 5, 20, 8, 15, 10, 25 e 9 minuti per arrivare a scuola. Stima il tempo medio di tutti gli alunni della scuola.
:::

::: exercise exr:smp-parts-mean {level=2}
In una scuola, i 240 alunni di prima e di seconda hanno un'altezza media di 145 cm, e i 160 alunni di terza hanno un'altezza media di 158 cm. Trova l'altezza media di tutti i 400 alunni. Verifica che sia compresa tra 145 e 158.
:::

::: exercise exr:smp-direction {level=2}
Ogni campione è distorto. La sua risposta è probabilmente troppo alta o troppo bassa?

1. Per scoprire quante ore a settimana gli abitanti di una città fanno sport, Ben fa domande alle persone in una palestra.
2. Per scoprire quante ore a settimana lavorano gli adulti, per un'indagine si telefona a casa delle persone alle 11 di un giorno feriale.
3. Per scoprire se agli alunni piace il pranzo della mensa, Kim lo chiede a chi ci mangia ogni giorno.
:::

::: exercise exr:smp-website {level=2}
Un sito di notizie chiede ai suoi lettori: «La nostra città dovrebbe costruire una nuova piscina?» Dei 1000 lettori che votano, 900 votano sì. Possiamo dire che circa il 90% delle persone della città vuole la piscina? Spiega.
:::

::: exercise exr:smp-plan {level=2}
Una scuola ha 450 alunni. Spiega, passo per passo, come scegliere un campione casuale di 30 alunni con una tabella di cifre casuali.
:::

::: exercise exr:smp-two-estimates {level=2}
Da una scuola di 1000 alunni si prendono due campioni casuali di 50 alunni. Nel primo i mancini sono 8, nel secondo sono 13. Trova la stima di ogni campione. Uno dei campioni è sbagliato? Trova una stima che usi entrambi i campioni.
:::

::: exercise exr:smp-narrow-small {level=2}
La popolazione è 4, 6, 7, 10, 13. Trova $L_n$ e $H_n$ della @prop:smp-narrow per $n = 1, 2, 3, 4, 5$ e verifica che gli intervalli diventino sempre più stretti.
:::

::: exercise exr:smp-all-pairs {level=2}
La popolazione è 2, 4, 6, 8.

1. Elenca tutti i campioni di 2 elementi e le loro medie. Calcola la media di queste medie.
2. Elenca tutti i campioni di 3 elementi e le loro medie.
3. Quali medie variano meno, quelle dei campioni di 2 o quelle dei campioni di 3?
:::

::: exercise exr:smp-station {level=2}
Leo chiede a 200 persone in una stazione ferroviaria come vanno al lavoro, e 150 rispondono in treno. Leo stima che $\tfrac{150}{200}$ dei 20000 lavoratori della città, cioè circa 15000 persone, vadano al lavoro in treno. Che cosa c'è di sbagliato nella sua stima? È probabilmente troppo alta o troppo bassa?
:::

::: exercise exr:smp-median {level=2}
Un campione casuale di 9 alunni ha letto 0, 20, 30, 45, 60, 60, 90, 120 e 240 minuti la settimana scorsa. Calcola la media e la mediana del campione. Quale delle due risente meno del valore 240?
:::

::: exercise exr:smp-size {level=2}
Kim può chiedere a 10 oppure a 50 alunni, scelti a caso da un elenco. Quale dovrebbe scegliere e perché? Che cosa le costa il campione più grande?
:::

::: exercise exr:smp-three-parts {level=3}
Una popolazione è formata da tre parti, con $N_1$, $N_2$ e $N_3$ membri e con medie $m_1$, $m_2$ e $m_3$. Trova la media della popolazione e dimostra che è compresa tra il minimo e il massimo di $m_1$, $m_2$ e $m_3$.
:::

::: exercise exr:smp-estimate-edge {level=3}
Nella @prop:smp-estimate, quando la stima $\dfrac{a}{n} \times N$ è uguale al limite inferiore $a$? Quando è uguale al limite superiore $N - n + a$? Dimostra le tue risposte.
:::

::: exercise exr:smp-pairs {level=3}
Una popolazione ha $N$ valori con somma $S$. Dimostra che la media delle medie di tutti i campioni di 2 elementi è la media della popolazione, $\dfrac{S}{N}$.
:::

## Parliamone

- Le persone non sempre rispondono sinceramente a un'indagine, per esempio sul tempo dedicato ai compiti. È una forma di distorsione? Come può un'indagine rendere facile rispondere sinceramente?
- Insegna a un amico come scegliere un campione casuale di 5 alunni della tua classe con le carte, e poi con una tabella di cifre casuali.
- Un programma televisivo dice: «L'80% dei nostri spettatori che ha telefonato è d'accordo». Che domande faresti prima di credere che l'80% del paese sia d'accordo?
- Piccolo progetto: stima il numero medio di lettere nelle parole di un libro. Prendi un campione casuale di 5 parole e poi di 20 parole, scegliendo pagine e righe con cifre casuali. Confronta le due stime con quelle dei tuoi compagni.
