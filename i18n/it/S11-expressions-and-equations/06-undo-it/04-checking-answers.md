---
title: Verificare le risposte
source: content/S11-expressions-and-equations/06-undo-it/04-checking-answers.md
source_hash: "93a61978"
translator: agent
reviewed_by: ""
---

Una soluzione di un'equazione è un numero che rende l'equazione vera. Quindi esiste un modo sicuro per verificare una risposta: [[substitution|sostituiscila]] nell'equazione iniziale e calcola entrambi i membri. Se i due membri hanno lo stesso valore, la risposta è una soluzione. Se sono diversi, la risposta è sbagliata. La @fig:und-check verifica due risposte di $2x + 7 = 19$ su una bilancia. Ora ogni scatola contiene una risposta.

::: figure fig:und-check {fig=s11-und-check width=0.8}
(a) Con 6 in ogni scatola, il piatto sinistro contiene $2 \cdot 6 + 7 = 19$ e la bilancia è in equilibrio. (b) Con 13 in ogni scatola, il piatto sinistro contiene $33$ e la bilancia si inclina.
:::

La risposta 13 deriva da un errore: qualcuno ha aggiunto 7 a 19 invece di sottrarlo, ottenendo $2x = 26$. La verifica individua subito l'errore.

## Scrivi la verifica in due parti

Scrivi il primo membro e il secondo membro come due calcoli separati. Non partire scrivendo un'uguaglianza che non sai ancora se è vera.

::: example ex:und-check (Verifica due risposte)
$x = 6$ è una soluzione di $2x + 7 = 19$? E $x = 13$?

Per $x = 6$: il primo membro è $2 \cdot 6 + 7 = 12 + 7 = 19$. Il secondo membro è $19$. I due membri sono uguali, quindi $6$ è una soluzione.

Per $x = 13$: il primo membro è $2 \cdot 13 + 7 = 26 + 7 = 33$. Il secondo membro è $19$. Poiché $33 \ne 19$, il numero $13$ non è una soluzione.
:::

Una verifica non serve solo a trovare errori. Quando riesce, sai che il numero è una soluzione, qualunque metodo l'abbia trovato. Ogni passo del metodo della bilancia conserva l'[[solution-set|insieme delle soluzioni]], quindi il metodo trova tutte le soluzioni. La verifica conferma che hai eseguito i passi senza errori.

::: example ex:und-check-fraction (Verifica una frazione)
Verifica che $x = \frac{3}{2}$ risolva $4x + 1 = 7$. Il primo membro è $4 \cdot \frac{3}{2} + 1 = 6 + 1 = 7$. Il secondo membro è $7$. Quindi $\frac{3}{2}$ è una soluzione.
:::

## Prova, verifica e correggi in proporzione

La verifica permette anche di risolvere alcune equazioni per tentativi. Gli scribi egizi usavano questo metodo oltre 3500 anni fa. Il Problema 24 del papiro di Rhind chiede una quantità che, insieme al suo quarto, dia 15 (vedi le Note). Con i nostri simboli il problema è $x + \frac{x}{4} = 15$.

::: example ex:und-false-position (Prova e correggi in proporzione)
Risolvi $x + \frac{x}{4} = 15$ per tentativi.

1. Prova con un numero facile da dividere per 4: prova con $4$.
2. Verifica: $4 + \frac{4}{4} = 4 + 1 = 5$. Vogliamo $15$, che è $3$ volte $5$.
3. Moltiplica la risposta per $3$: $x = 3 \cdot 4 = 12$.
4. Verifica nell'equazione iniziale: $12 + \frac{12}{4} = 12 + 3 = 15$.

Il metodo funziona perché ogni termine di $x + \frac{x}{4}$ è un numero moltiplicato per $x$. Se moltiplichi $x$ per 3, tutto il primo membro viene moltiplicato per 3. Questo metodo si chiama falsa posizione, perché il primo tentativo è sbagliato apposta.
:::

La falsa posizione richiede un primo membro in cui ogni termine sia un numero moltiplicato per $x$. Per $2x + 7 = 19$ non funziona: $x = 1$ dà $9$, ma $x = 2$ dà $11$, non $18$. Il termine $7$ non raddoppia.

::: pitfall pit:und-check-last (Verificare solo nell'ultima riga)
Alcuni studenti verificano la risposta nell'ultima riga del loro lavoro. Se l'errore è stato fatto prima di quella riga, la verifica riesce ma l'errore resta. Nell'esempio sopra, $2x = 26$ dà $x = 13$, e $2 \cdot 13 = 26$ è vero. Solo l'equazione iniziale mostra che $13$ è sbagliato. Verifica sempre nell'equazione iniziale.
:::

::: example ex:und-check-nonexample (Un caso diverso: una verifica che non dimostra nulla)
Uno studente verifica $x = 13$ in $2x + 7 = 19$ e scrive $2 \cdot 13 + 7 = 19$, poi $33 = 19$, e si ferma. La prima riga è falsa, quindi questa non è una verifica. Scrivi i due membri separatamente, come nell'esempio sopra, e confronta i loro valori.
:::

::: check chk:und-check
1. $x = 4$ è una soluzione di $5x - 6 = 14$? E $x = 2$?
2. Uno studente risolve $3x - 4 = 11$ e ottiene $x = \frac{7}{3}$. Verifica la risposta e trova l'errore.
3. Risolvi $x + \frac{x}{2} = 12$ con la falsa posizione. Parti dal tentativo $2$.
:::
