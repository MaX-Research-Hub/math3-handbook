---
title: Soluzioni
source: content/A1-linear-algebra/02-systems/solutions.md
source_hash: "053c1f20"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:two-pictures
1. $x \begin{bmatrix} 2 \\ 1 \end{bmatrix} + y \begin{bmatrix} 1 \\ -1 \end{bmatrix} = \begin{bmatrix} 5 \\ 1 \end{bmatrix}$. Sommando le due equazioni si ottiene $3x = 6$, quindi $x = 2$ e $y = 1$: $2(2, 1) + 1(1, -1) = (5, 1)$.
2. La seconda equazione, dimezzata, è $x + 2y = 2.5$, quindi le due rette sono parallele e distinte. Non esiste soluzione.
3. Per colonne: $1 \cdot (1, 0) + 1 \cdot (0, 1) + 1 \cdot (2, -1) = (3, 0)$. Per righe: $(1, 0, 2) \cdot (1, 1, 1) = 3$ e $(0, 1, -1) \cdot (1, 1, 1) = 0$. Entrambi danno $(3, 0)$.
4. $3x - y = 0$ e $x + 2 = y$ sono lineari. $xy = 1$ e $x + 1/y = 2$ non lo sono.
:::

::: answer chk:elimination
1. $R_2 \to R_2 - 2R_1$ dà $-3y = -3$, quindi $y = 1$, e poi $2x = 5 - 1$, quindi $x = 2$.
2. $R_3 \to R_3 + 4R_1$.
3. Non è uno dei tre tipi, ma è $R_1 \to 2R_1$ seguito da $R_1 \to R_1 + R_2$, due operazioni per righe. Quindi non modifica l'insieme delle soluzioni.
4. $z = 2$, poi $y = 1 + z = 3$, poi $x = 2 - y - z = -3$.
:::

::: answer chk:row-reduction
1. Sì. Le colonne pivot sono la 1 e la 3.
2. $R_2 \to R_2 - 2R_1$ dà la riga $(0, 0, 1)$, e $R_1 \to R_1 - 3R_2$ dà $(1, 2, 0)$. La forma ridotta è $\left[\begin{smallmatrix} 1 & 2 & 0 \\ 0 & 0 & 1 \end{smallmatrix}\right]$ e il rango è 2.
3. $x_1$ è la variabile pivot e $x_2$, $x_3$ sono libere: $\mathbf{s}_2 = (-2, 1, 0)$ e $\mathbf{s}_3 = (1, 0, 1)$.
4. $5 - 3 = 2$.
:::

::: answer chk:solution-sets
1. $x_3$ è libera, $x_1 = 2 - 4x_3$ e $x_2 = 3 + x_3$, quindi $\mathbf{x} = (2, 3, 0) + x_3(-4, 1, 1)$.
2. $R_2 \to R_2 - 2R_1$ dà $0 = h - 6$. Il sistema è compatibile esattamente quando $h = 6$.
3. Sì: $4 + 0 - 1 = 3$ e $4 - 0 - 3 = 1$. È il punto con $z = -1$.
4. Infinite. Il sistema omogeneo ha $6 - 4 = 2$ soluzioni speciali.
:::

::: answer chk:homogeneous
1. $x_1 = x_2 - 2x_3 + x_4$ con $x_2$, $x_3$, $x_4$ libere: $\mathbf{s}_2 = (1, 1, 0, 0)$, $\mathbf{s}_3 = (-2, 0, 1, 0)$, $\mathbf{s}_4 = (1, 0, 0, 1)$.
2. Sì, per il @cor:more-unknowns: 3 incognite e 2 equazioni. La forma ridotta è $\left[\begin{smallmatrix} 1 & 0 & -1 \\ 0 & 1 & 2 \end{smallmatrix}\right]$, e la soluzione speciale è $(1, -2, 1)$.
3. $A(\mathbf{x} + \mathbf{y}) = \mathbf{0} + \mathbf{b} = \mathbf{b}$, quindi risolve $A\mathbf{x} = \mathbf{b}$.
4. $R_2 \to R_2 - kR_1$ dà $(4 - k^2)y = 0$. C'è una soluzione non nulla esattamente quando $k^2 = 4$, cioè $k = 2$ o $k = -2$.
:::

