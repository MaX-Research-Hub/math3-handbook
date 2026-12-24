---
title: Esercizi
source: content/S18-exponentials-and-logarithms/01-doubling/exercises.md
source_hash: "b988e648"
translator: agent
reviewed_by: ""
---

::: exercise exr:dbl-squares {level=1}
Sulla scacchiera di questo capitolo, quanti chicchi ci sono sulla casella 5, sulla casella 12 e sulla casella 20? Quanti chicchi ci sono in totale sulle caselle da 1 a 20?
:::

::: exercise exr:dbl-tables {level=1}
Quali righe crescono o decrescono per un fattore fisso? Per ciascuna, indica il valore iniziale, il fattore e la regola $Q_n = a \cdot b^n$.

(a) 2, 10, 50, 250 (b) 64, 48, 36, 27 (c) 1, 4, 9, 16 (d) 10, 7, 4, 1
:::

::: exercise exr:dbl-factors {level=1}
Indica il fattore di ciascuna variazione e indica se si tratta di crescita o di decadimento.

(a) +12% (b) −12% (c) +200% (d) −2.5%
:::

::: exercise exr:dbl-values {level=1}
Sia $P_n = 3 \cdot 2^n$ e $R_n = 50 \cdot 0.8^n$. Calcola $P_0$, $P_4$ e $P_{10}$, e $R_0$, $R_1$ e $R_3$.
:::

::: exercise exr:dbl-past {level=1}
Una quantità vale $Q(t) = 48 \cdot 2^t$ al tempo $t$ in anni, con $t = 0$ adesso. Calcola $Q(-1)$, $Q(-3)$ e $Q(-4)$. Che cosa significano questi numeri?
:::

::: exercise exr:dbl-fold-metre {level=1}
Un foglio di carta è spesso 0.1 mm. Quanto misura la pila dopo 7 pieghe? Dopo quante pieghe la pila sarà per la prima volta più spessa di 1 m?
:::

::: exercise exr:dbl-half-sum {level=2}
Dimostra che $\frac12 + \frac14 + \dots + \frac{1}{2^n} = 1 - \frac{1}{2^n}$ per ogni numero intero $n \ge 1$. Usa il metodo della @prop:dbl-sum, oppure usa direttamente la @prop:dbl-sum.
:::

::: exercise exr:dbl-triple-sum {level=2}
(a) Dimostra che $1 + 3 + 9 + \dots + 3^{n-1} = \frac{3^n - 1}{2}$.

(b) Sia $b \ne 1$. Dimostra che $1 + b + b^2 + \dots + b^{n-1} = \frac{b^n - 1}{b - 1}$.
:::

::: exercise exr:dbl-two-values {level=2}
Una quantità cresce per un fattore fisso. Dopo 2 passi vale 18, e dopo 5 passi vale 486. Trova il fattore e il valore iniziale.
:::

::: exercise exr:dbl-offers {level=2}
Due lavori pagano 2000 monete al mese nel primo anno. Il lavoro A aggiunge 100 monete allo stipendio mensile ogni anno. Il lavoro B aggiunge il 4% ogni anno. Scrivi lo stipendio mensile nell'anno $n + 1$ per ciascun lavoro. In quale anno il lavoro B paga per la prima volta di più? Usa una calcolatrice.
:::

::: exercise exr:dbl-up-down {level=2}
Un prezzo aumenta del 10% e poi diminuisce del 10%. Un secondo prezzo diminuisce del 10% e poi aumenta del 10%. Confronta i due prezzi finali con quelli iniziali. Poi dimostra che un aumento del $p$ % seguito da una diminuzione del $p$ % porta sempre a un valore inferiore all'iniziale, per $0 < p < 100$.
:::

::: exercise exr:dbl-bernoulli-two {level=2}
Sia $r \ge 0$. Dimostra che $(1 + r)^n \ge 1 + nr + \frac{n(n - 1)}{2} r^2$ per ogni numero intero $n \ge 0$. Passa da $n$ a $n + 1$ come nella dimostrazione della @prop:dbl-bernoulli.
:::

