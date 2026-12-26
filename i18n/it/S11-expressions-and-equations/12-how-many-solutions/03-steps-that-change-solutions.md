---
title: Passi che cambiano le soluzioni
source: content/S11-expressions-and-equations/12-how-many-solutions/03-steps-that-change-solutions.md
source_hash: "420b80ae"
translator: agent
reviewed_by: ""
---

Le mosse del Capitolo 5 conservano l'insieme delle soluzioni: aggiungere lo stesso numero a entrambi i membri, o moltiplicare entrambi i membri per un numero diverso da $0$. Altri passi sembrano ugualmente sicuri, ma possono cambiare l'insieme delle soluzioni. Parti dal passo che il teorema del Capitolo 5 vieta. Moltiplica entrambi i membri di $x + 1 = 4$ per $0$. La @fig:how-zero confronta i due insiemi delle soluzioni.

::: figure fig:how-zero {fig=s11-how-zero width=0.85}
L'insieme delle soluzioni di $x + 1 = 4$ è il punto $3$. Dopo aver moltiplicato entrambi i membri per $0$, l'equazione $0 \cdot (x + 1) = 0 \cdot 4$ è vera per ogni numero, quindi tutta la retta è segnata.
:::

Con questo passo si va da una soluzione a tutti i numeri: il passo ha aggiunto soluzioni. Un passo può anche perdere soluzioni. Questa sezione mostra tre passi che cambiano l'insieme delle soluzioni, e come una verifica scopre alcuni di questi errori, ma non tutti.

## Moltiplicare per 0

L'equazione $0 \cdot (x + 1) = 0 \cdot 4$ dice $0 = 0$. Ogni numero la soddisfa. Il passo in avanti è vero: se $x + 1 = 4$, allora $0 \cdot (x + 1) = 0 \cdot 4$. Ma il passo indietro non è possibile, perché nessun numero annulla una moltiplicazione per $0$. Quindi la nuova equazione ha più soluzioni della prima.

::: pitfall pit:how-times-zero (Non moltiplicare mai entrambi i membri per 0)
Moltiplicare entrambi i membri per $0$ trasforma ogni equazione in $0 = 0$. La nuova equazione è un'identità, quindi il suo insieme delle soluzioni non ti dice nulla sull'equazione iniziale. Lo stesso succede quando moltiplichi per un'espressione che vale $0$ per qualche numero. Esercitati con l'@exr:how-times-zero.
:::

## Dividere per un'espressione con l'incognita

Dividi entrambi i membri di $x^2 = 3x$ per $x$, e ottieni $x = 3$. Hai incontrato questo passo nel Capitolo 5. La @fig:how-divide verifica entrambe le equazioni da $x = -2$ a $4$.

::: figure fig:how-divide {fig=s11-how-divide width=0.8}
Tabelle dei valori dei due membri di $x^2 = 3x$ e di $x = 3$. L'equazione iniziale è vera in due colonne, $x = 0$ e $x = 3$. Dopo la divisione per $x$, resta solo la colonna $x = 3$: la soluzione $0$ è andata persa.
:::

Dividere per $x$ è dividere per $0$ quando $x = 0$. Il teorema del Capitolo 5 ammette solo un numero diverso da $0$, quindi non copre questo passo. Il modo sicuro è distinguere due casi.

::: example ex:how-two-cases (Risolvere $x^2 = 3x$ con due casi)
Passo 1: il caso $x = 0$. Sostituisci $0$ in entrambi i membri: $0^2 = 0$ e $3 \cdot 0 = 0$. I membri coincidono, quindi $0$ è una soluzione.

Passo 2: il caso $x \ne 0$. Ora $x$ è un numero diverso da $0$, quindi puoi dividere entrambi i membri per esso. Ottieni $x = 3$, e $3$ non è $0$, quindi appartiene a questo caso. Verifica: $3^2 = 9$ e $3 \cdot 3 = 9$.

Passo 3: unisci i casi. Ogni numero è $0$ oppure è diverso da $0$, quindi l'insieme delle soluzioni è $\{0, 3\}$.
:::

::: pitfall pit:how-divide-by-x (Dividere per x può perdere una soluzione)
Quando dividi entrambi i membri per un'espressione con l'incognita, perdi ogni numero che rende l'espressione $0$, se quel numero è una soluzione. Prima di dividere, chiediti: per quali numeri l'espressione vale $0$? Prova quei numeri nell'equazione iniziale. Esercitati con l'@exr:how-lost-zero.
:::

::: example ex:how-safe-divide (Un caso diverso: una divisione sicura)
Risolvi $(x^2 + 1) \cdot x = (x^2 + 1) \cdot 5$. L'espressione $x^2 + 1$ non è mai $0$, perché $x^2$ è maggiore o uguale a $0$, e allora $x^2 + 1$ è maggiore o uguale a $1$. Quindi puoi dividere entrambi i membri per $x^2 + 1$ per ogni numero $x$. Ottieni $x = 5$, e nessuna soluzione va persa. L'insieme delle soluzioni è $\{5\}$.
:::

