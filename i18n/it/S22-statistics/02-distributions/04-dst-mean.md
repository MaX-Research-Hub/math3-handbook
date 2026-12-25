---
title: "La media e il punto di equilibrio"
source: content/S22-statistics/02-distributions/04-dst-mean.md
source_hash: "3fd64391"
translator: agent
reviewed_by: ""
---

In S8 e in S13 abbiamo trovato la media di una lista sommando i valori e dividendo per il loro numero. Ora la scriviamo con il simbolo $\Sigma$ di S20, così possiamo dimostrare proprietà valide per tutte le liste.

## La media con la notazione sigma

::: definition def:dst-mean (Media di una lista)
Sia $x_1, x_2, \ldots, x_n$ una lista di $n$ numeri. La **media di una lista** è
$$ \bar{x} = \frac{1}{n} \sum_{i=1}^{n} x_i . $$
Lo **scarto** del valore $x_i$ dalla media è $x_i - \bar{x}$.
:::

$\bar{x}$ si legge «x soprassegnato». L'indice $i$ percorre gli elementi della lista, quindi $x_i$ è il valore dell'elemento $i$. Uno scarto è positiva per un valore superiore alla media e negativa per un valore inferiore.

::: example ex:dst-small (Una lista piccola)
Per la lista 1, 2, 4, 7, 11 abbiamo $n = 5$ e $\sum_i x_i = 25$, quindi $\bar{x} = 5$. Gli scarti sono $-4, -3, -1, 2$ e $6$. La loro somma è $-8 + 8 = 0$.
:::

La somma degli scarti nell'esempio è 0. Non è un caso.

