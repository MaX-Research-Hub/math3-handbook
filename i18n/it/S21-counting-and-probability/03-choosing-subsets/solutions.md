---
title: Soluzioni
source: content/S21-counting-and-probability/03-choosing-subsets/solutions.md
source_hash: "7be5aef7"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:cmb-order
1. No. Un gruppo di 4 studenti è lo stesso gruppo in qualsiasi ordine.
2. Sì. Ana come capitano e Bo come vicecapitano è diverso da Bo come capitano e Ana come vicecapitano.
3. No. Lo studente risponde allo stesso insieme di 3 domande.
4. Sì. Le visite avvengono una dopo l'altra, quindi due ordini sono due piani diversi.
:::

::: answer chk:cmb-formula
1. $\{A, B, C\}$, $\{A, B, D\}$, $\{A, C, D\}$, $\{B, C, D\}$. Sono 4, uno per ogni lettera che viene esclusa.
2. $\binom{8}{3} = \frac{8 \cdot 7 \cdot 6}{6} = 56$ e $\binom{12}{2} = \frac{12 \cdot 11}{2} = 66$.
3. $\binom{20}{4} = \frac{20 \cdot 19 \cdot 18 \cdot 17}{24} = 4845$.
4. SNNSSN corrisponde a $\{1, 4, 5\}$ e $\{2, 3\}$ corrisponde a NSSNNN.
:::

::: answer chk:cmb-symmetry
1. $\binom{50}{48} = \binom{50}{2} = 1225$ e $\binom{15}{12} = \binom{15}{3} = 455$.
2. Scegliere i 7 ingredienti equivale a scegliere i 3 ingredienti che escludi. Quindi ci sono $\binom{10}{7} = \binom{10}{3} = 120$ modi.
3. $1 + 5 + 10 + 10 + 5 + 1 = 32 = 2^5$.
4. Per $n = 7$, i numeri $k$ e $7 - k$ hanno parità diversa, e $\binom{7}{k} = \binom{7}{7 - k}$. Quindi i sottoinsiemi con un numero dispari di elementi sono tanti quanto quelli con un numero pari. Insieme sono $2^7 = 128$, quindi sono 64 per tipo.
:::

::: answer chk:cmb-mixed
1. $\binom{8}{3} \binom{7}{2} = 56 \cdot 21 = 1176$.
2. $\binom{10}{2} = 45$ segmenti e $\binom{10}{3} = 120$ triangoli.
3. Ci sono $\binom{12}{2} = 66$ segmenti tra due vertici, e 12 di essi sono lati. Quindi ci sono 54 diagonali.
4. $2 \binom{6}{2} = 2 \cdot 15 = 30$ e $6 \binom{5}{1} = 6 \cdot 5 = 30$.
:::

::: answer chk:cmb-stars
1. $\binom{5 + 2}{2} = \binom{7}{2} = 21$.
2. $\binom{4}{2} = 6$.
3. $\binom{8 + 3}{3} = \binom{11}{3} = 165$.
4. Dividere 10 pagnotte tra 3 tipi: $\binom{12}{2} = 66$.
:::

## Esercizi

::: solution exr:cmb-compute
$\binom{7}{3} = 35$, $\binom{9}{0} = 1$, $\binom{11}{9} = \binom{11}{2} = 55$ e $\binom{20}{1} = 20$.
:::

::: solution exr:cmb-books
(a) L'ordine non conta: $\binom{9}{3} = 84$. (b) L'ordine sullo scaffale conta: $9 \cdot 8 \cdot 7 = 504$. Nota che $504 = 84 \cdot 3!$.
:::

::: solution exr:cmb-choir
$\binom{12}{5} = 792$.
:::

::: solution exr:cmb-handshakes
Una stretta di mano è un insieme di 2 persone, quindi ci sono $\binom{20}{2} = 190$.
:::

::: solution exr:cmb-bits
Una stringa è determinata dalle 3 posizioni delle cifre 1, quindi ci sono $\binom{8}{3} = 56$.
:::

::: solution exr:cmb-toppings
$\binom{8}{3} = 56$ pizze hanno esattamente 3 ingredienti. Con al massimo 3 ingredienti si ha $\binom{8}{0} + \binom{8}{1} + \binom{8}{2} + \binom{8}{3} = 1 + 8 + 28 + 56 = 93$.
:::

::: solution exr:cmb-committee
$\binom{8}{3} \binom{6}{2} = 56 \cdot 15 = 840$. Con almeno 4 donne, il comitato ha 4 donne e 1 uomo oppure 5 donne: $\binom{8}{4} \binom{6}{1} + \binom{8}{5} = 70 \cdot 6 + 56 = 476$.
:::

