---
title: Cambiamenti con un segno
source: content/S10-integers-and-rational-numbers/01-below-zero/04-signed-changes.md
source_hash: "8e3e4d64"
translator: agent
reviewed_by: ""
---

Torniamo al termometro di Mai nella @fig:bz-opening. Dalle 7 del mattino a mezzogiorno, la temperatura è passata da $-4$ °C a $2$ °C. La sera è passata da $3$ °C a $-5$ °C. Tutti e due i cambiamenti passano per 0. Quanto è grande ogni cambiamento, e come mostriamo che il primo è un aumento e il secondo una diminuzione?

## Contare un cambiamento in due parti

Un cambiamento ha una grandezza e una direzione. Contiamo la grandezza a passi sulla scala, e indichiamo la direzione con un segno. Un cambiamento verso l'alto è positivo, e un cambiamento verso il basso è negativo. Un aumento di 6 gradi è $+6$, e una diminuzione di 8 gradi è $-8$. Qui il segno più è utile: dice al lettore che il numero rappresenta un cambiamento verso l'alto.

Quando un cambiamento passa per 0, lo contiamo in due parti. La @fig:bz-changes mostra i due cambiamenti della giornata di Mai. Da $-4$ a 0 sono 4 passi, e da 0 a 2 sono altri 2 passi. Quindi il cambiamento è $4 + 2 = 6$ passi verso l'alto, cioè $+6$. Da 3 a 0 sono 3 passi, e da 0 a $-5$ sono altri 5 passi. Quindi il cambiamento è $3 + 5 = 8$ passi verso il basso, cioè $-8$.

::: figure fig:bz-changes {fig=s10-bz-changes width=0.8}
Due cambiamenti su una scala da $-6$ a $6$. (a) Da $-4$ a $2$: 4 passi fino a 0 e altri 2, un cambiamento di $+6$. (b) Da $3$ a $-5$: 3 passi fino a 0 e altri 5, un cambiamento di $-8$. La freccia tratteggiata va verso il basso.
:::

::: remark rem:bz-signed-change (Un cambiamento non è una lettura)
Una lettura ti dice dove ti trovi sulla scala, come $2$ °C. Un cambiamento ti dice quanto ti sei spostato e in quale direzione, come $+6$ gradi. Lo stesso segno ha due usi. In «$-5$ °C» dice che la lettura è sotto zero. In «un cambiamento di $-8$» dice che lo spostamento è verso il basso. Un cambiamento di $-8$ può iniziare e finire a temperature sopra zero, come da $20$ °C a $12$ °C.
:::

::: example ex:bz-changes (Cambiamenti nella vita quotidiana)
1. Un ascensore va dal piano $-2$ al piano $3$. Fa 2 piani verso l'alto fino al piano 0 e altri 3 piani. Il cambiamento è $+5$ piani.
2. Un subacqueo a $-12$ m risale fino alla barca a $0$ m. Il cambiamento è $+12$ m.
3. Leo ha 20 sul conto e ne spende 35. Scende di 20 fino a 0 e poi di altri 15. Il nuovo saldo è $-15$, e il cambiamento è $-35$.
4. Una squadra di calcio segna 1 gol e ne subisce 4. La sua differenza reti nella partita è $-3$.
:::

::: example ex:bz-change-non (Un controesempio)
Leo dice: «Da $-4$ a $2$ il cambiamento è $-2$, perché passo da 4 a 2». Qui confronta di nuovo le cifre. La colonna del termometro è salita, quindi il cambiamento deve essere positivo. Contare in due parti dà $+6$.
:::

::: example ex:bz-count-change (Contare un cambiamento che passa per 0)
Alle 5 del pomeriggio un lago è a $3$ °C. Durante la notte la sua superficie si raffredda fino a $-2$ °C. Trova il cambiamento.

Passo 1. Trova la direzione. Da $3$ a $-2$ la temperatura scende, quindi il cambiamento è negativo.

Passo 2. Conta dal punto di partenza a 0. Da 3 a 0 sono 3 gradi.

Passo 3. Conta da 0 al punto di arrivo. Da 0 a $-2$ sono 2 gradi.

Passo 4. Somma i due conti e scrivi il segno. Il cambiamento è $3 + 2 = 5$ gradi verso il basso, cioè $-5$ gradi.
:::

Quando il punto di partenza e il punto di arrivo stanno dalla stessa parte di 0, non hai bisogno di due parti. Da $-9$ a $-4$ sono 5 passi, un cambiamento di $+5$. Da $-1$ a $-6$ sono 5 passi, un cambiamento di $-5$.

## Lo stesso cambiamento da un altro zero

Il livello zero è una scelta. La @fig:bz-reference mostra una collina accanto a un lago. Misurando dal livello del mare, la cima della collina è a $90$ m, la superficie del lago è a $40$ m e il fondo del lago è a $15$ m. Una sub che studia il lago preferisce forse misurare dalla sua superficie. Allora la cima della collina è a $50$ m, la superficie è a $0$ m e il fondo è a $-25$ m.

::: figure fig:bz-reference {fig=s10-bz-reference width=1}
Una collina e un lago, con due livelli zero. La scala a sinistra misura dal livello del mare: 90, 40 e 15 m. La scala a destra misura dalla superficie del lago: 50, 0 e $-25$ m.
:::

I numeri sulle due scale sono diversi, ma i punti sono gli stessi. Una passeggiata dalla cima della collina alla superficie del lago scende di 50 m su entrambe le scale: da 90 a 40, e da 50 a 0. Un'immersione dalla superficie al fondo scende di 25 m su entrambe le scale: da 40 a 15, e da 0 a $-25$.

::: proposition prop:bz-change-reference (Un cambiamento non dipende dallo zero)
Se sposti il livello zero di una scala, le letture cambiano, ma il cambiamento tra due punti resta lo stesso.
:::

::: proof
Spostare il livello zero non sposta i punti, e non cambia la lunghezza di un passo. Il cambiamento tra due punti è il numero di passi da un punto all'altro, con il segno della direzione. Né il numero di passi né la direzione dipendono da dove si trova lo zero. Quindi il cambiamento resta lo stesso.
:::

Ecco perché un bollettino meteo può dire «8 gradi più freddo di ieri» senza dire dove si trova lo zero della scala. Un cambiamento descrive uno spostamento, e a uno spostamento non importa dove si trova lo zero.

::: pitfall pit:bz-count-marks (Conta i passi, non le tacche)
Da $-4$ a $2$ ci sono 7 tacche sulla scala: $-4, -3, -2, -1, 0, 1, 2$. Ma ci sono solo 6 passi tra loro. Un cambiamento conta i passi. Un controllo veloce: da 0 a 1 ci sono 2 tacche e 1 passo, e il cambiamento è 1.
:::

::: check chk:bz-signed-changes
1. Trova ogni cambiamento, con il suo segno: da $-5$ °C a $3$ °C; da $4$ °C a $-6$ °C; da $-10$ °C a $-2$ °C.
2. Un ascensore va dal piano $4$ al piano $-1$. Qual è il cambiamento in piani?
3. Un aereo vola a 900 m sopra il livello del mare, e un sottomarino è a $-200$ m. Di quanti metri l'aereo è sopra il sottomarino?
4. Misurando dal livello del mare, una grotta è a $-30$ m e la cima di una scogliera è a $45$ m. Misurando dalla cima della scogliera, dove si trova la grotta?
:::
