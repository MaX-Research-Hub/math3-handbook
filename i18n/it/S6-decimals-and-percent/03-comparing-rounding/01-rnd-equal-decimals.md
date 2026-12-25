---
title: Zeri in fondo
source: content/S6-decimals-and-percent/03-comparing-rounding/01-rnd-equal-decimals.md
source_hash: "56d23fd0"
translator: agent
reviewed_by: ""
---

Nel Capitolo 2 hai visto che uno zero in fondo a un numero decimale non cambia il numero. In questa sezione vediamo il motivo: è il primo strumento per confrontare i decimali.

## La stessa parte, due nomi

Guarda la @fig:rnd-same-squares. Ogni quadrato è un intero. In (a) il quadrato è diviso in 10 colonne e 3 colonne sono colorate. La parte colorata è 3 decimi, cioè 0.3. In (b) il quadrato è diviso in 100 caselle e 30 caselle sono colorate. La parte colorata è 30 centesimi, cioè 0.30.

::: figure fig:rnd-same-squares {fig=s6-rnd-same-squares width=0.75}
Due quadrati della stessa grandezza. (a) 10 colonne, con 3 colonne colorate: 0.3. (b) 100 caselle, con 30 caselle colorate: 0.30. Le parti colorate sono uguali.
:::

Le parti colorate sono uguali, quindi $0.3 = 0.30$. Ogni colonna di (a) corrisponde a 10 caselle di (b), quindi 3 colonne sono 30 caselle.

Le linee dei numeri nella @fig:rnd-same-line mostrano la stessa cosa. La linea in alto è divisa in decimi, quella in basso è divisa in centesimi. Le due linee hanno la stessa lunghezza. Il punto 0.3 sulla linea in alto sta sopra il punto 0.30 sulla linea in basso.

::: figure fig:rnd-same-line {fig=s6-rnd-same-line width=1}
Due linee dei numeri da 0 a 1 della stessa lunghezza. La linea in alto è divisa in decimi, con un punto a 0.3. La linea in basso è divisa in centesimi, con un punto a 0.30. La linea tratteggiata mostra che i due punti sono nella stessa posizione.
:::

Due decimali che indicano lo stesso numero sono **decimali equivalenti**. Quindi 0.3 e 0.30 sono decimali equivalenti. Lo stesso vale per 0.30 e 0.300, e per 2.5 e 2.50.

::: proposition prop:rnd-end-zeros (Zeri in fondo)
Quando scrivi uno zero in fondo a un decimale, dopo la virgola, ottieni un decimale equivalente. Anche quando togli uno zero in fondo a un decimale, dopo la virgola, ottieni un decimale equivalente.
:::

::: proof (Perché funziona)
Scrivi il decimale come frazione. Per esempio, $0.3 = \frac{3}{10}$ e $0.30 = \frac{30}{100}$. Moltiplica il numeratore e il denominatore di $\frac{3}{10}$ per 10. Ottieni $\frac{30}{100}$, una frazione equivalente (S5, Capitolo 3). Allo stesso modo, $0.30 = \frac{30}{100} = \frac{300}{1000} = 0.300$. Ogni nuovo zero moltiplica il numeratore e il denominatore per 10, quindi la frazione resta la stessa. Nella tabella del valore posizionale, il nuovo zero va in una posizione vuota a destra. Ogni altra cifra resta nella sua posizione, quindi vale come prima.
:::

::: example ex:rnd-write-same (Scrivere con più cifre decimali)
Scrivi 0.7; 4.2 e 6 con due cifre decimali. Scrivi uno zero in fondo a ogni decimale: $0.7 = 0.70$ e $4.2 = 4.20$. Il numero 6 non ha la virgola. Un numero naturale ha una virgola dopo le unità, ma non la scriviamo. Scrivi la virgola e due zeri: $6 = 6.00$.
:::

::: example ex:rnd-same-mass (Due numeri per una massa)
Un sacco di farina ha l'etichetta 1.5 kg. Kim mette il sacco su una bilancia, e la bilancia mostra 1.50 kg. L'etichetta è sbagliata? No. 1.50 è 150 centesimi, e 1.5 è 15 decimi, che sono 150 centesimi. Molte bilance mostrano due cifre decimali, quindi scrivono uno 0 in fondo.
:::

::: pitfall pit:rnd-middle-zero (Solo uno zero in fondo)
Ben dice che 0.35 e 0.305 sono decimali equivalenti, «perché uno zero non cambia il numero». Ma lo zero in 0.305 non è in fondo. È nella posizione dei centesimi, e sposta il 5 nella posizione dei millesimi. $0.35 = 0.350$ è 350 millesimi, e 0.305 è 305 millesimi. Inoltre, uno zero in fondo a un numero naturale lo cambia: 3 e 30 non sono uguali. Solo uno zero in fondo, dopo la virgola, lascia il numero com'è.
:::

::: check chk:rnd-equal
1. Quali di questi sono equivalenti a 0.6: 0.60; 0.06; 0.600; 6.0?
2. Scrivi 2.4; 0.08 e 15 con tre cifre decimali.
3. Su un quadrato da cento, quante caselle colori per 0.7? Usa la tua risposta per spiegare perché $0.7 = 0.70$.
:::
