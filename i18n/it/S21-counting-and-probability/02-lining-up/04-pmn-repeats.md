---
title: "Lettere che si ripetono"
source: content/S21-counting-and-probability/02-lining-up/04-pmn-repeats.md
source_hash: "f8569f5a"
translator: agent
reviewed_by: ""
---

Quante parole diverse puoi formare con tutte e sei le lettere di BANANA? Qui una «parola» è una qualsiasi stringa formata con queste lettere, con o senza significato, come NABANA o AAABNN.

Se le sei lettere fossero tutte diverse, ci sarebbero $6! = 720$ parole. Ma le tre lettere A sono uguali, e lo sono anche le due lettere N. Se scambiamo due lettere A, la parola non cambia. Quindi 720 conta ogni parola molte volte.

## Etichette sulle lettere uguali

Mettiamo delle etichette sulle lettere uguali, così tutte e sei le lettere sono diverse:
$$ B, \ A_1, \ A_2, \ A_3, \ N_1, \ N_2. $$
Queste sei lettere etichettate hanno $6! = 720$ permutazioni. Ora togliamo le etichette da una permutazione, per esempio da $A_2 N_1 A_3 B A_1 N_2$. Il risultato è la parola ANABAN.

Quante permutazioni etichettate danno la stessa parola? Prendi la parola BANANA. Le etichette $1, 2, 3$ si possono mettere sulle sue tre lettere A in $3! = 6$ ordini. Per ciascuno di questi, le etichette $1, 2$ si possono mettere sulle sue due lettere N in $2! = 2$ ordini. Quindi $6 \cdot 2 = 12$ permutazioni etichettate danno BANANA, come mostra la @fig:pmn-banana. Lo stesso ragionamento vale per ogni parola.

::: figure fig:pmn-banana {fig=s21-pmn-banana width=0.7}
Le 12 permutazioni etichettate che danno la parola BANANA quando si tolgono le etichette. Le etichette sulle lettere A seguono $3! = 6$ ordini, e le etichette sulle lettere N seguono $2! = 2$ ordini.
:::

Quindi le 720 permutazioni etichettate si raggruppano in gruppi di 12, un gruppo per ogni parola. Il numero di parole è $\frac{720}{12} = 60$.

::: theorem thm:pmn-repeats (Permutazioni con ripetizione)
Ci sono $n$ oggetti di $r$ tipi: $n_1$ oggetti del primo tipo, $n_2$ del secondo tipo, e così via fino a $n_r$ dell'ultimo tipo, con $n_1 + n_2 + \dots + n_r = n$. Gli oggetti dello stesso tipo sono uguali. Allora il numero di permutazioni diverse degli $n$ oggetti è
$$ \frac{n!}{n_1! \, n_2! \cdots n_r!}. $$
:::

::: proof
Sia $W$ il numero di permutazioni diverse. Mettiamo delle etichette sugli oggetti di ogni tipo, così gli $n$ oggetti diventano tutti diversi. Per il @thm:pmn-orders gli oggetti etichettati hanno $n!$ permutazioni.

Ogni permutazione etichettata dà una permutazione quando si tolgono le etichette. Fissiamo una permutazione senza etichette. Le etichette del primo tipo si possono mettere sui suoi oggetti del primo tipo in $n_1!$ ordini, quelle del secondo tipo in $n_2!$ ordini, e così via. Per il @cor:mpr-steps esattamente $n_1! \, n_2! \cdots n_r!$ permutazioni etichettate danno questa permutazione. Quindi $n! = W \cdot n_1! \, n_2! \cdots n_r!$. Dividiamo per il prodotto dei fattoriali.
:::

Un tipo con un solo oggetto aggiunge il fattore $1! = 1$, quindi non cambia il conteggio. Per BANANA, $\frac{6!}{1! \, 3! \, 2!} = 60$.

::: example ex:pmn-mississippi (MISSISSIPPI)
La parola MISSISSIPPI ha 11 lettere: una M, quattro I, quattro S e due P. Quindi ha
$$ \frac{11!}{1! \, 4! \, 4! \, 2!} = \frac{39\,916\,800}{1 \cdot 24 \cdot 24 \cdot 2} = 34\,650 $$
permutazioni diverse.
:::

::: example ex:pmn-steps (Stringhe di R e U)
Quante stringhe di lunghezza 5 hanno tre lettere R e due lettere U?

Per il @thm:pmn-repeats ce ne sono $\frac{5!}{3! \, 2!} = \frac{120}{6 \cdot 2} = 10$. In ordine alfabetico con R prima di U, sono
$$ RRRUU, \ RRURU, \ RRUUR, \ RURRU, \ RURUR, \ RUURR, \ URRRU, \ URRUR, \ URURR, \ UURRR. $$
Una stringa di questo tipo è determinata quando si conoscono le due posizioni delle lettere U. Il Capitolo 3 conta queste scelte di posizioni, e il Capitolo 4 legge R come un passo a destra e U come un passo in alto.
:::

::: pitfall pit:pmn-divide-wrong (Dividi solo per oggetti uguali)
Sei persone sono sedute in fila e due di loro sono gemelli. Jo divide $6!$ per $2!$ «perché i gemelli si assomigliano». Ma i gemelli sono due persone diverse, e scambiando i gemelli si ottiene una permutazione diversa. Ci sono $6! = 720$ permutazioni. Dividi solo quando lo scambio di due oggetti dà lo stesso risultato.
:::

::: check chk:pmn-repeats
1. Quante permutazioni diverse ha la parola LEVEL?
2. Elenca le permutazioni diverse di $A, A, B, B, B$ e verifica il tuo elenco con il @thm:pmn-repeats.
3. Quante permutazioni diverse ha la parola COFFEE?
4. Quante stringhe di 7 cifre si possono formare con le cifre 1, 1, 1, 2, 2, 3, 3?
:::
