---
title: Regole a passi uguali
source: content/S14-linear-functions/01-rules-tables-graphs/02-fn-steps.md
source_hash: "703a789a"
translator: agent
reviewed_by: ""
---

In S11 abbiamo disposto dei fiammiferi in una fila di quadrati. Un quadrato richiedeva 4 fiammiferi e ogni nuovo quadrato ne richiedeva 3 in più. Il numero di fiammiferi per $x$ quadrati è $3x + 1$. La @fig:fn-steps mostra la sua [[table-of-values|tabella dei valori]] da $x = 0$ a 5. Quando il valore in ingresso aumenta di 1, il valore in uscita aumenta di 3. Il passo del valore in uscita è lo stesso ovunque nella tabella.

::: figure fig:fn-steps {fig=s14-fn-steps width=0.75}
La tabella di $y = 3x + 1$. Ogni passo di $+1$ nella riga superiore corrisponde a un passo di $+3$ nella riga inferiore.
:::

Il noleggio di biciclette ha la stessa proprietà con passo 4: ogni ora in più costa 4 in più. La candela ce l'ha con passo $-2$: ogni ora consuma 2 cm. L'area di un quadrato non ce l'ha. Le aree dei quadrati con lati 0, 1, 2, 3 e 4 sono 0, 1, 4, 9 e 16, e i passi sono 1, 3, 5 e 7. Crescono.

## Funzioni lineari

Le regole a passi uguali sono l'argomento principale di questo libro. Le loro formule sono le [[linear-expression|espressioni lineari]] di S11.

::: definition def:fn-linear (Funzione lineare) {lean="none: the school name for a rule x to m times x plus b; in Mathlib such a map of the real line is an affine map, fixed by the two numbers m and b"}
Siano $m$ e $b$ due numeri fissati. La regola che dà il valore in uscita $y = mx + b$ per il valore in ingresso $x$ è una **funzione lineare**. Il numero $m$ moltiplica il valore in ingresso e il numero $b$ viene aggiunto alla fine.
:::

I numeri $m$ e $b$ possono essere qualsiasi: positivo, negativo, 0, frazioni o decimali. Ecco alcune funzioni lineari che abbiamo incontrato.

1. Il noleggio di biciclette $c = 4h + 6$: qui $m = 4$ e $b = 6$.
2. I fiammiferi $y = 3x + 1$: qui $m = 3$ e $b = 1$.
3. La candela $y = 20 - 2t$. La scriviamo come $y = -2t + 20$, quindi $m = -2$ e $b = 20$.
4. Una [[proportional-relationship|relazione proporzionale]] $y = kx$ di S9, come il prezzo di $x$ kg di mele a 3 al chilogrammo. Qui $m = k$ e $b = 0$.
5. Un prezzo fisso: un biglietto del cinema costa 9 per ogni età da 12 a 60. La regola è $y = 9$, quindi $m = 0$ e $b = 9$.

Le lettere $m$ e $b$ sono i nomi usuali in molti paesi. In Italia si scrive spesso $y = mx + q$. Altri libri scrivono $y = ax + b$ oppure $y = mx + c$. Il nome non conta. Quello che conta è il ruolo: un numero moltiplica il valore in ingresso e un altro numero viene aggiunto.

## Perché i passi sono uguali

La proposizione seguente spiega i passi uguali in ogni funzione lineare. Dice anche cosa succede quando il valore in ingresso cresce di un passo diverso da 1.

::: proposition prop:fn-equal-steps (Passi uguali di una funzione lineare)
Sia $y = mx + b$ una funzione lineare. Quando il valore in ingresso passa da $x$ a $x + h$, il valore in uscita cresce di $m \times h$. In particolare, quando il valore in ingresso cresce di 1, il valore in uscita cresce di $m$.
:::

::: proof
Per il valore in ingresso $x$ il valore in uscita è $mx + b$. Per il valore in ingresso $x + h$ il valore in uscita è $m(x + h) + b$. Per la proprietà distributiva questo è $mx + mh + b$. La variazione del valore in uscita è la differenza tra i due valori in uscita: $(mx + mh + b) - (mx + b) = mh$. La variazione non dipende da $x$. È $m \times h$ ovunque nella tabella. Per $h = 1$ la variazione è $m$.
:::

Quindi in una funzione lineare il valore in uscita cambia a un [[rate|tasso]] costante: $m$ per ogni unità del valore in ingresso. Per il noleggio di biciclette il tasso è 4 per ogni ora. Per la candela è $-2$ cm per ogni ora, una perdita di 2 cm. Nel Capitolo 2 questo tasso avrà un nome suo: la pendenza.

::: example ex:fn-steps (Passi di dimensioni diverse)
Per $y = 5x - 2$ abbiamo $m = 5$.

1. Da $x = 3$ a $x = 4$ il valore in uscita cresce di 5: da 13 a 18.
2. Da $x = 3$ a $x = 7$ il valore in ingresso cresce di 4, quindi il valore in uscita cresce di $5 \times 4 = 20$: da 13 a 33.
3. Da $x = 3$ a $x = 1$ il valore in ingresso cambia di $-2$, quindi il valore in uscita cambia di $5 \times (-2) = -10$: da 13 a 3.
4. Da $x = 0$ a $x = \tfrac{1}{2}$ il valore in uscita cresce di $5 \times \tfrac{1}{2} = \tfrac{5}{2}$: da $-2$ a $\tfrac{1}{2}$.
:::

