---
title: Il metodo delle potenze
source: content/A1-linear-algebra/08-eigenvalues/08-power-method.md
source_hash: "736521ad"
translator: agent
reviewed_by: ""
---

Per una matrice $2 \times 2$ o $3 \times 3$ puoi trovare il polinomio caratteristico e le sue radici a mano. Una matrice proveniente da un'applicazione può avere migliaia o milioni di righe, e l'@rem:eig-no-formula spiega perché il polinomio è lo strumento sbagliato. Ma la @sec:diagonalization ha mostrato un fatto più semplice: quando moltiplichi un vettore per $A$ più volte, la sua direzione ruota verso l'autovettore dell'autovalore di modulo massimo. Un computer è veloce nel moltiplicare per $A$. Quindi moltiplichiamo e osserviamo la direzione.

Partiamo da $A = \begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$ e $\mathbf{x}_0 = (1, 0)$:
$$ A\mathbf{x}_0 = (4, 2), \quad A^2\mathbf{x}_0 = (18, 14), \quad A^3\mathbf{x}_0 = (86, 78), \quad A^4\mathbf{x}_0 = (422, 406) . $$
Il rapporto tra le componenti è $0.5$, $0.78$, $0.91$, $0.96$ e tende a 1, il rapporto dell'autovettore $(1, 1)$. Ogni nuovo vettore è circa 5 volte quello precedente, e 5 è l'autovalore. Questa sezione trasforma l'osservazione in un metodo e dimostra quando funziona.

## Il metodo

Le componenti di $A^k\mathbf{x}_0$ crescono come $5^k$ e per $k$ grande superano i numeri rappresentabili da un computer. Conta solo la direzione, quindi dividiamo per un numero a ogni passo. Una scelta semplice è la componente di modulo massimo. Per leggere l'autovalore usiamo un quoziente che è esatto sugli autovettori.