::: answer chk:networks
1. $2I_1 - 2I_3 = 8$. È l'equazione della maglia di sinistra meno quella della maglia di destra, quindi ogni soluzione di quelle due la soddisfa; aggiunta al sistema si riduce a una riga nulla e il rango resta 3.
2. No. Con $x_4 = 0$ la soluzione generale dà $x_2 = -200$, un flusso negativo su una strada a senso unico.
3. L'idrogeno dà $2x_1 = 2x_3$ e l'ossigeno $2x_2 = x_3$, quindi $2\,\mathrm{H_2} + \mathrm{O_2} \to 2\,\mathrm{H_2O}$.
4. Ogni elemento dà un'equazione, quindi il sistema è omogeneo con 3 equazioni in 5 incognite, e si applica il @cor:more-unknowns.
:::

::: answer chk:cost
1. Cinque: il moltiplicatore $c/a$, poi $d - (c/a)b$ (due operazioni) e $f - (c/a)e$ (due).
2. Con quattro volte tante equazioni il costo è circa $4^3 = 64$ volte tanto: circa 6.4 secondi.
3. L'elemento $-3$, quello di valore assoluto massimo nella colonna 1.
4. Sottraendo si ottiene $0.01y = 0.02$, quindi $y = 2$ e $x = 0$. Una variazione di $0.01$ nei dati ha spostato la soluzione da $(1, 1)$ a $(0, 2)$.
:::

## Esercizi

::: solution exr:two-by-two
(a) $R_2 \to R_2 - 2R_1$ dà $-7y = -7$, quindi $y = 1$, e $x = 5 - 3y = 2$. Verifica: $2 + 3 = 5$ e $4 - 1 = 3$.

(b) $R_2 \to R_2 - \frac{3}{2}R_1$ dà $(5 - 6)y = 7 - 9$, quindi $y = 2$, e $2x = 6 - 4y = -2$, quindi $x = -1$. Verifica: $-2 + 8 = 6$ e $-3 + 10 = 7$.

(c) Immagine per righe: la retta $x + 3y = 5$ per $(5, 0)$ e $(2, 1)$, e la retta $2x - y = 3$ per $(0, -3)$ e $(2, 1)$; si intersecano in $(2, 1)$. Immagine per colonne: le colonne $(1, 2)$ e $(3, -1)$, e $2(1, 2) + 1(3, -1) = (5, 3)$, il secondo membro.
:::

::: solution exr:three-by-three
$R_2 \to R_2 - 2R_1$ dà $(0, 1, 1 \mid 2)$ e $R_3 \to R_3 + R_1$ dà $(0, 3, 5 \mid 12)$. Poi $R_3 \to R_3 - 3R_2$ dà $(0, 0, 2 \mid 6)$. Sostituzione all'indietro: $z = 3$, $y = 2 - z = -1$, $x = 3 - 2y - z = 2$. La soluzione è $(2, -1, 3)$; verifica la terza equazione: $-2 - 1 + 12 = 9$.
:::

::: solution exr:which-echelon
(a) Forma a scala ridotta, colonne pivot 1 e 2. (b) Forma a scala ma non ridotta: il pivot nella colonna 2 è 2, non 1, e il 4 sopra di esso non è 0; colonne pivot 1 e 2. (c) Nessuna delle due: l'elemento principale della riga 2 è a sinistra di quello della riga 1. (d) Nessuna delle due: una riga nulla sta sopra una riga non nulla. (e) Forma a scala ridotta, colonne pivot 1 e 3. (f) Forma a scala ridotta senza pivot; il suo rango è 0.
:::

