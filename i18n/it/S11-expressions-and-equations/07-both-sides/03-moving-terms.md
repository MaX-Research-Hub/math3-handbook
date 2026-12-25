---
title: Portare un termine nell'altro membro
source: content/S11-expressions-and-equations/07-both-sides/03-moving-terms.md
source_hash: "b4b88a06"
translator: agent
reviewed_by: ""
---

Risolvi $5x - 3 = 2x + 9$ con il metodo della bilancia. La prima mossa è aggiungere 3 a entrambi i membri, così il $-3$ scompare. La @fig:bot-move mostra questa mossa in tre righe.

::: figure fig:bot-move {fig=s11-bot-move width=0.75}
Aggiungi $3$ a entrambi i membri di $5x - 3 = 2x + 9$. A sinistra, $-3 + 3 = 0$, quindi il termine scompare. A destra, $9 + 3 = 12$. Il termine $-3$ sembra saltare dall'altra parte e tornare come $+3$.
:::

Guarda la prima e l'ultima riga. Il termine $-3$ è uscito dal primo membro e il termine $+3$ è arrivato nel secondo membro. Sembra che il termine sia passato attraverso il segno «$=$» e abbia cambiato segno. È un modo breve di scrivere la mossa «aggiungi 3 a entrambi i membri». Non è una nuova regola.

## Perché il segno cambia

Il modo breve funziona per ogni termine, anche per un termine con $x$, come $2x$. Ecco l'enunciato per un [[term|termine]] $T$ qualsiasi.

::: proposition prop:bot-move-term (Portare un termine nell'altro membro)
Siano $A$, $B$ e $T$ espressioni in $x$. Le equazioni $A + T = B$ e $A = B - T$ hanno lo stesso insieme delle soluzioni.
:::

::: proof
Prendiamo un numero qualsiasi per $x$. Allora $A$, $B$ e $T$ diventano numeri. Se $A + T = B$ è vera per questo numero, sottraiamo il valore di $T$ da entrambi i membri: $A = B - T$ è vera. Se $A = B - T$ è vera, aggiungiamo il valore di $T$ a entrambi i membri: $A + T = B$ è vera. Quindi un numero risolve la prima equazione esattamente quando risolve la seconda.
:::

::: lean prop:bot-move-term
:::

A parole: un termine che passa dall'altra parte cambia segno. Un termine $+T$ diventa $-T$, e un termine $-T$ diventa $+T$. La proposizione è la regola «la stessa cosa su entrambi i membri», scritta in una riga.

## Il piano

Con il modo breve, un'equazione di primo grado si risolve in quattro righe o meno.

::: algorithm alg:bot-solve (Risoluzione di un'equazione di primo grado)
Per risolvere un'equazione di primo grado:

1. Porta tutti i termini con $x$ da una parte e cambia il segno di ogni termine che sposti.
2. Porta tutti i numeri dall'altra parte e cambia anche i loro segni.
3. Riduci i [[like-terms|termini simili]] in ogni membro.
4. Dividi entrambi i membri per il coefficiente di $x$.
5. Verifica la risposta nell'equazione iniziale.
:::

Scegli il membro in cui portare $x$ in modo che il suo coefficiente sia positivo. Così risparmi un cambio di segno.

::: example ex:bot-short (Il modo breve)
Risolvi $5x - 3 = 2x + 9$.

$$
\begin{aligned} 5x - 3 &= 2x + 9 && \text{l'equazione iniziale} \\ 5x - 2x &= 9 + 3 && \text{porta } 2x \text{ a sinistra e } -3 \text{ a destra, cambia i segni} \\ 3x &= 12 && \text{riduci i termini simili} \\ x &= 4 && \text{dividi entrambi i membri per 3} \end{aligned}
$$

Verifica: $5 \cdot 4 - 3 = 17$ e $2 \cdot 4 + 9 = 17$.
:::

::: example ex:bot-right (L'incognita va a destra)
Risolvi $4 - 3x = 2x - 11$.

Passo 1. Il coefficiente $-3$ è più piccolo di $2$. Porta $-3x$ a destra, dove diventa $+3x$: $4 = 2x + 3x - 11$.

Passo 2. Porta $-11$ a sinistra, dove diventa $+11$: $4 + 11 = 2x + 3x$.

Passo 3. Riduci: $15 = 5x$.

Passo 4. Dividi per 5: $x = 3$.

Passo 5. Verifica: $4 - 3 \cdot 3 = -5$ e $2 \cdot 3 - 11 = -5$.
:::

::: example ex:bot-fraction (Una frazione come risposta)
Risolvi $6x + 5 = 2x + 7$.

Passo 1. Porta $2x$ a sinistra: $6x - 2x + 5 = 7$.

Passo 2. Porta $5$ a destra: $6x - 2x = 7 - 5$.

Passo 3. Riduci: $4x = 2$.

Passo 4. Dividi per 4: $x = \frac{2}{4} = \frac{1}{2}$.

Passo 5. Verifica: $6 \cdot \frac{1}{2} + 5 = 8$ e $2 \cdot \frac{1}{2} + 7 = 8$.
:::

La regola sposta i termini, cioè le parti unite da $+$ o $-$. Non sposta i fattori. Questo controesempio mostra la differenza.

::: pitfall pit:bot-coefficient (Un fattore non si sposta come un termine)
In $3x = 12$ il 3 è un fattore del termine $3x$. Non è un termine. Quindi $3x = 12$ non dà $x = 12 - 3$. Per annullare «per 3», usa l'[[inverse-operation|operazione inversa]]: dividi entrambi i membri per 3 e ottieni $x = 4$.
:::

L'errore più comune di questo capitolo è spostare un termine senza cambiargli il segno.

::: pitfall pit:bot-sign (Un termine spostato che conserva il vecchio segno)
Uno studente scrive $5x - 3 = 2x + 9$ come $5x - 2x = 9 - 3$. Il $2x$ ha cambiato segno, ma il $-3$ no. Lo studente ottiene $3x = 6$ e $x = 2$. Controlla: $5 \cdot 2 - 3 = 7$, ma $2 \cdot 2 + 9 = 13$. La tabella della @fig:bot-sign-table mostra i due membri. Sono diversi per $x = 2$ e coincidono per $x = 4$. Cambia il segno di ogni termine che passa dall'altra parte di «$=$», e di nessun altro termine. Se non sei sicuro, scrivi il passo su entrambi i membri: «aggiungi 3 a entrambi i membri».
:::

::: figure fig:bot-sign-table {fig=s11-bot-sign-table width=0.6}
I valori di $5x - 3$ e $2x + 9$. Per $x = 2$ i membri valgono 7 e 13, quindi 2 non è una soluzione. Per $x = 4$ entrambi i membri valgono 17.
:::

::: check chk:bot-moving
1. Porta il termine $-7$ dall'altra parte in $4x - 7 = x$, e risolvi.
2. Risolvi $3x + 8 = 5x - 2$.
3. Ben scrive $2x + 5 = x - 1$ come $2x - x = -1 + 5$. Trova il suo errore e scrivi la risposta giusta.
:::
