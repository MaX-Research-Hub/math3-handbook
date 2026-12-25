---
title: Esercizi
source: content/S10-integers-and-rational-numbers/08-gcd-lcm/exercises.md
source_hash: "e5d19920"
translator: agent
reviewed_by: ""
---

::: exercise exr:gcl-lists {level=1}
Elenca i divisori comuni e trova il massimo comune divisore.

1. 16 e 24.
2. 20 e 45.
3. 14 e 15.
:::

::: exercise exr:gcl-coprime {level=1}
In quali coppie i numeri sono primi tra loro?

1. 9 e 16.
2. 12 e 27.
3. 17 e 51.
4. 25 e 36.
:::

::: exercise exr:gcl-simplify {level=1}
Riduci ogni frazione ai minimi termini.

1. $\tfrac{18}{24}$.
2. $\tfrac{35}{49}$.
3. $\tfrac{48}{72}$.
:::

::: exercise exr:gcl-multiples {level=1}
Trova il minimo comune multiplo.

1. 3 e 5.
2. 6 e 9.
3. 10 e 15.
4. 8 e 16.
:::

::: exercise exr:gcl-add {level=1}
Usa il minimo comune denominatore.

1. $\tfrac{1}{6} + \tfrac{3}{8}$.
2. $\tfrac{5}{6} - \tfrac{3}{10}$.
:::

::: exercise exr:gcl-primes {level=1}
Sia $a = 2^3 \times 3 \times 5^2$ e $b = 2^2 \times 3^3 \times 5$. Trova $\gcd(a, b)$ e $\operatorname{lcm}(a, b)$ come prodotto di fattori primi e come numeri.
:::

::: exercise exr:gcl-subtract {level=1}
Usa la sottrazione, come nella @prop:gcl-subtract, per trovare $\gcd(56, 21)$.
:::

::: exercise exr:gcl-tiles {level=2}
Un pavimento è largo 360 cm e lungo 504 cm. Viene coperto con piastrelle quadrate uguali, senza tagli. Trova il lato della più grande piastrella possibile e il numero di piastrelle.
:::

::: exercise exr:gcl-bags {level=2}
Ana ha 48 matite e 60 gomme. Mette tutto in sacchetti, in modo che ogni sacchetto contenga le stesse cose. Qual è il numero massimo di sacchetti che può fare? Che cosa c'è in ogni sacchetto?
:::

::: exercise exr:gcl-gears {level=2}
Due ingranaggi sono a contatto. Uno ha 12 denti e l'altro ne ha 18. Su un dente di ciascun ingranaggio c'è un segno, e ora i due segni sono a contatto. Quanti giri deve fare ciascun ingranaggio perché i segni tornino a toccarsi?
:::

::: exercise exr:gcl-lights {level=2}
Tre luci lampeggiano ogni 6, 8 e 10 secondi. Ora lampeggiano insieme. Dopo quanti secondi lampeggeranno di nuovo insieme?
:::

::: exercise exr:gcl-product {level=2}
Il massimo comune divisore di $a$ e $b$ è 6, e il loro minimo comune multiplo è 180. Un numero è 36. Trova l'altro numero e controlla la risposta.
:::

::: exercise exr:gcl-euclid {level=2}
Usa l'algoritmo di Euclide con le divisioni.

1. $\gcd(1001, 165)$.
2. $\gcd(299, 247)$.
:::

::: exercise exr:gcl-hard-fraction {level=2}
Riduci $\tfrac{323}{391}$ ai minimi termini. Usa l'algoritmo di Euclide per trovare il massimo comune divisore.
:::

::: exercise exr:gcl-true-false {level=2}
Vero o falso? Dai un motivo o un esempio.

1. $\gcd(a, b)$ non è mai più grande del più piccolo tra $a$ e $b$.
2. $\operatorname{lcm}(a, b)$ è sempre $a \times b$.
3. Se $a$ e $b$ sono entrambi pari, non sono primi tra loro.
4. Due numeri primi sono sempre primi tra loro.
:::

::: exercise exr:gcl-consecutive {level=2}
Usa la @prop:gcl-subtract per dimostrare che due numeri naturali consecutivi, come 20 e 21, sono sempre primi tra loro. Quanto vale $\operatorname{lcm}(20, 21)$?
:::

::: exercise exr:gcl-errors {level=2}
Ogni riga contiene un errore. Trovalo e correggilo.

1. $\gcd(12, 18) = 2^2 \times 3^2 = 36$.
2. $\operatorname{lcm}(4, 10) = 40$.
3. L'algoritmo di Euclide dà $30 = 2 \times 12 + 6$ e $12 = 2 \times 6 + 0$, quindi $\gcd(30, 12) = 0$.
:::

::: exercise exr:gcl-golden {level=3}
1. Usa l'algoritmo di Euclide per dividere un rettangolo di 13 per 8 in quadrati, come nella @fig:gcl-squares. Elenca i lati dei quadrati.
2. Spiega perché il lato dell'ultimo quadrato è $\gcd(13, 8)$.
3. Dividi un rettangolo di 21 per 13 nello stesso modo. Che cosa noti sui lati dei quadrati?
:::

::: exercise exr:gcl-three {level=3}
Per tre numeri, $\gcd(a, b, c)$ è il più grande numero che li divide tutti e tre, e $\operatorname{lcm}(a, b, c)$ è il più piccolo numero maggiore di 0 divisibile per tutti e tre. Vale $\gcd(a, b, c) \times \operatorname{lcm}(a, b, c) = a \times b \times c$? Verifica con 2, 4 e 6, e spiega con gli esponenti.
:::

::: exercise exr:gcl-big-lcm {level=3}
Trova $\operatorname{lcm}(391, 493)$ senza elencare i multipli e senza trovare prima le scomposizioni in fattori primi.
:::

## Parliamone

- In ogni storia, decidi se serve un divisore comune o un multiplo comune: piastrelle su un pavimento, autobus che partono insieme, sacchetti con lo stesso contenuto, ingranaggi. Quale domanda ti aiuta a decidere?
- Quale metodo per trovare $\gcd(a, b)$ preferisci: elenchi, fattori primi o algoritmo di Euclide? Qual è il più veloce per numeri grandi?
- Spiega a un amico perché $\gcd(a, b) = \gcd(a - b, b)$, usando il rettangolo della @fig:gcl-squares.
- Piccolo progetto: trova vicino a te due autobus, treni o luci che si ripetono a intervalli regolari. Calcola quando coincidono e controllalo con un orologio.
