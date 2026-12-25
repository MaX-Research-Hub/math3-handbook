---
title: La media da una tabella delle frequenze
source: content/S13-data-and-chance/03-mean-median-mode/01-mid-mean.md
source_hash: "fd1daa1e"
translator: agent
reviewed_by: ""
---

La squadra di calcio di Leo ha giocato 20 partite quest'anno. Leo ha annotato i gol segnati dalla squadra in ogni partita e ha fatto una tabella delle frequenze. La @fig:mid-table mostra il diagramma a punti e la tabella. Per trovare la media potrebbe scrivere tutti e 20 i numeri e sommarli. Ma la tabella ha già fatto parte del lavoro.

::: figure fig:mid-table {fig=s13-mid-table width=0.9}
I gol in 20 partite. La terza colonna della tabella moltiplica ogni numero di gol per il numero di partite con quel valore. I totali sono 20 partite e 36 gol.
:::

## La regola per una tabella

Ricorda da S8 che la media di $n$ dati è la loro somma divisa per $n$. In una tabella delle frequenze, i valori uguali sono contati insieme. Tre partite sono finite con 0 gol, sei partite con 1 gol, e così via.

::: proposition prop:mid-table (La media da una tabella delle frequenze)
Una tabella delle frequenze ha i valori $v_1, v_2, \ldots, v_k$ con le frequenze $f_1, f_2, \ldots, f_k$. Il numero di dati è $n = f_1 + f_2 + \cdots + f_k$, e la media dei dati è
$$\frac{v_1 \times f_1 + v_2 \times f_2 + \cdots + v_k \times f_k}{n}.$$
:::

::: proof
Ogni dato compare esattamente in una riga della tabella, quindi il numero di dati è la somma delle frequenze. Per sommare tutti i dati, raggruppa quelli uguali. Il valore $v_1$ compare $f_1$ volte, e $f_1$ copie di $v_1$ danno $v_1 \times f_1$. Lo stesso vale per ogni riga. Quindi la somma di tutti i dati è $v_1 \times f_1 + v_2 \times f_2 + \cdots + v_k \times f_k$. La media è questa somma divisa per $n$.
:::

::: example ex:mid-goals (Il numero medio di gol)
Trova il numero medio di gol nella @fig:mid-table.

Passo 1. Moltiplica ogni valore per la sua frequenza: $0 \times 3 = 0$, $1 \times 6 = 6$, $2 \times 5 = 10$, $3 \times 4 = 12$ e $4 \times 2 = 8$.

Passo 2. Somma i prodotti: $0 + 6 + 10 + 12 + 8 = 36$. La squadra ha segnato 36 gol in totale.

Passo 3. Somma le frequenze: $3 + 6 + 5 + 4 + 2 = 20$ partite.

Passo 4. Dividi: $36 \div 20 = 1.8$. La media è 1.8 gol per partita.
:::

Nessuna partita ha avuto 1.8 gol. La media non è per forza uno dei dati, e per i conteggi non è per forza un numero intero. Significa che 36 gol in 20 partite equivalgono a 1.8 gol in ogni partita.

::: example ex:mid-not-table-mean (Un controesempio: la media della prima colonna)
Sam somma i cinque valori della prima colonna e divide per 5: $(0 + 1 + 2 + 3 + 4) \div 5 = 2$. Questa non è la media dei dati. Il calcolo tratta ogni numero di gol come se ci fosse stata una sola partita. Le 6 partite con 1 gol contano sei volte nei dati, ma una sola volta nella somma di Sam.
:::

## Stimare la media da una tabella per classi

Nel Capitolo 2, Leo ha raggruppato le 30 altezze della sua classe in classi di 5 cm. La tabella per classi non dà le altezze esatte. Ma possiamo stimare la media: al posto di ogni valore usiamo il centro della sua classe.

::: example ex:mid-estimate (Stimare l'altezza media)
Le classi da 135 a meno di 175 cm hanno le frequenze 2, 3, 7, 8, 4, 3, 2 e 1.

Passo 1. I centri delle classi sono 137.5, 142.5, 147.5, 152.5, 157.5, 162.5, 167.5 e 172.5.

Passo 2. Moltiplica ogni centro per la sua frequenza e somma: $137.5 \times 2 + 142.5 \times 3 + \cdots + 172.5 \times 1 = 4580$.

Passo 3. Dividi per 30: $4580 \div 30 \approx 152.7$ cm.
:::

La somma delle altezze esatte del Capitolo 2 è 4560, quindi la media vera è $4560 \div 30 = 152$ cm. La stima è vicina. È solo una stima, perché in ogni classe alcune altezze sono sotto il centro e altre sopra.

::: pitfall pit:mid-rows (Dividere per il numero di righe)
Kim somma i prodotti della tabella dei gol e ottiene 36. Poi divide per 5, il numero di righe, e ottiene 7.2 gol per partita. Nessuna partita ha avuto più di 4 gol, quindi 7.2 non può essere giusto. Dividi per il numero di dati, cioè la somma delle frequenze.
:::

::: check chk:mid-mean
1. Una tabella degli animali domestici di 10 alunni dice: 0 animali: 4 alunni, 1 animale: 3, 2 animali: 2, 3 animali: 1. Trova il numero medio di animali.
2. Perché il numero medio di gol può essere 1.8, anche se nessuna partita ha avuto 1.8 gol?
3. La media di una tabella delle frequenze è sempre compresa tra il valore minore e il valore maggiore. Verificalo per i gol.
4. Dieci pacchi hanno masse da 0 a meno di 2 kg (4 pacchi) e da 2 a meno di 4 kg (6 pacchi). Stima la massa media.
:::
