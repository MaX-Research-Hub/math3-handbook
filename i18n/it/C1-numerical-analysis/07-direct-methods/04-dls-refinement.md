---
title: Raffinamento iterativo
source: content/C1-numerical-analysis/07-direct-methods/04-dls-refinement.md
source_hash: "73b1e860"
translator: agent
reviewed_by: ""
---

La soluzione calcolata $\hat{x}$ di un sistema ha un errore $e = \hat{x} - x$, e l'errore soddisfa a sua volta un sistema lineare: $Ae = A\hat{x} - b = -r$, dove $r = b - A\hat{x}$ è il residuo. Abbiamo già i fattori di $A$, quindi una correzione costa solo $O(n^{2})$ flop. Risolvi $Ad = r$ e sostituisci $\hat{x}$ con $\hat{x} + d$. Se tutto fosse esatto, un passo darebbe $x$. In virgola mobile la domanda è quanto guadagna il passo, e la risposta dipende dalla precisione del residuo.

## Il metodo

::: definition def:dls-refinement (Raffinamento iterativo)
Siano $\hat{L} \hat{U} \approx PA$ i fattori calcolati e $x_0$ una soluzione calcolata di $Ax = b$. Il **raffinamento iterativo** ripete, per $k = 0, 1, 2, \dots$:

1. calcola il residuo $r_k = b - A x_k$;
2. risolve $A d_k = r_k$ con i fattori $\hat{L}$ e $\hat{U}$;
3. pone $x_{k + 1} = x_k + d_k$.
:::

::: lean def:dls-refinement
:::

Nella funzione Go `Refine` un passo è il ciclo seguente. Il parametro `extra` sceglie il residuo: `Residual` lo calcola nella precisione di lavoro, mentre `Residual2` lo calcola con l'operazione fusa di prodotto e somma (FMA) e una somma esatta, così che sia accurato a circa il doppio della precisione di lavoro.

```go file=examples/C1/linsys/linsys.go region=refine
for i := 0; i < n; i++ { // r = b - Ax
    if extra {
        r[i] = Residual2(A[i], x, b[i])
    } else {
        r[i] = Residual(A[i], x, b[i])
    }
}
d := f.Solve(r) // solve Ad = r with the old factors
for i := range x {
    x[i] += d[i]
}
```

Il residuo è il passo pericoloso. Le sue componenti sono differenze tra numeri quasi uguali $b_i$ e $(A x_k)_i$, quindi nella precisione di lavoro ha un errore assoluto di ordine $u (\lvert b \rvert + \lvert A \rvert \lvert x_k \rvert)$, che può essere grande quanto il residuo stesso.

## Convergenza

Il teorema seguente separa le due fonti di errore: la risoluzione con i vecchi fattori e il residuo.

