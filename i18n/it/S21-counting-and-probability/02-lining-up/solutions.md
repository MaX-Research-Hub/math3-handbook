---
title: Soluzioni
source: content/S21-counting-and-probability/02-lining-up/solutions.md
source_hash: "f41992d3"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:pmn-orders
1. 123, 132, 213, 231, 312, 321.
2. $6! = 720$.
3. Le altre 5 lettere riempiono le prime 5 posizioni in qualsiasi ordine, quindi $5! = 120$ permutazioni terminano con T.
4. Ci sono $4^4 = 256$ stringhe e $4! = 24$ permutazioni, quindi $256 - 24 = 232$ stringhe non sono permutazioni.
:::

::: answer chk:pmn-factorial
1. $7! = 5040$ e $\frac{8!}{6!} = 8 \cdot 7 = 56$.
2. $\frac{(n + 2)!}{n!} = (n + 2)(n + 1)$.
3. Kim ha 2 opzioni, i due estremi. Per ciascuna, le altre 6 persone riempiono le altre 6 sedie in $6! = 720$ ordini. Quindi ci sono $2 \cdot 720 = 1440$ ordini.
4. La regola $n! = n \cdot (n - 1)!$ per $n = 1$ richiede $0! = 1$. Inoltre, un insieme senza oggetti ha esattamente una permutazione, l'elenco vuoto.
:::

::: answer chk:pmn-some
1. $5 \cdot 4 = 20$.
2. $10 \cdot 9 = 90$, e $10! = 3\,628\,800$.
3. $26 \cdot 25 \cdot 24 = 15\,600$.
4. Il punto (a) usa le disposizioni, perché l'ordine delle cifre conta: ci sono $10 \cdot 9 \cdot 8 \cdot 7 = 5040$ codici. Il punto (b) no, perché una squadra non ha ordine.
:::

::: answer chk:pmn-repeats
1. LEVEL ha due L, due E e una V, quindi $\frac{5!}{2! \, 2! \, 1!} = 30$.
2. AABBB, ABABB, ABBAB, ABBBA, BAABB, BABAB, BABBA, BBAAB, BBABA, BBBAA. Ce ne sono 10, e $\frac{5!}{2! \, 3!} = 10$.
3. COFFEE ha una C, una O, due F e due E, quindi $\frac{6!}{2! \, 2!} = 180$.
4. $\frac{7!}{3! \, 2! \, 2!} = \frac{5040}{24} = 210$.
:::

::: answer chk:pmn-circle
1. $5! = 120$.
2. Unisci Anna e Ben in un unico blocco. Il blocco e le altre 3 persone sono 4 unità, e si siedono attorno al tavolo in $3! = 6$ ordini. All'interno del blocco ci sono 2 ordini. Quindi ci sono 12 sistemazioni.
3. Ci sono $5! = 120$ ordini attorno alla collana, e ogni collana compare due volte, quindi ci sono 60 collane.
4. Con i posti numerati, una rotazione sposta ogni persona su un posto con un altro numero, quindi la sistemazione cambia. Il posto 1 ha $n$ opzioni, il posto 2 ne ha $n - 1$, e così via: in tutto $n!$.
:::

## Esercizi

::: solution exr:pmn-compute
$6! = 720$. $\frac{9!}{7!} = 9 \cdot 8 = 72$. $\frac{12!}{10! \, 2!} = \frac{12 \cdot 11}{2} = 66$.
:::

::: solution exr:pmn-line
$8! = 40\,320$ ordini. Se il bambino più alto sta per primo, gli altri 7 bambini stanno in $7! = 5040$ ordini.
:::

::: solution exr:pmn-podium
$12 \cdot 11 \cdot 10 = 1320$.
:::

::: solution exr:pmn-triangle
Le 8 lettere di TRIANGLE sono tutte diverse, quindi ci sono $8! = 40\,320$ permutazioni. Di queste, $7! = 5040$ iniziano con T.
:::

::: solution exr:pmn-statistics
STATISTICS ha 10 lettere: tre S, tre T, due I, una A e una C. Quindi ci sono $\frac{10!}{3! \, 3! \, 2!} = \frac{3\,628\,800}{72} = 50\,400$ permutazioni.
:::

::: solution exr:pmn-round
Per il @thm:pmn-circle ci sono $7! = 5040$ sistemazioni.
:::

::: solution exr:pmn-shelf
Unisci i tre libri di matematica in un unico blocco. Il blocco e gli altri 4 libri sono 5 unità, con $5! = 120$ ordini. All'interno del blocco i tre libri hanno $3! = 6$ ordini. Quindi ci sono $120 \cdot 6 = 720$ ordini.
:::

::: solution exr:pmn-apart
I 5 ragazzi si mettono in fila in $5! = 120$ ordini. Così si formano 6 spazi: uno prima del primo ragazzo, quattro tra i ragazzi e uno dopo l'ultimo ragazzo. Ogni ragazza sta in uno spazio diverso. La prima ragazza ha 6 spazi, la seconda 5 e la terza 4, quindi le ragazze hanno $6 \cdot 5 \cdot 4 = 120$ opzioni. In tutto ci sono $120 \cdot 120 = 14\,400$ ordini.
:::

