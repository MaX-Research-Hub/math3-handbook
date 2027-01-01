---
title: Metodi lineari a più passi
source: content/C1-numerical-analysis/11-multistep-methods/02-lmm-general.md
source_hash: "b4e801c8"
translator: agent
reviewed_by: ""
---

I metodi di Adams combinano un valore passato di $y$ con diversi valori di $f$. Altri metodi usano anche diversi valori di $y$, come il metodo della @fig:lmm-opening. Tutti hanno una stessa forma.

## La forma generale

::: definition def:lmm-method (Metodo lineare a più passi)
Sia $k \ge 1$ e siano $\alpha_0, \dots, \alpha_k$ e $\beta_0, \dots, \beta_k$ numeri reali con $\alpha_k = 1$ e $\lvert \alpha_0 \rvert + \lvert \beta_0 \rvert > 0$. Il **metodo lineare a più passi** a $k$ passi con questi coefficienti calcola $y_{n + k}$ da $y_n, \dots, y_{n + k - 1}$ mediante
$$ \sum_{j = 0}^{k} \alpha_j y_{n + j} = h \sum_{j = 0}^{k} \beta_j f_{n + j} , \qquad f_{n + j} = f(t_{n + j}, y_{n + j}) . $$ {#eq:lmm-method}
È esplicito se $\beta_k = 0$ e implicito altrimenti. Richiede $k$ valori iniziali $y_0, \dots, y_{k - 1}$. Per una funzione $y \in C^{1}$ sia
$$ L[y, h](t) = \sum_{j = 0}^{k} \big( \alpha_j y(t + jh) - h \beta_j y'(t + jh) \big) . $$ {#eq:lmm-operator}
L'[[local-truncation-error|errore di troncamento locale]] al passo $n + k$ è $\tau_{n + k} = L[y, h](t_n)$, dove $y$ risolve l'@eq:osm-ivp.
:::

::: lean def:lmm-method
:::

L'aggettivo lineare si riferisce ai valori $f_{n + j}$, che entrano linearmente; $f$ stessa può essere non lineare. La condizione su $\alpha_0$ e $\beta_0$ dice che il metodo ha esattamente $k$ passi. Come nel Capitolo 10, $\tau_{n + k}$ è la quantità per cui la soluzione non soddisfa il metodo. Se i valori passati sono esatti e il metodo è esplicito, coincide con l'errore $y(t_{n + k}) - y_{n + k}$ del nuovo valore, perché $\alpha_k = 1$. Diciamo che il metodo ha ordine $p$ se $\lvert \tau_{n + k} \rvert \le C h^{p + 1}$ per ogni $f$ con abbastanza derivate continue, come nella @def:osm-order.

Alcuni esempi, con $\alpha$ e $\beta$ elencati da $j = 0$ a $j = k$:

- I metodi di Adams hanno $\alpha = (0, \dots, 0, -1, 1)$. AB2 ha $\beta = (-\frac{1}{2}, \frac{3}{2}, 0)$.
- La [regola del punto medio esplicita]{.idx}, $y_{n + 2} - y_n = 2 h f_{n + 1}$, ha $\alpha = (-1, 0, 1)$ e $\beta = (0, 2, 0)$. Sostituisce la derivata in $t_{n + 1}$ con la differenza centrale.
- Il [metodo di Milne-Simpson]{.idx}, $y_{n + 2} - y_n = \frac{h}{3} (f_{n + 2} + 4 f_{n + 1} + f_n)$, applica la regola di Simpson all'integrale di $y'$ su due passi.
- Il metodo della @fig:lmm-opening ha $\alpha = (-5, 4, 1)$ e $\beta = (2, 4, 0)$.

Il programma realizza l'@eq:lmm-method per coefficienti qualsiasi. Raccoglie la parte nota e, per un metodo implicito, risolve $y_{n + k} = g + h \beta_k f(t_{n + k}, y_{n + k})$ con il metodo di Newton o con iterazione di punto fisso.

```go file=examples/C1/multistep/multistep.go region=lmm-step
g := make([]float64, len(start[0])) // the known part sum_{j<k} (h beta_j f_{n+j} - alpha_j y_{n+j})
for j := 0; j < k; j++ {
    for i := range g {
        g[i] += h*b[j]*fs[s+j][i] - a[j]*ys[s+j][i]
    }
}
y := g
if b[k] != 0 {
    y = implicit(f, jac, t, g, h*b[k], ys[s+k-1]) // y = g + h beta_k f(t_{n+k}, y)
}
```

::: definition def:lmm-characteristic (Polinomi caratteristici)
I **polinomi caratteristici di un metodo a più passi** @eq:lmm-method sono il **primo polinomio caratteristico** e il **secondo polinomio caratteristico**
$$ \rho(\zeta) = \sum_{j = 0}^{k} \alpha_j \zeta^{j} , \qquad \sigma(\zeta) = \sum_{j = 0}^{k} \beta_j \zeta^{j} . $$ {#eq:lmm-rho-sigma}
:::

::: lean def:lmm-characteristic
:::

La coppia $\rho, \sigma$ determina il metodo, così possiamo parlare del metodo $(\rho, \sigma)$. I metodi di Adams a $k$ passi hanno $\rho(\zeta) = \zeta^{k} - \zeta^{k - 1}$. La regola del punto medio esplicita e il metodo di Milne-Simpson hanno $\rho(\zeta) = \zeta^{2} - 1$, e il metodo della @fig:lmm-opening ha $\rho(\zeta) = \zeta^{2} + 4 \zeta - 5 = (\zeta - 1)(\zeta + 5)$. La seconda radice, $-5$, spiegherà l'esplosione.

## L'ordine dai coefficienti

L'ordine di un metodo è una proprietà dei suoi coefficienti. Sviluppa $L[y, h](t)$ con il teorema di Taylor in potenze di $h$. Con $0^{0} = 1$, sia
$$ C_0 = \sum_{j = 0}^{k} \alpha_j , \qquad C_q = \sum_{j = 0}^{k} \Big( \frac{j^{q}}{q!} \alpha_j - \frac{j^{q - 1}}{(q - 1)!} \beta_j \Big) \quad (q \ge 1) . $$ {#eq:lmm-constants}

::: theorem thm:lmm-order-conditions (Condizioni d'ordine) {lean="none: the proof needs Taylor expansions with a remainder of y and y' at k + 1 points, and it is long"}
Sia $y \in C^{p + 2}$. Allora
$$ L[y, h](t) = C_0 y(t) + C_1 h y'(t) + \dots + C_{p + 1} h^{p + 1} y^{(p + 1)}(t) + O(h^{p + 2}) . $$ {#eq:lmm-expansion}
Il metodo @eq:lmm-method ha ordine $p$ se e solo se $C_0 = C_1 = \dots = C_p = 0$. In tal caso $\tau_{n + k} = C_{p + 1} h^{p + 1} y^{(p + 1)}(t_n) + O(h^{p + 2})$.
:::

::: proof
Per il teorema di Taylor, per ogni componente,
$$ y(t + jh) = \sum_{q = 0}^{p + 1} \frac{(jh)^{q}}{q!} y^{(q)}(t) + O(h^{p + 2}) , \qquad h \, y'(t + jh) = \sum_{q = 1}^{p + 1} \frac{j^{q - 1} h^{q}}{(q - 1)!} y^{(q)}(t) + O(h^{p + 2}) . $$
Moltiplica per $\alpha_j$ e $\beta_j$, prendi la differenza e somma su $j$. Il coefficiente di $h^{q} y^{(q)}(t)$ è $C_q$, e questa è l'@eq:lmm-expansion. Se $C_0 = \dots = C_p = 0$, dà $\tau_{n + k} = C_{p + 1} h^{p + 1} y^{(p + 1)}(t_n) + O(h^{p + 2})$, quindi l'ordine è $p$. Viceversa, sia $C_q \ne 0$ per qualche $q \le p$ e prendi il più piccolo di tali $q$. La funzione $y(t) = t^{q}/q!$ risolve $y' = t^{q - 1}/(q - 1)!$ ed è un polinomio di grado $q$. Il suo sviluppo di Taylor in $t = 0$ termina con il termine $q$, quindi lo sviluppo è esatto e $L[y, h](0) = C_q h^{q}$. Questo non è $O(h^{p + 1})$, quindi il metodo non ha ordine $p$.
:::

Le condizioni sono lineari nei coefficienti. Un metodo a $k$ passi ha $2k + 1$ coefficienti liberi dopo $\alpha_k = 1$, e le condizioni $C_0 = \dots = C_p = 0$ sono $p + 1$ equazioni lineari. Possiamo quindi aspettarci l'ordine $2k$ per un metodo implicito e $2k - 1$ per uno esplicito. La @sec:lmm-first-barrier mostra che la stabilità non lo consente.

Le costanti sono frazioni esatte e il programma le calcola con `math/big`, così uno zero è un vero zero e non un errore di arrotondamento. `Order` restituisce il più piccolo $q$ con $C_q \ne 0$ meno uno, e $C_{p + 1}$.

```go file=examples/C1/multistep/multistep.go region=order-constants
C := make([]*big.Rat, qmax+1)
C[0] = new(big.Rat)
for _, a := range m.Alpha {
    C[0].Add(C[0], a)
}
for q := 1; q <= qmax; q++ {
    C[q] = new(big.Rat)
    for j := 0; j <= m.K(); j++ {
        jq := new(big.Rat).SetInt(new(big.Int).Exp(big.NewInt(int64(j)), big.NewInt(int64(q)), nil))
        jq1 := new(big.Rat).SetInt(new(big.Int).Exp(big.NewInt(int64(j)), big.NewInt(int64(q-1)), nil))
        fq := new(big.Rat).SetInt(new(big.Int).MulRange(1, int64(q)))            // q!
        fq1 := new(big.Rat).SetInt(new(big.Int).MulRange(1, int64(q-1)))         // (q-1)!, and 0! = 1
        t := new(big.Rat).Mul(jq.Quo(jq, fq), m.Alpha[j])                        // j^q / q! alpha_j
        C[q].Add(C[q], t.Sub(t, new(big.Rat).Mul(jq1.Quo(jq1, fq1), m.Beta[j]))) // - j^(q-1) / (q-1)! beta_j
    }
}
return C
```

Per il metodo di Milne-Simpson, $\alpha = (-1, 0, 1)$ e $\beta = (\frac{1}{3}, \frac{4}{3}, \frac{1}{3})$:
$$ \begin{gathered} C_0 = 0 , \quad C_1 = 2 - 2 = 0 , \quad C_2 = 2 - 2 = 0 , \\ C_3 = \tfrac{8}{6} - \tfrac{4}{3} = 0 , \quad C_4 = \tfrac{16}{24} - \tfrac{2}{3} = 0 , \quad C_5 = \tfrac{32}{120} - \tfrac{5}{18} = -\tfrac{1}{90} . \end{gathered} $$
Ha quindi ordine 4 con appena due passi. Per il metodo della @fig:lmm-opening, $C_0 = C_1 = C_2 = C_3 = 0$ e $C_4 = \frac{1}{6}$, quindi ha ordine 3.

## La costante d'errore

La costante $C_{p + 1}$ dipende dalla scala dei coefficienti: il metodo $2 \rho, 2 \sigma$ è lo stesso metodo con costanti doppie. Per confrontare i metodi dividiamo per $\sigma(1)$, la somma dei $\beta_j$.

::: definition def:lmm-error-constant (Costante d'errore)
Sia il metodo @eq:lmm-method di ordine $p \ge 1$. La sua **costante d'errore** è $C_{p + 1}/\sigma(1)$.
:::

::: lean def:lmm-error-constant
:::

Vedremo nella @sec:lmm-consistency che $\sigma(1) \ne 0$ per ogni metodo di ordine almeno 1 il cui primo polinomio caratteristico ha una radice semplice in 1. Per i metodi di Adams $\sigma(1) = 1$, e la costante d'errore è la costante $\gamma_p$ o $\gamma_p^{*}$ della @prop:lmm-adams-coefficients. Tra metodi dello stesso ordine, quello con la costante d'errore più piccola di solito ha anche l'errore globale più piccolo [@hairer1993, Sezione III.2]. La tabella dà le costanti d'errore dei metodi finora considerati, come le calcola il programma.

| Metodo | $p$ | Costante d'errore |
| --- | --- | --- |
| AB1, AB2, AB3, AB4 | 1, 2, 3, 4 | $\frac{1}{2}$, $\frac{5}{12}$, $\frac{3}{8}$, $\frac{251}{720}$ |
| AM1, AM2, AM3, AM4 | 1, 2, 3, 4 | $-\frac{1}{2}$, $-\frac{1}{12}$, $-\frac{1}{24}$, $-\frac{19}{720}$ |
| BDF2, BDF3, BDF4 | 2, 3, 4 | $-\frac{1}{3}$, $-\frac{1}{4}$, $-\frac{1}{5}$ |
| Milne-Simpson | 4 | $-\frac{1}{180}$ |
| metodo della @fig:lmm-opening | 3 | $\frac{1}{36}$ |

## Formule di differenziazione all'indietro

I metodi di Adams interpolano $f$. L'altra scelta naturale interpola $y$. Sia $P$ il polinomio di grado al più $k$ tale che $P(t_{n + j}) = y_{n + j}$ per $j = 0, \dots, k$, e chiediamo che soddisfi l'equazione nel nuovo punto: $P'(t_{n + k}) = f(t_{n + k}, y_{n + k})$. Con la base di Lagrange dei nodi $0, \dots, k$, $P(t_n + sh) = \sum_j y_{n + j} \ell_j(s)$, quindi la condizione diventa
$$ \sum_{j = 0}^{k} \ell_j'(k) \, y_{n + j} = h f_{n + k} . $$ {#eq:lmm-bdf}
Dividendo per $\ell_k'(k)$, si ottiene la **formula di differenziazione all'indietro** a $k$ passi, BDF$k$. È implicita e $\sigma(\zeta) = \beta_k \zeta^{k}$ ha un solo termine. Per $k = 1$ è il metodo di Eulero implicito. Per $k = 2$, $\ell_0'(2) = \frac{1}{2}$, $\ell_1'(2) = -2$ e $\ell_2'(2) = \frac{3}{2}$, il che dà
$$ y_{n + 2} - \tfrac{4}{3} y_{n + 1} + \tfrac{1}{3} y_n = \tfrac{2}{3} h f_{n + 2} . $$
Se $y$ è un polinomio di grado al più $k$, l'interpolante dei suoi valori è $y$, e l'@eq:lmm-bdf vale esattamente. Quindi $L[y, h] = 0$ per $y = 1, t, \dots, t^{k}$, il che dà $C_0 = \dots = C_k = 0$ per la dimostrazione del @thm:lmm-order-conditions: BDF$k$ ha ordine $k$. La sua costante d'errore è $-1/(k + 1)$.

```go file=examples/C1/multistep/multistep.go region=bdf
nodes := make([]int, k+1)
for j := range nodes {
    nodes[j] = j
}
m := Method{Name: "BDF" + itoa(k)}
for j := 0; j <= k; j++ {
    m.Alpha = append(m.Alpha, derivative(lagrange(nodes, j), k)) // l_j'(k)
    m.Beta = append(m.Beta, new(big.Rat))
}
m.Beta[k].SetInt64(1)
return normalize(m)
```

I metodi BDF furono proposti da Curtiss e Hirschfelder nel 1952 per problemi rigidi derivati dalla cinetica chimica [@curtiss1952], e sono alla base della maggior parte degli attuali risolutori di problemi rigidi. Il Capitolo 12 spiega il perché. Qui nasce una domanda: BDF$k$ ha ordine $k$ per ogni $k$, perché allora i codici si fermano a $k = 5$ o $6$? La risposta sta nella zero-stabilità.

::: check chk:lmm-general
1. Scrivi $\rho$ e $\sigma$ per AB3 e per BDF2.
2. Calcola $C_0, \dots, C_3$ per AB2 e verifica la costante d'errore $\frac{5}{12}$.
3. Per quali $a$ l'equazione $y_{n + 2} + a y_{n + 1} - (1 + a) y_n = h (f_{n + 1} + f_n)$ soddisfa $C_0 = C_1 = 0$?
:::
