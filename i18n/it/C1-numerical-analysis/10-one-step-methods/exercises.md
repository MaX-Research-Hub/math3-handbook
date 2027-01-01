---
title: Esercizi
source: content/C1-numerical-analysis/10-one-step-methods/exercises.md
source_hash: "30c8580a"
translator: agent
reviewed_by: ""
---

::: exercise exr:osm-by-hand {level=1}
Sia $y' = t - y$, $y(0) = 1$, con soluzione $y = t - 1 + 2 e^{-t}$.

1. Esegui due passi del metodo di Eulero con $h = 0.5$ e confronta $y_2$ con $y(1)$.
2. Esegui un passo del metodo classico di Runge-Kutta con $h = 1$. Scrivi $k_1, \dots, k_4$ e l'errore di $y_1$.
:::

::: exercise exr:osm-heun-tableau {level=1}
1. Scrivi il tableau di Butcher del metodo di Heun (@alg:heun-method) e verifica le condizioni di ordine 2 nell'@eq:osm-order-conditions. Quale condizione di ordine 3 non è soddisfatta?
2. Dimostra che la sua funzione incremento è lipschitziana in $y$ con $\Lambda = L (1 + \frac{1}{2} h L)$ se $f$ è lipschitziana con costante $L$.
:::

::: exercise exr:osm-midpoint-lte {level=1}
Calcola l'errore di troncamento locale del metodo del punto medio $y_{n + 1} = y_n + h f(t_n + \frac{1}{2} h, y_n + \frac{1}{2} h f(t_n, y_n))$:

1. per $y' = \lambda y$, fino ai termini di ordine $h^{4}$;
2. per $y' = 3 t^{2}$ e $t_n = 0$, esattamente.

I risultati sono coerenti con l'ordine 2?
:::

::: exercise exr:osm-pendulum-system {level=1}
Scrivi l'equazione del pendolo $u'' = -\sin u$, $u(0) = 1$, $u'(0) = 0$ come sistema del primo ordine con la sua condizione iniziale. Dimostra che il secondo membro è lipschitziano con $L = 1$ nella norma del massimo e che $E = \frac{1}{2} y_2^{2} - \cos y_1$ è costante lungo le soluzioni.
:::

::: exercise exr:osm-two-stage-order {level=2}
Determina l'ordine del metodo con $c = (0, \frac{2}{3})$, $a_{21} = \frac{2}{3}$ e $b = (\frac{1}{4}, \frac{3}{4})$. Quali condizioni di ordine 3 sono soddisfatte e quale no? Verifica la risposta su $y' = y$.
:::

::: exercise exr:osm-two-stage-family {level=2}
Trova tutti i metodi espliciti di Runge-Kutta con 2 stadi e ordine 2. Dimostra che nessuno di essi ha ordine 3. Quali membri sono il metodo di Heun e il metodo del punto medio?
:::

::: exercise exr:osm-taylor-two {level=2}
Per $y' = t + y^{2}$, $y(0) = 0$:

1. Scrivi il metodo di Taylor di ordine 2.
2. Esegui un passo con $h = 0.1$.
3. La soluzione ha sviluppo $y = \frac{1}{2} t^{2} + \frac{1}{20} t^{5} + \dots$. Confronta e spiega perché l'errore è minore di $h^{3}$.
:::

::: exercise exr:osm-implicit-newton {level=2}
Sia $y' = -y^{2}$, $y(0) = 1$, con soluzione $1/(1 + t)$.

1. Scrivi l'equazione di un passo del metodo di Eulero implicito con $h = 0.1$ e risolvila esattamente.
2. Esegui due iterazioni del metodo di Newton partendo da $z^{(0)} = 1$ e confronta.
3. Dimostra che la funzione incremento del metodo di Eulero implicito è lipschitziana con $\Lambda = L / (1 - hL)$ quando $hL < 1$.
:::

::: exercise exr:osm-discrete-gronwall {level=2}
Un programma con controllo del passo usa i passi $h_0, h_1, \dots$ con $t_{n + 1} = t_n + h_n$. Sia $a_{n + 1} \le (1 + h_n \Lambda) a_n + \delta_n$, con tutti i numeri $\ge 0$. Dimostra che
$$ a_n \le e^{\Lambda (t_n - t_0)} \Big( a_0 + \sum_{j = 0}^{n - 1} \delta_j \Big) . $$
Che cosa si ottiene con passo fisso e $\delta_j = C h^{p + 1}$, confrontando con il @lem:osm-discrete-gronwall?
:::

::: exercise exr:osm-half-steps {level=2}
Sia un metodo di ordine $p$ con errore locale $C(t_n) h^{p + 1} + O(h^{p + 2})$ con $C$ liscia. Ricava la stima @eq:osm-half-steps per il risultato $w$ di due mezzi passi. Poi mostra che $w + (w - y_h)/(2^{p} - 1)$ ha errore locale $O(h^{p + 2})$.
:::