::: proposition prop:dst-deviations (Gli scarti hanno somma 0)
Per ogni lista $x_1, \ldots, x_n$,
$$ \sum_{i=1}^{n} (x_i - \bar{x}) = 0 . $$ {#eq:dst-deviations}
Inoltre, $\bar{x}$ è l'unico numero $c$ tale che $\sum_{i=1}^{n} (x_i - c) = 0$.
:::

::: proof
Per ogni numero $c$, le regole di S20 per una differenza di somme (@prop:sig-add) e per un termine costante (@prop:sig-constant) danno
$$ \sum_{i=1}^{n} (x_i - c) = \sum_{i=1}^{n} x_i - nc = n\bar{x} - nc = n(\bar{x} - c) . $$
Poiché $n \geq 1$, questa è uguale a 0 esattamente quando $c = \bar{x}$. Entrambe le affermazioni ne seguono.
:::

È il fatto di S8 per cui quanto avanza sopra la media è uguale a quanto manca sotto (@prop:fsh-balance), ora con una dimostrazione valida per ogni lista. La fisica ne dà un'immagine. Disponi pesi uguali su una barra leggera nei punti $x_1, \ldots, x_n$. La barra si equilibra su un fulcro nel punto $c$ esattamente quando gli effetti di rotazione dalle due parti si compensano, cioè quando $\sum_i (x_i - c) = 0$. Quindi la media è il punto di equilibrio, come mostra la @fig:dst-balance.

::: figure fig:dst-balance {fig=s22-dst-balance width=1}
La lista 1, 2, 4, 7, 11 come pesi su una barra. La barra si equilibra nella media 5, perché gli scarti hanno somma 0.
:::

L'immagine spiega anche perché un valore lontano sposta tanto la media. Un peso lontano dal fulcro ha un grande effetto di rotazione, e il fulcro deve spostarsi verso di esso per equilibrare la barra.

## Cambiare le unità

Spesso bisogna convertire i dati in altre unità, oppure aggiungere una quantità fissa a ogni valore. La media segue la trasformazione.

::: proposition prop:dst-linear (La media di a + bx)
Siano $a$ e $b$ due numeri e sia $y_i = a + b x_i$ per $i = 1, \ldots, n$. Allora $\bar{y} = a + b \bar{x}$.
:::

::: proof
Per le regole sulla somma di due somme, sul termine costante e sul fattore comune (@prop:sig-add, @prop:sig-constant, @prop:sig-factor),
$$ \bar{y} = \frac{1}{n} \sum_{i=1}^{n} (a + b x_i) = \frac{1}{n} \Big( na + b \sum_{i=1}^{n} x_i \Big) = a + b \bar{x} . $$
:::

Per esempio, l'attesa media del geyser è di 72.3 minuti, cioè $72.3 \div 60 \approx 1.21$ ore. Se un pulman turistico arriva 10 minuti dopo un'eruzione, la sua attesa media per la successiva è $72.3 - 10 = 62.3$ minuti. Il Capitolo 3 pone la stessa domanda per la dispersione, e la risposta lì è diversa.

## Medie ponderate

Una tabella delle frequenze dà ogni valore con la sua frequenza. In S13 abbiamo trovato la media come somma dei prodotti dei valori per le frequenze, divisa per $n$ (@prop:mid-table). Questo è un caso particolare di un'idea più generale.

::: definition def:dst-weighted (Media ponderata)
Siano $v_1, \ldots, v_k$ dei numeri e $w_1, \ldots, w_k$ dei numeri maggiori o uguali a 0, con somma positiva. La **media ponderata** dei $v_j$ con i pesi $w_j$ è
$$ \frac{\sum_{j=1}^{k} w_j v_j}{\sum_{j=1}^{k} w_j} . $$
:::

Con pesi uguali, la media ponderata è la media ordinaria di $v_1, \ldots, v_k$. Un valore con un peso maggiore attira verso di sé la media ponderata. Non è necessario che la somma dei pesi sia 1. Ma quando lo è, il denominatore è 1 e la media ponderata è $\sum_j w_j v_j$.

::: proposition prop:dst-groups (La media di una lista dalle medie dei suoi gruppi)
Una lista di $n$ elementi è divisa in gruppi $1, \ldots, k$ che non si sovrappongono e contengono insieme tutti gli elementi. Il gruppo $j$ ha $n_j$ elementi e media $\bar{x}_j$. Allora la media dell'intera lista è la media ponderata delle medie dei gruppi con le dimensioni come pesi:
$$ \bar{x} = \frac{\sum_{j=1}^{k} n_j \bar{x}_j}{n} = \sum_{j=1}^{k} \frac{n_j}{n}\, \bar{x}_j . $$
:::

::: proof
La somma dei valori nel gruppo $j$ è $n_j \bar{x}_j$, per la definizione di $\bar{x}_j$. Ogni elemento appartiene a esattamente un gruppo, quindi la somma di tutti gli $n$ valori è $\sum_j n_j \bar{x}_j$, e le dimensioni hanno somma $n$. Basta dividere per $n$.
:::

Quando ogni gruppo contiene solo elementi con lo stesso valore $v_j$, la media del gruppo è $v_j$ e si ottiene la media da una tabella delle frequenze. Con le frequenze relative $p_j = \frac{n_j}{n}$, la formula diventa $\bar{x} = \sum_j p_j v_j$.

::: example ex:dst-geyser-groups (I due gruppi di attese)
Delle 298 attese dopo un'eruzione, 104 avevano media 55.6 minuti e 194 avevano media 81.2 minuti. Per la @prop:dst-groups la media di tutte le 298 è
$$ \frac{104 \cdot 55.6 + 194 \cdot 81.2}{298} \approx 72.3 \text{ minuti}. $$
La media semplice delle due medie di gruppo, $\frac{55.6 + 81.2}{2} = 68.4$, è sbagliata, perché il secondo gruppo è quasi il doppio del primo.
:::

La stessa idea permette di stimare una media da una tabella per classi, quando i singoli valori sono andati perduti. Prendi il centro di ogni classe come valore di tutti i suoi elementi. Per le classi di 10 minuti nell'@ex:dst-geyser-table, i valori centrali sono 45, 55, ..., 105, e la stima è $\frac{16 \cdot 45 + 60 \cdot 55 + \cdots + 1 \cdot 105}{299} = \frac{21735}{299} \approx 72.7$ minuti. La media vera è 72.3. L'errore deriva dai valori che non si trovano al centro delle loro classi.

::: pitfall pit:dst-mean-of-means (Una media di medie)
La media delle medie di gruppo è la media della lista solo quando i gruppi hanno la stessa dimensione. Una scuola con una classe di 10 e una di 30 non può trovare la sua media dei voti come media semplice delle due medie di classe. Pesa ogni media di classe per la dimensione della classe.
:::

::: check chk:dst-mean
1. Trova la media e gli scarti della lista 3, 3, 5, 9, e verifica che gli scarti abbiano somma 0.
2. Una verifica ha un punteggio massimo di 40 e la media dei voti è 26. L'insegnante trasforma ogni voto $x$ nel punteggio $y = 2.5x + 5$. Qual è il punteggio medio?
3. Una classe di 12 studenti ha media dei voti 70 e una classe di 18 ha media dei voti 60. Trova la media dei voti di tutti i 30 studenti.
:::
