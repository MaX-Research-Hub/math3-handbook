---
title: Metodi di Adams
source: content/C1-numerical-analysis/11-multistep-methods/01-lmm-adams.md
source_hash: "e63cfb5c"
translator: agent
reviewed_by: ""
---

Sia $y$ la soluzione del problema di Cauchy @eq:osm-ivp in $\mathbb{R}^{d}$, con passo $h$, i punti $t_n = t_0 + nh$ e le approssimazioni $y_n$ di $y(t_n)$. Scrivi $f_n = f(t_n, y_n)$. Un metodo a un passo dimentica $f_{n - 1}, f_{n - 2}, \dots$ dopo averli usati. I metodi di Adams li conservano. Partono dalla forma integrale dell'equazione,
$$ y(t_{n + k}) = y(t_{n + k - 1}) + \int_{t_{n + k - 1}}^{t_{n + k}} f(t, y(t)) \, dt , $$ {#eq:lmm-integral}
e sostituiscono la funzione integranda con un polinomio che interpola valori noti di $f$.

## Metodi di Adams-Bashforth

Supponi che siano note $y_n, \dots, y_{n + k - 1}$ e quindi anche $f_n, \dots, f_{n + k - 1}$. Sia $p$ il polinomio di grado al più $k - 1$ tale che $p(t_{n + j}) = f_{n + j}$ per $j = 0, \dots, k - 1$ (@eq:itp-problem). Sostituisci $p$ nell'@eq:lmm-integral al posto della funzione integranda. Nella variabile $s = (t - t_n)/h$ i nodi sono $0, 1, \dots, k - 1$ e, con la base di Lagrange $\ell_0, \dots, \ell_{k - 1}$ di questi nodi (@eq:itp-lagrange), l'interpolante è $p(t_n + sh) = \sum_j f_{n + j} \ell_j(s)$. Quindi
$$ y_{n + k} = y_{n + k - 1} + h \sum_{j = 0}^{k - 1} \beta_j f_{n + j} , \qquad \beta_j = \int_{k - 1}^{k} \ell_j(s) \, ds . $$ {#eq:lmm-ab}
Questo è il **metodo di Adams-Bashforth** a $k$ passi. È esplicito: $y_{n + k}$ è determinato da valori noti. La @fig:lmm-adams-interpolant mostra l'idea per $k = 3$. L'interpolante per tre valori passati di $f$ viene prolungato al passo successivo e l'area sotto di essa è l'incremento.

::: figure fig:lmm-adams-interpolant {fig=c1-lmm-adams-interpolant width=0.75}
Il metodo di Adams-Bashforth con $k = 3$ e $h = 1$. Il polinomio di secondo grado $p$ (in colore) interpola $g(t) = f(t, y(t))$ (in grigio) in $t_n$, $t_{n + 1}$ e $t_{n + 2}$. L'area ombreggiata sotto $p$ su $[t_{n + 2}, t_{n + 3}]$ è $h (5 f_n - 16 f_{n + 1} + 23 f_{n + 2})/12$, l'incremento $y_{n + 3} - y_{n + 2}$.
:::

Per $k = 3$ la base è $\ell_0(s) = \frac{1}{2} (s - 1)(s - 2)$, $\ell_1(s) = -s (s - 2)$ e $\ell_2(s) = \frac{1}{2} s (s - 1)$. Con $u = s - 2$,
$$ \beta_0 = \int_0^1 \tfrac{1}{2} u (u + 1) \, du = \tfrac{5}{12} , \quad \beta_1 = -\int_0^1 u (u + 2) \, du = -\tfrac{16}{12} , \quad \beta_2 = \int_0^1 \tfrac{1}{2} (u + 1)(u + 2) \, du = \tfrac{23}{12} . $$
Lo stesso calcolo per $k = 1, 2, 4$ dà le prime righe della tabella seguente. Per $k = 1$ l'interpolante è la costante $f_n$ e il metodo è il metodo di Eulero. I pesi sommano a 1, perché la costante $f = 1$ viene interpolata esattamente e il suo integrale su un passo è $h$.

| Metodo | Formula |
| --- | --- |
| AB1 | $y_{n + 1} = y_n + h f_n$ |
| AB2 | $y_{n + 2} = y_{n + 1} + \frac{h}{2} (3 f_{n + 1} - f_n)$ |
| AB3 | $y_{n + 3} = y_{n + 2} + \frac{h}{12} (23 f_{n + 2} - 16 f_{n + 1} + 5 f_n)$ |
| AB4 | $y_{n + 4} = y_{n + 3} + \frac{h}{24} (55 f_{n + 3} - 59 f_{n + 2} + 37 f_{n + 1} - 9 f_n)$ |
| AM1 | $y_{n + 1} = y_n + h f_{n + 1}$ |
| AM2 | $y_{n + 1} = y_n + \frac{h}{2} (f_{n + 1} + f_n)$ |
| AM3 | $y_{n + 2} = y_{n + 1} + \frac{h}{12} (5 f_{n + 2} + 8 f_{n + 1} - f_n)$ |
| AM4 | $y_{n + 3} = y_{n + 2} + \frac{h}{24} (9 f_{n + 3} + 19 f_{n + 2} - 5 f_{n + 1} + f_n)$ |

Il programma calcola i pesi con frazioni esatte. Costruisce la base di Lagrange con `math/big`, la integra e ottiene la tabella per ogni $k$. Diamo ai metodi il nome secondo il loro ordine, come nella tabella: ABp ha $p$ passi.

```go file=examples/C1/multistep/multistep.go region=adams-bashforth
nodes := make([]int, p) // f is interpolated at t_n, ..., t_{n+p-1}
for j := range nodes {
    nodes[j] = j
}
return adams("AB"+itoa(p), p, nodes) // and the interpolant is integrated over [t_{n+p-1}, t_{n+p}]
```

## Metodi di Adams-Moulton

L'interpolante del metodo di Adams-Bashforth viene usato al di fuori dei suoi nodi, dove l'interpolazione è meno accurata (@thm:itp-error). Il **metodo di Adams-Moulton** con $k$ passi aggiunge il nuovo punto come nodo. Il suo interpolante $p$ ha grado al più $k$ e i nodi $t_n, \dots, t_{n + k}$, e
$$ y_{n + k} = y_{n + k - 1} + h \sum_{j = 0}^{k} \beta_j f_{n + j} , \qquad \beta_j = \int_{k - 1}^{k} \ell_j(s) \, ds , $$ {#eq:lmm-am}
ora con la base dei $k + 1$ nodi $0, \dots, k$. Il valore $f_{n + k} = f(t_{n + k}, y_{n + k})$ dipende dall'incognita $y_{n + k}$, quindi il metodo è implicito. Con $k = 1$ è il [[trapezoidal-method|metodo dei trapezi]], e il [[implicit-euler-method|metodo di Eulero implicito]] è il caso con il singolo nodo $t_{n + 1}$. La tabella elenca AMp, il metodo di ordine $p$ con $p - 1$ passi (un passo per $p = 1$).

```go file=examples/C1/multistep/multistep.go region=adams-moulton
k := max(p-1, 1)
nodes := make([]int, p) // f is interpolated at the p points t_{n+k-p+1}, ..., t_{n+k}, the new one included
for j := range nodes {
    nodes[j] = k - p + 1 + j
}
return adams("AM"+itoa(p), k, nodes)
```

L'equazione per $y_{n + k}$ ha la forma $z = g + h \beta_k f(t_{n + k}, z)$ con $g$ noto. Come nella @prop:osm-implicit-solvable, ha esattamente una soluzione quando $h \lvert \beta_k \rvert L < 1$ e l'iterazione di punto fisso converge a essa. Il metodo di Newton funziona anche per $h$ più grandi.

## L'errore locale

L'errore di un passo deriva dall'errore dell'interpolante. Supponi che i valori $y_n, \dots, y_{n + k - 1}$ siano esatti, $y_{n + j} = y(t_{n + j})$. Allora i valori di $f$ sono i valori di $y'$ e l'errore del nuovo valore è l'integrale dell'errore di interpolazione di $y'$.

::: proposition prop:lmm-adams-coefficients (L'errore dei metodi di Adams) {lean="none: the proof needs the error of polynomial interpolation, which this library has not stated yet"}
Sia $y$ una soluzione scalare e siano esatti i valori $y_n, \dots, y_{n + k - 1}$. Se $y \in C^{k + 1}$, il metodo di Adams-Bashforth @eq:lmm-ab dà
$$ y(t_{n + k}) - y_{n + k} = \gamma_k h^{k + 1} y^{(k + 1)}(\xi) , \qquad \gamma_k = \frac{1}{k!} \int_{k - 1}^{k} s (s - 1) \cdots (s - k + 1) \, ds , $$
per un opportuno $\xi \in (t_n, t_{n + k})$. Se $y \in C^{k + 2}$ e $y_{n + k}$ risolve l'@eq:lmm-am, allora $y(t_{n + k}) - y_{n + k} - h \beta_k (f(t_{n + k}, y(t_{n + k})) - f_{n + k}) = \gamma_{k + 1}^{*} h^{k + 2} y^{(k + 2)}(\xi)$ con $\gamma_{k + 1}^{*} = \frac{1}{(k + 1)!} \int_{k - 1}^{k} s (s - 1) \cdots (s - k) \, ds$. In particolare il metodo di Adams-Bashforth è esatto quando $y$ è un polinomio di grado al più $k$, e quello di Adams-Moulton quando $y$ ha grado al più $k + 1$.
:::

::: proof
Considera il caso di Adams-Bashforth. Poiché i valori sono esatti, $f_{n + j} = y'(t_{n + j})$ e $p$ interpola $g = y'$. Sottrai l'@eq:lmm-ab dall'@eq:lmm-integral: $y(t_{n + k}) - y_{n + k} = \int (g - p) \, dt$ su $[t_{n + k - 1}, t_{n + k}]$. Per il @thm:itp-error, $g(t) - p(t) = g^{(k)}(\xi_t) \, \ell(t) / k!$ con il polinomio nodale $\ell(t) = \prod_{j < k} (t - t_{n + j})$. All'interno dell'ultimo passo $\ell$ non ha zeri, quindi ha segno costante. Il rapporto $(g - p)/\ell$ è continuo in quell'intervallo ed è compreso tra il valore minimo e il valore massimo di $g^{(k)}/k!$ su $[t_n, t_{n + k}]$. Per il teorema del valor medio per gli integrali, $\int (g - p) = c \int \ell$ per una $c$ compresa tra questi due valori, e per il teorema dei valori intermedi $c = g^{(k)}(\xi)/k!$ per un opportuno $\xi$. Infine $g^{(k)} = y^{(k + 1)}$ e $\int \ell \, dt = h^{k + 1} \int_{k - 1}^{k} s (s - 1) \cdots (s - k + 1) \, ds$. Il caso di Adams-Moulton è analogo con il nodo aggiuntivo $t_{n + k}$; il termine aggiuntivo a sinistra è presente perché $f_{n + k}$ viene calcolato da $y_{n + k}$ e non da $y(t_{n + k})$.
:::

Quindi il metodo con $k$ valori passati di $f$ ha errore locale $O(h^{k + 1})$, e quello implicito con lo stesso $k$ ha $O(h^{k + 2})$. Le costanti sono $\gamma_1, \dots, \gamma_4 = \frac{1}{2}, \frac{5}{12}, \frac{3}{8}, \frac{251}{720}$ per AB1-AB4, e $\gamma^{*} = -\frac{1}{2}, -\frac{1}{12}, -\frac{1}{24}, -\frac{19}{720}$ per AM1-AM4. A parità di ordine, il metodo implicito ha la costante più piccola: di un fattore 5 per l'ordine 2, 9 per l'ordine 3 e circa 13 per l'ordine 4. La @fig:lmm-adams-errors misura questo per $y' = y \cos t$, $y(0) = 1$, con soluzione $e^{\sin t}$. Le rette hanno pendenze da $-1$ a $-4$, quindi ABp e AMp convergono con ordine $p$. L'errore globale è di una potenza di $h$ inferiore all'errore locale, come per i metodi a un passo; la @sec:lmm-equivalence lo dimostra.

::: figure fig:lmm-adams-errors {fig=c1-lmm-adams-errors width=0.8}
L'errore in $t = 1$ per $y' = y \cos t$, $y(0) = 1$ di AB1-AB4 (linee continue) e AM1-AM4 (linee tratteggiate) in funzione del numero $n$ di passi, con valori iniziali forniti dal metodo di Runge-Kutta classico. Le linee dello stesso colore hanno lo stesso ordine $p = 1, 2, 3, 4$ e la pendenza $-p$. Con $n = 320$ gli errori di AB4 e AM4 sono $7.2 \cdot 10^{-11}$ e $5.5 \cdot 10^{-12}$.
:::

## Predittore e correttore

Un metodo implicito richiede un risolutore a ogni passo. Un buon valore di partenza gli risparmia lavoro, e il metodo esplicito dello stesso ordine lo fornisce. Questa è l'idea di un **metodo predittore-correttore**. Un passo della coppia ABp e AMp ha quattro parti, indicate dalle loro iniziali in inglese:

1. P (*predict*, prevedi): $y^{P}$ con ABp dai valori passati.
2. E (*evaluate*, valuta): $f^{P} = f(t_{n + k}, y^{P})$.
3. C (*correct*, correggi): $y^{C}$ con AMp, con $f^{P}$ al posto dell'incognita $f_{n + k}$.
4. E (*evaluate*, valuta): $f_{n + k} = f(t_{n + k}, y^{C})$, il valore per i passi successivi.

Questo schema PECE è un passo dell'iterazione di punto fisso per l'equazione del correttore, avviato dal predittore. È esplicito e richiede due valutazioni di $f$ per passo. Se i valori passati sono esatti, il predittore ha errore $O(h^{p + 1})$. Allora $f^{P}$ differisce dal valore esatto di $O(h^{p + 1})$ e il correttore lo usa con il fattore $h \beta_k$. Quindi $y^{C}$ differisce dalla soluzione dell'equazione del correttore di $O(h^{p + 2})$, e la coppia ha ordine $p$ e quasi l'errore del correttore.

```go file=examples/C1/multistep/multistep.go region=pece
yp := append([]float64(nil), ys[m-1]...) // P: y^P = y_{m-1} + h sum beta*_j f_{m-p+j}
for j := 0; j < p; j++ {
    for i := range yp {
        yp[i] += h * bp[j] * fs[m-p+j][i]
    }
}
fp := f(t, yp)                           // E
yc := append([]float64(nil), ys[m-1]...) // C: y^C = y_{m-1} + h (sum beta_j f_{m-kc+j} + beta_kc f^P)
for j := 0; j < kc; j++ {
    for i := range yc {
        yc[i] += h * bc[j] * fs[m-kc+j][i]
    }
}
for i := range yc {
    yc[i] += h * bc[kc] * fp[i]
}
ys = append(ys, yc)
fs = append(fs, f(t, yc)) // E
```

La coppia stima anche il proprio errore, senza costi aggiuntivi. Sia $C^{*} = \gamma_p$ e $C = \gamma_p^{*}$ la costante di ABp e AMp. Per valori passati esatti,
$$ y(t_{n + k}) - y^{P} \approx C^{*} h^{p + 1} y^{(p + 1)} , \qquad y(t_{n + k}) - y^{C} \approx C h^{p + 1} y^{(p + 1)} . $$
Sottrai le due: $y^{C} - y^{P} \approx (C^{*} - C) h^{p + 1} y^{(p + 1)}$. Quindi
$$ y(t_{n + k}) - y^{C} \approx \frac{C}{C^{*} - C} \, (y^{C} - y^{P}) . $$ {#eq:lmm-milne}
Questo è il criterio di Milne. Il fattore è $-\frac{1}{6}$ per $p = 2$ e $-\frac{19}{270}$ per $p = 4$. La differenza di due risultati dello stesso ordine stima l'errore, come con il dimezzamento del passo nel Capitolo 10. In un problema di prova i test Go verificano che la stima sia compresa tra 0.7 e 1.4 volte l'errore locale effettivo. Un codice la confronta con la tolleranza e accetta o rifiuta il passo.

## Il costo rispetto ai metodi di Runge-Kutta

Il metodo di Runge-Kutta classico di ordine 4 richiede quattro valutazioni di $f$ per passo. AB4 ne richiede una e la coppia PECE di ordine 4 ne richiede due. Quando le valutazioni dominano il costo, come per le orbite di pianeti con molti corpi o per una $f$ calcolata da una grande simulazione, questo vale un fattore da 2 a 4. Il prezzo è che il metodo richiede $k$ valori iniziali e che cambiare il passo ha un costo: i valori passati appartengono alla griglia precedente. La @sec:lmm-practice torna su entrambi i punti. Prima però serve la teoria del metodo generale, che mostrerà che non tutte le scelte di coefficienti funzionano.

::: pitfall pit:lmm-start-order
I valori iniziali $y_1, \dots, y_{k - 1}$ devono essere accurati quanto il metodo. Se AB4 parte con passi di Eulero, l'errore $O(h^{2})$ dei valori iniziali rovina l'ordine 4 di tutti i valori successivi. Un metodo di Runge-Kutta di ordine $p$, o di ordine $p - 1$ per i pochi passi iniziali, mantiene l'ordine.
:::

::: check chk:lmm-adams
1. Dimostra che i pesi $\beta_j$ dell'@eq:lmm-ab sommano a 1 per ogni $k$.
2. Esegui un passo di AB2 per $y' = -y$ con $h = 0.1$, $y_0 = 1$ e $y_1 = e^{-0.1}$. Confronta $y_2$ con $e^{-0.2}$.
3. In un passo PECE di ordine 2, $y^{P} = 1.2340$ e $y^{C} = 1.2316$. Stima l'errore di $y^{C}$.
:::
