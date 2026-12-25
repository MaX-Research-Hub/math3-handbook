---
title: Soluzioni
source: content/S8-patterns-rules-and-data/11-puzzles-with-rules/solutions.md
source_hash: "5c13a42a"
translator: agent
reviewed_by: ""
---

::: answer chk:pzr-squares
1. Ogni linea ha 3 numeri, quindi ogni somma aumenta di 30: $15 + 30 = 45$.
2. $2 + 3 + \dots + 10 = 54$, e $54 \div 3 = 18$. Il numero centrale $m$ dà $54 + 3 \times m = 4 \times 18 = 72$, quindi $3 \times m = 18$ e $m = 6$.
3. No. La @prop:pzr-fifteen mostra che il numero centrale è sempre 5.
:::

::: answer chk:pzr-handshakes
1. $10 \times 9 \div 2 = 45$.
2. Ogni partita è una «stretta di mano» tra due squadre: $8 \times 7 \div 2 = 28$ partite.
3. 7 persone: $7 \times 6 \div 2 = 21$.
:::

::: answer chk:pzr-tricks
1. 17, 34, 30, 15 e $15 - 12 = 3$.
2. Il numero che hai pensato: $n + 3$, poi $2 \times n + 6$, poi $2 \times n$, poi $n$.
3. Cambia «Togli 4» in «Togli 2». Allora ottieni $2 \times n + 8$, poi $n + 4$, e il risultato è 4. Vanno bene anche altri cambiamenti.
:::

::: answer chk:pzr-towers
1. Il doppio di 63, più 1: $2 \times 63 + 1 = 127$ mosse.
2. Una volta sola: passa dal piolo A al piolo C quando i 3 dischi più piccoli sono sul piolo B.
3. Alle mosse dispari 1, 3, 5, 7, 9, 11, 13 e 15.
:::

::: answer chk:pzr-backwards
1. «16, 17». Kim dice il numero vincente 17.
2. Ragiona all'indietro a passi di 3: 21, 18, 15, 12, 9, 6 e 3. Il primo giocatore non può dire 3, quindi vince il secondo giocatore.
3. Ragiona all'indietro a passi di 4: 30, 26, 22, 18, 14, 10, 6 e 2. Gioca per primo e di' «1, 2».
:::

::: solution exr:pzr-fill-a
Le righe sono 8, 1, 6, poi 3, 5, 7, poi 4, 9, 2. Nella riga in alto manca $15 - 8 - 6 = 1$. Le caselle opposte rispetto al centro fanno 10, quindi 9 va in basso al centro e 4 in basso a sinistra. La riga del centro ha 3 e 7.
:::

::: solution exr:pzr-fill-b
La somma è 18, e il centro è 6 (@chk:pzr-squares). Le righe sono 9, 2, 7, poi 4, 6, 8, poi 5, 10, 3. Le caselle opposte rispetto al centro fanno $18 - 6 = 12$.
:::

::: solution exr:pzr-test
No. Le righe e le colonne danno 15. Ma le diagonali danno $3 + 9 + 6 = 18$ e $7 + 9 + 8 = 24$.
:::

::: solution exr:pzr-double
Sì. Ogni somma raddoppia, quindi ogni linea dà 30.
:::

::: solution exr:pzr-six
$6 \times 5 \div 2 = 15$ e $12 \times 11 \div 2 = 66$.
:::

::: solution exr:pzr-chess
$9 \times 8 \div 2 = 36$ partite.
:::

::: solution exr:pzr-hexagon
15 linee, come per 6 persone. Di queste, 6 sono i lati e $15 - 6 = 9$ attraversano la figura.
:::

::: solution exr:pzr-glasses
Prova con la tabella: con 6 ospiti sono 15, con 7 sono 21, con 8 sono 28. Quindi gli ospiti sono 8.
:::

::: solution exr:pzr-twenty
$20 + 5 = 25$, $25 \times 2 = 50$, $50 - 4 = 46$, $46 \div 2 = 23$ e $23 - 20 = 3$.
:::

::: solution exr:pzr-four
$n$, poi $2 \times n$, poi $2 \times n + 8$, poi $n + 4$, e infine 4.
:::

::: solution exr:pzr-ten
Per esempio: pensa a un numero, aggiungi 10, raddoppia, fai la metà e togli il tuo numero. Con una lettera: $n + 10$, poi $2 \times n + 20$, poi $n + 10$, poi 10.
:::

::: solution exr:pzr-eight
5 dischi: 31 mosse. 8 dischi: $2 \times 2 \times \dots \times 2 - 1 = 256 - 1 = 255$ mosse, cioè 255 secondi. 4 minuti sono 240 secondi, quindi sì, ci vuole un po' più di 4 minuti.
:::

::: solution exr:pzr-small
Con 5 dischi servono 31 mosse. Le mosse dispari sono 1, 3, 5, fino a 31: sono 16.
:::

::: solution exr:pzr-pile
Ragiona all'indietro. Se lasci 3 gettoni, l'altro giocatore prende 1 o 2 e tu prendi il resto. Quindi lascia 3, 6 o 9 gettoni. Gioca per primo e prendi 1 gettone per lasciare 9.
:::

::: solution exr:pzr-to-21
In due turni si possono sempre dire 5 numeri. Ragiona all'indietro a passi di 5: 21, 16, 11, 6 e 1. Gioca per primo e di' 1.
:::