::: exercise exr:dbl-medicine-tenth {level=2}
Il corpo elimina il 30% di un medicinale ogni ora, come nell'@ex:dbl-medicine. Dopo quante ore intere resta meno di un decimo della dose? La risposta dipende dalla dose?
:::

::: exercise exr:dbl-century {level=2}
Gli abitanti di un paese raddoppiano ogni 25 anni. Nel 1900 erano 1 milione di persone. Per quale fattore si moltiplicano in un secolo? Quante persone c'erano nel 2000, e nel 1850, supponendo che la regola valga sempre?
:::

::: exercise exr:dbl-rows {level=3}
(a) Dimostra che la riga $k$ della scacchiera, le caselle da $8k - 7$ a $8k$, contiene $255 \cdot 2^{8(k - 1)}$ chicchi.

(b) Dimostra che l'ultima riga contiene più del 99% di tutto il riso sulla scacchiera.
:::

::: exercise exr:dbl-hanoi {level=3}
Il rompicapo delle torri di Hanoi ha tre perni e $n$ dischi di dimensioni diverse. All'inizio tutti i dischi sono sul primo perno, il più grande in fondo. Una mossa consiste nel portare il disco in cima a un perno su un altro perno, e un disco non può mai essere messo sopra un disco più piccolo. L'obiettivo è portare tutti i dischi sul terzo perno. Sia $M_n$ il numero minimo di mosse. Dimostra che $M_{n+1} = 2M_n + 1$ e deduci che $M_n = 2^n - 1$.
:::

::: exercise exr:dbl-equality {level=3}
Per quali valori di $r \ge -1$ e numeri interi $n \ge 0$ la disuguaglianza di Bernoulli diventa un'uguaglianza, $(1 + r)^n = 1 + nr$? Giustifica la risposta.
:::

::: exercise exr:dbl-slow-factor {level=3}
Usa la @prop:dbl-wins per trovare un numero intero $n$ tale che $1.01^n > 1000n$. Un computer ha trovato che il primo $n$ con questa proprietà è 1424. Perché il tuo $n$ è molto più grande?
:::

::: exercise exr:dbl-squaring {level=3 source=biruni1879}
Intorno all'anno 1000, al-Biruni calcolò il riso sulla scacchiera per elevamento al quadrato. La casella 2 contiene $2$ chicchi, ed elevando al quadrato si ottiene il numero sulla casella 3, poi sulla casella 5, poi sulla casella 9.

(a) Spiega perché elevando al quadrato il numero di chicchi della casella $k$ si ottiene il numero di chicchi della casella $2k - 1$.

(b) Quali caselle raggiunge la catena di elevamenti al quadrato? Quanti elevamenti al quadrato servono per ottenere $2^{64}$, e quindi il totale $2^{64} - 1$?

(c) Il raddoppio ripetuto richiede 63 moltiplicazioni per arrivare a $2^{63}$. Quante moltiplicazioni richiede l'elevamento al quadrato per $2^{63} = 2^{32} \cdot 2^{16} \cdot 2^{8} \cdot 2^{4} \cdot 2^{2} \cdot 2^{1}$?
:::

## Parliamone

1. I notiziari spesso dicono che qualcosa «cresce esponenzialmente» quando cresce in fretta. La crescita rapida coincide con la crescita esponenziale? Trova una quantità che cresce in fretta ma non per un fattore fisso, e una che cresce per un fattore fisso ma lentamente all'inizio.
2. Le ninfee coprono uno stagno. La loro area raddoppia ogni giorno, e il giorno 30 coprono tutto lo stagno. In quale giorno ne coprivano la metà? E un quarto? Perché questa storia sorprende?
3. Progetto: piega un foglio di carta quante volte puoi e misura lo spessore dopo ogni piega con un righello. Confronta i tuoi numeri con $0.1 \cdot 2^n$ mm. Perché le pieghe si fermano?
4. Trova una quantità nella tua vita che decade per un fattore fisso: il calore di una tazza di tè, la carica di un telefono, il prezzo di un'auto usata. Come verificheresti la regola con dei dati?
