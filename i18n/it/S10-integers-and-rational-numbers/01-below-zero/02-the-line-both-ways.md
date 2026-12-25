---
title: La retta dei numeri in due direzioni
source: content/S10-integers-and-rational-numbers/01-below-zero/02-the-line-both-ways.md
source_hash: "060b0ed8"
translator: agent
reviewed_by: ""
---

Un termometro è una retta dei numeri che sta in piedi. Le rette dei numeri dei libri precedenti sono orizzontali e partono da 0. Dove finiscono i [[negative-number|numeri negativi]] su una retta dei numeri orizzontale? E quali numeri otteniamo se contiamo a passi di 1 in entrambe le direzioni da 0?

## L'immagine simmetrica della semiretta

La @fig:bz-line-build mostra come si costruisce la retta dei numeri completa. Parti dalla retta che conosci (a). Comincia da 0, e i numeri 1, 2, 3, ... stanno a destra, a un'unità di distanza l'uno dall'altro. Ora immagina uno specchio posto in 0 (b). Ogni segno a destra ottiene un'immagine simmetrica a sinistra, alla stessa distanza da 0. L'immagine di 1 è $-1$, l'immagine di 2 è $-2$, e così via. Il risultato (c) è una retta che prosegue senza fine in entrambe le direzioni.

::: figure fig:bz-line-build {fig=s10-bz-line-build width=1}
La retta dei numeri con due lati. (a) La semiretta dei libri precedenti, da 0 verso destra. (b) Ogni segno viene copiato a sinistra di 0, alla stessa distanza: 1 in $-1$, 2 in $-2$ e 3 in $-3$. (c) La retta completa, qui da $-6$ a $6$. Il colore indica il lato negativo.
:::

Quindi la retta ha due lati. I numeri positivi stanno a destra di 0 e i numeri negativi stanno a sinistra. Il numero 0 è il punto in mezzo, dove sta lo specchio. Questa figura è il termometro della @fig:bz-opening girato di lato, con «in alto» che diventa «a destra».

Leggi con attenzione la parte negativa della retta. Da 0 verso sinistra, i segni sono $-1$, $-2$, $-3$, e così via. Da sinistra a destra, i segni sono $\dots, -3, -2, -1, 0, 1, 2, 3, \dots$. Ogni passo verso destra porta di un'unità verso la parte positiva.

::: definition def:bz-integer (Numeri interi) {lean="none: school language for the whole numbers and their negatives on the line; Lean's integers are the type Int"}
I **numeri interi** sono i numeri naturali $0, 1, 2, 3, \dots$ e i numeri negativi $-1, -2, -3, \dots$. Sulla retta dei numeri sono i punti che si raggiungono da 0 con passi interi di un'unità, a destra o a sinistra.
:::

I numeri interi positivi sono $1, 2, 3, \dots$ e i numeri interi negativi sono $-1, -2, -3, \dots$. Anche il numero 0 è un intero, e non è né positivo né negativo. La @fig:bz-integers mostra i numeri interi da $-8$ a $8$ come punti.

::: figure fig:bz-integers {fig=s10-bz-integers width=1}
I numeri interi da $-8$ a $8$ sono i punti dei passi interi. I cerchietti in $-2.5$, $\tfrac{1}{2}$ e $3.75$ indicano numeri che non sono interi: stanno tra due punti.
:::

::: example ex:bz-integers (Interi e non interi)
I numeri $-7$, $0$, $15$ e $-100$ sono interi. Il numero $-2.5$ non è un intero: sta esattamente a metà tra $-3$ e $-2$. Il numero $\tfrac{1}{2}$ non è un intero, e nemmeno $3.75$. Il segno meno non fa diventare intero un numero, e non gli impedisce di esserlo.
:::

::: example ex:bz-not-integer (Un controesempio)
Leo dice: «$-\tfrac{8}{4}$ non è un intero, perché è una frazione». Ma $\tfrac{8}{4} = 2$, quindi $-\tfrac{8}{4} = -2$, che è un intero. Un numero è intero per il posto che occupa sulla retta, non per il modo in cui lo scriviamo.
:::

## Contare verso destra

Sul lato destro, un passo di un'unità verso destra porta da 3 a 4: il numero aumenta di uno. Sul lato sinistro, un passo verso destra porta da $-4$ a $-3$. I numeri negativi si avvicinano a 0 man mano che vai verso destra. Lo specchio ci dà la regola.

::: proposition prop:bz-next (L'intero successivo a destra)
Sia $n$ un numero naturale maggiore di 1. L'intero che sta un passo a destra di $-n$ è $-(n - 1)$, il numero negativo con un'unità in meno. L'intero che sta un passo a destra di $-1$ è $0$.
:::

::: proof
Il punto $-n$ è l'immagine simmetrica di $n$, a $n$ unità a sinistra di 0. Un passo verso destra lo avvicina di un'unità a 0, quindi ora si trova a $n - 1$ unità a sinistra di 0. Il punto a $n - 1$ unità a sinistra di 0 è l'immagine simmetrica di $n - 1$, che è $-(n - 1)$. Quando $n = 1$, il punto $-1$ dista un'unità da 0, e un passo verso destra raggiunge proprio 0.
:::

Quindi gli interi a destra di $-5$ sono $-4, -3, -2, -1, 0, 1, 2, \dots$, ciascuno un passo dopo il precedente. Lo stesso ragionamento vale per qualsiasi numero, non solo per gli interi. Il numero $-2.5$ sta 2.5 unità a sinistra di 0, quindi sta esattamente a metà tra $-3$ e $-2$.

::: example ex:bz-place (Collocare un numero sulla retta)
Colloca $-1.5$ e $-\tfrac{1}{2}$ sulla retta dei numeri.

Passo 1. Usa il segno per scegliere il lato. Entrambi i numeri sono negativi, quindi stanno a sinistra di 0.

Passo 2. Conta le unità intere da 0. Il numero $-1.5$ dista da 0 un'unità intera e mezza. Quindi sta tra $-1$ e $-2$.

Passo 3. Colloca la frazione di unità. Esattamente a metà tra $-1$ e $-2$ c'è $-1.5$. Il numero $-\tfrac{1}{2}$ dista mezza unità da 0, quindi sta esattamente a metà tra 0 e $-1$. La @fig:bz-halves nella sezione successiva mostra entrambi i punti.
:::

::: pitfall pit:bz-wrong-half (Conta da 0, non da sinistra)
Leo mette $-2.5$ tra $-2$ e $-1$, perché «2.5 viene dopo 2». Dalla parte negativa, la distanza da 0 aumenta man mano che vai a sinistra. Il numero $-2.5$ dista 2.5 unità da 0, quindi è più lontano da 0 di $-2$. Sta tra $-3$ e $-2$. Conta sempre da 0, poi vai nella direzione che il segno ti indica.
:::

::: check chk:bz-the-line-both-ways
1. Disegna una retta dei numeri da $-6$ a $6$ e segna su di essa gli interi $-5$, $-1$, $0$ e $4$.
2. Quali di questi numeri sono interi: $-9$, $4.5$, $-\tfrac{6}{3}$, $0$, $-0.1$?
3. Quale intero sta un passo a destra di $-10$? Quale intero sta un passo a sinistra di $-10$?
4. Tra quali due interi si trova $-3.7$?
:::
