---
title: Il punto d'arrivo
source: content/C1-numerical-analysis/12-stiffness/07-stf-milestone.md
source_hash: "de121806"
translator: agent
reviewed_by: ""
---

Il Capitolo 11 e questo capitolo si basano su due teoremi di Dahlquist. Considerano un metodo lineare a più passi da due punti di vista. Il primo lascia che $h \to 0$ su un problema fisso. Il secondo fissa $h$ e lascia che il problema sia rigido quanto si vuole.

| | Teorema di equivalenza e prima barriera | Seconda barriera |
| --- | --- | --- |
| La domanda | I valori convergono per $h \to 0$? | I valori restano limitati per ogni $h$ su problemi lineari rigidi? |
| La condizione | zero-stabilità: le radici di $\rho$ (@def:lmm-zero-stable) | A-stabilità: le radici di $\rho - z \sigma$ per ogni $\operatorname{Re} z \le 0$ (@def:stf-a-stable) |
| Che cosa dà | consistente e zero-stabile equivale a convergente (@thm:lmm-equivalence) | un limite per ogni passo, senza un vincolo su $\lambda$ |
| Che cosa vieta | ordine superiore a $k + 2$ per $k$ pari, $k + 1$ per $k$ dispari, $k$ per i metodi espliciti (@thm:lmm-first-barrier) | ordine superiore a 2, e $C > -\frac{1}{12}$ all'ordine 2 (@thm:stf-second-barrier) |
| Che cosa consente | metodi di Adams di ogni ordine, BDF fino a $k = 6$ | il metodo dei trapezi e BDF2 |

Il primo teorema riguarda ogni problema, e la sua barriera lascia ancora ordini elevati. Il secondo riguarda la classe dei problemi rigidi, e la sua barriera è severa: un metodo a più passi A-stabile non è più accurato del metodo dei trapezi. Entrambe le dimostrazioni trasformano una proprietà del metodo in un enunciato sulla posizione delle radici di un polinomio, e poi usano l'analisi complessa su queste radici.

## Convivere con la barriera

Nella pratica, i risolutori per problemi rigidi usano tre vie per aggirare la seconda barriera.

1. *Stabilità più debole.* I metodi BDF di ordine da 3 a 6 sono A($\alpha$)-stabili con gli angoli della @fig:stf-bdf-regions. Molti problemi rigidi hanno i loro autovalori grandi vicino all'asse reale negativo, e allora un settore basta. I codici BDF, a partire da quelli di C. W. Gear [@gear1971], cambiano l'ordine e il passo, e risolvono un sistema di dimensione $n$ con la matrice $I - h \beta_k J$ in ogni iterazione di Newton. Così un passo costa poco. I limiti sono l'ordine, al massimo 5 o 6, e gli autovalori vicini all'asse immaginario, che escono dal settore.
2. *Metodi a un passo.* I metodi di Runge-Kutta impliciti non sono metodi lineari a più passi, e la barriera non si applica. Radau IIA con tre stadi ha ordine 5 ed è L-stabile. Ogni passo risolve un sistema più grande, ma i passi possono essere lunghi, e il metodo smorza completamente le componenti rapide. È adatto quando serve grande accuratezza e a problemi con autovalori vicini all'asse immaginario.
3. *Ordine basso.* Per un'accuratezza moderata il metodo dei trapezi e BDF2 sono spesso sufficienti, e sono semplici da implementare e da analizzare.

Il programma di BDF2 con passi variabili mostra il funzionamento di un codice a più passi. Con il rapporto tra passi $w = h_n/h_{n - 1}$ il metodo interpola $y_{n - 1}$, $y_n$ e $y_{n + 1}$ con un polinomio di secondo grado, e richiede che la sua derivata in $t_{n + 1}$ sia uguale a $f(t_{n + 1}, y_{n + 1})$. Ogni passo risolve $z = g + c f(t_{n + 1}, z)$ per $z = y_{n + 1}$ con il metodo di Newton, con il valore iniziale ottenuto per estrapolazione lineare.

```go file=examples/C1/stiff/stiff.go region=bdf-variable
// solve z = g + c f(t, z) by Newton's method from the given z
for it := 0; it < 10; it++ {
    fz := f(t, z)
    res.Evals++
    r := make([]float64, n)
    for i := range r {
        r[i] = -(z[i] - g[i] - c*fz[i])
    }
    J := jac(t, z)
    M := make([][]float64, n) // I - c J
    for i := range M {
        M[i] = make([]float64, n)
        for j := range M[i] {
            M[i][j] = -c * J[i][j]
        }
        M[i][i]++
    }
    d := solve(M, r)
    small := true
    for i := range z {
        z[i] += d[i]
        if math.Abs(d[i]) > 1e-12*(1+ode.Norm(z)) {
            small = false
        }
    }
    if small {
        return z, true
    }
}
```

I tre risolutori del volume si confrontano come segue sul problema di Robertson @eq:stf-robertson su $[0, 40]$ con tolleranza relativa $10^{-6}$. La tabella riporta i passi accettati, le valutazioni di $f$, i passi rifiutati e l'errore relativo massimo di una componente in $t = 40$ rispetto a una soluzione di riferimento.

| Risolutore | Passi | Valutazioni di $f$ | Rifiutati | Errore relativo |
| --- | --- | --- | --- | --- |
| Radau IIA, 3 stadi | 23 | 1026 | 0 | $7.2 \cdot 10^{-8}$ |
| BDF2 | 393 | 987 | 3 | $5.6 \cdot 10^{-5}$ |
| Dormand-Prince | 36140 | 296305 | 13244 | $2.1 \cdot 10^{-2}$ |

La coppia esplicita svolge trecento volte il lavoro dei risolutori impliciti e dà la risposta peggiore. Il suo test di errore è relativo a $1 + \lvert y_i \rvert$, che non vede la piccola $y_2$, e più di un quarto dei suoi passi viene rifiutato al limite di stabilità. I due risolutori impliciti usano circa lo stesso numero di valutazioni di $f$. Radau IIA le impiega in iterazioni di Newton su pochi passi lunghi, e BDF2 in molti passi economici di ordine inferiore. I conteggi escludono le matrici jacobiane e le fattorizzazioni LU, che dominano per $n$ grande, e lì convengono i sistemi più piccoli dei codici BDF.

## Che cosa ha costruito il volume

L'ultimo capitolo ha usato la maggior parte degli strumenti del volume. Ha preso gli arrotondamenti e il condizionamento dal Capitolo 1, e il metodo di Newton per le equazioni di stadio dal Capitolo 2. I metodi di collocazione si basano sull'interpolazione e sulla quadratura dei Capitoli 3 e 6, le matrici di Newton sull'eliminazione gaussiana del Capitolo 7, e la rigidità di un sistema sugli autovalori del Capitolo 9. I metodi stessi provengono dai Capitoli 10 e 11. Lo schema del volume si ripete qui: un metodo si ricava da un'approssimazione, il suo errore è dimostrato, la sua stabilità è analizzata, e un programma verifica entrambi.

::: check chk:stf-milestone
1. Quali di questi metodi sono esclusi dalla seconda barriera: un metodo A-stabile a 3 passi di ordine 3, un metodo A($80°$)-stabile a 3 passi di ordine 3, un metodo di Runge-Kutta implicito A-stabile di ordine 6?
2. Perché BDF2 richiede meno valutazioni di $f$ per passo di Radau IIA, e perché richiede più passi?
3. Indica due motivi per cui la coppia esplicita nella tabella rifiuta tanti passi.
:::