## Da una tabella a una formula

La proposizione funziona anche al contrario. Se una tabella ha passi uguali, possiamo trovare una funzione lineare che la genera.

::: proposition prop:fn-step-test (Una tabella con passi uguali)
Supponi che una tabella abbia i valori in ingresso $0, 1, 2, 3, \dots$, che il suo valore in uscita per il valore in ingresso 0 sia $b$ e che ogni valore in uscita sia $m$ in più rispetto al precedente. Allora ogni valore in uscita è $mx + b$ per il rispettivo valore in ingresso $x$, quindi la funzione lineare $y = mx + b$ genera la tabella.
:::

::: proof
Il valore in uscita per 0 è $b = m \times 0 + b$. Per passare dal valore in ingresso 0 al valore in ingresso $x$ compiamo $x$ passi di 1. Ogni passo aggiunge $m$ al valore in uscita, quindi $x$ passi aggiungono $m \times x$. Quindi il valore in uscita per $x$ è $b + mx$, cioè $mx + b$.
:::

Il numero $b$ è il valore in uscita per il valore in ingresso 0, il valore iniziale. Il numero $m$ è il passo del valore in uscita per ogni passo di 1 nel valore in ingresso. Quindi possiamo leggere entrambi i numeri dalla tabella.

::: example ex:fn-method-formula (Trovare la formula di una tabella)
Trova una formula per questa tabella.

| $x$ | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| $y$ | 7 | 4 | 1 | $-2$ | $-5$ |

Passo 1. Trova i passi del valore in uscita: $4 - 7 = -3$, $1 - 4 = -3$, $-2 - 1 = -3$ e $-5 - (-2) = -3$. Tutti i passi sono $-3$, quindi $m = -3$.

Passo 2. Leggi il valore in uscita per il valore in ingresso 0: $b = 7$.

Passo 3. Scrivi la formula: $y = -3x + 7$.

Passo 4. Controlla un'altra colonna. Per $x = 4$, $-3 \times 4 + 7 = -12 + 7 = -5$. È il valore della tabella.
:::

La tabella potrebbe non partire da 0. Allora possiamo tornare indietro di un passo per trovare $b$. Se una tabella ha i valori in ingresso 1, 2, 3 e i valori in uscita 11, 15, 19, il passo è 4 e il valore in uscita per 0 è $11 - 4 = 7$. Quindi la formula è $y = 4x + 7$.

::: example ex:fn-not-linear (Un controesempio)
La tabella dell'area di un quadrato ha i valori in ingresso 0, 1, 2, 3, 4 e i valori in uscita 0, 1, 4, 9, 16. I passi sono 1, 3, 5 e 7. Non sono uguali. Per la @prop:fn-equal-steps, ogni funzione lineare ha passi uguali. Quindi nessuna funzione lineare genera questa tabella. L'area di un quadrato è una regola, ma non è una funzione lineare. In S15 studiamo regole di questo tipo.
:::

## Valori in ingresso che non aumentano di 1

In molte tabelle i valori in ingresso aumentano di 2, di 5 o di quantità irregolari. Allora confrontiamo ogni passo del valore in uscita con il suo passo del valore in ingresso.

::: example ex:fn-uneven (Una tabella con valori in ingresso irregolari)
Una tabella ha i valori in ingresso 1, 2, 4 e 5 e i valori in uscita 5, 8, 14 e 17. È una funzione lineare?

Passo 1. Scrivi i passi dei valori in ingresso: $+1$, $+2$ e $+1$.

Passo 2. Scrivi i passi dei valori in uscita: $+3$, $+6$ e $+3$.

Passo 3. Dividi ogni passo del valore in uscita per il suo passo del valore in ingresso: $3 \div 1 = 3$, $6 \div 2 = 3$ e $3 \div 1 = 3$. Il tasso è 3 ovunque.

Passo 4. Trova $b$. Dal valore in ingresso 1 a 0 il valore in uscita diminuisce di 3, da 5 a 2. Quindi $y = 3x + 2$. Verifica: $3 \times 4 + 2 = 14$.
:::

::: pitfall pit:fn-uneven-steps (Passi del valore in uscita senza il valore in ingresso)
Leo guarda i valori in uscita 5, 8, 14 e 17 dell'@ex:fn-uneven. Vede i passi 3, 6 e 3 e dice che la regola non è lineare. Ha dimenticato i valori in ingresso. Il valore in ingresso ha fatto un salto di 2 in mezzo, quindi il valore in uscita ha fatto un salto di due volte il tasso. Confronta sempre un passo del valore in uscita con il suo passo del valore in ingresso. La regola è lineare quando il rapporto è lo stesso per ogni coppia di colonne.
:::

::: check chk:fn-steps
1. Quali di queste sono funzioni lineari? Per ciascuna, trova $m$ e $b$: $y = 2x - 9$, $y = 7 - x$, $y = x^{2} + 1$, $y = \tfrac{1}{2}x$.
2. Per $y = -4x + 3$, di quanto cambia il valore in uscita quando il valore in ingresso cresce da 2 a 6?
3. Trova una formula per la tabella con valori in ingresso 0, 1, 2, 3 e valori in uscita $-5$, $-3$, $-1$, 1.
4. Una tabella ha i valori in ingresso 0, 2, 4, 6 e i valori in uscita 1, 7, 13, 19. Trova la formula.
:::
