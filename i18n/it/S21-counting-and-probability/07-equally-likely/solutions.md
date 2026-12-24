---
title: Soluzioni
source: content/S21-counting-and-probability/07-equally-likely/solutions.md
source_hash: "68f7fb58"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:eql-space
1. $\Omega = \{\mathrm{TTT}, \mathrm{TTC}, \mathrm{TCT}, \mathrm{TCC}, \mathrm{CTT}, \mathrm{CTC}, \mathrm{CCT}, \mathrm{CCC}\}$, con $2^3 = 8$ esiti.
2. $\{\mathrm{TTC}, \mathrm{TCT}, \mathrm{CTT}\}$, con probabilità $\frac{3}{8}$.
3. $A \cap B = \{(1, 6)\}$. Inoltre $|A| = 6$ e $|B| = 6$, quindi $|A \cup B| = 6 + 6 - 1 = 11$.
4. «Il dado rosso mostra un numero e il dado blu mostra un altro numero.» La sua probabilità è $\frac{30}{36} = \frac{5}{6}$.
:::

::: answer chk:eql-rules
1. 26 carte rosse e i 2 assi neri: $\frac{28}{52} = \frac{7}{13}$.
2. Sì, nessuna carta di fiori è rossa. La probabilità è $\frac{26 + 13}{52} = \frac{3}{4}$.
3. $P(A \cap B) = 0.6 + 0.5 - 0.8 = 0.3$.
4. $1 - P(\mathrm{CCC}) = 1 - \frac{1}{8} = \frac{7}{8}$.
:::

::: answer chk:eql-counting
1. $\frac{\binom{13}{5}}{\binom{52}{5}} = \frac{1287}{2\,598\,960} \approx 0.0005$.
2. Ci sono $26 \cdot 25 \cdot 24 = 15\,600$ righe equiprobabili, e una sola è CAT. La probabilità è $\frac{1}{15\,600}$.
3. $\frac{\binom{5}{2}}{\binom{8}{2}} = \frac{10}{28} = \frac{5}{14}$.
4. $\frac{365 \cdot 364 \cdot 363 \cdot 362}{365^4} \approx 0.984$.
:::

::: answer chk:eql-model
1. $\{\mathrm{TC}, \mathrm{CT}\}$ su 4 esiti: $\frac{1}{2}$.
2. La somma 4 ha 3 coppie, quindi $\frac{3}{36} = \frac{1}{12}$. Le somme 10, 11 e 12 hanno $3 + 2 + 1 = 6$ coppie, quindi $\frac{6}{36} = \frac{1}{6}$.
3. $0.5 + 0.2 = 0.7$.
4. Per simmetria la decima carta è come la prima: $\frac{13}{52} = \frac{1}{4}$.
:::

## Esercizi

::: solution exr:eql-coin-die
$\Omega = \{(\mathrm{T}, 1), \dots, (\mathrm{T}, 6), (\mathrm{C}, 1), \dots, (\mathrm{C}, 6)\}$, con $2 \cdot 6 = 12$ esiti. L'evento è $\{(\mathrm{T}, 2), (\mathrm{T}, 4), (\mathrm{T}, 6)\}$ e la sua probabilità è $\frac{3}{12} = \frac{1}{4}$.
:::

::: solution exr:eql-banana
$P(\mathrm{A}) = \frac{3}{6} = \frac{1}{2}$, $P(\mathrm{N}) = \frac{2}{6} = \frac{1}{3}$ e $P(\mathrm{B}) = \frac{1}{6}$. Le tre lettere diverse non sono equiprobabili, quindi la risposta non è $\frac{1}{3}$. Gli esiti equiprobabili sono le sei carte.
:::

::: solution exr:eql-card-rules
(a) Incompatibili: $\frac{4 + 4}{52} = \frac{2}{13}$. (b) 26 carte rosse e 12 figure, di cui 6 rosse: $\frac{26 + 12 - 6}{52} = \frac{32}{52} = \frac{8}{13}$. (c) $1 - \frac{13}{52} = \frac{3}{4}$. (d) Una carta di cuori o un asso ha probabilità $\frac{13 + 4 - 1}{52} = \frac{16}{52}$, quindi la risposta è $\frac{36}{52} = \frac{9}{13}$.
:::