::: solution exr:reduce-and-solve
$R_2 \to R_2 - 2R_1$ dà $(0, 0, 3 \mid 3)$, $R_2 \to \frac{1}{3}R_2$ dà $(0, 0, 1 \mid 1)$, e $R_1 \to R_1 + R_2$ dà $(1, 2, 0 \mid 2)$. Le variabili pivot sono $x_1$ e $x_3$, e $x_2$ è libera. Le soluzioni sono $(2 - 2t, t, 1)$ per ogni numero $t$, cioè $(2, 0, 1) + t(-2, 1, 0)$.
:::

::: solution exr:read-solution-sets
(a) Esattamente una: $(3, -1, 2)$. (b) Nessuna: l'ultima riga dice $0 = 1$. (c) Infinite: $x_2$ è libera, e $\mathbf{x} = (2, 0, 5, -1) + t(3, 1, 0, 0)$. (d) Il sistema è omogeneo con $x_3$ libera: $\mathbf{x} = t(1, -2, 1)$, infinite.
:::

::: solution exr:special-solutions
$R_2 \to R_2 - 2R_1$ dà $(0, 0, 1, 3)$, e la matrice $\left[\begin{smallmatrix} 1 & 2 & 0 & -1 \\ 0 & 0 & 1 & 3 \end{smallmatrix}\right]$ è già ridotta. Il rango è 2, le variabili libere sono $x_2$ e $x_4$, e $\mathbf{s}_2 = (-2, 1, 0, 0)$, $\mathbf{s}_4 = (1, 0, -3, 1)$. Verifica: $A\mathbf{s}_2 = -2(1, 2) + (2, 4) = \mathbf{0}$ e $A\mathbf{s}_4 = (1, 2) - 3(0, 1) + (-1, 1) = \mathbf{0}$.
:::

::: solution exr:parameter-two
$R_2 \to R_2 - 4R_1$ dà $(8 - 4h)y = k - 8$. Se $h \ne 2$, $y = (k - 8)/(8 - 4h)$ e c'è esattamente una soluzione: le rette hanno pendenze diverse. Se $h = 2$ e $k = 8$, la seconda equazione è 4 volte la prima, le due rette coincidono, e ci sono infinite soluzioni. Se $h = 2$ e $k \ne 8$, l'ultima riga dice $0 = k - 8 \ne 0$: le rette sono parallele e distinte, e non c'è soluzione.
:::

::: solution exr:parameter-three
$R_2 \to R_2 - R_1$ dà $(a - 1)y + (1 - a)z = 0$, e $R_3 \to R_3 - aR_1$ dà $(1 - a)y + (1 - a^2)z = 1 - a$.

Se $a = 1$, tutte e tre le equazioni sono $x + y + z = 1$: un solo piano, e infinite soluzioni.

Se $a \ne 1$, dividi la nuova seconda riga per $a - 1$ e la terza per $1 - a$: $y - z = 0$ e $y + (1 + a)z = 1$. Sottraendo si ottiene $(2 + a)z = 1$. Se $a = -2$ questo dice $0 = 1$, e non c'è soluzione. Altrimenti $z = 1/(a + 2)$, $y = z$, e $x = 1 - y - az = 1 - (1 + a)/(a + 2) = 1/(a + 2)$. Quindi per $a \ne 1$ e $a \ne -2$ l'unica soluzione è $x = y = z = 1/(a + 2)$; verifica la prima equazione: $(2 + a)/(a + 2) = 1$.
:::

::: solution exr:balance
(a) Ferro: $x_1 = 2x_3$. Ossigeno: $2x_2 = 3x_3$. La variabile libera è $x_3$; con $x_3 = 2$ si ottiene $x_1 = 4$ e $x_2 = 3$: $4\,\mathrm{Fe} + 3\,\mathrm{O_2} \to 2\,\mathrm{Fe_2O_3}$.

