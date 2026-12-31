---
title: Che cosa significa contare
source: content/D1-discrete-mathematics/01-counting/01-what-counting-means.md
source_hash: "1e3072c0"
translator: agent
reviewed_by: ""
---

Conta le sedie in una stanza. Indichi una sedia e dici «una», un'altra e dici «due», e continui finché ogni sedia ha ricevuto un numero e nessuna sedia ne ha avuti due. Se l'ultimo numero che dici è 12, la stanza ha 12 sedie. Mentre contavi, hai costruito una corrispondenza tra i numeri da 1 a 12 e le sedie: ogni numero corrisponde a una sedia, e ogni sedia riceve un numero. Nelle parole di F1, Capitolo 5, hai costruito una [[bijective|biiezione]] da $\{1, 2, \dots, 12\}$ all'insieme delle sedie.

Quindi un conteggio è una biiezione con un pezzo iniziale degli interi positivi. Questa è la definizione su cui poggia tutto il volume.

::: definition def:finite-count (La cardinalità di un insieme finito)
Per un intero $n \ge 0$, sia $[n] = \{1, 2, \dots, n\}$, con $[0] = \varnothing$. Un insieme $A$ è [finito]{.idx} con $n$ elementi se esiste una biiezione $f \colon [n] \to A$. Il numero $n$ è la [cardinalità]{.idx} di $A$, scritta $\lvert A \rvert$.
:::

::: lean def:finite-count
:::

La biiezione $f$ è un elenco degli elementi di $A$ senza ripetizioni e senza lacune: $f(1)$ è il primo elemento, $f(2)$ il secondo, e così via. Esistono molti elenchi di $A$, uno per ogni ordine. Tutti hanno la stessa lunghezza. F1, Capitolo 10 dimostra questo: non esiste una biiezione da $[m]$ a $[n]$ quando $m \ne n$. Quindi $\lvert A \rvert$ non dipende dall'ordine in cui conti, come tutti si aspettano da un conteggio, e questo libro prende il fatto da F1.

::: example ex:cnt-range (I numeri da 15 a 40)
Quanti interi $k$ soddisfano $15 \le k \le 40$? L'applicazione $f \colon [26] \to \{15, 16, \dots, 40\}$ con $f(i) = i + 14$ è una biiezione, con inversa $k \mapsto k - 14$. Quindi esistono 26 interi di questo tipo. In generale, gli interi da $a$ a $b$, con $a \le b$, sono $b - a + 1$.
:::

::: example ex:cnt-multiples (Multipli di 7)
Quanti multipli di 7 ci sono tra 100 e 1000? Il più piccolo è $105 = 7 \cdot 15$ e il più grande è $994 = 7 \cdot 142$. I multipli sono $7j$ per $j = 15, 16, \dots, 142$, e l'applicazione $j \mapsto 7j$ è una biiezione da $\{15, \dots, 142\}$ all'insieme dei multipli. Per l'@ex:cnt-range ce ne sono $142 - 15 + 1 = 128$.
:::

Il secondo esempio non ha contato i multipli direttamente. Ha trovato una biiezione con un insieme la cui cardinalità era già nota. Questo passaggio richiede un piccolo fatto, che usiamo molte volte in questo volume.

::: proposition prop:cnt-same-size (Una biiezione preserva la cardinalità)
Sia $A$ un insieme finito e sia $g \colon A \to B$ una biiezione. Allora $B$ è finito e $\lvert B \rvert = \lvert A \rvert$.
:::

::: proof
Sia $n = \lvert A \rvert$ e sia $f \colon [n] \to A$ una biiezione. La composizione $g \circ f \colon [n] \to B$ è una biiezione, poiché la composizione di biiezioni è una biiezione (F1, Capitolo 5). Quindi $B$ è finito con $n$ elementi.
:::

::: lean prop:cnt-same-size
:::

Non tutti gli elenchi sono conteggi. La parola MISSISSIPPI ha 11 lettere, ma l'insieme delle sue lettere è $\{\mathrm{M}, \mathrm{I}, \mathrm{S}, \mathrm{P}\}$, con 4 elementi. Un elenco con ripetizioni non è una biiezione sul proprio insieme dei valori, quindi la sua lunghezza non dice niente di diretto sulla cardinalità di quell'insieme. In questo capitolo teniamo distinte le due nozioni: un insieme non ha ordine né ripetizioni, mentre una parola, nella @sec:functions-subsets-words, ha entrambe le cose.

::: pitfall pit:cnt-fencepost (Uno in più o in meno)
Una staccionata lunga 30 metri con un palo ogni 3 metri ha 11 pali, non 10. I pali si trovano in $0, 3, \dots, 30$, che è $3j$ per $j = 0, 1, \dots, 10$. Lo stesso errore si nasconde in «gli interi da 15 a 40»: la differenza $40 - 15 = 25$ conta gli intervalli tra un intero e l'altro, e gli interi sono uno in più degli intervalli.
:::

::: check chk:cnt-meaning
1. Quanti interi ci sono nell'intervallo $37 \le k \le 213$?
2. Quanti multipli di 6 ci sono in $[500]$?
3. Dai una biiezione da $[50]$ all'insieme dei numeri dispari da 1 a 99, e la sua inversa.
:::
