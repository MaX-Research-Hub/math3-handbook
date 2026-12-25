---
title: Soluzioni
source: content/S8-patterns-rules-and-data/02-growing-patterns/solutions.md
source_hash: "ba68a4e1"
translator: agent
reviewed_by: ""
---

::: answer chk:grw-steps
1. Il passo 5 ha una tessera centrale e 4 bracci di 5 tessere: 21 tessere.
2. Il passo 6 ha un punto nel vertice e 2 bracci di 6 punti: 13 punti.
3. Ogni passo aggiunge 3 punti, uno su ogni braccio: 3, 6, 9, 12. Il passo 4 ha 12 punti.
:::

::: answer chk:grw-what-changes
1. $1 + 4 \times 20 = 81$ tessere.
2. $1 + 2 \times 50 = 101$ punti.
3. La croce numero 7 ha $1 + 4 \times 7 = 29$ tessere, e la croce numero 8 ne ha 33. Quindi la croce più grande è la numero 7, e avanza 1 tessera.
:::

::: answer chk:grw-matchsticks
1. Il modo di Ben: $1 + 3 \times 6 = 19$. Il modo di Lan: $4 + 3 \times 5 = 19$.
2. $1 + 3 \times 13 = 40$, quindi con 13 quadrati usa tutti i 40 stecchini. Non ne avanza nessuno.
3. Uno stecchino, e poi 2 stecchini in più per ogni triangolo: $1 + 2 \times 10 = 21$ stecchini.
:::

::: answer chk:grw-square-triangle
1. 1, 4, 9, 16, 25, 36, 49, 64, 81, 100.
2. $20 \times 21 \div 2 = 210$.
3. I numeri triangolari vicini a 50 sono 45 e 55, quindi 50 non è un numero triangolare. 36 è l'8º numero triangolare, perché $8 \times 9 \div 2 = 36$. È anche un numero quadrato: $6 \times 6 = 36$.
:::

::: answer chk:grw-tenth-step
1. La tessera d'angolo resta, e 2 bracci crescono: $1 + 2 \times 10 = 21$ tessere.
2. 7, $1 + 2 \times 10 = 21$ e $1 + 2 \times 30 = 61$.
3. No. Il passo 6 ha $1 + 4 \times 6 = 25$ tessere. Se raddoppi il passo 3, conti la tessera centrale due volte.
:::

::: solution exr:grw-frames
8, 12 e 16 tessere. Il passo 4 è una cornice intorno a un buco di 4 per 4: ha 20 tessere.
:::

::: solution exr:grw-houses
6, 11 e 16 stecchini. Ogni nuova casa aggiunge 5 stecchini, quindi per il passo 4 servono 21 stecchini.
:::

::: solution exr:grw-parts
Il punto nel vertice resta lo stesso. I due bracci crescono: al passo $n$ ogni braccio ha $n$ punti.
:::

::: solution exr:grw-squares-list
1, 4, 9, 16, 25, 36, 49, 64, 81, 100, 121, 144.
:::

::: solution exr:grw-triangles-list
1, 3, 6, 10, 15, 21, 28, 36. Il 5º ha righe di 1, 2, 3, 4 e 5 punti.
:::

::: solution exr:grw-frame-ten
Un modo: le 4 tessere d'angolo restano, e i 4 lati crescono, con $n$ tessere ciascuno al passo $n$. Il passo 10 ha $4 + 4 \times 10 = 44$ tessere.
:::

::: solution exr:grw-houses-twenty
Un modo: 1 parete a sinistra, e 5 stecchini per ogni casa (pavimento, soffitto, parete destra e due stecchini del tetto): $1 + 5 \times 20 = 101$. Un altro modo: la prima casa ha 6 stecchini, e ciascuna delle altre 19 case ne aggiunge 5: $6 + 5 \times 19 = 101$.
:::

::: solution exr:grw-which-frame
I 4 angoli usano 4 tessere, quindi i lati hanno 96 tessere. Ognuno dei 4 lati ha $96 \div 4 = 24$ tessere. È il passo 24.
:::

::: solution exr:grw-ben-double
No. Per una fila di 20 case servono $1 + 5 \times 20 = 101$ stecchini. Due file di 10 case messe una di seguito all'altra hanno una parete in comune: se raddoppi, conti quella parete due volte.
:::

::: solution exr:grw-odd
Questi sono i primi 10 numeri dispari. La loro somma è il 10º numero quadrato, $10 \times 10 = 100$.
:::

::: solution exr:grw-sum-hundred
$100 \times 101 \div 2 = 10100 \div 2 = 5050$.
:::

::: solution exr:grw-stairs
È il numero triangolare con 8 righe: $8 \times 9 \div 2 = 36$ blocchi.
:::

::: solution exr:grw-two-triangles
$10 + 15 = 25$ e $15 + 21 = 36$. Nel quadrato di 4 righe, disegna una linea da vertice a vertice, appena sopra i punti di una diagonale. I punti sulla diagonale e sotto formano una scala di 4 righe, cioè 10 punti. Quelli sopra formano una scala di 3 righe, cioè 6 punti. Quindi $6 + 10 = 16$.
:::

::: solution exr:grw-ladder
Un modo: 2 stecchini stanno in piedi a sinistra, e ogni colonna aggiunge 3 stecchini in orizzontale e 2 in verticale, cioè 5 stecchini. Per 10 sopra 10 servono $2 + 5 \times 10 = 52$ stecchini.
:::

::: solution exr:grw-frame-ways
Il passo 10 è un quadrato di 12 per 12 tessere, cioè 144 tessere, con un buco di 10 per 10, cioè 100 tessere. La cornice ha $144 - 100 = 44$ tessere: lo stesso risultato dell'@exr:grw-frame-ten.
:::

::: solution exr:grw-make
Ci sono molte risposte. In una, 2 tessere restano a sinistra, e 5 colonne accanto a loro crescono, con $n$ tessere in ogni colonna al passo $n$. Il passo 10 ha $2 + 5 \times 10 = 52$ tessere. In un'altra, un rettangolo di 3 righe di 4 tessere resta al centro, e 4 bracci crescono: $12 + 4 \times 10 = 52$.
:::