(b) Carbonio: $2x_1 = x_3$. Idrogeno: $6x_1 = 2x_4$. Ossigeno: $2x_2 = 2x_3 + x_4$. Con $x_1 = t$: $x_3 = 2t$, $x_4 = 3t$ e $x_2 = \frac{7}{2}t$. I numeri interi più piccoli si ottengono con $t = 2$: $2\,\mathrm{C_2H_6} + 7\,\mathrm{O_2} \to 4\,\mathrm{CO_2} + 6\,\mathrm{H_2O}$. Verifica l'ossigeno: $14 = 8 + 6$.
:::

::: solution exr:interpolation
(a) Le condizioni sono $a + b + c = 2$, $a + 2b + 4c = 3$, $a + 3b + 9c = 6$. $R_2 \to R_2 - R_1$ dà $(0, 1, 3 \mid 1)$, $R_3 \to R_3 - R_1$ dà $(0, 2, 8 \mid 4)$, e $R_3 \to R_3 - 2R_2$ dà $(0, 0, 2 \mid 2)$. Quindi $c = 1$, $b = 1 - 3c = -2$, $a = 2 - b - c = 3$, e la parabola è $y = 3 - 2x + x^2$.

(b) Una soluzione $(a, b, c)$ del sistema omogeneo rende $p(x) = a + bx + cx^2$ nulla nei tre numeri distinti $x_1$, $x_2$, $x_3$. Se $c \ne 0$, $p$ ha grado 2 e al massimo due zeri; se $c = 0$ e $b \ne 0$, $p$ ha un solo zero; se $b = c = 0$, allora $p = a$ e $a = 0$. Quindi $c = 0$, poi $b = 0$, poi $a = 0$: solo la soluzione banale. Per il @thm:rank-nullity la matrice $3 \times 3$ del sistema non ha variabili libere, quindi ha rango 3. Per la fine della @sec:homogeneous il sistema ha allora esattamente una soluzione per ogni secondo membro, cioè per ogni scelta delle tre altezze.

(c) Il test del pacchetto Go contiene questo sistema e verifica la forma ridotta con $(3, -2, 1)$ nell'ultima colonna.
:::

::: solution exr:consistency-condition
$R_2 \to R_2 - 2R_1$ e $R_3 \to R_3 - 3R_1$ danno le righe $(0, 1 \mid b_2 - 2b_1)$ e $(0, 1 \mid b_3 - 3b_1)$, e $R_3 \to R_3 - R_2$ dà $(0, 0 \mid b_3 - b_2 - b_1)$. Il sistema ha una soluzione esattamente quando $b_3 = b_1 + b_2$. Per $(1, 1, 2)$ sì: $y = b_2 - 2b_1 = -1$ e $x = b_1 - 2y = 3$. Per $(1, 1, 1)$ no. Nell'immagine per colonne, le due colonne $(1, 2, 3)$ e $(2, 5, 7)$ soddisfano entrambe la regola «terzo elemento = primo + secondo», quindi tutte le loro combinazioni stanno nel piano $b_3 = b_1 + b_2$, e il secondo membro deve giacere in quel piano.
:::

::: solution exr:roundabout
Incrocio $A$: $300 + x_3 = x_1$. Incrocio $B$: $x_1 = x_2 + 100$. Incrocio $C$: $x_2 = x_3 + 200$. La matrice completa di $x_1 - x_3 = 300$, $x_1 - x_2 = 100$, $x_2 - x_3 = 200$ si riduce, con $R_2 \to R_2 - R_1$, $R_2 \to -R_2$ e $R_3 \to R_3 - R_2$, a

$$ \left[\begin{array}{rrr|r} 1 & 0 & -1 & 300 \\ 0 & 1 & -1 & 200 \\ 0 & 0 & 0 & 0 \end{array}\right]. $$