::: definition def:eig-rayleigh (Quoziente di Rayleigh)
Il [quoziente di Rayleigh]{.idx} di una matrice $A$ di dimensioni $n \times n$ in un vettore non nullo $\mathbf{x}$ è
$$ R(\mathbf{x}) = \frac{\mathbf{x} \cdot A\mathbf{x}}{\mathbf{x} \cdot \mathbf{x}} . $$ {#eq:eig-rayleigh}
Se $A\mathbf{x} = \lambda\mathbf{x}$, allora $R(\mathbf{x}) = \lambda(\mathbf{x} \cdot \mathbf{x})/(\mathbf{x} \cdot \mathbf{x}) = \lambda$. Inoltre $R(c\mathbf{x}) = R(\mathbf{x})$ per ogni numero $c \neq 0$.
:::

Il Capitolo 12 studia il quoziente $R$ per matrici simmetriche (@def:rayleigh-quotient), dove ha una struttura più ricca.

::: algorithm alg:power-method (Metodo delle potenze)
1. scegli un punto di partenza $\mathbf{x}_0 \neq \mathbf{0}$
2. per $k = 0, 1, 2, \dots$ finché le stime non smettono di cambiare:
3. $\quad \mathbf{y} \gets A\mathbf{x}_k$
4. $\quad \mathbf{x}_{k+1} \gets \mathbf{y} / m$, dove $m$ è la componente di $\mathbf{y}$ di modulo massimo
5. restituisci $\mathbf{x}_k$ come autovettore e $R(\mathbf{x}_k)$ come autovalore
:::

Dividere per $m$ può cambiare solo il verso, non la retta, quindi $\mathbf{x}_k$ è un multiplo positivo di $A^k\mathbf{x}_0$. In Go:

```go file=examples/A1/eigen/power.go region=iterate
x = append([]float64(nil), x...)
for range k {
    x = scale(mulVec(a, x)) // x <- Ax, divided by its largest entry
}
return x, Rayleigh(a, x)
```

```go file=examples/A1/eigen/power.go region=rayleigh
ax := mulVec(a, x)
return dot(x, ax) / dot(x, x)
```

::: example ex:eig-power-table (Il metodo delle potenze su $A$)
Per $A = \begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$ e $\mathbf{x}_0 = (1, 0)$, i vettori $\mathbf{x}_k$ hanno prima componente 1, e le loro seconde componenti e i quozienti di Rayleigh sono:

| $k$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| seconda componente di $\mathbf{x}_k$ | 0 | 0.5 | 0.7778 | 0.9070 | 0.9621 | 0.9847 | 0.9939 |
| $R(\mathbf{x}_k)$ | 4 | 5 | 5.0769 | 5.0415 | 5.0182 | 5.0075 | 5.0030 |

L'errore $1 - (\text{seconda componente})$ è $0.5, 0.222, 0.093, 0.038, 0.015, 0.006$. Ogni errore è circa $0.4$ volte quello precedente, e $0.4 = 2/5$ è il rapporto tra i due autovalori. La @fig:power-method mostra le direzioni.
:::

::: figure fig:power-method {fig=a1-power-method width=0.7}
Le prime iterazioni del metodo delle potenze per $A = \begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$ a partire da $\mathbf{x}_0 = (1, 0)$, disegnate come versori. Ruotano verso la retta degli autovettori dell'autovalore 5 (in colore) e l'angolo con essa si riduce di un fattore circa $2/5$ a ogni passo. La retta degli autovettori dell'autovalore 2 è tratteggiata.
:::

## Perché funziona

::: proposition prop:power-method (Convergenza del metodo delle potenze)
Sia $A$ una matrice $n \times n$ con una base di autovettori $\mathbf{v}_1, \dots, \mathbf{v}_n$ e autovalori reali $\lambda_1, \dots, \lambda_n$, ordinati in modo che
$$ |\lambda_1| > |\lambda_2| \ge |\lambda_3| \ge \dots \ge |\lambda_n| . $$
Sia $\mathbf{x}_0 = c_1\mathbf{v}_1 + \dots + c_n\mathbf{v}_n$ con $c_1 \neq 0$. Allora
$$ \frac{A^k\mathbf{x}_0}{c_1\lambda_1^k} = \mathbf{v}_1 + \mathbf{e}_k , \qquad \|\mathbf{e}_k\| \le K \left|\frac{\lambda_2}{\lambda_1}\right|^k , $$ {#eq:eig-power-error}
dove $K = \sum_{i \ge 2} |c_i/c_1|\,\|\mathbf{v}_i\|$ non dipende da $k$. Quindi la direzione di $A^k\mathbf{x}_0$ tende alla direzione di $\mathbf{v}_1$, e $R(A^k\mathbf{x}_0) \to \lambda_1$ quando $k \to \infty$.
:::

::: proof
La condizione $|\lambda_1| > |\lambda_2|$ dà $\lambda_1 \neq 0$. Per la @prop:eig-recurrence,
$$ A^k\mathbf{x}_0 = c_1\lambda_1^k\mathbf{v}_1 + \sum_{i \ge 2} c_i\lambda_i^k\mathbf{v}_i = c_1\lambda_1^k\Big(\mathbf{v}_1 + \sum_{i \ge 2} \frac{c_i}{c_1}\Big(\frac{\lambda_i}{\lambda_1}\Big)^k\mathbf{v}_i\Big) . $$
Questa è l'@eq:eig-power-error con $\mathbf{e}_k$ uguale all'ultima somma. Per la disuguaglianza triangolare e $|\lambda_i| \le |\lambda_2|$ per $i \ge 2$,
$$ \|\mathbf{e}_k\| \le \sum_{i \ge 2} \Big|\frac{c_i}{c_1}\Big|\,\Big|\frac{\lambda_i}{\lambda_1}\Big|^k\|\mathbf{v}_i\| \le K\Big|\frac{\lambda_2}{\lambda_1}\Big|^k . $$
Poiché $|\lambda_2/\lambda_1| < 1$, la stima tende a 0, quindi $\mathbf{e}_k \to \mathbf{0}$.

Per il quoziente, $R$ non cambia quando il suo argomento viene moltiplicato per un numero non nullo, quindi $R(A^k\mathbf{x}_0) = R(\mathbf{v}_1 + \mathbf{e}_k)$. Il numeratore e il denominatore di $R(\mathbf{v}_1 + \mathbf{e}_k)$ sono somme di prodotti delle componenti di $\mathbf{v}_1 + \mathbf{e}_k$, quindi tendono a $\mathbf{v}_1 \cdot A\mathbf{v}_1$ e $\mathbf{v}_1 \cdot \mathbf{v}_1 \neq 0$. Il loro quoziente tende a $R(\mathbf{v}_1) = \lambda_1$.
:::

::: lean prop:power-method
:::

La dimostrazione dà anche la velocità. L'errore si riduce del fattore $|\lambda_2/\lambda_1|$ a ogni passo. Quando i due autovalori di modulo maggiore sono vicini in modulo, il metodo è lento. La @fig:power-convergence confronta tre matrici.

::: figure fig:power-convergence {fig=a1-power-convergence width=0.8}
La distanza di $\mathbf{x}_k/\|\mathbf{x}_k\|$ dal più vicino autovettore di lunghezza 1 relativo all'autovalore di modulo massimo, su scala logaritmica in base 10, per tre matrici. Per $A$ di questo capitolo il rapporto è $|\lambda_2/\lambda_1| = 0.4$, per la matrice $B$ dell'@ex:eig-three-by-three è $0.5$, e per $G = \begin{bmatrix} 0.95 & 0.05 \\ 0.05 & 0.95 \end{bmatrix}$, con autovalori 1 e 0.9, è $0.9$. Ogni retta decresce con pendenza $\log_{10}|\lambda_2/\lambda_1|$.
:::

::: example ex:eig-power-fail (Un controesempio)
La matrice $\begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$ ha autovalori 1 e $-1$, di modulo uguale. Partendo da $\mathbf{x}_0 = (1, 0)$ il metodo produce $(0, 1), (1, 0), (0, 1), \dots$ e non si stabilisce mai. L'ipotesi $|\lambda_1| > |\lambda_2|$ non è soddisfatta. Per la matrice rotazione-dilatazione dell'@ex:eig-real-form, i due autovalori di modulo maggiore sono una coppia coniugata di modulo uguale e le iterazioni ruotano all'infinito.
:::

## Iterazione inversa

Il metodo delle potenze trova solo l'autovalore di modulo massimo. Per trovarne un altro, cambiamo la matrice. Se $A\mathbf{v} = \lambda\mathbf{v}$ e $\sigma$ non è un autovalore, allora $(A - \sigma I)\mathbf{v} = (\lambda - \sigma)\mathbf{v}$ e per la @prop:eig-powers
$$ (A - \sigma I)^{-1}\mathbf{v} = \frac{1}{\lambda - \sigma}\mathbf{v} . $$
L'autovalore di $(A - \sigma I)^{-1}$ di modulo massimo appartiene all'autovalore $\lambda$ di $A$ più vicino allo [spostamento]{.idx} $\sigma$. Quindi il metodo delle potenze applicato a $(A - \sigma I)^{-1}$ trova quel $\lambda$. Non calcoliamo mai l'inversa. Ogni passo risolve un sistema con eliminazione.

::: algorithm alg:inverse-iteration (Iterazione inversa)
1. scegli uno spostamento $\sigma$ vicino all'autovalore cercato e un punto di partenza $\mathbf{x}_0 \neq \mathbf{0}$
2. per $k = 0, 1, 2, \dots$ finché le stime non smettono di cambiare:
3. $\quad$ risolvi $(A - \sigma I)\mathbf{y} = \mathbf{x}_k$
4. $\quad \mathbf{x}_{k+1} \gets \mathbf{y}/m$, dove $m$ è la componente di $\mathbf{y}$ di modulo massimo
5. restituisci $\mathbf{x}_k$ e $R(\mathbf{x}_k)$
:::

```go file=examples/A1/eigen/power.go region=inverse
n := len(a)
m := make(Matrix, n) // the matrix A - sI
for i := range a {
    m[i] = append([]float64(nil), a[i]...)
    m[i][i] -= s
}
for range k {
    y, err := det.Solve(m, x) // solve (A - sI) y = x
    if err != nil {
        return nil, 0, err
    }
    x = scale(y)
}
return x, Rayleigh(a, x), nil
```

::: example ex:eig-inverse-iteration (Trovare l'autovalore minore)
Per $A = \begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$ prendiamo $\sigma = 1.5$. Gli autovalori di $(A - 1.5I)^{-1}$ sono $1/(5 - 1.5) \approx 0.29$ e $1/(2 - 1.5) = 2$, quindi il metodo trova l'autovalore 2 di $A$, con rapporto $0.29/2 \approx 0.14$. Partendo da $\mathbf{x}_0 = (1, 0)$, la seconda componente di $\mathbf{x}_k$ è $-1$ per $k \ge 1$, e:

| $k$ | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| prima componente di $\mathbf{x}_k$ | 0.75 | 0.53125 | 0.50439 | 0.50063 | 0.50009 |
| $R(\mathbf{x}_k)$ | 1.92 | 1.9772 | 1.9965 | 1.9995 | 1.9999 |

I vettori tendono a $(0.5, -1)$, un multiplo dell'autovettore $(1, -2)$.
:::

Uno spostamento più vicino a $\lambda$ dà un rapporto più piccolo e un metodo più veloce. Il miglior spostamento a ogni passo è la stima corrente $R(\mathbf{x}_k)$ stessa. Questa scelta è l'[iterazione con quoziente di Rayleigh]{.idx} e, per matrici simmetriche, a ogni passo triplica circa il numero di cifre esatte [@trefethenbau1997, Lecture 27].

::: remark rem:eig-power-practice (Dove si usa il metodo delle potenze)
Il Capitolo 9 usa il metodo delle potenze per ordinare le pagine web: lì la matrice ha milioni di righe ma pochi elementi non nulli, quindi ogni prodotto $A\mathbf{x}$ costa poco. Per matrici dense di dimensione moderata, i programmi usano l'algoritmo QR, che applica una forma del metodo delle potenze a tutti gli autovettori insieme [@trefethenbau1997, Lecture 28].
:::

::: pitfall pit:eig-power-start
Attenzione: se $c_1 = 0$, le iterazioni esatte non raggiungono mai $\mathbf{v}_1$. Per $A$ e $\mathbf{x}_0 = (1, -2)$ il metodo resta sull'autovettore relativo a 2. In virgola mobile gli errori di arrotondamento di solito creano un piccolo $c_1$ che poi cresce, ma non puoi farci affidamento. Un punto di partenza casuale rende improbabile che $c_1 = 0$.
:::

::: pitfall pit:eig-power-stop
Attenzione: «le stime smettono di cambiare» non è una prova che siano esatte. Quando $|\lambda_2/\lambda_1|$ è vicino a 1, le stime cambiano lentamente molto prima di essere vicine a $\lambda_1$. Controlla il risultato calcolando $\|A\mathbf{x} - R(\mathbf{x})\mathbf{x}\|$, che è 0 per un'autocoppia esatta.
:::

::: check chk:eig-power
1. Esegui a mano due passi del metodo delle potenze per $\begin{bmatrix} 2 & 0 \\ 0 & 1 \end{bmatrix}$ partendo da $\mathbf{x}_0 = (1, 1)$. Quale autovalore trova e con quale rapporto?
2. Per una matrice con autovalori 10, 9 e 1, quanti passi servono circa per ridurre l'errore di un fattore 1000?
3. Quale spostamento useresti per trovare l'autovalore 2 di $B = \begin{bmatrix} 2 & 1 & 0 \\ 1 & 3 & 1 \\ 0 & 1 & 2 \end{bmatrix}$ con l'iterazione inversa?
:::
