---
title: "Una formula da una tabella"
source: content/S20-sequences-and-series/09-squares-and-cubes/01-sqc-squares-guess.md
source_hash: "3e3db384"
translator: agent
reviewed_by: ""
---

Scriviamo $P_n$ per la somma dei primi $n$ quadrati:
$$ P_n = 1^2 + 2^2 + \dots + n^2 = \sum_{k=1}^{n} k^2. $$
La lettera P sta per piramide, come quella che apre il capitolo. Poniamo inoltre $P_0 = 0$, la somma vuota. Prima di dimostrare qualsiasi cosa, raccogliamo un po' di numeri e cerchiamo uno schema.

## Una tabella di somme

Ogni somma è la somma precedente più un quadrato in più: $P_n = P_{n-1} + n^2$. Quindi la tabella è facile da costruire. Accanto mettiamo i numeri triangolari $T_n = \frac{n(n + 1)}{2}$ del Capitolo 3.

| $n$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| $n^2$ | 1 | 4 | 9 | 16 | 25 | 36 | 49 | 64 | 81 | 100 |
| $P_n$ | 1 | 5 | 14 | 30 | 55 | 91 | 140 | 204 | 285 | 385 |
| $T_n$ | 1 | 3 | 6 | 10 | 15 | 21 | 28 | 36 | 45 | 55 |

L'ultima colonna risponde alla domanda iniziale: la piramide di 10 strati contiene 385 arance. Ma la tabella non dà una regola per 30 strati. Le somme crescono in fretta, e non è facile vedere uno schema nella riga di $P_n$.

## Dividi per i numeri triangolari

Ogni somma di quadrati è maggiore del numero triangolare che le sta sotto. Di quanto? Dividi:
$$ \frac{P_1}{T_1} = 1, \quad \frac{P_2}{T_2} = \frac53, \quad \frac{P_3}{T_3} = \frac{14}{6} = \frac73, \quad \frac{P_4}{T_4} = \frac{30}{10} = 3 = \frac93, \quad \frac{P_5}{T_5} = \frac{55}{15} = \frac{11}{3}. $$
Scrivili tutti come terzi: $\frac33, \frac53, \frac73, \frac93, \frac{11}{3}$. I numeratori sono i numeri dispari $3, 5, 7, 9, 11$, e per $n$ il numeratore è $2n + 1$. Funziona anche con le altre colonne: $\frac{P_{10}}{T_{10}} = \frac{385}{55} = 7 = \frac{21}{3}$. Nella @fig:sqc-ratio tutti e dieci i rapporti stanno su una retta.

::: figure fig:sqc-ratio {fig=s20-sqc-ratio width=0.6}
I rapporti $\frac{P_n}{T_n}$ da $n = 1$ a $10$. Sono $1, \frac53, \frac73, 3, \dots, 7$ e tutti e dieci i punti stanno sulla retta $y = \frac{2n + 1}{3}$.
:::

Quindi congetturiamo che $P_n = \frac{2n + 1}{3}\,T_n$ per ogni $n$. Con $T_n = \frac{n(n + 1)}{2}$ la congettura diventa
$$ P_n = \frac{n(n + 1)(2n + 1)}{6}. $$
Verificala su una colonna della tabella che non abbiamo usato: per $n = 8$ dà $\frac{8 \cdot 9 \cdot 17}{6} = 204$, e la tabella riporta 204.

## La tabella delle differenze

C'è un secondo modo per trovare la stessa formula, con le differenze del Capitolo 1. Le differenze delle somme sono i quadrati, $P_n - P_{n-1} = n^2$. Le differenze dei quadrati sono i numeri dispari $2n + 1$, e le differenze dei numeri dispari sono tutte uguali a 2. Quindi le terze differenze di $(P_n)$ sono costanti (@fig:sqc-differences).

::: figure fig:sqc-differences {fig=s20-sqc-differences width=0.75}
La tabella delle differenze di $P_0, P_1, \dots, P_7$. Ogni numero è la differenza tra i due numeri che gli stanno sopra. Le prime differenze sono i quadrati, le seconde differenze sono i numeri dispari a partire da 3 e le terze differenze sono tutte 2.
:::

Le seconde differenze costanti danno una formula di secondo grado nel @thm:npt-second. Allo stesso modo, le terze differenze costanti danno una formula di terzo grado: è l'@exr:npt-third del Capitolo 1. Un polinomio di terzo grado $an^3 + bn^2 + cn + d$ ha terze differenze uguali a $6a$, quindi qui $6a = 2$ e $a = \frac13$. Gli altri tre numeri si trovano dalla tabella.

::: example ex:sqc-fit-cubic (Trovare il polinomio di terzo grado)
Sia $P_n = \frac13 n^3 + bn^2 + cn + d$. Da $P_0 = 0$ si ottiene $d = 0$. Da $P_1 = 1$ e $P_2 = 5$ si ottiene
$$ \tfrac13 + b + c = 1, \qquad \tfrac83 + 4b + 2c = 5. $$
Quindi $b + c = \frac23$ e $4b + 2c = \frac73$. Sottraiamo dalla seconda equazione il doppio della prima: $2b = 1$, quindi $b = \frac12$ e $c = \frac16$. Allora
$$ P_n = \frac{n^3}{3} + \frac{n^2}{2} + \frac{n}{6} = \frac{2n^3 + 3n^2 + n}{6} = \frac{n(n + 1)(2n + 1)}{6}, $$
poiché $(n + 1)(2n + 1) = 2n^2 + 3n + 1$. È di nuovo la formula trovata con i rapporti.
:::

::: example ex:sqc-twenty (Venti quadrati)
Il Capitolo 6 si è aperto con la somma $\sum_{k=1}^{20} k^2$. La formula dà $\frac{20 \cdot 21 \cdot 41}{6} = 2870$. Per i 30 strati del venditore, dà $\frac{30 \cdot 31 \cdot 61}{6} = 9455$ arance.
:::

::: pitfall pit:sqc-ten-columns (Dieci colonne non sono una dimostrazione)
Sara vede che la formula funziona per tutte e dieci le colonne della tabella e scrive «quindi vale per ogni $n$». Non è una dimostrazione, come avverte il @pit:npt-few-terms. Dieci colonne si adattano a molte regole: una regola può andare bene per dieci colonne e fallire all'undicesima. Trovare un polinomio di terzo grado che si adatta è una dimostrazione solo se sappiamo che le terze differenze valgono 2 per ogni $n$, e questo richiede la formula $P_n - P_{n-1} = n^2$ per ogni $n$. Nella @sec:sqc-squares-proof diamo dimostrazioni complete.
:::

::: check chk:sqc-squares-guess
1. Calcola $P_{11}$ a partire da $P_{10} = 385$, poi con la formula.
2. Calcola $\frac{P_{12}}{T_{12}}$ con la formula. È $\frac{25}{3}$?
3. Usa la formula per calcolare $1^2 + 2^2 + \dots + 50^2$.
4. 1240 è la somma dei primi $n$ quadrati per qualche $n$? Prova con $n = 15$.
:::