::: exercise exr:osm-arenstorf-work {level=2 compute=true}
Risolvi il problema di Arenstorf @eq:osm-arenstorf su un periodo con il pacchetto Go `examples/C1/ode` e misura l'errore $\lvert y(T) - y(0) \rvert$ nella norma del massimo.

1. Usa RK4 con $20{,}000$ e $40{,}000$ passi fissi. Dai i due errori e l'ordine 4, stima il numero di valutazioni di $f$ per un errore di $10^{-6}$.
2. Usa `DoPri` con $\mathrm{tol} = 10^{-8}, 10^{-10}, 10^{-11}$ e registra le valutazioni e gli errori.
3. Confronta i costi per sei cifre esatte.
:::

::: exercise exr:osm-order-three {level=3}
Trova tutti i metodi espliciti di Runge-Kutta con 3 stadi, ordine 3, $c_2 = \frac{1}{2}$ e $c_3 = 1$. Dimostra che per $f$ indipendente da $y$ il metodo coincide con la regola di Simpson.
:::

::: exercise exr:osm-stage-barrier {level=3}
Dimostra il primo enunciato della @prop:osm-butcher-barrier: un metodo esplicito di Runge-Kutta con $s$ stadi ha ordine al più $s$. In particolare nessun metodo esplicito con 3 stadi ha ordine 4. Poi mostra che un metodo con $s$ stadi e ordine $s$ dà $y_{n + 1} = (1 + h + \dots + h^{s}/s!) \, y_n$ su $y' = y$.
:::

::: exercise exr:osm-trapezoid-energy {level=3}
Sia $A$ una matrice reale con $A^{\mathsf T} = -A$, quindi le soluzioni di $y' = A y$ hanno norma euclidea costante.

1. Dimostra che il metodo dei trapezi conserva esattamente $\lvert y_n \rvert_2$, per ogni $h > 0$.
2. Più in generale, sia $Q(y) = y^{\mathsf T} S y$ con $S$ simmetrica e $S A + A^{\mathsf T} S = 0$. Dimostra che il metodo dei trapezi conserva $Q$.
3. Dimostra che il metodo di Eulero e RK4 non conservano $\lvert y_n \rvert_2$ per l'oscillatore.
:::

::: exercise exr:osm-step-formula {level=3}
Ricava la formula del passo @eq:osm-step-formula dal modello $\mathrm{err} \approx C h^{q + 1}$ con costante $C$. Se il modello vale esattamente, qual è $\mathrm{err}$ per il passo successivo e perché è vantaggioso che sia minore di 1? Che cosa cambia nella formula se un programma controlla l'errore per unità di passo, $\mathrm{err}/h$, invece dell'errore per passo?
:::

::: exercise exr:osm-rooted-trees {level=4 source=butcher1963}
Un albero con radice è un albero con un vertice contrassegnato come radice. Per un albero $\mathsf t$ con $\lvert \mathsf t \rvert$ vertici, definisci la densità $\gamma(\mathsf t)$ ponendo $\gamma(\bullet) = 1$ e $\gamma(\mathsf t) = \lvert \mathsf t \rvert \, \gamma(\mathsf t_1) \cdots \gamma(\mathsf t_m)$, dove $\mathsf t_1, \dots, \mathsf t_m$ sono i sottoalberi sopra la radice. Il teorema di Butcher afferma che il metodo ha ordine $p$ se e solo se $\Phi(\mathsf t) = 1/\gamma(\mathsf t)$ per ogni albero con al più $p$ vertici, con un peso elementare $\Phi(\mathsf t)$ costruito da $b$ e $A$.

1. Disegna gli 8 alberi con radice con al più 4 vertici e calcola le loro densità.
2. Trova la regola che costruisce $\Phi(\mathsf t)$ e verifica che le otto equazioni sono quelle dell'@eq:osm-order-conditions.
3. Conta gli alberi con 5 vertici.
:::

::: exercise exr:osm-dormand-prince {level=4 source=dormand1980}
Verifica con l'aritmetica esatta delle frazioni che i pesi $b$ dell'@eq:osm-dopri soddisfano le otto condizioni dell'@eq:osm-order-conditions e che anche $\hat b$ le soddisfa. Poi leggi come Dormand e Prince scelsero i coefficienti e spiega perché la loro coppia è pensata per l'estrapolazione locale, a differenza della coppia precedente di Fehlberg.
:::

## Approfondimenti

- Il metodo di Eulero applicato al pendolo aggiunge energia, quindi è sbagliato dal punto di vista qualitativo, benché il suo errore sia $O(h)$. Trova un altro problema in cui un metodo del primo ordine dà un quadro qualitativamente sbagliato.
- Un utente chiede $\mathrm{tol} = 10^{-6}$ e si aspetta sei cifre esatte nella risposta. Spiega all'utente cosa controlla la tolleranza e cosa non controlla.
- Quando sceglieresti un metodo di Taylor calcolato con la differenziazione automatica invece di una coppia di Runge-Kutta?
- Piccolo progetto: scrivi un programma che tracci i passi di `DoPri` sul problema di Keplero con eccentricità $0.5$, $0.9$ e $0.99$, e metti in relazione il passo più piccolo con la distanza dal perielio.
