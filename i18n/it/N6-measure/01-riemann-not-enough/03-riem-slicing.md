---
title: Tagliare l'immagine
source: content/N6-measure/01-riemann-not-enough/03-riem-slicing.md
source_hash: "93d88ef4"
translator: agent
reviewed_by: ""
---

L'idea di Lebesgue fu di tagliare l'immagine di una funzione invece del suo dominio, come nel riquadro destro della @fig:riem-opening. Cominciamo con un caso semplice.

## Un caso svolto

Sia $f$ su $[0, 4]$ la funzione a gradini che assume i valori $2$, $1$, $3$, $1$ sui tratti $[0, 1)$, $[1, 2)$, $[2, 3)$, $[3, 4]$. La somma di Riemann su questi tratti procede da sinistra a destra e somma valore per lunghezza:
$$ 2 \cdot 1 + 1 \cdot 1 + 3 \cdot 1 + 1 \cdot 1 = 7 . $$
Lebesgue procede invece per valori. Il valore $1$ è assunto su $\{f = 1\} = [1, 2) \cup [3, 4]$, di lunghezza $2$. Il valore $2$ è assunto su $[0, 1)$ e il valore $3$ su $[2, 3)$, ciascuno di lunghezza $1$. Quindi
$$ 1 \cdot 2 + 2 \cdot 1 + 3 \cdot 1 = 7 . $$
Le due somme contengono gli stessi prodotti, raggruppati per posizione per Riemann e per valore per Lebesgue. Raggruppare per valore richiede la lunghezza di un insieme come $\{f = 1\}$, e quell'insieme non è per forza un intervallo.

## Somme di Lebesgue

