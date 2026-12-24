---
title: "Il principio del domino"
source: content/S20-sequences-and-series/08-proof-by-induction/02-dmn-principle.md
source_hash: "811c67ac"
translator: agent
reviewed_by: ""
---

Metti i domino in una lunga fila. Quando cadono tutti? Bastano due cose. Il primo domino cade. E i domino sono messi in modo che ognuno, cadendo, rovesci il successivo. Allora il primo rovescia il secondo, il secondo rovescia il terzo, e così via, senza fine. Il metodo di questa sezione trasforma questa immagine in una dimostrazione.

## Due condizioni

La @fig:dmn-dominoes mostra le due condizioni separatamente. In (a) il primo domino cade, ma c'è un vuoto nella fila, e la caduta si ferma al vuoto. In (b) non c'è nessun vuoto, ma nessuno spinge il primo domino, e non cade niente. Solo le due condizioni insieme fanno cadere tutta la fila.

::: figure fig:dmn-dominoes {fig=s20-dmn-dominoes width=1}
(a) Il primo domino cade, ma il vuoto dopo il quarto domino blocca la caduta. (b) I domino sono abbastanza vicini, ma nessuno spinge il primo. (c) Il primo domino cade e ogni domino rovescia il successivo, quindi cadono tutti.
:::

Ora sia $P(n)$ un enunciato su un numero intero $n$, per esempio «$1 + 3 + \dots + (2n - 1) = n^2$». Per ogni $n$ l'enunciato è vero o falso. Pensa a $P(1), P(2), P(3), \dots$ come a una fila di domino, e a «$P(n)$ è vero» come a «il domino $n$ cade».

::: theorem thm:dmn-principle (Il principio di induzione)
Sia $P(n)$ un enunciato per ogni numero intero $n \ge 1$. Supponiamo che

1. $P(1)$ è vero, e
2. per ogni $n \ge 1$, se $P(n)$ è vero, allora $P(n + 1)$ è vero.

Allora $P(n)$ è vero per ogni numero intero $n \ge 1$.
:::

::: proof
Supponiamo che $P(n)$ sia falso per un certo $n \ge 1$. Tra i numeri interi per cui $P$ è falso, ce n'è uno minore di tutti gli altri; chiamiamolo $m$. Per la condizione 1, $P(1)$ è vero, quindi $m \ne 1$ e $m \ge 2$. Allora $m - 1 \ge 1$, e $P(m - 1)$ è vero, perché $m - 1$ è minore del più piccolo numero per cui l'enunciato fallisce. Per la condizione 2 con $n = m - 1$, l'enunciato $P(m)$ è vero. Ma questo contraddice la scelta di $m$. Quindi non esiste alcun numero per cui l'enunciato fallisce, e $P(n)$ è vero per ogni $n \ge 1$.
:::

La dimostrazione usa un fatto sui numeri interi: ogni insieme non vuoto di numeri interi ha un elemento minimo. Un insieme di interi negativi o di frazioni può non avere un elemento minimo, e lì la dimostrazione non funziona. In F1 il principio e questo fatto sono studiati come due forme di un'unica proprietà dei numeri interi.

La @fig:dmn-chain mostra il principio come una catena. La condizione 1 dà il primo anello. La condizione 2 dà tutte le frecce. Per raggiungere $P(100)$, segui 99 frecce da $P(1)$. Il teorema sostituisce questi 99 passi, e tutte le altre catene, con un unico ragionamento.

::: figure fig:dmn-chain {fig=s20-dmn-chain width=1}
La catena di enunciati $P(1) \Rightarrow P(2) \Rightarrow P(3) \Rightarrow \cdots$. Il passo base rende $P(1)$ vero. Il passo induttivo dà tutte le frecce, così la verità si propaga lungo tutta la catena.
:::

## Le parole di una dimostrazione per induzione

::: definition def:dmn-induction (Dimostrazione per induzione)
Una **dimostrazione per induzione** di «$P(n)$ per ogni $n \ge 1$» ha due parti.

- Il **passo base**: una dimostrazione che $P(1)$ è vero.
- Il **passo induttivo**: una dimostrazione che $P(n)$ implica $P(n + 1)$, per un $n \ge 1$ arbitrario. In questa dimostrazione si suppone $P(n)$; questa supposizione è l'**ipotesi induttiva**.

Allora il @thm:dmn-principle dà $P(n)$ per ogni $n \ge 1$.
:::

Il nome ha una storia. Viene dalla parola «induzione», che indica una regola generale ricavata da esempi. Ma una dimostrazione per induzione non è una congettura basata su esempi. È una dimostrazione completa, e gli esempi non vi hanno alcuna parte. Le note in fondo al capitolo spiegano da dove viene il nome.

