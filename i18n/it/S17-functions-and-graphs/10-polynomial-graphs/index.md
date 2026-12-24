---
title: "Grafici dei polinomi: estremi, radici e segni"
source: content/S17-functions-and-graphs/10-polynomial-graphs/index.md
source_hash: "5adb36df"
translator: agent
reviewed_by: ""
---

Un cartone di 30 cm per 20 cm diventa una scatola aperta. Si ritaglia un quadrato di lato $x$ cm da ogni angolo e si piegano verso l'alto le quattro linguette. La base della scatola misura $30 - 2x$ per $20 - 2x$ e l'altezza è $x$. Quindi il volume in centimetri cubi è
$$ V(x) = x(30 - 2x)(20 - 2x) = 4x^3 - 100x^2 + 600x. $$
Il ritaglio deve soddisfare $0 < x < 10$, poiché il lato più corto è 20 cm. La @fig:pgr-opening mostra il cartone e il grafico di $V$. Per un ritaglio piccolo la scatola è piatta, e per un ritaglio vicino a 10 la base è stretta. Da qualche parte nel mezzo il volume è massimo.

::: figure fig:pgr-opening {fig=s17-pgr-opening width=1}
(a) Il foglio con i quattro quadrati di lato $x$ agli angoli e le linee di piega. (b) Il grafico di $V(x) = x(30 - 2x)(20 - 2x)$ per $0 \le x \le 10$. Parte da 0, sale fino a un massimo di circa 1056 vicino a $x = 3.9$, e torna a 0 per $x = 10$.
:::

La funzione $V$ è un polinomio di grado 3. In questo capitolo impariamo a tracciare il grafico di qualsiasi polinomio che sappiamo scomporre, senza una tabella di molti valori. Quattro fatti bastano per un buon disegno. Il termine di grado massimo decide i due estremi del grafico. Le radici sono i punti sull'asse $x$. La molteplicità di una radice decide se il grafico attraversa l'asse o lo tocca soltanto. Tra due radici consecutive il segno non cambia. Alla fine del capitolo procediamo al contrario: da un grafico alla sua formula.

::: note {for=teachers}
La Sezione 1 dimostra che il termine di grado massimo decide gli estremi, con un limite esplicito oltre il quale gli altri termini sono trascurabili. La Sezione 2 definisce la molteplicità di una radice e dimostra che è ben definita e che la somma delle molteplicità non supera il grado. Dimostra inoltre che un polinomio mantiene il suo segno vicino a un numero in cui non è nullo. La Sezione 3 dimostra che un prodotto di fattori di primo grado e di fattori di secondo grado senza radici mantiene il suo segno tra radici consecutive, ed enuncia il teorema dei valori intermedi di N1. La Sezione 4 mette insieme i fatti in un metodo per tracciare grafici, e usa le radici doppie di $p(x) - c$ per determinare esattamente alcuni massimi e minimi. La Sezione 5 ricava una formula da un grafico e torna alla scatola. L'espressione «punto di svolta» è usata solo per il disegno; la sua teoria esatta richiede la derivata di N1.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. trovare il comportamento agli estremi di un polinomio dal suo termine di grado massimo, anche in forma scomposta;
2. trovare la molteplicità di una radice e stabilire se il grafico attraversa o tocca l'asse $x$ in quel punto;
3. costruire lo schema dei segni di un polinomio scomposto;
4. tracciare il grafico di un polinomio a partire dai suoi fattori, dalla sua intercetta verticale e dal suo comportamento agli estremi;
5. trovare la formula di un polinomio dal suo grafico e usare il grafico in problemi come quello della scatola.

## Che cosa ti serve

Da S15 servono i polinomi, il loro grado e il loro coefficiente direttore (@def:poly-polynomial, @def:poly-degree), il discriminante (@def:qf-discriminant) e il completamento del quadrato (@prop:cs-general-form). Dal Capitolo 3 servono i polinomi pari e dispari (@prop:eo-polynomial). Dai Capitoli 7-9 servono la divisione per $x - a$ (@thm:pdiv-synthetic), il teorema di Ruffini (@thm:rft-factor), il limite sul numero di radici (@thm:rft-at-most-n) e il teorema delle radici razionali (@thm:rrt-rational-root).