::: solution exr:eql-two-dice
(a) Le somme 2, 3 e 4 hanno $1 + 2 + 3 = 6$ coppie: $\frac{6}{36} = \frac{1}{6}$. (b) Nessun sei ha $5 \cdot 5 = 25$ coppie, quindi $1 - \frac{25}{36} = \frac{11}{36}$. (c) Il prodotto è dispari solo quando entrambi i numeri sono dispari, in $3 \cdot 3 = 9$ coppie. Quindi la risposta è $1 - \frac{9}{36} = \frac{3}{4}$.
:::

::: solution exr:eql-numbers
(a) $0.45 + 0.3 - 0.1 = 0.65$. (b) $1 - 0.65 = 0.35$. (c) $P(A) - P(A \cap B) = 0.45 - 0.1 = 0.35$, per la @prop:eql-subset con gli eventi $A \cap B \subseteq A$.
:::

::: solution exr:eql-red-hand
(a) $\frac{\binom{26}{5}}{\binom{52}{5}} = \frac{65\,780}{2\,598\,960} \approx 0.025$. (b) La quinta carta è una delle altre 48 carte, quindi $\frac{48}{2\,598\,960} \approx 0.000\,018$.
:::

::: solution exr:eql-teachers
Solo studenti: $\frac{\binom{7}{3}}{\binom{12}{3}} = \frac{35}{220} = \frac{7}{44} \approx 0.16$. Almeno un insegnante: $1 - \frac{7}{44} = \frac{37}{44}$.
:::

::: solution exr:eql-full-house
Scegli il valore delle tre carte in 13 modi e le tre carte in $\binom{4}{3} = 4$ modi. Poi scegli il valore della coppia tra gli altri 12 valori e le sue due carte in $\binom{4}{2} = 6$ modi. Ci sono quindi $13 \cdot 4 \cdot 12 \cdot 6 = 3744$ full, e la probabilità è $\frac{3744}{2\,598\,960} \approx 0.0014$.
:::

::: solution exr:eql-two-pairs
Scegli i due valori delle coppie come insieme, in $\binom{13}{2} = 78$ modi, le due carte di ogni coppia in $\binom{4}{2}^2 = 36$ modi, e la quinta carta tra le 44 carte degli altri valori. Questo dà $78 \cdot 36 \cdot 44 = 123\,552$ mani, e la probabilità $\frac{123\,552}{2\,598\,960} \approx 0.048$. Il conteggio nella domanda sceglie una prima coppia e una seconda coppia. Conta la mano con due re e due cinque una volta con i re per primi e una volta con i cinque per primi, quindi è due volte troppo grande.
:::

::: solution exr:eql-letter
Dai un nome diverso a ogni lettera: ci sono $6! = 720$ ordini. Unisci $\mathrm{T}_1$ e $\mathrm{T}_2$ in un blocco. Il blocco e le altre 4 lettere hanno $5!$ ordini, e il blocco ha 2 ordini, quindi 240 ordini hanno le due T vicine. La probabilità è $\frac{240}{720} = \frac{1}{3}$. La stessa risposta si ottiene dalle 15 coppie di posizioni per le due T, di cui 5 sono vicine.
:::

::: solution exr:eql-round-table
Ana si siede per prima. Ben occupa una delle altre 7 sedie, ciascuna equiprobabile, e 2 di esse sono accanto ad Ana. La probabilità è $\frac{2}{7} \approx 0.29$. Nella fila di 6 sedie dell'@ex:eql-seats era $\frac{1}{3}$. In una fila di 8 sedie è $\frac{7}{28} = \frac{1}{4}$, minore di $\frac{2}{7}$, perché a un tavolo rotondo ogni sedia ha due vicini, mentre in una fila le due sedie terminali ne hanno solo uno.
:::

::: solution exr:eql-months
Tutti e cinque i mesi sono diversi con probabilità $\frac{12 \cdot 11 \cdot 10 \cdot 9 \cdot 8}{12^5} = \frac{95\,040}{248\,832} \approx 0.382$. Quindi almeno due indicano lo stesso mese con probabilità circa 0.618.
:::