::: solution exr:pmn-even
Ci sono $7 \cdot 6 \cdot 5 \cdot 4 = 840$ numeri. Un numero è pari quando la sua ultima cifra è 2, 4 o 6. Parti dall'ultima cifra: 3 opzioni. Poi per le altre tre posizioni ci sono $6 \cdot 5 \cdot 4 = 120$ disposizioni di 3 delle 6 cifre rimaste. Quindi $3 \cdot 120 = 360$ numeri sono pari.
:::

::: solution exr:pmn-solve
$\frac{n!}{(n - 2)!} = n(n - 1)$. Vogliamo $n(n - 1) = 56 = 8 \cdot 7$, quindi $n = 8$. Per $n < 8$ il prodotto è minore di 56 e per $n > 8$ è maggiore, quindi $n = 8$ è l'unica soluzione.
:::

::: solution exr:pmn-alternate
Ruota ogni sistemazione in modo che un uomo, Tom, sia nel posto in alto. Allora i posti degli uomini e quelli delle donne sono fissati. Gli altri 3 uomini occupano gli altri 3 posti per gli uomini in $3! = 6$ ordini, e le 4 donne occupano i 4 posti per le donne in $4! = 24$ ordini. Quindi ci sono $6 \cdot 24 = 144$ sistemazioni.
:::

::: solution exr:pmn-rank
Le permutazioni che iniziano con 1 o con 2 vengono per prime: sono $2 \cdot 4! = 48$. Poi vengono le permutazioni che iniziano con 31. Tra queste, 31245 e 31254 vengono per prime, poi 31425 e 31452, e infine 31524. Quindi 31524 è al posto $48 + 2 + 2 + 1 = 53$.
:::

::: hint exr:pmn-zeros
Conta i fattori 5 nei numeri da 1 a 20. Ci sono più fattori 2 che fattori 5. Per $100!$, ricorda che 25, 50, 75 e 100 danno ciascuno due fattori 5.
:::

::: solution exr:pmn-zeros
Il numero di zeri in coda a $n!$ è il numero di fattori 10. Ogni fattore 10 richiede un fattore 2 e un fattore 5, e $n!$ ha più fattori 2 che fattori 5. Quindi contiamo i fattori 5.

Da 1 a 20, i numeri 5, 10, 15 e 20 hanno ciascuno un fattore 5. Quindi $20!$ termina con 4 zeri. Infatti $20! = 2\,432\,902\,008\,176\,640\,000$.

Da 1 a 100, ci sono 20 multipli di 5, e i 4 multipli di 25 danno ciascuno un fattore 5 in più. Quindi $100!$ termina con $20 + 4 = 24$ zeri.
:::

::: hint exr:pmn-telescope
Dimostra che $k \cdot k! = (k + 1)! - k!$. Poi scrivi ogni termine della somma in questa forma.
:::

::: solution exr:pmn-telescope
Per ogni $k \ge 1$, $(k + 1)! - k! = (k + 1) \cdot k! - k! = k \cdot k!$. Quindi
$$ 1 \cdot 1! + 2 \cdot 2! + \dots + n \cdot n! = (2! - 1!) + (3! - 2!) + \dots + \bigl((n + 1)! - n!\bigr). $$
Ogni fattoriale da $2!$ a $n!$ compare una volta con $+$ e una volta con $-$, quindi la somma è $(n + 1)! - 1! = (n + 1)! - 1$. Anche una dimostrazione per induzione su $n$ funziona.
:::

::: hint exr:pmn-left
Scambia le lettere $A$ e $B$ in una permutazione. Che cosa succede alla domanda «$A$ è a sinistra di $B$»?
:::

::: solution exr:pmn-left
Metti le 120 permutazioni a coppie: ogni permutazione e la permutazione con $A$ e $B$ scambiate. In ogni coppia, esattamente una permutazione ha $A$ a sinistra di $B$. Quindi la risposta è $\frac{120}{2} = 60$.
:::

::: hint exr:pmn-consecutive
Scrivi il prodotto come quoziente di fattoriali. Poi dividi per $k!$ e cerca nella @sec:pmn-repeats un conteggio di parole che dia lo stesso risultato.
:::

::: solution exr:pmn-consecutive
Per il @thm:pmn-some, $n (n - 1) \cdots (n - k + 1) = \frac{n!}{(n - k)!}$. Quindi
$$ \frac{n (n - 1) \cdots (n - k + 1)}{k!} = \frac{n!}{k! \, (n - k)!}. $$
Per il @thm:pmn-repeats, il secondo membro è il numero di permutazioni diverse di $k$ lettere A e $n - k$ lettere B. Questo conteggio è un numero intero, quindi $k!$ divide il prodotto.
:::