Con $x_3 = t$, i flussi sono $(300 + t, 200 + t, t)$. I flussi non possono essere negativi, quindi $t \ge 0$, e i flussi minimi sono 300, 200 e 0 auto all'ora, tutti a $t = 0$. La soluzione speciale $(1, 1, 1)$ è il traffico che gira intorno al triangolo.
:::

::: hint exr:reversible
(a) Tratta i tre tipi uno alla volta. Per $R_i \to R_i + cR_j$, la riga $j$ non cambia, quindi $R_i \to R_i - cR_j$ sottrae ciò che è stato aggiunto. (b) Riflessiva: la sequenza vuota. Simmetrica: annulla i passi nell'ordine opposto, come in (a). Transitiva: una sequenza dopo l'altra. (c) Prova $c = -1$ sul sistema $x = 1$, $y = 2$.
:::

::: hint exr:more-unknowns-induction
Parti da $m = 0$: senza equazioni, ogni vettore non nullo è una soluzione. Nel passo induttivo, se nessuna equazione contiene $x_1$, il vettore $(1, 0, \dots, 0)$ è una soluzione. Altrimenti sposta in cima un'equazione con $a_{11} \ne 0$ e sottraila, moltiplicata per $a_{i1}/a_{11}$, dall'equazione $i$. Le ultime $m - 1$ equazioni non contengono più $x_1$: formano un sistema omogeneo nelle $n - 1$ incognite $x_2, \dots, x_n$, con $n - 1 > m - 1$. Prendi la sua soluzione non nulla dall'ipotesi induttiva e risolvi la prima equazione rispetto a $x_1$. Verifica che il risultato risolva il sistema originale.
:::

::: hint exr:all-rref-2x3
Le colonne pivot sono al massimo due tra le colonne 1, 2, 3. C'è un insieme senza colonne, tre con una colonna e tre con due colonne, quindi sette forme in tutto. Per ogni forma, gli elementi non costretti a essere 0 o 1 si trovano a destra di un pivot, in una colonna senza pivot.
:::

::: hint exr:one-for-all
Per il @thm:solution-structure, esattamente una soluzione per $\mathbf{b}$ significa che $A\mathbf{x} = \mathbf{0}$ ha solo $\mathbf{0}$. Usa il @thm:rank-nullity per trovare il rango, poi il @cor:consistency per $\mathbf{c}$. Per una matrice $3 \times 2$, prova $\mathbf{b} = \mathbf{0}$ e una matrice la cui ultima riga è nulla.
:::

::: hint exr:lights-out
(a) Ogni pressione aggiunge 1, modulo 2, alle luci che tocca, e l'addizione non dipende dall'ordine. (b) La colonna $j$ di $A$ ha un 1 alla luce $j$ e a ciascuna delle sue vicine; $A$ è simmetrica. (c) Adatta `RREFRat` a numeri modulo 2, dove un pivot è qualsiasi elemento uguale a 1 e sottrarre una riga equivale ad aggiungerla. Dovresti trovare rango 23 e due soluzioni speciali. Una scacchiera $\mathbf{b}$ si può spegnere esattamente quando $[A \mid \mathbf{b}]$ ha anch'essa rango 23. Poiché $A$ è simmetrica, questo accade esattamente quando $\mathbf{b}$ ha un numero pari di luci accese per ciascuna delle due soluzioni speciali. (d) Conta le scacchiere che superano entrambi i test.
:::

::: hint exr:gauss-jordan-count
Per il pivot della colonna $k$, sia $j = n - k + 1$ il numero di colonne dal vicino a destra del pivot fino all'ultima colonna, inclusa. Dividere la riga del pivot costa $j$ divisioni, e azzerare ciascuna delle altre $n - 1$ righe costa $2j$. Somma $j(2n - 1)$ per $j = 1, \dots, n$, e confronta il termine principale con quello della @prop:elimination-count. Le funzioni di conteggio in `count.go` degli esempi danno i numeri esatti da confrontare.
:::