::: solution exr:eql-divisible
Siano $A$, $B$ e $C$ i multipli di 2, 3 e 5. Allora $|A| = 50$, $|B| = 33$, $|C| = 20$, $|A \cap B| = 16$, $|A \cap C| = 10$, $|B \cap C| = 6$ e $|A \cap B \cap C| = 3$. Per il principio di inclusione-esclusione per tre insiemi, l'unione ha $50 + 33 + 20 - 16 - 10 - 6 + 3 = 74$ numeri. La probabilità è 0.74.
:::

::: solution exr:eql-lower-bound
Per il @thm:eql-union, $P(A \cap B) = P(A) + P(B) - P(A \cup B)$, e $P(A \cup B) \le 1$. Quindi $P(A \cap B) \ge P(A) + P(B) - 1$. Per il sondaggio, almeno $0.7 + 0.6 - 1 = 0.3$, quindi almeno il 30% ama tutti e due. Può essere proprio il 30%: succede se ogni studente ama la musica o lo sport.
:::

::: hint exr:eql-socks
Conta il complementare: quattro calzini di quattro colori diversi. Prima scegli i quattro colori, poi un calzino per ciascuno.
:::

::: solution exr:eql-socks
Ci sono $\binom{12}{4} = 495$ gruppi di 4 calzini. Senza nessun paio, scegli 4 dei 6 colori in $\binom{6}{4} = 15$ modi e uno dei 2 calzini di ogni colore in $2^4 = 16$ modi: 240 gruppi. Quindi la probabilità di avere almeno un paio è $1 - \frac{240}{495} = \frac{255}{495} = \frac{17}{33} \approx 0.52$.
:::

::: hint exr:eql-your-birthday
Con $n$ altre persone, nessuno ha il tuo compleanno con probabilità $\left(\frac{364}{365}\right)^n$. Prova dei valori di $n$ con una calcolatrice.
:::

::: solution exr:eql-your-birthday
Serve $1 - \left(\frac{364}{365}\right)^n > \frac{1}{2}$, cioè $\left(\frac{364}{365}\right)^n < \frac{1}{2}$. Una calcolatrice dà $\left(\frac{364}{365}\right)^{252} \approx 0.5009$ e $\left(\frac{364}{365}\right)^{253} \approx 0.4995$, quindi servono $n = 253$ altre persone. Nel problema del compleanno due persone qualsiasi possono avere lo stesso compleanno, e 23 persone formano 253 coppie. Qui contano solo le coppie che ti riguardano, e te ne servono 253. In tutti e due i casi servono circa 253 possibilità di coincidenza.
:::

::: hint exr:eql-ranks
Scegli 5 valori diversi come insieme, poi una delle 4 carte di ogni valore.
:::

::: solution exr:eql-ranks
Ci sono $\binom{13}{5} = 1287$ gruppi di 5 valori, e $4^5 = 1024$ modi per scegliere una carta di ogni valore. Quindi $1287 \cdot 1024 = 1\,317\,888$ mani hanno 5 valori diversi. Questo è più della metà di $2\,598\,960$, perché $2 \cdot 1\,317\,888 = 2\,635\,776 > 2\,598\,960$. La probabilità è circa 0.507.
:::

::: hint exr:eql-more-heads
Anna ha una moneta in più di Bob. Dimostra che esattamente uno tra gli eventi «Anna ha più teste di Bob» e «Anna ha più croci di Bob» si verifica. Poi scambia teste e croci su tutte le monete.
:::

::: solution exr:eql-more-heads
Supponiamo che Anna abbia $a$ teste e Bob $b$ teste. Allora Anna ha $n + 1 - a$ croci e Bob $n - b$ croci. Anna ha più croci esattamente quando $n + 1 - a > n - b$, cioè quando $a \le b$. Quindi «più teste» ($a > b$) e «più croci» ($a \le b$) sono complementari: esattamente uno dei due si verifica. Ora trasforma ogni testa in croce e ogni croce in testa, su tutte le $2n + 1$ monete. Questo mette in corrispondenza biunivoca gli esiti, e le monete sono equilibrate, quindi gli esiti corrispondenti hanno la stessa probabilità. Ogni esito in cui Anna ha più teste corrisponde a un esito in cui ha più croci, e viceversa. Quindi i due eventi hanno la stessa probabilità, e poiché sono complementari, ciascuno ha probabilità $\frac{1}{2}$.
:::