## La somma di Gauss per la terza volta

Il Capitolo 3 ha dimostrato $1 + 2 + \dots + n = \frac{n(n + 1)}{2}$ con due file (@thm:gau-sum), e il Capitolo 6 lo ha ridimostrato con una somma telescopica. Ecco una terza dimostrazione.

::: theorem thm:dmn-gauss (La somma di Gauss per induzione)
Per ogni numero intero $n \ge 1$,
$$ 1 + 2 + \dots + n = \frac{n(n + 1)}{2}. $$
:::

::: proof
Sia $P(n)$ l'enunciato del teorema.

Passo base. Per $n = 1$, il primo membro è 1 e il secondo membro è $\frac{1 \cdot 2}{2} = 1$. Quindi $P(1)$ è vero.

Passo induttivo. Sia $n \ge 1$ e supponiamo $P(n)$, cioè $1 + 2 + \dots + n = \frac{n(n + 1)}{2}$. Dobbiamo dimostrare $P(n + 1)$, cioè $1 + 2 + \dots + n + (n + 1) = \frac{(n + 1)(n + 2)}{2}$. La somma fino a $n + 1$ è la somma fino a $n$, più l'ultimo termine $n + 1$. Per l'ipotesi induttiva,
$$ 1 + 2 + \dots + n + (n + 1) = \frac{n(n + 1)}{2} + (n + 1) = \frac{n(n + 1) + 2(n + 1)}{2} = \frac{(n + 1)(n + 2)}{2}. $$
È proprio $P(n + 1)$. Per il @thm:dmn-principle, $P(n)$ è vero per ogni $n \ge 1$.
:::

La @fig:dmn-gauss-step mostra il passo induttivo con i quadratini. Una scala di $1 + 2 + \dots + n$ quadratini, con una colonna in più di $n + 1$ quadratini, è la scala per $n + 1$. La formula deve crescere della stessa colonna: da $\frac{n(n + 1)}{2}$ a $\frac{(n + 1)(n + 2)}{2}$ la crescita è $\frac{(n + 1)(n + 2 - n)}{2} = n + 1$.

::: figure fig:dmn-gauss-step {fig=s20-dmn-gauss-step width=0.42}
Il passo induttivo per la somma di Gauss con $n = 5$. La scala di $1 + 2 + 3 + 4 + 5 = 15$ quadratini è l'ipotesi induttiva. Una nuova colonna scura di $6$ quadratini forma la scala di $1 + 2 + \dots + 6 = 21$ quadratini.
:::

## Come scrivere il passo induttivo

Il passo induttivo è una dimostrazione di un enunciato del tipo «se... allora...». Scrivilo in questo ordine.

1. Dai un nome all'enunciato: «Sia $P(n)$ l'enunciato ...».
2. Dimostra il passo base $P(1)$ per calcolo.
3. Scrivi «Supponiamo $P(n)$ per un certo $n \ge 1$» e copia $P(n)$ per intero.
4. Scrivi «Dobbiamo dimostrare $P(n + 1)$» e copia $P(n + 1)$ per intero. Sostituisci $n + 1$ al posto di ogni $n$.
5. Parti da un membro di $P(n + 1)$, riconosci $P(n)$ al suo interno e usa lì l'ipotesi induttiva. Poi calcola fino a raggiungere l'altro membro.
6. Concludi con «Per induzione, $P(n)$ è vero per ogni $n \ge 1$.»

Il punto 4 è quello che gli studenti saltano più spesso. Quando il risultato da raggiungere è scritto sul foglio, il calcolo del punto 5 ha una direzione. Una dimostrazione a due colonne di S16 ha lo stesso schema: i dati, il risultato da dimostrare, e i passi che collegano i due.

::: pitfall pit:dmn-assume-target (Non supporre ciò che devi dimostrare)
Tom scrive «Supponiamo $P(n + 1)$» nel passo induttivo, oppure parte dall'equazione $P(n + 1)$ e modifica entrambi i membri fino a ottenere $0 = 0$. Così suppone proprio il risultato da dimostrare. Il passo induttivo suppone solo $P(n)$, e arriva a $P(n + 1)$. Parti da un membro di $P(n + 1)$ e arriva all'altro.
:::

::: check chk:dmn-principle
1. Nel principio di induzione, quali sono le due condizioni?
2. Sia $P(n)$ l'enunciato «$2 + 4 + \dots + 2n = n(n + 1)$». Scrivi $P(1)$, $P(n)$ e $P(n + 1)$ per intero.
3. Dimostra $P(n)$ della domanda 2 per induzione.
4. Una fila di 1000 domino ha un vuoto tra il domino 500 e il domino 501. Il primo domino cade. Quali domino cadono?
:::