Per altre funzioni raggruppiamo per intervalli di valori. Tagliamo l'immagine ai livelli $y_0 < y_1 < \dots < y_m$ con $y_0 \le f < y_m$, e poniamo
$$ E_k = \{ x : y_{k-1} \le f(x) < y_k \} , \qquad k = 1, \dots, m . $$ {#eq:riem-level-sets}
Gli insiemi $E_k$ sono disgiunti e ricoprono il dominio. In questo capitolo un punto conta come un intervallo di lunghezza $0$, e la lunghezza $|E|$ di un'unione finita $E$ di intervalli è la somma delle lunghezze di intervalli disgiunti la cui unione è $E$.

::: definition def:riem-lebesgue-sum (Somma di Lebesgue)
Sia $f$ una funzione su $[a, b]$ e siano $y_0 < y_1 < \dots < y_m$ livelli con $y_0 \le f < y_m$ tali che ogni insieme $E_k$ dell'@eq:riem-level-sets sia un'unione finita di intervalli. La somma di Lebesgue **inferiore** e la somma di Lebesgue **superiore** di $f$ per questi livelli sono
$$ \sum_{k=1}^{m} y_{k-1} \, |E_k| \qquad \text{e} \qquad \sum_{k=1}^{m} y_k \, |E_k| . $$
:::

Le due somme differiscono al più di $\max_k (y_k - y_{k-1}) \cdot (b - a)$, per quanto $f$ oscilli. Il prezzo è che gli insiemi $E_k$ devono avere una lunghezza.

::: proposition prop:riem-slicing-step (Tagliare una funzione a gradini)
Sia $\varphi$ una funzione a gradini su $[a, b]$, e siano $y_0 < \dots < y_m$ livelli con $y_0 \le \varphi < y_m$. Allora ogni $E_k$ è un'unione finita di intervalli, e
$$ \sum_{k=1}^{m} y_{k-1} \, |E_k| \;\le\; \int_a^b \varphi \;\le\; \sum_{k=1}^{m} y_k \, |E_k| . $$
Se ogni valore di $\varphi$ è uno dei livelli, la somma di Lebesgue inferiore è uguale a $\int_a^b \varphi$.
:::

::: proof
Sia $\varphi = c_i$ sui tratti $(x_{i-1}, x_i)$ di una partizione, e sia $I_k$ l'insieme degli $i$ tali che $y_{k-1} \le c_i < y_k$. Allora $E_k$ è l'unione dei tratti con $i \in I_k$ e di alcuni punti $x_i$, quindi $|E_k| = \sum_{i \in I_k} (x_i - x_{i-1})$. Ogni $i$ appartiene a un solo $I_k$, e $y_{k-1} \le c_i < y_k$ per $i \in I_k$; sommando su $i$ si ottengono le due stime, con uguaglianza a sinistra quando ogni $c_i$ è un livello.
:::

## Barre e lastre

La @fig:riem-lebesgue-sum mostra una somma di Lebesgue inferiore in due modi: come barre di altezza $y_{k-1}$ sugli insiemi $E_k$, e come lastre orizzontali, dove la lastra tra $y_{j-1}$ e $y_j$ sta sopra l'insieme $\{f \ge y_j\}$.

::: figure fig:riem-lebesgue-sum {fig=n6-riem-lebesgue-sum width=0.95}
La funzione della @fig:riem-opening con i livelli $y_k = k/10$. A sinistra: barre di altezza $y_{k-1}$ sopra $E_k$; le barre sopra $E_7$, quattro intervalli, sono a colori. A destra: strati di altezza $y_j - y_{j-1}$ sopra $\{f \ge y_j\}$; lo strato sopra $\{f \ge 0.7\}$ è a colori. Entrambe danno $0.45$, meno dell'integrale $\frac12$, con uno scarto minore della distanza $0.1$ tra i livelli.
:::

Le due figure danno lo stesso numero. Sia $y_0 = 0 \le f$. Allora $y_{k-1} = \sum_{j=1}^{k-1} (y_j - y_{j-1})$, e scambiando l'ordine delle due somme finite si ottiene
$$ \sum_{k=1}^{m} y_{k-1} \, |E_k| = \sum_{k=1}^{m} \sum_{j=1}^{k-1} (y_j - y_{j-1}) \, |E_k| = \sum_{j=1}^{m-1} (y_j - y_{j-1}) \, |\{ f \ge y_j \}| , $$ {#eq:riem-layer-cake}
dato che gli insiemi $E_k$ con $k > j$ formano $\{f \ge y_j\}$. Quando i livelli diventano più fitti, il secondo membro tende alla formula a strati $\int f = \int_0^\infty |\{f > t\}| \, dt$, che il Capitolo 7 dimostra per ogni misura.

Il programma `slices` misura gli insiemi $E_k$ su una griglia di $n$ celle, assegnando una cella a $E_k$ quando $f$ nel suo punto medio appartiene a $[y_{k-1}, y_k)$.

::: algorithm alg:riem-lebesgue-sum (Una somma di Lebesgue su una griglia)
1. dati $f$ su $[a, b]$, livelli $y_0 < \dots < y_m$ con $y_0 \le f < y_m$, e un numero $n$ di celle
2. poni $h = (b - a)/n$ e $s_k = 0$ per $k = 1, \dots, m$
3. per $i = 0, \dots, n - 1$
4. | trova il $k$ con $y_{k-1} \le f(a + (i + \frac12) h) < y_k$, e poni $s_k = s_k + h$
5. restituisci $\sum_{k=1}^{m} y_{k-1} s_k$
:::

I passi da 2 a 5 corrispondono a queste righe, dove `level` trova $k$ per bisezione.

```go file=examples/N6/slices/slices.go region=lebesgue
size := make([]float64, m+1) // size[k] is the length of E_k
h := (b - a) / float64(n)
for i := 0; i < n; i++ {
    v := f(a + (float64(i)+0.5)*h)
    size[level(ys, v)] += h
}
sum := 0.0
for k := 1; k <= m; k++ {
    sum += ys[k-1] * size[k]
}
return sum
```

Per la funzione della @fig:riem-lebesgue-sum con $n = 20000$ restituisce $0.45$ per $m = 10$, e i test verificano che il risultato resti entro $1/m$ dalla somma di Riemann per $m = 10$, $100$ e $1000$.

## Gli insiemi che il taglio richiede

Per una funzione continua gli insiemi $\{f > t\}$ sono semplici. La @fig:riem-slices li mostra per una funzione con quattro gobbe.

::: figure fig:riem-slices {fig=n6-riem-slices width=1.0}
Una funzione continua $g$ su $[0, 2]$ con quattro gobbe, e gli insiemi $\{g > t\}$ per $t = 0.3$, $0.5$ e $0.7$, segnati sull'asse con un tratto spesso. Sono unioni di $3$, $4$ e $2$ intervalli aperti, con estremi vuoti, e a ogni estremo il grafico attraversa la linea tratteggiata $y = t$.
:::

::: proposition prop:riem-level-sets-open (Insiemi di livello di una funzione continua)
Sia $f \colon \mathbb{R} \to \mathbb{R}$ continua e $t \in \mathbb{R}$. Allora $\{f > t\}$ è un [[open-set|insieme aperto]], ed è l'unione di una quantità numerabile di intervalli aperti disgiunti.
:::

::: proof
Se $f(x) > t$, per continuità $f > t$ in un intorno di $x$, quindi $\{f > t\}$ è aperto. Ogni sottoinsieme aperto di $\mathbb{R}$ è l'unione degli intervalli aperti disgiunti che sono le sue componenti connesse (@exr:mtop-open-sets-of-r). Ciascuno contiene un razionale, e componenti diverse contengono razionali diversi, quindi sono numerabili.
:::

Quindi per una funzione continua $f$ l'insieme $\{f > t\}$ ha una lunghezza evidente, la somma delle lunghezze dei suoi intervalli (si veda anche l'@exr:riem-lebesgue-sums-converge).

I limiti distruggono questa proprietà. Se $f_n$ cresce verso $f$, allora $f(x) > t$ esattamente quando $f_n(x) > t$ per qualche $n$, quindi
$$ \{ f > t \} = \bigcup_{n \ge 1} \{ f_n > t \} . $$ {#eq:riem-union-of-slices}
Per i picchi della @sec:riem-limits, $\{f_n > \frac12\} = \{r_1, \dots, r_n\}$ è finito, ma $\{D > \frac12\} = \mathbb{Q} \cap [0, 1]$ è denso e non contiene alcun intervallo, quindi non è un'unione finita di intervalli. Per tagliare il limite ci serve una lunghezza per insiemi di questo tipo, e l'@eq:riem-union-of-slices suggerisce di prendere il limite delle lunghezze degli insiemi $\{f_n > t\}$. La sezione successiva trasforma questo in un elenco di richieste.

::: check chk:riem-slicing
1. Calcola la somma di Lebesgue inferiore e superiore della funzione a gradini del caso svolto per i livelli $0, 2, 4$.
2. Per $f(x) = x$ su $[0, 1]$ e i livelli $0, \frac12, 1, \frac32$, trova gli insiemi $E_k$, la somma di Lebesgue inferiore, ed entrambi i membri dell'@eq:riem-layer-cake.
3. Per una funzione continua $f$, l'insieme $\{f \ge t\}$ è aperto? Che cos'è $\{f \ge t\}$ in termini di $\{f < t\}$?
:::
