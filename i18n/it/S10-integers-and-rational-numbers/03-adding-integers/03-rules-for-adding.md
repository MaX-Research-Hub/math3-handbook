---
title: Regole per l'addizione
source: content/S10-integers-and-rational-numbers/03-adding-integers/03-rules-for-adding.md
source_hash: "824a0338"
translator: agent
reviewed_by: ""
---

I gettoni e le rette dei numeri funzionano bene per numeri piccoli. Ma quanto vale $-348 + 275$, oppure $-46.8 + (-19.5)$? Nessuno vuole disegnare 348 gettoni. Ci servono regole che funzionino per due numeri qualsiasi. I gettoni ci dicono quali devono essere le regole.

## Due numeri con lo stesso segno

Quando entrambi i numeri sono positivi, sommi come sempre: $3 + 5 = 8$. Quando entrambi i numeri sono negativi, tutti e due gli spostamenti vanno a sinistra. La @fig:iad-same-signs mostra $3 + 5$ e $-3 + (-5)$ come due spostamenti a partire da 0. In entrambi i casi, la grandezza della somma è $3 + 5 = 8$. Cambia solo la direzione.

::: figure fig:iad-same-signs {fig=s10-iad-same-signs width=1}
Due numeri con lo stesso segno. (a) Da 0, gli spostamenti $+3$ e $+5$ terminano in $8$, quindi $3 + 5 = 8$. (b) Da 0, gli spostamenti $-3$ e $-5$ terminano in $-8$, quindi $-3 + (-5) = -8$.
:::

::: proposition prop:iad-same-signs (Somma di due numeri con lo stesso segno)
Per sommare due numeri negativi, somma i loro [[absolute-value-as-distance|valori assoluti]] e metti il segno meno al risultato. Per esempio, $-3 + (-5) = -(3 + 5) = -8$.
:::

::: proof
Pensa ai gettoni. Il numero $-3$ è formato da 3 gettoni negativi e $-5$ da 5 gettoni negativi. Insieme sono $3 + 5 = 8$ gettoni negativi. Non ci sono gettoni positivi, quindi non ci sono [[zero-pair|coppie che si annullano]] da togliere. Otto gettoni negativi valgono $-8$. Lo stesso ragionamento funziona per due numeri negativi qualsiasi: i gettoni dei due gruppi sono tutti dello stesso tipo, e il loro numero è la somma delle due grandezze.
:::

Per le frazioni e i numeri decimali i gettoni sono meno utili, ma gli spostamenti funzionano nello stesso modo. Due spostamenti a sinistra, di grandezza 1.5 e 2.25, ti portano di $1.5 + 2.25 = 3.75$ unità a sinistra. Quindi $-1.5 + (-2.25) = -3.75$.

## Due numeri con segni diversi

Quando i due numeri hanno segni diversi, compaiono coppie che si annullano. La @fig:iad-diff-signs mostra due casi. In $8 + (-3)$ ci sono 3 coppie che si annullano e restano 5 gettoni positivi. In $6 + (-9)$ ci sono 6 coppie che si annullano e restano 3 gettoni negativi.

::: figure fig:iad-diff-signs {fig=s10-iad-diff-signs width=1}
Due numeri con segni diversi. (a) $8 + (-3)$: tre coppie che si annullano e 5 gettoni positivi rimasti, quindi la somma è 5. (b) $6 + (-9)$: sei coppie che si annullano e 3 gettoni negativi rimasti, quindi la somma è $-3$.
:::

::: proposition prop:iad-different-signs (Somma di due numeri con segni diversi)
Per sommare un numero positivo e un numero negativo, sottrai il valore assoluto minore dal valore assoluto maggiore. La somma ha il segno del numero con il valore assoluto maggiore. Se i due valori assoluti sono uguali, la somma è 0.
:::

::: proof
Rappresenta i due numeri con i gettoni, un gruppo di gettoni positivi e un gruppo di gettoni negativi. Ogni gettone del gruppo minore forma una coppia che si annulla con un gettone del gruppo maggiore. Quindi il numero di coppie che si annullano è uguale alla grandezza minore. I gettoni che restano vengono tutti dal gruppo maggiore, quindi sono del suo tipo. Il loro numero è la grandezza maggiore meno la grandezza minore. Se le due grandezze sono uguali, ogni gettone è in una coppia che si annulla e la somma è 0.
:::

::: example ex:iad-rules (Usare le regole)
1. $-7 + 4$: segni diversi. $7 - 4 = 3$ e $-7$ ha il valore assoluto maggiore, quindi la somma è $-3$.
2. $8 + (-3)$: segni diversi. $8 - 3 = 5$ e $8$ ha il valore assoluto maggiore, quindi la somma è $5$.
3. $-348 + 275$: segni diversi. $348 - 275 = 73$ e $-348$ ha il valore assoluto maggiore, quindi la somma è $-73$.
4. $-46.8 + (-19.5)$: stesso segno. $46.8 + 19.5 = 66.3$, quindi la somma è $-66.3$.
5. $\tfrac{2}{3} + (-\tfrac{1}{4})$: segni diversi. $\tfrac{2}{3} - \tfrac{1}{4} = \tfrac{8}{12} - \tfrac{3}{12} = \tfrac{5}{12}$ e $\tfrac{2}{3}$ ha il valore assoluto maggiore, quindi la somma è $\tfrac{5}{12}$.
:::

::: example ex:iad-rules-non (Un controesempio)
Leo scrive $-7 + 4 = -11$. Ha sommato i valori assoluti, come per due numeri con lo stesso segno. Ma $-7$ e $4$ hanno segni diversi, quindi quattro coppie si annullano. Un controllo veloce rivela l'errore: aggiungendo un numero positivo il risultato deve crescere, per la @prop:iad-direction, e $-11$ è minore di $-7$.
:::

## Un metodo per due numeri qualsiasi

Le due regole insieme formano un unico metodo.

::: example ex:iad-method (Somma di due numeri qualsiasi)
Calcola $-15 + 23$.

Passo 1. Guarda i segni. Un numero è negativo e l'altro è positivo, quindi usa la regola per i segni diversi.

Passo 2. Trova i valori assoluti. $\lvert -15 \rvert = 15$ e $\lvert 23 \rvert = 23$.

Passo 3. Sottrai il valore assoluto minore dal maggiore. $23 - 15 = 8$.

Passo 4. Dai al risultato il segno del numero con il valore assoluto maggiore. È $23$, che è positivo. Quindi $-15 + 23 = 8$.

Passo 5. Controlla con uno spostamento. Da $-15$, uno spostamento di 23 unità a destra passa per 0 dopo 15 unità e prosegue per altre 8 unità. Termina in 8.
:::

::: pitfall pit:iad-sign-larger (Il segno del valore assoluto maggiore)
In una somma di due numeri con segni diversi, il segno del risultato è il segno del numero con il valore assoluto maggiore. Non è il segno del primo numero e non è il segno del numero maggiore. In $-15 + 23$, il primo numero è negativo, ma la somma è positiva.
:::

::: check chk:iad-rules-for-adding
1. Calcola $-9 + (-6)$, $-9 + 6$, $9 + (-6)$ e $-6 + 9$.
2. Calcola $-125 + 80$ e $-3.6 + (-4.5)$.
3. Calcola $-\tfrac{3}{4} + \tfrac{1}{2}$.
4. Mai dice: «La somma di due numeri negativi è sempre negativa, e la somma di due numeri positivi è sempre positiva.» Ha ragione? Che cosa puoi dire sulla somma di un numero positivo e un numero negativo?
:::
