---
title: Calcolare un tipo
source: content/N9-partial-differential-equations/01-examples-classification/08-pcl-computing.md
source_hash: "1b8a0ac8"
translator: agent
reviewed_by: ""
---

Il pacchetto `examples/N9/classify` determina il tipo di un'equazione in un punto e la crescita degli errori nel problema di Hadamard.

::: algorithm alg:pcl-type (Il tipo dagli autovalori)
In ingresso: la matrice simmetrica $M = (a_{ij})$ del simbolo in un punto, e una tolleranza $\varepsilon > 0$. In uscita: i numeri $n_+$, $n_-$, $n_0$ e il tipo.

1. Calcola gli autovalori $\lambda_1, \dots, \lambda_n$ di $M$ con le rotazioni di Jacobi.
2. Sia $m = \max_i |\lambda_i|$. Se $m = 0$, restituisci «non del secondo ordine».
3. Conta i $\lambda_i$ come nulli se $|\lambda_i| \le \varepsilon m$, e conta i segni degli altri.
4. Restituisci il tipo della @def:pcl-types-n, oppure «nessuno» se i numeri non corrispondono a nessun tipo.
:::

Una rotazione di Jacobi annulla un elemento fuori dalla diagonale. Dopo qualche giro su tutte le coppie la matrice è diagonale, a meno degli arrotondamenti. Senza la tolleranza, gli arrotondamenti potrebbero cambiare il tipo di una matrice parabolica. La funzione `classify` esegue il passo 4.

```go file=examples/N9/classify/classify.go region=type
// classify returns the type for the numbers of positive, negative and
// zero eigenvalues.
func classify(pos, neg, zero int) string {
    n := pos + neg + zero
    switch {
    case zero == n:
        return "not of order 2"
    case pos == n || neg == n:
        return "elliptic"
    case zero == 0 && (pos == 1 || neg == 1):
        return "hyperbolic"
    case zero == 1 && (pos == n-1 || neg == n-1):
        return "parabolic"
    }
    return "none"
}
```

La tabella seguente mostra i risultati del programma con $\varepsilon = 10^{-12}$. L'ultima riga riguarda il flusso stazionario di un gas con numero di Mach $M$, dall'@exr:pcl-mach.

| Equazione | Autovalori | Tipo |
| --- | --- | --- |
| $u_{xx} + 4u_{xy} + u_{yy} = 0$ | $3$, $-1$ | iperbolica |
| $u_{xx} - 2u_{xy} + u_{yy} = u_x$ | $2$, $0$ | parabolica |
| $y u_{xx} + u_{yy} = 0$ in $y = -0.25$ | $1$, $-0.25$ | iperbolica |
| $2(u_{xy} + u_{yz} + u_{zx}) = 0$ | $2$, $-1$, $-1$ | iperbolica |
| $(1 - M^2) u_{xx} + u_{yy} = 0$ per $M = 0.8$ | $1$, $0.36$ | ellittica |

Un test del pacchetto verifica la @prop:pcl-sylvester: confronta i tipi di $M$ e $J M J^{\mathsf T}$ per $100$ coppie casuali $M$ e $J$.

## La crescita di un errore

::: algorithm alg:pcl-hadamard (Il fattore di crescita nel problema di Hadamard)
In ingresso: una frequenza $n \ge 1$ e un'altezza $y > 0$. In uscita: il logaritmo decimale del fattore di crescita $G = \sinh(ny)/n$.

1. Calcola $\log G = ny + \log \frac{1 - e^{-2ny}}{2n}$, che resta calcolabile anche per $ny$ grande.
2. Restituisci $\log G / \log 10$.
:::

```go file=examples/N9/classify/classify.go region=growth
// Growth returns the decimal logarithm of sinh(ny)/n for n >= 1, y > 0.
func Growth(n, y float64) float64 {
    return (n*y + math.Log(-math.Expm1(-2*n*y)/(2*n))) / math.Ln10
}
```

Un errore $\varepsilon \sin nx$ nei dati $u_y(x, 0)$ produce l'errore $\varepsilon G \sin nx$ nella soluzione all'altezza $y$. Per $y = 1$ il programma dà $G = 1.1 \cdot 10^3$ per $n = 10$ e $G = 1.3 \cdot 10^{41}$ per $n = 100$. Con il fattore $e^{-10}$ dei dati di Hadamard il secondo numero diventa $6.1 \cdot 10^{36}$.

Una griglia con passo $h$ in $x$ rappresenta i seni fino alla frequenza $\pi/h$. Per $h = 0.1$ il massimo $n$ è $31$, con $G = 4.7 \cdot 10^{11}$ per $y = 1$. Per $h = 0.01$ è $314$, con $G = 3.7 \cdot 10^{133}$. La doppia precisione ha errore relativo $10^{-16}$. Quindi la griglia più fine dà un risultato peggiore.

::: pitfall pit:pcl-grid (Un'immagine liscia non dimostra nulla)
Su una griglia grossa la soluzione calcolata del problema di Hadamard può sembrare liscia e corretta, perché la griglia non rappresenta le alte frequenze. Trova prima il tipo dell'equazione, e verifica che i dati siano adatti a questo tipo. Dimezza il passo e confronta.
:::

::: check chk:pcl-computing
1. Perché l'@alg:pcl-type confronta $|\lambda_i|$ con $\varepsilon m$ e non con $\varepsilon$?
2. Per $y = 0.1$ e $n = 100$, stima $G$ senza un programma.
3. Gli autovalori di $M$ e di $J M J^{\mathsf T}$ sono per forza uguali?
:::
