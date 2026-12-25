---
title: Contare le risposte
source: content/S13-data-and-chance/01-asking-questions/03-ask-frequency.md
source_hash: "e90baa2f"
translator: agent
reviewed_by: ""
---

Kim chiede ai 25 alunni della sua classe: «Qual è il tuo frutto preferito: mela, banana, mango o arancia?». Scrive le risposte nell'ordine in cui le riceve: mango, mela, mango, banana, arancia, mela, e così via. Un elenco di 25 parole è difficile da leggere. Per vedere che cosa piace alla classe, Kim deve contare quante volte compare ogni frutto. Prepara una tabella con il conteggio a trattini, come in S2, con un trattino per ogni risposta, in gruppi di cinque. Poi scrive ogni conteggio come un numero, nella @fig:ask-tally.

::: figure fig:ask-tally {fig=s13-ask-tally width=0.85}
I frutti preferiti di 25 alunni. A sinistra: il conteggio a trattini, con un quinto trattino che attraversa ogni gruppo di quattro. A destra: la tabella delle frequenze degli stessi dati, con il totale nell'ultima riga.
:::

## Frequenza

::: definition def:ask-frequency (Frequenza e tabella delle frequenze) {lean="none: the school names for the number of data values equal to a given value and for the table of these numbers"}
La **frequenza** di un valore è il numero di dati uguali a quel valore. Una **tabella delle frequenze** elenca i valori possibili in una colonna e le loro frequenze nella colonna successiva.
:::

Nei dati di Kim, la frequenza del mango è 9 e quella dell'arancia è 4. Un valore che nessuno ha scelto ha frequenza 0. Una tabella delle frequenze funziona anche per i dati quantitativi, quando i dati hanno solo pochi valori diversi. Per esempio, in una classe i numeri di fratelli e sorelle sono 0, 1, 2, 3 e a volte 4.

Il totale di una tabella delle frequenze è un controllo da non saltare mai.

::: proposition prop:ask-total (Le frequenze hanno per somma il numero dei dati)
Supponiamo che ogni dato sia uguale a esattamente uno dei valori di una tabella delle frequenze. Allora la somma delle frequenze della tabella è il numero dei dati.
:::

::: proof
La frequenza di un valore conta i dati uguali a quel valore. Ogni dato è uguale a esattamente un valore della tabella, quindi viene contato in una sola frequenza. Quindi quando sommiamo tutte le frequenze, contiamo ogni dato una volta sola, e la somma è il numero dei dati.
:::

Se il totale di una tabella non è il numero dei dati, qualche dato è stato contato due volte oppure non è stato contato affatto. Nella tabella di Kim, $7 + 5 + 9 + 4 = 25$, il numero degli alunni, quindi il conteggio torna.

## Parti del tutto

La frequenza ci dice quanti. Spesso vogliamo sapere quale parte del gruppo ha dato una certa risposta. Il mango ha frequenza 9 su 25 alunni, quindi la frazione della classe che preferisce il mango è $\tfrac{9}{25}$. Come [[percent|percentuale]] è $\tfrac{36}{100}$, cioè il 36%. Questo è un [[part-to-whole-ratio|rapporto tra parte e intero]] di S9: la parte è 9 e il tutto è 25.

::: proposition prop:ask-fractions (Le parti formano il tutto)
Supponiamo che ognuno di $n$ dati sia uguale a esattamente un valore di una tabella delle frequenze. Allora le frazioni $\tfrac{f}{n}$, una per ogni frequenza $f$ della tabella, hanno somma 1, e le percentuali hanno per somma il 100%.
:::

::: proof
Tutte le frazioni hanno lo stesso denominatore $n$, quindi la loro somma è la somma delle frequenze divisa per $n$. Per la @prop:ask-total la somma delle frequenze è $n$. Quindi la somma delle frazioni è $\tfrac{n}{n} = 1$. Ogni percentuale è 100 volte la sua frazione, quindi le percentuali hanno somma $100 \times 1 = 100$.
:::

::: example ex:ask-percents (I frutti in percentuale)
Scrivi ogni frequenza della tabella di Kim come percentuale della classe.

Passo 1. Il tutto è 25 alunni. Per trasformare una frazione con denominatore 25 in una frazione con denominatore 100, moltiplica numeratore e denominatore per 4.

Passo 2. Mela: $\tfrac{7}{25} = \tfrac{28}{100} = 28\%$. Banana: $\tfrac{5}{25} = \tfrac{20}{100} = 20\%$. Mango: $\tfrac{9}{25} = 36\%$. Arancia: $\tfrac{4}{25} = 16\%$.

Passo 3. Controlla con la @prop:ask-fractions: $28 + 20 + 36 + 16 = 100$.
:::

Quando il tutto non è un divisore di 100, le percentuali di solito non sono numeri interi. Le arrotondiamo, e allora le percentuali arrotondate possono dare come somma 99% o 101%. Questo piccolo errore dipende dall'arrotondamento, non dal conteggio. Le frazioni stesse sommano sempre esattamente a 1.

::: example ex:ask-rounding (Un controesempio: percentuali arrotondate)
In una classe di 30 alunni, 10 preferiscono il calcio, 10 il basket e 10 il nuoto. Ogni sport ha frazione $\tfrac{10}{30} = \tfrac{1}{3}$, che è circa il 33.3%. Arrotondando ai numeri interi, la tabella mostra 33%, 33% e 33%, con somma 99%. La tabella non è sbagliata. L'arrotondamento ha perso $\tfrac{1}{3}$ di punto percentuale in ogni riga.
:::

::: pitfall pit:ask-overlap (Un alunno in due righe)
Leo chiede: «Quali sport praticate?». Alcuni alunni praticano calcio e nuoto, quindi vengono contati in due righe. La somma delle frequenze è 34, in una classe di 28 alunni. Questo non contraddice la @prop:ask-total, perché la proposizione richiede che ogni dato sia in esattamente una riga. Ma Leo non può dire che $\tfrac{12}{34}$ della classe pratica il calcio. Ogni sport è una domanda separata: 12 alunni su 28 praticano il calcio, cioè la frazione $\tfrac{12}{28} = \tfrac{3}{7}$ della classe.
:::

::: check chk:ask-frequency
1. Le risposte di 12 alunni alla domanda «Quanti animali domestici hai?» sono 0, 2, 1, 0, 1, 1, 3, 0, 1, 2, 1, 0. Costruisci una tabella delle frequenze.
2. Quale frazione dei 12 alunni della domanda 1 non ha animali domestici? Scrivila come percentuale.
3. Una tabella delle frequenze di 40 risposte ha frequenze 12, 9 e 15. Qual è la frequenza del quarto e ultimo valore?
4. Tre frazioni di una tabella sono $\tfrac{1}{4}$, $\tfrac{1}{3}$ e $\tfrac{1}{6}$. C'è un altro valore. Qual è la sua frazione?
:::