## Elevare al quadrato entrambi i membri

Eleva al quadrato entrambi i membri di $x = 3$, e ottieni $x^2 = 9$. Nel Capitolo 5 hai trovato l'insieme delle soluzioni di $x^2 = 9$: è $\{-3, 3\}$. La @fig:how-square segna entrambi gli insiemi delle soluzioni. Il passo ha aggiunto la soluzione $-3$.

::: figure fig:how-square {fig=s11-how-square width=0.85}
L'equazione $x = 3$ ha una soluzione. Dopo aver elevato al quadrato entrambi i membri, $x^2 = 9$ ha due soluzioni. Il punto cerchiato $-3$ è nuovo.
:::

L'elevamento al quadrato conserva ogni vecchia soluzione. È quello che dice l'enunciato seguente, dove $A$ e $B$ sono i due membri di un'equazione.

::: proposition prop:how-square-keeps (L'elevamento al quadrato conserva le vecchie soluzioni)
Sia $A = B$ un'equazione. Ogni soluzione di $A = B$ è anche una soluzione di $A^2 = B^2$.
:::

::: proof
Prendiamo una soluzione di $A = B$. Per questo numero, $A$ e $B$ hanno lo stesso valore. I quadrati di due numeri uguali sono uguali. Quindi $A^2$ e $B^2$ hanno lo stesso valore per questo numero, e il numero è una soluzione di $A^2 = B^2$.
:::

::: lean prop:how-square-keeps
:::

La strada di ritorno non funziona. Da $A^2 = B^2$ sai solo che $A = B$ oppure $A = -B$, perché un numero e il suo opposto hanno lo stesso quadrato. I numeri con $A = -B$ sono le nuove soluzioni. La @fig:how-parabola lo mostra con i grafici.

::: figure fig:how-parabola {fig=s11-how-parabola width=0.8}
(a) La retta $y = x$ incontra la retta $y = 3$ in un punto, quindi $x = 3$ ha una soluzione. (b) La curva $y = x^2$ incontra la retta $y = 9$ in due punti, quindi $x^2 = 9$ ha due soluzioni.
:::

::: example ex:how-square-check (Elevare al quadrato, poi verificare)
Uno studente eleva al quadrato entrambi i membri di $x - 2 = 3$.

Passo 1: eleva al quadrato. La nuova equazione è $(x - 2)^2 = 9$.

Passo 2: risolvi. Il numero $x - 2$ ha quadrato $9$, quindi $x - 2 = 3$ oppure $x - 2 = -3$. Questo dà $x = 5$ oppure $x = -1$.

Passo 3: verifica nell'equazione iniziale. Per $x = 5$: $5 - 2 = 3$, vero. Per $x = -1$: $-1 - 2 = -3$, e $-3 \ne 3$, falso.

Quindi $-1$ è una nuova soluzione aggiunta dall'elevamento al quadrato. L'insieme delle soluzioni di $x - 2 = 3$ è $\{5\}$.
:::

::: pitfall pit:how-square-adds (Elevare al quadrato può aggiungere una soluzione)
Dopo aver elevato al quadrato entrambi i membri, alcune risposte possono non essere soluzioni dell'equazione iniziale. Sostituisci sempre ogni risposta nell'equazione iniziale, non in quella elevata al quadrato. Esercitati con l'@exr:how-square-adds.
:::

## Che cosa può scoprire una verifica

Una verifica sostituisce ogni risposta nell'equazione iniziale. Scopre una risposta che i passi hanno aggiunto, perché quella risposta rende falsa l'equazione iniziale, come è successo con $-1$ in $x - 2 = 3$. Una verifica non può trovare una soluzione che i passi hanno perso. Una soluzione persa non è nella tua lista, quindi non la provi mai. In $x^2 = 3x$, la risposta $3$ supera la verifica, e nulla ti dice che $0$ manca.

Quindi i due errori richiedono due protezioni diverse:

- contro le soluzioni aggiunte: verifica ogni risposta nell'equazione iniziale;
- contro le soluzioni perse: non dividere per un'espressione che può valere $0$, oppure tratta come un caso a parte i numeri che la rendono $0$.

::: check chk:how-steps
1. Quale passo cambia l'insieme delle soluzioni di $x - 5 = 1$: aggiungere $5$ a entrambi i membri, moltiplicare entrambi i membri per $0$, o dividere entrambi i membri per $2$?
2. Risolvi $x^2 = 7x$ con due casi.
3. Eleva al quadrato entrambi i membri di $x = -4$. Quale nuova soluzione compare?
4. Uno studente divide per $x$ e ottiene una risposta, che supera la verifica. Può ancora mancare una soluzione? Spiega.
:::
