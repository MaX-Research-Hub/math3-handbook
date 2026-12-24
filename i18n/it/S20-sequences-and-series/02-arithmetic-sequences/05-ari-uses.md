---
title: "Progressioni aritmetiche intorno a noi"
source: content/S20-sequences-and-series/02-arithmetic-sequences/05-ari-uses.md
source_hash: "83f121e6"
translator: agent
reviewed_by: ""
---

Una progressione aritmetica appare ogni volta che una quantità varia della stessa quantità a ogni passo. In questa sezione descriviamo quattro situazioni di questo tipo. Ogni volta troviamo $a_1$ e $d$, e poi usiamo i risultati delle sezioni precedenti.

## Pile di bicchieri

I bicchieri di carta si infilano l'uno nell'altro. Un bicchiere singolo è alto 12 cm. Ogni bicchiere che aggiungiamo alla pila lo fa crescere solo di 1.5 cm, la parte del nuovo bicchiere che sporge da quello sotto (@fig:ari-cups).

::: figure fig:ari-cups {fig=s20-ari-cups width=0.7}
Pile di 1, 2, 3 e 6 bicchieri di carta. Un bicchiere è alto 12 cm e ogni bicchiere in più aggiunge 1.5 cm. Le altezze sono 12, 13.5, 15 e 19.5 cm.
:::

::: example ex:ari-cups (Bicchieri sotto un ripiano)
Quanto è alto una pila di $n$ bicchieri? Quanti bicchieri ci stanno sotto un ripiano alto 45 cm dal tavolo?

Le altezze formano una progressione aritmetica con $h_1 = 12$ e $d = 1.5$, quindi $h_n = 12 + 1.5(n - 1)$ cm. La pila ci sta quando $12 + 1.5(n - 1) \le 45$, quindi $n - 1 \le 22$ e $n \le 23$. Una pila di 23 bicchieri è alta $12 + 33 = 45$ cm e ci sta, ma una di 24 no.
:::

Lo stesso modello vale per le sedie impilabili, i piatti impilati e le file di un teatro. In ogni caso c'è una cosa di dimensione fissa e ogni nuovo elemento le aggiunge una parte fissa.

## Interesse semplice

In S9 hai calcolato [[simple-interest|l'interesse semplice]]. Un capitale $P$ al tasso $r$ % annuo produce ogni anno lo stesso interesse $P \cdot \frac{r}{100}$. Dopo $t$ anni il montante è
$$ A_t = P + P \cdot \frac{r}{100} \cdot t. $$
Per il @thm:ari-linear, i montanti $A_1, A_2, A_3, \dots$ formano una progressione aritmetica con ragione $d = P \cdot \frac{r}{100}$, l'interesse di un anno. Per 2000 al 4% i montanti sono $2080, 2160, 2240, \dots$, con $d = 80$.

Con l'interesse composto, in S18, gli importi sono $2000 \cdot 1.04^t$. Ogni anno moltiplica l'importo per $1.04$ invece di aggiungere 80. La @fig:ari-interest mostra i due tipi. Gli importi a interesse semplice stanno su una retta, mentre quelli a interesse composto si incurvano verso l'alto. Il Capitolo 4 studia successioni con lo stesso fattore a ogni passo.

::: figure fig:ari-interest {fig=s20-ari-interest width=0.72}
2000 al 4% annuo per 15 anni. Con l'interesse semplice i montanti crescono di 80 ogni anno e stanno su una retta; dopo 15 anni arrivano a 3200. Con l'interesse composto si incurvano verso l'alto e raggiungono circa 3601.89.
:::

## Giorni della settimana

Una settimana ha 7 giorni. Quindi, in un mese qualsiasi, le date che cadono nello stesso giorno della settimana formano una progressione aritmetica con $d = 7$.

::: example ex:ari-calendar (Che giorno è il 30?)
In un mese di 31 giorni, il giorno 4 è un venerdì. Quali giorni del mese sono venerdì? Che giorno della settimana è il 30?

I venerdì sono $4, 11, 18, 25$, una colonna della @fig:ari-calendar e una progressione aritmetica con $a_1 = 4$ e $d = 7$. Il termine successivo, 32, non rientra nel mese. Il giorno 30 dista $30 - 4 = 26$ giorni dal giorno 4, e $26 = 3 \cdot 7 + 5$. Dopo 3 settimane piene è di nuovo un venerdì, e altri 5 giorni danno il mercoledì.
:::

::: figure fig:ari-calendar {fig=s20-ari-calendar width=0.55}
Un mese che inizia di martedì. I venerdì 4, 11, 18 e 25 formano una colonna del calendario, una progressione aritmetica con $d = 7$. Il giorno 30 è un mercoledì.
:::

## Numeri con lo stesso resto

Il calendario usa i resti della divisione per 7. In generale, i numeri interi che danno resto $r$ dividendo per $m$ sono $r, r + m, r + 2m, \dots$: una progressione aritmetica con $d = m$. Con la @prop:ari-count li contiamo.

::: example ex:ari-remainders (Resto 3)
Quanti sono i numeri $1, 2, \dots, 1000$ che danno resto 3 dividendo per 7?

Sono $3, 10, 17, \dots$. Il più grande entro 1000 è $997 = 7 \cdot 142 + 3$. Quindi l'elenco è $3, 10, \dots, 997$, con $\frac{997 - 3}{7} + 1 = 142 + 1 = 143$ termini.
:::

Alcune progressioni aritmetiche di numeri interi iniziano con molti numeri primi. La successione $5, 11, 17, 23, 29$ ha 5 numeri primi di fila con $d = 6$, e $7, 37, 67, 97, 127, 157$ ne ha 6 con $d = 30$. Ma una fila così si interrompe sempre: l'@exr:ari-primes ti chiede di dimostrare che una progressione aritmetica di numeri interi con $d \ge 1$ non può contenere solo numeri primi. Le note dicono che cosa si sa sui numeri primi in queste progressioni.

::: check chk:ari-uses
1. Le sedie di plastica sono alte 80 cm e ogni sedia aggiunta a una pila aggiunge 6 cm. Quanto è alto una pila di 10 sedie?
2. Si prestano 5000 al 3% annuo di interesse semplice. Scrivi i montanti dopo 1, 2 e 3 anni, e la ragione.
3. In un mese, il giorno 2 è un lunedì. Il giorno 23 è un lunedì? Che giorno della settimana è il 29?
4. Quanti numeri da 1 a 500 danno resto 1 dividendo per 6?
:::
