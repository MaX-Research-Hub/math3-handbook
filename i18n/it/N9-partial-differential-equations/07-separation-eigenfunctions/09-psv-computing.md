---
title: Calcolo degli autovalori
source: content/N9-partial-differential-equations/07-separation-eigenfunctions/09-psv-computing.md
source_hash: "056300b7"
translator: agent
reviewed_by: ""
---

## La matrice a cinque punti

Considera una griglia di passo $h$ su una regione $U$ del piano, e siano $u_{i,j}$ i valori nei punti della griglia interni. Come nella @sec:plp-discrete sostituiamo $-\Delta u$ con
$$ (A u)_{i,j} = \frac{4 u_{i,j} - u_{i+1,j} - u_{i-1,j} - u_{i,j+1} - u_{i,j-1}}{h^2} , $$ {#eq:psv-five-point}
con il valore $0$ in ogni punto vicino che non sta in $U$. La matrice $A$ è simmetrica e definita positiva. Il suo autovalore minimo $\lambda_1^h$ è la nostra approssimazione di $\lambda_1$.

Per il quadrato unitario con $h = \frac1n$ i prodotti di seni sono autovettori, e
$$ \lambda_1^h = \frac{8}{h^2} \sin^2 \frac{\pi h}{2} = 2\pi^2 - \frac{\pi^4}{6} h^2 + O(h^4) . $$ {#eq:psv-square-discrete}
Questo vale $19.577$ per $h = \frac{1}{10}$ e $19.699$ per $h = \frac{1}{20}$, contro $2\pi^2 = 19.739$. Quando $h$ si dimezza, l'errore si divide per $4$.

## Iterazione inversa

Per l'autovalore minimo applica più volte $A^{-1}$. Nelle coordinate degli autovettori ogni passo moltiplica la coordinata numero $k$ per $\frac{1}{\lambda_k^h}$, quindi alla fine prevale la prima coordinata, come nell'equazione del calore per $t$ grande.

::: algorithm alg:psv-inverse-iteration (Iterazione inversa per il primo autovalore)
In ingresso: la griglia e il numero di passi. In uscita: approssimazioni di $\lambda_1^h$ e del suo autovettore $u$, con $|u| = 1$.

1. Parti da un vettore costante $u$ di lunghezza $1$.
2. Risolvi $A v = u$ con il metodo del gradiente coniugato, che richiede solo prodotti di $A$ per un vettore. Sostituisci $u$ con $\frac{v}{|v|}$.
3. Dopo l'ultimo passo restituisci $\lambda = u \cdot Au$ e $u$.
:::

```go file=examples/N9/eigen/eigen.go region=inverse
// First returns the smallest eigenvalue of the five-point matrix and its
// eigenvector of length 1, by the given number of steps of inverse iteration.
func (g *Grid) First(steps int) (float64, []float64) {
    u := make([]float64, len(g.Near))
    for i := range u {
        u[i] = 1 / math.Sqrt(float64(len(u)))
    }
    lambda := 0.0
    for ; steps > 0; steps-- {
        v := g.Solve(u, 1e-8)
        size := math.Sqrt(dot(v, v))
        for i := range u {
            u[i] = v[i] / size
        }
        lambda = dot(u, g.Apply(u))
    }
    return lambda, u
}
```

Se $\lambda_1^h < \lambda_2^h$ e il punto di partenza non è ortogonale al primo autovettore, ogni passo riduce l'errore del vettore del fattore $\frac{\lambda_1^h}{\lambda_2^h}$. Il quoziente di Rayleigh ha un errore del secondo ordine (@ex:psv-trial), quindi il suo errore diminuisce con il quadrato di questo fattore. Per il quadrato questo vale $\big( \frac25 \big)^2 = 0.16$ nel limite $h \to 0$.

## Tre regioni

Il pacchetto trova questi primi autovalori. La regione a L è quella della @fig:psv-general.

| $h$ | disco unitario | regione a L |
|---|---|---|
| $\frac{1}{10}$ | $5.5096$ | $9.6883$ |
| $\frac{1}{20}$ | $5.6183$ | $9.6670$ |
| $\frac{1}{40}$ | $5.6902$ | $9.6525$ |
| $\frac{1}{80}$ | $5.7404$ | $9.6453$ |
| esatto | $5.7832$ | $9.6397$ |

Per il disco la griglia sostituisce la circonferenza con una scala. L'errore è approssimativamente proporzionale a $h$, e l'ultimo valore è ancora troppo piccolo dello $0.7$ per cento. Per la regione a L i lati combaciano con la griglia. Qui il problema è l'angolo rientrante, vicino al quale il gradiente di $\varphi_1$ non è limitato. I valori sono troppo grandi, di $0.0486$, $0.0272$, $0.0128$ e $0.0056$. Questi errori diminuiscono più lentamente che per il quadrato, come mostra la @fig:psv-lshape.

::: figure fig:psv-lshape {fig=n9-psv-lshape width=0.8}
L'errore $|\lambda_1^h - \lambda_1|$ in funzione del passo $h$ in scala logaritmica, per tre regioni. Per $h = \frac{1}{10}$ sono, dall'alto in basso, il disco unitario, il quadrato unitario e la regione a L. Le linee tratteggiate hanno, in questo ordine, le pendenze $1$, $2$ e $\frac43$.
:::

Fox, Henrici e Moler calcolarono i primi autovalori della regione a L con molte cifre [@foxhenricimoler1967]. La loro idea è vicina a quella di questo capitolo. Presero combinazioni di prodotti di funzioni di Bessel e seni attorno all'angolo. Ciascuna di queste risolve esattamente $-\Delta u = \lambda u$, quindi resta solo da adattare i valori al bordo. Non abbiamo dimostrato che $\lambda_1^h \to \lambda_1$ per una regione generale. Le stime di questo capitolo permettono comunque un controllo: per il @cor:psv-monotone la regione a L soddisfa $4.93 \le \lambda_1 \le 12.34$.

::: check chk:psv-computing
1. Quanti passi di iterazione inversa servono, per il quadrato, a ridurre l'errore del quoziente di Rayleigh del fattore $10^{-6}$?
2. Estrapola: usa l'@eq:psv-square-discrete per $h = \frac{1}{10}$ e $h = \frac{1}{20}$ per migliorare il valore relativo al quadrato.
:::
