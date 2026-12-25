---
title: La sintesi a cinque numeri
source: content/S13-data-and-chance/05-box-plots/01-box-five.md
source_hash: "916a5ccf"
translator: agent
reviewed_by: ""
---

Nel Capitolo 4 abbiamo trovato cinque numeri per i tempi dei compiti: il valore minimo, il quartile inferiore, la mediana, il quartile superiore e il valore massimo. Questi cinque numeri descrivono i dati in forma breve. Dicono dove iniziano e dove finiscono i dati, dov'è il centro e dove si trova la metà centrale.

## Cinque numeri per qualsiasi insieme di dati

::: definition def:box-five (Sintesi a cinque numeri) {lean="none: the school name for the list of the least value, the two quartiles, the median and the greatest value of data"}
La **sintesi a cinque numeri** di dati quantitativi è l'elenco di cinque numeri: il valore minimo, il quartile inferiore $Q_1$, la [[data-median|mediana]], il quartile superiore $Q_3$ e il valore massimo.
:::

Come abbiamo dimostrato nel Capitolo 4, i cinque numeri sono sempre in ordine, dal più piccolo al più grande. Da questi numeri si possono leggere due indici di dispersione: il [[data-range|campo di variazione]] è l'ultimo numero meno il primo, e lo [[interquartile-range|scarto interquartile]] è il quarto numero meno il secondo.

::: example ex:box-books (I libri di 11 alunni)
Undici alunni dicono quanti libri hanno letto l'anno scorso: 12, 5, 21, 8, 2, 10, 7, 12, 4, 15, 5. Trova la sintesi a cinque numeri.

Passo 1. Metti i valori in ordine: 2, 4, 5, 5, 7, 8, 10, 12, 12, 15, 21.

Passo 2. Ci sono 11 valori, quindi la mediana è il sesto valore, 8.

Passo 3. La metà inferiore è formata dai primi cinque valori, 2, 4, 5, 5, 7. La sua mediana è 5, quindi $Q_1 = 5$.

Passo 4. La metà superiore è formata dagli ultimi cinque valori, 10, 12, 12, 15, 21. La sua mediana è 12, quindi $Q_3 = 12$.

Passo 5. Il valore minimo è 2 e il massimo è 21. La sintesi a cinque numeri è 2, 5, 8, 12, 21.

Il campo di variazione è $21 - 2 = 19$ libri, e lo scarto interquartile è $12 - 5 = 7$ libri.
:::

::: example ex:box-not-five (Un controesempio: la media al centro)
Leo scrive 2, 5, 9.2, 12, 21 per i libri. La somma dei valori è 101, e $101 \div 11$ è circa 9.2, quindi il suo numero centrale è la media. Questo elenco non è la sintesi a cinque numeri. Al centro deve esserci la mediana, 8. La sintesi a cinque numeri usa solo i posti dei valori in ordine, quindi la media non c'entra.
:::

## Un cambio di unità

Spesso i dati sono misurati in un'unità e poi scritti in un'altra: minuti in secondi, oppure metri in centimetri. Allora ogni valore viene moltiplicato per lo stesso numero. A volte lo stesso numero viene aggiunto a ogni valore, come con un bonus di 3 punti. I cinque numeri cambiano allo stesso modo.

::: proposition prop:box-scale (I cinque numeri seguono un cambio di unità)
Sia $k$ un numero e $c > 0$. Se aggiungiamo $k$ a ogni valore dei dati, ogni numero della sintesi a cinque numeri aumenta di $k$. Se moltiplichiamo ogni valore per $c$, ogni numero della sintesi a cinque numeri viene moltiplicato per $c$.
:::

::: proof
Aggiungere $k$ mantiene i valori nello stesso ordine, e lo stesso fa moltiplicare per $c > 0$. Quindi il valore minimo, il valore massimo e le due metà sono formati dagli stessi posti di prima. Ciascuno dei cinque numeri è il valore di un certo posto, oppure la media dei valori di due posti. Un valore $x$ diventa $x + k$, e la media di due valori $a$ e $b$ diventa $\dfrac{(a + k) + (b + k)}{2} = \dfrac{a + b}{2} + k$. Allo stesso modo, il valore $x$ diventa $c \times x$, e la media di $a$ e $b$ diventa $\dfrac{c \times a + c \times b}{2} = c \times \dfrac{a + b}{2}$.
:::

Per esempio, sette nuotatori impiegano 2, 3, 3, 4, 5, 6 e 8 minuti per una lunga nuotata. La sintesi a cinque numeri è 2, 3, 4, 6, 8 minuti. In secondi ogni valore viene moltiplicato per 60, quindi la sintesi a cinque numeri è 120, 180, 240, 360, 480 secondi. Non dobbiamo trovare di nuovo i quartili.

::: pitfall pit:box-unsorted (Cinque numeri da dati non ordinati)
Kim prende il terzo, il sesto e il nono valore dei libri così come sono stati scritti: 21, 10 e 4. Questi non sono i quartili e la mediana. I posti contano solo per i dati in ordine. Metti sempre prima i valori in ordine, e controlla che anche i cinque numeri che trovi siano in ordine.
:::

::: check chk:box-five
1. Trova la sintesi a cinque numeri di 9, 3, 7, 1, 12, 5, 8.
2. Trova la sintesi a cinque numeri di 4, 6, 6, 7, 9, 10, 11, 15.
3. Alcune lunghezze hanno sintesi a cinque numeri 12, 15, 18, 22, 30 cm. Scrivi la sintesi a cinque numeri in millimetri.
4. Alcuni dati hanno sintesi a cinque numeri 3, 8, 11, 14, 20. Trova il campo di variazione e lo scarto interquartile.
:::