::: solution exr:cmb-two-pairs
I valori delle due coppie formano un insieme, perché le due coppie hanno lo stesso ruolo: $\binom{13}{2} = 78$ modi. Per ogni coppia si prendono 2 delle 4 carte del suo valore: $6 \cdot 6 = 36$ modi. L'ultima carta è una qualsiasi delle $52 - 8 = 44$ carte degli altri 11 valori. Quindi ci sono $78 \cdot 36 \cdot 44 = 123\,552$ mani.
:::

::: solution exr:cmb-points
Una retta per due dei punti non contiene un terzo punto, quindi le rette corrispondono alle coppie di punti: $\binom{12}{2} = 66$. Ogni insieme di tre punti è l'insieme dei vertici di un triangolo: $\binom{12}{3} = 220$.
:::

::: solution exr:cmb-diagonals
Ci sono $\binom{n}{2} = \frac{n (n - 1)}{2}$ segmenti tra due vertici, e $n$ di essi sono lati. Quindi ci sono $\frac{n (n - 1)}{2} - n = \frac{n (n - 3)}{2}$ diagonali. Da $n (n - 3) = 70 = 10 \cdot 7$ si ricava $n = 10$.
:::

::: solution exr:cmb-pairs
La persona il cui nome viene prima in ordine alfabetico ha 5 opzioni per un partner. Delle 4 persone rimanenti, quella il cui nome viene prima ha 3 opzioni. Le ultime due persone formano l'ultima coppia. Quindi ci sono $5 \cdot 3 \cdot 1 = 15$ modi.
:::

::: solution exr:cmb-sweets
Prima dai 2 dolci a ogni bambino. Poi distribuisci liberamente gli altri 4 dolci tra i 4 bambini: $\binom{4 + 3}{3} = \binom{7}{3} = 35$ modi.
:::

::: hint exr:cmb-gaps
Scrivi il sottoinsieme come $a < b < c$. Considera i numeri $a$, $b - 1$ e $c - 2$.
:::

::: solution exr:cmb-gaps
Sia $a < b < c$ un sottoinsieme senza due numeri consecutivi, quindi $b \ge a + 2$ e $c \ge b + 2$. Allora $a < b - 1 < c - 2$ sono tre numeri distinti da 1 a 8. Viceversa, per tre numeri $x < y < z$ da 1 a 8, i numeri $x$, $y + 1$, $z + 2$ formano un sottoinsieme del tipo giusto. Questa corrispondenza è biunivoca, quindi la risposta è $\binom{8}{3} = 56$.
:::

::: hint exr:cmb-boys-girls
Una coppia di studenti è formata da due ragazzi, due ragazze, oppure un ragazzo e una ragazza.
:::

::: solution exr:cmb-boys-girls
La classe ha $m + n$ studenti, quindi ha $\binom{m + n}{2}$ coppie. Dividi le coppie in tre casi. Ci sono $\binom{m}{2}$ coppie di due ragazzi e $\binom{n}{2}$ coppie di due ragazze. Una coppia di un ragazzo e una ragazza è determinata dal ragazzo, $m$ modi, e dalla ragazza, $n$ modi, quindi ci sono $mn$ coppie di questo tipo. I casi non si sovrappongono, quindi per il @thm:mpr-addition i due conteggi coincidono.
:::

::: hint exr:cmb-dice
Un risultato è determinato da quanti dadi mostrano 1, quanti mostrano 2, e così via fino a 6.
:::

::: solution exr:cmb-dice
Un risultato è un elenco $(x_1, \dots, x_6)$ di numeri interi $x_j \ge 0$ con somma 3, dove $x_j$ dadi mostrano il numero $j$. Per il @thm:cmb-stars con $n = 3$ e $k = 6$ ci sono $\binom{8}{5} = 56$ risultati.
:::

::: hint exr:cmb-weighted-sum
Un club ha $n$ membri. Conta i comitati di qualsiasi dimensione in cui un membro è il presidente. Usa la @prop:cmb-chair, oppure scegli prima il presidente.
:::

::: solution exr:cmb-weighted-sum
Conta le coppie (comitato, presidente), dove un comitato è un sottoinsieme di $k \ge 1$ degli $n$ membri e il presidente è uno dei suoi membri. Per ogni $k$ ci sono $k \binom{n}{k}$ coppie di questo tipo, quindi il totale è la somma a sinistra. Ora scegli prima il presidente, in $n$ modi. Gli altri membri del comitato formano un qualsiasi sottoinsieme delle $n - 1$ persone rimanenti, e per il @thm:mpr-subsets ci sono $2^{n - 1}$ sottoinsiemi. Quindi il totale è anche $n \cdot 2^{n - 1}$.
:::