::: theorem thm:dls-refinement (Convergenza del raffinamento iterativo)
Supponi che la correzione calcolata soddisfi $(A + E_k) d_k = r_k + f_k$, dove $r_k = b - A x_k$ è il residuo esatto, e che l'aggiornamento $x_{k + 1} = x_k + d_k$ sia esatto. Sia $\lVert \cdot \rVert$ una norma operatoriale e supponi che $\lVert A^{-1} E_k \rVert \le \eta < \frac{1}{2}$ e $\lVert A^{-1} f_k \rVert \le \varphi$ per ogni $k$. Allora gli errori $e_k = x_k - x$ soddisfano
$$ \lVert e_{k + 1} \rVert \le \frac{\eta}{1 - \eta} \lVert e_k \rVert + \frac{\varphi}{1 - \eta} , \qquad \limsup_{k \to \infty} \lVert e_k \rVert \le \frac{\varphi}{1 - 2\eta} . $$ {#eq:dls-refinement}
:::

::: proof
Poni $F = A^{-1} E_k$. Poiché $\lVert F \rVert < 1$, la matrice $I + F$ è invertibile con $\lVert (I + F)^{-1} \rVert \le 1/(1 - \eta)$ per la serie di Neumann, e $A + E_k = A(I + F)$. Poiché $r_k = -A e_k$,
$$ e_{k + 1} = e_k + d_k = (A + E_k)^{-1} \bigl( (A + E_k) e_k - A e_k + f_k \bigr) = (I + F)^{-1} A^{-1} (E_k e_k + f_k) . $$
Prendi le norme: $\lVert e_{k + 1} \rVert \le (\eta \lVert e_k \rVert + \varphi)/(1 - \eta)$. Il fattore $c = \eta/(1 - \eta)$ è minore di 1 perché $\eta < \frac{1}{2}$. Per induzione $\lVert e_k \rVert \le c^{k} \lVert e_0 \rVert + \frac{\varphi}{1 - \eta}(1 + c + \dots + c^{k - 1})$, e la somma tende a $\frac{\varphi}{1 - \eta} \cdot \frac{1}{1 - c} = \frac{\varphi}{1 - 2\eta}$.
:::

::: lean thm:dls-refinement
:::

Ora guardiamo gli ordini di grandezza. Per il @thm:dls-wilkinson, $E_k$ è l'errore all'indietro di una risoluzione, quindi $\eta \approx \kappa(A) \gamma_{3n} n^{2} \rho_n$, e la condizione $\eta < \frac{1}{2}$ richiede che $A$ non sia troppo mal condizionata rispetto alla precisione. Il termine $f_k$ è l'errore del residuo.

- Con il residuo nella precisione di lavoro, $\lVert A^{-1} f_k \rVert \lesssim u \lVert \lvert A^{-1} \rvert (\lvert b \rvert + \lvert A \rvert \lvert x_k \rvert) \rVert$, che è della grandezza $\kappa(A) u \lVert x \rVert$. Il limite non è migliore della prima soluzione: l'errore in avanti resta a $\kappa u$.
- Con il residuo al doppio della precisione, $f_k$ è l'arrotondamento di $r_k$ alla precisione di lavoro più un errore dell'ordine di $\kappa u^{2}$. L'arrotondamento è $u \lvert r_k \rvert = u \lvert A e_k \rvert$, che rientra nel termine $\eta$. Quindi $\varphi$ è dell'ordine di $\kappa(A) u^{2} \lVert x \rVert$, e con l'arrotondamento dell'aggiornamento il limite è dell'ordine di $u \lVert x \rVert$: la soluzione è corretta alla precisione di lavoro [@moler1967].

Esempio: la @fig:dls-refinement esegue entrambi i tipi di raffinamento sulla matrice $H_8$ della @sec:dls-backward. Il residuo nella precisione di lavoro lascia l'errore intorno al livello $10^{-8}$; il residuo a precisione doppia di quella di lavoro dà la soluzione esatta arrotondata in due passi. Ogni passo costa $2n^{2}$ flop per il residuo e $2n^{2}$ per la risoluzione, poco rispetto ai $\frac{2}{3} n^{3}$ della fattorizzazione.

::: figure fig:dls-refinement {fig=c1-dls-refinement width=0.85}
L'errore relativo del raffinamento sulla matrice di Hilbert di ordine 8, con $b$ il vettore di tutti 1 e $\kappa_2 \approx 1.5 \cdot 10^{10}$, in funzione del passo $k$, in scala logaritmica. Entrambe le esecuzioni partono dall'errore $1.0 \cdot 10^{-8}$ della fattorizzazione LU con pivoting parziale. Con il residuo nella precisione di lavoro (in nero) l'errore resta tra $10^{-8}$ e $10^{-7}$. Con il residuo al doppio della precisione (in colore) è $1.3 \cdot 10^{-16}$ dopo un passo e 0 dopo due passi: ogni componente è la soluzione correttamente arrotondata.
:::

Il raffinamento nella precisione di lavoro è comunque utile. Non migliora l'errore in avanti, ma può trasformare una soluzione con un cattivo errore all'indietro componente per componente in una con un errore all'indietro dell'ordine di $u$; un passo di solito basta [@higham2002, Capitolo 12]. Questo conta per i risolutori che non sono stabili all'indietro componente per componente, come l'eliminazione con una cattiva scelta dei pivot.

Il teorema funziona anche nella direzione opposta. Si può fattorizzare $A$ a bassa precisione, il che è conveniente sui processori veloci in singola o mezza precisione, e raffinare con residui a doppia precisione. Allora $\eta$ è della grandezza $\kappa(A) u_{\text{bassa}}$, e il metodo converge a una soluzione a doppia precisione purché $\kappa(A) u_{\text{bassa}}$ sia ben inferiore a $\frac{1}{2}$ [@higham2002, Capitolo 12].

Un caso contrario: per la matrice di Hilbert di ordine 12, $\kappa_2 \approx 1.7 \cdot 10^{16}$ e $\kappa u > 1$. Allora $\eta$ non è piccolo, le correzioni calcolate possono non avere cifre corrette, e il raffinamento potrebbe non convergere affatto.

::: pitfall pit:dls-refinement
Il raffinamento con un residuo calcolato nella stessa precisione dei fattori non dà più cifre corrette, per quanti passi si facciano. Per guadagnare cifre il residuo deve essere calcolato con maggiore accuratezza dei fattori.
:::

::: check chk:dls-refinement
1. Perché un passo di raffinamento costa solo $O(n^{2})$ flop?
2. Nel @thm:dls-refinement, qual è il limite dell'errore se $\eta = \frac{1}{4}$ e $\varphi = 10^{-16}$?
3. Perché il raffinamento non può aiutare quando $\kappa(A) u \ge 1$?
:::
